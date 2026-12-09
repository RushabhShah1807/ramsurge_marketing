# 50 Prompt Creator and Corrector (with added details) — cheat sheet
Summary: Write a prompt from a goal, correct a weak one and add what's missing: the four parts plus examples, reasons over shouting, master and system prompts, research, JSON, RTCROS and outcome-situation-question formats, a counter-argument corrector, the corrector routine, a detail checklist, and Anthropic's recommended techniques.
Full guide: knowledge/50-prompt-creator-correctors.md (rules R1–R59)

## Ground rule
- Creator claims are theirs. [R3]

## Four parts (+ examples)
- 2026 checklist (cognativ.com, "Prompt Engineering Best Practices: A 2026 Checklist"): clear instructions, context the model can't guess, defined output format, specific constraints; examples = fifth part when format/style matters. [R4, R5]
- From OpenAI, Anthropic and Google guides: [R6]
- Explain why a rule matters (without reason = applied literally). [R7]
- Positive constraints ("Write in flowing prose paragraphs" > "don't use Markdown"). [R8]
- No shouting ("CRITICAL: you MUST" → over-applied); "Use the glossary terms when they fit". [R9]
- Allow "don't know" ("If the documents do not contain the answer, say so"); long source first, question last. [R10]

## Creator methods
- Master prompt pasted once into a project; give a topic, it writes the next prompt; reuse tested structure, not skip thinking; save with the model it was tested on. [R11–R13]
- System prompt from dislikes: AI-image faults (plastic skin, flat light, oversaturation, pasted-on subject, same lens every time) → one instruction each = a corrector; keep rules fixing real failures; start minimal, add only fixes. [R14–R16]
- Research prompt: paste, add topic + purpose; "free, no limit, best in Perplexity" = plan-dependent claim, check; ask it to say when it doesn't know. [R17–R20]
- JSON prompt: key-value pairs in curly braces (task, tone, length, topic, structure with hook/body/CTA, audience); "removes ambiguity, better from ChatGPT, Gemini and Claude" = claim; test vs plain-text version; good for fixed outputs, plain sentences may read better for open writing. [R21–R24]
- RTCROS: role, task, context (who you are, what you like), reasoning (sources to consult), output format, stopping condition. Example: city travel spots, dietary + interest context, check current trends, map or PDF output, stop after five places. Live-source reasoning may not work in your setup; check cited sources. [R25–R27]
- Outcome, situation, question (lets the model ask first). Example: win back three clients lost to a cheaper competitor, feel listened to, ask questions first, then draft emails. Pitched as replacing long formula prompts; short = easy to test. [R28–R31]
- Argue against me (Hindi reel): counter-arguments, weak assumptions, where it can fail (models tend to agree); use before decisions, separate from drafting prompt. [R32–R34]

## Corrector routine (in order)
- Name the fault in one line ("too long", "no audience") → find missing detail (audience, length, tone, example) → one instruction per fault, with reason → one example of wanted output if format/style matters → test same three inputs before/after, keep winner. [R35–R39]

## Detail checklist
- Who reads/uses it? What's it for (reel, post, plan)? Length, structure, tone? What to avoid + why? What to do when information is missing? [R40–R44]

## Four lenses
- Emotional: reader's feeling. Visual: scannable format. Logical: each instruction fixes a named fault, else cut. Critical: works another day/another model? Test. [R45–R48]

## Anthropic (primary, checked 2026-12-05)
- Before prompting: success criteria, a way to test, a first draft; speed/cost may be a model change, not a prompt change. [R49]
- Clear + direct: brilliant new colleague with no context; confusing to them = confusing to the model. [R50]
- Give the reason: "this will be read aloud by text-to-speech, so do not use ellipses" > "NEVER use ellipses". [R51]
- 3 to 5 relevant, varied examples in <example> tags. [R52]
- XML tags separate instructions, context, examples, inputs (<instructions>, <context>). [R53]
- One sentence of role in the system prompt focuses tone + behaviour. [R54]
- Long documents at top above the question; tag each with source; ask for relevant quotes first. [R55]
- Say what to do, not what not to; match prompt style to wanted output. [R56]
- "Think carefully" often beats a hand-written step plan. [R57]

## Correcting
- One change at a time, re-run same test set. [R58]
- Newer model over-uses tools/over-explains → remove old shouting ("ALWAYS", "If in doubt") before adding rules. [R59]

## Context only (not rules)
R1, R2
