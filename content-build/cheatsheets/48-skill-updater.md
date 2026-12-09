# 48 Skill Updater — cheat sheet
Summary: How to keep a Claude skill current: what a skill is, when to update, creating from an SOP, writing-style rule lists, starter skills and install safety, an update checklist, four lenses, Anthropic's skill rules (loading levels, description, name limits, 500 lines) and an update routine.
Full guide: knowledge/48-skill-updater.md (rules R1–R45)

## Ground rule
- Creator claims are theirs. [R3]

## What a skill is
- Folder with SKILL.md; YAML frontmatter between --- markers: name (typed as /name) + description (when Claude loads it); instructions follow as markdown. [R4–R6]
- SKILL.md under 500 lines; long reference → supporting files linked from SKILL.md (Claude Code docs, "Extend Claude with skills", code.claude.com/docs/en/skills). [R7]
- Personal: ~/.claude/skills/<name>/SKILL.md; project: .claude/skills/<name>/. [R8]
- Content stays in context across turns → every line costs tokens; keep the body concise. [R9]

## When to update
- Same correction pasted repeatedly ("don't write like an AI"); description no longer matches (doesn't load); a procedure changed (new tool/step). [R10–R12]

## From an SOP (creator method)
- Upload your SOP to a chat, ask Claude to turn it into a skill file, save; create from an existing process, update from there; "works for any repeatable task" = claim, test on one real case first. [R13–R15]

## Writing-style update (creator example)
- List AI-writing giveaways, paste into instructions, "never use them" → a rule list in the skill, not a one-off prompt; source = public Wikipedia list of AI-writing signs (check it yourself). [R16–R18]

## Starter skills (creator lists)
- Two creators list starters; one gives five for beginners starting with a marketing library of 32 skills. [R19, R20]
- Another sorts 30 Claude plugins on GitHub by job (code, research, large projects, design, writing and video); don't install all 30 ("fills Claude with noise"): one row for your week, then one plugin. [R21, R22]
- Find Skills: searches a skills directory, checks install count + maker, installs what you approve; ~1.4 million skills, almost 4 million installs = unchecked claims. [R23, R24]
- Our advice: read the repo's SKILL.md + scripts before installing (a skill can run code); a finder that installs for you still installs unread code. [R25, R26]

## Update checklist
- Read current SKILL.md + description → description still matches when it should load → one change at a time, keep old version (version control/copy) → test on one real task vs old output → under 500 lines, long reference in a separate file. [R27–R31]

## Four lenses
- Emotional: output sounds like you on a good day; name the reader's feeling. Visual: layout same as last version. Logical: every rule has a reason (else applied too literally). Critical: trusted without checking? If not, add a check step. [R32–R35]

## Anthropic's skill rules (primary, checked 2026-12-05)
- Three levels: name + description always loaded (~100 tokens per skill); SKILL.md body on trigger (suggested under 5,000 tokens); bundled files only when read, scripts run without code entering context. [R36]
- Description = what Claude matches against: what it does + when to use; third person ("Processes Excel files ..."), not "I can help". [R37]
- name ≤ 64 characters, lowercase letters, numbers, hyphens, no "anthropic" or "claude"; description ≤ 1,024 characters, no XML tags. [R38]
- SKILL.md body under 500 lines; detail in files linked one level deep (nested refs may be read only in part). [R39]
- No dated statements in main text; old methods in an "old patterns" section. [R40]

## Update routine
- Use on real tasks, note failures: wrong trigger, missed rule, too much text. [R41]
- Doesn't trigger → fix description; misbehaves → fix body. [R42]
- Make the missed rule more prominent; don't add a second copy. [R43]
- Re-run ≥ three test tasks after each change, with each model you use (Haiku may need more detail than Opus). [R44]
- Audit third-party skills before install/update (run code, call tools); Anthropic: trusted sources only. [R45]

## Context only (not rules)
R1, R2
