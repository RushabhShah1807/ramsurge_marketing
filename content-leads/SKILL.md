---
name: content-leads
description: "Finds and converts clients for a content agency or freelancer: lead lists, personalised outreach, DM and call scripts, follow-ups and pipeline. Use for \"find clients\", \"cold outreach\", \"DM script\", \"discovery call\"."
---

# content-leads

Builds a lead list method, outreach drafts and a follow-up plan; never sends anything.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask for the offer, ideal client and location.
2. Build the lead method (4) and pipeline stages (76).
3. Draft personalised outreach and the discovery call (76).
4. Price and propose (75).
5. Every message is a draft for the user to send.

## Output
Lead criteria, 3 outreach drafts, call agenda, follow-up schedule, pipeline sheet columns.

## Knowledge bundled with this skill
- 03 AI Tools (for creators & marketers): [cheat sheet](cheatsheets/03-ai-tools.md) · [full guide](knowledge/03-ai-tools.md)
- 04 Business, Client & Product Finder: [cheat sheet](cheatsheets/04-client-finder.md) · [full guide](knowledge/04-client-finder.md)
- 05 Building AI Agents for Social Media: [cheat sheet](cheatsheets/05-ai-agents-social.md) · [full guide](knowledge/05-ai-agents-social.md)
- 06 AI Automation Flows & Systems for Social Media / Marketing: [cheat sheet](cheatsheets/06-ai-automation.md) · [full guide](knowledge/06-ai-automation.md)
- 08 Marketing Strategy: [cheat sheet](cheatsheets/08-marketing-strategy.md) · [full guide](knowledge/08-marketing-strategy.md)
- 20 Persuasion & Marketing Psychology: [cheat sheet](cheatsheets/20-persuasion-psychology.md) · [full guide](knowledge/20-persuasion-psychology.md)
- 21 SEO, AEO, GEO, AIO & SXO (Search and AI Visibility): [cheat sheet](cheatsheets/21-search-ai-visibility.md) · [full guide](knowledge/21-search-ai-visibility.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 33 Team Building & Scaling a Content Business: [cheat sheet](cheatsheets/33-team-scaling.md) · [full guide](knowledge/33-team-scaling.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 73 Client Delivery and Reporting (Agency): [cheat sheet](cheatsheets/73-client-delivery-reporting.md) · [full guide](knowledge/73-client-delivery-reporting.md)
- 75 Pricing, Proposals and Contracts (Agency): [cheat sheet](cheatsheets/75-pricing-proposals-contracts.md) · [full guide](knowledge/75-pricing-proposals-contracts.md)
- 76 Selling in DMs and on Calls: [cheat sheet](cheatsheets/76-dm-call-sales.md) · [full guide](knowledge/76-dm-call-sales.md)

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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-leads]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-leads | task | output (short) | feedback | why | post id (if published)`
