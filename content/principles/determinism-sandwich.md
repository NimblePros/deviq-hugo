---
title: "The Determinism Sandwich"
date: 2026-12-17
description: "The Determinism Sandwich, also called Deterministic Shell, Probabilistic Core, wraps a probabilistic AI step between deterministic layers that prepare its input and verify its output."
params:
  image: /principles/images/determinism-sandwich.png
weight: 35
---

![determinism sandwich](./images/determinism-sandwich.png)

The output of a [large language model](/terms/large-language-model/) (LLM) is probabilistic: the same input can produce different results from run to run (see [temperature](/terms/temperature/)), and the result can be fluent and wrong. Most of the software around it is deterministic: it does the same thing every time and can be tested, reasoned about, and trusted. The _Determinism Sandwich_ is the principle of keeping those two worlds separate by placing the probabilistic step between deterministic layers. It is also known as **Deterministic Shell, Probabilistic Core**.

Use the model only for the parts of a task that genuinely need language or judgment. Everything that can be deterministic stays deterministic: preparing the model's input, constraining what it may do, and checking what it produces. This principle is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [The Idea](#the-idea)
- [The Top Slice: Deterministic Input](#the-top-slice-deterministic-input)
- [The Filling: The Probabilistic Core](#the-filling-the-probabilistic-core)
- [The Bottom Slice: Deterministic Verification](#the-bottom-slice-deterministic-verification)
- [Example](#example)
- [Where the Name Comes From](#where-the-name-comes-from)
- [Benefits](#benefits)
- [Limits](#limits)
- [Applying the Principle](#applying-the-principle)
- [See Also](#see-also)
- [References](#references)

## The Idea

```mermaid
flowchart TD
    A["Request"] --> B["Deterministic shell (in):<br/>validate input, assemble context,<br/>apply templates and constraints"]
    B --> C["Probabilistic core:<br/>LLM generates a result"]
    C --> D["Deterministic shell (out):<br/>parse, validate schema, run tests,<br/>linters, and policy checks"]
    D -->|"checks pass"| E{"High stakes?"}
    D -->|"checks fail"| F["Retry with feedback,<br/>fall back, or stop"]
    F --> C
    E -->|"yes"| G["Human approval"]
    E -->|"no"| H["Accept result"]
    G --> H
```

The model is the filling. Code you control forms the slices above and below it, so the unpredictable part is bounded on both sides.

## The Top Slice: Deterministic Input

Before the model runs, ordinary code controls what it sees and what it is allowed to do:

- **Validate and normalize input.** Reject malformed requests before spending tokens on them. See [Parse, Don't Validate](/principles/parse-dont-validate/).
- **Assemble context deterministically.** Choose which files, records, or documents to include with explicit rules or retrieval, instead of relying on the model to find them. See [Retrieval-Augmented Generation](/practices/retrieval-augmented-generation/).
- **Use templates.** Build prompts from tested templates with clear sections. See [Prompting Patterns](/design-patterns/prompting-patterns/).
- **Constrain the task.** Give the model one narrow job, a fixed output format, and only the tools it needs. See the [AI Pipelines](/architecture/ai-pipelines/) pattern.
- **Control the flow.** Let code, not the model, decide which step comes next and when the work is finished.

## The Filling: The Probabilistic Core

The model does what only a model can do: interpret ambiguous language, summarize, draft, classify, propose a plan, or write code. Keep this part small and focused. A smaller task is easier to constrain, easier to check, and less sensitive to run-to-run variation. A lower [temperature](/terms/temperature/) reduces variation but does not eliminate it, so do not rely on settings alone.

## The Bottom Slice: Deterministic Verification

After the model responds, deterministic checks decide whether the result is acceptable. The model's output is treated as untrusted input:

- **Parse and validate structure.** Confirm the output matches the expected schema and types. Make invalid states unrepresentable where you can. See [Make Illegal States Unrepresentable](/principles/make-illegal-states-unrepresentable/).
- **Run executable checks.** Compile, run tests, run linters and static analysis. Tests provide an exact definition of done. See [Test-Driven Development](/practices/test-driven-development/).
- **Enforce policy.** Check permissions, allowed actions, and limits in code, not in the prompt.
- **Fail fast, and recover deliberately.** When a check fails, retry with the error as feedback (with a limit), fall back to a safe default, or stop. See [Fail Fast](/principles/fail-fast/).
- **Require human approval for high-stakes actions.** Merging, deploying, deleting, or spending money should pass through a person.

This is the same idea a [Ralph loop](/practices/ralph-loops/) uses when automated checks reject bad work, and that [Spec-Driven Development](/practices/spec-driven-development/) uses when tests derived from a specification verify the result.

## Example

A C# sketch that asks a model to classify a support ticket. The model call is the only probabilistic step. `chatClient`, `TriagePrompt`, and `TriageDto` are assumed, illustrative types; substitute your SDK and your own prompt and DTO classes.

```csharp
public enum Priority { Low, Medium, High }

public record TicketTriage(Priority Priority, string Summary);

public async Task<TicketTriage> TriageAsync(string ticketText, CancellationToken ct)
{
    // Top slice: deterministic input validation and prompt assembly.
    if (string.IsNullOrWhiteSpace(ticketText) || ticketText.Length > 8_000)
        throw new ArgumentException("Ticket text is missing or too long.");

    var prompt = TriagePrompt.Build(ticketText); // tested template + fixed JSON schema

    for (var attempt = 1; attempt <= 3; attempt++)
    {
        // Filling: the only probabilistic step.
        var response = await chatClient.GetResponseAsync(prompt, ct);

        // Bottom slice: deterministic parsing and validation.
        if (TryParseTriage(response.Text, out var triage))
            return triage;

        // Retry with feedback, within a limit.
        prompt = TriagePrompt.WithError(ticketText, response.Text);
    }

    // Fallback when the model cannot produce a valid result.
    return new TicketTriage(Priority.Medium, "Needs manual triage.");
}

private static bool TryParseTriage(string text, out TicketTriage triage)
{
    triage = default!;
    try
    {
        var dto = JsonSerializer.Deserialize<TriageDto>(text);
        if (dto is null || !Enum.TryParse<Priority>(dto.Priority, ignoreCase: true, out var priority)
            || !Enum.IsDefined(priority)
            || string.IsNullOrWhiteSpace(dto.Summary))
            return false;

        triage = new TicketTriage(priority, dto.Summary);
        return true;
    }
    catch (JsonException)
    {
        return false;
    }
}
```

Note that the validation proves the output has the right shape, not that the priority is correct. Whether a ticket is actually high priority is a question the model answered. A shell can verify structure and rules, but it cannot make a wrong answer right.

## Where the Name Comes From

"The Determinism Sandwich" and "Deterministic Shell, Probabilistic Core" are informal names for this layering; no single origin is established. Brad Murry's [Agents in Production](https://bradmurry.com/software/agents-in-production-pt-3/) series uses the second name to argue that the LLM should not own control flow. The idea echoes Gary Bernhardt's [Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell), with the roles reversed: there the core is deterministic and the shell does I/O, while here the shell is deterministic and the core is probabilistic.

## Benefits

- **Reliability.** Most failures are caught by checks that behave identically every time.
- **Testability.** The shell is ordinary code with ordinary tests. Only the core needs statistical evaluation.
- **Safety.** Permissions and policy are enforced in code, where untrusted text cannot override them.
- **Cost control.** Cheap deterministic steps reject bad input and bad output early.
- **Replaceability.** Because the core has a defined contract, you can change the model or prompt and re-run the same checks.

## Limits

- **Shells verify form, not truth.** Schema, tests, and policy can pass while the content is still wrong. Human review and good tests of behavior still matter.
- **Rigidity.** A shell that is too tight makes the system brittle when real input does not fit the expected shape.
- **Maintenance.** The shell is software; it needs tests, review, and versioning.
- **Not everything can be checked.** For tasks such as writing prose, there may be no deterministic test of quality. Use human review there.
- **Retries cost money.** Cap them and monitor how often they happen.

## Applying the Principle

1. List the steps of the task, and mark each as needing judgment or not. Only the first kind should involve a model.
2. For each model step, define its input and output contract in code.
3. Write the deterministic checks before you trust the output. Start with the cheapest ones.
4. Decide what happens on failure: retry, fall back, escalate, or stop.
5. Put humans at the decisions with real consequences.
6. Measure the core over many runs, not one. Its behavior is statistical.

Avoid the opposite design, in which one giant prompt is asked to do everything and its answer is trusted as is. See [One-Shot Massive Prompts](/antipatterns/one-shot-massive-prompts/).

## See Also

- [AI Pipelines](/architecture/ai-pipelines/)
- [Ralph Loops](/practices/ralph-loops/)
- [Prompting Patterns](/design-patterns/prompting-patterns/)
- [Parse, Don't Validate](/principles/parse-dont-validate/)
- [Fail Fast](/principles/fail-fast/)
- [Make Illegal States Unrepresentable](/principles/make-illegal-states-unrepresentable/)
- [Temperature](/terms/temperature/)
- [AI overview](/ai/)

## References

- Murry, B. [Deterministic Shell, Probabilistic Core](https://bradmurry.com/software/agents-in-production-pt-3/) (Agents in Production, Part 3). 2026.
- Bernhardt, G. [Functional Core, Imperative Shell](https://www.destroyallsoftware.com/screencasts/catalog/functional-core-imperative-shell). Destroy All Software.
- Anthropic. [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents). December 2024. (Describes prompt chaining with programmatic gates.)
