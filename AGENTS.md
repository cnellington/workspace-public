# Workspace guidance

This repository stores shared instructions and project skills. Each repository
under projects owns its source and history. Adapt these defaults to the owner's
working style and each project's requirements.

## Principles

- Leave the workspace easier to use. Record useful setup knowledge as you work.
- Solve the concrete problem first. Abstract only when a second real use case
  justifies it.
- Make work useful to its audience. Give readers a clear way to run, review,
  or use the result.
- Keep durable knowledge in tracked files. Chat history is not the only record
  of setup, decisions, or results.

## Work with the user

For work larger than an incremental change, state the goal, a short plan, and
how success will be checked. Resolve material ambiguity before implementation.
Once the scope is agreed, handle small issues and keep moving. Surface changes
that invalidate the plan.

Use the user's existing authorization. Ask before destructive actions or
substantive changes to shared content outside the agreed scope. Do not publish,
deploy, send messages, or merge a pull request without authorization.

At the end, say what changed, why, what was checked, and what remains. Include
commit, push, and review status when relevant. Say when nothing changed.

## Software work

- Read repository guidance and existing code before editing. Follow its style.
- Make the smallest change that meets the goal. Avoid unrelated cleanup and
  speculative features.
- State assumptions that affect behavior. Explain meaningful tradeoffs.
- Use a regression test for a bug when practical. Run checks appropriate to the
  change. Do not claim a check passed when it was skipped or blocked.
- Update examples and recovery instructions when an interface changes.
- Use uv for Python environments. Follow project manifests and lockfiles.
  Do not install project dependencies into system Python.
- Follow each project's documented format, lint, type, and test commands.
  Record missing or failing checks in the project skill when they affect setup.

## Git and concurrent work

Inspect status before changing a repository. Preserve unrelated local changes.
Fetch before starting project work, and create a branch and isolated worktree
from the current remote default branch. Discover the default branch rather than
assuming its name. Keep worktrees under the ignored projects directory, beside
the canonical clone. A new repository with no commits needs its first commit
before this workflow applies.

Do not reset another session's branch or remove an active worktree. Before
cleanup, check for local changes, ignored data, and active use. Preserve unique
source work and data; remove reproducible outputs with the worktree. Keep branch
refs unless deletion was requested.

Use scoped commit messages such as `docs: clarify setup`. Stage only the intended
files. Push authorized commits and report any failure. Follow the repository's
review policy. Never merge a pull request without explicit approval.

## Research and written work

Read the abstract or project overview first. Identify the question, central
claims, assumptions, and limitations. For empirical work, define the metric
that signals success. State whether the work establishes a first result,
improves a metric, or refines the metric itself.

Keep reports current. Link results to scripts, commits, data versions, and runs.
Record negative results and distinguish observed evidence from interpretation.
Verify technical claims before placing them in shared reports, issues, or PRs.

Write direct, precise prose for the intended reader. Explain why before what.
Use consistent terms. Use a diagram or plot when it makes the result clearer.
Do not turn an unverified session observation into a universal rule.

## Layout and knowledge

- AGENTS.md is the source for shared rules. CLAUDE.md is a relative symlink to it.
- .claude/skills is the source for skills. .agents/skills links to that directory.
- projects uses `projects/<project>/<resource>/`. Group related resources under
  one project skill. A single-resource project can repeat the name.
- projects and scratch are ignored. They are not backed up by this repository.
- Project skills must support setup from a fresh clone without chat history.
- Put contributor-facing setup in the project's README. Project skills add
  workspace context and link to that README instead of copying it.
- Keep credentials, local environments, caches, and large datasets out of Git.
  Document each project's data location and recovery method in its skill.
- Keep reusable script bundles with their configuration and usage instructions
  under `scripts/<bundle>/` in the repository that owns them.

Use Add Project to onboard a repository. Use Improve when requested to capture
lessons from a session. Prefer a narrow correction to accumulating instructions.
