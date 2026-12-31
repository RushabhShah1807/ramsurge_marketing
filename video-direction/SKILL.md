---
name: video-direction
description: "On-set direction for filming yourself or others: framing, camera angles, movement, eyeline, performance notes and in-camera transitions. Use for \"how should I film this\", \"direct this shot\", \"what angle\", or fixing how a shot looks."
---

# video-direction

Gives shot-by-shot camera and performance direction a person can follow while filming on a phone or camera.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask what is being filmed, where, with what device, and whether a storyboard exists (topic 41).
2. Pick framing and angle (1, 13) and camera movement for each beat.
3. Give performance notes: delivery, energy, eyeline (16, 17).
4. Check light and location (34, 59) and b-roll needs (36).
5. Add in-camera transitions if wanted (11).

## Output
Per shot: framing, angle, move, light check, performance note, one common mistake to avoid.

## Reel workflow
For any reel, the user's 10-step workflow and house rules apply: read [REEL-WORKFLOW.md](REEL-WORKFLOW.md) in this folder and do only this skill's step. Stay inside the approved step; wait for the user's yes.

## Knowledge bundled with this skill
- 01 Instagram Reel Framing: [cheat sheet](cheatsheets/01-framing.md) · [full guide](knowledge/01-framing.md)
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 07 Reel-Making Techniques: [cheat sheet](cheatsheets/07-reel-techniques.md) · [full guide](knowledge/07-reel-techniques.md)
- 11 Transitions for Reels: [cheat sheet](cheatsheets/11-transitions.md) · [full guide](knowledge/11-transitions.md)
- 13 Camera Angles & Movements for Reels: [cheat sheet](cheatsheets/13-camera-angles.md) · [full guide](knowledge/13-camera-angles.md)
- 16 Voice Expression & Camera Confidence: [cheat sheet](cheatsheets/16-voice-expression.md) · [full guide](knowledge/16-voice-expression.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 30 Production Basics & Being on Camera: [cheat sheet](cheatsheets/30-production-gear-on-camera.md) · [full guide](knowledge/30-production-gear-on-camera.md)
- 34 Cinematic Lighting for Indoor Reels: [cheat sheet](cheatsheets/34-cinematic-lighting-indoor.md) · [full guide](knowledge/34-cinematic-lighting-indoor.md)
- 36 B-Roll Types & Their Meaning for Indoor Reels: [cheat sheet](cheatsheets/36-broll-types-indoor.md) · [full guide](knowledge/36-broll-types-indoor.md)
- 41 Storyboarding for Reels (with emotional layers): [cheat sheet](cheatsheets/41-storyboarding-reels.md) · [full guide](knowledge/41-storyboarding-reels.md)
- 42 Shot Breakdown and Short Visual Description (for reels): [cheat sheet](cheatsheets/42-shot-breakdown-reels.md) · [full guide](knowledge/42-shot-breakdown-reels.md)
- 45 Film and Reel DOP / Cinematographer: [cheat sheet](cheatsheets/45-reel-dop-cinematographer.md) · [full guide](knowledge/45-reel-dop-cinematographer.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 53 Comedy and Timing in Short Reels: [cheat sheet](cheatsheets/53-comedy-timing.md) · [full guide](knowledge/53-comedy-timing.md)
- 55 Audio: Mixing Music, Dialogue and Levels: [cheat sheet](cheatsheets/55-audio-capture-mix.md) · [full guide](knowledge/55-audio-capture-mix.md)
- 58 Exposure, White Balance and Log: [cheat sheet](cheatsheets/58-exposure-white-balance-log.md) · [full guide](knowledge/58-exposure-white-balance-log.md)
- 59 Natural and Outdoor Light: [cheat sheet](cheatsheets/59-natural-outdoor-light.md) · [full guide](knowledge/59-natural-outdoor-light.md)
- 60 Interview and Documentary Craft: [cheat sheet](cheatsheets/60-interview-documentary.md) · [full guide](knowledge/60-interview-documentary.md)
- 63 Brand Voice and Tone: [cheat sheet](cheatsheets/63-brand-voice.md) · [full guide](knowledge/63-brand-voice.md)
- 64 Consent, Releases and Filming Other People: [cheat sheet](cheatsheets/64-consent-releases-filming-others.md) · [full guide](knowledge/64-consent-releases-filming-others.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[video-direction]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | video-direction | task | output (short) | feedback | why | post id (if published)`

## Connected tools (placeholders)
These tools are not required. Before using one, check whether an account is connected in this session (any account the user chooses).
- **HeyGen** (AI avatar and talking-head video): if connected, offer to use it and wait for the user's yes. If not connected, say it is not connected yet, give the user the plan or prompt to use there by hand, and carry on.
- Any AI voice, avatar or clone follows the disclosure and likeness rules in topic 67. Use only the user's own voice or likeness, or one they have written permission for.
