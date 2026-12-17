---
title: Planning
date: 2026-12-17
description: Planning with an AI coding agent means having the agent research the codebase and propose a plan, which a human reviews and approves before any code is changed.
params:
  image: /practices/images/planning.png
weight: 192
---

![Planning](./images/planning.png)

An AI coding agent that starts editing immediately can head confidently in the wrong direction. By the time you notice, it has changed a dozen files according to a misunderstanding. _Planning_, as used here, is the practice of separating thinking from doing: before the agent writes code, it researches the codebase and proposes a plan, and a human reviews and approves that plan. Only then does implementation begin.

Many AI coding tools offer a dedicated planning mode, often one in which the agent is limited to reading and cannot modify files. The name and mechanics differ by tool; the idea is the same. This article is about planning for an AI-assisted task, not project planning in general (for that, see [Update the Plan](/practices/update-the-plan/) and [Know Where You Are Going](/practices/know-where-you-are-going/)). It is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Why Plan First](#why-plan-first)
- [The Workflow](#the-workflow)
- [What a Good Plan Contains](#what-a-good-plan-contains)
- [Reviewing a Plan](#reviewing-a-plan)
- [When to Skip Planning](#when-to-skip-planning)
- [Planning vs. Spec-Driven Development](#planning-vs-spec-driven-development)
- [Related Practices](#related-practices)
- [References](#references)

## Why Plan First

- **Cheap to change.** Correcting a paragraph of plan costs seconds. Correcting a wrong implementation costs review time and rework.
- **Shared understanding.** A plan exposes the agent's assumptions so you can fix them before they become code.
- **Better results.** Researching first lets the agent load the relevant code into its [context window](/terms/context-window/) deliberately instead of discovering it mid-edit.
- **Safer exploration.** A read-only phase means the agent cannot damage anything while it investigates.
- **A checkpoint for humans.** Approval gives you a natural point to decide, redirect, or stop.

## The Workflow

```mermaid
flowchart TD
    A["Describe the goal<br/>and constraints"] --> B["Agent researches the code<br/>(read-only)"]
    B --> C["Agent proposes a plan"]
    C --> D{"Human reviews"}
    D -->|"revise"| E["Give feedback"]
    E --> C
    D -->|"approve"| F["Agent implements<br/>the plan"]
    F --> G["Run tests,<br/>review the diff"]
    G -->|"plan was wrong"| H["Update the plan"]
    H --> D
```

1. **Describe the goal.** State what you want, why, and any constraints.
2. **Research.** The agent reads relevant files, searches the codebase, and may ask clarifying questions.
3. **Propose.** The agent presents a plan.
4. **Review and iterate.** You question, correct, and refine the plan until it is right.
5. **Approve and implement.** Only now does the agent change code, ideally following the plan step by step.
6. **Verify and adjust.** If implementation reveals the plan was wrong, stop and update the plan rather than letting the agent improvise.

## What a Good Plan Contains

- The goal, restated in the agent's words, so misunderstandings surface
- The files and components to be changed, and why
- The approach, with alternatives considered when there is a real choice
- Ordered steps small enough to review
- How the work will be verified, such as which tests to add or run
- Risks, assumptions, and open questions

## Reviewing a Plan

Read the plan the way you would read a design proposal:

- Does it solve the problem you actually have?
- Does it reuse existing code and follow the project's conventions, rather than inventing new ones? Conventions belong in [AGENTS.md](/practices/agents-md/).
- Is the scope right? Watch for unrelated refactors tucked in.
- Are the steps verifiable? A plan that includes tests supports [Test-Driven Development](/practices/test-driven-development/).
- What is missing? Agents often omit edge cases, migrations, and documentation.

Treat the plan as something to question, not rubber-stamp. A plan that reads as plausible can still be wrong, because a [language model](/terms/large-language-model/) produces plausible text whether or not it has understood your system.

## When to Skip Planning

Planning has a cost. For a one-line fix, a rename, or a task whose diff you can describe in a sentence, go straight to implementation. A useful rule of thumb: plan when the change touches several files, involves a design choice, or would be expensive to undo.

## Planning vs. Spec-Driven Development

Planning and [Spec-Driven Development](/practices/spec-driven-development/) are related but operate at different scales:

| | Planning | Spec-Driven Development |
| --- | --- | --- |
| Scope | One task or session | A feature or system |
| Source of truth | The plan, usually discarded after the work | The specification, kept and maintained |
| Question answered | "How will we do this change?" | "What are we building, and what must be true?" |
| Lifespan | Short | Long |

They work together. A specification says what must be built; a plan says how to build one piece of it right now. Large plans can also be written to a file, which is how a [Ralph loop](/practices/ralph-loops/) tracks remaining work.

## Related Practices

- [Spec-Driven Development](/practices/spec-driven-development/)
- [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/)
- [AGENTS.md](/practices/agents-md/)
- [Update the Plan](/practices/update-the-plan/)
- [Know Where You Are Going](/practices/know-where-you-are-going/)
- [Orchestrators](/practices/orchestrators/)
- [Architecture Decision Records](/practices/architecture-decision-records/)

## References

- Your agent tool's documentation on its planning mode, which differs by product.
- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Discusses having agents plan and checking in with humans.)
