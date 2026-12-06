---
name: improve
description: Review the current session and improve workspace guidance, project skills, and project documentation from observed lessons.
disable-model-invocation: true
---

# Improve

When requested, turn lessons from this session into instructions that make the
next session easier. Review mistakes, confirmed preferences, setup problems,
changed interfaces, and useful discoveries. Do not manufacture changes if the
session adds no durable knowledge.

## Choose the right home

- AGENTS.md: confirmed project-independent preferences and workspace rules.
- The project skill: project purpose, repository locations, setup, entry points,
  access requirements, and observed gotchas.
- The project's README or reference docs: information every contributor needs,
  independent of this workspace or agent.

Edit the source files. Preserve CLAUDE.md and .agents/skills as relative symbolic
links. Do not duplicate the same guidance in several places; link to its source.

## Make the smallest useful update

Imagine a person with a fresh clone and no chat history. Add what they need to
avoid a demonstrated mistake or repeat a successful workflow. Verify commands,
paths, and claims before recording them. Mark uncertainty when evidence is
incomplete. Record a local failure as a local observation, not a universal rule.

Use plain, consistent language. Remove obsolete instructions that the change
replaces. Keep docs focused on the current interface. Omit session transcripts,
completed checklists, temporary worktree paths, and private credential values.
Do not add broad permissions or new tool dependencies merely to avoid a prompt.

An invocation authorizes routine guidance updates. Propose changes that alter
project scope, shared substantive content, or policy beyond the user's existing
instructions before making them. It does not authorize publishing or messaging.

## Verify and report

Review the diff for consistency and unrelated changes. Check affected links,
examples, and setup instructions. Keep run evidence in task notes or commits
when it is useful but does not belong in permanent guidance.

Report what changed and why, what was checked, and anything unresolved. If no
update is warranted, say so. Follow the repository's commit and push policy.
