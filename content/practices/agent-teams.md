---
title: Agent Teams
date: 2026-12-17
description: Agent teams are multiple AI agents with defined roles, such as writer and reviewer, that collaborate on a task and check one another's work.
params:
  image: /practices/images/agent-teams.png
weight: 11
---

![Agent Teams](./images/agent-teams.png)

Human software teams succeed by dividing work among people with different roles: someone writes the code, someone reviews it, someone tests it. _Agent teams_ apply the same idea to AI. Instead of asking one general-purpose agent to do everything, you define several agents, each with a specific role, instructions, and set of tools, and have them collaborate on a task.

The main benefit is that each agent sees the work from a different perspective. A reviewer that did not write the code, and starts with a clean [context window](/terms/context-window/), is more likely to question it than the author is. This practice is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Common Roles](#common-roles)
- [How a Team Collaborates](#how-a-team-collaborates)
- [Agent Teams vs. Orchestrators](#agent-teams-vs-orchestrators)
- [Why Specialize](#why-specialize)
- [Guidelines](#guidelines)
- [Risks](#risks)
- [Related Practices](#related-practices)
- [References](#references)

## Common Roles

Roles depend on the work, but these are typical:

- **Planner or architect.** Researches the codebase and proposes an approach. See [Planning](/practices/planning/).
- **Implementer.** Writes the code to the agreed plan.
- **Reviewer.** Checks the change against requirements and standards, and reports findings.
- **Tester.** Writes or runs tests and reports failures.
- **Documenter.** Updates documentation and release notes.

Each role gets its own instructions: what it is responsible for, what standards apply, what it may and may not change, and what to report. Giving the reviewer read-only access, for example, enforces that it reports problems rather than quietly rewriting the code.

## How a Team Collaborates

A common pattern is a draft-review-fix loop between specialists:

```mermaid
sequenceDiagram
    participant H as Human
    participant W as Writer agent
    participant R as Reviewer agent
    H->>W: Task and requirements
    W->>W: Draft the change
    W->>R: Hand off for review
    R->>R: Check against requirements and standards
    R-->>W: Findings
    W->>W: Fix issues
    W->>R: Re-submit
    R-->>H: Approved, with summary
    H->>H: Final review and merge
```

Agents hand off through shared artifacts, such as files, a branch, a plan, or structured messages, rather than by sharing one long conversation. Because each agent has its own context, the handoff must contain what the next agent needs. A human stays in the loop at the points that matter, typically final approval.

## Agent Teams vs. Orchestrators

The two ideas overlap, so it helps to separate them:

| | [Orchestrator](/practices/orchestrators/) | Agent team |
| --- | --- | --- |
| Shape | Hub and spoke: one coordinator, many workers | Peers with distinct roles |
| Workers are | Often interchangeable, spun up per subtask | Specialists with standing roles |
| Control flow | Decided dynamically by the orchestrator | Often a defined sequence, such as write then review |
| Main benefit | Splitting a large task and isolating context | Different perspectives and built-in checks |

They combine well. An orchestrator can coordinate a team, deciding when to call the writer, then the reviewer, and when the work is done.

## Why Specialize

- **Independent review.** A reviewer is not anchored to the author's reasoning.
- **Focused instructions.** A narrow role keeps instructions short, which saves [context](/terms/context-window/) and reduces confusion.
- **Least privilege.** Each role gets only the tools it needs.
- **Reusable roles.** A well-tuned reviewer can serve many tasks.

This mirrors good human practice: [pair programming](/practices/pair-programming/) and code review work because a second pair of eyes catches what the author misses.

## Guidelines

- **Define each role explicitly** in a written instruction file, and keep it small.
- **Separate duties that benefit from independence**, especially writing and reviewing.
- **Have reviewers report, not silently fix**, so humans can see what was found.
- **Cap the loop.** Set a maximum number of review rounds so agents do not iterate indefinitely.
- **Keep a human decision at the end.** Agents can agree with one another and still be wrong.
- **Use shared standards.** Put project conventions in [AGENTS.md](/practices/agents-md/) so every role works from the same rules.

## Risks

- **Correlated errors.** Agents using the same underlying [model](/terms/large-language-model/) can share blind spots, so agreement between them is weaker evidence than agreement between independent people.
- **Cost and latency.** More agents means more tokens and more waiting.
- **Coordination overhead.** Poor handoffs lose information.
- **False confidence.** A passing automated review can lull humans into skimming.

## Related Practices

- [Orchestrators](/practices/orchestrators/)
- [AI Pipelines](/architecture/ai-pipelines/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Planning](/practices/planning/)
- [AGENTS.md](/practices/agents-md/)
- [Pair Programming](/practices/pair-programming/)
- [Whole Team](/practices/whole-team/)

## References

- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Covers orchestrator-workers and evaluator-optimizer workflows.)
- Your agent tool's documentation on defining custom agents, which varies by product.
