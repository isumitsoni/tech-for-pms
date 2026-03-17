# How Databases Work

## Concept in plain language
Databases are how products remember things.

The key PM distinction:
- `structured data`: clean fields in predictable formats, like account ID, plan type, renewal date
- `unstructured data`: messy human content, like call transcripts, support tickets, PDFs, or chat logs

Traditional product workflows often lean on structured data.
AI workflows often need both structured and unstructured data together.

You should also know the difference between:
- `transactional systems`: optimized for reliable writes and updates
- `analytical systems`: optimized for querying and analysis
- `vector stores`: optimized for similarity search on embeddings

## Why this matters for PM work
- It explains why some features are easy to ship and others require data cleanup first.
- It changes how you think about reporting, search, personalization, and AI quality.
- It helps you understand when a roadmap idea is blocked by data shape, not engineering effort.

## Real example
You want an AI copilot for customer success.

If the important context lives in clean CRM tables, that is one kind of system problem.
If the important context lives in scattered email threads, Gong transcripts, and Notion docs, that is a different problem entirely.

The second case usually needs retrieval and ranking work before generation quality can improve. Without that, the team keeps tuning prompts against weak context and wonders why trust stays low.

## One question you can now answer in a meeting
"Do we already have the right data in the right shape for this feature, or are we pretending a data problem is a UX problem?"

## What PMs usually miss
- "The data exists" does not mean it is usable.
- Reporting-friendly data is not always AI-friendly data.
- Schema changes can become roadmap work, not just engineering cleanup.
- Database constraints often explain why teams resist "one small field."
