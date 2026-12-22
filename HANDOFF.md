# Handoff (2026-12-22)

State of the 17-444 website at the end of a long session, for starting a new one. Read `AGENTS.md` first; the repo wins where it disagrees with this file. The planning repo (`../17444-s27`) has its own `HANDOFF.md` for the schedule, labs and team VMs.

## Live site

https://cmu-444.github.io/ is up to date with `main` and with the planning repo's `schedule.yaml` (last export Dec 22).

- **Home:** This Week cards, tentative weekly schedule (Date, Lecture, Book, Pre-lecture Reading, Lab, Problem Sets / Quiz, Assignments & Project), instructor card.
- **Course Overview**, draft **Syllabus**, **Team Surveys**.

## Done in the last session

- Prerequisite reworded everywhere to "17-313 or previous software engineering experience (e.g., an internship)".
- Team Surveys page and `teamsurveys.yaml`: 12 weekly surveys, Jan 31 to Apr 24, links empty.
- Assignments and milestones span their table rows from release to due date (computed in `docs/index.md`).
- Quizzes 1–3 (Feb 7, Mar 2, Apr 20) moved from the lecture titles into the Problem Sets / Quiz column, via `tools/export_site.py` in the planning repo (with a test).
- Office-hours "by appointment" link rendered at normal text size.
- `CLAUDE.md` became `AGENTS.md`, with `CLAUDE.md` as a symlink.

## Waiting for the user

- **Feedback form link:** to be added to the home page later (the 17-313 one was removed).
- **Team survey form links:** paste into `docs/_data/teamsurveys.yaml` as each survey opens. Confirm whether the no-class weeks (Mar 7–9, Apr 4) keep a survey.
- **Quiz coverage on the site?** The coverage ("covers Jan 10 to Feb 2") is only in internal notes; it could be published with each quiz if wanted.
- **Problem sets:** none planned yet; if added, the export and the table need the same release-to-due span as assignments.

## Possible follow-ups (offered, not requested)

- This Week cards say "Released <date>" for every item, which reads oddly for quizzes and due dates.
- The homepage browser-tab title repeats the course name.
- Recitations (every other week, per the course description) have no place in the schedule.
- Possible overlap between the overview's opening paragraph and "Who This Course Is For".

## Decided, don't reopen

- No class calendar on the site.
- Textbook URL https://mlip-cmu.github.io/book/ is correct.
- `resources/` stays out of git.
