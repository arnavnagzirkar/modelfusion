---
sidebar_position: 25
---

# Generate a Narrated Story

You can combine text generation and text-to-speech to produce an audio story in one pipeline. This recipe generates a short story with OpenAI and then narrates it using ElevenLabs.

:::note
You need an [OpenAI API key](https://platform.openai.com/) and an [ElevenLabs API key](https://elevenlabs.io/) to run this example.
:::

### Generate the story text

Use `generateText` with an instruction prompt to produce the story:

```ts
const story = await generateText({
  model: openai
    .ChatTextGenerator({
      model: "gpt-3.5-turbo",
      temperature: 0.7,
      maxGenerationTokens: 500,
    })
    .withInstructionPrompt(),

  prompt: {
    system:
      "You are a great storyteller. " +
      "You specialize in stories for children.",
    instruction: "Tell me a story about a robot learning to love.",
  },
});
```

### Convert the story to speech

Pass the generated text to `generateSpeech` using an ElevenLabs voice:

```ts
const narratedStory = await generateSpeech({
  model: elevenlabs.SpeechGenerator({
    voice: "AZnzlk1XvdvUeBnXmlld", // Domi
    model: "eleven_multilingual_v2",
  }),
  text: story,
});
```

### Save the audio file

Write the result to an MP3 file on disk:

```ts
const path = `./generate-narrated-story-example.mp3`;
fs.writeFileSync(path, narratedStory);
```

## References

- [Source Code](https://github.com/lgrammel/modelfusion/blob/main/examples/basic/src/tutorial/generate-narrated-story.ts)
- [generateText](/guide/function/generate-text)
- [generateSpeech](/guide/function/generate-speech)
