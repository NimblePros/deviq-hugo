---
title: Orchestrators
date: 2026-12-17
description: An orchestrator is a coordinating AI agent that breaks a task into subtasks, delegates them to subagents or workers, and integrates their results.
params:
  image: /practices/images/orchestrators.png
weight: 165
---

![Orchestrators](./images/orchestrators.png)

Large tasks strain a single AI agent. As it reads files and runs commands, its [context window](/terms/context-window/) fills with detail, and it loses focus. An _orchestrator_ addresses this by splitting the work. It is an agent (usually a [large language model](/terms/large-language-model/) with a coordinating role) that breaks a task into subtasks, delegates each to a _subagent_ or _worker_, and then combines the results.

Anthropic's 2024 article on building effective agents describes this as the "orchestrator-workers" workflow: a central model dynamically decomposes a task, delegates to workers, and synthesizes their results. It suits problems where you cannot predict the subtasks in advance, such as changes that span many files. This practice is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [How It Works](#how-it-works)
- [Why Use an Orchestrator](#why-use-an-orchestrator)
- [Design Guidelines](#design-guidelines)
- [Risks](#risks)
- [Orchestrators and Agent Teams](#orchestrators-and-agent-teams)
- [Related Practices](#related-practices)
- [References](#references)

## How It Works

```mermaid
flowchart TD
    U["User request"] --> O["Orchestrator"]
    O -->|"subtask + needed context"| W1["Worker A"]
    O -->|"subtask + needed context"| W2["Worker B"]
    O -->|"subtask + needed context"| W3["Worker C"]
    W1 -->|"summary of result"| O
    W2 -->|"summary of result"| O
    W3 -->|"summary of result"| O
    O --> R["Integrated result"]
```

The orchestrator holds the overall goal and the plan. Each worker gets a narrow task and only the context it needs, works in its own fresh context window, and returns a concise result. The detailed exploration stays in the worker's context; only the summary returns to the orchestrator. This keeps the orchestrator's context small, which is a form of [context management](/terms/context-compaction/) built into the architecture.

## Why Use an Orchestrator

- **Context isolation.** Each worker's reading and tool output stays out of the orchestrator's window.
- **Parallelism.** Independent subtasks, such as researching several modules, can run at the same time.
- **Focus.** A worker with a narrow brief tends to stay on task.
- **Separation of concerns.** Coordination is separate from execution, echoing [Separation of Concerns](/principles/separation-of-concerns/).

## Design Guidelines

- **Delegate well-bounded tasks.** Give each worker a clear goal, the relevant files or constraints, and a definition of done.
- **Pass context explicitly.** A worker does not see the orchestrator's conversation. Anything it needs must be in its instructions.
- **Request concise results.** Ask workers to return conclusions, file paths, and decisions, not transcripts.
- **Avoid overlapping edits.** Two workers changing the same file in parallel invites conflicts. Partition work by file, module, or [vertical slice](/practices/vertical-slices/).
- **Verify, do not trust.** The orchestrator, or a human, should check results against tests and requirements before integrating.
- **Start with the simplest design.** If one agent can do the job, use one agent. Add orchestration when a single agent's context or focus becomes the bottleneck.

## Risks

- **Cost and latency.** Every worker consumes tokens, and coordination adds overhead.
- **Lost context.** A summary can drop a detail the orchestrator needed.
- **Compounding errors.** A wrong assumption in the plan is faithfully carried out by every worker.
- **Debugging difficulty.** Behavior spread across several agents is harder to trace.

## Orchestrators and Agent Teams

An orchestrator is a hub-and-spoke arrangement: one agent directs, and the workers report back to it. [Agent Teams](/practices/agent-teams/) are a related but different idea in which agents with defined roles collaborate more directly, such as a writer and a reviewer handing work back and forth. The two are often combined, with an orchestrator coordinating a team.

## Related Practices

- [Agent Teams](/practices/agent-teams/)
- [AI Pipelines](/architecture/ai-pipelines/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Planning](/practices/planning/)
- [Spec-Driven Development](/practices/spec-driven-development/)
- [Ralph Loops](/practices/ralph-loops/)
- [Context Window](/terms/context-window/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)

## References

- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024.
- Your agent tool's documentation on subagents and delegation, which varies by product.
