# 49. Skill Creator
R1. How to build a new Claude skill from scratch, from a chat, or from your own history.
R2. Built from 5 Instagram reels (all transcribed) and the Claude Code skills documentation.
R3. Creator claims are marked as theirs.

## 1. Three ways to build a skill
R4. A creator describes three routes: copy someone else's skill (from GitHub or a free guide; useful, but everyone's business looks different), describe what you want and let AI build it (the creator says this is still guessing how you actually work), or run the real workflow with Claude first, correct it as it goes, then ask Claude to save that process as a skill.
R5. The third route is the creator's preferred one.
R6. Use it when the skill must match how you actually work.

## 2. Build from a chat
R7. A reel shows turning a finished conversation into a skill: paste the chat, ask Claude to generate a skill file with a name and a clear description, then upload it or save it.
R8. The conversation holds the steps and the corrections, so it is the best source.
R9. Check that the description says when the skill should load.

## 3. Build a formatting skill
R10. A reel builds a skill for pull-request formatting: name and description at the top, then the format.
R11. The same pattern works for any output you keep rewriting, such as captions or script layouts.
R12. Our rule of thumb, not from the docs: if you have corrected the same output three times, write a skill instead of repeating the prompt.

## 3a. Set up a folder for the skill files (creator method)
R13. A creator builds AI animated reels with Claude Code, and the setup applies to any skill project.
R14. The steps: use the Claude Code desktop app, not the browser; make one folder for the project, which the creator uses for both the skill files and every finished output; start a new chat in that folder; let Claude check the setup and install the tools it lacks; then describe the job in one line and correct the result in plain words, the way you would brief an editor.
R15. The creator says the workflow ends with Claude checking its own motion before you see it.
R16. The reel also offers a personal system of 221 files behind a comment; we did not use it.

## 4. Build from past conversations (creator claim)
R17. A creator shows Claude reading your saved past sessions.
R18. The reel shows the session files in ~/.claude/projects and a prompt such as "Read all of my past sessions and tell me what I keep repeating"; the example answer lists three repeated things.
R19. Review what it proposes before you accept it: past sessions can hold wrong or outdated facts.
R20. We did not check how the feature works.

## 5. The minimum skill
R21. (template)
```
---
name: my-skill
description: What this skill does and when Claude should use it.
---

# My skill

Steps and rules in plain language.
```
R22. Save it as ~/.claude/skills/my-skill/SKILL.md.
R23. The docs say you can then type /my-skill to run it, and Claude can load it on its own when the description matches the task (Claude Code docs, "Extend Claude with skills").
R24. To stop Claude loading it on its own, add disable-model-invocation: true to the frontmatter.

## 6. Checklist before you publish a skill
R25. One job per skill, named for that job.
R26. A description that says when to use it, in plain words.
R27. Steps and rules, each with a reason.
R28. Tested on one real case; the output matches what you wanted.
R29. No secrets in the file (keys, passwords).

## 7. Emotional, visual, logical and critical lens
R30. Emotional: what should the person who uses the skill feel when the output arrives: relief, confidence, or caution?
R31. Visual: is the output layout fixed and easy to scan?
R32. Logical: does the order of steps match the real order of the work?
R33. Critical: would a stranger understand the skill from the description alone?

## Expert depth (researched 2026-12-05)

### Build it the way Anthropic recommends (primary, checked 2026-12-05)
R34. Evaluations first: run Claude on three representative tasks without the skill, write down what goes wrong, and build the skill only to close those gaps. Measure against that baseline.
R35. Claude A and Claude B: work out the task with one Claude, ask it to turn what you had to explain into a skill, then test that skill in a fresh session and bring failures back.
R36. Be concise: assume Claude already knows general facts; include only what it would not know (your rules, names, formats).
R37. Match freedom to risk: plain guidance where many approaches work, a template where a pattern is preferred, an exact script where one mistake breaks things.
R38. Name it clearly: a gerund such as processing-pdfs is suggested; avoid vague names like helper or utils.
R39. Give one default: do not list five tools for the same job; give one and an exception.
R40. Scripts: handle errors in the script, explain every constant, say whether Claude should run the script or read it, and use forward slashes in paths.
R41. Long workflows: give a checklist Claude can copy and tick, with a validate-fix-repeat loop for anything that must be right.

### Where skills live
R42. Claude Code: ~/.claude/skills/ (personal) or .claude/skills/ (project). claude.ai: upload a zip in settings. API: upload through the Skills API.
R43. Skills do not sync across these surfaces; upload to each one you use.
