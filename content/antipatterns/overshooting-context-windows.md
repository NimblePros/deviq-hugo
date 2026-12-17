---
title: Overshooting Context Windows
date: 2026-12-17
description: Overshooting context windows means loading an AI agent with more than it can use well, such as whole repositories, giant tool outputs, and endless sessions, which degrades results and raises cost.
params:
  image: /antipatterns/images/overshooting-context-windows.png
weight: 282
---

![overshooting context windows](./images/overshooting-context-windows.png)

_Overshooting the context window_ means putting more into an AI agent's context than it can use well. Sometimes the material exceeds the limit outright and gets truncated. More often it fits technically but crowds the window so thoroughly that the agent loses track of what matters. Typical forms are pasting an entire repository or documentation set into a prompt, letting a single session run for hours, and allowing tools to dump huge outputs into the conversation.

The assumption behind it is that more information can only help. For a [large language model](/terms/large-language-model/), it frequently does not. This antipattern is part of DevIQ's [AI](/ai/) content, and it pairs with [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/), which is about asking for too much at once.

## Table of Contents

- [What It Looks Like](#what-it-looks-like)
- [Why It Happens](#why-it-happens)
- [Consequences](#consequences)
- [What to Do Instead](#what-to-do-instead)
- [See Also](#see-also)
- [References](#references)

## What It Looks Like

- "Here is the whole codebase. Now fix the bug."
- Dozens of connected tools and servers, each adding long descriptions to every request. See [Model Context Protocol](/terms/model-context-protocol/).
- A single chat session that spans several unrelated tasks, accumulating old output.
- A command that prints thousands of lines of logs or test output straight into the conversation.
- An instruction file that has grown to hundreds of lines of rules, most of which are irrelevant to the task at hand. See [AGENTS.md](/practices/agents-md/).
- Repeating the same instruction again and again because the agent keeps ignoring it.

## Why It Happens

- **Bigger windows look like permission.** As context windows have grown, it is tempting to fill them. Fitting in the [context window](/terms/context-window/) is not the same as being used well.
- **Fear of leaving something out.** Including everything feels safer than choosing what is relevant.
- **Convenience.** It is easier to paste a whole folder than to work out which files matter.
- **Invisible growth.** Tool output, file reads, and conversation history accumulate quietly until the session degrades.

## Consequences

- **Degraded attention.** A 2023 study ("[Lost in the Middle](https://arxiv.org/abs/2307.03172)") found that the models it tested used information at the beginning and end of a long input more reliably than information in the middle. Newer models may handle this better, but crowded contexts still tend to hurt results, so test with your own model.
- **Forgotten or ignored instructions.** Rules stated early in a long session compete with everything that followed.
- **Distraction.** Irrelevant code and stale output pull the model toward the wrong files, outdated assumptions, and contradictory information.
- **Higher cost and latency.** Every token is processed on every request, so a bloated context makes each step slower and more expensive.
- **Truncation or lossy compression.** When the limit is hit, the tool may drop old content or summarize it. Either can silently remove the original task or key decisions. See [Context Compaction](/terms/context-compaction/).
- **Harder debugging.** When the agent misbehaves, it is difficult to tell what in a huge context caused it.

## What to Do Instead

Aim for the smallest context that contains what the task needs.

1. **Reveal detail on demand.** Give the agent a map, such as a short summary and pointers, and let it read specific files when needed. This is [Progressive Disclosure](/principles/progressive-disclosure/) applied to agents.
2. **Retrieve instead of pasting.** Search for the relevant passages and add only those. See [Retrieval-Augmented Generation](/practices/retrieval-augmented-generation/).
3. **Load know-how when it is needed.** Keep procedures in [Skill Files](/architecture/skill-files/) that load only when a task matches, instead of in a permanent instruction file.
4. **Delegate noisy work.** Let a subagent do the exploring in its own fresh context and return a short summary. See [Orchestrators](/practices/orchestrators/).
5. **Limit tool output.** Filter, truncate, or summarize command results before they enter the conversation, and connect only the tools a task needs.
6. **Start a new session for a new task.** An unrelated task does not need the previous one's history.
7. **Compact deliberately.** When a long session must continue, summarize at a natural breakpoint and check that the key instructions survived. See [Context Compaction](/terms/context-compaction/).
8. **Keep standing instructions short.** Trim rules that no longer apply, and keep persistent files focused.
9. **Break work into smaller tasks.** Smaller tasks need less context. See [Planning](/practices/planning/) and [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/).

## See Also

- [Context Window](/terms/context-window/)
- [Context Compaction](/terms/context-compaction/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [Retrieval-Augmented Generation](/practices/retrieval-augmented-generation/)
- [Skill Files](/architecture/skill-files/)
- [Orchestrators](/practices/orchestrators/)
- [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/)
- [AI overview](/ai/)

## References

- Liu, N. et al. [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). 2023.
- Your agent tool's documentation on context limits, compaction, and session management. Behavior varies by product and changes over time.
