# 06 AI Automation Flows & Systems — cheat sheet
Summary: Automation vs agent, the tools (n8n, Make, Zapier, posting layers), templates, 12 marketing automation blueprints, selling automations, a reliability checklist, why browser bots get banned, and Instagram's official publishing limits.
Full guide: knowledge/06-ai-automation.md (rules R1–R82)

## Automation vs agent
- Automation = fixed steps on schedule/event ("every Sunday, scrape competitors → summarize → email me"); reliable, cheap (n8n, Make, Zapier). Agent = decides own steps; flexible, less predictable. [R2, R3]
- Best: automation skeleton + AI steps inside (write, classify, summarize) + human approval before anything public. Each trigger → one outcome. [R4, R71, R72]
- If you can draw the steps → workflow (n8n, Make, Zapier, script); agent only where steps can't be known (topic 05). [R78]

## Tools
- n8n: open source, free self-host or cloud; nodes: triggers (Schedule, Webhook, Form, Google Sheets row), AI (OpenAI/Claude/Gemini, AI Agent node), apps (Instagram via Meta Graph API, YouTube, LinkedIn, Gmail, WhatsApp, Airtable), HTTP Request (any API, e.g. Apify). [R5]
- Make / Zapier: easier, paid at scale. [R6]
- Posting: Blotato (from Sheets/Airtable/webhooks), Postiz (open source, agent CLI Claude Code can drive), Buffer, Metricool. [R7]
- Builders: Emergent / Lovable / Claude → custom CRM, lead tracker, dashboard. Voice/chat: Vapi (English), Ringg (Hindi), WhatsApp Business API bots, Relevance AI. [R8, R9]

## Never start blank
- Templates: n8nworkflows.xyz (10,000+), n8n official (~4,000+), GitHub repos (4,000+ workflows, 15 categories, 365 integrations), voice-bot collections; import JSON → credentials → run; node notes list needed keys. [R10, R13]
- Screenshot of a workflow → Claude → n8n JSON. Or n8n AI builder / chat extension with Gemini key. [R11, R12]

## 12 blueprints
- Competitor research: 3 channels → top posts (Apify/YouTube API) → AI extracts power words, hooks, thumbnails → hooks/scripts blended with your best (claimed to replace a $2,000/month team). [R14]
- Weekly roundup (Sunday): news + Reddit + events → post ideas, not links (Codex weekly workflow). [R15]
- Ads Library analyzer: Meta Ads Library link → Apify → hooks, offers, scripts, patterns → ideas. [R16]
- Post generator + publisher: sheet topic → platform copy → AI image (GPT Image/Nano Banana) → approval → IG, FB, LinkedIn, X (150K+ LinkedIn impressions claim). [R17]
- Daily image pipeline: scheduled prompt (Codex/Claude) from reference style → Drive folder → scheduler posts at fixed time. [R18]
- Faceless YouTube Shorts: script → ElevenLabs → video (Runway/Veo/Kling) → YouTube node; needs quality check + human approval. [R19]
- IG manager + dashboard (sold ₹60–70K): Meta Graph API daily posting + analytics → best content → next month's strategy. [R20]
- Lead capture → instant reply: 11pm ad form/WhatsApp → reply in seconds in their language → best salesperson's 3 qualifying questions → calendar → book; first reply wins. [R21]
- AI receptionist (voice): slots, prices, bookings (barbershop; clinics, salons, real estate). [R22]
- Mini CRM: founder spending ₹5L/month on ads lost half the leads between Excel and WhatsApp; stages + follow-up reminders. [R23]
- Freelancer back-office (5 agents): leads + outreach → proposal (scope, pricing, timeline) → invoice follow-up → onboarding → reporting. [R24]
- Social listening: /lead-finder in Claude finds people describing your problem, drafts outreach in their words. [R25]

## AI-first content ops
- 2M-follower AI page in 18 months "without shooting": team + avatar + volume + contrarian bets; secret = topic research + editing quality. [R26]
- Non-robotic scripts: prompt asks you 20–25 questions (niche, audience, tone, stories, beliefs) first. [R27]
- AI ads: Claude skills turn a brief into Seedance/Veo prompts (camera, lighting, gestures, consistency) via Higgsfield. [R28]

## Selling automations
- $1,000+ per workflow; social/CRM automations ₹60K+ to Indian agencies. [R29]
- Sell outcomes ("No lead goes unanswered", "Monthly content strategy on autopilot"); setup fee + monthly maintenance (APIs change, tokens expire). [R30, R31]

## Reliability checklist
- Start at the costliest bottleneck (usually lead follow-up), not the coolest demo. [R32]
- Error handling: retry nodes, failure alerts (Slack/Telegram/email); log every run. [R33, R80]
- Human approval before publishing/messaging customers. [R34, R79]
- Official APIs (Meta Graph API, YouTube Data API), respect rate limits; scraping can break terms. [R35]
- Secrets in n8n credentials store / tool secret store, never in node/workflow text; rotate leaked keys. [R36, R80]
- Log cost per run (AI + video credits). [R37]
- WhatsApp: official Business API + opt-in; promotional = templates. [R38]

## Warnings and a model to copy
- "Illegal" browser bot (Antigravity/Gemini driving Instagram, Facebook, LinkedIn: auto-comments, DMs, requests, posting): no APIs, short-term numbers, breaks terms, gets accounts restricted. [R39]
- Claude-made faceless YouTube: 21K subscribers, ~$12K in 28 days; 3 rules: data-picked topics, Claude script → animation, every scene checked before render (quality gate most skip). [R40]

## How browser automation works (learning)
- Agent drives a real browser like a person instead of the API; loop observe → think → act → check (screenshot / accessibility tree / HTML). [R41, R42]
- Pieces: driver (Playwright, Puppeteer, Selenium on Chrome/Edge: open URL, click, type, scroll, wait); agentic browsers (Google Antigravity, Claude in Chrome, OpenAI agent mode, Browser Use: plain-English goals, no selectors); model brain (Gemini, Claude, GPT); logged-in cookies (platform sees "you"); scheduler + memory (who was contacted). [R44–R48]
- Reel's version: scan feed → comment → DMs → accept requests → post AI images → log leads, no API key. [R49]
- Caught by: behaviour (many actions/hour, same timing, templated comments, DMs to strangers); technical (automation flags, odd navigation, headless fingerprints, server/VPN IPs); reports + spam classifiers. Results: action blocks, "we restrict certain activity", reach suppression, locks, bans; LinkedIn bans third-party automation/scraping tools. [R51–R54]
- Legit uses: test own site/app (Playwright QA); read/organize own data at human pace; repetitive internal forms; assisted mode (agent drafts + opens page, you send). [R56–R59]
- Legit equivalents: posting via Meta Graph API, LinkedIn API via partners (Buffer, Metricool, Postiz, Blotato); replies/DMs via ManyChat/Meta partners (only people who interacted first); leads via Meta lead forms, WhatsApp Business API opt-in, CRM; engagement = AI drafts, human sends. [R61–R64]
- Experimenting: separate throwaway test account, practice site, low volume, never bulk-message strangers. [R65]

## Caution
- Agent/sales-automation reels' big claims = demos; check source and access requested. Agent cold outreach follows consent/platform rules (topic 31). Ad tools get account access: limit it, track results yourself. [R66–R68]
- Watchers = scheduled AI tasks that check and report (creator claim; check tools/prices). [R81]
- Open-source ad/pixel/SEO/funnel decoder for Claude Code: tool pitch; check repo, licence, terms before client use. [R82]

## Four lenses
- Emotional: automation drafts; human sends anything read as personal. Visual: keep automated content on brand template. [R69, R70]

## Instagram publishing limits (Meta, primary)
- 100 API-published posts per moving 24-hour period (carousel = 1); reference page example shows 50; was 25 at launch January 2021 → check content_publishing_limit endpoint. [R75]
- Media containers expire after 24 hours; max 400 containers per rolling 24 hours. [R76]
- Schedule via official API or tools on it; bots liking/following/commenting/DMing break Instagram's terms. [R77]

## Context only (not rules)
R1, R43, R50, R55, R60, R73, R74
