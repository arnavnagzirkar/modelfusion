---
sidebar_position: 30
---

# Perplexity

Generate text using [Perplexity AI](https://www.perplexity.ai) models with the OpenAI-compatible API.

## Setup

1. Sign up at [Perplexity AI](https://www.perplexity.ai) and generate an API key.
1. Set the `PERPLEXITY_API_KEY` environment variable to your API key, or pass it as an option to the API configuration.

## API Configuration

[PerplexityApiConfiguration API](/api/classes/PerplexityApiConfiguration)

```ts
import { openaicompatible } from "modelfusion";

const api = openaicompatible.PerplexityApi({
  apiKey: "my-api-key", // optional; default: process.env.PERPLEXITY_API_KEY
});
```

## Model Functions

[Examples](https://github.com/lgrammel/modelfusion/tree/main/examples/basic/src/model-provider/openaicompatible)

### Stream Text

#### Chat Model

[OpenAICompatibleChatModel API](/api/classes/OpenAICompatibleChatModel)

```ts
import { openaicompatible, streamText } from "modelfusion";

const textStream = await streamText({
  model: openaicompatible
    .ChatTextGenerator({
      api: openaicompatible.PerplexityApi(),
      model: "pplx-70b-online",
      maxGenerationTokens: 500,
    })
    .withTextPrompt(),

  prompt: "What is RAG in AI?",
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```
