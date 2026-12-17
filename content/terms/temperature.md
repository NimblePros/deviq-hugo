---
title: Temperature
date: 2026-12-17
description: Temperature is a setting that controls how random a large language model's output is. Lower values make output more predictable; higher values make it more varied.
params:
  image: /terms/images/temperature.png
weight: 75
---

![Temperature](./images/temperature.png)

_Temperature_ is a setting that controls how random the output of a [large language model](/terms/large-language-model/) (LLM) is. At each step the model produces a score for every possible next token. Temperature adjusts how strongly the choice favors the top-scoring tokens. Low temperature makes the model behave more predictably; high temperature makes it more varied and surprising.

Temperature is the main reason the same prompt can produce different answers on different runs. This term is part of DevIQ's [AI](/ai/) content.

## Table of Contents

- [How Temperature Works](#how-temperature-works)
- [Choosing a Value](#choosing-a-value)
- [Temperature and Nondeterminism](#temperature-and-nondeterminism)
- [Other Sampling Settings](#other-sampling-settings)
- [Example](#example)
- [See Also](#see-also)
- [References](#references)

## How Temperature Works

For each next-token decision, the model computes raw scores (called _logits_) and converts them to probabilities using a function called _softmax_. Temperature divides the logits before softmax is applied:

```text
p(token_i) = exp(logit_i / T) / sum_j exp(logit_j / T)
```

- When **T is low** (approaching 0), the highest-scoring token dominates. At 0, the model effectively always picks the single most likely token, which is known as _greedy decoding_.
- When **T is 1**, the probabilities are the model's unmodified distribution.
- When **T is high**, the distribution flattens and less likely tokens are chosen more often.

Lowering temperature does not make a model more correct. It only makes it more consistent about choosing its most likely continuation, which can be wrong.

Supported ranges and defaults vary by provider and model. Some models fix or restrict this setting, so consult the documentation for the one you use.

## Choosing a Value

| Temperature | Behavior | Typical uses |
| ----------- | -------- | ------------ |
| Low (0 to about 0.3) | Focused, consistent, repetitive | Code generation, data extraction, classification, factual Q&A |
| Medium (about 0.5 to 0.8) | Balanced | General conversation, summarization, explanations |
| High (about 0.9 and up) | Varied, creative, more error-prone | Brainstorming, naming ideas, creative writing |

These ranges are rules of thumb, not guarantees. Test with your own prompts.

## Temperature and Nondeterminism

Software developers expect the same input to produce the same output. LLM-based features break that expectation, and temperature is one of the reasons:

- With temperature above zero, the model _samples_ from its distribution, so repeated runs can differ.
- Even at temperature zero, output is not always perfectly repeatable. Floating-point arithmetic on parallel hardware, batching, and provider-side model updates can cause small differences that change which token wins.

This has real consequences for engineering practice:

- **Testing.** Exact-match assertions on LLM output are brittle. Prefer tests that check structure, constraints, or behavior, and evaluate quality over many runs rather than one.
- **Reproducibility.** Do not assume that a prompt that worked once will always work. Record the model version and settings you used.
- **Structured output.** When you need a predictable format, lower the temperature and also validate the result against a schema.
- **Code generation.** Be prepared for different attempts at the same task to produce different, equally plausible code. Review it as you would any other contribution.

## Other Sampling Settings

Temperature is usually offered alongside other controls that also shape token selection:

- **Top-p (nucleus sampling).** Restricts choices to the smallest set of tokens whose combined probability reaches _p_.
- **Top-k.** Restricts choices to the _k_ most likely tokens.
- **Seed.** Some APIs accept a seed to improve reproducibility, though they typically do not guarantee identical output.

Some providers recommend adjusting temperature or top-p, but not both at once, because they interact.

## Example

A C# sketch of a request that favors consistent output follows. The client type and option names are illustrative; the setting is named `temperature` in most provider APIs.

```csharp
// Illustrative request options; the exact types depend on your SDK.
var options = new ChatOptions
{
    Temperature = 0.2f, // low: favor consistent, focused output
    MaxOutputTokens = 500
};

var response = await chatClient.GetResponseAsync(
    "Extract the invoice number and total from the text below as JSON.\n" + invoiceText,
    options);

// Even at a low temperature, validate the result rather than trusting it.
var invoice = JsonSerializer.Deserialize<InvoiceSummary>(response.Text);
```

## See Also

- [Large Language Model (LLM)](/terms/large-language-model/)
- [Context Window](/terms/context-window/)
- [Tesler's Law](/laws/teslers-law/)
- [The Determinism Sandwich](/principles/determinism-sandwich/)
- [AI overview](/ai/)

## References

- Hinton, G., Vinyals, O., and Dean, J. [Distilling the Knowledge in a Neural Network](https://arxiv.org/abs/1503.02531). 2015. (Describes temperature in softmax.)
- Holtzman, A. et al. [The Curious Case of Neural Text Degeneration](https://arxiv.org/abs/1904.09751). 2019. (Introduces nucleus sampling.)
- Your model provider's API documentation for supported sampling parameters.
