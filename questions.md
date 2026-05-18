# GameHub — Understanding the system

10 questions to test your understanding of the data flow and architecture.
Work through them in order: read the code first, then run the app, then try to break things.

---

## How to investigate

You will need three things:

**1. Read the source code**
Start with `models.py` (the schema), then `seed.py` (the data), then `app.py` (the logic).
Many questions are answered entirely by reading carefully.

**2. Run the app and interact with it**
Use the UI at `http://localhost:5000` or send requests with curl or Postman.
Observe what actually happens — don't just reason about it.
```bash
# Example: log an activity for nova (id=1) on Hollow Knight (id=1)
curl -X POST http://localhost:5000/activities \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "game_id": 1, "action": "started"}'
```

**3. Query the database directly**
Open `gamehub.db` with a SQLite tool and inspect the actual rows.

```bash
sqlite3 gamehub.db
.tables
SELECT COUNT(*) FROM notifications;
SELECT * FROM notifications WHERE user_id = 1;
```

Or use a GUI: **DB Browser for SQLite** (free, recommended).

---

## Suggested approach

| Phase | Questions | What you are doing |
|-------|-----------|-------------------|
| Read first | 1, 4, 8, 10 | Understand the code before touching anything |
| Then run it | 3, 6, 9    | Observe actual behaviour                     |
| Then break it | 2, 5, 7  | Try things, hit walls, reason about why      |

---

## Questions

**1.** When a user logs a new activity, how many database tables are written to?
List them and explain why each one is affected.

ans-When a user logs an activity two tables get updated activities and notifications. First the activity is saved in the activities table. Then the app looks for the user’s friends and creates a notification for each of them in the notifications table.
---

**2.** You call `DELETE FROM users WHERE id = 3` directly in SQLite.
What happens, and why? What would you need to do instead?

ans-If I run DELETE FROM users WHERE id = 3, it will break the data because other tables still depend on that user . SQLite won’t automatically clean those up.To do it properly, I would first delete related data from notifications, activities, user_games, and friends, and only then delete the user.

---

**3.** User `nova` changes her username to `nova_2`.
She then checks her friends' notification feeds.
What do they see — the old name or the new one? Why?

ans-They will see the new username. The username is stored in the users table, and notifications and feeds pull it from there, so once it’s updated, everything shows the updated name.
---

**4.** Trace the full journey of a `POST /activities` request.
Starting from the HTTP call, list every operation that happens before the response is returned.

ans-When /activities is called, the app receives the request, inserts a new activity into the database, then fetches the user and game info. After that, it gets the user’s friends and creates a notification for each one. Finally, everything is saved and the response is returned.
---

**5.** `pixel_queen` opts out of activity tracking.
A teammate adds an `opted_out` boolean column to the `users` table and updates the `POST /activities` API route to check it.
Is the feature fully implemented? What did they miss?

---ans-Not fully Even if the opted_out flag is checked in one place, the same logic is still repeated in other routes. So a user could still end up getting tracked or notified depending on which endpoint is used.

**6.** How many rows are created in the database when `nova` logs one activity, given the current seed data?
Show your working.

---ans-Each activity always creates 1 row in activities, plus one row in notifications for each friend. So the total depends on how many friends the user has.

**7.** You need to delete `maya_r`.
In what order must you delete rows across the tables, and why does the order matter?

ans-To delete a user, I would first remove notifications, then activities, then user_games, then friendships, and finally the user itself. The order matters because all those tables depend on the user.
---

**8.** The `notifications` table has a foreign key pointing to `activities`.
What happens if you try to delete an activity that has notifications attached to it?
ans-The notification rows would still exist, but they would point to an activity that no longer exists. So the data becomes inconsistent unless cascading delete is set up.
---

**9.** A bug is found in the game catalog — wrong genre for one game.
You fix it and restart the app to ship the change.
What else just went down, and for how long?

---ans-Restarting the app means the whole system goes down because everything is in one Flask process. Even a small change requires restarting everything, so users lose access temporarily.

**10.** A teammate says: *"let's just move the notification logic into its own function in `app.py`"*.
Does that solve the problem described in Task 4?
What is the actual architectural issue?


ans-No, moving notification logic into a separate function only improves readability. The real problem is that everything is tightly coupled in one monolithic app, so logic is repeated and hard to scale or change safely.