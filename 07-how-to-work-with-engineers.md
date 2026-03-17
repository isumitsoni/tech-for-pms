# How to Work with Engineers Without Asking Bad Questions

## Concept in plain language
The goal is not to sound technical. The goal is to reduce ambiguity and improve decisions.

Bad PM questions are usually vague, solution-first, or detached from tradeoffs.

Better PM questions usually do one of four things:
- clarify the user problem
- expose constraints
- surface risks
- force prioritization

## Why this matters for PM work
- Engineers trust PMs who bring clarity, not jargon.
- Good questions shorten decision cycles.
- Better technical collaboration improves roadmap quality.
- AI products especially punish vague thinking because quality, cost, latency, and trust interact.

## Real example
Weak question:
"Can we just add memory so the chatbot feels smarter?"

Better questions:
- "What user problem would memory solve here?"
- "Would session memory be enough, or are we talking about persistent memory?"
- "What trust or privacy risk comes with storing this information?"
- "How would we know the memory feature is helping instead of just sounding impressive?"

The second set moves the conversation toward real product decisions.

## One question you can now answer in a meeting
"What is the actual constraint here: time, system complexity, data shape, model quality, or trust risk?"

## Questions PMs should ask more often
- What has to be true for this estimate to hold?
- Which dependency is least stable?
- What would we cut first if we had to ship sooner?
- Where could this fail in a way users would actually notice?
- What should we instrument before rollout?

## Questions PMs should ask less often
- "Is this easy?"
- "Can we just use AI for that?"
- "Why is this taking so long?" without clarifying the dependency
- "Can you make it smarter?" without defining the behavior
