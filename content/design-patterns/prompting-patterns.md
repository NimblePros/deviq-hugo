---
title: Prompting Patterns
date: 2026-12-17
description: Prompting patterns are reusable structures for writing prompts to large language models, such as persona, few-shot examples, step-by-step reasoning, explicit output formats, and self-critique.
params:
  image: /design-patterns/images/prompting-patterns.png
weight: 267
---

![prompting patterns](./images/prompting-patterns.png)

A prompt is the input a [large language model](/terms/large-language-model/) (LLM) receives, and small changes in how it is written can produce large changes in the result. Over time, practitioners have found structures that reliably help with particular problems. Like [design patterns](/design-patterns/) in object-oriented code, _prompting patterns_ are named, reusable solutions to recurring problems: each has an intent, a context in which it applies, and trade-offs.

Prompting patterns are heuristics, not laws. Models differ and improve, so a technique that mattered a great deal for one model may matter little for another, and the only reliable check is to test with your own tasks. This page is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [Anatomy of a Prompt](#anatomy-of-a-prompt)
- [Role / Persona](#role--persona)
- [Context Then Ask](#context-then-ask)
- [Few-Shot Examples](#few-shot-examples)
- [Step-by-Step Reasoning](#step-by-step-reasoning)
- [Explicit Output Format](#explicit-output-format)
- [Ask for Clarification](#ask-for-clarification)
- [Self-Critique](#self-critique)
- [Combining Patterns](#combining-patterns)
- [Limits of Prompting](#limits-of-prompting)
- [Related Content](#related-content)
- [References](#references)

## Anatomy of a Prompt

Most effective prompts are assembled from a few parts. Not every prompt needs all of them:

```mermaid
flowchart TD
    R["Role / persona"] --> C["Context and constraints"]
    C --> E["Examples"]
    E --> T["The task"]
    T --> F["Output format"]
```

Everything in the prompt occupies space in the model's [context window](/terms/context-window/), so each part should earn its place.

## Role / Persona

**Intent.** Set the point of view, expertise, and tone of the response.

**Form.** "You are a senior security reviewer. Review this change for vulnerabilities and explain each finding to a junior developer."

**When to use.** When the audience, level of detail, or priorities matter, such as a code review versus a tutorial.

**Trade-offs.** A role changes emphasis and style, but it does not give the model knowledge or abilities it lacks. Vague roles ("act as an expert") add little. Specific responsibilities and criteria help more than a job title. Persistent roles belong in a reusable file; see [Agent Definition Files](/architecture/agent-definition-files/).

## Context Then Ask

**Intent.** Give the model what it needs to answer well before stating the question.

**Form.** Supply the relevant material (code, requirements, constraints, prior decisions), then ask the question or give the task. Delimit sections clearly, for example with headings or XML-style tags, so the model can tell instructions from data.

**When to use.** Nearly always. Models cannot use information they are not given, and they will fill gaps with plausible guesses.

**Trade-offs.** More context is not always better. Irrelevant material distracts the model and costs tokens. Include what is relevant, and retrieve it on demand rather than pasting everything; see [Retrieval-Augmented Generation](/practices/retrieval-augmented-generation/) and [Progressive Disclosure](/principles/progressive-disclosure/). Longer inputs may also place important details where the model uses them less reliably.

## Few-Shot Examples

**Intent.** Show the model what a good answer looks like instead of describing it.

**Form.** Include a small number of input/output pairs before the real input:

```text
Convert each commit message to imperative mood.

Input: Added retry logic to the payment client
Output: Add retry logic to the payment client

Input: Fixes for the flaky login test
Output: Fix the flaky login test

Input: Updated dependencies
Output:
```

**When to use.** When format, tone, or the boundaries of a task are easier to demonstrate than describe. A prompt with no examples is called _zero-shot_; with several, _few-shot_. The GPT-3 paper popularized the term "few-shot" for supplying examples in the prompt, with no additional training.

**Trade-offs.** Examples cost context. The model tends to imitate them closely, including incidental details, so make them diverse and representative. Poorly chosen examples can bias results.

## Step-by-Step Reasoning

**Intent.** Improve accuracy on problems that need multiple steps by having the model work through intermediate steps before answering. This is often called _chain-of-thought_ prompting.

**Form.** Ask the model to reason step by step, or demonstrate worked reasoning in examples, then state the final answer.

**When to use.** Arithmetic, logic, debugging, planning, and other tasks where the answer depends on a sequence of inferences. Research by Wei and colleagues found that including examples with intermediate reasoning substantially improved performance on such tasks for sufficiently large models.

**Trade-offs.** It uses more output tokens and adds latency, and shows little benefit on simple lookups. The written reasoning is not a guaranteed account of how the model actually arrived at its answer, so do not treat it as proof of correctness. Some current models are designed to reason before responding, in which case explicit step-by-step instructions may be unnecessary; consult your model's documentation. Asking the model to produce a plan before acting is the basis of [Planning](/practices/planning/).

## Explicit Output Format

**Intent.** Make the output predictable enough for a person or program to use.

**Form.** State the structure you want, and show it. For machine consumption, specify a schema:

```text
Return only JSON matching this schema, with no other text:
{
  "summary": string,
  "severity": "low" | "medium" | "high",
  "files": string[]
}
```

**When to use.** Whenever the output feeds another step, such as in an [AI pipeline](/architecture/ai-pipelines/), or when consistency matters.

**Trade-offs.** Prompting for a format does not guarantee it. Validate the result against the schema in code, and retry or repair when it fails. Many APIs offer structured-output features that constrain the output more strongly than a prompt alone; availability varies by provider. A lower [temperature](/terms/temperature/) tends to help consistency.

## Ask for Clarification

**Intent.** Prevent confident work on a misunderstood request.

**Form.** "If any requirement is ambiguous or information is missing, ask me questions before you begin. Do not guess."

**When to use.** Large or ambiguous tasks where a wrong assumption is expensive. It pairs naturally with [Planning](/practices/planning/) and [Spec-Driven Development](/practices/spec-driven-development/), where the open questions are resolved before implementation.

**Trade-offs.** Too many questions slow the work and frustrate users. Limit them to what blocks progress, or ask the model to state its assumptions and proceed.

## Self-Critique

**Intent.** Improve a first draft by having the model review and revise its own output.

**Form.** Generate, then critique against explicit criteria, then revise:

```text
1. Write the function.
2. Review your code for edge cases, error handling, and readability.
3. List any problems you find.
4. Produce a corrected version.
```

**When to use.** When quality criteria can be stated clearly. The Self-Refine paper found that iterating generate, feedback, and refine with a single model improved results across several tasks.

**Trade-offs.** The same model may share its own blind spots, so self-review catches some errors and misses others. Objective checks, such as tests and linters, are stronger than opinion. A separate reviewing agent, as in [Agent Teams](/practices/agent-teams/), adds independence.

## Combining Patterns

Patterns compose. A code-review prompt might assign a role, supply the diff and the project's conventions, request step-by-step analysis, and require findings in a fixed JSON shape. Once a prompt works, do not leave it as an ad hoc string: store it in version control, test it against examples, and put reusable instructions in files that agents load, such as [AGENTS.md](/practices/agents-md/) and [Skill Files](/architecture/skill-files/).

## Limits of Prompting

- **Nondeterminism.** The same prompt can produce different results; see [temperature](/terms/temperature/). Test across several runs.
- **Model dependence.** Prompts tuned for one model may behave differently on another or after a model update.
- **Prompting is not security.** Instructions in a prompt can be overridden by untrusted input in the same context. Enforce important rules in code and permissions.
- **Brittleness.** When a prompt grows long and complicated, restructure the work, for example into a [pipeline](/architecture/ai-pipelines/), rather than piling on instructions.

## Related Content

- [AI Pipelines](/architecture/ai-pipelines/)
- [Skill Files](/architecture/skill-files/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Planning](/practices/planning/)
- [Context Window](/terms/context-window/)
- [AI overview](/ai/)

## References

- Wei, J. et al. [Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://arxiv.org/abs/2201.11903). 2022.
- Brown, T. et al. [Language Models are Few-Shot Learners](https://arxiv.org/abs/2005.14165). 2020.
- Madaan, A. et al. [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651). 2023.
- Your model provider's prompt-engineering guide. Recommendations differ by model and change over time.
