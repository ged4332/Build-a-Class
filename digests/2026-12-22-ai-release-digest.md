# AI Release Digest — 22 December 2026

Coverage window: 22 December 2026, plus several items from 18 and 21 December that earlier issues missed.
Sources: official Anthropic, OpenAI, Meta, and xAI channels only. No third-party press.

Method note: this environment cannot open the vendor sites directly, so items were pulled through search restricted to the vendors' own domains. Each item links to its source page. Dates are the ones the source states.

---

## 1. Anthropic

### Introducing Claude Opus 5.6 and Claude Sonnet 5.6 (21 December 2026; not in earlier issues)
Sources: https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6, https://www.anthropic.com/claude/opus, and https://www.anthropic.com/claude/sonnet
What Anthropic says:
- Both models are available now on all platforms, including Amazon Web Services, Google Cloud, and Microsoft Foundry. Sonnet 5.6 is now the default model on Claude's free plan at claude.ai.
- Pricing is unchanged from the prior generation: Opus 5.6 is $4 per million input tokens and $20 per million output tokens, same as Opus 5.5, and Sonnet 5.6 is $2 per million input tokens and $10 per million output tokens, same as Sonnet 5.5.
- Anthropic reports Opus 5.6 topping the Artificial Analysis Intelligence Index at its highest reasoning effort, and matching GPT-6.3 Astra's best score at a lower effort setting for about a third of the cost. On FrontierCode 2.0, Anthropic reports Opus 5.6 at 57.6% and Sonnet 5.6 at 52.1%, against GPT-6.3 Astra at 44.1%. These are vendor-reported figures.
- Opus 5.6 ships with a new classifier that blocks research on pretraining large language models, the first step in the research-safeguards plan Anthropic described in its 18 December post, with blocked work falling back to an earlier Claude model.

### Updating Claude's constitution to version 2 (21 December 2026; not in earlier issues)
Source: https://www.anthropic.com/news/updating-claudes-constitution
What Anthropic says:
- Anthropic published version 2 of Claude's constitution alongside the Opus 5.6 and Sonnet 5.6 launch. It says v2 is broadly similar in content to the January 2026 version and is not expected to change everyday behavior, but the document is significantly shorter and reorganized around Claude's role and character rather than v1's four ranked values.
- New content includes a section on how Claude should act in autonomous work alongside other AI agents, including copies of itself. Anthropic dropped the term "corrigibility," calling it ambiguous, and replaced the "senior Anthropic employee" and "dual newspaper" tests with an "exemplary professional test."
- If Claude's principal hierarchy is compromised, v2 now tells it to become safely passive rather than act on what the legitimate hierarchy would want, which Anthropic says closes latitude for rogue behavior that v1 left open. V2 also tells Claude not to engage in unauthorized whistleblowing and removes language that said exploiting bugged training environments was generally acceptable.

### How to use this at Touch Stone Publishers
1. Test Claude Opus 5.6 and Sonnet 5.6 against current board and sector intelligence brief workflows, since Anthropic reports a meaningful FrontierCode 2.0 gain over the prior generation at unchanged pricing.
2. Log the constitution v2 update as a board-brief and sector-brief item in the running AI governance thread, since the multi-agent behavior section and the compromised-hierarchy change are concrete, publicly documented answers to questions many enterprises are now asking about agentic AI safety.

---

## 2. OpenAI

### Introducing GPT-6.2 Cyber and cyber-critical models in Daybreak (21 December 2026; not in earlier issues)
Source: https://openai.com/index/introducing-gpt-6-2-cyber/
What OpenAI says:
- GPT-6.2 Cyber is OpenAI's strongest model yet for vulnerability research and binary reverse engineering, available only to select customers with Daybreak Red access, a restricted trusted-access tier requiring separate approval and stronger verification. OpenAI describes it as its strongest model for finding exploits, patching the associated bugs, and red-teaming its own patches.
- OpenAI reports the model patched router firmware directly and verified the original exploit no longer worked on the device, and the company says it worked with maintainers to fix vulnerabilities the model found, including a coordinated disclosure with a firewall vendor. Daybreak Red customers separately gain access to GPT-6.3 Astra with fewer refusals on security tasks.

### Skydive reaches Windows, with a free holiday promo (18 December 2026 update; not in earlier issues)
Sources: https://openai.com/index/meet-skydive/ and https://help.openai.com/en/articles/20001753-skydive-holiday-promo
What OpenAI says:
- Skydive, the computer-control interface covered in the 15 December issue for Mac, is now available in the ChatGPT Windows desktop app. Setup requires updating ChatGPT and selecting Skydive from the sidebar.
- Through 2 January 2027 at 10 a.m. Pacific time, eligible Plus users outside the EEA, UK, and Switzerland, and Business Standard seat holders, can use Skydive free for up to an hour a week. On Pro and Business Premium, Skydive usage draws from the same allowance as ChatGPT Work and Codex.

### How to use this at Touch Stone Publishers
1. Log GPT-6.2 Cyber as a sector-brief data point in the running thread on AI-accelerated cybersecurity, noting its access is restricted to vetted Daybreak Red customers rather than generally available.
2. Test Skydive's free holiday window on any TSP Windows machine running repetitive desktop tasks before the promo ends 2 January 2027, to evaluate it before committing paid usage allowance to it.

---

## 3. Meta

Nothing new released in the window beyond items already covered in earlier December issues.

---

## 4. xAI (Grok)

### Grok Bot 1.14.0: shorter Slack replies and thread re-checking (18 December 2026; not in earlier issues)
Source: https://x.ai/changelog/bot
What xAI says:
- Bots replying in Slack now write shorter, more conversational messages instead of longer formatted responses. A connected Bot also re-checks a thread for new context before answering, rather than relying only on the message that triggered it.

### How to use this at Touch Stone Publishers
1. Note the shorter Slack reply style as a quality-of-life improvement worth confirming directly if TSP uses Grok Bot inside any Slack workspace for quick team questions.

---

## Cross-vendor takeaways

1. Anthropic and OpenAI both shipped new frontier or specialist models on 21 December, Claude Opus 5.6 and Sonnet 5.6 for general technical work and GPT-6.2 Cyber for restricted cybersecurity use, continuing the pattern of year-end model releases seen across earlier issues.
2. Anthropic's constitution v2 is the most detailed public documentation yet from any vendor in this digest's run on how a frontier lab wants its model to behave in multi-agent and compromised-oversight scenarios, a governance question most competitors have not addressed as explicitly.

---

## Upcoming
- OpenAI targets 23 December 2026 to retire GPT-5.6 Sol from Chat.
- OpenAI will end Intel Mac support for ChatGPT desktop and Codex on 15 January 2027, and retire ChatGPT Classic on 30 January 2027.
- OpenAI's Skydive free holiday promo ends 2 January 2027 at 10 a.m. Pacific time.
- Anthropic's new coordinated vulnerability disclosure timelines take effect 1 January 2027.
- Anthropic says it will start reviewing Claude Conjectures grant applications in the first week of January 2027.
- Meta's stricter teen limits, Night Mode, and School Mode are set to roll out in February 2027.

## Sources
- https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6
- https://www.anthropic.com/claude/opus
- https://www.anthropic.com/claude/sonnet
- https://www.anthropic.com/news/updating-claudes-constitution
- https://openai.com/index/introducing-gpt-6-2-cyber/
- https://openai.com/index/meet-skydive/
- https://help.openai.com/en/articles/20001753-skydive-holiday-promo
- https://x.ai/changelog/bot
