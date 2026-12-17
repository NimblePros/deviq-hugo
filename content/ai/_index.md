---
title: "AI"
description: "An overview of DevIQ's AI-related content: the terms, principles, practices, patterns, and antipatterns of building software with large language models and AI agents."
weight: 5
cascade:
  type: docs
date: 2026-12-17
params:
  image: /ai/images/ai-overview.png
---

![AI in Software Development](./images/ai-overview.png)

Large language models (LLMs) and AI coding agents have quickly become part of everyday software
development. They bring a new vocabulary, new ways of working, and new ways for things to go
wrong. This page collects DevIQ's AI-related content in one place. Each topic lives in the
section where it best fits - a term in Terms, a practice in Practices, and so on - and is
linked from here so it is easy to find.

Much of what works well with AI is not new. Classic principles like
[Progressive Disclosure](/principles/progressive-disclosure/) and
[Separation of Concerns](/principles/separation-of-concerns/), and practices like
[Test-Driven Development](/practices/test-driven-development/), apply just as much - sometimes
more - when an agent is writing the code.

## Table of Contents

- [Terms](#terms)
- [Principles](#principles)
- [Practices](#practices)
- [Patterns](#patterns)
- [Antipatterns](#antipatterns)
- [Related Content](#related-content)

## Terms

The vocabulary you need to understand how LLMs and agents work.

- [Context Compaction](/terms/context-compaction/) - summarize earlier work in a long session to
  free up space in the context window without losing the thread.
- [Context Window](/terms/context-window/) - everything a model can see at once, and the token
  limit that bounds it.
- [Large Language Model (LLM)](/terms/large-language-model/) - a neural network trained on text
  to predict the next token; the engine behind AI assistants and agents.
- [Model Context Protocol (MCP)](/terms/model-context-protocol/) - an open standard for
  connecting AI applications to external tools, data, and prompts.
- [Temperature](/terms/temperature/) - the setting that controls how random a model's output is,
  and a key source of nondeterminism.

## Principles

Guiding ideas for designing systems that include AI.

- [The Determinism Sandwich](/principles/determinism-sandwich/) - wrap the probabilistic model step
  between deterministic input preparation and deterministic verification.
- [Progressive Disclosure](/principles/progressive-disclosure/) - reveal detail on demand rather
  than front-loading it, which is how well-designed agent context, skills, and tools should work.

## Practices

Ways of working effectively with AI coding assistants and agents.

- [Agent Teams](/practices/agent-teams/) - specialized agents with defined roles, such as writer and
  reviewer, that check one another's work.
- [AGENTS.md](/practices/agents-md/) - a repository file that gives coding agents the project
  instructions they need.
- [Orchestrators](/practices/orchestrators/) - a coordinating agent that breaks work into subtasks,
  delegates to workers, and integrates results.
- [Planning](/practices/planning/) - have the agent research and propose a plan that a human approves
  before any code changes.
- [Ralph Loops](/practices/ralph-loops/) - run an agent repeatedly with the same prompt and specs until
  the work converges.
- [Retrieval-Augmented Generation (RAG)](/practices/retrieval-augmented-generation/) - retrieve
  relevant information and add it to the prompt so answers are grounded.
- [Spec-Driven Development](/practices/spec-driven-development/) - treat a written spec as the source
  of truth for plans, tasks, code, and tests.

## Patterns

Reusable structures for organizing agents, prompts, and the files that configure them.

- [Agent Definition Files](/architecture/agent-definition-files/) - files that define a specialized
  agent: its role, tools, model, and system prompt.
- [AI Pipelines](/architecture/ai-pipelines/) - chain LLM calls, tool calls, and deterministic
  checks into a fixed, testable sequence.
- [Prompting Patterns](/design-patterns/prompting-patterns/) - reusable prompt structures such as
  personas, few-shot examples, step-by-step reasoning, and self-critique.
- [Skill Files](/architecture/skill-files/) - packaged instructions an agent loads on demand,
  keeping only a short description in context until needed.

## Antipatterns

Common mistakes when working with AI, and what to do instead.

- [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/) - cramming a whole feature into
  one giant prompt and expecting a complete, correct result.
- [Overshooting Context Windows](/antipatterns/overshooting-context-windows/) - loading an agent with
  more than it can use well, which degrades results and raises cost.

## Related Content

These articles are not primarily about AI, but discuss how it relates to their topics.

- [Amara's Law](/laws/amaras-law/) - we overestimate a technology's short-term effect and
  underestimate its long-term effect, a pattern AI has followed more than once.
- [McLuhan's Law](/laws/mcluhans-law/) - the tools we choose, including AI coding assistants,
  shape how we think and design.
- [Tesler's Law](/laws/teslers-law/) - AI-assisted tooling moves complexity around rather than
  removing it.
- [Architecture Decision Records](/practices/architecture-decision-records/) - AI assistants can
  help draft decision records, but always review what they produce.
