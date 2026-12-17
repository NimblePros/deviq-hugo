---
title: One-Shot Massive Prompts
date: 2026-12-17
description: One-shot massive prompts cram an entire feature's requirements, constraints, and context into a single prompt and expect a complete, correct result in one pass. Break the work into small, verifiable steps instead.
params:
  image: /antipatterns/images/one-shot-massive-prompts.png
weight: 275
---

![one-shot massive prompts](./images/one-shot-massive-prompts.png)

A _one-shot massive prompt_ is a single, enormous request to an AI coding assistant that tries to describe an entire feature or system (requirements, constraints, architecture, edge cases, style rules) and expects a complete, correct result in one pass. The appeal is obvious: write everything down once, press enter, and receive finished software. In practice, the result tends to be a large, plausible-looking pile of code that is hard to verify and often wrong in ways you discover late.

This antipattern is part of DevIQ's [AI](/ai/) content. Its close relative is [Overshooting Context Windows](/antipatterns/overshooting-context-windows/), which is about how much an agent is given to work with rather than how much it is asked to do at once.

## Table of Contents

- [What It Looks Like](#what-it-looks-like)
- [Why It Happens](#why-it-happens)
- [Consequences](#consequences)
- [What to Do Instead](#what-to-do-instead)
- [Comparison to Other Antipatterns](#comparison-to-other-antipatterns)
- [See Also](#see-also)
- [References](#references)

## What It Looks Like

- A prompt that runs to many pages, pasted from a requirements document, with "build all of this" at the end.
- A request that spans several layers at once: database, API, user interface, tests, and deployment.
- A prompt with dozens of rules that the author hopes the model will keep in mind simultaneously.
- Little or no way to check the result except by reading everything it produced.
- When the result is wrong, the response is to add more text to the same prompt and run it again from scratch.

## Why It Happens

- **The first demos worked.** Small, well-defined tasks often succeed in one shot, which suggests that larger tasks will too.
- **It feels efficient.** Writing one prompt seems cheaper than a back-and-forth conversation.
- **Familiarity with specifications.** Teams used to writing complete requirements documents expect the reader to implement them faithfully.
- **Misplaced confidence in the model.** A [large language model](/terms/large-language-model/) produces fluent, authoritative output whether or not it has followed every instruction.

## Consequences

- **Missed or distorted requirements.** In a very long prompt, some instructions get less weight than others, and the model may quietly skip or reinterpret some of them. A 2023 study (see [Lost in the Middle](https://arxiv.org/abs/2307.03172)) found that the models it tested did not use all positions in a long input equally well. Newer models may handle this better, but long prompts still tend to hurt results, so test with your own model.
- **Compounding errors.** An early wrong assumption becomes the foundation for everything generated after it.
- **Unverifiable output.** A thousand generated lines cannot be meaningfully reviewed in one sitting. Reviewers skim, and defects survive.
- **Wasted context.** A huge prompt consumes the [context window](/terms/context-window/) before any work begins, leaving less room for the code, test output, and feedback the agent needs to do the job.
- **Expensive failure.** When the result is wrong, you pay for the whole run again, and you may not know which part is at fault.
- **No steering.** Mistakes are found after the fact instead of corrected along the way.
- **Nondeterminism.** A model's output varies from run to run (see [temperature](/terms/temperature/)), so the same enormous prompt can succeed once and fail the next time.

## What to Do Instead

Treat the model like a capable colleague who works best with a clear, bounded task and quick feedback.

1. **Plan first.** Have the agent research the code and propose an approach, and approve it before any code is written. See [Planning](/practices/planning/).
2. **Write a specification, then work from it in slices.** Keep a durable description of what you are building and derive tasks from it. See [Spec-Driven Development](/practices/spec-driven-development/).
3. **Break the work into small, verifiable steps.** Each step should have a result you can check in a few minutes, ideally by running a test. [Vertical slices](/practices/vertical-slices/) and [Test-Driven Development](/practices/test-driven-development/) fit well here.
4. **Give each step only the context it needs.** Put standing rules in a file such as [AGENTS.md](/practices/agents-md/) and let the agent pull in detail on demand, following [Progressive Disclosure](/principles/progressive-disclosure/).
5. **Iterate with feedback.** Run the tests, read the diff, correct course, and continue. Fix a misunderstanding in the next step instead of rewriting the whole prompt.
6. **Automate the loop when the steps are well understood.** A fixed sequence is an [AI pipeline](/architecture/ai-pipelines/); repeating small tasks against a spec and a task list is a [Ralph loop](/practices/ralph-loops/).
7. **Write each prompt well.** Each small prompt should still be clear and specific. See [Prompting Patterns](/design-patterns/prompting-patterns/).

None of this means prompts must be short. A detailed prompt for one well-bounded task is good. The antipattern is asking for too much, with too little verification, in a single pass.

## Comparison to Other Antipatterns

One-shot massive prompts echo older mistakes:

- [Big Design Up Front](/antipatterns/big-design-up-front/) assumes a complete design can be written first and executed faithfully. A massive prompt makes the same bet, with the implementation done by a model instead of a team.
- [Fast Beats Right](/antipatterns/fast-beats-right/) trades correctness for speed. Generating everything at once feels fast, but verification and rework usually cost more than the time saved.

## See Also

- [Overshooting Context Windows](/antipatterns/overshooting-context-windows/)
- [Planning](/practices/planning/)
- [Spec-Driven Development](/practices/spec-driven-development/)
- [Ralph Loops](/practices/ralph-loops/)
- [AI Pipelines](/architecture/ai-pipelines/)
- [Prompting Patterns](/design-patterns/prompting-patterns/)
- [Context Window](/terms/context-window/)
- [AI overview](/ai/)

## References

- Liu, N. et al. [Lost in the Middle: How Language Models Use Long Contexts](https://arxiv.org/abs/2307.03172). 2023.
- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Describes prompt chaining, which decomposes a task into a sequence of steps.)
