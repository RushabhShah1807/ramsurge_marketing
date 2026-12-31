---
name: video-graphics
description: "Static graphics for short-form content: cover frames, thumbnails, on-screen text design, carousel slides and grid look. Use for \"design the cover\", \"thumbnail text\", \"carousel design\" or text styling on video."
---

# video-graphics

Designs covers, slides and on-screen text that read fast on a phone and match the brand.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask for the reel or carousel topic, brand colours and fonts.
2. Write cover text and layout (54) with the hook (17).
3. Set text styles: size, contrast, safe zones (38, 61, 26).
4. For carousels follow topic 24 slide by slide.

## Output
Design spec: canvas size, text lines, font/size/colour, layout sketch in words, safe-zone check.

## Reel workflow
For any reel, the user's 10-step workflow and house rules apply: read [REEL-WORKFLOW.md](REEL-WORKFLOW.md) in this folder and do only this skill's step. Stay inside the approved step; wait for the user's yes.

## Knowledge bundled with this skill
- 01 Instagram Reel Framing: [cheat sheet](cheatsheets/01-framing.md) · [full guide](knowledge/01-framing.md)
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 07 Reel-Making Techniques: [cheat sheet](cheatsheets/07-reel-techniques.md) · [full guide](knowledge/07-reel-techniques.md)
- 15 Animation & Motion Graphics for Reels: [cheat sheet](cheatsheets/15-animation-motion.md) · [full guide](knowledge/15-animation-motion.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 21 SEO, AEO, GEO, AIO & SXO (Search and AI Visibility): [cheat sheet](cheatsheets/21-search-ai-visibility.md) · [full guide](knowledge/21-search-ai-visibility.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 24 Carousels: Format, Design and Strategy: [cheat sheet](cheatsheets/24-carousels.md) · [full guide](knowledge/24-carousels.md)
- 26 Captions & Copywriting for Reels: [cheat sheet](cheatsheets/26-captions-copywriting.md) · [full guide](knowledge/26-captions-copywriting.md)
- 32 Hindi & Regional Strategy (Hinglish, captions, dubbing, festivals): [cheat sheet](cheatsheets/32-hindi-regional-strategy.md) · [full guide](knowledge/32-hindi-regional-strategy.md)
- 35 Cinematic Cutting, Editing & Colour Grading: [cheat sheet](cheatsheets/35-cinematic-cutting-colour-grading.md) · [full guide](knowledge/35-cinematic-cutting-colour-grading.md)
- 38 Graphic Design for Reels: Composition, Colour, Contrast & Typography: [cheat sheet](cheatsheets/38-graphic-design-composition-typography.md) · [full guide](knowledge/38-graphic-design-composition-typography.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 52 Reel Formats: [cheat sheet](cheatsheets/52-reel-formats.md) · [full guide](knowledge/52-reel-formats.md)
- 54 Cover, Thumbnail and the Visual Hook: [cheat sheet](cheatsheets/54-cover-thumbnail-grid.md) · [full guide](knowledge/54-cover-thumbnail-grid.md)
- 61 Accessibility: Captions, Alt Text and Readable Text: [cheat sheet](cheatsheets/61-accessibility-captions-alt.md) · [full guide](knowledge/61-accessibility-captions-alt.md)
- 63 Brand Voice and Tone: [cheat sheet](cheatsheets/63-brand-voice.md) · [full guide](knowledge/63-brand-voice.md)
- 66 Cross-Posting and Repurposing per Platform: [cheat sheet](cheatsheets/66-cross-posting-repurposing-per-platform.md) · [full guide](knowledge/66-cross-posting-repurposing-per-platform.md)
- 77 Animation Styles, Paper Cut and Vox Production: [cheat sheet](cheatsheets/77-animation-styles-papercut-vox.md) · [full guide](knowledge/77-animation-styles-papercut-vox.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[video-graphics]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | video-graphics | task | output (short) | feedback | why | post id (if published)`
