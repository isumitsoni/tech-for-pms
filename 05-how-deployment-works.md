# How Deployment Works

## Concept in plain language
Shipping code is not the same thing as having a feature safely in production.

The basic flow is:
- engineers change code
- code is reviewed and tested
- changes are merged
- CI runs automated checks
- CD or release steps push the change into a live environment
- production monitoring tells the team what actually happened

Useful PM vocabulary:
- `staging`: pre-production environment for testing
- `production`: the live environment real users depend on
- `CI/CD`: automated build, test, and release flow
- `rollback`: reverting to a safer version
- `feature flag`: a switch that lets the team enable or disable a feature without a full redeploy

## Why this matters for PM work
- It helps you plan safer launches.
- It gives you a better instinct for rollout sequencing.
- It clarifies why "done in dev" is not the same as "ready for customers."
- It helps you ask better launch questions around observability and rollback.

## Real example
Your team launches a new AI-generated help center assistant.

A good launch plan is not just "ship on Friday."
It includes:
- internal testing in staging
- a small beta cohort
- logging for bad answers
- a rollback path
- a kill switch or feature flag
- owner assignment if the assistant degrades support outcomes

That is product work as much as engineering work.

## One question you can now answer in a meeting
"If this release causes confusion or quality regression, what is the fastest safe rollback path?"

## What PMs usually miss
- Rollout strategy is part of product design.
- A feature flag can save a launch.
- Monitoring needs to reflect user harm, not just system uptime.
- AI features often need quality alarms, not only infrastructure alarms.
