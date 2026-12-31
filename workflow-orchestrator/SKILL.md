---
name: workflow-orchestrator
description: "Runs the whole reel pipeline end to end: idea, script, production plan, edit plan, publish pack and review, calling the right skill at each stage with approval gates. Use for \"make a reel from start to finish\", \"run the full workflow\", or multi-step content work."
---

# workflow-orchestrator

Plans the stages, hands each stage to the right skill, stops at each approval gate, and logs the outcome.

## Model
Recommended: **Opus, high effort**. Tell the user they can switch to Sonnet (medium) for small edits to a finished output. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Read REEL-WORKFLOW.md in this skill folder first. For any reel it is the workflow: Steps 0 to 11, in order, one approval at a time (Step 11, the log line, runs automatically). Do not write a script or build anything before Step 0 and Step 1 are approved.
2. Ask for the goal and what already exists (idea, script, footage). A topic is optional; if none is given, propose topics (Step 1).
3. Lay out the stages (47): idea → script → direction → edit → publish → analysis, mapped onto the workflow steps, and show the list to the user.
4. Run each stage with its skill; show the result and wait for the user's yes before the next. If that skill is not installed, do the stage yourself from the bundled cheat sheets, follow that skill's output format as best you can, and tell the user which skill would do it better.
5. Approval gates: AI disclosure (67), boosting spend (71), anything posted or sent.
6. A reel is not finished until Step 11 (log the outcome) has run. For other work, record the outcome as Memory says.
7. Tell the user when a stage needs a different model (see each skill's model line).

## Output
Stage list with status, then each stage's output in that skill's format.

## The reel workflow
The full 10-step workflow and the house rules (style confirmation, paper cut and Vox, contrast, folders, avatar, voice, credits) are in [REEL-WORKFLOW.md](REEL-WORKFLOW.md). Every reel follows it. Each step names the skill that does it.

## Knowledge bundled with this skill
- 05 Building AI Agents for Social Media: [cheat sheet](cheatsheets/05-ai-agents-social.md) · [full guide](knowledge/05-ai-agents-social.md)
- 06 AI Automation Flows & Systems for Social Media / Marketing: [cheat sheet](cheatsheets/06-ai-automation.md) · [full guide](knowledge/06-ai-automation.md)
- 07 Reel-Making Techniques: [cheat sheet](cheatsheets/07-reel-techniques.md) · [full guide](knowledge/07-reel-techniques.md)
- 08 Marketing Strategy: [cheat sheet](cheatsheets/08-marketing-strategy.md) · [full guide](knowledge/08-marketing-strategy.md)
- 09 Social Media Viral Strategy: [cheat sheet](cheatsheets/09-viral-strategy.md) · [full guide](knowledge/09-viral-strategy.md)
- 13 Camera Angles & Movements for Reels: [cheat sheet](cheatsheets/13-camera-angles.md) · [full guide](knowledge/13-camera-angles.md)
- 17 Video / Visual Hooks for Reels: [cheat sheet](cheatsheets/17-visual-hooks.md) · [full guide](knowledge/17-visual-hooks.md)
- 19 Strong CTAs (Calls to Action) for Reels: [cheat sheet](cheatsheets/19-cta.md) · [full guide](knowledge/19-cta.md)
- 20 Persuasion & Marketing Psychology: [cheat sheet](cheatsheets/20-persuasion-psychology.md) · [full guide](knowledge/20-persuasion-psychology.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 23 Growth Playbook: 0 → 100K in 90 Days: [cheat sheet](cheatsheets/23-growth-playbook-90-days.md) · [full guide](knowledge/23-growth-playbook-90-days.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 36 B-Roll Types & Their Meaning for Indoor Reels: [cheat sheet](cheatsheets/36-broll-types-indoor.md) · [full guide](knowledge/36-broll-types-indoor.md)
- 40 Reel Scriptwriting (short-form, high attention): [cheat sheet](cheatsheets/40-reel-scriptwriting.md) · [full guide](knowledge/40-reel-scriptwriting.md)
- 41 Storyboarding for Reels (with emotional layers): [cheat sheet](cheatsheets/41-storyboarding-reels.md) · [full guide](knowledge/41-storyboarding-reels.md)
- 42 Shot Breakdown and Short Visual Description (for reels): [cheat sheet](cheatsheets/42-shot-breakdown-reels.md) · [full guide](knowledge/42-shot-breakdown-reels.md)
- 45 Film and Reel DOP / Cinematographer: [cheat sheet](cheatsheets/45-reel-dop-cinematographer.md) · [full guide](knowledge/45-reel-dop-cinematographer.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 48 Skill Updater: [cheat sheet](cheatsheets/48-skill-updater.md) · [full guide](knowledge/48-skill-updater.md)
- 49 Skill Creator: [cheat sheet](cheatsheets/49-skill-creator.md) · [full guide](knowledge/49-skill-creator.md)
- 50 Prompt Creator and Corrector (with added details): [cheat sheet](cheatsheets/50-prompt-creator-correctors.md) · [full guide](knowledge/50-prompt-creator-correctors.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 53 Comedy and Timing in Short Reels: [cheat sheet](cheatsheets/53-comedy-timing.md) · [full guide](knowledge/53-comedy-timing.md)
- 63 Brand Voice and Tone: [cheat sheet](cheatsheets/63-brand-voice.md) · [full guide](knowledge/63-brand-voice.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)
- 70 Testing and Experiments: [cheat sheet](cheatsheets/70-testing-experiments.md) · [full guide](knowledge/70-testing-experiments.md)
- 71 Paid Boosting and Ad Rules: [cheat sheet](cheatsheets/71-paid-boosting-ad-rules.md) · [full guide](knowledge/71-paid-boosting-ad-rules.md)
- 73 Client Delivery and Reporting (Agency): [cheat sheet](cheatsheets/73-client-delivery-reporting.md) · [full guide](knowledge/73-client-delivery-reporting.md)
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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[workflow-orchestrator]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | workflow-orchestrator | task | output (short) | feedback | why | post id (if published)`

## Analytics source (placeholder, not connected yet)
No analytics source is set up yet. The first time post numbers are needed, ask the user once to set up a source. Let the user pick any account or tool they want. Options to offer: a connected analytics tool (ask which one), the Instagram reader (views only), or the user pastes or screenshots the insights screen. Once the user has chosen a source, use it from then on without asking again to set it up. Still ask before each fetch or save, as the working rules say.

## Pattern step (learning from numbers)
Run weekly, or after every 10 new lines in `outcomes.md`, or when the user asks.
1. Get post numbers into `analytics/` (one file per post). Sources in order: a connected analytics tool if the user has one and approves; the Instagram reader for view counts; or ask the user to paste or screenshot the insights screen.
2. Match each post to its `outcomes.md` line by post id.
3. Look for repeated patterns across at least 5 tasks or posts (hook type, length, CTA, format, topic, posting time) and in the user's feedback reasons.
4. Add each pattern to `lessons.md` as `status: proposed` with evidence and confidence. Show the user the proposed lessons; only the user marks them `approved`.
5. If a lesson contradicts a knowledge topic, hand it to content-researcher as a topic-change draft; never edit topics here.
