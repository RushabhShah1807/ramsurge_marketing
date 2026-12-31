---
name: content-tools
description: "Picks the right app or AI tool for a content job: editing apps, AI video, voice, avatar, caption and automation tools, with costs and limits. Use for \"which app should I use\", \"best AI tool for X\", \"tool stack\"."
---

# content-tools

Recommends tools from the tool topics, free options first, and says what each costs and risks.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask the job, budget and device.
2. Compare 2 to 3 tools from topics 2 and 3.
3. Note AI disclosure (67) and security (72) for any tool that needs account access.
4. Recommend one and the first step.

## Output
Table: tool | does | cost | limit | risk; then the pick and why.

## Knowledge bundled with this skill
- 02 Instagram Reel Tools: [cheat sheet](cheatsheets/02-reel-tools.md) · [full guide](knowledge/02-reel-tools.md)
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 05 Building AI Agents for Social Media: [cheat sheet](cheatsheets/05-ai-agents-social.md) · [full guide](knowledge/05-ai-agents-social.md)
- 06 AI Automation Flows & Systems for Social Media / Marketing: [cheat sheet](cheatsheets/06-ai-automation.md) · [full guide](knowledge/06-ai-automation.md)
- 12 Sound Effects (SFX) for Reels: [cheat sheet](cheatsheets/12-sfx.md) · [full guide](knowledge/12-sfx.md)
- 15 Animation & Motion Graphics for Reels: [cheat sheet](cheatsheets/15-animation-motion.md) · [full guide](knowledge/15-animation-motion.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 55 Audio: Mixing Music, Dialogue and Levels: [cheat sheet](cheatsheets/55-audio-capture-mix.md) · [full guide](knowledge/55-audio-capture-mix.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)
- 72 Account Security and Recovery: [cheat sheet](cheatsheets/72-account-security-recovery.md) · [full guide](knowledge/72-account-security-recovery.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-tools]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-tools | task | output (short) | feedback | why | post id (if published)`

## Connected tools (placeholders)
These tools are not required. Before using one, check whether an account is connected in this session (any account the user chooses).
- **HeyGen** (AI avatar and talking-head video): if connected, offer to use it and wait for the user's yes. If not connected, say it is not connected yet, give the user the plan or prompt to use there by hand, and carry on.
- **ElevenLabs** (AI voice, voice cloning and sound effects): if connected, offer to use it and wait for the user's yes. If not connected, say it is not connected yet, give the user the plan or prompt to use there by hand, and carry on.
- Any AI voice, avatar or clone follows the disclosure and likeness rules in topic 67. Use only the user's own voice or likeness, or one they have written permission for.
