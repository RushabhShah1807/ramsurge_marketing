---
name: video-sound
description: "Sound design for reels: sound effects, music choice, trending audio, audio hooks, mic capture and mix levels. Use for \"add SFX\", \"what music\", \"audio sounds bad\", or a sound plan for a script."
---

# video-sound

Plans every sound layer and checks the rights rules for music and trending audio.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Read the script or edit plan.
2. Pick an audio hook for the first second (18).
3. Place SFX cues (12, 37) and music (69), checking rights and business-account limits.
4. Set capture and mix: mic choice, levels, noise (55).
5. Note any AI voice or cloned audio and its disclosure (67, if bundled).

## Output
Sound plan: time | layer (voice/music/SFX) | sound | level | rights note.

## Knowledge bundled with this skill
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 07 Reel-Making Techniques: [cheat sheet](cheatsheets/07-reel-techniques.md) · [full guide](knowledge/07-reel-techniques.md)
- 11 Transitions for Reels: [cheat sheet](cheatsheets/11-transitions.md) · [full guide](knowledge/11-transitions.md)
- 12 Sound Effects (SFX) for Reels: [cheat sheet](cheatsheets/12-sfx.md) · [full guide](knowledge/12-sfx.md)
- 16 Voice Expression & Camera Confidence: [cheat sheet](cheatsheets/16-voice-expression.md) · [full guide](knowledge/16-voice-expression.md)
- 18 Audio Hooks for Reels: [cheat sheet](cheatsheets/18-audio-hooks.md) · [full guide](knowledge/18-audio-hooks.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 25 Trend-Jacking: Spot Trends Early and Ride Them: [cheat sheet](cheatsheets/25-trend-jacking.md) · [full guide](knowledge/25-trend-jacking.md)
- 30 Production Basics & Being on Camera: [cheat sheet](cheatsheets/30-production-gear-on-camera.md) · [full guide](knowledge/30-production-gear-on-camera.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 32 Hindi & Regional Strategy (Hinglish, captions, dubbing, festivals): [cheat sheet](cheatsheets/32-hindi-regional-strategy.md) · [full guide](knowledge/32-hindi-regional-strategy.md)
- 37 Voice, Audio Expression & Sound Effects for Indoor Reels: [cheat sheet](cheatsheets/37-voice-audio-sfx-indoor.md) · [full guide](knowledge/37-voice-audio-sfx-indoor.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 53 Comedy and Timing in Short Reels: [cheat sheet](cheatsheets/53-comedy-timing.md) · [full guide](knowledge/53-comedy-timing.md)
- 55 Audio: Mixing Music, Dialogue and Levels: [cheat sheet](cheatsheets/55-audio-capture-mix.md) · [full guide](knowledge/55-audio-capture-mix.md)
- 60 Interview and Documentary Craft: [cheat sheet](cheatsheets/60-interview-documentary.md) · [full guide](knowledge/60-interview-documentary.md)
- 63 Brand Voice and Tone: [cheat sheet](cheatsheets/63-brand-voice.md) · [full guide](knowledge/63-brand-voice.md)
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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[video-sound]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | video-sound | task | output (short) | feedback | why | post id (if published)`

## Connected tools (placeholders)
These tools are not required. Before using one, check whether an account is connected in this session (any account the user chooses).
- **ElevenLabs** (AI voice, voice cloning and sound effects): if connected, offer to use it and wait for the user's yes. If not connected, say it is not connected yet, give the user the plan or prompt to use there by hand, and carry on.
- Any AI voice, avatar or clone follows the disclosure and likeness rules in topic 67. Use only the user's own voice or likeness, or one they have written permission for.
