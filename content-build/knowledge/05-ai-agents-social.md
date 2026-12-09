# 5. Building AI Agents for Social Media
R1. Learned from 35 reels (Hindi + English), extended with agent-design best practices.

## The guide: from "what is an agent" to a full AI social media team

### A. What an AI agent actually is
R2. Chatbot: tells you how to do the task. Agent: does it. Coffee-shop example: a chatbot explains how to reorder croissants; an agent checks stock every morning and texts the supplier itself.
R3. Three parts (from someone who installed agents for 400+ businesses):
R4. Instructions: a plain-English text file (a "skill" / system prompt): "Every morning check my calendar, tasks and industry news, send me a summary in Slack."
R5. Access (tools): connectors/MCPs to Gmail, Calendar, Instagram, Drive, Canva, a scheduler, the web.
R6. Trigger: a schedule (8am daily), an event (new comment, new lead) or a chat command.
R7. Add memory (persistent notes about you and your business) and skills (reusable job instructions) and you have an "AI employee".

### B. The standard AI social media team (the architecture every reel shows)
R8. Business brain: a file with your niche, audience, offers, brand voice, banned words, best past posts.
R9. Chief-of-staff / orchestrator: assigns tasks to the other agents.
R10. Researcher: trending topics, audience questions from comments, Reddit/YouTube/X signals.
R11. Competitor analyst: competitors' posts from the last 24h; finds outliers (views vs that creator's average).
R12. Hook generator + script writer: trained on your scripts so it sounds like you; outputs 5 hook options.
R13. Visual/video creator: Canva MCP designs, AI avatar video (HeyGen/Higgsfield) or edits your raw footage.
R14. Editor: captions, cuts, B-roll, SFX.
R15. Approval gate (you): nothing goes public without sign-off.
R16. Publisher: schedules to Instagram, YouTube, LinkedIn, X (Buffer, Metricool, TryPost, Zernio, FavStash).
R17. Community manager: drafts comment and DM replies (auto-reply only for FAQs).
R18. Reporter: weekly numbers: what worked, what to do next. It runs as a loop, not a funnel: results feed the next research cycle.

### C. Ready-made agents and skills (no coding)
R19. Instagram Agent Skill (open source, 13 skills): ig-reel (scripts with 26 hook formulas + hook score), ig-viral (outlier reels in your niche vs each account's normal views), ig-caption, ig-comment, ig-reply, ig-profile, ig-plan (weekly calendar), ig-carousel, ig-story, ig-dm, ig-repurpose, ig-audit, ig-human. These are already installed in your Claude setup.
R20. Simplest version: a Claude Project with 3 files (brand voice, best posts, content pillars) + 3 prompts (research, script, plan). Works on the free plan.
R21. Content repurposing stack: a repurposing skill (blog → IG/LinkedIn/X captions) + Anthropic's marketing plugin + an "avoid AI writing" skill + Canva MCP + a posting connector.
R22. Skill libraries: sites with tens of thousands of free skills (marketing psychology, AI SEO, ad creatives, designers). Upload a skill folder as a zip in Claude → Customize → Skills; use Custom Gems in Gemini.
R23. Agent Reach (open source): lets the agent read Reddit, X, YouTube, Xiaohongshu and more where normal web fetch is blocked.
R24. TryPost (open source): ChatGPT/Claude/Cursor become a social media manager for 9+ platforms: calendar, queues, approvals, analytics, 80+ MCP tools, self-hosted.

### D. No-code agent builders
R25. Lindy: describe the agent in plain English, or pick from hundreds of templates.
R26. Agent-builder sites with templates: sales, marketing, social, website lead-capture agents (paste your URL, answer 3–4 questions).
R27. Voice agents: Omnidim (1000+ languages, regional Indian languages) for customer support, appointment booking and lead qualification (real estate, clinics, restaurants, education).
R28. Prompt-to-automation tools: describe a workflow in English ("email me the top AI news at 9:55pm daily") and it picks the integrations.
R29. Agents that build agents: an n8n/Claude "agent builder" that creates other agents from a chat message.

### E. Developer / power-user route
R30. Claude Code + Agent SDK / Managed Agents: paste an agent-template repo + your API key, type /launch, describe the job (e.g. a daily digest on Telegram at 8am) and it runs on Anthropic's servers (start with ~$5 of API credit).
R31. Hermes Agent (open source): a 24/7 agent with skills, on a VPS (Oracle's free tier) or a home machine.
R32. Free stack: LangChain + LangGraph with Groq or Gemini free APIs.
R33. "Build your own Jarvis/Ultron" in 9 steps: a home (old laptop, Mac mini or cloud server) → agent harness (Hermes, Claude Code) → model (Claude, GPT, Gemini) → teach it about you → persistent memory → skills → tools/connectors → voice (ElevenLabs voice ID + Gemini/Groq API) → triggers and channels (Telegram, WhatsApp).
R34. Learn n8n agents for free: long YouTube courses (e.g. Nick Saraev's) cover building and selling agents.

### F. Selling agents as a service
R35. One creator reports selling a full "runs-your-social-media" agent for ₹25 lakh to a company. The value is replacing a 2–3 person team: trend spotting, brand-voice posts, design/video, scheduling, midnight DM replies, with human approval.
R36. Package: setup fee + monthly retainer (monitoring, prompt updates, reporting). Start with one niche and a demo built on the client's real data.

### G. Expert rules for agents that don't embarrass you
R37. Human-in-the-loop for anything public: posting, replying to customers, DMs to new people.
R38. Give agents least privilege: read-only first; posting rights only to the publisher agent.
R39. Platform rules: Instagram/LinkedIn ban spammy automation (mass comments/DMs/follows). Use official APIs and scheduling partners; keep engagement agents as drafting tools.
R40. Log every action and review weekly; measure the outcome (saves, shares, leads), not the number of posts.
R41. Protect API keys (never paste them into public repos or reels); set spending limits.
R42. Be careful with trading or finance agents shown in reels: real money + autonomous actions = real risk.

### H. Reality check from heavy agent users
R43. A Hermes power user shows a real daily stack: morning news brief, posting carousels and images to Instagram/X, video creation. They also claim to "reverse-engineer" paid AI tools into free APIs. Don't do this: it breaks those services' terms and can get accounts banned or worse.
R44. Sales-team agent skills: free Claude skills with ~11 agents: lead finder, cold email, meeting booking with follow-ups, email/call tracking, negotiation prep and contract drafting. Keep a human on negotiations, pricing and anything you sign.

### I. "Reverse-engineering" paid AI tools: what it means and why it's risky (concept only)
R45. What creators claim: capturing the private requests a paid app (an image/video generator, a chatbot) sends to its servers and replaying them from your own code, so you use the service as a free "API" outside its paid plan.
R46. Why it's a bad idea:
R47. It breaks the service's terms of use (no unauthorized access, no scraping, no circumventing limits or payment). Accounts get banned, often with credits and work lost.
R48. Depending on the country it can count as unauthorized access to a computer system or circumventing technical protections (e.g. India's IT Act, the US Computer Fraud and Abuse Act and DMCA).
R49. It breaks constantly: endpoints, tokens and protections change, so "unlimited" setups stop working without warning.
R50. Security risk: shared "cracked" tools and scripts often steal cookies, API keys or crypto wallets.
R51. Reputation: clients and brands won't trust work built on it.

### J. Legitimate free (or near-free) access to the same AI tools
R52. Free tiers and daily credits: Google AI Studio (free Gemini models and image/video previews), Google Flow (daily free credits), Gemini app, ChatGPT free, Claude free, Meta AI, Microsoft Copilot (free image generation), Perplexity free, Leonardo, Ideogram, Krea and Kling daily credits.
R53. Free API tiers for building: Gemini API free tier, Groq (fast open models), OpenRouter free models, Hugging Face Inference, Cloudflare Workers AI.
R54. Run models on your own PC (your RTX 3050, 4 GB): Ollama or LM Studio for small open chat models (Llama, Qwen, Gemma, Phi); Whisper / faster-whisper for transcription (already installed); Stable Diffusion / Flux-schnell (lighter versions) via ComfyUI or Forge for images, slower but free. Video models (LTX, Wan) need more VRAM, so use Google Colab's free GPU for occasional runs.
R55. Open-source studios: Open Generative AI, OpenMontage, ComfyUI workflows: free software, you bring a free key or your own GPU.
R56. Programs and credits: student plans (e.g. GitHub Student Pack, Google for students), startup credits (Google Cloud, Microsoft for Startups, AWS Activate), creator/partner programs and launch-week promos.
R57. Stretch paid plans: one good subscription used through skills and automation (like this knowledge base) beats five half-used ones; watch for annual discounts and team plans.

## Emotional, visual, logical and critical lens (deepened 2026-12-04)
R58. Emotional: The audience should trust the brand, not the agent. A post that reads like a bot damages trust faster than a slow post.
R59. Visual: Give every agent the same brand file (section B: business brain with niche, voice and banned words) so the outputs look like one brand.
R60. Logical: One agent, one job, and a clear handoff to the next. The guide's three parts of an agent (instructions, access, trigger) in section A are the checklist.
R61. Critical: Decide what stops a wrong post going live: a human approval step before anything public is the minimum.
R62. Source note (removed).
R63. Source note (removed).

## Expert depth (researched 2026-12-05)

### How Anthropic says to build agents (primary, checked 2026-12-05)
R64. Workflows vs agents: workflows follow code paths you define; agents are systems where the model "dynamically" directs its own steps and tool use.
R65. Start simple: many tasks need only one model call with good context. Add complexity only when it clearly helps. Call the model directly before adding a framework, because frameworks can hide the prompts.
R66. Five workflow patterns: prompt chaining (steps in order, with checks between), routing (classify, then send to the right handler), parallelisation (split up, or run several times and vote), orchestrator-workers (one model splits the task and hands out parts), and evaluator-optimiser (one drafts, another critiques, repeat).
R67. When to use an agent: open-ended tasks where you cannot predict the steps. Agents cost more and errors compound, so test them in a sandbox and add guardrails.
R68. Three principles: keep the design simple, make the agent's planning visible, and design and document its tools carefully.

### What that means for a social media "AI team"
R69. Most of section B is a workflow, not an agent: research, then script, then caption, then schedule. Build it as a chain with a human check before anything posts.
R70. Use an evaluator step for captions and scripts: a second prompt checks against your brand rules (topic 50).
R71. Never let an agent post, reply or DM without your approval; Instagram's rules on automation and spam still apply (topic 06).

## Further findings (checked 2026-12-06)
R72. Start with a watcher that only reads and reports (news, inbox, prices) before letting it act. Creator claim.
