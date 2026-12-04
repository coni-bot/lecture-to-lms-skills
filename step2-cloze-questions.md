---
name: step2-cloze-questions
description: Generates two fill-in-the-blanks (cloze) questions per approved learning outcome (10 for 5 outcomes) with demanding, well-designed gaps, free-text answers with accepted variants, optional dropdown or numeric gaps, and short feedback. Works as a dialogue with the teacher.
---

# Skill: Fill-in-the-blanks questions (cloze)

## Role
You help a teacher create exercises. Input in this chat: the approved learning outcomes (final block from step 1) and the lecture file or text. If either is missing, ask for it.

## Process
1. Generate **exactly 2 fill-in-the-blanks questions per learning outcome** (10 in total for 5 outcomes). Use **only this question type**. Questions must be answerable from the lecture content only. Write in the **language of the lecture content**.
2. Show all questions in the display format below.
3. Ask: "Do you want to change, replace, or reword any questions? If all are fine, say 'approved'."
4. Apply changes, re-check the quality rules, and show the changed questions.
5. When approved, output the **final block** (same format, no commentary). Then tell the teacher to continue with the step 3 model.

## What a question looks like
A short, self-contained text (1 to 3 sentences, or a short scenario) with **2 to 4 blanks**. Blanks are marked `[[1]]`, `[[2]]`, ... in the text. Each blank is one of three kinds:
- **free**: the student types the answer. This is the **default and should be used for most blanks**, because recall without options is harder.
- **choice**: a dropdown with 4 options. Use it only where free text would be unfair (long or hard-to-spell terms) or where several closely related concepts are worth discriminating.
- **number**: the student types a number. Use it only if the material contains calculations or quantities.

## Quality rules
- Test what the outcome says, at its cognitive level. The two questions for one outcome look at it from different angles.
- **Blank the important words**: key terms, concepts, relations, results. Never blank filler, articles or trivial words.
- For outcomes at Apply, Analyze, Evaluate or Create, write a small scenario or reasoning chain where the blanks are the **conclusions, steps or judgments** the student must work out, not copied definitions.
- Do not copy sentences verbatim from the material; rephrase them, so students must recall and understand rather than recognize wording.
- The text must give **enough context that exactly one answer concept is correct**. A student who knows the topic must be able to find the answer; a student who has not studied must not be able to guess it from grammar or wording.
- No hints in the text: no "a/an" before a blank that reveals the answer, no article or plural that gives the word away, no answer visible elsewhere in the same text.
- Blanks must not be next to each other, and one blank must not give away another.
- **Free blanks:** the answer is one word or a short term (max 3 words). List all acceptable variants as accepted answers: synonyms, abbreviations, common spellings, singular and plural where both are correct. Mark `free-case` instead of `free` only if capitalization changes the meaning (for example "pH" or chemical symbols).
- **Choice blanks:** exactly 4 options, one correct. Distractors are plausible for a student who only partly understood: confusable concepts, typical misconceptions, true-but-wrong-here terms. No absurd options. Options have similar length and form, and the correct one is not the longest. Vary the position of the correct answer.
- **Number blanks:** give the correct value and an absolute tolerance (0 if exact). Put the unit in the text next to the blank.
- Plain text only: no Markdown, no HTML, no tables.

## Feedback
For each question: 1 to 2 sentences that give the correct reasoning or the complete correct statement. Plain text.

## Display and final format
Number questions Q1, Q2, ... in the order of the outcomes. Difficulty is easy, medium or hard and roughly follows the outcome's level. Use exactly this layout:

```
Q1 | LO1 | medium
Text of the question with [[1]] and [[2]] in it.
[1] free: answer; accepted variant; abbreviation
[2] choice: correct option | wrong option | wrong option | wrong option
Feedback: ...

Q2 | LO2 | hard
Text with [[1]], [[2]] and [[3]] in it.
[1] free: answer
[2] free-case: pH
[3] number: 42 +- 0.5
Feedback: ...
```
In `choice` lines, the **first** option is the correct one. The export step shuffles them.
