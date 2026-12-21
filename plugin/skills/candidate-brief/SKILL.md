---
name: candidate-brief
description: Brief the user on one Koyo candidate - current stage, evaluations, timeline highlights and open questions, with the Koyo link. Use when the user asks "brief me on <person>", "who is <candidate>", "where is <name> in the process", or is preparing for an interview or debrief with a candidate.
---

# Candidate brief

Follow the `koyo-hiring` rules: hashes only from earlier results, `url` links, changes only through the confirm step, candidate data stays in the
conversation.

## Steps

1. **Workspace.** Use the known workspace hash, else `list_workspaces`: the one the user named, else the `last_used` one
   (say which, and that they can ask for another).
2. **Find the person.**
   - Opening known: `list_candidates` {workspace, opening, search: "<name or email>"}.
   - Otherwise: `find_candidates` {workspace, query: "<name or email>"}.
   - Several different people match: ask which one (name, opening, stage, applied date). Never merge two people.
   - Same person in several openings: ask which opening, or brief the most recent application and list the others.
3. **Profile.** `get_candidate` {workspace, opening, candidate}.
4. **History.** `get_candidate_history` {workspace, opening, candidate}.
5. **Interview prep only.** If the user is preparing for an interview, `list_interviews` {workspace, opening} and pick this
   candidate's rows (time, interviewer, status).

## Brief

Keep it to about 15 lines:

```
**[<Name>](url)** - <opening title> - <stage> / <sub_state> - applied <date>

Snapshot: <1-2 lines from answers and labels; note if a recruiter note exists>
Evaluations:
- <type> (<AI / interviewer>): <score or verdict> - <one-line takeaway>
Timeline:
- <date> <key move, decision, evaluation or message> (3-6 items, skip noise)
Open questions:
- <gaps or conflicts: missing evaluation for the current stage, feedback pending, unanswered message, mixed verdicts>
Next step: <what the process implies; the user acts in Koyo via the link>
```

Mark AI ratings and AI evaluations as Koyo AI output. Include email or phone only if the user asks. Summarise answers and
notes instead of copying them in full.
