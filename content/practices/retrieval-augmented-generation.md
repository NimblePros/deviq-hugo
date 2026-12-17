---
title: "Retrieval-Augmented Generation (RAG)"
date: 2026-12-17
description: Retrieval-augmented generation (RAG) improves a language model's answers by retrieving relevant information from external sources and adding it to the prompt at request time.
params:
  image: /practices/images/retrieval-augmented-generation.png
weight: 225
---

![Retrieval-Augmented Generation (RAG)](./images/retrieval-augmented-generation.png)

A [large language model](/terms/large-language-model/) (LLM) knows only what was in its training data, and that data has a cutoff date and excludes your private documents and code. Ask it about your company's refund policy or last week's API change and it may guess, confidently and incorrectly. _Retrieval-augmented generation_ (RAG) addresses this by looking up relevant information when a question is asked and placing it in the model's prompt, so the model answers from supplied evidence instead of memory.

The term comes from a 2020 research paper by Lewis and colleagues. Today it describes a broad family of techniques for grounding model output in external data. RAG is part of DevIQ's [AI](/ai/) content and builds on the [context window](/terms/context-window/) term.

## Table of Contents

- [How RAG Works](#how-rag-works)
- [Indexing](#indexing)
- [Retrieval](#retrieval)
- [Generation](#generation)
- [RAG in Coding Agents](#rag-in-coding-agents)
- [RAG vs. Other Approaches](#rag-vs-other-approaches)
- [Common Pitfalls](#common-pitfalls)
- [Related Practices](#related-practices)
- [References](#references)

## How RAG Works

RAG has an offline phase that prepares data and an online phase that answers questions:

```mermaid
flowchart LR
    subgraph Offline["Indexing (offline)"]
        D["Documents,<br/>code, tickets"] --> C["Split into chunks"]
        C --> E["Create embeddings"]
        E --> V[("Search index /<br/>vector store")]
    end
    subgraph Online["Query time"]
        Q["User question"] --> S["Search index"]
        V --> S
        S --> T["Top-ranked chunks"]
        T --> P["Build prompt:<br/>question + chunks"]
        P --> L["LLM"]
        L --> A["Answer<br/>with sources"]
    end
```

## Indexing

Source material is split into _chunks_ small enough to retrieve precisely. Each chunk is converted into an _embedding_, a list of numbers produced by an embedding model so that chunks with similar meaning end up near each other. Embeddings and the original text are stored in a search index, commonly a vector database or a database with vector search support.

Chunking matters more than it appears. Chunks that are too small lose surrounding meaning; chunks that are too large dilute relevance and waste [context window](/terms/context-window/) space. Splitting along natural boundaries, such as headings, functions, or paragraphs, generally works better than splitting at arbitrary character counts. Keep metadata, such as source, title, and date, with each chunk.

## Retrieval

At query time, the question is embedded and compared with the stored embeddings to find the most similar chunks. Many systems improve results by combining approaches:

- **Hybrid search.** Combine semantic (vector) search with keyword search, since exact identifiers and error codes are often better found by keyword.
- **Reranking.** Use a second model to reorder the candidates by relevance.
- **Filtering.** Restrict by metadata, such as product version or the user's access rights.
- **Query rewriting.** Have the model rephrase an ambiguous question before searching.

## Generation

The retrieved chunks are inserted into the prompt along with the question and instructions such as "answer using only the provided sources, and say so if they do not contain the answer." The model then generates a response. Asking it to cite the chunks it used lets users verify the answer. A lower [temperature](/terms/temperature/) can make answers more consistent for factual question answering.

## RAG in Coding Agents

Coding agents use retrieval constantly, though not always with embeddings. When an agent searches a codebase with grep, reads a file, or queries documentation through a [Model Context Protocol](/terms/model-context-protocol/) server, it is retrieving information to add to its context. Some tools additionally build a semantic index of the repository. Either way, the principle is the same as [Progressive Disclosure](/principles/progressive-disclosure/): do not load everything up front; fetch the relevant parts when they are needed.

## RAG vs. Other Approaches

| Approach | Best when | Trade-offs |
| --- | --- | --- |
| Put everything in the prompt | The material is small and fits the [context window](/terms/context-window/) | Simple; cost and distraction grow with size |
| RAG | The knowledge base is large, changing, or private | Adds a retrieval system to build and tune |
| Fine-tuning | You need to change style, format, or behavior | Poor for frequently changing facts; requires training |

These approaches combine. RAG is usually the first thing to try for adding knowledge, because updating the index is cheaper and faster than retraining a model, and answers can point back to their sources.

## Common Pitfalls

- **Retrieval failures masquerade as model failures.** If the right chunk is not retrieved, the model cannot use it. Evaluate retrieval separately from generation.
- **Irrelevant or conflicting chunks.** Extra context can distract the model or contradict itself.
- **Stale index.** Data changes; the index needs a refresh process.
- **Access control.** Retrieve only what the requesting user is allowed to see. A shared index can leak restricted content.
- **Prompt injection.** Retrieved text is untrusted input. A document containing instructions can try to steer the model, so do not give a RAG-enabled agent powerful tools without safeguards.
- **Hallucination persists.** Grounding reduces but does not eliminate fabricated answers. Require citations and spot-check them.

## Related Practices

- [Progressive Disclosure](/principles/progressive-disclosure/)
- [Spec-Driven Development](/practices/spec-driven-development/)
- [AGENTS.md](/practices/agents-md/)
- [Context Window](/terms/context-window/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)

## References

- Lewis, P. et al. [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401). 2020.
- Gao, Y. et al. [Retrieval-Augmented Generation for Large Language Models: A Survey](https://arxiv.org/abs/2312.10997). 2023.
