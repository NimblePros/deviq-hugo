---
title: Agent Definition Files
date: 2026-12-17
description: "An agent definition file describes a specialized AI agent in a version-controlled file: its name, when to use it, the tools and model it gets, and its system prompt."
params:
  image: /architecture/images/agent-definition-files.png
weight: 120
---

![agent definition files](./images/agent-definition-files.png)

A general-purpose AI agent is a generalist. Many tasks, such as code review, test writing, or documentation, work better with a specialist that has focused instructions and limited tools. An _agent definition file_ declares such a specialist in a file kept with the project: who the agent is, when it should be used, what it may do, and how it should behave. Tools that support custom agents or subagents typically load these files from a known folder.

A definition file turns an ad hoc prompt into a reusable, reviewable artifact, in the same spirit as treating infrastructure as code. This pattern is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [What a Definition Contains](#what-a-definition-contains)
- [Example](#example)
- [How Agents Use Definitions](#how-agents-use-definitions)
- [Agent Definitions vs. Related Files](#agent-definitions-vs-related-files)
- [Design Guidelines](#design-guidelines)
- [Tradeoffs](#tradeoffs)
- [Related Content](#related-content)
- [References](#references)

## What a Definition Contains

Formats vary by tool, but most definitions share the same parts, often as Markdown with a block of front matter followed by the body:

- **Name.** A short identifier used to select or refer to the agent.
- **Description.** When the agent should be used. This is what a coordinating agent, or the tool, reads to decide whether to delegate a task to it.
- **Tools.** The tools and permissions the agent is allowed to use. Restricting these is a form of least privilege: a reviewer that only reads cannot accidentally rewrite code.
- **Model.** Which [model](/terms/large-language-model/) to run, and sometimes settings such as [temperature](/terms/temperature/). A cheaper, faster model may be enough for simple roles.
- **System prompt.** The body of the file: the agent's role, responsibilities, standards, and how it should report results. See [Prompting Patterns](/design-patterns/prompting-patterns/).
- **Optional extras.** Many tools also let a definition preload [skills](/architecture/skill-files/), connect [MCP servers](/terms/model-context-protocol/), or keep persistent memory. Which of these exist depends on the tool.

## Example

A definition for a read-only reviewer, in the common Markdown-with-front-matter form. The field names here are illustrative; check your tool's documentation for exact names.

```markdown
---
name: code-reviewer
description: Use after a change is complete to review it against the project's
  standards before a pull request is opened.
tools: Read, Grep, Glob
model: standard
---

You are a code reviewer. Check the change against the requirements in the
linked issue and the conventions in AGENTS.md.

Review for correctness, test coverage, readability, and security. Do not edit
files. Report findings grouped by severity, each with the file and line, and
end with a clear verdict: approve or request changes.
```

This repository uses the same approach: its `.claude/agents/` folder holds definitions for a documentation writer and a release manager, each with a description, a model, and instructions, and both load a shared authoring skill.

## How Agents Use Definitions

```mermaid
flowchart LR
    U["User or<br/>orchestrator"] -->|"task"| S{"Match task to<br/>agent descriptions"}
    S --> A["code-reviewer"]
    S --> B["test-writer"]
    S --> C["doc-writer"]
    A --> R["Runs with its own prompt,<br/>tools, and fresh context"]
    R -->|"summary of results"| U
```

When an agent is invoked, it typically starts in a fresh [context window](/terms/context-window/) containing its system prompt and the task, with only the tools its definition allows. It does its work and returns a summary. This is the building block for both [Orchestrators](/practices/orchestrators/), which delegate to workers, and [Agent Teams](/practices/agent-teams/), where each member has a defined role. An agent definition is also a natural stage in an [AI pipeline](/architecture/ai-pipelines/).

## Agent Definitions vs. Related Files

| File | Answers | Scope |
| --- | --- | --- |
| [AGENTS.md](/practices/agents-md/) | "How do we work in this repository?" | Repo-wide rules for any agent |
| [Skill file](/architecture/skill-files/) | "How do I do this specific task?" | Loadable know-how, not an agent |
| Agent definition | "Who is this specialist, and what may it do?" | One agent's role, tools, and model |

They work together. AGENTS.md supplies the standing rules every agent follows; the definition gives one agent its role and permissions; skills supply procedures the agent loads when needed. Do not duplicate repo-wide rules in each definition; point to AGENTS.md instead.

## Design Guidelines

- **One role per agent.** A focused agent is easier to prompt and to trust.
- **Write the description for the selector.** State when to use the agent and give examples, because a coordinating agent decides by reading it.
- **Grant the fewest tools needed.** Read-only for reviewers, narrow write access for implementers.
- **Say what to return.** Specify the output format so results are usable by the caller.
- **Define the boundaries.** State what the agent must not do and when it should stop and ask a human.
- **Keep definitions short and reference shared material.** Link to AGENTS.md and skills rather than repeating them.
- **Review changes like code.** A definition changes behavior and permissions; treat edits accordingly.

## Tradeoffs

### Benefits

- Reusable and consistent roles across a team.
- Least-privilege tool access per role.
- Context isolation: each agent's work stays out of the caller's window.
- Version-controlled and reviewable.

### Costs

- **More moving parts.** Many agents add coordination overhead and token cost.
- **Selection errors.** A vague description leads to the wrong agent, or none, being used.
- **Drift.** Definitions go stale as projects and tools evolve.
- **Portability.** Formats and field names differ across tools; there is no single universal schema as of this writing.

## Related Content

- [AGENTS.md](/practices/agents-md/)
- [Skill Files](/architecture/skill-files/)
- [Orchestrators](/practices/orchestrators/)
- [Agent Teams](/practices/agent-teams/)
- [AI Pipelines](/architecture/ai-pipelines/)
- [Prompting Patterns](/design-patterns/prompting-patterns/)
- [AI overview](/ai/)

## References

- Your agent tool's documentation on custom agents or subagents, which defines the exact file format, location, and fields.
- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Background on agents, workflows, and tool design.)
