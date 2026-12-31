---
name: content-publish
description: "Gets a finished reel ready to post: caption, keywords, cover, alt text, disclosure tags, audio rights, cross-posting versions and posting checklist. Use for \"ready to post\", \"publish checklist\", \"post this to YouTube Shorts too\"."
---

# content-publish

Runs the pre-publish checklist and prepares per-platform versions. It never posts; the user posts or approves.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Read the final script or video notes.
2. Caption and keywords (26, 21), cover (54), alt text and captions (61).
3. Check disclosure, AI label and audio rights if bundled.
4. Make per-platform versions (66).
5. Ask before any posting; posting needs the user's yes.

## Output
Publish pack: caption, hashtags/keywords, cover text, alt text, checklist ✓/✗, per-platform notes.

## Reel workflow
For any reel, the user's 10-step workflow and house rules apply: read [REEL-WORKFLOW.md](REEL-WORKFLOW.md) in this folder and do only this skill's step. Stay inside the approved step; wait for the user's yes.

## Knowledge bundled with this skill
- 09 Social Media Viral Strategy: [cheat sheet](cheatsheets/09-viral-strategy.md) · [full guide](knowledge/09-viral-strategy.md)
- 21 SEO, AEO, GEO, AIO & SXO (Search and AI Visibility): [cheat sheet](cheatsheets/21-search-ai-visibility.md) · [full guide](knowledge/21-search-ai-visibility.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 24 Carousels: Format, Design and Strategy: [cheat sheet](cheatsheets/24-carousels.md) · [full guide](knowledge/24-carousels.md)
- 26 Captions & Copywriting for Reels: [cheat sheet](cheatsheets/26-captions-copywriting.md) · [full guide](knowledge/26-captions-copywriting.md)
- 28 Collabs, PR & Repurposing: [cheat sheet](cheatsheets/28-collabs-pr-repurposing.md) · [full guide](knowledge/28-collabs-pr-repurposing.md)
- 29 Monetization & Brand Deals: [cheat sheet](cheatsheets/29-monetization-brand-deals.md) · [full guide](knowledge/29-monetization-brand-deals.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 32 Hindi & Regional Strategy (Hinglish, captions, dubbing, festivals): [cheat sheet](cheatsheets/32-hindi-regional-strategy.md) · [full guide](knowledge/32-hindi-regional-strategy.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 54 Cover, Thumbnail and the Visual Hook: [cheat sheet](cheatsheets/54-cover-thumbnail-grid.md) · [full guide](knowledge/54-cover-thumbnail-grid.md)
- 61 Accessibility: Captions, Alt Text and Readable Text: [cheat sheet](cheatsheets/61-accessibility-captions-alt.md) · [full guide](knowledge/61-accessibility-captions-alt.md)
- 62 Stories and Live: [cheat sheet](cheatsheets/62-stories-and-live.md) · [full guide](knowledge/62-stories-and-live.md)
- 66 Cross-Posting and Repurposing per Platform: [cheat sheet](cheatsheets/66-cross-posting-repurposing-per-platform.md) · [full guide](knowledge/66-cross-posting-repurposing-per-platform.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)
- 69 Music Rights and Trending Audio: [cheat sheet](cheatsheets/69-music-rights-trending-audio.md) · [full guide](knowledge/69-music-rights-trending-audio.md)
- 71 Paid Boosting and Ad Rules: [cheat sheet](cheatsheets/71-paid-boosting-ad-rules.md) · [full guide](knowledge/71-paid-boosting-ad-rules.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-publish]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-publish | task | output (short) | feedback | why | post id (if published)`
