# 50. Prompt Creator and Corrector (with added details)
R1. How to write a prompt from a goal, correct a weak prompt, and add the detail it is missing.
R2. Built from 7 Instagram reels (all transcribed) and web sources on prompt engineering.
R3. Creator claims are marked as theirs.

## 1. The four parts of a good prompt
R4. A 2026 prompt-engineering checklist (cognativ.com, "Prompt Engineering Best Practices: A 2026 Checklist", read in full) names four parts of a good prompt: clear instructions, relevant context the model cannot guess, a defined output format, and specific constraints.
R5. Examples are a fifth part when format or style matters.
R6. The same guide adds these points, drawn from the OpenAI, Anthropic and Google guides it summarises:
R7. Explain why a rule matters. A rule without a reason is applied literally; with a reason the model can handle related cases.
R8. Set constraints positively. "Write in flowing prose paragraphs" works better than "don't use Markdown".
R9. Avoid shouting. Forceful wording such as "CRITICAL: you MUST" can make newer models over-apply the rule. "Use the glossary terms when they fit" is safer.
R10. Let the model say it does not know. "If the documents do not contain the answer, say so" stops guessing. Put long source material first and the question last.

## 2. A master prompt (creator method)
R11. A creator describes a master prompt you paste once into a project, then give a topic; the project writes the next prompt for you.
R12. The point is to reuse a tested structure, not to skip the thinking.
R13. Save the master prompt with the model you tested it on.

## 3. A system prompt from what you dislike
R14. A creator starts from the faults you already see in AI images (plastic skin, flat light, oversaturation, a subject pasted on the background, the same lens every time) and turns each fault into an instruction.
R15. This is a good way to build a corrector: each complaint becomes a rule.
R16. Keep the rules that fix a real failure, in line with the checklist's context-engineering advice: start with a minimal prompt, see where it fails, and add only what fixes those failures.

## 4. A research prompt
R17. A creator gives a research prompt: paste it, put in the topic and purpose, and the model does the research.
R18. The creator says it is free with no limit and works best in Perplexity.
R19. That is the creator's claim, and it depends on the plan you use; check your plan before you rely on it.
R20. Ask the model to say when it does not know something (the checklist recommends this).

## 4a. Structured (JSON) prompts (creator method)
R21. A creator writes the prompt as key-value pairs inside curly braces: a task, a tone, a length, a topic, a structure with a hook, body and call to action, and an audience.
R22. The creator says the format removes ambiguity because AI reads patterns, and claims better output from ChatGPT, Gemini and Claude.
R23. Test it on your own task against a plain-text version of the same prompt before you switch.
R24. The structure is useful for fixed outputs; for open writing, plain sentences may read better.

## 4b. RTCROS: a six-part prompt (creator method)
R25. A creator gives six parts: role, task, context (who you are and what you like), reasoning (what sources to consult), output format and a stopping condition.
R26. The creator's example asks for travel spots in a city, with a role, a dietary and interest context, a request to check current trends, a map or PDF output, and a stop after five places.
R27. The reasoning step asks the model to look at live sources; a model may not be able to do that in your setup, so check the sources it cites.

## 4c. Outcome, situation, question (creator method)
R28. A creator says to write each prompt as three parts: the outcome you want, the situation you are in, and a question that lets the model ask what it needs before it drafts.
R29. The example: win back three clients who went to a cheaper competitor, make them feel listened to, ask any questions first, then draft the emails.
R30. The creator presents this as the replacement for long formula prompts.
R31. It is short, so it is easy to test against your current prompt.

## 4d. Ask the model to argue against you (creator method)
R32. A creator (Hindi, transcribed) describes a corrector instruction: when you give the model an idea, it must give counter-arguments, name the weak assumptions, and say where the idea can fail.
R33. The creator's reason is that a model tends to agree with the user.
R34. Use it before a decision, and keep it separate from the drafting prompt so the critique does not leak into the output.

## 5. The corrector routine
R35. Read the weak output and name the fault in one line ("too long", "no audience").
R36. Find the missing detail: audience, length, tone, the example you want.
R37. Add one instruction for each fault, with the reason.
R38. Show one example of the output you want, if format or style matters.
R39. Test on fixed cases: the same three inputs, before and after. Keep the version that wins.

## 6. Add the detail (checklist)
R40. Who will read or use the output?
R41. What is the output for (a reel, a post, a plan)?
R42. What length, structure and tone?
R43. What must the output avoid, and why?
R44. What should the model do when information is missing?

## 7. Emotional, visual, logical and critical lens
R45. Emotional: what should the reader feel when they read the output?
R46. Visual: is the output's format clear enough to scan?
R47. Logical: does each instruction fix a named fault? If not, cut it.
R48. Critical: would the same prompt give a good result on a different day or a different model? Test it.

## Expert depth (researched 2026-12-05)

### Anthropic's own order of work (primary, checked 2026-12-05)
R49. Before prompt engineering, have three things: clear success criteria, a way to test against them, and a first draft prompt. Some problems (speed, cost) are better solved by changing the model than the prompt.

### Techniques Anthropic recommends
R50. Be clear and direct: treat the model as a brilliant new colleague with no context. Anthropic's test: if a colleague with little context would be confused by the prompt, the model will be too.
R51. Give the reason: "this will be read aloud by text-to-speech, so do not use ellipses" works better than "NEVER use ellipses", because the model can generalise from the why.
R52. Examples: 3 to 5 examples that are relevant, varied and wrapped in <example> tags.
R53. XML tags: separate instructions, context, examples and inputs, for example <instructions> and <context>.
R54. Role: even one sentence of role in the system prompt focuses tone and behaviour.
R55. Long documents: put them at the top, above the question; with several documents, tag each with its source, and ask for relevant quotes first.
R56. Format: say what to do rather than what not to do, and match the prompt's own style to the output you want.
R57. Thinking: a general instruction to think carefully often beats a hand-written step plan.

### Correcting a prompt
R58. Change one thing at a time and re-run the same test set, so you know which change helped.
R59. When a newer model over-uses a tool or over-explains, remove old shouting ("ALWAYS", "If in doubt") before adding more rules.
