<h1 align="center">Chloe</h1>

<p align="center">A powerful AI assistant</p>

<p align="center">
  <img src=".github/resources/images/chloe_avatar.png" alt="Chloe" />
</p>


![tests status](https://img.shields.io/github/actions/workflow/status/kamushadenes/chloe/test.yml?label=tests)
![license](https://img.shields.io/github/license/kamushadenes/chloe)

[Chloe](https://blog.hadenes.io/post/chloe-ai-assistant/) is a powerful AI Assistant written in Go
that leverages OpenAI
technologies ([ChatGPT](https://openai.com/product/gpt-4),
[Whisper](https://openai.com/research/whisper),
and [DALL-E](https://openai.com/product/dall-e-2)) along
with [Google's Text-to-Speech](https://cloud.google.com/text-to-speech) engine to provide versatile
and comprehensive assistance.

It offers multiple interfaces and utilizes
the [Chain of Thought](https://til.simonwillison.net/llms/python-react-pattern) approach to
understand and respond to complex instructions.

## Features

- Uses criticism techniques (ReAct, Chain of Thought) to determine actions, falling back to standard
  completion if no action is found
- Calculates and logs the cost of each request as well as the total cost of the session
- Scrapes websites to have them on its context
- Searches Google for information
- Searches and summarizes news articles
- Performs calculations
- Uses Google's Text-to-Speech engine to speak
- Uses OpenAI's DALL-E to generate images
- Uses the official OpenAI tokenizer (via Rust bindings) to properly handle token counts
- Automatically summarizes messages in order to have a longer context
- Automatically moderates message using
  OpenAI's [moderation endpoint](https://platform.openai.com/docs/guides/moderation)
- Many more, check [Actions](https://github.com/kamushadenes/chloe/wiki/ReAct-Actions)

[complete.webm](https://user-images.githubusercontent.com/242529/226281153-152b77c3-4d1f-4d22-bb04-41a39cdd740b.webm)