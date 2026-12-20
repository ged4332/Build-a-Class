# AI Release Digest — 20 December 2026

Coverage window: 20 December 2026, plus several items from 17 and 18 December that earlier issues missed.
Sources: official Anthropic, OpenAI, Meta, and xAI channels only. No third-party press.

Method note: this environment cannot open the vendor sites directly, so items were pulled through search restricted to the vendors' own domains. Each item links to its source page. Dates are the ones the source states; one Meta item's exact day could not be confirmed and is noted below.

---

## 1. Anthropic

### Claude Conjectures grant mechanics clarified (18 December 2026; not in earlier issues)
Source: https://www.anthropic.com/conjectures
What Anthropic says:
- Anthropic clarified the funding structure behind the Claude Conjectures program covered in the 18 December issue. Each accepted project gets an initial cash award of $120,000, which includes up to $20,000 for indirect costs, in addition to $100,000 in Claude credits through its AI for Science program. These are separate pools of funding, not one combined figure.
- One grant is awarded per conjecture, and a researcher or lab can apply to more than one, though Anthropic may cap applications per applicant. Grantees who publish progress within six months, such as a paper, preprint, or public dataset, can apply for follow-on funding. Anthropic says it will start reviewing applications in the first week of January 2027.

### How to use this at Touch Stone Publishers
1. Update the Claude Conjectures sector-brief item from the 18 December issue with the corrected funding structure, since the earlier figure understated the total support available to a single accepted project.

---

## 2. OpenAI

### ChatGPT app for Apple Watch (17 December 2026; not in earlier issues)
Source: https://help.openai.com/en/articles/20001746-using-your-dot-on-apple-watch
What OpenAI says:
- A new Apple Watch app lets a user read messages from their dot, send typed or dictated replies, and start an in-app voice call that can run over Wi-Fi or cellular without the iPhone nearby. Watch face complications let a user open a chat, dictate a message, or start a call directly from the watch face.
- Requirements include watchOS 26 or later, the latest iPhone ChatGPT app, an active dot, and a Plus, Pro, or Business account in a supported region, with a minimum age of 18. The app is not available for Enterprise, Edu, or Healthcare workspaces, or any workspace requiring single sign-on.

### End of Intel Mac support for ChatGPT and Codex (18 December 2026; not in earlier issues)
Source: https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex
What OpenAI says:
- OpenAI will end support for Intel-based Macs in the ChatGPT desktop app, the Codex CLI, and the Codex IDE extension on 15 January 2027. OpenAI states existing installs will keep working since it does not plan to disable them, but compatibility and fixes are not guaranteed after that date.
- The change also applies to organization-managed Macs in Enterprise and Edu workspaces. OpenAI separately plans to retire the previous ChatGPT Classic app on 30 January 2027.

### Managed Authorization beta for ChatGPT plugins (17 December 2026; not in earlier issues)
Source: https://help.openai.com/en/articles/20001751-managed-authorization-for-chatgpt-plugins
What OpenAI says:
- Managed Authorization is now in beta for ChatGPT Enterprise workspaces worldwide and for Business workspaces. It lets admins turn on role-based, automatic sign-in for any of 21 supported plugins, starting with specific roles or rolling it out to everyone with access to that plugin. Custom plugins a workspace owns are excluded from the Enterprise beta.
- Setup involves copying an issuer URL from ChatGPT into the external service's admin settings as a trusted issuer. OpenAI states the role-based setting does not change who can access the connected service, only how sign-in works.

### How to use this at Touch Stone Publishers
1. Pilot the ChatGPT Apple Watch app for quick voice check-ins with the dot while away from a desk, confirming it is not blocked by any single sign-on requirement on the TSP workspace.
2. Audit any TSP machine running the ChatGPT desktop app or Codex CLI for Intel versus Apple silicon before 15 January 2027, since Intel Macs will stop receiving guaranteed compatibility and fixes after that date.
3. Evaluate Managed Authorization if TSP connects any of the 21 supported plugins to ChatGPT Business or Enterprise, since role-based automatic sign-in could simplify access for staff using those integrations.

---

## 3. Meta

### Introducing the strongest standard for teens on Instagram and Facebook (mid-December 2026; exact day not stated; not in earlier issues)
Source: https://about.fb.com/news/2026/12/introducing-strongest-standard-teens-instagram-and-facebook/
What Meta says:
- Meta is rolling out new teen protections now and more in February, and is publicly asking TikTok and YouTube to adopt the same standard. Available now: teens get a usage reminder after 15 minutes of continuous use plus extra prompts at 60 and 90 minutes daily, and supervising parents can require a chronological feed instead of algorithmic recommendations on Instagram and Facebook.
- Coming in February: a default two-hour daily limit across Facebook and Instagram combined that only a parent can lift, a midnight-to-6am block called Night Mode, and a School Mode that mutes notifications during school hours.
- Meta frames this as the first phase of its August 2026 agreement with a bipartisan group of 52 US state attorneys general, and argues that limiting teens on one app alone just shifts their time elsewhere, citing a JAMA study it says found TikTok and YouTube account for nearly 70 percent of teens' social media time. These claims and figures are Meta's own.

### How to use this at Touch Stone Publishers
1. Log this as a sector-brief and board-brief item in the running thread on AI and platform safety governance, since Meta is explicitly trying to set an industry standard and naming the attorneys general agreement as the driver, relevant for any brief tracking regulatory pressure on consumer tech platforms.

---

## 4. xAI (Grok)

### Grok Bot 1.13.1: read aloud, skill files, and Teams channels (18 December 2026; not in earlier issues)
Source: https://x.ai/changelog/bot
What xAI says:
- A new Read Aloud option appears in a Bot reply's menu and right-click menu, requiring Desktop version 1.13.1 or later. A Bot can now save background material, such as a link, file, or chat excerpt, and a saved skill can retain a folder of files from the Bot's computer for later use.
- In Microsoft Teams, a Bot can now monitor every post in a channel where it is installed, once a team owner or admin approves that behavior, letting a channel routine act on posts that do not mention the Bot directly. The same release adds a Slack workspace access switch for admins and a "send to bot" option for flagging insights to the Bot they concern.

### How to use this at Touch Stone Publishers
1. Evaluate Grok Bot's new Teams channel monitoring as a candidate automation for any TSP workflow that currently requires manually tagging a Bot in a channel to get its attention.

---

## Cross-vendor takeaways

1. OpenAI and xAI both shipped new ways to reach their assistants without opening the main app this window, OpenAI through a native Apple Watch app and xAI through Teams channel monitoring and a Slack access switch, continuing the push to embed assistants into existing communication tools rather than a single chat window.
2. Meta's public call for TikTok and YouTube to adopt its teen-safety standard is a notable shift from unilateral feature announcements to an explicit industry-standard push, tied directly to a government agreement rather than voluntary policy.

---

## Upcoming
- OpenAI targets 23 December 2026 to retire GPT-5.6 Sol from Chat.
- OpenAI will end Intel Mac support for ChatGPT desktop and Codex on 15 January 2027, and retire ChatGPT Classic on 30 January 2027.
- Anthropic's new coordinated vulnerability disclosure timelines take effect 1 January 2027.
- Anthropic says it will start reviewing Claude Conjectures grant applications in the first week of January 2027.
- Meta's stricter teen limits, Night Mode, and School Mode are set to roll out in February 2027.

## Sources
- https://www.anthropic.com/conjectures
- https://help.openai.com/en/articles/20001746-using-your-dot-on-apple-watch
- https://help.openai.com/en/articles/20001756-end-of-intel-mac-support-for-chatgpt-and-codex
- https://help.openai.com/en/articles/20001751-managed-authorization-for-chatgpt-plugins
- https://about.fb.com/news/2026/12/introducing-strongest-standard-teens-instagram-and-facebook/
- https://x.ai/changelog/bot
