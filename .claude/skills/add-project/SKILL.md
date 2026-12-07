---
name: add-project
description: Onboard a new codebase, manuscript, or knowledge doc into projects/. Decide placement, clone, build it, and write a project skill capturing setup, usage, and gotchas. Use when given a git URL for a new project that should live under projects/.
user-invocable: true
disable-model-invocation: false
---

# add-project

Meta-skill for onboarding a new project. Given a git URL, decide where it
lives under `projects/<project>/<resource>/`, clone it, build it, and write
(or extend) a project skill.

## Layout

The pattern is `projects/<project>/<resource>/` where:

- **project** — a topic name. May contain multiple resources.
- **resource** — a codebase, a manuscript, or a knowledge doc.

A single-resource project repeats the name (`projects/tennisbot/tennisbot/`). A
multi-resource project groups siblings under one topic: a codebase and its paper,
a monorepo and its supporting repos, a manuscript and its infra.

`projects/` is gitignored at the workspace level. Each resource may be its own git repo.

## Input

A single git URL. Code repos, manuscript LaTeX repos, knowledge docs all follow this convention. Collaborators come from conversation context.

## Workflow

### 1. Decide placement

Pick one of:

- **Add a resource to an existing project** — search `projects/` and `.claude/skills/` for an adjacent topic (paper sibling for an existing codebase, follow-up work, shared collaborators). The new resource joins the existing project skill rather than getting its own.
- **New project** — when the topic is new. Project name = topic, not repo. Resource path becomes `projects/<topic>/<repo>/`.

State the inferred placement and confirm with the user before cloning.

### 2. Clone

```bash
mkdir -p projects/<project>
cd projects/<project>
git clone <url>                      # or `git clone --recurse-submodules <url>` if .gitmodules exists
```

### 3. Explore and build

Keep the workspace and cloned code outside iCloud (normally `~/workspace`).
Selected directories containing non-text documents, such as slide decks, posters,
and paperwork, can live under `~/Documents/WorkspaceAssets/` with directory links
into the local project. Do not link individual files. Keep text-only plans and
notes committed in the private wiki. Use
`bootstrap/document-links.json` for the selected paths and document
`python3 bootstrap/link_documents.py <project> --apply` in that project's skill.
Run it after cloning. The helper skips unavailable iCloud Documents targets and
refuses to replace local files. Select assets explicitly; do not sync scratch,
Git repositories, environments, credentials, or reproducible datasets this way.

Read the repo before running anything: `README.md`, dep manifests, `.python-version`, `.gitmodules`, `.env.example`.

For Python projects: `uv venv` (with `--python <version>` if pinned), activate, `uv pip install -e .` or `-r requirements.txt`. **Never use system pip or `python -m venv`.**

Run any verification the README mentions. Capture every error encountered as a candidate gotcha.

### 4. Write the skill

**Skill name = project name** (so all resources of one project share one skill).

Path: `.claude/skills/<project>/SKILL.md`.

If the project has many resources and one skill would be unwieldy, use the
umbrella pattern: keep `<project>/SKILL.md` as a light router carrying the
frontmatter, the resource map, and a "read this one when" line per resource, and
put the per-resource detail in `<project>/<resource>/SKILL.md` with no
frontmatter. Only the umbrella is discoverable and `/`-invocable; sub-docs are
reached by reading their path, so the umbrella must name those paths.

Template:

```markdown
---
name: <project>
description: <one paragraph; specific enough to trigger the skill when relevant. Mention collaborators if relevant.>
user-invocable: true
disable-model-invocation: false
---

# <Project Name>

<1–3 sentences: what the project is and why it exists.>

- **Resources:**
  - <repo url> → `projects/<project>/<resource>/` (codebase | manuscript | knowledge doc)
  - <repo url> → `projects/<project>/<resource>/`
- **Submodules (if any):** <name> → <url> (branch `<branch>`)
- **Collaborators:** <names>
- **External:** <papers, dashboards, web viz>

## Clone & Setup (new machine)

<Concrete copy-pasteable commands. If fully covered by the project README, write "See project README.md" and only document additional steps (env vars, credentials, data sync).>

## Usage

<Document obvious entry points: CLI commands, scripts, notebooks. Skip entirely for reference-only projects.>

## Gotchas

<Bullet every non-obvious thing: Python version pins, submodule branches, install order dependencies, env vars with silent failure modes, flaky tests. Explain WHY, not just what.>
```

Manuscript-only or review repos: setup is usually `pdflatex main.tex` or similar. Drop the Usage section.

### 5. Check discoverability

There is no project index in CLAUDE.md — the skill's `description` is how the
project gets found, so it carries the whole burden. Make it specific enough to
trigger on the terms the user will actually say (repo names, tool names,
collaborator names, the task, not just the topic).

Only touch CLAUDE.md if the project changes a workspace-level convention.

## Conventions

- `uv` for every Python venv. Never `pip`, never `python -m venv`.
- Skill name = project name. Paper + code under one project share one skill.
- `projects/` is gitignored at the workspace level — the cloned repo isn't committed back to the workspace. Setup must always be reproducible from the skill alone.
- Document setup issues as gotchas the moment they happen. They're easy to forget once the project is running.
- Don't invent gotchas. If setup was uneventful, the Gotchas section can be empty or omitted.
