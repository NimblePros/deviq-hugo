---
title: Spec-Driven Development
date: 2026-12-17
description: Spec-driven development treats a written specification as the source of truth from which plans, tasks, code, and tests are derived, which is especially useful when AI agents do the implementation.
params:
  image: /practices/images/spec-driven-development.png
weight: 265
---

![Spec-Driven Development](./images/spec-driven-development.png)

When an AI agent writes the code, the quality of what you ask for matters more than ever. A vague prompt yields confident guesses. _Spec-driven development_ (SDD) responds by making a written _specification_ the source of truth for the work. The spec describes what the software should do and why; plans, tasks, code, and tests are derived from it, and when the spec changes, the derived work is regenerated or updated to match.

At the time of writing, GitHub's open-source Spec Kit gives coding agents structured processes and templates, including one that carries a specification through planning and implementation. Other tools and teams use their own variations of the term, so treat SDD as a family of related approaches rather than one fixed procedure. This practice is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Why Specs](#why-specs)
- [The Workflow](#the-workflow)
- [What Goes in a Spec](#what-goes-in-a-spec)
- [Specs and Tests](#specs-and-tests)
- [Keeping Specs Alive](#keeping-specs-alive)
- [Spec-Driven Development vs. Planning](#spec-driven-development-vs-planning)
- [Pitfalls](#pitfalls)
- [Related Practices](#related-practices)
- [References](#references)

## Why Specs

- **Intent survives.** Chat history vanishes with the session and is costly to keep in [context](/terms/context-window/). A spec in the repository persists and can be read by any agent or person.
- **Consistency.** Every agent, session, and teammate works from the same description.
- **Review at the right level.** Reviewing a spec is faster and more meaningful than reviewing thousands of generated lines.
- **Repeatability.** Because the [model](/terms/large-language-model/) is nondeterministic (see [temperature](/terms/temperature/)), two runs of the same prompt differ. A precise spec narrows the range of acceptable results.

## The Workflow

```mermaid
flowchart LR
    P["Principles and<br/>constraints"] --> S["Specification"]
    S --> PL["Technical plan"]
    PL --> T["Task list"]
    T --> I["Implementation"]
    I --> V["Verification:<br/>tests and review"]
    V -->|"matches spec?"| D["Done"]
    V -->|"spec was wrong or<br/>incomplete"| S
```

Typical stages, which vary by tool and team:

1. **Principles.** Project-wide rules, such as architecture, testing, and security expectations. These often live in [AGENTS.md](/practices/agents-md/) or a similar file.
2. **Specify.** Describe the feature's behavior and goals, focusing on what and why rather than how.
3. **Plan.** Choose the technical approach to satisfy the spec. See [Planning](/practices/planning/).
4. **Tasks.** Break the plan into small, reviewable tasks.
5. **Implement.** The agent (or a [team of agents](/practices/agent-teams/)) builds each task.
6. **Verify.** Tests and review confirm the result matches the spec. Gaps are fixed in code, or in the spec if the spec was wrong.

A human reviews the output of each stage before the next begins.

## What Goes in a Spec

A useful spec is specific enough to test and silent about implementation details that do not matter:

- The problem and who it is for
- User scenarios and acceptance criteria
- Functional requirements and non-functional requirements, such as performance and security
- Explicit non-goals, so the agent does not expand scope
- Open questions that need an answer before implementation

Ambiguity belongs in the open-questions list, not guessed at silently by the agent.

## Specs and Tests

Specs and tests reinforce each other. Acceptance criteria written as examples translate directly into automated checks, as in [Behavior-Driven Development](/practices/behavior-driven-development/), and writing those tests first fits [Test-Driven Development](/practices/test-driven-development/). Tests give the agent an executable definition of done, which is what lets approaches like [Ralph loops](/practices/ralph-loops/) run with little supervision.

## Keeping Specs Alive

A spec that diverges from the code becomes misleading documentation. Keep it useful:

- Store specs in version control next to the code and review changes to them like code.
- When requirements change, change the spec first, then the plan and code.
- When implementation reveals the spec was wrong, fix the spec, not only the code.
- Record significant design decisions, and the reasons for them, as [Architecture Decision Records](/practices/architecture-decision-records/).

## Spec-Driven Development vs. Planning

[Planning](/practices/planning/) produces a plan for one task in one session, typically discarded afterward. Spec-driven development maintains a durable description of a feature or system, from which many plans can be derived over time.

| | Planning | Spec-Driven Development |
| --- | --- | --- |
| Scope | One task or session | A feature or system |
| Source of truth | The plan | The specification |
| Lifespan | Short | Long, versioned with the code |
| Typical question | "How will we do this change?" | "What are we building?" |

Use both: a spec defines the destination, and a plan covers the next leg of the trip.

## Pitfalls

- **Big design up front.** Writing exhaustive specs before any feedback recreates the problems of waterfall. Keep specs proportionate and iterate in small slices (see [Vertical Slices](/practices/vertical-slices/)).
- **Specs that are really code.** If the spec dictates every implementation detail, you have written the program twice.
- **False precision.** Prose can still be ambiguous. Examples and acceptance criteria help.
- **Overhead on small changes.** A one-line fix does not need a spec.
- **Treating generated output as correct.** A spec guides the agent but does not guarantee the result. Verify.

## Related Practices

- [Planning](/practices/planning/)
- [AGENTS.md](/practices/agents-md/)
- [Ralph Loops](/practices/ralph-loops/)
- [Behavior-Driven Development](/practices/behavior-driven-development/)
- [Test-Driven Development](/practices/test-driven-development/)
- [Architecture Decision Records](/practices/architecture-decision-records/)

## References

- GitHub. [Spec Kit](https://github.com/github/spec-kit), an open-source toolkit for spec-driven development with AI coding agents.
- Your agent tool's documentation on its own spec-driven workflow, if it has one.
