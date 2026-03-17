# How to Read a System Architecture Diagram

## Concept in plain language
An architecture diagram is a map of system pieces and the way information moves between them.

As a PM, you do not need to read every implementation detail. You need to identify:
- what the major components are
- where data enters and leaves
- which systems are internal versus third-party
- where state is stored
- where failures or review gates might happen

Start with five questions:
1. Where does the user input begin?
2. What systems process it?
3. What systems store it?
4. What external services does the product depend on?
5. Where can the workflow break, slow down, or require approval?

## Why this matters for PM work
- It turns architecture discussions into product discussions.
- It helps you see reliability, compliance, and dependency risk earlier.
- It makes tradeoff conversations more concrete.
- It helps you challenge magical thinking in AI roadmaps.

## Real example
You are shown a diagram for an AI support assistant.

Boxes include:
- web app
- auth service
- ticketing database
- retrieval layer
- prompt builder
- model provider
- moderation step
- analytics store

You do not need to know every library. But you should immediately see:
- this feature depends on both live support data and a model provider
- moderation is part of the quality path
- analytics is separate from transactional data
- vendor downtime could affect the user flow

## One question you can now answer in a meeting
"Which component is most likely to become the bottleneck or the trust risk if usage grows 10x?"

## What PMs usually miss
- A box on a diagram usually implies ownership and maintenance cost.
- External dependencies deserve product-level risk treatment.
- Data flow direction matters more than icon style.
- Missing boxes can be as informative as present ones. If logging, moderation, or fallback are absent, that is a signal.
