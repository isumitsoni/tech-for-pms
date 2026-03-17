# How AI and LLM Products Work

## Concept in plain language
An LLM product is not "the model." It is a system around the model.

The PM-level stack usually looks like this:
- input arrives from the user
- the system builds context
- a model generates an output
- the product checks, formats, stores, or routes that output
- the user sees the result, maybe with human review or feedback loops

The concepts PMs should know cold:
- `tokens`: how models measure input and output size
- `context window`: how much information the model can consider at once
- `embeddings`: numeric representations that make semantic search possible
- `RAG`: retrieval-augmented generation, where the product pulls relevant information before generation
- `temperature`: how deterministic or variable the output tends to be
- `hallucination`: confident-sounding output that is unsupported or wrong

## Why this matters for PM work
- It helps you scope what the model can and cannot do reliably.
- It clarifies why quality, cost, and latency move together.
- It keeps you from promising "personalization" when the system has no durable memory.
- It helps you decide where human review belongs.

## Real example
A PM asks for an AI sales coach that gives account-specific prep before every customer call.

The product may need:
- CRM data retrieval
- note summarization
- account history ranking
- prompt construction
- model generation
- optional citations
- a feedback loop on whether the advice helped

If the team skips retrieval quality and goes straight to prompt iteration, the output may sound polished while still being wrong. That is a product design mistake, not just a model mistake.

## One question you can now answer in a meeting
"Is the quality bottleneck the model itself, the retrieved context, the prompt, or the lack of a review step?"

## What PMs usually miss
- Many "AI quality" complaints are actually context quality complaints.
- Bigger models are not automatically better for the workflow.
- Shorter outputs can improve both cost and trust.
- A system without evals is running on vibes, not evidence.
