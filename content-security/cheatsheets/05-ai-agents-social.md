# 05 Building AI Agents for Social Media — cheat sheet
Summary: What an agent is, the standard AI social-media team, ready-made and no-code agents, the developer route, selling agents, safety rules, why "reverse-engineering" paid tools is risky, and legitimate free access.
Full guide: knowledge/05-ai-agents-social.md (rules R1–R72)

## What an agent is
- Chatbot tells how; agent does it (coffee shop: explains croissant reorder vs checks stock each morning, texts supplier). [R2]
- 3 parts (installer of 400+ businesses): instructions (plain-English file/skill: "every morning check calendar, tasks, news, summary in Slack"); access (connectors/MCPs: Gmail, Calendar, Instagram, Drive, Canva, scheduler, web); trigger (schedule 8am daily, event e.g. new comment/lead, chat command). Checklist for any agent. [R3–R6, R60]
- + memory (persistent notes) + skills (reusable jobs) = "AI employee". [R7]

## Standard AI social team (a loop, not a funnel)
- Business brain file: niche, audience, offers, voice, banned words, best posts; same file for every agent so output looks like one brand. [R8, R59]
- Orchestrator/chief of staff assigns tasks. [R9]
- Researcher: trends, audience questions from comments, Reddit/YouTube/X signals. [R10]
- Competitor analyst: last 24h posts, outliers vs that creator's average. [R11]
- Hook + script writer trained on your scripts; 5 hook options. [R12]
- Visual/video: Canva MCP, AI avatar (HeyGen/Higgsfield) or edits raw footage. Editor: captions, cuts, B-roll, SFX. [R13, R14]
- Approval gate (you): nothing public without sign-off. [R15]
- Publisher → Instagram, YouTube, LinkedIn, X (Buffer, Metricool, TryPost, Zernio, FavStash). [R16]
- Community manager drafts comment/DM replies (auto-reply FAQs only). [R17]
- Reporter: weekly numbers, what worked, next; results feed next research. [R18]
- One agent, one job, clear handoff. [R60]

## Ready-made (no code)
- Instagram Agent Skill (open source, 13 skills, already installed): ig-reel (26 hook formulas + hook score), ig-viral (outliers vs each account's normal views), ig-caption, ig-comment, ig-reply, ig-profile, ig-plan (weekly), ig-carousel, ig-story, ig-dm, ig-repurpose, ig-audit, ig-human. [R19]
- Simplest: Claude Project with 3 files (voice, best posts, pillars) + 3 prompts (research, script, plan); free plan works. [R20]
- Repurposing stack: repurposing skill (blog → IG/LinkedIn/X) + Anthropic marketing plugin + "avoid AI writing" skill + Canva MCP + posting connector. [R21]
- Skill libraries (tens of thousands free: psychology, AI SEO, ad creatives, design): zip upload in Claude → Customize → Skills; Custom Gems in Gemini. [R22]
- Agent Reach (open source): reads Reddit, X, YouTube, Xiaohongshu where fetch is blocked. [R23]
- TryPost (open source, self-hosted): ChatGPT/Claude/Cursor as social manager for 9+ platforms; calendar, queues, approvals, analytics, 80+ MCP tools. [R24]

## No-code builders
- Lindy (plain English or hundreds of templates); template sites (sales, marketing, social, lead-capture: paste URL, answer 3–4 questions). [R25, R26]
- Voice: Omnidim (1000+ languages incl. regional Indian) for support, booking, lead qualifying (real estate, clinics, restaurants, education). [R27]
- Prompt-to-automation ("email me top AI news at 9:55pm daily"); agents that build agents (n8n/Claude agent builder). [R28, R29]

## Developer route
- Claude Code + Agent SDK / Managed Agents: agent-template repo + API key, /launch, describe job (e.g. 8am Telegram digest); runs on Anthropic servers (~$5 API credit to start). [R30]
- Hermes Agent (open source, 24/7) on a VPS (Oracle free tier) or home machine. Free stack: LangChain + LangGraph + Groq/Gemini free APIs. [R31, R32]
- "Jarvis" in 9 steps: home (old laptop, Mac mini, cloud) → harness (Hermes, Claude Code) → model (Claude, GPT, Gemini) → teach about you → memory → skills → tools → voice (ElevenLabs voice ID + Gemini/Groq API) → triggers/channels (Telegram, WhatsApp). [R33]
- Free n8n agent courses on YouTube (e.g. Nick Saraev). [R34]

## Selling agents
- Creator reports ₹25 lakh for a "runs-your-social" agent replacing a 2–3 person team (trends, posts, design/video, scheduling, midnight DMs) with human approval. [R35]
- Package: setup fee + monthly retainer (monitoring, prompt updates, reporting); one niche; demo on client's real data. [R36]

## Safety rules
- Human-in-the-loop for anything public: posts, customer replies, DMs to new people; never post/reply/DM without approval (topic 06). [R37, R61, R71]
- Least privilege: read-only first; only publisher can post. Start with a watcher that only reads/reports before acting (creator claim). [R38, R72]
- IG/LinkedIn ban spammy automation (mass comments/DMs/follows): official APIs + scheduling partners; engagement agents only draft (topic 06). [R39, R71]
- Log every action, review weekly; measure saves, shares, leads, not post count. [R40]
- Protect API keys (never in public repos or reels); set spend limits. [R41]
- Trading/finance agents: real money + autonomy = real risk. [R42]
- Bot-sounding posts damage trust faster than slow posts; audience trusts the brand, not the agent. [R58]
- Sales-agent skills (~11 agents: lead finder, cold email, booking + follow-ups, tracking, negotiation prep, contracts): human on negotiation, pricing, anything signed. [R44]

## "Reverse-engineering" paid tools: don't
- Claim: capture a paid app's private requests and replay them as free "APIs" (Hermes power user also shows morning brief, IG/X posting, video). [R43, R45]
- Breaks terms (no unauthorized access, scraping, bypassing limits/payment) → bans, lost credits/work; may be unauthorized access or circumvention (India's IT Act, US Computer Fraud and Abuse Act, DMCA); breaks constantly; "cracked" tools steal cookies, API keys, crypto wallets; clients won't trust it. [R46–R51]

## Legitimate free access
- Free tiers/credits: Google AI Studio, Google Flow, Gemini, ChatGPT, Claude, Meta AI, Microsoft Copilot (free images), Perplexity, Leonardo, Ideogram, Krea, Kling. [R52]
- Free APIs: Gemini, Groq, OpenRouter, Hugging Face Inference, Cloudflare Workers AI. [R53]
- Local PC on RTX 3050, 4 GB: Ollama/LM Studio (Llama, Qwen, Gemma, Phi); Whisper/faster-whisper (installed); Stable Diffusion / Flux-schnell via ComfyUI or Forge (slow, free); video (LTX, Wan) needs more VRAM → Google Colab free GPU. [R54]
- Open studios: Open Generative AI, OpenMontage, ComfyUI (bring free key or own GPU). [R55]
- Credits: student (GitHub Student Pack, Google for students), startup (Google Cloud, Microsoft for Startups, AWS Activate), partner programs, launch promos. [R56]
- One well-used subscription via skills/automation beats five half-used; watch annual/team discounts. [R57]

## Anthropic's agent guidance (primary)
- Workflows = code paths you define; agents = model "dynamically" directs its own steps/tools. [R64]
- Start simple: often one call with good context; add complexity only when it helps; call the model directly before a framework (frameworks hide prompts). [R65]
- 5 patterns: prompt chaining (steps + checks), routing, parallelisation (split or vote), orchestrator-workers, evaluator-optimiser (draft, critique, repeat). [R66]
- Agents for open-ended, unpredictable tasks; cost more, errors compound → sandbox + guardrails. [R67]
- Principles: simple design, visible planning, well-documented tools. [R68]
- Most of the social team is a workflow chain (research → script → caption → schedule) with a human check before posting. [R69]
- Evaluator step: second prompt checks captions/scripts against brand rules (topic 50). [R70]

## Context only (not rules)
R1, R62, R63
