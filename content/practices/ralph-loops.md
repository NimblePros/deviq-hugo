---
title: Ralph Loops
date: 2026-12-17
description: A Ralph loop runs a coding agent repeatedly with the same prompt and specification, letting each iteration pick up where files and tests left off, until the work converges.
params:
  image: /practices/images/ralph-loops.png
weight: 197
---

![Ralph Loops](./images/ralph-loops.png)

A _Ralph loop_ (also called the _Ralph Wiggum technique_) is an approach to AI-assisted development in which a coding agent is run over and over with the same prompt, instead of being guided through a long, single conversation. Each iteration starts with a fresh [context window](/terms/context-window/), reads the project's specifications and current state from files, does a bounded piece of work, and exits. The loop then starts the next iteration. Progress lives in the code, the tests, and a plan file, not in the model's memory.

The technique was popularized by developer Geoffrey Huntley, who described it in a July 2025 blog post. A simplified version of the loop looks like this. Huntley's original uses Claude Code as the agent, but any agent CLI that accepts a prompt on standard input works:

```bash
while :; do cat PROMPT.md | your-agent-cli ; done
```

This practice is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [How It Works](#how-it-works)
- [Why Fresh Context Helps](#why-fresh-context-helps)
- [Backpressure](#backpressure)
- [A Minimal Loop](#a-minimal-loop)
- [Strengths and Risks](#strengths-and-risks)
- [Related Practices](#related-practices)
- [References](#references)

## How It Works

The core idea is that the same inputs are loaded each time, and the agent does one small thing per pass:

```mermaid
flowchart TD
    A["Load the same prompt,<br/>specs, and plan file"] --> B["Agent picks one<br/>unfinished task"]
    B --> C["Implement the task"]
    C --> D{"Tests, type checks,<br/>and linters pass?"}
    D -->|"no"| E["Fix or revert"]
    E --> D
    D -->|"yes"| F["Update plan file,<br/>commit, exit"]
    F -->|"next iteration"| A
```

A typical setup has three kinds of files:

- A **prompt** that is the same every iteration and tells the agent how to work.
- **Specifications** describing what to build. See [Spec-Driven Development](/practices/spec-driven-development/).
- A **plan file** listing remaining tasks, which the agent reads and updates. It is a living version of [Update the Plan](/practices/update-the-plan/) that the agent maintains itself.

The loop stops when the plan has no remaining tasks, when a human intervenes, or when a limit (iterations, time, or cost) is reached. Always set a limit.

## Why Fresh Context Helps

A single long session accumulates tool output, abandoned approaches, and stale assumptions, and can near the limit of its context window and require [context compaction](/terms/context-compaction/). A Ralph loop sidesteps this by starting clean each time and, as Huntley recommends, keeping each iteration to one task, so the [model](/terms/large-language-model/) works with a small, relevant context. The cost is that nothing carries over unless it was written to a file, so what the agent learns has to be recorded in the plan, the specs, or [AGENTS.md](/practices/agents-md/).

## Backpressure

A loop that runs unattended needs something to reject bad work, or errors compound. Huntley calls the automated checks "backpressure": a test suite, a compiler or type checker, linters, and static analysis. The agent must make them pass before a task counts as done. Practices like [Test-Driven Development](/practices/test-driven-development/) and [Behavior-Driven Development](/practices/behavior-driven-development/) give the loop a precise, executable definition of "done." The quality of the loop is bounded by the quality of these checks.

## A Minimal Loop

The following bash script adds an iteration limit and stops when the plan reports no remaining work. The agent command is a placeholder; substitute the CLI for your tool and check its documentation for non-interactive mode.

```bash
#!/usr/bin/env bash
set -euo pipefail

MAX_ITERATIONS=20

for ((i = 1; i <= MAX_ITERATIONS; i++)); do
  echo "=== Iteration $i of $MAX_ITERATIONS ==="

  # Same prompt every time; the agent reads PLAN.md and specs/ itself.
  your-agent-cli --non-interactive < PROMPT.md

  # Stop when the agent marks the plan complete.
  if grep -q "STATUS: COMPLETE" PLAN.md; then
    echo "Plan complete."
    break
  fi
done
```

## Strengths and Risks

**Strengths:**

- Keeps each iteration's context small and focused.
- Works unattended on well-specified tasks.
- Failures are fixed by adjusting the prompt or specs and running again, so you improve the system rather than patching one run.

**Risks:**

- **Cost.** Unattended loops consume tokens continuously. Set iteration and spending limits.
- **Runaway changes.** An agent with broad permissions looping on its own can do damage. Run it in a sandbox or disposable branch, with limited permissions, and review the result.
- **Weak specifications.** Vague specs produce confident, wrong work repeated at scale.
- **Weak checks.** If tests are thin, the loop can "converge" on something that passes but is incorrect.
- **Fit.** The original author reports the technique works best on new projects and is less suited to existing codebases. Treat that as one practitioner's experience, not a universal rule.

## Related Practices

- [Spec-Driven Development](/practices/spec-driven-development/)
- [Planning](/practices/planning/)
- [Orchestrators](/practices/orchestrators/)
- [Test-Driven Development](/practices/test-driven-development/)
- [Context Compaction](/terms/context-compaction/)

## References

- Huntley, G. [Ralph Wiggum as a "software engineer"](https://ghuntley.com/ralph/). 14 July 2025.
