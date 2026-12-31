---
name: content-analysis
description: "Analyses reel and account performance: retention graphs, views, saves, shares, hook and CTA results, A/B tests, and learning patterns from past posts. Use for \"why did this reel flop\", \"analyse my numbers\", \"what is working\", or the weekly pattern review."
---

# content-analysis

Reads post numbers, finds the cause of drops and wins, and proposes lessons for the user to approve.

## Model
Recommended: **Opus, high effort**. Tell the user they can switch to Sonnet (medium) for small edits to a finished output. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Get the numbers (see Analytics source); never guess numbers.
2. Read retention: steep drop at 2 seconds = hook, slow slide = pacing, spikes = rewatch (51).
3. Check hook (17), audio hook (18) and CTA (19) against the result.
4. For tests, compare like with like and say if the sample is too small (70).
5. Propose lessons; the user approves them.

## Output
Findings (cause → evidence → fix), then proposed lessons as `status: proposed`.

## Knowledge bundled with this skill
- 09 Social Media Viral Strategy: [cheat sheet](cheatsheets/09-viral-strategy.md) · [full guide](knowledge/09-viral-strategy.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 18 Audio Hooks for Reels: [cheat sheet](cheatsheets/18-audio-hooks.md) · [full guide](knowledge/18-audio-hooks.md)
- 19 Strong CTAs (Calls to Action) for Reels: [cheat sheet](cheatsheets/19-cta.md) · [full guide](knowledge/19-cta.md)
- 21 SEO, AEO, GEO, AIO & SXO (Search and AI Visibility): [cheat sheet](cheatsheets/21-search-ai-visibility.md) · [full guide](knowledge/21-search-ai-visibility.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 24 Carousels: Format, Design and Strategy: [cheat sheet](cheatsheets/24-carousels.md) · [full guide](knowledge/24-carousels.md)
- 26 Captions & Copywriting for Reels: [cheat sheet](cheatsheets/26-captions-copywriting.md) · [full guide](knowledge/26-captions-copywriting.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 54 Cover, Thumbnail and the Visual Hook: [cheat sheet](cheatsheets/54-cover-thumbnail-grid.md) · [full guide](knowledge/54-cover-thumbnail-grid.md)
- 62 Stories and Live: [cheat sheet](cheatsheets/62-stories-and-live.md) · [full guide](knowledge/62-stories-and-live.md)
- 65 Comments and Community Moderation: [cheat sheet](cheatsheets/65-comments-community-moderation.md) · [full guide](knowledge/65-comments-community-moderation.md)
- 68 Creator Wellbeing and Burnout: [cheat sheet](cheatsheets/68-creator-wellbeing-burnout.md) · [full guide](knowledge/68-creator-wellbeing-burnout.md)
- 70 Testing and Experiments: [cheat sheet](cheatsheets/70-testing-experiments.md) · [full guide](knowledge/70-testing-experiments.md)
- 71 Paid Boosting and Ad Rules: [cheat sheet](cheatsheets/71-paid-boosting-ad-rules.md) · [full guide](knowledge/71-paid-boosting-ad-rules.md)
- 73 Client Delivery and Reporting (Agency): [cheat sheet](cheatsheets/73-client-delivery-reporting.md) · [full guide](knowledge/73-client-delivery-reporting.md)

## Platform files
Load only the file for the platform the user is posting to:
- [Instagram Reels](platforms/instagram-reels.md)
- [YouTube Shorts](platforms/youtube-shorts.md)
- [Instagram carousels](platforms/instagram-carousels.md)
- [Paid ads and boosting](platforms/paid-ads.md)

## Working rules
- Four lenses on every answer: emotional, visual, logical, critical. Say which lens drove a recommendation when it matters.
- Read the bundled cheat sheets listed above before answering; they hold every rule in short form. Open the full guide in `knowledge/` when you need a template, an example, the exact wording or a source. For any topic not bundled here, say so and point to `content-knowledge`.
- Cite rules as [NN R5] so the user can check them.
- The user signs in to any site or tool. Never ask for or store passwords or keys.
- Suggest a tool only with the user's approval first.
- Use a private work-style note only if the user has one; do not create one without asking.

## Ask before every update
Nothing changes without the user's yes, every time. One exception: the single `outcomes.md` line for a finished reel (REEL-WORKFLOW.md, Step 11) is logged automatically. Before each of these, say what will change and wait for approval:
- writing any other line to `outcomes.md` or a file to `analytics/`
- fetching analytics from any tool or site
- adding, approving, retiring or applying a lesson (no auto-approval, whatever the confidence)
- drafting or applying any change to a knowledge topic
- rebuilding the skills
- pushing anything to any repo

## Memory (learning from past work)
Memory lives outside this skill so it follows the user to any computer or account:
1. Private GitHub repo `RushabhShah1807/ramsurge_memory`.
2. If GitHub is not reachable: a local `ramsurge_memory/` folder, and tell the user to sync it to the repo later.
Never write memory into the public skills repo.

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-analysis]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-analysis | task | output (short) | feedback | why | post id (if published)`

## Analytics source (placeholder, not connected yet)
No analytics source is set up yet. The first time post numbers are needed, ask the user once to set up a source. Let the user pick any account or tool they want. Options to offer: a connected analytics tool (ask which one), the Instagram reader (views only), or the user pastes or screenshots the insights screen. Once the user has chosen a source, use it from then on without asking again to set it up. Still ask before each fetch or save, as the working rules say.

## Pattern step (learning from numbers)
Run weekly, or after every 10 new lines in `outcomes.md`, or when the user asks.
1. Get post numbers into `analytics/` (one file per post). Sources in order: a connected analytics tool if the user has one and approves; the Instagram reader for view counts; or ask the user to paste or screenshot the insights screen.
2. Match each post to its `outcomes.md` line by post id.
3. Look for repeated patterns across at least 5 tasks or posts (hook type, length, CTA, format, topic, posting time) and in the user's feedback reasons.
4. Add each pattern to `lessons.md` as `status: proposed` with evidence and confidence. Show the user the proposed lessons; only the user marks them `approved`.
5. If a lesson contradicts a knowledge topic, hand it to content-researcher as a topic-change draft; never edit topics here.
