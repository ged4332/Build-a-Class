# AI Release Digest — 19 December 2026

Coverage window: 19 December 2026, plus three items from 18 December and one from 14 December that this issue catches as current research closes out the day.
Sources: official Anthropic, OpenAI, Meta, and xAI channels only. No third-party press.

Method note: this environment cannot open the vendor sites directly, so items were pulled through search restricted to the vendors' own domains. Each item links to its source page. Dates are the ones the source states; one Anthropic item's exact publish date could not be confirmed and is noted below.

---

## 1. Anthropic

### Expanding our safeguards on AI research (18 December 2026; not in earlier issues)
Source: https://www.anthropic.com/news/expanding-safeguards-ai-research
What Anthropic says:
- Anthropic will block its own Claude models from working on LLM pretraining data, tokenizers, model architectures, optimizers, and scaling, at all model sizes, starting with its next Opus model. It treats these as the areas of greatest risk for accelerating AI capability growth.
- Most reinforcement learning and kernel-optimization work will not be blocked on the next Opus model, though Anthropic says future models may face more blocks, possibly including RL work. The blocks come with a fallback process and will be visible rather than silent.
- Anthropic separately delayed its next major pretraining run by at least six weeks, primarily to improve model-weight security and alignment work, and is testing a 14-day waiting period before using new frontier models on its own capabilities research. It states both measures aim to keep its models from advancing substantially beyond Claude Opus 5.5 in this specific area.

### Progress on FlashProve: new features and improved efficiency (date as published; exact day not confirmed; not in earlier issues)
Source: https://www.anthropic.com/research/progress-on-flashprove
What Anthropic says:
- FlashProve is Anthropic's open-source library for proving cryptographically that a model provider's replies came from a committed model, without revealing which exact model in an allowed class was used. Anthropic reports a proof of concept that hid Llama 4 Maverick and NVIDIA's Nemotron 3 Super behind the same proof.
- Anthropic reports proving throughput up to 30 times faster than its previous release, reaching 3,680 tokens per second per H100 chip on 1,000-token requests, achieved using more precise 10- and 12-bit integer model versions rather than 4-bit. The new release can prove requests up to 8,000 tokens in short-context mode and up to 256,000 tokens in long-context mode, up from about 1,000 tokens before.
- The release adds a 16-bit floating-point variant, which Anthropic calls a research proof of concept with small rounding differences from GPU arithmetic, and a fast Rust verifier alongside the existing Lean verifier. Anthropic states multi-GPU proving is not yet supported. These are vendor-reported figures.

### How to use this at Touch Stone Publishers
1. Log the pretraining safeguards as a major board-brief and sector-brief item in the running governance thread, since this is Anthropic's most concrete self-imposed technical restriction yet, naming specific blocked research areas rather than a general policy statement.
2. Note FlashProve as a sector-brief data point on emerging tools for verifying which AI model actually answered a request, relevant for any brief on AI transparency or vendor accountability in regulated industries.

---

## 2. OpenAI

### Introducing GPT-Live-1.2 with full-duplex video (18 December 2026; not in earlier issues)
Source: https://openai.com/index/introducing-gpt-live-1-2/
What OpenAI says:
- GPT-Live-1.2 adds full-duplex video to ChatGPT and the OpenAI API, letting the model see what a user shares while listening and responding in real time, rather than switching between modes. It is now the default voice model for Plus, Pro, Business, and Enterprise users in ChatGPT, with a lighter GPT-Live-1.2 Quip variant defaulting for Free and Go users.
- API pricing for an active session is $0.05 per minute for audio only, or $0.07 per minute while video is shared, which OpenAI breaks down as $0.05 for audio plus $0.02 for video. Standby mode is listed at $0.02 per minute. Backend model and tool usage is billed separately from session time.

### How to use this at Touch Stone Publishers
1. Test GPT-Live-1.2's full-duplex video as a candidate tool for live client calls or coaching sessions where TSP wants real-time AI observation of a screen or document alongside voice, confirming the per-minute video surcharge against expected call volume first.

---

## 3. Meta

### Meta's 2026 highlights: Muse coming to AI glasses (18 December 2026; not in earlier issues)
Source: https://about.fb.com/news/2026/12/meta-2026-highlights-ai-glasses-data-centers-muse-youth-well-being/
What Meta says:
- In its year-end recap, Meta states it is bringing its Muse personal AI agent to its AI glasses lineup in the coming months, extending Muse beyond phones and apps to a wearable device. The post does not give a specific launch date for this.
- The recap also restates Meta's teen-safety build-out: parents supervising Teen Accounts can see which topics a teen asked Meta AI about over the past seven days without seeing the conversations themselves, and Meta says this supervision has been available globally in the Meta AI app since 5 October 2026.

### How to use this at Touch Stone Publishers
1. Log Muse coming to AI glasses as a sector-brief data point on personal AI agents moving from phone and app interfaces to always-on wearables, worth tracking against Anthropic's Model Hardware Standard work on AI agents controlling physical devices.

---

## 4. xAI (Grok)

### Ramp limits on the xAI API (14 December 2026; not in earlier issues)
Source: https://docs.x.ai/developers/release-notes
What xAI says:
- A sudden sharp increase in usage on a model can now trigger a 429 error with a slow_down code, even if the account is within its normal per-second and per-minute limits. xAI points developers to its rate limits documentation, which sets per-model limits on requests per second and tokens per minute that scale with an account's spending tier.

### How to use this at Touch Stone Publishers
1. Flag this for any TSP workflow that calls the xAI API in bursts, such as a batch content run, since a fast ramp-up in request volume can now be throttled even under the account's normal rate limit.

---

## Cross-vendor takeaways

1. Anthropic's pretraining safeguards and OpenAI's new full-duplex voice model, both published 18 December, show the split in how frontier labs are currently investing: one constraining its own research process, the other shipping a new consumer and developer capability.
2. Meta's Muse-on-glasses plan and Anthropic's Model Hardware Standard work both point toward AI agents moving off screens and onto wearable or physical hardware as the next interface battleground.

---

## Upcoming
- OpenAI targets 23 December 2026 to retire GPT-5.6 Sol from Chat.
- Anthropic's new coordinated vulnerability disclosure timelines take effect 1 January 2027.
- Meta says Muse is coming to its AI glasses lineup in the coming months, with no specific date given.

## Sources
- https://www.anthropic.com/news/expanding-safeguards-ai-research
- https://www.anthropic.com/research/progress-on-flashprove
- https://openai.com/index/introducing-gpt-live-1-2/
- https://about.fb.com/news/2026/12/meta-2026-highlights-ai-glasses-data-centers-muse-youth-well-being/
- https://docs.x.ai/developers/release-notes
