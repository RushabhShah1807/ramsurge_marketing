---
name: content-business
description: "Runs the creator or agency business: brand deals, rates, client delivery, digital products, pricing, proposals, contracts, team and selling in DMs. Use for \"how much to charge\", \"brand deal\", \"write a proposal\", \"client contract\", \"sell my product\"."
---

# content-business

Prices, papers and delivers paid work using the business topics. Not legal or tax advice.

## Model
Recommended: **Sonnet, medium effort**. Tell the user to switch to Opus (high) when the task needs a full plan, a new script from scratch or judgment across many topics. Say this to the user before starting work that needs a different model, and wait for them to switch.

## Steps
1. Ask what is being sold, to whom, and the user's costs and hours.
2. Price with the floor-price method (75) or brand-deal rates (29).
3. Draft proposal or contract clauses (75) and delivery plan (73).
4. Check rules and tax notes (31); say to confirm with a lawyer or CA.

## Output
Price with working, proposal or clause list, next step. Ends with "Not legal or tax advice; confirm with a lawyer or CA."

## Knowledge bundled with this skill
- 04 Business, Client & Product Finder: [cheat sheet](cheatsheets/04-client-finder.md) · [full guide](knowledge/04-client-finder.md)
- 05 Building AI Agents for Social Media: [cheat sheet](cheatsheets/05-ai-agents-social.md) · [full guide](knowledge/05-ai-agents-social.md)
- 06 AI Automation Flows & Systems for Social Media / Marketing: [cheat sheet](cheatsheets/06-ai-automation.md) · [full guide](knowledge/06-ai-automation.md)
- 08 Marketing Strategy: [cheat sheet](cheatsheets/08-marketing-strategy.md) · [full guide](knowledge/08-marketing-strategy.md)
- 19 Strong CTAs (Calls to Action) for Reels: [cheat sheet](cheatsheets/19-cta.md) · [full guide](knowledge/19-cta.md)
- 20 Persuasion & Marketing Psychology: [cheat sheet](cheatsheets/20-persuasion-psychology.md) · [full guide](knowledge/20-persuasion-psychology.md)
- 22 Niche, Personal Brand & Profile That Converts: [cheat sheet](cheatsheets/22-niche-brand-profile.md) · [full guide](knowledge/22-niche-brand-profile.md)
- 29 Monetization & Brand Deals: [cheat sheet](cheatsheets/29-monetization-brand-deals.md) · [full guide](knowledge/29-monetization-brand-deals.md)
- 31 Rules, Safety, Legal & Tax for Creators: [cheat sheet](cheatsheets/31-rules-safety-legal-tax.md) · [full guide](knowledge/31-rules-safety-legal-tax.md)
- 33 Team Building & Scaling a Content Business: [cheat sheet](cheatsheets/33-team-scaling.md) · [full guide](knowledge/33-team-scaling.md)
- 47 Reel: All Aspects (script, shots, hooks, cinematography, SEO keywords): [cheat sheet](cheatsheets/47-reel-all-aspects.md) · [full guide](knowledge/47-reel-all-aspects.md)
- 51 Reel Analytics and Retention: [cheat sheet](cheatsheets/51-reel-analytics-retention.md) · [full guide](knowledge/51-reel-analytics-retention.md)
- 64 Consent, Releases and Filming Other People: [cheat sheet](cheatsheets/64-consent-releases-filming-others.md) · [full guide](knowledge/64-consent-releases-filming-others.md)
- 67 AI-Generated Video and Images: Disclosure, Likeness and Ownership: [cheat sheet](cheatsheets/67-ai-generated-media-disclosure-ownership.md) · [full guide](knowledge/67-ai-generated-media-disclosure-ownership.md)
- 69 Music Rights and Trending Audio: [cheat sheet](cheatsheets/69-music-rights-trending-audio.md) · [full guide](knowledge/69-music-rights-trending-audio.md)
- 70 Testing and Experiments: [cheat sheet](cheatsheets/70-testing-experiments.md) · [full guide](knowledge/70-testing-experiments.md)
- 71 Paid Boosting and Ad Rules: [cheat sheet](cheatsheets/71-paid-boosting-ad-rules.md) · [full guide](knowledge/71-paid-boosting-ad-rules.md)
- 72 Account Security and Recovery: [cheat sheet](cheatsheets/72-account-security-recovery.md) · [full guide](knowledge/72-account-security-recovery.md)
- 73 Client Delivery and Reporting (Agency): [cheat sheet](cheatsheets/73-client-delivery-reporting.md) · [full guide](knowledge/73-client-delivery-reporting.md)
- 74 Selling Your Own Products: [cheat sheet](cheatsheets/74-selling-own-products.md) · [full guide](knowledge/74-selling-own-products.md)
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

**Before each task:** read `lessons.md` and use only lines with `status: approved` for `[content-business]` or `[all]`.

**Reels:** logged once per reel, automatically, by workflow-orchestrator at Step 11. Do not log or ask per stage.

**After any other task:** ask the user one short question: approved, changed or rejected, and why. Then show the line and, with the user's OK, append it to `outcomes.md`:
`date | content-business | task | output (short) | feedback | why | post id (if published)`
