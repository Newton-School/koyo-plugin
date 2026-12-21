# Koyo for Claude Code

Work your hiring in [Koyo](https://heykoyo.com) from Claude Code: openings, pipelines, candidates, interviews and
to-dos. Ask in plain words. Claude reads Koyo as you and, if you allow it, makes changes as you. Any change other
people will see (a candidate move, an email, an interview invite, a live opening) is shown to you first and runs only
after you say yes.

The plugin adds two things:

- **Koyo's MCP server**, hosted by Koyo at `https://ats.heykoyo.com/mcp`. Claude signs in to it with your Koyo account.
- **Five skills** that teach Claude how to use Koyo well: reviewing an opening, briefing you on a candidate, showing
  your day, creating an opening, and the rules for every Koyo request.

## Before you start

- **You need a Koyo account.** Claude sees and changes exactly what your account can in the Koyo web app, nothing more.
- **The Koyo Assistant must be turned on for your organisation.** Ask your Koyo admin, or write to
  support@heykoyo.com. Until it's on, Koyo refuses every request from Claude.

## Install

In Claude Code, open `/plugin`, go to **Discover**, find **Koyo** and install it.

Or add Koyo's own marketplace:

```
/plugin marketplace add Newton-School/koyo-plugin
/plugin install koyo@heykoyo
```

## Sign in

Run `/mcp`, pick **koyo** and choose to authenticate. Your browser opens Koyo: sign in if you aren't already, tick
**Make changes** if you want Claude to change things too, and click **Allow**. Claude Code keeps the sign-in and
refreshes it.

To sign out, use `/mcp` again, or disconnect Claude in Koyo under **Settings → Connected AI apps**.

## Things to try

- *"What's on my plate in Koyo?"*
- *"How is the Backend Engineer opening doing?"*
- *"Brief me on Priya Sharma before her interview."*
- *"Create a Product Designer opening."*
- *"Schedule Priya's technical interview for Tuesday afternoon."* (Claude shows the invite and waits for your yes.)

## Skills

Claude picks a skill from what you ask. You can also call one directly.

| Skill | What it does |
| --- | --- |
| `/koyo:my-day` | Your pending to-dos, interview feedback you owe and interviews coming up, in priority order with links |
| `/koyo:opening-review` | How an opening is doing: pipeline health, stuck candidates, feedback waiting, risks and next steps |
| `/koyo:candidate-brief` | One candidate: stage, evaluations, timeline highlights and open questions |
| `/koyo:create-opening` | Asks you for everything a new opening needs, shows you the whole opening, then creates it |
| `/koyo:koyo-hiring` | The rules Claude follows for every Koyo request: links, paging, the confirm step, privacy and errors |

## What runs straight away and what asks first

Reading needs only the sign-in. Changes need **Make changes** on the sign-in page. Every change is recorded in Koyo as
you, marked "via Assistant" in the candidate's history.

- **Runs straight away** (only you see it): labelling candidates, candidate notes, to-dos, duplicating or unarchiving
  an opening, setting a stage's default interviewer.
- **Asks when people would see it:** creating an opening (when it publishes or invites the hiring manager), editing an
  opening (unless it's a draft), editing a live application form, adding a team member who gets an invite.
- **Always shows a preview first:** moving, shortlisting, rejecting or advancing candidates; adding or reinstating a
  candidate; changing an opening's status or archiving it; communication settings; scheduling, rescheduling or
  cancelling interviews; no-shows; resending invites; feedback reminders; emailing a candidate; AI interview and
  assessment invites.

A preview changes nothing. Claude shows you what will happen; where Claude Code can show a form, Koyo's own form asks
"Yes, go ahead" or "No, cancel". One yes can approve a whole plan of previews. A preview expires after 10 minutes and
only you, in the same app, can confirm it.

If Claude says it isn't allowed to make changes, sign in again with `/mcp` and tick **Make changes**.

## Tools

Results link into the Koyo web app. Lists come 25 at a time (up to 50) with a cursor for more.

| Reads | What you get |
| --- | --- |
| `list_workspaces` | Workspaces you can open, the one you used last first |
| `get_my_queue` | Your to-dos and pending actions across openings |
| `list_openings` | Openings with status, location, applicants and pipeline counts; filter by status, search, yours, tag or date |
| `get_opening` | An opening's details, job description, setup steps left and hiring team |
| `get_opening_communications` | The opening's emails and automation rules per stage, WhatsApp and sending account |
| `get_pipeline` | The opening's stages in order, with counts |
| `list_candidates` | Candidates in an opening; filter by stage, labels, source, search or date |
| `get_candidate` | One candidate's details, answers, stage, labels, note and evaluations |
| `get_candidate_history` | A candidate's timeline: moves, decisions, evaluations, messages |
| `find_candidates` | A person across every opening in a workspace |
| `list_interviews` | An opening's interviews: candidate, stage, time, interviewer, status, join link |
| `list_todos` | An opening's to-dos |
| `get_interview_setup` | A stage's default interviewer, the opening's interviewers and offices |
| `suggest_interview_slots` | Free slots for an interviewer |
| `get_application_form` | The application form's status, questions and responses |
| `get_credits` | Your organisation's credit balances |

| Changes | |
| --- | --- |
| Straight away | `label_candidates`, `set_candidate_note`, `add_todo`, `complete_todo`, `duplicate_opening`, `unarchive_opening`, `set_stage_interviewer` |
| Decided per call | `create_opening`, `update_opening`, `update_application_form`, `add_team_member` |
| Preview first | `move_candidates`, `add_candidate`, `reinstate_candidate`, `set_opening_status`, `archive_opening`, `set_communication`, `schedule_interview`, `reschedule_interview`, `cancel_interview`, `mark_no_show`, `resend_interview_invite`, `remind_interviewer_feedback`, `email_candidate`, `invite_to_ai_interview`, `invite_to_assessment` |
| Confirm step | `confirm_action` runs previews you approved; `cancel_action` drops them |

## What the plugin runs, sends and fetches

- **Nothing runs on your computer.** The plugin has no scripts, hooks or commands: only the five skills (text) and the
  address of Koyo's server.
- **One destination: Koyo.** Claude Code talks only to `https://ats.heykoyo.com`: the MCP server at `/mcp`, and Koyo's
  sign-in (OAuth) for your account. Your requests to Koyo carry what Claude needs for the task; Koyo's answers come
  back into your Claude conversation.
- **Koyo records every call** as you, and keeps the sign-in until you disconnect it.

## Privacy

Koyo's answers can include candidates' personal data (names, emails, answers, evaluations). The skills tell Claude to
keep it in the conversation: no writing it to files, code, commits, issues, memory, or other tools and services unless
you explicitly ask. Be just as careful when you paste results elsewhere.

How Koyo handles data: [Privacy policy](https://heykoyo.com/privacy-policy) ·
[Terms of service](https://heykoyo.com/terms-of-service).

## Support

Email **support@heykoyo.com**.
