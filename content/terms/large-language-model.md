---
title: "Large Language Model (LLM)"
date: 2026-12-17
description: A large language model (LLM) is a neural network trained on vast amounts of text to predict the next token in a sequence. It is the foundation of modern AI coding assistants and agents.
params:
  image: /terms/images/large-language-model.png
weight: 62
---

![Large Language Model (LLM)](./images/large-language-model.png)

A _large language model_ (LLM) is a neural network trained on very large amounts of text (and, increasingly, code, images, and other data) to predict the next piece of a sequence. Given some input text, the model produces a probability distribution over what should come next, picks one option, appends it, and repeats. Repeated many times, this simple loop produces essays, answers, summaries, and source code.

LLMs are the engine inside most AI chat assistants and coding agents. Understanding what they are, and what they are not, helps you use them effectively and anticipate where they fail. This term is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [How an LLM Works](#how-an-llm-works)
- [Tokens](#tokens)
- [Training](#training)
- [What LLMs Are Good At](#what-llms-are-good-at)
- [Limitations](#limitations)
- [LLMs, Agents, and Tools](#llms-agents-and-tools)
- [See Also](#see-also)
- [References](#references)

## How an LLM Works

Most modern LLMs use the _transformer_ architecture, introduced in 2017. Transformers use a mechanism called _attention_ to weigh how relevant each part of the input is to every other part, which lets the model capture relationships across long passages of text.

The loop at inference time (when you use a trained model, as opposed to training it) looks like this:

```mermaid
flowchart LR
    A["Prompt text"] --> B["Tokenizer"]
    B --> C["Model:<br/>score every<br/>possible next token"]
    C --> D["Sample one token<br/>(see temperature)"]
    D --> E["Append to<br/>the sequence"]
    E -->|"repeat until done"| C
    E --> F["Detokenize<br/>to output text"]
```

The model never "looks up" an answer. It computes probabilities from the patterns it learned during training and the text currently in its [context window](/terms/context-window/). How the next token is chosen from those probabilities is controlled by settings such as [temperature](/terms/temperature/).

## Tokens

LLMs do not read characters or words directly. A _tokenizer_ splits text into _tokens_, which are chunks that are often a whole common word, part of a longer word, or a few characters of punctuation or code. The exact tokenization differs between models, so the same text can have a different token count in each one.

Tokens matter because they are the unit of everything practical: the size of the [context window](/terms/context-window/), the cost of a request, and the speed of a response are all measured in tokens.

## Training

Building an LLM usually involves several stages:

1. **Pretraining.** The model learns to predict the next token across a huge corpus of text. This is where most of its general knowledge of language, facts, and code patterns comes from.
2. **Post-training.** Additional training, such as instruction tuning and reinforcement learning from human or automated feedback, shapes the model to follow instructions, hold a conversation, use tools, and avoid unwanted behavior.

After training, the model's weights are fixed. It does not learn from your conversation. Anything it appears to "remember" within a session is simply text that is still present in its context.

## What LLMs Are Good At

LLMs are strong at tasks that involve language and pattern recognition:

- Drafting and rewriting text and code
- Summarizing and explaining material
- Translating between languages, formats, or programming languages
- Extracting structure from unstructured text
- Answering questions about material provided in the prompt

## Limitations

Several limitations follow directly from how LLMs work:

- **Hallucination.** Because the model generates plausible text rather than retrieving verified facts, it can state incorrect information confidently. Always verify output that matters.
- **Knowledge cutoff.** The model knows only what was in its training data. It does not know about events or library versions that appeared afterward unless you supply that information.
- **Limited context.** The model can only consider what fits in its [context window](/terms/context-window/).
- **Nondeterminism.** Output can vary from run to run, depending on [temperature](/terms/temperature/) and other sampling settings.
- **No built-in access to your systems.** A bare model can only produce text. Reaching files, APIs, and databases requires additional machinery such as the [Model Context Protocol](/terms/model-context-protocol/).

Given these limits, it is worth reading [Tesler's Law](/laws/teslers-law/) and [McLuhan's Law](/laws/mcluhans-law/) alongside any adoption plan: AI tooling tends to move complexity around rather than remove it, and the tools you choose shape how you work.

## LLMs, Agents, and Tools

An LLM by itself takes text in and returns text out. An _AI agent_ wraps an LLM in a loop: the model proposes an action (such as reading a file or running a test), a program carries out that action, the result is fed back into the model's context, and the cycle repeats until the task is done. Protocols like [MCP](/terms/model-context-protocol/) standardize how agents connect to the tools and data they act on, and techniques like [context compaction](/terms/context-compaction/) keep long-running agent sessions within the model's limits.

## See Also

- [Context Window](/terms/context-window/)
- [Context Compaction](/terms/context-compaction/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)
- [Temperature](/terms/temperature/)
- [Progressive Disclosure](/principles/progressive-disclosure/)
- [AI overview](/ai/)

## References

- Vaswani, A. et al. [Attention Is All You Need](https://arxiv.org/abs/1706.03762). 2017.
- Brown, T. et al. [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165). 2020.
- Ouyang, L. et al. [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155). 2022.
