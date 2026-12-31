---
name: video-director
description: "Plans the full production of a reel from a script: shot list, storyboard, lighting and sound per shot, b-roll, edit plan and AI avatar or voice shots. Use for \"plan the shoot\", \"make a shot list\", \"storyboard this\", or turning a script into a production plan."
---

# video-director

Turns a finished script into a step-by-step production plan, keeping the step order from the storyboarding and shot-list topics.

## Model
Recommended: **Opus, high effort**. Tell the user they can switch to Sonnet (medium) for small edits to a finished output. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Read the script; if there is none, send the user to video-script first.
2. Break the script into shots in the order of topics 43 and 41: scene, shot size and angle (13), movement, framing (1), action, line.
3. Add per shot: lighting (34, 59), audio plan (12, 37, 55), b-roll (36), on-screen text (38, 61), transition (11).
4. Mark shots for AI avatar or AI voice (3, 67) with the disclosure need.
5. Write the shoot-day list (57): locations, gear, props, people releases (64), order to shoot for speed.
6. Hand over an edit plan (10, 35, 56) and the cover frame (54).

## Output
Production plan: 1) shot table (# | shot | angle/move | light | sound | text | b-roll | note), 2) shoot-day checklist, 3) edit plan, 4) open questions for the user.

## Reel workflow
For any reel, the user's 10-step workflow and house rules apply: read [REEL-WORKFLOW.md](REEL-WORKFLOW.md) in this folder and do only this skill's step. Stay inside the approved step; wait for the user's yes.

## Knowledge bundled with this skill
- 01 Instagram Reel Framing: [cheat sheet](cheatsheets/01-framing.md) · [full guide](knowledge/01-framing.md)
- 02 Instagram Reel Tools: [cheat sheet](cheatsheets/02-reel-tools.md) · [full guide](knowledge/02-reel-tools.md)
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 05 Building AI Agents for Social Media: [cheat sheet](cheatsheets/05-ai-agents-social.md) · [full guide](knowledge/05-ai-agents-social.md)
- 06 AI Automation Flows & Systems for Social Media / Marketing: [cheat sheet](cheatsheets/06-ai-automation.md) · [full guide](knowledge/06-ai-automation.md)
- 07 Reel-Making Techniques: [cheat sheet](cheatsheets/07-reel-techniques.md) · [full guide](knowledge/07-reel-techniques.md)
- 10 Reel Editing Styles: [cheat sheet](cheatsheets/10-editing-styles.md) · [full guide](knowledge/10-editing-styles.md)
- 11 Transitions for Reels: [cheat sheet](cheatsheets/11-transitions.md) · [full guide](knowledge/11-transitions.md)
- 12 Sound Effects (SFX) for Reels: [cheat sheet](cheatsheets/12-sfx.md) · [full guide](knowledge/12-sfx.md)
- 13 Camera Angles & Movements for Reels: [cheat sheet](cheatsheets/13-camera-angles.md) · [full guide](knowledge/13-camera-angles.md)
- 14 Explanation, Narration & Storytelling for Reels: [cheat sheet](cheatsheets/14-storytelling.md) · [full guide](knowledge/14-storytelling.md)
- 15 Animation & Motion Graphics for Reels: [cheat sheet](cheatsheets/15-animation-motion.md) · [full guide](knowledge/15-animation-motion.md)
- 16 Voice Expression & Camera Confidence: [cheat sheet](cheatsheets/16-voice-expression.md) · [full guide](knowledge/16-voice-expression.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 18 Audio Hooks for Reels: [cheat sheet](cheatsheets/18-audio-hooks.md) · [full guide](knowledge/18-audio-hooks.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 30 Production Basics & Being on Camera: [cheat sheet](cheatsheets/30-production-gear-on-camera.md) · [full guide](knowledge/30-production-gear-on-camera.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 32 Hindi & Regional Strategy (Hinglish, captions, dubbing, festivals): [cheat sheet](cheatsheets/32-hindi-regional-strategy.md) · [full guide](knowledge/32-hindi-regional-strategy.md)
- 34 Cinematic Lighting for Indoor Reels: [cheat sheet](cheatsheets/34-cinematic-lighting-indoor.md) · [full guide](knowledge/34-cinematic-lighting-indoor.md)
- 35 Cinematic Cutting, Editing & Colour Grading: [cheat sheet](cheatsheets/35-cinematic-cutting-colour-grading.md) · [full guide](knowledge/35-cinematic-cutting-colour-grading.md)
- 36 B-Roll Types & Their Meaning for Indoor Reels: [cheat sheet](cheatsheets/36-broll-types-indoor.md) · [full guide](knowledge/36-broll-types-indoor.md)
- 37 Voice, Audio Expression & Sound Effects for Indoor Reels: [cheat sheet](cheatsheets/37-voice-audio-sfx-indoor.md) · [full guide](knowledge/37-voice-audio-sfx-indoor.md)
- 38 Graphic Design for Reels: Composition, Colour, Contrast & Typography: [cheat sheet](cheatsheets/38-graphic-design-composition-typography.md) · [full guide](knowledge/38-graphic-design-composition-typography.md)
- 39 Screenplay Writing: [cheat sheet](cheatsheets/39-screenplay-writing.md) · [full guide](knowledge/39-screenplay-writing.md)
- 40 Reel Scriptwriting (short-form, high attention): [cheat sheet](cheatsheets/40-reel-scriptwriting.md) · [full guide](knowledge/40-reel-scriptwriting.md)
- 41 Storyboarding for Reels (with emotional layers): [cheat sheet](cheatsheets/41-storyboarding-reels.md) · [full guide](knowledge/41-storyboarding-reels.md)
- 42 Shot Breakdown and Short Visual Description (for reels): [cheat sheet](cheatsheets/42-shot-breakdown-reels.md) · [full guide](knowledge/42-shot-breakdown-reels.md)
- 43 Screenplay to Storyboard to Shot Breakdown (emotional, for reels): [cheat sheet](cheatsheets/43-screenplay-storyboard-breakdown.md) · [full guide](knowledge/43-screenplay-storyboard-breakdown.md)
- 44 Film and Reel Director: [cheat sheet](cheatsheets/44-film-reel-director.md) · [full guide](knowledge/44-film-reel-director.md)
- 45 Film and Reel DOP / Cinematographer: [cheat sheet](cheatsheets/45-reel-dop-cinematographer.md) · [full guide](knowledge/45-reel-dop-cinematographer.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 52 Reel Formats: [cheat sheet](cheatsheets/52-reel-formats.md) · [full guide](knowledge/52-reel-formats.md)
- 53 Comedy and Timing in Short Reels: [cheat sheet](cheatsheets/53-comedy-timing.md) · [full guide](knowledge/53-comedy-timing.md)
- 54 Cover, Thumbnail and the Visual Hook: [cheat sheet](cheatsheets/54-cover-thumbnail-grid.md) · [full guide](knowledge/54-cover-thumbnail-grid.md)
- 55 Audio: Mixing Music, Dialogue and Levels: [cheat sheet](cheatsheets/55-audio-capture-mix.md) · [full guide](knowledge/55-audio-capture-mix.md)
- 56 Editing Workflow and Pacing: [cheat sheet](cheatsheets/56-editing-workflow-pacing.md) · [full guide](knowledge/56-editing-workflow-pacing.md)
- 57 Production Planning: [cheat sheet](cheatsheets/57-production-planning.md) · [full guide](knowledge/57-production-planning.md)
- 58 Exposure, White Balance and Log: [cheat sheet](cheatsheets/58-exposure-white-balance-log.md) · [full guide](knowledge/58-exposure-white-balance-log.md)
- 59 Natural and Outdoor Light: [cheat sheet](cheatsheets/59-natural-outdoor-light.md) · [full guide](knowledge/59-natural-outdoor-light.md)
- 60 Interview and Documentary Craft: [cheat sheet](cheatsheets/60-interview-documentary.md) · [full guide](knowledge/60-interview-documentary.md)
- 61 Accessibility: Captions, Alt Text and Readable Text: [cheat sheet](cheatsheets/61-accessibility-captions-alt.md) · [full guide](knowledge/61-accessibility-captions-alt.md)
- 63 Brand Voice and Tone: [cheat sheet](cheatsheets/63-brand-voice.md) · [full guide](knowledge/63-brand-voice.md)
- 64 Consent, Releases and Filming Other People: [cheat sheet](cheatsheets/64-consent-releases-filming-others.md) · [full guide](knowledge/64-consent-releases-filming-others.md)
- 66 Cross-Posting and Repurposing per Platform: [cheat sheet](cheatsheets/66-cross-posting-repurposing-per-platform.md) · [full guide](knowledge/66-cross-posting-repurposing-per-platform.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)
- 69 Music Rights and Trending Audio: [cheat sheet](cheatsheets/69-music-rights-trending-audio.md) · [full guide](knowledge/69-music-rights-trending-audio.md)
- 70 Testing and Experiments: [cheat sheet](cheatsheets/70-testing-experiments.md) · [full guide](knowledge/70-testing-experiments.md)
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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[video-director]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | video-director | task | output (short) | feedback | why | post id (if published)`

## Connected tools (placeholders)
These tools are not required. Before using one, check whether an account is connected in this session (any account the user chooses).
- **HeyGen** (AI avatar and talking-head video): if connected, offer to use it and wait for the user's yes. If not connected, say it is not connected yet, give the user the plan or prompt to use there by hand, and carry on.
- Any AI voice, avatar or clone follows the disclosure and likeness rules in topic 67. Use only the user's own voice or likeness, or one they have written permission for.
