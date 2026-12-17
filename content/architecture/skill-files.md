---
title: Skill Files
date: 2026-12-17
description: A skill file packages instructions and resources for a specific task so an AI agent can load them on demand, keeping only a short description in context until the skill is needed.
params:
  image: /architecture/images/skill-files.png
weight: 140
---

![skill files](./images/skill-files.png)

An AI agent can only use what is in its [context window](/terms/context-window/), but a project may have dozens of specialized procedures: how to write a release note, how to run a database migration, how to produce a particular report. Loading all of that into every session wastes context and distracts the model. A _skill file_ (or _skill_) solves this by packaging the instructions for one task, along with any supporting scripts and references, so the agent can load it only when it is relevant.

A skill is know-how, not an agent. It does not run by itself; an agent reads it and follows it. This pattern is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [The Problem](#the-problem)
- [How It Works](#how-it-works)
- [Anatomy of a Skill](#anatomy-of-a-skill)
- [Example](#example)
- [Skill Files vs. Related Files](#skill-files-vs-related-files)
- [Writing Good Skills](#writing-good-skills)
- [Tradeoffs](#tradeoffs)
- [Related Content](#related-content)
- [References](#references)

## The Problem

Instructions have to live somewhere. Put them all in a standing instruction file such as [AGENTS.md](/practices/agents-md/) and the file grows until it crowds out the actual work, with every line costing context on every request. Leave them out and the agent improvises or asks again each session. Skill files give procedures a middle path: always discoverable, loaded only when needed.

## How It Works

Skills apply [Progressive Disclosure](/principles/progressive-disclosure/) to agent instructions. Information is revealed in stages:

```mermaid
flowchart TD
    A["Session starts"] --> B["Load only each skill's<br/>name and description"]
    B --> C{"Does the task<br/>match a skill?"}
    C -->|"no"| D["Continue without<br/>loading any skill"]
    C -->|"yes"| E["Load the full<br/>skill instructions"]
    E --> F{"Needs more detail?"}
    F -->|"yes"| G["Read referenced files<br/>or run bundled scripts"]
    F -->|"no"| H["Follow the instructions"]
    G --> H
```

1. **Discovery.** At startup the agent loads only the short metadata of each available skill, enough to know when it might apply.
2. **Activation.** When a task matches a skill's description, the agent reads the full instructions into context.
3. **Execution.** The agent follows the instructions and, if they point to them, loads reference files or runs bundled scripts.

This is the same hierarchy of summary and detail described in the principle. Many skills can be available at a small, constant context cost, because the heavy content stays on disk until needed.

## Anatomy of a Skill

The Agent Skills format, which originated at Anthropic and has been released as an open standard adopted by a number of agent products, defines a skill as a folder containing a `SKILL.md` file, with optional supporting material:

```text
release-notes/
├── SKILL.md          # Required: metadata + instructions
├── scripts/          # Optional: executable helpers
├── references/       # Optional: longer documentation
└── assets/           # Optional: templates and other resources
```

At minimum, `SKILL.md` has front matter with a `name` and a `description`, followed by instructions in Markdown. The description is the most important line, because it is what the agent uses to decide whether to load the skill. Details such as additional fields and file locations vary by tool and spec version, so consult the specification and your tool's documentation.

## Example

```markdown
---
name: release-notes
description: Draft release notes from merged pull requests. Use when the user
  asks for a changelog, release notes, or a summary of what shipped.
---

# Release Notes

1. List pull requests merged since the last release tag.
2. Group them as Features, Fixes, and Internal changes.
3. Write one sentence per item in the past tense, user-facing language.
4. Follow the template in `assets/release-notes-template.md`.
5. Flag anything that looks like a breaking change for a human to confirm.
```

The metadata costs a few dozen tokens in every session. The steps and the template are read only when someone asks for release notes.

## Skill Files vs. Related Files

Several files guide agents, and they are easy to confuse:

| File | Scope | Loaded | Contains |
| --- | --- | --- | --- |
| [AGENTS.md](/practices/agents-md/) | Whole repository | Always | Standing rules, commands, conventions |
| Skill file | One task or capability | On demand | Procedure, templates, scripts |
| [Agent definition file](/architecture/agent-definition-files/) | One specialized agent | When that agent is used | Role, tools, model, system prompt |

A rule that applies to every task belongs in AGENTS.md. A procedure for one kind of task belongs in a skill. A distinct worker with its own role and permissions is an agent definition, which may itself use skills.

## Writing Good Skills

- **Write a precise description.** Say what the skill does and when to use it, including the words a user would plausibly say. A vague description means the skill never loads, or loads when it should not.
- **Keep one skill to one job.** Small, focused skills compose better than a broad one.
- **Keep the main file short.** Move long reference material into separate files and link to them, so it loads only when needed.
- **Prefer scripts for deterministic work.** If a step has an exact answer, such as formatting or validation, bundle a script instead of describing it in prose.
- **Be concrete.** Give steps, templates, and examples rather than generalities. See [Prompting Patterns](/design-patterns/prompting-patterns/).
- **Version and review them.** Skills are code: store them in version control and review changes.
- **Treat third-party skills as untrusted code.** A skill can include scripts and instructions that influence what the agent does. Read a skill before installing it.

## Tradeoffs

### Benefits

- Low standing context cost, even with many skills.
- Reusable across sessions, projects, and, for open formats, tools.
- Knowledge lives in plain files that humans can read, review, and share.

### Costs

- **Discovery depends on the description.** The agent may fail to load a relevant skill, or load an irrelevant one.
- **No guarantee of use.** Loading a skill does not guarantee the agent follows it faithfully. Verify results.
- **Maintenance.** Skills go stale as tools and conventions change.
- **Portability varies.** Formats and supported fields differ across tools, even where a common standard exists.

## Related Content

- [Progressive Disclosure](/principles/progressive-disclosure/)
- [AGENTS.md](/practices/agents-md/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Prompting Patterns](/design-patterns/prompting-patterns/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)
- [Context Window](/terms/context-window/)
- [AI overview](/ai/)

## References

- [Agent Skills](https://agentskills.io/) - overview and specification of the open format.
- Your agent tool's documentation on how it discovers and loads skills.
