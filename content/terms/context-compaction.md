---
title: Context Compaction
date: 2026-12-17
description: Context compaction summarizes older parts of a conversation or agent session so that the important information survives while freeing space in the model's context window.
params:
  image: /terms/images/context-compaction.png
weight: 42
---

![Context Compaction](./images/context-compaction.png)

_Context compaction_ is the process of replacing a long conversation history with a shorter summary so that a session can continue after it nears the limit of the model's [context window](/terms/context-window/). The summary keeps what matters, such as goals, decisions, and current state, and discards what does not, such as raw tool output and dead ends.

Compaction matters most in long-running agent sessions, where reading files and running commands can fill the window long before the work is done. This term is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Why Compaction Exists](#why-compaction-exists)
- [How It Works](#how-it-works)
- [What Gets Kept and What Gets Lost](#what-gets-kept-and-what-gets-lost)
- [Related Techniques](#related-techniques)
- [Practical Guidance](#practical-guidance)
- [See Also](#see-also)
- [References](#references)

## Why Compaction Exists

A [large language model](/terms/large-language-model/) has no memory outside its context. Once the window is full, the application must either stop, silently drop the oldest content, or reduce what is there. Simply truncating the oldest messages can remove the original task description, so the model forgets what it was asked to do. Compaction is a more careful way to make room.

## How It Works

Most implementations follow the same pattern: when the context approaches a threshold (or when the user requests it), the model is asked to summarize the conversation so far. The summary replaces the earlier messages, and work continues from there.

```mermaid
flowchart LR
    A["Long session<br/>near the limit"] --> B["Ask the model to<br/>summarize progress"]
    B --> C["Summary:<br/>goals, decisions,<br/>open tasks, key files"]
    C --> D["New, short context:<br/>instructions + summary<br/>+ recent messages"]
    D --> E["Continue working"]
```

Some systems apply compaction automatically, some on demand, and some at the API level. The details differ by tool, but the idea is the same: trade detail for room.

## What Gets Kept and What Gets Lost

A good summary preserves:

- The original goal and constraints
- Decisions made and the reasons for them
- The current state of the work and the next steps
- References to important files, identifiers, and commands

Compaction is lossy. Nuance, exact wording, and incidental details can disappear, and the summary itself is model-generated text that can contain mistakes. If an instruction was important and only appeared once in the earlier conversation, it may not survive. Details you cannot afford to lose should live somewhere more durable than the conversation.

## Related Techniques

Compaction is one of several ways to manage context:

- **Clearing old tool results.** Large tool outputs can be dropped once they have served their purpose, keeping the conversation but not the bulk.
- **Persistent notes and memory.** The agent writes key facts to a file or store outside the context and reads them back when needed.
- **Persistent instruction files.** Project conventions and standing rules belong in files that are loaded into every session, so they are never at the mercy of a summary.
- **Subagents.** Delegating a subtask to a separate agent keeps its detailed exploration out of the main context; only the result comes back.
- **Starting a new session.** For an unrelated task, a clean window is often better than a compacted one.

## Practical Guidance

- **Compact at natural breakpoints**, such as after finishing a subtask, rather than in the middle of a delicate change.
- **Give the summarizer guidance** when the tool allows it, for example by saying what to be sure to preserve.
- **Restate critical instructions** after compaction if the model appears to have lost them.
- **Prefer prevention.** Keeping the context lean from the start, using [Progressive Disclosure](/principles/progressive-disclosure/), delays the need to compact at all.

## See Also

- [Context Window](/terms/context-window/)
- [Large Language Model (LLM)](/terms/large-language-model/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [AI overview](/ai/)

## References

- Liu, N. et al. [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). 2023.
- Documentation for the AI tool or API you use. Compaction behavior, triggers, and controls vary by product.
