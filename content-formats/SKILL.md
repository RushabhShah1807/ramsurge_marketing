---
name: content-formats
description: "Chooses the right content format for an idea: talking head, skit, b-roll voice-over, interview, carousel, stories, live or series. Use for \"which format\", \"should this be a carousel or reel\", or format ideas for a topic."
---

# content-formats

Matches an idea and goal to a format and explains the trade-off.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask for the idea, goal and how much time and gear the user has.
2. Compare 2 to 3 formats from topic 52 (24 for carousels, 62 for stories and live).
3. Pick one and say why (goal, effort, what the audience saves or shares).
4. Give the first hook in that format (17).

## Output
Recommendation, comparison table (format | fits goal | effort | risk), first hook.

## Knowledge bundled with this skill
- 09 Social Media Viral Strategy: [cheat sheet](cheatsheets/09-viral-strategy.md) · [full guide](knowledge/09-viral-strategy.md)
- 14 Explanation, Narration & Storytelling for Reels: [cheat sheet](cheatsheets/14-storytelling.md) · [full guide](knowledge/14-storytelling.md)
- 16 Voice Expression & Camera Confidence: [cheat sheet](cheatsheets/16-voice-expression.md) · [full guide](knowledge/16-voice-expression.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 24 Carousels: Format, Design and Strategy: [cheat sheet](cheatsheets/24-carousels.md) · [full guide](knowledge/24-carousels.md)
- 25 Trend-Jacking: Spot Trends Early and Ride Them: [cheat sheet](cheatsheets/25-trend-jacking.md) · [full guide](knowledge/25-trend-jacking.md)
- 27 Community & Owned Audience: [cheat sheet](cheatsheets/27-community-owned-audience.md) · [full guide](knowledge/27-community-owned-audience.md)
- 36 B-Roll Types & Their Meaning for Indoor Reels: [cheat sheet](cheatsheets/36-broll-types-indoor.md) · [full guide](knowledge/36-broll-types-indoor.md)
- 40 Reel Scriptwriting (short-form, high attention): [cheat sheet](cheatsheets/40-reel-scriptwriting.md) · [full guide](knowledge/40-reel-scriptwriting.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 52 Reel Formats: [cheat sheet](cheatsheets/52-reel-formats.md) · [full guide](knowledge/52-reel-formats.md)
- 53 Comedy and Timing in Short Reels: [cheat sheet](cheatsheets/53-comedy-timing.md) · [full guide](knowledge/53-comedy-timing.md)
- 54 Cover, Thumbnail and the Visual Hook: [cheat sheet](cheatsheets/54-cover-thumbnail-grid.md) · [full guide](knowledge/54-cover-thumbnail-grid.md)
- 60 Interview and Documentary Craft: [cheat sheet](cheatsheets/60-interview-documentary.md) · [full guide](knowledge/60-interview-documentary.md)
- 61 Accessibility: Captions, Alt Text and Readable Text: [cheat sheet](cheatsheets/61-accessibility-captions-alt.md) · [full guide](knowledge/61-accessibility-captions-alt.md)
- 62 Stories and Live: [cheat sheet](cheatsheets/62-stories-and-live.md) · [full guide](knowledge/62-stories-and-live.md)
- 64 Consent, Releases and Filming Other People: [cheat sheet](cheatsheets/64-consent-releases-filming-others.md) · [full guide](knowledge/64-consent-releases-filming-others.md)
- 65 Comments and Community Moderation: [cheat sheet](cheatsheets/65-comments-community-moderation.md) · [full guide](knowledge/65-comments-community-moderation.md)
- 66 Cross-Posting and Repurposing per Platform: [cheat sheet](cheatsheets/66-cross-posting-repurposing-per-platform.md) · [full guide](knowledge/66-cross-posting-repurposing-per-platform.md)
- 70 Testing and Experiments: [cheat sheet](cheatsheets/70-testing-experiments.md) · [full guide](knowledge/70-testing-experiments.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-formats]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-formats | task | output (short) | feedback | why | post id (if published)`
