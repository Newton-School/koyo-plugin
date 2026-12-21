---
name: opening-review
description: Review how a Koyo job opening is doing - pipeline health, stuck candidates, interviews waiting on feedback, risks and next actions, with links. Use when the user asks "review <opening>", "how is <opening> doing", "status of the <role> hiring", or wants a health check of an opening.
---

# Opening review

Follow the `koyo-hiring` rules: hashes only from earlier results, `url` links on every opening and candidate, changes only through the confirm step,
candidate data stays in the conversation.

## Steps

1. **Workspace.** Use the known workspace hash, else `list_workspaces`: the one the user named, else the `last_used` one
   (say which, and that they can ask for another).
2. **Find the opening.** `list_openings` {workspace, search: "<words from the request>"} (add `status` or `mine: true` if the
   user implied it). Several matches: ask which one (title, code, status). None: try a shorter search once, then say so.
3. **Detail.** `get_opening` {workspace, opening}: status, hiring manager and team, setup steps left. Unfinished setup steps
   are risks.
4. **Pipeline.** `get_pipeline` {workspace, opening}: note where candidates pile up (large waiting / pending sub-states) and
   which later stages are empty.
5. **Stuck stages.** For the 2-3 worst stages only: `list_candidates` {workspace, opening, stage, sub_state, limit: 10}, passing
   `stage` and `sub_state` exactly as `get_pipeline` returned them. Use these as examples (longest waiting first by
   `applied`). Don't page further.
6. **Interviews.** `list_interviews` {workspace, opening}: upcoming count, and past interviews with feedback pending (who owes it).
7. **Write the review** in this shape, under about 25 lines:

```
**[<Title> (<code>)](url)** - <status> - HM <name>

Pipeline: <stage>: <n> (<sub-state counts>) -> <stage>: <n> -> ...
Interviews: <n> upcoming, <n> awaiting feedback (<interviewers>)

Risks
- <risk tied to a number, e.g. "38 applied but unscreened for 9+ days">

Next actions
- <who should do what, with the Koyo link where they do it>
```

Name individual candidates only as examples of a risk, with their link. Next actions are for the user to take in Koyo; you
can't perform them.
