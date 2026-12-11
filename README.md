# AI model, API and runtime retirement dates

Every dated AI model retirement, provider API removal and runtime end of life that [Since.dev](https://since.dev) tracks, with the replacement where there is one and the source that states it. Updated daily.

Free, with no key and no account:

- JSON API: `https://api.since.dev/v1/calendar?kind=model` (AI models; leave out `kind` for everything, add `&within=90d` for the next 90 days)
- iCal feed: `https://api.since.dev/v1/calendar.ics?kind=model`
- RSS feed: `https://api.since.dev/v1/calendar.rss?kind=model`
- The files in [`data/`](data), under CC BY 4.0

As of Dec 11, 2026: 9,227 dates across 534 providers, 617 for AI models, 84 for provider APIs and 8,526 for runtimes and other software.

A model often retires on different dates on different platforms (the provider's own API, Azure, Amazon Bedrock, Google Vertex AI), so each platform's date is its own entry.

## Next for AI models and APIs

| Date | What | Replacement |
| --- | --- | --- |
| Dec 11, 2026 | [gpt-5-2025-08-07 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-2025-08-07) | `gpt-6.2-sol` |
| Dec 11, 2026 | [gpt-5-pro-2025-10-06 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-pro-2025-10-06) | `gpt-6.2-sol (reasoning.mode: pro) in the Responses API` |
| Dec 11, 2026 | [gpt-5-mini-2025-08-07 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-mini-2025-08-07) | `gpt-6.1-terra` |
| Dec 11, 2026 | [gpt-5-mini on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-mini) | `gpt-6.1-terra` |
| Dec 11, 2026 | [gpt-5 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5) | `gpt-6.2-sol` |
| Dec 11, 2026 | [o3-pro on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/o3-pro) | `gpt-6.2-sol (reasoning.mode: pro) in the Responses API` |
| Dec 11, 2026 | [o3 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/o3) | `gpt-6.2-sol` |
| Dec 11, 2026 | [o3-2025-04-16 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/o3-2025-04-16) | `gpt-6.2-sol` |
| Dec 11, 2026 | [gpt-5-pro on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-pro) | `gpt-6.2-sol (reasoning.mode: pro) in the Responses API` |
| Dec 11, 2026 | [o3-pro-2025-06-10 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/o3-pro-2025-06-10) | `gpt-6.2-sol (reasoning.mode: pro) in the Responses API` |
| Dec 11, 2026 | [gpt-5-nano-2025-08-07 on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-nano-2025-08-07) | `gpt-6-luna` |
| Dec 11, 2026 | [gpt-5-nano on OpenAI API: retirement 2026-12-11](https://since.dev/calendar/openai/gpt-5-nano) | `gpt-6-luna` |
| Dec 13, 2026 | [gemini-live-2.5-flash-native-audio on Vertex AI: retirement no sooner than 2026-12-13](https://since.dev/calendar/google/gemini-live-2.5-flash-native-audio/vertex) | `gemini-3.8-live` |
| Dec 15, 2026 | [self-serve fine-tuning is removed on 2026-12-15](https://since.dev/calendar/openai/api.openai.com/self-serve-fine-tuning) |  |
| Dec 15, 2026 | [self-serve fine-tuning jobs is removed on 2026-12-15](https://since.dev/calendar/openai/api.openai.com/self-serve-fine-tuning-jobs) |  |
| Dec 15, 2026 | [lyria-realtime-exp on Gemini API: retirement no sooner than 2026-12-15](https://since.dev/calendar/google/lyria-realtime-exp/gemini) |  |
| Dec 15, 2026 | [gemini-4-argon on Gemini API: requests routed to gemini-4-carbon from 2026-12-15](https://since.dev/calendar/google/gemini-4-argon/gemini) | `gemini-4-carbon` |
| Dec 15, 2026 | [Self-serve fine-tuning job creation is removed on 2026-12-15](https://since.dev/calendar/openai/api.openai.com/self-serve-fine-tuning-job-creation) | `See the fine-tuning timeline.` |
| Dec 15, 2026 | [DeepSeek-V4-Pro-0813-2026-08-13 on Microsoft Foundry: retirement 2026-12-15](https://since.dev/calendar/deepseek/deepseek-v4-pro-0813-2026-08-13/azure) |  |
| Dec 18, 2026 | [gemini-2.5-pro-preview-tts on Gemini API: retirement no sooner than 2026-12-18](https://since.dev/calendar/google/gemini-2.5-pro-preview-tts/gemini) | `gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts` |
| Dec 18, 2026 | [gemini-2.5-flash-preview-tts on Gemini API: retirement no sooner than 2026-12-18](https://since.dev/calendar/google/gemini-2.5-flash-preview-tts/gemini) | `gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts` |
| Dec 18, 2026 | [gemini-3.1-flash-tts-preview on Gemini API: retirement no sooner than 2026-12-18](https://since.dev/calendar/google/gemini-3.1-flash-tts-preview/gemini) | `gemini-3.8-flash-tts or gemini-3.8-flash-lite-tts` |
| Jan 5, 2027 | [FLUX.1-Kontext-pro on Microsoft Foundry: retirement 2027-01-05](https://since.dev/calendar/black-forest-labs/flux.1-kontext-pro/azure) |  |
| Jan 5, 2027 | [FLUX-1.1-pro on Microsoft Foundry: retirement 2027-01-05](https://since.dev/calendar/black-forest-labs/flux-1.1-pro/azure) |  |
| Jan 6, 2027 | [gpt-4o-mini-tts on OpenAI API: retirement 2027-01-06](https://since.dev/calendar/openai/gpt-4o-mini-tts) | `gpt-realtime-2.1-mini` |
| Jan 6, 2027 | [tts-1 on OpenAI API: retirement 2027-01-06](https://since.dev/calendar/openai/tts-1) | `gpt-realtime-2.1-mini` |
| Jan 6, 2027 | [gpt-4o-mini-tts-2025-03-20 on OpenAI API: retirement 2027-01-06](https://since.dev/calendar/openai/gpt-4o-mini-tts-2025-03-20) | `gpt-realtime-2.1-mini` |
| Jan 6, 2027 | [tts-1-hd on OpenAI API: retirement 2027-01-06](https://since.dev/calendar/openai/tts-1-hd) | `gpt-realtime-2.1-mini` |
| Jan 6, 2027 | [gpt-4o-mini-tts-2025-12-15 on OpenAI API: retirement 2027-01-06](https://since.dev/calendar/openai/gpt-4o-mini-tts-2025-12-15) | `gpt-realtime-2.1-mini` |
| Jan 8, 2027 | [anthropic.claude-opus-4-1-20250805-v1:0 on Amazon Bedrock: retirement 2027-01-08 in us-east-1, us-east-2 and us-west-2](https://since.dev/calendar/anthropic/anthropic.claude-opus-4-1-20250805-v1-0/bedrock) |  |

The full list, with a page for every date: [since.dev/calendar](https://since.dev/calendar).

## Files

| File | What it holds |
| --- | --- |
| [`data/all.json`](data/all.json) | Every date, soonest first |
| [`data/all.csv`](data/all.csv) | The same as CSV |
| [`data/models.json`](data/models.json) | AI models only |
| [`data/apis.json`](data/apis.json) | Provider APIs only |
| [`data/runtimes.json`](data/runtimes.json) | Runtimes, languages, frameworks, databases and other software |
| [`data/providers/`](data/providers) | One file per provider, such as `openai.json`, and a table to read, such as [`openai.md`](data/providers/openai.md) |
| [`data/schema.json`](data/schema.json) | The JSON Schema of one entry |

Each JSON file is an array with one entry per line.

## Use it

- Raw file: `https://raw.githubusercontent.com/Since-dev/retirements/main/data/all.json`
- Calendar to subscribe to: `https://api.since.dev/v1/calendar.ics`, or RSS at `https://api.since.dev/v1/calendar.rss`
- API, free and without a key: `https://api.since.dev/v1/calendar?kind=model`
- In a coding agent, Since.dev's MCP server checks your code against these dates: `https://api.since.dev/mcp`
- For any public GitHub repository, a scan shows which of these dates its code hits: [since.dev/scan](https://since.dev/scan)

```sh
curl -s https://raw.githubusercontent.com/Since-dev/retirements/main/data/models.json | jq '.[] | select(.provider == "openai" and .date >= "2026-12-11") | {modelId, date, replacement}'
```

## License

The data is licensed [CC BY 4.0](LICENSE): use it for anything, with credit to [Since.dev](https://since.dev/calendar). Some entries come from sources with their own licenses; [NOTICE](NOTICE) lists them. To cite it, see [CITATION.cff](CITATION.cff).

Found a wrong date? [Report it](https://github.com/Since-dev/retirements/issues/new?template=wrong-date.yml) with the source, or write to support@since.dev.
