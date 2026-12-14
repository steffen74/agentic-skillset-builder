# Signals

Everything that shows how the work is going: dry runs and checks before something counts, and what happened after. Newest first. The retro skill turns signals into fixes, checks and rules.

## 2026-12-14 · role catalogue, forward pattern, core · dry run (Agentic Funding Proposals, targeted replay 2026-12-14c)

- **What happened:** the replay after the second retro left four blockers, three of them traced to the builder: writing skills end with a commit offer but never run the project's checks, so a skill that replaces a claim ID left the project failing; the outbox pattern named the file but not its states, so a sent file kept growing with items nobody delivered and *sent* was ambiguous; the renderer (core 0.2.5) counted any block mentioning "waiting on" as waiting, so a partner's canvas showed 8 of 11 blocks waiting.
- **Who:** maintainer's retro session, personas lead, partner, contributor
- **Severity:** blocker
- **Status:** fixed in this branch (`retro-funding-proposals-2026-12-14c`): check-script rule in the role catalogue and the produce, review and retro skeletons; outbox states and one status vocabulary in the forward pattern; core 0.2.6 counts waiting only for blocks that hold nothing else and marks partly waiting blocks.

## 2026-12-14 · router, patterns, checks reference, core · dry run (Agentic Funding Proposals, second run, three personas)

- **What happened:** the second dry run of the funding-proposals skillset (135 findings, 8 blockers) traced seven causes to the builder: the folder rule's pointer section matched the rule itself; router rows tested file state, not who can fill the gap, so a contributor looped and a partner stalled on blocks waiting on the lead; the round-trip pattern named the artefact but not the event that triggers capturing it; the catalogue typed checks *automated* that the script did not implement; "one by one" approvals collided with an owner of many items; forwarded items had no file, so nothing accumulated or reminded; the canvas page counted waiting blocks as filled.
- **Who:** maintainer's retro session, personas lead, partner, contributor
- **Severity:** blocker (router loop, pointer section) · friction (the rest)
- **Status:** fixed in branch `retro-funding-proposals-2026-12-14b` (router skeleton, role catalogue patterns, `CHECKS.md`, `to-skill-map`, `dry-run`, core 0.2.5)

## 2026-12-14 · builder and core · dry run (Agentic Funding Proposals)

- **What happened:** the first dry run of the third skillset built with the builder (79 findings, 6 blockers) traced nine causes to the builder: (1) the canvas grammar knows person vs. agent but not *which* person, so a partner or contractor was asked the lead's decisions; (2) the setup skeleton assumes project root = session root, so files in a subfolder were not found; (3) no pattern for an artefact that is finished or submitted outside the project, so the check report judged a version nobody submitted; (4) a shipped check script was tested on hand-written files, not on the shipped templates, and passed silently; (5) the language rule knows one language per skillset, not projects in another language; (6) the grill skeleton demands a ➡️ line under every question and own words first at once; (7) the plan skeleton stops only on empty blocks, so blocks full of open questions passed; (8) `/map-sources` tested that a database's page loads, not that its search works by tool; (9) `/dry-run` did not count questions per skill against the persona's time, and a runner that could not write files dropped evidence and fixes. Core: no skill in any skillset bumps the canvas `Version`, so the renderer flagged every decision as newer.
- **Who:** maintainer's retro of Agentic Funding Proposals (`design/retro-2026-12-14.md` there)
- **Severity:** blocker (1, 3, 4) · friction (the rest)
- **Status:** fixed in branch `retro-funding-proposals-2026-12-14` (role catalogue, skeletons, `/grill-practice`, `/to-skill-map`, `/draft-skill`, `/map-sources`, `/dry-run`, `LANGUAGE.md`, `CHECKS.md`; core 0.2.4)

## 2026-11-22 · core · design-canvas (Agentic Business Model Canvas)

- **What happened:** The printed canvas of the first skillset built with the builder had a subtitle running into the header field lines, and a long block title shrunk to 11 px.
- **Who:** maintainer, reviewing the printed canvas as `/design-canvas` asks
- **Severity:** friction
- **Status:** subtitle fixed in core 0.1.2; long block titles stay the skillset's job (shorten the name), as `/design-canvas` says

## 2026-11-21 · setup-skillset · session

- **What happened:** `gh repo create` was refused in a cloud session that may only reach repositories already attached to it. The maintainer had to ask for the exact command, and expects to need it every time.
- **Who:** maintainer, setting up the builder and the Agentic Business Model Canvas skillset
- **Severity:** friction
- **Status:** fixed in `setup-skillset` (prints the exact `gh repo create` command for an empty repository, plus the github.com/new alternative)

## 2026-11-21 · core · dry run (smoke test)

- **What happened:** In a scaffolded test skillset, `check_skillset.py` failed `skill-refs`: `design/`, `AGENTS.md` and the release skill refer to builder skills (`/dry-run`, `/sync-core`, `/setup-skillset`), which are not skills of the skillset itself.
- **Who:** smoke test of setup → core init → German canvas → print → checks
- **Severity:** blocker (every new skillset would fail its checks)
- **Status:** fixed in core 0.1.1 (`check_skillset.py` accepts builder skill names); the update path of `core_sync.py` (status → apply) was exercised on the test skillset.

## 2026-11-21 · core · check

- **What happened:** The first printed canvas rendered a long block title ("7 Process and stop points") over its owner badge.
- **Who:** maintainer, reviewing the printed Skillset Canvas
- **Severity:** friction
- **Status:** fixed in `render_canvas.py` (title shrinks to fit); the screenshot review stays a step of `/design-canvas`.
