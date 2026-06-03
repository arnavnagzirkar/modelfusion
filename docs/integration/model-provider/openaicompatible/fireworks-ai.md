---
sidebar_position: 10
---

# Fireworks AI

Generate text using [Fireworks AI](https://fireworks.ai) models with the OpenAI-compatible API.

## Setup

1. Sign up at [Fireworks AI](https://fireworks.ai) and generate an API key.
1. Set the `FIREWORKS_API_KEY` environment variable to your API key, or pass it as an option to the API configuration.

## API Configuration

[FireworksAIApiConfiguration API](/api/classes/FireworksAIApiConfiguration)

```ts
import { openaicompatible } from "modelfusion";

const api = openaicompatible.FireworksAIApi({
  apiKey: "my-api-key", // optional; default: process.env.FIREWORKS_API_KEY
});
```

## Model Functions

[Examples](https://github.com/lgrammel/modelfusion/tree/main/examples/basic/src/model-provider/openaicompatible)

### Generate Text

#### Chat Model

[OpenAICompatibleChatModel API](/api/classes/OpenAICompatibleChatModel)

```ts
import { generateText, openaicompatible } from "modelfusion";

const text = await generateText({
  model: openaicompatible
    .ChatTextGenerator({
      api: openaicompatible.FireworksAIApi(),
      model: "accounts/fireworks/models/llama-v2-7b-chat",
    })
    .withTextPrompt(),

  prompt: "Write a story about a robot learning to love",
});
```

#### Completion Model

[OpenAICompatibleCompletionModel API](/api/classes/OpenAICompatibleCompletionModel)

```ts
import { generateText, openaicompatible } from "modelfusion";

const text = await generateText({
  model: openaicompatible.CompletionTextGenerator({
    api: openaicompatible.FireworksAIApi(),
    model: "accounts/fireworks/models/mistral-7b",
  }),

  prompt: "Write a story about a robot learning to love:\n\n",
});
```

### Stream Text

#### Chat Model

[OpenAICompatibleChatModel API](/api/classes/OpenAICompatibleChatModel)

```ts
import { openaicompatible, streamText } from "modelfusion";

const textStream = await streamText({
  model: openaicompatible
    .ChatTextGenerator({
      api: openaicompatible.FireworksAIApi(),
      model: "accounts/fireworks/models/llama-v2-7b-chat",
    })
    .withTextPrompt(),

  prompt: "Write a story about a robot learning to love",
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```

#### Completion Model

[OpenAICompatibleCompletionModel API](/api/classes/OpenAICompatibleCompletionModel)

```ts
import { openaicompatible, streamText } from "modelfusion";

const textStream = await streamText({
  model: openaicompatible.CompletionTextGenerator({
    api: openaicompatible.FireworksAIApi(),
    model: "accounts/fireworks/models/mistral-7b",
    maxGenerationTokens: 500,
  }),

  prompt: "Write a story about a robot learning to love:\n\n",
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```
