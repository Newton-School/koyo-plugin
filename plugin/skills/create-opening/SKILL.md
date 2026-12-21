---
name: create-opening
description: Create a new Koyo job opening, with its job description, application questions and settings. Ask the user for everything the opening needs, show the complete opening for their OK, then create it. Use when the user asks to create, post or set up a new job opening, role, position or requisition in Koyo, or to write a job description for Koyo.
---

# Creating an opening

A new opening is `create_opening`. `duplicate_opening` only copies an existing opening, when the user asks for a copy.

Never create an opening from guesses. The user decides what goes into it, and sees all of it before it's created.

**Keep the steps few.** Each step re-reads the whole conversation, so every extra tool call or round of questions adds
cost. The whole flow is about ten steps: look up, three rounds of questions, the review, create.
- Make calls that don't depend on each other in the same step.
- The tools: `list_workspaces`, `list_openings`, `get_opening`, `get_application_form`, `create_opening` and
  `confirm_action`. If your app loads tools on demand, load all of them in your first step, alongside `list_workspaces`.

## 1. Look up first, once

1. `list_workspaces`.
2. Together: `list_openings` with `search` set to the role's main word, and `list_openings` with `limit: 10` for the
   latest openings.
3. Together: `get_opening` and `get_application_form` on the **one** closest opening. It shows the company, house style,
   perks, pay band, team and form. One is enough.

Once you start asking, don't look anything else up unless an answer changes the workspace.

## 2. Ask, in at most three rounds

Ask as quick-pick questions in the app's question tool, up to 4 per round. Each question carries your recommended
answer first, so the user can accept it in one click or type their own.

- **Workspace first.** If more than one workspace has the Assistant on, the first question is always which one
  (suggest `last_used`). The user picks the workspace for every change.
- **Rounds 1 and 2, up to 8 questions in all.** Ask what matters most and what you can't fill confidently from similar
  openings, roughly in this order:
  - the role's focus
  - employment type
  - where they'll work (work mode and city)
  - experience range
  - hiring manager (from the team, an email, or none yet)
  - pay range and whether candidates see it (for an internship, the monthly stipend)
  - must-have skills
- **Round 3:** the application form. See "Application questions" below.
- Anything you don't ask about, such as positions, department, start date, qualification, nice-to-have skills and
  perks, takes your suggestion from similar openings and shows in the review, where the user can change it.
- Skip anything the user already told you.

**Make each question one clear decision:**
- One field per question: pay and start date are two questions.
- Every option is a complete answer you can use as is, such as "₹8–12 LPA, hidden from candidates" or "No range for
  now". Never "I'll provide a range"; the user types their own in "Other".
- 2–4 options, your suggestion first. Keep the question short; context goes in the options.

**Asking means stopping.** While a question is open, do nothing else: no lookups, no drafting, no other tools.
- **Claude Code:** AskUserQuestion, your suggestion marked "(Recommended)", in a message of its own, never alongside
  other tool calls.
- **Codex: always Codex's question card, never plain text.**
  - These setup questions are optional preferences: each has a recommended answer that you use if the user doesn't
    pick another, and nothing is created before the review. That's exactly what Codex's card is for.
  - At most 4 questions per card, in display order, your suggestion first. Codex adds "Other".
  - `request_user_input` waits for the answers by itself. `request_user_input_async` returns at once: right after it,
    call only `clock.sleep` (or `wait`) with the longest duration it allows, until every answer is in. Each answer
    interrupts the sleep; while any are still open, sleep again without writing anything.
  - Never end the turn with a card open; in the Codex app the card disappears when the turn ends.
  - If there's still no answer after about 6 minutes, carry on with your recommended answers and say so. The review
    lets the user change anything.
- **No question tool at all:** one short question at a time in plain text, with your suggestion, then wait for the
  reply.

Don't write the questions as a numbered list while the question tool can ask them.

## 3. Review, then create

1. **One review message:** every field, the full job description, and the chosen application questions, one line each.
   Then ask with the question tool: **Create as draft** (private; recommended) or **Create and publish now** (goes live
   and takes applications). "Other" takes changes: make them, and show only what changed.
2. **That choice is the user's yes.** Call `create_opening` with everything, and `publish: true` only if they chose to
   publish.
   - A draft is created at once.
   - Publishing, or a hiring manager who isn't in the workspace yet (they get an invite), returns a preview instead. If
     its summary is what the user just approved, call `confirm_action` at once; don't ask again. Ask only about
     something they haven't seen yet, such as an invite.
3. **Report from the result:** the link, the code, and anything in `missing_to_publish` or `warnings`. Don't fetch the
   opening again.

## Job description (`sections`)

- A list of `{title, text}`. In `text`, blank lines split paragraphs and lines starting with `- ` become bullets.
- Markdown such as `**bold**` or `#` headings shows up literally, so don't use it.
- Don't state facts you don't have, such as company details, pay, perks or dates. Use what the user or the workspace's
  openings say.
- Publishing needs a title, employment type, work mode, at least one location, at least 3 must-have skills, and a
  section with text.
- For an internship, `min_ctc` and `max_ctc` are the monthly stipend.

## Application questions

Koyo always adds **Name, Email, Phone and Resume**, so everything you suggest is on top of those.

- **Suggest 5–8 for this role and level.** Reuse what fits from the closest opening's form (say so), and fill the gaps
  from the patterns below.
- **Claude Code:** one AskUserQuestion of `multiSelect: true` questions with at most 4 options each, such as
  **Screening** (fit and experience) and **Logistics** (availability, notice period, location, pay, links). Pre-select
  nothing. Each option:
  - `label`: a short name, e.g. "Notice period"
  - `description`: the exact wording, type, whether it's required, and the choices, e.g. `"What is your notice period?"
    · dropdown, required · Immediately / 15 days / 30 days / 60+ days`
  - no `preview`: the description already shows the question
- **Codex:** the card as above, with one question per group rather than per suggestion, because every answer wakes you
  again. The options are complete answers, such as "All 4 (Recommended)", "Only the first 2" and "None", and their
  descriptions list the questions by short name, type and whether each is required. "Other" lets the user pick or
  change specific ones.
- **No question tool:** a numbered list in the same format, then ask which to keep.
- "Other" lets the user add their own question. Shape it into a proper one (wording, type, choices).

**Good questions:**
- One thing per question, in plain words a candidate understands at a glance, under about 15 words.
- A type that makes answers easy to compare: `dropdown` or `multiple_choice` for fixed answers (experience bands,
  notice period, yes/no), `number` for counts, `url` for links, `long_text` only where a written answer is the point.
  Choices don't overlap and cover every case, e.g. "Less than 1 year / 1–3 years / 3–5 years / 5+ years".
- Required only when every candidate must answer it to be considered. Too many required questions lower completion.
- Don't ask what the résumé already shows (education, past titles) unless you need it in a specific form.
- Never ask anything illegal or discriminatory to ask: age or date of birth, gender, religion, caste, marital or family
  status, health, photos.

| Role type | Questions that usually earn their place |
| --- | --- |
| Engineering | years with the core stack (dropdown); GitHub or portfolio (url); a feature or system they owned end to end and the hardest part (long_text) |
| Product / design | a product or feature they shaped and what changed because of it (long_text); portfolio or case study (url) |
| Sales / customer | quota or targets they carried and how they did (long_text); segment sold to (multiple_choice); comfort with calling or field work (yes/no) |
| Operations / support | tools they've used (checkboxes); a process they improved (long_text) |
| Interns / freshers | graduation year (dropdown); a project they built (long_text); link to it (url); available for the full duration (yes/no) |
| Any role | notice period or start date (dropdown); current and expected pay (number or short_text, optional); okay with the location and work mode (yes/no, when on-site or hybrid); LinkedIn (url, optional) |

## Editing

- `update_opening` changes fields. `sections` replaces the whole description, and lists replace the current ones.
- `get_application_form` gives the question ids. `update_application_form` adds, edits or removes questions. Name and
  Email are fixed; questions candidates answered, or that an automation uses, can't be removed.
- Drafts change at once. A live opening or form returns a preview first.
