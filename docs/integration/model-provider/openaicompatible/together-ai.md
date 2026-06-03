---
sidebar_position: 20
---

# Together AI

Generate text and embeddings using [Together AI](https://www.together.ai) models with the OpenAI-compatible API.

## Setup

1. Sign up at [Together AI](https://www.together.ai) and generate an API key.
1. Set the `TOGETHER_API_KEY` environment variable to your API key, or pass it as an option to the API configuration.

## API Configuration

[TogetherAIApiConfiguration API](/api/classes/TogetherAIApiConfiguration)

```ts
import { openaicompatible } from "modelfusion";

const api = openaicompatible.TogetherAIApi({
  apiKey: "my-api-key", // optional; default: process.env.TOGETHER_API_KEY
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
      api: openaicompatible.TogetherAIApi(),
      model: "mistralai/Mixtral-8x7B-Instruct-v0.1",
      maxGenerationTokens: 200,
    })
    .withTextPrompt(),

  prompt: "Write a story about a robot learning to love",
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
      api: openaicompatible.TogetherAIApi(),
      model: "mistralai/Mixtral-8x7B-Instruct-v0.1",
    })
    .withTextPrompt(),

  prompt: "Write a story about a robot learning to love",
});

for await (const textPart of textStream) {
  process.stdout.write(textPart);
}
```

### Embed Text

[OpenAICompatibleTextEmbeddingModel API](/api/classes/OpenAICompatibleTextEmbeddingModel)

```ts
import { embed, openaicompatible } from "modelfusion";

const embedding = await embed({
  model: openaicompatible.TextEmbedder({
    api: openaicompatible.TogetherAIApi(),
    model: "togethercomputer/m2-bert-80M-8k-retrieval",
  }),
  value: "At first, Nox didn't know what to do with the pup.",
});
```
