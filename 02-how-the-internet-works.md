# How the Internet Works

## Concept in plain language
The internet is just a network of machines sending requests and responses.

The terms PMs need most:
- `DNS`: translates a human-readable domain into a server location
- `HTTP`: the standard language browsers and servers use to communicate
- `REST`: a common way APIs are structured around resources and actions
- `latency`: how long it takes for a response to come back
- `status code`: what the server is telling you about the result

You do not need packet-level detail. You do need to know that every product experience rides on a chain of network requests that can fail, slow down, cache, retry, or time out.

## Why this matters for PM work
- It explains why some workflows feel slow even when the UI looks simple.
- It helps you reason about reliability and error states.
- It makes integrations less mysterious.
- It gives you a better instinct for mobile, international, and enterprise product constraints.

## Real example
Your team adds a "generate meeting recap" feature inside a web app.

The user clicks the button. The browser sends an HTTP request. That request might call your own backend, which then calls a model provider and a transcription service. If any link in that chain slows down, the user experiences "the product is laggy."

That is why engineering asks whether the recap should stream, finish asynchronously, or be sent by email later. Those are not implementation details. They are product decisions shaped by network behavior.

## One question you can now answer in a meeting
"Should this experience be synchronous, asynchronous, or streaming given the expected latency and failure rate?"

## What PMs usually miss
- A third-party API is part of your user experience whether you own it or not.
- Timeouts and retries change perceived product quality.
- Status codes are product signals, not just engineering logs.
- Caching can make a product feel dramatically faster without changing core functionality.
