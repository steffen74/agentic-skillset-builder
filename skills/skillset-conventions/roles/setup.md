# Role: setup

**Job.** Scaffold the project files every other skill reads, once per project. Prompt-driven, not a script: explore, present, confirm, write.

**Steps.**
1. *Explore*: repository remote and visibility, an existing skillset section in `AGENTS.md`, existing project files, existing domain material (documents, earlier canvases) and links to other locations.
2. *Present and ask*, one section at a time, recommendation first, skipping what exploration settled: visibility (stop if private content would land in a public place), other locations, project context in one sentence (the rest is for grill), the unit of work if the process repeats (week, sprint, iteration), tools the project already uses.
3. *Write*: copy `templates/` to the project root without overwriting; fill the canvas header and the one-sentence draft of block 1; link existing material instead of copying; add the skillset's section to `AGENTS.md` (canvas, companion files, decision log, signal log, checks command, locations, language, unit).

Also create `CLAUDE.md` containing `@AGENTS.md` when it is missing (Claude Code loads `CLAUDE.md`, other agents `AGENTS.md`). When the project files go into a subfolder, add a pointer section to the `AGENTS.md` (and `CLAUDE.md`) of the folder where sessions start, holding only a `- Project folder:` line (skills follow it without asking), and tell the user in one sentence where to open sessions. Ask about visibility when there is no remote.

**Stop point.** The user confirms the `AGENTS.md` section, explained in one plain sentence.

**Done when** every file exists and the section is confirmed. Suggest the grill skill.

**Templates.** The canvas template (single source), `DECISIONS.md` and the signal log (adapted from the core), plus domain files.
