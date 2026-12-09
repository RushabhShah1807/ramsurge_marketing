# 49 Skill Creator — cheat sheet
Summary: How to build a new Claude skill: three routes (copy, describe, run-then-save), building from a chat or past sessions, formatting skills, a project folder setup, the minimum SKILL.md, a publish checklist, four lenses, Anthropic's build method (evaluations first, Claude A and B, concise, freedom vs risk) and where skills live.
Full guide: knowledge/49-skill-creator.md (rules R1–R43)
Keeps the minimum-skill template in full.

## Ground rule
- Creator claims are theirs. [R3]

## Three routes
- Copy someone's skill (GitHub, free guide; useful but your business differs); describe it and let AI build (still guessing how you work); run the real workflow with Claude, correct as it goes, then save as a skill (preferred; use when it must match how you work). [R4–R6]

## From a chat
- Paste the finished chat, ask for a skill file with name + clear description, upload/save; the chat holds steps + corrections (best source); check the description says when to load. [R7–R9]

## Formatting skill
- Pull-request formatting example: name + description, then the format; same for captions, script layouts. Our rule: corrected the same output three times → write a skill. [R10–R12]

## Project folder setup (creator method)
- AI animated reels with Claude Code; setup applies to any skill project. [R13]
- Claude Code desktop app (not browser) → one folder for skill files + every output → new chat in that folder → Claude checks setup, installs missing tools → one-line job, correct in plain words like briefing an editor; ends with Claude checking its own motion. Gated 221-file system not used. [R14–R16]

## From past sessions (creator claim, unchecked)
- Claude reads saved sessions in ~/.claude/projects ("Read all of my past sessions and tell me what I keep repeating"; example lists three things); review proposals (sessions may hold wrong/outdated facts). [R17–R20]

## Minimum skill [R21]
```
---
name: my-skill
description: What this skill does and when Claude should use it.
---

# My skill

Steps and rules in plain language.
```
- Save as ~/.claude/skills/my-skill/SKILL.md; type /my-skill or Claude loads it when the description matches (Claude Code docs, "Extend Claude with skills"); disable-model-invocation: true stops auto-loading. [R22–R24]

## Publish checklist
- One job, named for it; description says when to use, plain words; steps + rules each with a reason; tested on one real case; no secrets (keys, passwords). [R25–R29]

## Four lenses
- Emotional: user feels relief, confidence or caution? Visual: fixed, scannable layout. Logical: step order = real work order. Critical: a stranger understands from the description alone. [R30–R33]

## Anthropic's method (primary, checked 2026-12-05)
- Evaluations first: three representative tasks without the skill, note failures, build only to close gaps, measure vs baseline. [R34]
- Claude A works out the task + writes the skill; Claude B tests in a fresh session; bring failures back. [R35]
- Concise: only what Claude wouldn't know (your rules, names, formats). [R36]
- Freedom vs risk: guidance where many approaches work; template where a pattern is preferred; exact script where one mistake breaks things. [R37]
- Clear name: gerund (processing-pdfs); not helper/utils. [R38]
- One default + an exception, not five tools for one job. [R39]
- Scripts: handle errors in-script, explain every constant, say run vs read, forward slashes in paths. [R40]
- Long workflows: copyable tick checklist + validate-fix-repeat loop. [R41]

## Where skills live
- Claude Code: ~/.claude/skills/ (personal), .claude/skills/ (project); claude.ai: zip upload in settings; API: Skills API. No sync across surfaces; upload to each. [R42, R43]

## Context only (not rules)
R1, R2
