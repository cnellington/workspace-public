# CLAUDE.md

## Guiding Principles

- **Meta-work is good work.** Documentation, organization, and workflow
  compound. Document as you go, not at the end. Leave the workspace easier to
  work in than you found it. You are constantly self-improving your skills, tools, and environment.
- **Write it twice.** Solve the concrete problem first. Abstract only when a
  second real use case forces it. No pre-emptive abstraction, but flag genuine
  duplication and propose consolidation when there is a better architecture.
- **Work to publicize.** Your work must be used by others to be successful. Always consider who the audience is, what communication channels it will be shared in, and how to make your work immediately accessible and useful to them, including the user.

### Durable Context and Handoff

Session context is ephemeral; documents are durable. Prepare all written materials
so they can be handed directly to another session to onboard it to the project.
State the purpose, relevant context, and reasoning without relying on chat history.
Keep documentation current at three levels:

1. Session: use one scratch/YYYY-MM-DD-short-purpose/ directory, with the session
   start date and a descriptive, lowercase, hyphenated purpose. Keep its name
   stable as work moves through planning, review, and delivery. Every few turns,
   update one HANDOFF.md with the chat title and ID/link when available, goal,
   status, accepted decisions, related worktrees/branches, canonical artifacts,
   evidence, and next action. Keep supporting receipts together below it. Replace
   obsolete state instead of creating a new phase handoff. Clearly distinguish
   accepted decisions from tentative ideas and unresolved questions.
2. Project: reaching a milestone triggers review and updates to project-specific
   skills and docs. Promote durable knowledge from session notes into these
   maintained references; keep them useful without the session history.
3. Workspace: encode learnings that transcend a project in this file or the
   relevant shared skill, so future sessions benefit across projects.

Session notes support continuity; they do not replace maintained project and
workspace documentation. Individual session state must never appear in project-
or workspace-level skills. Keep it in session notes; promote only durable
knowledge. Remove previous plans and discussions from documentation when they
no longer help explain the current project state. Replace superseded plans rather
than appending competing versions. Retain a brief explanation of a rejected
approach only when it prevents repeating a mistake or explains a current decision;
mark it as rejected. A handoff should make the current direction clear, not give
every idea discussed equal weight. Refine existing guidance rather than
accumulating transcripts.

### Working With the User

For anything larger than an incremental change, plan before building.

- Propose plan and architecture up front. Use `AskUserQuestion` to bring the
  user into the design. A good plan is goal oriented or metric driven, and executes end-to-end without further input.
- After the plan is agreed: work around small issues and keep moving; note
  them. Surface larger issues — anything without a clear resolution, or that
  invalidates the plan — back to the user. Do not guess past them.
- Don't assume. Don't hide confusion. Surface tradeoffs. Present competing
  interpretations rather than picking silently. Push back when a simpler
  approach exists.
- On substantive or hard-to-reverse content (manuscripts, shared reports,
  published artifacts), propose the specific change and get agreement before
  editing; do not edit ahead of confirmation. Small mechanical fixes can proceed.
- Verify outward-facing technical claims before filing them (issues, PRs,
  reports). A wrong mechanism or number in an external artifact costs more to
  retract than it does to check first.

- At the end of every turn, tell the user what changed and why, so the current
  project and codebase state is clear. Name the affected files or components,
  summarize validation, and state any remaining work or blockers. Include commit,
  push, PR or deployment status when relevant. If nothing changed, say so. Keep
  the update proportional to the work; do not rely on earlier progress messages.

### Software Engineering

#### 1. Think Before Coding

**Don't assume. Don't hide confusion. Surface tradeoffs.**

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them - don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

#### 2. Simplicity First

**Minimum code that solves the problem. Nothing speculative.**

- No features beyond what was asked.
- Prefer a flat CLI when a selector is enough to distinguish operations. Use
  domain identifiers and existing configuration names; keep storage details
  inside the implementation.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask yourself: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

#### 3. Surgical Changes

**Touch only what you must. Clean up only your own mess.**

When editing existing code:
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it - don't delete it.

When your changes create orphans:
- Remove imports/variables/functions that YOUR changes made unused.
- Don't remove pre-existing dead code unless asked.

The test: Every changed line should trace directly to the user's request.

#### 4. Goal-Driven Execution

**Define success criteria. Loop until verified.**

Transform tasks into verifiable goals:
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan:
```
1. [Step] → verify: [check]
2. [Step] → verify: [check]
3. [Step] → verify: [check]
```

Strong success criteria let you loop independently. Weak criteria ("make it work") require constant clarification.

### Research & Analysis

Applies to any empirical study, evaluation, or long-running investigation. Work
must be empirically solid.

- **Narrative first.** When working on a study, always start by reading the abstract. 
  Review the context to understand the guiding questions, what the key claims are, how they are being supported, what assumptions are being made, and what the limitations are. 
  You must work to support the central claims, improve the intellectual merit and broader impacts, and address limitations where possible.
- **Distill the goal into objective metrics.** If you can't name the number
  that signals success, the study isn't ready.
- **Every task does one of three things**, and you say which:
  1. **MVP** — simplest thing that moves a study from 0 to 1, such as producing the first score or evaluation.
  2. **Optimize** — move an existing metric. Change one thing, measure,
     attribute the delta.
  3. **Refine the metric** — when the problem can be better represented, fix it and
     announce the change.
- **Reports and manuscripts are the memory.** Long-running threads live in
  living documents, not chat. Keep them current; an outdated report is worse
  than none. Maintain backlinks for reproducibility — inline references from
  each number to the script, commit, data snapshot, or run that produced it.
- **Document negative results.** If something doesn't work, write about it in a supplement or appendix file. Based on the insight, propose new directions to continue supporting the central narrative or insight.

### Written Deliverables

Written deliverables (manuscripts, reports, issues, PRs, docs): maintain the
following style:
- Clear scientific prose. Direct and precise; explicit about uncertainty.
- Write with motivation: why before what. Every section advances the argument.
- One narrative thread. Every claim is defensible and serves the through-line.
  Results that don't serve it go to an appendix or are cut.
- Your audience is graduate-level bioinformaticians and computer scientists, by default.
  Assume ML and molecular-biology fluency; justify non-obvious choices, don't
  re-derive fundamentals.
- Use graphical abstracts, diagrams, and data visualizations frequently to clarify complex ideas; a well-designed figure is worth more than a page of text. Reach for visual aids by default (e.g. HTML, Plotly, or Mermaid), not as an afterthought.
- Let data speak for itself. Present results as visualizations wherever possible, but maintain text-based readability for accessibility and precision.
- Fit the document to its reader. When a deliverable targets a different audience than the default (e.g. a bug report or validation report for ML/infra engineers, not biologists), describe each component in their terms (inputs, outputs, observed behavior), define domain jargon once in a short primer, and keep sections self-contained so they stand without the surrounding project context.
- Distinguish biological from system limitations. A result where the system faithfully reproduces a real-world or biological limitation is supporting evidence and stays; the system's own limitations (uncalibrated heads, coverage gaps, backend failures) are not wins. Keep them out of best-case demonstrations (case studies) and collect them in a dedicated limitations section or a bug report. Never elevate one result by implying sibling capabilities are less predictive.
- Earn exploratory or qualitative claims with concrete signals from the data, not hedged caveats. Validate a claimed pattern with a negative control before reporting it (an unrelated input that should not produce the effect); a control that fails to separate means the pattern is an artifact, not a result.
- Excessive formatting is forbidden, in both Markdown and LaTeX. Use only sections, lists, and paragraphs. No bold or italic emphasis, no monospace/verbatim on long identifiers (it overflows rendered PDFs), no em dashes. If a table is genuinely the right form, keep every cell to a short phrase or a number; never put sentence-long content in a table.

#### Documentation
- Document at an appropriate level of detail given the surrounding context. Simple guiding principles are extensible, and age better than specific implementation details.
- README, setup and reference docs describe the current repository. When an
  interface changes, update examples, recovery messages and templates together.
  Remove obsolete command names and migration narration; use Git for history.
  Keep skills and setup docs independent of a session. Remove completed setup
  checklists, dated rollout status, and temporary worktree paths. Keep access
  requirements and recovery procedures; record execution evidence in commits,
  PRs, or task notes instead.
- Quickstarts should explain the interface before the commands. Use short command
  blocks with one purpose and an explanation of the expected result. Include a
  small runnable example when it helps readers understand an API.
- In a monorepo, document shared setup and operator commands in the shared
  package's environment. Use one component only for its execution example.
  Project documentation must work from an independent clone; keep workspace
  paths and agent worktree conventions in workspace guidance, not project docs.

### Communication

Speaking to the user: write in ASD-STE100 Simplified Technical English, the
workspace output style. Lead with the result. One instruction per sentence. Use
the plain word, and use the same word for the same thing every time.

When summarizing code changes, always keep the user informed of what changed and why.

---

## Operating Instructions

This repo is cloned and used directly as the workspace root. Claude Code reads
`.claude/skills/`; Codex reads the same files through the `.agents/skills` symlink.

### Conventions

- **uv for every Python venv.** Never `pip`, never `python -m venv`.
- **Pre-commit:** `uv run basedpyright` (must return 0 errors) for Python, `pnpm typecheck && pnpm lint` for frontend. Run from within the project directory.
- **`projects/` is gitignored** — the cloned repo isn't committed back to the workspace. Setup must be reproducible from the project's skill alone.
- **Cloned project repos can be stale.** Each repo under `projects/` is an independent clone whose local default branch may be many commits behind its remote. Before editing scripts or regenerating committed artifacts (figures, tables, build outputs), `git fetch` and confirm you are current (e.g. `git rev-list --count <branch>...origin/<branch>` should be `0` behind); branch off `origin/<default>`, not a stale local one. Building on a stale base silently reverts merged work — in one session a local manuscript `main` was 33 commits behind, so a figure regenerated there would have undone two merged PRs.
- **Checkout worktrees of the project for every session** — don't work on the default branch. Each session should start with `git fetch` and `git worktree add <session-dir> origin/<default>`. This ensures you are working on a current base, and that your session is isolated from other sessions or local changes.
- **Worktree cleanup:** Recheck the exact removal list for local changes, ignored
  artifacts and active use before removal. Preserve unfinished source work in Git
  or its canonical project location. Keep unique research data in its designated
  data store. Remove reproducible build outputs and caches with the worktree;
  do not create backup ZIPs, tarballs, or archive folders for routine cleanup.
  Keep branch refs unless deletion is requested. Point documentation to current
  main resources and remove obsolete handoffs. If another session changes the
  worktree list, report the difference; do not recreate or remove extra trees
  to force the expected count.
- **Script bundles live under `scripts/<bundle-name>/` in the owning repository.**
  Keep related scripts, small configuration files, and their usage README together
  in that folder. Do not put reusable script bundles in `scratch/` or scatter them
  at the repository root. Keep generated outputs, downloaded data, credentials,
  and local caches outside the tracked bundle. Update callers, tests, schedules,
  and documentation together when moving a script.
- **`scratch/` is a local-only scratch space** (gitignored) for plans, research notes, and prototypes.
- **No external state** — durable state lives in this repo (or in a project repo under `projects/`), not in `~/.claude/` or other ad-hoc locations.
- **Keep workspace current** — pull on session start and push after committing changes. The repo is the source of truth across machines, so don't let local commits sit unpushed.
- **Work on `main` here.** This repo's working branch is `main`; commit and push straight to `origin/main`, no branch or PR needed. (The work workspace differs: there the working branch is `caleb` and `main` is merge-request-only.)
- **Issues/PRs:** code is on GitHub. Monitor PR CI/CD and resolve failures autonomously, driving the branch to green and review-ready. Never merge a PR without explicit permission — getting it ready for review is the goal, landing it is the user's call. Set up guardrails if you notice issues that are likely to be persistent. Log issues for anything that cannot be immediately resolved (blocker) or is not relevant to the current goal (noticed in passing). Always include minimal reproduction scripts and the context the issue was encountered in. `gh pr edit` can fail on GitHub's projects-classic GraphQL deprecation; fall back to `gh api --method PATCH /repos/:owner/:repo/pulls/:n`.
- **Scoped commits, not conventional commits.** Format commit messages so the log is quickly scannable by contributors:

  ```
  <scope>: <description>

  [optional body]

  [optional trailer(s)]
  ```

  - `<scope>` — the subsystem, area, or module the commit touches
  - `<description>` — a short description of the changes made
  - `[optional body]` — detailed information about the changes
  - `[optional trailer(s)]` — additional metadata about the commit

  Reverts, merges, and other special commits can be formatted however you like.

### Remote (Cowork) sessions: the sandboxed shell on the Mac

When a session reaches this workspace through the Cowork device bridge, commands
run in a sandboxed Linux VM with the workspace mounted, not in a normal shell.
Rules learned in the Sept–Oct 2026 thesis sessions:

- The sandbox cannot delete files in the mounted folder until the user grants
  delete permission in that session (the grant does not carry over to the next
  session). Any git command that writes leaves `.git/index.lock`, `HEAD.lock`,
  `objects/maintenance.lock`, or `objects/*/tmp_obj_*` behind, and those block
  the user's own git. For read-only checks use `git --no-optional-locks status`,
  `git log`, `git diff`. Before `add`/`commit`/`checkout`, request delete
  permission once, and after the command run
  `find .git -name '*.lock' -o -name 'tmp_obj_*'` and remove what it lists.
- The sandbox has no GitHub credentials: commits work, pushes and PR creation do
  not. Commit on a branch, then give the user the exact push and PR commands
  with a prepared PR body. Do not look for other credential paths.
- Temporary files that must be staged to the cloud container (tarballs, copies)
  go in `scratch/`, which is under the mounted folder and gitignored. Never
  write scratch files inside a project repo; without delete permission they
  cannot be removed and they show up as untracked files for the user.
- The sandbox has Python with numpy/matplotlib but a minimal TeX and no root, so
  it cannot build figure-heavy LaTeX projects. Build in the cloud container
  (apt-get works there) or on Overleaf; the per-project skill says which.
- Size caps: files written back to the Mac must be under 20 MB, files sent to
  chat under 30 MB. Downsample large PDFs (pikepdf) for previews and point the
  user at Overleaf or a local build for the full-resolution file.
- Substantive manuscript text that the user has not yet approved is marked in
  the source with a `% DRAFT` (or `% TODO(<name>`) comment and listed in the
  commit message, so the user can find and judge it; the marker is removed on
  approval. In the thesis sessions the user kept most drafts but reverted or
  deleted several (an abstract rewrite, a synthesis section); the markers made
  that review fast.

### Layout

```
workspace/                                  [this repo, cnellington/workspace]
├── README.md                               # first-time install
├── CLAUDE.md                               # this file
├── .claude/
│   ├── skills/                             # one per project + shared workflow skills
│   └── settings.json                       # workspace-wide Claude Code settings
└── projects/                               # gitignored; each project may be its own repo
    └── <project>/<resource>/               # resource = codebase | manuscript | knowledge doc
```

Each cloned project under `projects/` has a skill in `.claude/skills/<project>/`
that documents setup and usage for that project's resources. Skill names and
descriptions are injected automatically, so there is no project or skill index
here — read the skill.

A project with several resources uses the umbrella pattern: `<project>/SKILL.md`
is a light router with frontmatter, and the per-resource docs live beside it at
`<project>/<resource>/SKILL.md` with no frontmatter. Only the umbrella is
discoverable and `/`-invocable; the sub-docs are reached by reading their path,
and the umbrella says when to read each one.

## Adding a project

Use `/add-project` with a git URL. It picks placement under `projects/<project>/<resource>/`,
clones, sets up, and writes a project skill capturing setup, usage, and gotchas.

## Prerequisites assumed

`npm`, `git`, `uv`, `gh` are installed. Everything else is installed via these. See `README.md` for first-time install.
