---
name: content-ideas
description: "Generates reel and post ideas for a niche: topic lists, trend and festival hooks, series ideas and angles from past winners. Use for \"give me ideas\", \"what should I post this week\", or \"I am out of ideas\"."
---

# content-ideas

Produces a ranked idea list with a hook and format for each.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask for the niche and audience if not known.
2. Pull ideas from the topic finder method (46), trends (25) and search (21).
3. Give each idea a funnel stage (8), a hook (17) and a format.
4. Rank by fit and effort.

## Output
Table: # | idea | hook | format | funnel stage | effort.

## Reel workflow
For any reel, the user's 10-step workflow and house rules apply: read [REEL-WORKFLOW.md](REEL-WORKFLOW.md) in this folder and do only this skill's step. Stay inside the approved step; wait for the user's yes.

## Knowledge bundled with this skill
- 08 Marketing Strategy: [cheat sheet](cheatsheets/08-marketing-strategy.md) · [full guide](knowledge/08-marketing-strategy.md)
- 09 Social Media Viral Strategy: [cheat sheet](cheatsheets/09-viral-strategy.md) · [full guide](knowledge/09-viral-strategy.md)
- 14 Explanation, Narration & Storytelling for Reels: [cheat sheet](cheatsheets/14-storytelling.md) · [full guide](knowledge/14-storytelling.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 21 SEO, AEO, GEO, AIO & SXO (Search and AI Visibility): [cheat sheet](cheatsheets/21-search-ai-visibility.md) · [full guide](knowledge/21-search-ai-visibility.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 25 Trend-Jacking: Spot Trends Early and Ride Them: [cheat sheet](cheatsheets/25-trend-jacking.md) · [full guide](knowledge/25-trend-jacking.md)
- 28 Collabs, PR & Repurposing: [cheat sheet](cheatsheets/28-collabs-pr-repurposing.md) · [full guide](knowledge/28-collabs-pr-repurposing.md)
- 32 Hindi & Regional Strategy (Hinglish, captions, dubbing, festivals): [cheat sheet](cheatsheets/32-hindi-regional-strategy.md) · [full guide](knowledge/32-hindi-regional-strategy.md)
- 46 Topics and Subjects Finder: [cheat sheet](cheatsheets/46-topics-subjects-finder.md) · [full guide](knowledge/46-topics-subjects-finder.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 52 Reel Formats: [cheat sheet](cheatsheets/52-reel-formats.md) · [full guide](knowledge/52-reel-formats.md)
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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-ideas]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-ideas | task | output (short) | feedback | why | post id (if published)`
