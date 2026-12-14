# Role catalogue

Every skill of a skillset plays one role. The skeleton file of a role gives its job, what it reads, its steps, its stop point and its completion criterion; the domain fills in the content. Sibling examples are skills from [Agentic Data Science](https://github.com/steffen74/agentic-data-science) (DS) and [Agentic Course Creation](https://github.com/steffen74/agentic-course-creation) (CC).

| Role | Skeleton | Invoked by | Required | Sibling examples | Adapted from (Matt Pocock) |
|---|---|---|---|---|---|
| setup | [setup.md](setup.md) | user | yes | `setup-ds-project`, `setup-course` | `setup-matt-pocock-skills` |
| router | [router.md](router.md) | user | yes | `ask-ds`, `ask-course` | `ask-matt` |
| show-canvas | core (`skillset-core`) | user | yes | `show-canvas` | – |
| grill | [grill.md](grill.md) | user | yes | `grill-question`, `grill-course` | `grilling`, `grill-with-docs` |
| inventory | [inventory.md](inventory.md) | user | when the agent can collect facts | `explore-data`, `map-resources` | – |
| plan | [plan.md](plan.md) | user | yes | `to-analysis-plan`, `to-course-plan` | `to-spec` |
| produce | [produce.md](produce.md) | user | one or more | `implement-experiment`, `draft-unit`, `to-memo`, `to-slides` | `tdd`, `implement` |
| walk-through | [walk-through.md](walk-through.md) | user | when a persona can try the result | `walk-through` | – |
| review | [review.md](review.md) | user | yes | `review-results`, `review-unit` | `code-review` |
| diagnose | [diagnose.md](diagnose.md) | user | optional | `diagnose-surprise` | `diagnosing-bugs` |
| retro | [retro.md](retro.md) | user | yes | `ds-retro`, `course-retro` | `retro` |
| checks reference | [reference-checks.md](reference-checks.md) | model | yes | `data-checks`, `course-checks` | – |
| boundary reference | [reference-boundary.md](reference-boundary.md) | model | yes | `leakage`, `assumed-knowledge` | – |

Common to all user-invoked roles: locate the project folder first (the folder whose `AGENTS.md` has the skillset's section: the current folder or one of its direct subfolders; a section that holds only a pointer line such as `- Project folder:` is followed without asking; ask only when two folders hold a full section; none: suggest the setup skill); read the canvas and the project files named in that section; never re-ask what is written down; end every step on a completion criterion; log every decision the user owns. Every skill that writes project files ends by running the project's check script and reporting the result, before the commit offer. Six patterns every skillset needs (the first four found in the first dry run of the Agentic Business Model Canvas, where a weak persona nodded along; the last two in the first dry run of Agentic Funding Proposals, where the user was not the decider):

- **Own words first.** For content the user owns (a problem statement, a goal, a vision, a recommendation), ask for the user's words before offering a suggestion; when the user adopts the agent's wording unchanged, log that in the decision log. A ➡️ recommendation that is accepted with "ok" otherwise becomes the content.
- **Input in chat.** Users paste notes, results or data into the chat instead of the file the skill expects. A skill that reads a project file says what to do then: copy the input verbatim into the file, in the expected format, and confirm the mapping.
- **Approval in small steps.** Show at most about five items per approval; the consequential ones first. A blanket "ok" never approves a consequential change (one that turns an assumption into a fact, releases something, or changes a status); ask for those one by one. An answer that names every item explicitly counts as individual approval; ask one by one only for what the user changes.
- **Commit at the end.** Every skill that writes project files ends by offering a commit (when the project uses git), so later skills can rely on the history (for example, that a threshold was set before a result).
- **Forward, don't ask.** A decision the project's `AGENTS.md` section gives to someone other than the user (a lead, a team, a client) is never put to the user. Draft the question in one sentence, add it to *Open questions* with owner and date, mark the point *waiting on <owner>*, and continue. Forwarded items accumulate in one file per owner, an outbox the project keeps (for example `sources/outbox/<date>-to-<owner>.md`). The file carries a status (*open*, *sent <date>*): a skill appends only to an open file of that owner and offers it once at its end, naming how much it grew since the user last saw it; recording the sent date closes the file, and the next item opens a new one. One vocabulary for item statuses: *drafted* (in an open file or not yet written), *forwarded <date>* (the file to another owner was sent), *sent <date>* (the question reached its final recipient), *answered*. The router reminds after a set time; the user's own team is an owner category with a due date.
- **Output edited elsewhere.** When the artefact an outcome judges is finished or submitted outside the project (a shared document, a portal), a skill records the handover, captures the submitted version (file, date, hash), and imports changes back before anything is judged; the check report names the version it judged. The skill map names the event that triggers the capture (a deadline, a letter from outside) and the router row that fires on it.
