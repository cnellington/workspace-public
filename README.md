# workspace

Caleb's personal workspace. Clone, install prerequisites, and pick which
projects to set up.

AGENTS.md is the shared workspace guidance for Codex and Claude Code. CLAUDE.md
is a relative symlink to it. Edit AGENTS.md; keep the symlink instead of a second
copy.

## First-time install

### 1. Prerequisites

```bash
# uv (Python env manager — used by every workspace project)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Claude Code (native installer)
curl -fsSL https://claude.ai/install.sh | bash

# Node.js + npm
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.4/install.sh | bash
export NVM_DIR="$HOME/.nvm" && . "$NVM_DIR/nvm.sh"
nvm install 24
```

Email and task workflows use the connected Gmail and Notion MCP integrations.

### 2. Clone

```bash
git clone git@github.com:cnellington/workspace.git "$HOME/workspace"
cd "$HOME/workspace"
```

### 2a. Configure git identity (if not already set globally)

```bash
git config --global user.name 'cnellington'
git config --global user.email 'caleb.n.ellington@gmail.com'
```

### 3. Set up projects

`projects/` is gitignored — each project is cloned and configured separately
via its skill. Start a Claude session inside `workspace/`:

```bash
claude
```

Then invoke the skill for any project you want active. Each documents its own
setup:

- `/checker-charlie` — automatic-baselines (bio-ML benchmark + paper)
- `/contextualized-virtual-screening` — LINCS L1000 + paper
- `/context-review` — Manubot review article
- `/phd-thesis` — dissertation and defense materials
- `/infrastructure` — GCE dev VM and infra tooling
- `/playground` — static web-game arcade on GitHub Pages
- `/tennisbot` — tennis court reservation bot
- `/wiki` — personal knowledge wiki

## Adding a new project

```
/add-project <git-url>
```

Decides placement under `projects/<project>/<resource>/`, clones, builds,
and writes a project skill.

## Local code and synced documents

Keep the workspace outside Desktop, Documents, and iCloud Drive. Git repositories,
worktrees, environments, caches, and generated datasets stay local. GitHub stores
committed and pushed code; local edits, untracked files, and stashes still need a
backup. Project data uses the storage service documented in its skill.

Selected directories containing non-text documents, such as slides, paperwork,
and posters, live under `~/Documents/WorkspaceAssets/`, using the same relative
paths as this workspace. Link directories only, never individual files. Keep
text-only plans and notes committed in the private wiki. The selected directories
are recorded in `bootstrap/document-links.json`. Scratch stays entirely local;
select any material to preserve manually before deleting it.

After cloning a project, preview its document links from the workspace root:

```bash
python3 bootstrap/link_documents.py phd-thesis
```

If the preview shows the intended paths, create the links:

```bash
python3 bootstrap/link_documents.py phd-thesis --apply
```

The other configured project is `virtual-screening`. Wiki notes live in its Git
repository and do not use document links. The helper
checks that Documents is the Mac's iCloud Documents folder. It skips missing
directories, rejects individual file targets, and never replaces an existing
file, folder, or different link. It does
not upload, download, move, or delete documents. On machines without iCloud,
code setup can continue; obtain required documents from a backup separately.
An existing link does not prove that its target has finished uploading.

Keep these machine-specific links out of project commits. When selecting
another document folder, move its real contents into WorkspaceAssets, add its
relative path to the manifest, and update the relevant project skill. Do not
include repositories, environments, caches, or credentials in that selection.

## Shared skills

`.claude/skills/` is the single source for workspace skills. `.agents/skills`
is a relative symlink to that directory so Codex and Claude Code read the same
files. Edit skills in the shared directory; do not replace the symlink with a
copy or run a text conversion over the skills. Product-specific commands and
paths must retain their actual names.

Explicit-only workflows live in the same directory as other skills. The
`improve` skill reviews the current session and updates workspace guidance.
Invoke it with `/improve` in Claude Code, or `$improve` (also available through
`/skills`) in Codex. Its `SKILL.md` sets `disable-model-invocation: true` for
Claude Code. In `agents/openai.yaml`, `allow_implicit_invocation: false` under
`policy` does the same for Codex. Neither tool selects it automatically.
