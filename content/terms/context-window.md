---
title: Context Window
date: 2026-12-17
description: A model's context is everything it can see when generating a response. The context window is the maximum amount of text, measured in tokens, that fits in that context.
params:
  image: /terms/images/context-window.png
weight: 44
---

![Context Window](./images/context-window.png)

In the world of [large language models](/terms/large-language-model/) (LLMs), _context_ is everything the model can see when it generates a response: the system instructions, the conversation so far, files and tool results that have been added, and the response it is currently writing. The _context window_ is the maximum amount of that material, measured in [tokens](/terms/large-language-model/#tokens), that the model can handle at one time.

The model has no memory beyond its context. If something is not in the window, the model cannot use it. This is the single most important constraint when working with AI coding assistants and agents, and it is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [What Goes in the Context](#what-goes-in-the-context)
- [Why the Window Is Limited](#why-the-window-is-limited)
- [A Bigger Window Is Not a Free Lunch](#a-bigger-window-is-not-a-free-lunch)
- [Working Within the Window](#working-within-the-window)
- [See Also](#see-also)
- [References](#references)

## What Goes in the Context

Everything the model reads, and everything it writes, counts against the window:

- System prompt and agent instructions
- Descriptions of available tools, such as those exposed by [MCP](/terms/model-context-protocol/) servers
- Your messages and the model's previous replies
- Files, search results, and command output pulled in by an agent
- The model's own in-progress output

```mermaid
flowchart TB
    subgraph W["Context window (fixed token budget)"]
        direction TB
        A["System prompt + instructions"]
        B["Tool definitions"]
        C["Conversation history"]
        D["Files and tool results"]
        E["Model output"]
    end
    W --> F["Next token prediction"]
```

All of these compete for the same budget. A long agent session that reads many files can fill the window with material that was useful ten steps ago and is not useful now.

## Why the Window Is Limited

The attention mechanism at the heart of the transformer architecture compares tokens with one another, so the cost of processing a sequence grows quickly with its length. Larger windows require more memory and computation, which is why limits exist and why they vary by model. Window sizes have grown dramatically, from a few thousand tokens in early models to hundreds of thousands of tokens, and over a million in some models, but they remain finite.

## A Bigger Window Is Not a Free Lunch

Fitting in the window is not the same as being used well. A 2023 study found that the models it tested used information at the beginning and end of a long input more reliably than information buried in the middle. Newer models may handle this better, but crowded contexts still tend to hurt results, so test with your own model. In practice, a crowded context tends to lead to:

- **Higher cost and latency.** Every token is processed on every request.
- **Distraction.** Irrelevant material can pull the model away from the task.
- **Contradictions.** Stale or conflicting information stays visible alongside current information.

More context is not automatically better context. The goal is the _right_ information, not the _most_ information.

## Working Within the Window

Several practices help you spend the budget wisely:

- **Start fresh for unrelated tasks.** A new session starts with an empty window instead of the leftovers of the last task.
- **Be specific.** Point the model at the relevant files or functions instead of pasting an entire codebase.
- **Load detail on demand.** [Progressive Disclosure](/principles/progressive-disclosure/) applies directly: give the model a small index of what exists and let it fetch details only when needed.
- **Keep tool lists lean.** Only connect the tools a task requires.
- **Compact long sessions.** When a session nears its limit, [context compaction](/terms/context-compaction/) summarizes earlier work so the task can continue.

## See Also

- [Large Language Model (LLM)](/terms/large-language-model/)
- [Context Compaction](/terms/context-compaction/)
- [Overshooting Context Windows](/antipatterns/overshooting-context-windows/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [AI overview](/ai/)

## References

- Liu, N. et al. [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). 2023.
- Vaswani, A. et al. [Attention Is All You Need](https://arxiv.org/abs/1706.03762). 2017.
