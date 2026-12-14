# Changelog

## Unreleased

- Core 0.2.6: a block counts as waiting only when it holds nothing but waiting lines; a block with content plus a waiting line is filled and shows a *partly waiting* badge; the subtitle counts both.
- Role catalogue: every skill that writes project files runs the project's check script and reports the result before the commit offer (also in the produce, review and retro skeletons).
- Pattern *Forward, don't ask*: the outbox file has a status (open, sent); a skill appends only to an open file, offers it once with its growth since last seen, and the sent date closes it; one vocabulary for item statuses (drafted, forwarded, sent, answered).
- Core 0.2.5: a canvas block whose body says *waiting on* (or *wartet auf*) is rendered as waiting and counted separately in the page's subtitle; `show-canvas` maps a language name in `- Language:` to its code.
- Router skeleton: rows test what the user can fill; a gap owned by someone else is skipped as waiting; a role whose path leaves the process order gets its rows first. `to-skill-map` walks the router table once per persona.
- `CHECKS.md` and the checks-reference skeleton: a catalogue row typed *automated* names the script check that implements it and has a `--selftest` fixture.
- *Approval in small steps*: an answer that names every item explicitly counts as individual approval.
- *Forward, don't ask*: forwarded items accumulate in one outbox file per owner; *forwarded* only when the message is stored; a reminder after a set time; the user's own team as an owner with a due date.
- Folder rule and setup skeleton: a pointer section holding only a `- Project folder:` line is followed without asking.
- *Output edited elsewhere* and `to-skill-map`: name the event that triggers capturing the outside version and the router row that fires on it.
- `dry-run`: after a retro, replay only the changed steps for every persona whose path they touch.

From the first dry run of Agentic Funding Proposals (2026-12-14), where the user who runs the skills is not the one who decides:

- Role catalogue: two new common patterns, *Forward, don't ask* (decisions owned by someone else are drafted, logged as waiting and forwarded) and *Output edited elsewhere* (handover recorded, submitted version captured, changes imported back); every user-invoked skill starts by locating the project folder (current folder or a direct subfolder).
- `/grill-practice` asks per 👤 block whether the user owns the decision; `PERSONAS.md` gains a *Decides* field; `/to-skill-map` checks for the forwarding path and for outcomes whose evidence judges an unseen version.
- Router skeleton: an open question owned by someone else is not a gap. Plan skeleton: stop also when a purpose block holds only open questions.
- Setup skeleton: a pointer section where sessions start when the project files go into a subfolder.
- Grill skeleton: own-words points are asked without a ➡️ line; five questions per round; domain terms glossed.
- `/draft-skill`: shipped scripts get a `--selftest` against the shipped templates; new check `selftest` in `check_skillset.py` (core 0.2.4).
- `LANGUAGE.md`: the case of a skillset in one language whose projects use another (verbatim keys, glossed values).
- `/map-sources` tests the query a skill will run, not the landing page.
- `/dry-run` reports evidence and fix for every finding, modes not run, and questions per skill against the persona's time.
- Core 0.2.4: `render_canvas.py` compares decisions with the later of the canvas `Version` and the file's last git commit, so the "newer than the canvas" badge stays honest when a skill forgets to bump `Version`; `check_skillset.py` gains the `selftest` check.

## 0.1.0 (2026-11-23)

First release, after building the Agentic Business Model Canvas with the builder and a recap of Agentic Course Creation. Core 0.2.3.

- Core 0.2.3: `show-canvas` uses `python` or `py` on Windows, where `python3` may open the Microsoft Store.
- Core 0.2.2: `show-canvas` falls back to showing the canvas as text when Python is missing (found in a course walk-through: Python is not on a fresh Windows machine).
- Core 0.2.1: the Pages workflow runs only in public repositories.
- Core 0.2.0: a website for every skillset – `scripts/build_site.py` assembles README, course, canvas guide (printed and interactive blank canvas) and docs for MkDocs Material; `.github/workflows/pages.yml` builds and deploys it on GitHub Pages. Note: Material for MkDocs reaches end of life in May 2027 (successor: Zensical).
- Core 0.1.5: more built-in agent commands (OpenCode `/connect`, `/models`; Claude Code `/doctor`, `/reload-plugins` …) are not reported as missing skills.
- Core 0.1.4: `check_skillset.py` skips folders listed in the optional `AGENTS.md` line `- Other skillsets in:` (e.g. a course planned with Agentic Course Creation inside a skillset repo).
- Core 0.1.3: `check_skillset.py` ignores agent built-in commands (`/mcp`, `/help` …) and placeholders (`/command`) in skill references.
- `core_sync.py init` records files that already exist in the target as *adopt*, so `record` and `skip` work on them (found when adopting the core in Agentic Course Creation).
- Role skeletons carry four patterns from the first dry run of a built skillset: own words before suggestions, input pasted in chat, approval in small steps, a commit offer at the end of every writing skill. `setup` creates `CLAUDE.md` with `@AGENTS.md`.
- Skillsets can carry a self-study course in `course/` (built with Agentic Course Creation from dry-run material) and publish a site, GitHub Pages by default: new questions in `/setup-skillset` (F. Site) and `/grill-practice` (how users learn), new checks in `skillset-conventions/CHECKS.md` and `/review-skillset`; `/dry-run` keeps its artefacts as worked example.
- Core 0.1.2: `render_canvas.py --print` shrinks a long subtitle so it no longer runs into the header fields.
- `/setup-skillset` prints the exact `gh repo create` command when the session cannot create the repository itself.
- First draft: Skillset Canvas (guide, printed SVG and PDF, template), process, principles, eleven user-invoked skills, two reference skills (`skillset-conventions` with role catalogue and skeletons, `skillset-core`) and the maintainer skill `release-skillset`.
- Core 0.1.1: `render_canvas.py` (from Agentic Data Science and Agentic Course Creation, unchanged HTML output) gains `--print`/`--pdf` for the printed A4 canvas, `print:` prompt lines, labels in English and German (`--lang`) and owner labels from the canvas's own legend; new `check_skillset.py`; `core_sync.py` with a lock file for verbatim and adapted core files.
