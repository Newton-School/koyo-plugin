---
name: koyo-hiring
description: How to use the Koyo hiring (ATS) MCP tools correctly - reading workspaces, openings, pipelines, candidates, interviews and credits, and making changes (move/label candidates, openings, team, interviews, emails, invites) with the confirm step. Use whenever a request needs Koyo data or a Koyo change, or you are about to call any koyo tool.
---

# Using the Koyo tools

Koyo is an applicant tracking system. The `koyo` MCP server reads and changes Koyo as the signed-in user, with exactly
their access in the Koyo web app. Changes show in Koyo as "by <user> via Assistant". In Claude Code the tools are named
`mcp__plugin_koyo_koyo__<tool>` (plugin) or `mcp__koyo__<tool>` (added with `claude mcp add`).

## Talking to the user

The people asking are recruiters and hiring managers, not developers. Everything in this skill is for you; keep it out
of your replies.

- Use Koyo's words: workspaces, openings, candidates, stages, the Applications tab, interviews. Never mention tool or
  field names, ids or hashes, error codes, paging, calls, tokens, files or scripts, and don't describe how you fetch
  things.
- If Koyo can't do something here, say what can't be done in plain words and link the place in Koyo where they can do
  it. Don't suggest new Koyo features or tools.
- If a question needs a lot of reading, such as every candidate in every opening, say it will take a while and offer a
  narrower version in plain words, e.g. "all openings, or just the sales ones?"
- Turn errors into plain sentences, e.g. "The Assistant isn't turned on for your organisation. Ask your Koyo admin."
- Never offer to save candidate details to a file.

## Tools

| Tool | Inputs | Returns |
| --- | --- | --- |
| `list_workspaces` | none | workspaces: hash, name, organisation, assistant_enabled, last_used (the one the user was last in, listed first) |
| `get_my_queue` | workspace | the user's to-dos / pending actions across openings |
| `list_openings` | workspace, status?, search?, mine?, tag?, created_since?, created_before?, limit?, cursor? | hash, code, title, status, type, work mode, locations, applicants, pipeline counts, created date, recruiter, hiring manager; one `url_template` |
| `get_opening` | workspace, opening | detail, job description, setup steps left, hiring team (compensation only if the user may see it) |
| `get_opening_communications` | workspace, opening | per stage, each candidate email and automation rule (name, when, on/off), custom emails, WhatsApp automations, the sending account; item ids for `set_communication` |
| `get_pipeline` | workspace, opening | stages in order with sub-states and counts |
| `list_candidates` | workspace, opening, stage?, sub_state?, search?, labels?, applied_since?, applied_before?, source?, oldest_first?, limit?, cursor? | hash, name, email, stage, sub_state, labels, source, applied date, AI verdict; one `url` for all rows; `total` counts every match |
| `get_candidate` | workspace, opening, candidate | identity and answers, stage, labels, note, evaluations |
| `get_candidate_history` | workspace, opening, candidate | timeline of moves, decisions, evaluations, messages |
| `list_interviews` | workspace, opening | candidate name and hash, stage, start, length, interviewer, status, join link |
| `find_candidates` | workspace, query, limit? | a person across all openings in the workspace: name, email, applied date, candidate and opening hashes for `get_candidate` |
| `get_credits` | workspace | credit wallets and balances |
| `list_todos` | workspace, opening | the user's to-dos on the opening |
| `get_interview_setup` | workspace, opening, stage_key | the stage's default interviewer, the opening's interviewers, offices for in-person, candidates in the stage |
| `suggest_interview_slots` | workspace, opening, interviewer_email? or stage_key?, duration_minutes?, days? | an interviewer's free slots (by email, else the stage's default interviewer) |
| `get_application_form` | workspace, opening | form status, responses, each question with id, type, answers, automation use |

### Changes

Koyo asks for a yes only when **people will see the change**.

| Runs straight away | Decided per call | Always a preview to confirm |
| --- | --- | --- |
| `label_candidates`, `set_candidate_note`, `add_todo`, `complete_todo`, `duplicate_opening`, `unarchive_opening`, `set_stage_interviewer` | `create_opening` (asks if `publish` or the hiring manager gets an invite), `update_opening` (asks unless the opening is a draft), `update_application_form` (asks when the form is live), `add_team_member` (asks if they get an invite) | `move_candidates` (shortlist / reject / advance / move, ≤50), `add_candidate`, `reinstate_candidate`, `set_opening_status`, `archive_opening`, `set_communication` (turn an email or automation on/off), `schedule_interview`, `reschedule_interview`, `cancel_interview`, `mark_no_show`, `resend_interview_invite`, `remind_interviewer_feedback`, `email_candidate`, `invite_to_ai_interview`, `invite_to_assessment` |

A change that runs straight away returns `status: "done"`, its `summary` and the result. A preview returns
`status: "needs_confirmation"`, an `action` id, a `summary` and `expires_at` (10 minutes). Nothing has changed yet.
`confirm_action {actions: [ids]}` runs one or more previews in order; `cancel_action {actions: [ids]}` drops them.

New openings: see the `create-opening` skill.

Interviews: an interview stage can have a default interviewer (`get_interview_setup`). `set_stage_interviewer` sets one
by email and adds them to the opening's hiring panel. They must be in the workspace, otherwise `add_team_member` invites
them first. `suggest_interview_slots`, `schedule_interview` and `reschedule_interview` take the interviewer's email
and, when it's left out, use the stage's default interviewer. Booking always previews first, because the candidate and
interviewer are emailed.

## Before you act

- **Do what was asked, or say you can't.** If no tool does the thing, say so rather than doing something nearby: copying
  an opening isn't creating one, archiving isn't deleting, rejecting isn't blacklisting.
- **Workspaces.** `list_workspaces` marks the one the user was last in as `last_used`. Don't pick a workspace just
  because a similar opening or a matching candidate turned up there.

## Rules

1. **Ids are opaque hashes.** Use only hashes returned by an earlier tool result in this conversation. Never guess, build, or
   substitute a name, code, or email for a hash. Resolve names first: `list_openings` with `search`, `find_candidates` with
   `query`, or `list_candidates` with `search`.
2. **Narrow before you page.** Prefer filters over reading everything: `status`, `search`, `mine`, `tag`, `stage`,
   `sub_state`, `labels`, `created_since` / `created_before` for openings and `applied_since` / `applied_before` for
   candidates (dates like 2026-10-01; before is exclusive), and `source` (e.g. `bulk_import`, `manual`). `limit` defaults to 25, max 50. For a count, pass the filters with `limit: 1` and
   read `total`. A workspace with `assistant_enabled: false` refuses every tool; tell the user.
3. **Paging.** A result with `next_cursor` has more. Call again with the same arguments plus `cursor`. Page only as far as the
   question needs, and say when a list is partial.
4. **Always link.** Single results carry a `url`; lists carry one `url_template` (put the row's hash in it) or one `url`
   for every row. Put the link on the name whenever you mention one, e.g. `[Asha Rao](url)`. Never build other Koyo URLs.
5. **Confirming changes.**
   - Show the preview `summary` as it is (for `email_candidate`, the whole message).
   - Call `confirm_action` only after the user clearly agrees, in this conversation. Never confirm on their behalf.
   - When `confirm_action`'s description says Koyo asks in its own confirmation form, call it right after the
     previews instead of asking in chat: the user says yes or no in that form, and you report what they chose.
   - Several previews can go into one `confirm_action` once the user agrees to all of them. It runs them in order and
     stops at the first failure: `status: "stopped"`, plus `failed` and `not_run`.
   - Report what happened from the results, not the previews. Use a stage's `stable_key` from `get_pipeline`.
6. **Can't do (yet).** Blacklist, delete, team role changes, the AI shortlister (screening, runs, setup), and WhatsApp.
   Say so and give the Koyo `url`; don't do something else instead.
7. **Privacy.** Candidate personal data (names, contact details, answers, resumes, evaluations, notes) stays in this
   conversation. Do not write it to files, code, commits, issues, memory, logs, or other tools and services unless the user
   explicitly asks for that specific thing. Share only what the question needs; summarise rather than dump raw fields.
8. **Facts vs judgement.** Report Koyo data as data. Label AI ratings and screening verdicts as Koyo AI output. Keep your own
   assessment clearly separate. Empty fields are left out of results, so a missing field (compensation included) is empty or not visible to
   the user; don't speculate.

## Errors

The codes are for you. Tell the user what happened in plain words, never the code.

| Code | Meaning | What to do |
| --- | --- | --- |
| `ERR_TAB_DISABLED` | That module, or the Koyo Assistant, is off for the organisation | Tell the user, and to ask their Koyo admin to turn it on. Don't work around it |
| `not_found` | Stale or wrong hash, or not visible to this user | Look it up again once (list / search); if still missing, say so |
| `denied` | The user's Koyo role doesn't allow this | Say so. Don't fetch the same data another way |
| `invalid` | Bad arguments | Fix them (names, types, `limit` <= 50) and retry once |
| `rate_limited` | Too many calls | Pause, retry once with fewer / narrower calls; tell the user if it persists |
| `ERR_SCOPE` | This sign-in can only read | Ask the user to sign in to Koyo again (steps below) and tick "Make changes" on Koyo's page |
| `sign_in_required` | Koyo no longer accepts this sign-in (expired or disconnected) | Ask the user to sign in to Koyo again (steps below), then retry |
| `koyo_unavailable` | Koyo didn't answer | Say so. After a change, check its state in Koyo before retrying |
| `expired` | The preview is older than 10 minutes | Make a new preview and ask again |
| `stopped` (result, not an error) | A plan stopped at a failing action | Report what ran and the failure; the rest are still pending |

**Signing in:** Koyo is a remote MCP server, and the AI app signs in to it. The first time, the app opens Koyo in the
user's browser and they click **Allow**.
- If the Koyo tools aren't available, or a tool answers `sign_in_required`, ask the user to connect Koyo:
  - In Claude Code: `/mcp`, pick koyo, then sign in (or clear the old sign-in first).
  - In Codex: `codex mcp login koyo` (after `codex mcp logout koyo` for an old sign-in).
- Don't ask the user to sign in before trying the call.

**Use Koyo only through the Koyo tools.** Never call Koyo's API from a shell, or any other way, to get around a
missing or failing tool. If the Koyo tools aren't available in this chat, say so and suggest connecting Koyo as above.