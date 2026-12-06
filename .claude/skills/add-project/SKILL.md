---
name: add-project
description: Onboard a repository into this workspace by cloning it under projects, verifying setup, and writing a project skill. Use when adding a codebase, manuscript, or knowledge repository.
---

# Add Project

Turn a repository URL into a local project with enough recorded knowledge for
another person or session to set it up from scratch.

## Choose placement

Read the workspace guidance. Inspect existing projects and project skills for a
related topic. Use `projects/<project>/<resource>/`: the project is a topic and
the resource is a repository. A single-resource project can repeat the name.
Code and a related manuscript share a project and its skill.

State the chosen location. Follow placement already authorized by the user;
ask only when the choice is ambiguous or changes an existing project layout.

## Clone and inspect

Clone the supplied URL into that location. If it already exists, inspect its
remote and status before reusing it. Do not overwrite files or reset local work.
Inspect README, repository instructions, dependency manifests, lockfiles,
submodule declarations, and environment examples before running setup.

Fetch the current remote default branch. If source edits are needed, use a
branch and separate worktree from that remote branch, following workspace
guidance. Keep the canonical clone as the stable location in setup docs.

## Set up and verify

Follow the repository's supported setup commands. Use uv for Python environments.
Honor pinned versions and lockfiles. Do not assume a language, build tool, cloud
provider, or data store from another project.

Run the documented build or a small, meaningful smoke check. Record the exact
checks and results. If access, dependencies, or data prevent verification,
describe what is blocked and how to resolve it. Do not invent a passing result
or treat a missing optional service as a reason to skip independent setup.

Record required environment variable names and how to obtain access, never
credential values. Keep data and generated outputs in their documented locations.

## Write the project skill

Create or update `.claude/skills/<project>/SKILL.md` at the workspace root.
Its name matches the project. Use a specific description containing the repo
names and tasks that should trigger it. Include only relevant sections:

```markdown
---
name: <project>
description: <What this project does and when to use this skill.>
---

# <Project>

<Purpose and the context needed to work on it.>

## Resources

- <Repository URL>: projects/<project>/<resource>/

## Setup

<Clone commands and a link to the repository README. Add only setup details
that the README does not cover, including access and data requirements.>

## Usage and checks

<Entry points and commands that verify the setup.>

## Gotchas

<Observed pitfalls and recovery steps. Omit this section if none are known.>
```

For a large multi-resource project, keep the main skill as a short router. Put
resource-specific instructions in sibling subdirectories with no frontmatter.
Link each file and say when to read it. Do not create a router for a small skill.

## Finish

Check that the recorded paths and links exist, the skill is available through
both shared skill paths, and setup can be followed without the current chat.
Keep persistent instructions about current behavior. Put run-specific evidence
in commits, task notes, or the final report.

Report the location, setup result, affected files, and any blockers. The cloned
project stays ignored by the workspace. Commit workspace guidance and project
source in their respective repositories, following the user's commit policy.
