---
title: AI Pipelines
date: 2026-12-17
description: An AI pipeline chains LLM calls, tool calls, and deterministic steps such as validation and tests into a fixed sequence, trading flexibility for predictability.
params:
  image: /architecture/images/ai-pipelines.png
weight: 130
---

![AI pipelines](./images/ai-pipelines.png)

An _AI pipeline_ is a fixed sequence of steps in which some steps are calls to a [large language model](/terms/large-language-model/) (LLM), some are tool calls, and some are ordinary deterministic code, such as validation, tests, and linters. The output of each step feeds the next. The path through the steps is decided by you in advance, not by the model.

The page is titled "AI Pipelines" to distinguish it from CI/CD pipelines for building and deploying software (see [Continuous Integration](/practices/continuous-integration/)). The two can be related, since an AI pipeline may run inside a CI job, but they are different ideas. This pattern is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [The Problem](#the-problem)
- [How It Works](#how-it-works)
- [Example: Issue to Pull Request](#example-issue-to-pull-request)
- [Deterministic Steps](#deterministic-steps)
- [Pipelines vs. Orchestrators vs. Agent Teams](#pipelines-vs-orchestrators-vs-agent-teams)
- [Tradeoffs](#tradeoffs)
- [Guidelines](#guidelines)
- [Related Content](#related-content)
- [References](#references)

## The Problem

Asking a single prompt to do a large job tends to produce uneven results: steps get skipped, details are forgotten, and it is hard to tell where things went wrong. Letting an agent decide each step freely is flexible but unpredictable, costly, and difficult to test.

When the task has a known shape, you can keep the model on rails. Break the job into stages, give each stage one focused prompt, and check the result between stages.

## How It Works

Anthropic's "Building effective agents" describes this fixed form as _prompt chaining_: a task is decomposed into a sequence of steps, each LLM call processes the output of the previous one, and programmatic checks ("gates") can be added at any point to make sure the process is on track. Adding non-LLM steps and tool calls turns the chain into a full pipeline.

```mermaid
flowchart LR
    A["Input"] --> B["LLM step:<br/>extract requirements"]
    B --> C{"Gate:<br/>schema valid?"}
    C -->|"no"| B
    C -->|"yes"| D["LLM step:<br/>generate code"]
    D --> E["Tool step:<br/>compile and run tests"]
    E --> F{"Gate:<br/>tests pass?"}
    F -->|"no, up to N tries"| D
    F -->|"yes"| G["LLM step:<br/>write summary"]
    G --> H["Output"]
```

Each step has a clear input and output, so you can log, test, and improve it separately.

## Example: Issue to Pull Request

A pipeline that turns an issue into a reviewed change might run these stages:

1. **Intake (LLM).** Summarize the issue and extract acceptance criteria as structured data.
2. **Validate (code).** Check the extraction against a schema. Retry or stop if it fails.
3. **Plan (LLM).** Propose changes to specific files. See [Planning](/practices/planning/).
4. **Implement (LLM + tools).** Edit files.
5. **Verify (code).** Build, run tests, and run linters. On failure, feed the errors back to step 4, up to a retry limit.
6. **Review (LLM).** Check the diff against the criteria, ideally with a different prompt or a separate agent.
7. **Publish (code).** Open a pull request for a human to review.

The model handles language-heavy work; code handles everything that has a right answer.

## Deterministic Steps

The strength of a pipeline is that many steps do not involve a model at all. Compilers, test runners, linters, schema validators, and static analysis give exact, repeatable answers, and they catch errors the model cannot see in its own output. A failure gate also gives the model concrete feedback to act on. Practices like [Test-Driven Development](/practices/test-driven-development/) fit naturally here, because tests are an executable definition of done.

Because model output varies from run to run (see [temperature](/terms/temperature/)), deterministic gates also reduce the effect of that variation on the end result.

## Pipelines vs. Orchestrators vs. Agent Teams

| | AI pipeline | [Orchestrator](/practices/orchestrators/) | [Agent team](/practices/agent-teams/) |
| --- | --- | --- | --- |
| Who decides the steps | You, in advance | A coordinating agent, at run time | Defined roles and handoffs |
| Predictability | High | Lower | Moderate |
| Flexibility | Low | High | Moderate |
| Best for | Well-understood, repeatable tasks | Open-ended tasks with unpredictable subtasks | Work that benefits from different perspectives |

These combine. One stage of a pipeline can itself be an orchestrator or a team, and an orchestrator can invoke a pipeline as a tool. A sensible default is the simplest structure that works: a single prompt, then a pipeline, then an orchestrator, moving to the more dynamic form only when the task demands it.

A [Ralph loop](/practices/ralph-loops/) is a related structure: it repeats a pipeline-like pass until work converges, instead of running it once.

## Tradeoffs

### Benefits

- Predictable and testable, with each stage observable.
- Focused prompts keep each [context window](/terms/context-window/) small.
- Deterministic gates catch errors early.
- Cheaper stages can use smaller models; harder stages can use stronger ones.

### Costs

- Rigid. Unexpected situations that the pipeline did not anticipate may fail or produce poor results.
- Errors in early stages propagate unless a gate catches them.
- Latency grows with the number of sequential calls.
- A pipeline is software and needs maintenance, tests, and versioning like any other.

## Guidelines

- **Start with one prompt.** Add stages only when a single prompt fails in a way that decomposition fixes.
- **Define each stage's contract.** Specify its input and its output format, and validate the output in code. See [Prompting Patterns](/design-patterns/prompting-patterns/).
- **Put gates at the boundaries**, and cap retries so failures end in a clear error instead of an endless loop.
- **Pass only what the next stage needs.** Large intermediate outputs waste context.
- **Keep humans at the high-stakes points**, such as approving a plan or merging a change.
- **Log every stage** so failures can be diagnosed.
- **Do not hide non-determinism.** Evaluate the pipeline over many runs, not one.

## Related Content

- [Orchestrators](/practices/orchestrators/)
- [Agent Teams](/practices/agent-teams/)
- [Ralph Loops](/practices/ralph-loops/)
- [Planning](/practices/planning/)
- [Prompting Patterns](/design-patterns/prompting-patterns/)
- [Agent Definition Files](/architecture/agent-definition-files/)
- [Model Context Protocol (MCP)](/terms/model-context-protocol/)
- [The Determinism Sandwich](/principles/determinism-sandwich/)
- [AI overview](/ai/)

## References

- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Describes prompt chaining and contrasts workflows with agents.)
