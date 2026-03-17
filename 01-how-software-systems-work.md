# How Software Systems Work

## Concept in plain language
Most software products are a chain of responsibility:
- the frontend is what the user touches
- the backend handles logic and coordinates work
- APIs let systems talk to each other
- databases store the information the product needs later

When a user taps a button in the app, that action usually moves through all four layers.

The cleanest PM mental model is:
`user action -> frontend -> API -> backend logic -> database or external service -> response back to user`

## Why this matters for PM work
- It helps you scope features more realistically.
- It makes dependency risk easier to spot.
- It stops you from treating "the feature" as one indivisible thing.
- It helps you separate UX problems from data problems from system problems.

## Real example
You want to add "summarize this support ticket" to an internal CS tool.

What looks like one feature is actually several parts:
- frontend: button, loading state, output display, retry state
- backend: permission checks, prompt assembly, fallback handling
- API layer: request/response contract between the app and the AI service
- database: ticket history, saved summaries, audit trail

If engineering says the backend is straightforward but the data model is messy, you now know the risk is not "AI is hard." The risk is that the product depends on inconsistent source data.

## One question you can now answer in a meeting
"Is this delay mostly a frontend problem, a backend dependency, or a data-model problem?"

## What PMs usually miss
- A simple UI can hide a messy backend.
- A good backend design can still produce a bad user experience.
- API changes often create cross-team dependency risk.
- Database changes are rarely "small" if existing workflows depend on them.
