# 48. Skill Updater
R1. How to keep a Claude skill current: find the skills you have, check them against the work they do, and update the file.
R2. Built from 6 Instagram reels (all transcribed) and the Claude Code skills documentation.
R3. Creator claims are marked as theirs.

## 1. What a skill is (the facts)
R4. A skill is a folder with a SKILL.md file.
R5. The file starts with YAML frontmatter between --- markers: name (the command you type, as /name) and description (tells Claude when to load the skill).
R6. The instructions follow as markdown.
R7. Keep SKILL.md under 500 lines and move long reference material into supporting files that SKILL.md links to (Claude Code docs, "Extend Claude with skills", code.claude.com/docs/en/skills).
R8. A personal skill lives in ~/.claude/skills/<name>/SKILL.md; a project skill in .claude/skills/<name>/.
R9. The docs also say a skill's content stays in context across turns, so every line costs tokens: keep the body concise.

## 2. When to update
R10. You keep pasting the same correction into chat (for example "don't write like an AI").
R11. The description no longer matches what the skill does, so Claude does not load it.
R12. A procedure in the file has changed (a new tool, a new step).

## 3. Updating from an SOP (creator method)
R13. A creator says: take your standard operating procedure for a task, upload it to a chat, and ask Claude to turn it into a skill file, then save it.
R14. Use this to create a skill from a process you already follow, then update it from there.
R15. The creator's claim is that this works for any repeatable task; test the output on one real case before you rely on it.

## 4. A writing-style update (creator example)
R16. A creator asks Claude to humanise text: list the patterns that give away AI writing, paste them into the instructions, and tell Claude never to use them.
R17. Turn that into a rule list in the skill, not a one-off prompt.
R18. The creator names a public list of AI-writing signs on Wikipedia as the source; check it yourself before you copy the list.

## 5. Starter skills (creator list)
R19. Two creators list skills to start with.
R20. One lists five for beginners, starting with a marketing library of 32 skills.
R21. A second sorts 30 Claude plugins on GitHub by the job they do: code, research, large projects, design, and writing and video.
R22. The creator says not to install all 30, because that "fills Claude with noise"; pick one row that matches your week, then one plugin from it.
R23. A third recommends a skill called Find Skills, which searches a skills directory for a task, checks how many people installed each skill and who made it, and installs the one you approve.
R24. The creator's figures (about 1.4 million skills and almost 4 million installs) are the creator's claims; we did not check them.
R25. Our advice, not the creators': open the repo and read the skill's SKILL.md and any scripts before you install, because a skill can run code on your computer.
R26. A finder skill that installs for you is still installing code you have not read.

## 6. Checklist for an update
R27. Read the current SKILL.md and its description.
R28. Check the description still matches when the skill should load.
R29. Change one thing at a time, and keep the old version (version control or a copy).
R30. Test on one real task and compare with the old output.
R31. Keep the file under 500 lines; move long reference text into a separate file.

## 7. Emotional, visual, logical and critical lens
R32. Emotional: does the skill's output sound like you on a bad day, or on a good one? Name the feeling you want the reader to have.
R33. Visual: is the output layout the same as the last version?
R34. Logical: does each rule in the file have a reason? A rule without a reason is a rule Claude will apply too literally.
R35. Critical: would a reader trust the output without you checking it? If not, add a check step.

## Expert depth (researched 2026-12-05)

### Anthropic's rules for a skill (primary, checked 2026-12-05)
R36. A skill has three levels. The name and description are always loaded (about 100 tokens per skill). The SKILL.md body loads when the skill is triggered (Anthropic suggests under 5,000 tokens). Bundled files load only when read, and scripts run without their code entering context.
R37. The description is what Claude matches a request against, so it must say what the skill does and when to use it. Write it in the third person ("Processes Excel files ..."), not "I can help".
R38. name: up to 64 characters, lowercase letters, numbers and hyphens, and it may not contain "anthropic" or "claude". description: up to 1,024 characters, no XML tags.
R39. Keep the SKILL.md body under 500 lines; move detail into files linked one level deep from SKILL.md, because nested references may be read only in part.
R40. Avoid dated statements in the main text. Put old methods in an "old patterns" section.

### An update routine based on that guidance
R41. Use the skill on real tasks and note where it fails: wrong trigger, missed rule, or too much text.
R42. If it does not trigger, fix the description first; if it triggers but misbehaves, fix the body.
R43. Make the rule that was missed more prominent rather than adding a second copy of it.
R44. Re-run at least three test tasks after each change, and test with each model you use (Haiku may need more detail than Opus).
R45. Audit any third-party skill before installing or updating it: a skill can run code and call tools, and Anthropic advises using skills only from trusted sources.
