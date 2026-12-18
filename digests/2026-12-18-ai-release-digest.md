# AI Release Digest — 18 December 2026

Coverage window: 18 December 2026, plus several items from 9 November and 11, 16, and 17 December that earlier issues missed.
Sources: official Anthropic, OpenAI, Meta, and xAI channels only. No third-party press.

Method note: this environment cannot open the vendor sites directly, so items were pulled through search restricted to the vendors' own domains. Each item links to its source page. Dates are the ones the source states; one Anthropic item below carries a date conflict across the vendor's own pages, noted where it appears.

---

## 1. Anthropic

### Introducing Claude Fable 5.2 and Claude Mythos 5.2 (9 November 2026; not in earlier issues)
Sources: https://www.anthropic.com/claude-fable-and-mythos-5-2, https://www.anthropic.com/claude/fable, and https://www.anthropic.com/claude/mythos
What Anthropic says:
- Fable 5.2 and Mythos 5.2 are the same underlying model released under two names. Fable 5.2 targets coding, finance, and science and is available to Pro, Max, Ultra, Team, and Enterprise users and to developers through the Claude Platform and major clouds. Mythos 5.2 targets cybersecurity and life sciences and is limited to vetted organizations through trusted access programs, because Fable 5.2 carries cyber and biology safeguards that block or limit performance in risky areas that Mythos does not apply.
- Anthropic reports Fable 5.2 scored 49.1% on its FrontierCode 2.0 benchmark at its highest reasoning effort setting, which it calls the best of any model it has tested, and that Mythos 5.2 found 10.2% more vulnerabilities than Opus 5.5 on an internal CVE-rediscovery evaluation. These are vendor-reported figures.
- Pricing for Fable 5.2 is $8 per million input tokens and $40 per million output tokens, down from $10 and $50 for Fable 5.1, with a faster mode priced higher.
- Date note: Anthropic's own announcement page and its Fable and Mythos product pages are all dated 9 November 2026, but a separate system-cards listing dates the release to December 2026. This digest's run did not catch this release at the time, so it is reported now as a straggler using the 9 November date most of Anthropic's own pages give.

### Introducing Claude Conjectures (17 December 2026; not in earlier issues)
Source: https://www.anthropic.com/conjectures
What Anthropic says:
- Over two months, Anthropic's molecular biology team worked with teams of Claude agents analyzing public genomics data to generate tens of thousands of candidate biology discoveries. Anthropic is publishing several hundred of these as an open catalog where researchers can review the evidence behind each one.
- Anthropic is launching a grant program of up to $100 million so outside scientists can apply, through a form next to each conjecture, to test these candidates in the lab.
- Anthropic reports preliminary evidence supporting four conjectures so far, including a new family of RNA-guided DNA-cutting enzymes it calls FRIDGE. The company states most conjectures remain untested and that lab experiments will be critical in pursuing them. These claims come from Anthropic's own announcement and have not been independently reviewed.

### How to use this at Touch Stone Publishers
1. Treat Fable 5.2's lower per-token price against Fable 5.1 as a candidate update for any TSP workflow already costed against Claude's API pricing, including the board and sector intelligence briefs and the video engine scripts.
2. Log Claude Conjectures as a sector-brief data point in the running thread on AI-assisted scientific discovery, alongside the black hole physics and enzyme-discovery items from earlier issues, and flag Anthropic's own caveat that the claims are unverified when citing this in any brief.

---

## 2. OpenAI

### Healthcare model configurations in the OpenAI API (11 December 2026; not in earlier issues)
Sources: https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api and https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare/
What OpenAI says:
- Healthcare model configurations combine healthcare-specific instructions with a dedicated clinical search index, available to API organizations through the Responses API without needing a ChatGPT for Healthcare workspace. OpenAI reports that its Astra healthcare configuration ranked first among the systems it evaluated on HealthBench Professional, with a length-adjusted score of 74.4%, a vendor-reported figure.
- OpenAI states these configurations do not replace professional medical judgment. Model naming is inconsistent across OpenAI's own pages: this digest could not confirm a single, current list of which model lines carry a healthcare configuration, so the exact model ID should be checked directly in OpenAI's API docs before use.

### Retiring Advanced and Standard Voice in ChatGPT (11 December 2026; not in earlier issues)
Source: https://help.openai.com/en/articles/20001638-retiring-advanced-and-standard-voice-in-chatgpt
What OpenAI says:
- OpenAI retired Advanced and Standard Voice as selectable modes in ChatGPT Settings, first announced on 10 November 2026. GPT-Live is now the default for ChatGPT Voice, and OpenAI says virtually all voice users were already on GPT-Live before the change.
- Live video and screen sharing still run on Advanced Voice for eligible subscribers on iOS and Android without needing to switch modes, and Read Aloud for written responses is unaffected.

### ChatGPT Sheets (17 December 2026; not in earlier issues)
Source: https://help.openai.com/en/articles/6825453-chatgpt-release-notes
What OpenAI says:
- ChatGPT Sheets is rolling out in Space to eligible Pro, Business, Enterprise, and Plus accounts. On web and desktop, users can edit cells and formulas directly or ask ChatGPT to change the sheet; mobile is view-only at launch. Sharing lets teammates edit together and comment on specific cells.

### How to use this at Touch Stone Publishers
1. Evaluate ChatGPT Sheets as a candidate tool for any TSP workflow that tracks pricing research, outreach lists, or distribution schedules in spreadsheet form, given its direct cell-editing and comment features.
2. Confirm before relying on OpenAI's healthcare model configurations for any TSP health-sector intelligence brief that the specific model ID cited is current, since OpenAI's own pages disagree on naming.
3. Audit any TSP workflow still referencing Standard or Advanced Voice mode by name in scripts or documentation, since ChatGPT now defaults to GPT-Live.

---

## 3. Meta

### Introducing Muse Image 2 and Muse Video 2 (16 December 2026; not in earlier issues)
Sources: https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/ and https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/
What Meta says:
- Muse Video 2 and Muse Image 2 are Meta's latest generative media models, available now in Muse, the Meta Model API, and Meta's other apps. Muse Video 2 can generate individual clips up to 30 seconds long with audio synchronized to on-screen action. Muse Image 2 improves image creation and editing inside Meta AI chats on WhatsApp, Messenger, and Instagram Direct.
- Meta says images and videos generated in Muse or Meta AI carry Content Seal, its invisible watermarking technology, to help label them as AI-generated when shared on Meta's apps. An earlier Meta announcement said video watermarking was still coming; this December announcement states video generated in Muse already carries Content Seal, so the two Meta sources differ on when video coverage started.

### How to use this at Touch Stone Publishers
1. Test Muse Video 2's 30-second clips with synchronized audio as a candidate source or comparison point for the video engine, since native audio sync in a generated clip is a capability not previously covered in this digest for Meta.
2. Note the Content Seal watermarking gap between Meta's two announcements as a point to verify directly before citing Meta's AI-labeling claims in any sector brief on content provenance.

---

## 4. xAI (Grok)

### Grok Bot 1.11.3: apps, Outlook mail routines, and OneNote (December 2026; exact date not stated; not in earlier issues)
Source: https://x.ai/changelog/bot
What xAI says:
- Grok Bot can now build and publish web apps directly from a chat, with a Publish card, an App secrets card, and a new Apps section in the Bot's Library.
- Routines can now be triggered by new mail arriving in a connected Outlook account, running as soon as the message arrives. A connected Bot can also read and write Outlook OneNote notebooks, sections, and pages.
- xAI's changelog does not give an exact release day for version 1.11.3 beyond the month; an earlier 1.11.1 entry in the same series, dated 11 December 2026, added Point and Chat on macOS and interactive street maps in Pages.

### How to use this at Touch Stone Publishers
1. Evaluate Grok Bot's new Outlook mail-triggered routines and OneNote read and write access as a candidate automation for any TSP workflow that currently moves information by hand between email and notes.

---

## Cross-vendor takeaways

1. Three of the four vendors shipped spreadsheet, notebook, or office-document integrations this window: OpenAI's ChatGPT Sheets, xAI's Grok Bot OneNote and Outlook routine triggers, and Meta's continued app-embedded media tools, suggesting a shared push to embed AI agents directly into everyday office file formats rather than only chat interfaces.
2. Anthropic's Claude Conjectures extends the AI-assisted scientific discovery thread from a single result, like the black hole physics work, to an open-ended catalog with outside funding attached, a step toward treating AI-generated hypotheses as a standing research pipeline rather than one-off findings.

---

## Upcoming
- OpenAI targets 23 December 2026 to retire GPT-5.6 Sol from Chat.
- Anthropic's new coordinated vulnerability disclosure timelines take effect 1 January 2027.

## Sources
- https://www.anthropic.com/claude-fable-and-mythos-5-2
- https://www.anthropic.com/claude/fable
- https://www.anthropic.com/claude/mythos
- https://www.anthropic.com/conjectures
- https://help.openai.com/en/articles/20001656-healthcare-model-configurations-in-the-openai-api
- https://openai.com/index/more-ways-to-move-care-forward-with-chatgpt-for-healthcare/
- https://help.openai.com/en/articles/20001638-retiring-advanced-and-standard-voice-in-chatgpt
- https://help.openai.com/en/articles/6825453-chatgpt-release-notes
- https://about.fb.com/news/2026/12/introducing-muse-image-2-muse-video-2-new-ai-features/
- https://ai.meta.com/blog/introducing-muse-image-muse-video-msl/
- https://x.ai/changelog/bot
