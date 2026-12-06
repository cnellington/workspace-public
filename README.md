# Workspace

A workspace for people who work with AI agents across several projects. Keep
shared working rules and project setup knowledge in one Git repository. Keep
each project's code, documents, and history in its own repository.

Two skills connect the workflow: Add Project makes a repository usable from a
fresh machine. Improve turns lessons from real work into better instructions
for the next session.

```mermaid
flowchart LR
    A[Repository URL] --> B[Add Project]
    B --> C[Local project and setup skill]
    C --> D[Work and verify]
    D --> E[Improve]
    E --> F[Shared rules and project docs]
    F --> D
```

## Start your workspace

You need Git and either Claude Code or Codex. Install your chosen agent using
its [Claude Code setup guide](https://code.claude.com/docs/en/setup) or
[Codex guide](https://developers.openai.com/codex/quickstart/).
Install project tools when a project needs them. Python projects use
[uv](https://docs.astral.sh/uv/getting-started/installation/).

This layout uses relative symbolic links. Use macOS, Linux, or WSL with Git
symlink support. Native Windows checkouts need symlink support enabled before
cloning; WSL is the simpler starting point.

1. Select Use this template on GitHub and create your own repository.
   Choose a private repository if it will hold private project context.
   While the source template is private, only people with access can use it.
2. Clone your new repository to a local folder outside a cloud-sync directory.
   Replace YOUR-ACCOUNT below with your account name and use the repository
   name you chose.

```bash
git clone https://github.com/YOUR-ACCOUNT/workspace.git
cd workspace
```

3. Open this folder in your agent, or start its CLI here:

```bash
claude
```

Or:

```bash
codex
```

4. Ask the agent to help you customize [AGENTS.md](AGENTS.md). Set your preferred
   communication style, project checks, and commit and review policy.
5. Add a project with its repository URL. The agent will clone it, check its
   documented setup, and write a project skill.

In Claude Code:

```text
/add-project https://github.com/YOUR-ACCOUNT/YOUR-PROJECT.git
```

In Codex:

```text
$add-project https://github.com/YOUR-ACCOUNT/YOUR-PROJECT.git
```

At the end of useful work, run `/improve` in Claude Code or `$improve` in Codex.
Review the resulting diff before committing it. Commit and push changes in the
repository that owns them: workspace guidance here, project changes there.

## What belongs where

```text
workspace/
├── AGENTS.md                       Shared working rules
├── CLAUDE.md -> AGENTS.md           Same rules for Claude Code
├── .claude/skills/
│   ├── add-project/SKILL.md         Onboard a repository
│   ├── improve/SKILL.md             Learn from a session
│   └── <project>/SKILL.md           Setup and context you add
├── .agents/skills -> ../.claude/skills
├── projects/                       Ignored; independent repositories
│   └── <project>/<resource>/
└── scratch/                        Ignored; temporary local work
```

A project is a topic. A resource is a codebase, manuscript, or knowledge
repository within that topic. A project with one resource can use
`projects/weather/weather/`. A project with code and a paper can use
`projects/weather/model/` and `projects/weather/paper/`.

The project skill records repository URLs, setup, checks, entry points, and
observed gotchas. Cloning this workspace does not clone its projects. Use their
skills to restore the projects you need. There is no separate project index to
keep in sync.

## Shared instructions and skills

Edit AGENTS.md and the files under .claude/skills. Keep the symbolic links so
Claude Code and Codex read the same source. Start the agent at the workspace
root when you need workspace skills; a session opened inside an independent
project repository may not discover the outer workspace.

Add Project can be selected automatically for a matching request. Improve
runs only when requested. Its Claude frontmatter and Codex invocation policy
preserve that choice. See the official
[Claude skills guide](https://code.claude.com/docs/en/skills) and
[Codex skills guide](https://developers.openai.com/codex/skills/) for discovery
and invocation behavior.

## Make it yours

Keep general preferences in AGENTS.md, project context in a project skill,
and setup that all contributors need in the project's own README. Add new
skills when real work reveals a repeatable workflow. Keep machine-specific
credentials and settings outside tracked files.

The ignore rules exclude project clones, scratch work, local settings, and
common environment files. They are not a secret scanner. Check staged changes
before every commit. Store large data and non-text assets in the storage system
documented by each project. Ignored files and unpushed commits still need backups.

This template does not grant broad tool permissions or require a particular
cloud account, editor configuration, or project language.

## Contribute

Keep changes small and usable from a fresh clone. Check that both symbolic
links resolve, instructions agree, and examples do not depend on local paths or
private services. Verify changed setup commands before describing them as tested.
Use a branch and pull request for changes to the shared template.

## License

[MIT](LICENSE). The license covers this template, not repositories you clone
under projects.
A portable workspace template with shared guidance and Add Project and Improve skills for Claude Code and Codex.
