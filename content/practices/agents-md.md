---
title: AGENTS.md
date: 2026-12-17
description: AGENTS.md is a plain Markdown file at the root of a repository that gives AI coding agents the project-specific instructions they need, like a README written for agents.
params:
  image: /practices/images/agents-md.png
weight: 12
---

![AGENTS.md](./images/agents-md.png)

AI coding agents start every session knowing a lot about programming in general and nothing about your project. They do not know how to build it, which test command to run, what your naming conventions are, or which directories they should leave alone. _AGENTS.md_ is a plain Markdown file, kept in the repository, that supplies this context. It is often described as a "README for agents": your README.md is written for human contributors, and AGENTS.md holds the details an agent needs to work effectively.

The file is loaded into the agent's [context window](/terms/context-window/) at the start of a session, so what you put in it shapes everything the [large language model](/terms/large-language-model/) does afterward. This practice is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Why It Matters](#why-it-matters)
- [AGENTS.md and Tool-Specific Files](#agentsmd-and-tool-specific-files)
- [What to Include](#what-to-include)
- [Example](#example)
- [Guidelines](#guidelines)
- [Related Practices](#related-practices)
- [References](#references)

## Why It Matters

Without written instructions, an agent guesses. It may run the wrong test command, add a dependency you avoid, or "tidy" a generated file. Each correction you type into a chat is lost when the session ends. Writing the instruction once in a file that every session loads turns repeated corrections into a durable fix. It also documents how the project works for new human teammates, which makes AGENTS.md an inexpensive form of documentation that stays close to the code.

## AGENTS.md and Tool-Specific Files

Several tools have their own instruction files, for example `CLAUDE.md` or `.github/copilot-instructions.md`. AGENTS.md is an open, vendor-neutral convention that many agent tools read, and it is stewarded by the Agentic AI Foundation under the Linux Foundation. Which file a given tool reads, and whether it falls back to AGENTS.md, varies by tool and changes over time, so check your tool's documentation. Common approaches when a team uses more than one tool are to keep AGENTS.md as the single source of truth and have tool-specific files point to it (or be symbolic links to it), rather than maintaining several divergent copies.

Many tools also support nested files in a monorepo. The file closest to the code being edited typically takes precedence, and an explicit instruction from the user overrides the file.

## What to Include

Focus on information an agent cannot reliably infer from reading the code:

- **Project overview.** One or two sentences on what the system does and its major parts.
- **Build, run, and test commands.** The exact commands, including how to run a single test.
- **Code style and conventions.** Naming, formatting, and architectural rules that are not enforced by a tool.
- **Testing expectations.** Where tests live and what must pass before work is complete.
- **Boundaries.** Directories or files not to edit, such as generated code, and actions that need human approval.
- **Pull request and commit conventions.**
- **Security considerations.** How secrets are handled and what must never be committed.

## Example

```markdown
# AGENTS.md

## Overview
Order management API (ASP.NET Core, .NET 10) with a React admin UI in `/web`.

## Commands
- Build: `dotnet build`
- Run all tests: `dotnet test`
- Run one test: `dotnet test --filter "FullyQualifiedName~OrderServiceTests"`
- Lint the UI: `npm run lint --prefix web`

## Conventions
- Follow the existing vertical-slice layout under `/src/Features`.
- New behavior needs a test written first. See `docs/testing.md`.
- Do not edit files under `/src/Generated`; regenerate with `npm run codegen`.

## Boundaries
- Ask before adding a NuGet or npm dependency.
- Never commit secrets. Use user-secrets locally.
```

## Guidelines

- **Keep it short.** Every line costs [context](/terms/context-window/) on every request, and a long file buries the instructions that matter. Prefer a concise file over an exhaustive one.
- **Link rather than inline.** Point to longer documents and let the agent read them when relevant. This is [Progressive Disclosure](/principles/progressive-disclosure/) applied to agent instructions.
- **Be specific and verifiable.** "Run `dotnet test` before finishing" beats "write good tests."
- **Prefer commands over prose.** Exact, copyable commands prevent guesswork.
- **Treat it as code.** Review changes in pull requests and prune rules that no longer apply. When an agent repeatedly makes the same mistake, add a line; when a rule stops being needed, remove it.
- **Do not put secrets in it.** The file is committed and read by tools.
- **Keep it a guide, not a plan.** Instructions that apply to every task belong here; the plan for one task belongs in [Planning](/practices/planning/), and a durable description of a feature belongs in a [specification](/practices/spec-driven-development/).

## Related Practices

- [Planning](/practices/planning/)
- [Spec-Driven Development](/practices/spec-driven-development/)
- [Skill Files](/architecture/skill-files/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Architecture Decision Records](/practices/architecture-decision-records/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [Context Window](/terms/context-window/)

## References

- [AGENTS.md](https://agents.md/) - the format's home page, with examples and a list of supporting tools.
- Your agent tool's documentation for the instruction files it reads.
