# workspace

A workspace template for working across independent projects with Claude Code
or Codex. Shared guidance and skills live here; each project's code and history
stay in its own repository.

AGENTS.md is the shared workspace guidance for Codex and Claude Code. CLAUDE.md
is a relative symlink to it. Edit AGENTS.md; keep the symlink instead of a second
copy.

## Workflow

```mermaid
flowchart LR
    A[Repository URL] --> B[Add Project]
    B --> C[Local project and setup skill]
    C --> D[Work and verify]
    D --> E[Improve]
    E --> F[Shared rules and project docs]
    F --> D
```

1. Add Project clones a repository, checks setup, and records what future
   sessions need in a project skill.
2. Work in the project and verify the result. Keep one session HANDOFF.md under
   scratch/YYYY-MM-DD-short-purpose/ with the goal, decisions, status, evidence,
   and next action.
3. Run Improve to put durable lessons in shared guidance, project skills, and
   project docs. Review, commit, and push changes in the repository that owns them.

## First-time install

### 1. Prerequisites

The commands below use a macOS, Linux, or WSL shell. This repository uses relative
symbolic links; Windows users can clone and run the workspace inside WSL.

Install [Git](https://git-scm.com/downloads) and
[GitHub CLI](https://cli.github.com/). Install
[Node.js and npm](https://nodejs.org/en/download) if a project needs them.
Use uv for Python project environments:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

### 2. Choose an agent

Install either Claude Code or Codex. You can use both with the same guidance and
skills. Open a new terminal after installation if the command is not found.

Claude Code, using the [official installer](https://code.claude.com/docs/en/setup):

```bash
curl -fsSL https://claude.ai/install.sh | bash
claude --version
```

Codex, using the [official installer](https://learn.chatgpt.com/docs/codex/cli):

```bash
curl -fsSL https://chatgpt.com/codex/install.sh | sh
codex --version
```

Each version command should print the installed version. On first launch,
follow your chosen agent's sign-in prompts using your own account.

### 3. Create and clone your workspace

Select Use this template on GitHub to create your own repository, for example
workspace. Choose private visibility if you will store private project context.
Only people with access can use a private template.

Replace YOUR-ACCOUNT and the repository name below with your own values:

```bash
git clone https://github.com/YOUR-ACCOUNT/workspace.git "$HOME/workspace"
cd "$HOME/workspace"
```

Set your own Git identity for this repository if needed:

```bash
git config user.name 'Your Name'
git config user.email 'you@example.com'
```

Review AGENTS.md and adapt its audience, tool checks, and working preferences to
your own projects. Start your chosen agent from the workspace root so it can
find the shared guidance and skills.

### 4. Set up your first project

Start Claude Code:

```bash
claude
```

Or start Codex:

```bash
codex
```

In Claude Code, enter:

```text
/add-project <git-url>
```

In Codex, enter:

```text
$add-project <git-url>
```

Replace <git-url> with a repository you want to work on. Add Project decides
placement under projects/<project>/<resource>/, clones, builds, and writes a
project skill. No personal projects are included in this template.

The projects directory is gitignored. Each project is cloned and configured
separately via its skill. A later workspace clone restores the instructions;
use the project skills to restore the projects you need.

## Data storage

Use the [data-storage skill](.claude/skills/data-storage/SKILL.md) for large files
and non-code projects, including documents, presentations, and reports, as well
as datasets, checkpoints, and embeddings. Git holds code, configuration,
text-based project documentation, and small results.

The skill uses GCS by default. Remote storage can instead use Box, Dropbox,
Google Drive, iCloud storage, or another service that fits your project. Record
the chosen service, remote location, and access instructions in the project skill.
Configure your own GCP project and bucket only if you use the GCS workflow.

Invoke /data-storage in Claude Code or $data-storage in Codex. This skill does
not require a GCP account just to clone or use the workspace for code-only work.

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

## License

This template uses the [MIT license](LICENSE). Repositories you add keep their
own licenses.
