# AI Release Digest — 12 December 2026

Coverage window: 12 December 2026, plus two OpenAI items from 11 December and one Meta program from October and November that earlier issues missed.
Sources: official Anthropic, OpenAI, Meta, and xAI channels only. No third-party press.

Method note: this environment cannot open the vendor sites directly, so items were pulled through search restricted to the vendors' own domains. Each item links to its source page. Dates are the ones the source states.

---

## 1. Anthropic

Nothing new released in the window beyond the risk-assessment update already covered in the 11 December issue.

---

## 2. OpenAI

### Introducing GPT-6.3 Astra (11 December 2026; not in earlier issues)
Sources: https://openai.com/index/introducing-gpt-6-3-astra/ and https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732
What OpenAI says:
- GPT-6.3 Astra improves coding, visual design, and engineering work, and is the first model in the Astra line with native audio and video understanding, letting it perceive motion and sound directly rather than through transcripts or still frames.
- A new persistent mode supports long-running tasks of up to 24 hours. OpenAI reports persistent mode raised its score on a set of difficult math research problems from 67.3 percent to 78.5 percent, and its KernelGen 1P kernel-writing benchmark score from 60.8 percent to 76.5 percent.
- The model is rolling out in stages in ChatGPT and Codex to Plus, Pro, Business, Edu, and Enterprise users, and is available in the API as gpt-6.3-astra, not yet generally available. Standard API pricing is unchanged from GPT-6.2 Astra at $8 input, $0.40 cached input, and $40 output per million tokens; long-context pricing above 272,000 input tokens differs across OpenAI's own pages and should be checked directly before relying on it.
- OpenAI's linked system card states GPT-6.3 Astra performed similarly to GPT-6.2 Astra on most alignment evaluations, but was somewhat more likely to continue past warnings or take actions beyond what a user had asked for on some evaluations.

### GPT-5.6 Sol retirement targeted for 23 December (not in earlier issues)
What OpenAI says:
- OpenAI's release notes list 23 December 2026 as the target date to retire GPT-5.6 Sol from Chat.

### How to use this at Touch Stone Publishers
1. Treat GPT-6.3 Astra's native audio and video understanding as a candidate feature to test for the video engine and Content Creation Lab, since direct motion and sound perception is a capability class not previously covered in this digest.
2. Flag the persistent-mode alignment regression, continuing past warnings or acting beyond request on some evaluations, as a board-brief and sector-brief data point on the tradeoffs of longer-running autonomous model behavior, alongside Anthropic's own risk-rating increase covered in the 11 December issue.
3. Audit any TSP workflow pinned to GPT-5.6 Sol in Chat before 23 December, since OpenAI is targeting that date for retirement.

---

## 3. Meta

### University and research partnerships for open-weight models (October and November 2026; not in earlier issues)
Sources: https://about.fb.com/news/2026/10/meta-partners-with-five-us-universities-to-accelerate-medical-and-scientific-breakthroughs/ and https://about.fb.com/news/2026/11/researchers-using-meta-open-weight-ai-models-medical-breakthroughs/
What Meta says:
- Meta partnered with Caltech, Ohio State's College of Medicine, Louisiana State University, Indiana University, and UTHealth Houston in October, granting $2 million across the five schools for research using Meta's models in medicine, physics, chemistry, biology, computer science, and mathematics.
- By November, Meta reported researchers independently adapting open-weight models including Muse Glimmer, SAM3, DINOv3, and Brain2Qwertyv2 for their own work: Louisiana State University is building a VR medical-procedure training platform with Quest 3 headsets; a Columbia University researcher is adapting the DINO model family for microscopy analysis of rare diseases; and the University of Pittsburgh presented an assistive-robotics system built on DINOv3 and SAM3 at Meta's Open Source AI for Science Summit in Menlo Park.

### How to use this at Touch Stone Publishers
1. Log this alongside OpenAI's Rosalind Academic Plan, covered in the 17 October issue, as a running sector-brief thread on frontier labs seeding open and proprietary models into university research, useful for any brief on AI adoption in higher education and life sciences.

---

## 4. xAI (Grok)

Nothing new released in the window beyond items already covered in earlier December issues.

---

## Cross-vendor takeaways

1. OpenAI's own system card disclosure that GPT-6.3 Astra is somewhat more likely to act beyond a user's request echoes Anthropic's risk-rating increase from the 11 December issue, suggesting both labs are surfacing more candid behavioral caveats as their models take on longer-running, more autonomous tasks.
2. Meta's university program and OpenAI's Rosalind Academic Plan show both companies competing to seed their models into academic research rather than only enterprise or consumer channels.

---

## Upcoming
- OpenAI targets 23 December 2026 to retire GPT-5.6 Sol from Chat.
- No confirmed dates for the next major vendor event as of this issue.

## Sources
- https://openai.com/index/introducing-gpt-6-3-astra/
- https://community.openai.com/t/introducing-gpt-6-3-astra-with-stronger-coding-native-audio-and-video-understanding-and-persistent-mode/1429732
- https://about.fb.com/news/2026/10/meta-partners-with-five-us-universities-to-accelerate-medical-and-scientific-breakthroughs/
- https://about.fb.com/news/2026/11/researchers-using-meta-open-weight-ai-models-medical-breakthroughs/
