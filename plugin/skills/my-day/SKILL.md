---
name: my-day
description: Show what is on the user's plate in Koyo - pending to-dos, interview feedback owed, interviews coming up - as a prioritised list with links. Use when the user asks "what's on my plate", "my Koyo to-dos", "what do I need to do today", "my queue", or starts their day.
---

# My day

Follow the `koyo-hiring` rules: hashes only from earlier results, `url` links, changes only through the confirm step, candidate data stays in the
conversation.

## Steps

1. **Workspace.** `list_workspaces`. One: use it. Several: use the one the user named, else the `last_used` one (say which);
   cover every workspace with `assistant_enabled: true` if the user says "all".
2. **Queue.** `get_my_queue` {workspace}.
3. **Interviews, when relevant.** If the queue has interview or feedback items, or the user asks about interviews or today:
   `list_interviews` {workspace, opening} for the openings those items belong to (at most 5 openings) to get times and
   feedback-pending status.
4. **Prioritise:**
   1. Blocking others or overdue: feedback owed on past interviews, decisions waiting on the user.
   2. Today: interviews today, by time.
   3. Reviews and approvals waiting, oldest first.
   4. Everything else.

## Output

```
1. <action> - <candidate / opening> - <why now: overdue 3d / today 15:30 / waiting 5d> - [Open](url)
2. ...
```

Show at most 10 items, then "+N more". End with a one-line summary (e.g. "2 overdue feedbacks, 3 interviews today"). An empty
queue is good news; say so in one line. These are actions for the user to take in Koyo; you can't complete them.
