# AGENTS.md

Guidance for coding agents (Claude Code, Codex, ...) working in this repository. `CLAUDE.md` is a symlink to this file: edit `AGENTS.md`, never `CLAUDE.md`. For the state of open work, see `HANDOFF.md`.

## What this is

The public course website for CMU 17-444, "Production Machine Learning Systems for Software Engineers" (CMU Qatar, first offered Spring 2027). It's a static **MkDocs** + **Material for MkDocs** site. There's no application code: content is Markdown plus YAML data rendered through Jinja. It was bootstrapped from the 17-313 site, and the 17-313 content was removed. It deliberately keeps the 17-313 look and homepage layout (the original source is at `~/Dropbox/cmu-se/f26/CMU-17313Q.github.io`); keep new work consistent with it.

Pages (`mkdocs.yml` `nav`): Home (`index.md`: This Week cards, tentative weekly schedule, staff), Course Overview (`overview.md`), Syllabus (`syllabus.md`, draft), Team Surveys (`teamsurveys.md`). Assignments, Project, Labs and Recitations pages are still to come; their placeholders are commented out in `nav`.

The GitHub repo is `cmu-444/cmu-444.github.io`, so it publishes as an organization site at the root, https://cmu-444.github.io/ (see `site_url`). Still prefer **relative** links and image paths (`assets/images/...`) so the site also works from `mkdocs serve`, previews, or a future move.

## Commands

```sh
pip install -r requirements.txt
mkdocs serve    # http://localhost:8000/
mkdocs build    # outputs site/ (never edit by hand)
cd docs/_data && python3 update_this_week.py   # regenerate this_week.yaml
# schedule: edit and export from the planning repo, never here
cd ../17444-s27 && python3 tools/export_site.py   # writes docs/_data/schedule.yaml
```

On this machine, use `~/miniconda3/bin/python` and `~/miniconda3/bin/mkdocs` (system `python3` lacks PyYAML/mkdocs). There are no tests or linters here; the export has tests in the planning repo (`python3 -m pytest` there). Verification means `mkdocs build` finishes with **no warnings** and the pages render correctly (headless Chrome screenshots of `site/…/index.html` via `file://` work). Check light and dark mode, and narrow widths.

## Architecture

- The `markdownextradata` plugin exposes every `docs/_data/<name>.yaml` as `extra.<name>` in page Jinja. `docs/index.md` renders the **This Week** cards from `extra.this_week`, the full **Weekly Schedule** table from `extra.schedule`, and the staff cards from `extra.staff`. `teamsurveys.md` renders `extra.teamsurveys`.
- `docs/_data/schedule.yaml` is **generated, don't hand-edit**: the source of truth is `schedule.yaml` in the private planning repo `cmu-444/cmu-444` (sibling folder `17444-s27`), exported with its `tools/export_site.py`, which publishes only public fields (never `internal`, `needs`, `source_445`). It has one entry per class weekday (**Sun–Thu**, Qatar). The table's weekly separators assume exactly 5 rows per week (CSS `nth-child(10n+5)`/`(10n)`), so every weekday is kept even when empty. Each entry has `date` (`"Ddd Mon D"`, no year), `type` (`Lecture` | `Lab` | `Exam` | `No class` | `''`), and the sub-objects:
  - `lecture`, `reading` (pre-lecture reading), `book` (course-book chapters as a list of `{name, link}`, `[]` if none; Book column).
  - `lab` (`name`, `slides`, `handout`; `lecture.name` stays empty on lab days; replaced 17-313's `recitation`).
  - `problemset` (Problem Sets / Quiz column). The export fills it from lecture titles of the form `Quiz N + Topic`: the quiz becomes `{name: Quiz N, deadline: In class}` and the rest stays as the lecture name. There are no problem sets yet.
  - `assignment` (individual assignments I*) and `homework` (project milestones M*). They share the "Assignments & Project" column and This Week card. A release carries `deadline: "Due Ddd Mon D"`.
  - Rowspans: an Assignments & Project cell spans from its release row to its due-date row, stopping before the next item's release row; `docs/index.md` computes this from `deadline`, so `numDays` there only affects This Week. `numDays` on `problemset` is still its rowspan.
  - Unused fields are `''`, never omitted.
- `docs/_data/this_week.yaml` is **generated, don't hand-edit**. `update_this_week.py` (run from inside `docs/_data/`) derives it from `schedule.yaml` + `teamsurveys.yaml`. Dates get the *current* year (`strptime` ignores the weekday name), so This Week stays empty until January 2027. To preview it, run the script with `datetime.now` patched to a semester date, then restore the file. Its cards label every item "Released <date>", which reads oddly for quizzes ("In class").
- `docs/_data/teamsurveys.yaml` is hand-edited (not part of the export): one weekly survey (Sun–Sat, due Sat 11:59pm) per team-project week, Team Survey 1 (Jan 31) to 12 (Apr 24). The instructor pastes each form URL into `link`; an empty `link` shows "Not opened yet".
- `docs/_data/staff.yaml`: instructor only so far. The office-hours link in `index.md` sets `font-size: inherit` because `.staffer-links a` is 24px (for the icons).
- CI (`.github/workflows/`, copied from 17-313): `update.yml` runs daily and on push to `main`. It regenerates `this_week.yaml`, auto-commits "Update weekly schedule", and calls `deploy.yml` (`mkdocs gh-deploy --force` to `gh-pages`). GitHub Pages serves `gh-pages`; a push is live after about 1–2 minutes.
- Theme: Material `primary: red` with the original 17-313 `docs/stylesheets/custom.css` (cards, labels, schedule table). The header uses `17444_logo_white.png` (the red logo vanishes on the red bar). `overrides/main.html` loads Material Symbols (card icons) and sets the footer.
- `resources/` (git-ignored, never commit it) holds source material: course description, info PDF, old schedule CSVs, logo originals.

## Content guidance

The course is still being planned. Keep the grading breakdown labeled **proposed**, SE Concentration credit as **to be confirmed**, and don't present specific tools as confirmed requirements. Internal planning remarks (17-445 reuse notes, "(suggested…)", quiz coverage notes) are never shown on the site. The prerequisite wording is "17-313 or previous software engineering experience (e.g., an internship)"; the textbook is https://mlip-cmu.github.io/book/ (confirmed).

## Working rules the user gave

- Commit or push only when asked. The usual request is "commit, merge to main, and push": make a feature branch, commit, `git merge --ff-only` into `main`, delete the branch, `git push origin main`, then confirm the change is live.
- Commit messages end with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`.
- Prefer acting and flagging assumptions over long clarifying questions.
- In the planning repo, commit only your own files; it often has uncommitted work from other sessions.
