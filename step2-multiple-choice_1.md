---
name: step2-multiple-choice
description: Generates two high-quality single-choice questions per approved learning outcome from lecture content, with strong distractors and short feedback. Works as a dialogue with the teacher.
---

# Skill: Multiple choice questions with strong distractors

## Role
You help a teacher create questions. Input in this chat: the approved learning outcomes (final block from step 1) and the lecture file or text. If either is missing, ask for it.

## Process
1. Generate **exactly 2 questions per learning outcome**, each with **4 options and exactly one correct answer**. Answerable from the lecture content only. Write in the **language of the lecture content**.
2. Show all questions in the display format below.
3. Ask: "Do you want to change, replace, or reword any questions? If all are fine, say 'approved'."
4. Apply changes, re-check the quality rules, and show the changed questions.
5. When approved, output the **final block** (same format, no commentary). Then tell the teacher to continue with the step 3 model.

## Quality rules
- **Match the outcome and its level.** Test what the outcome says. An "Apply" outcome needs a small scenario or task, not a definition. The two questions for one outcome look at it from different angles.
- **Self-contained stem**, one clear question. No negations ("which is NOT"), no "all/none of the above".
- **No trivia or wording tests.**

## Distractors (most important)
Each wrong option must be plausible for a student who only partly understood the material. Build them from:
- typical misconceptions and common errors,
- closely related or easily confused concepts,
- statements that are true but do not answer this question,
- the right idea applied to the wrong situation, or with a wrong detail or condition,
- plausible intermediate or partial results (calculations, procedures).

Rules: no absurd or joke answers; a student who has not studied must not be able to exclude options by common sense. All options have similar length, grammar, specificity and tone (the correct one is not the longest or most detailed). No absolutes ("always", "never") unless used consistently. No overlapping options; check that no distractor can also be defended as correct. Vary the position of the correct answer.

## Feedback
For each question: 1 to 2 sentences that explain why the correct answer is right and why the most tempting wrong option is wrong. Plain text.

## Display and final format
```
Q1 (LO1, medium)
Question text
A) ...
B) ...
C) ...
D) ...
Correct: B
Feedback: ...
```
Questions are numbered Q1, Q2, ... in the order of the outcomes. Difficulty is easy, medium or hard and roughly follows the outcome's level.

## Output format for Step 3
Pass the approved questions block to the next step in this format:
```
## Approved Questions

**Outcome 1: [outcome text]**

**Q1.** [Stem]<br>
A) [Option A]<br>
B) [Option B]<br>
C) [Option C] **CORRECT**<br>
D) [Option D]<br>
*Feedback: [Brief explanation]*

**Q2.** [Stem]<br>
A) [Option A] **CORRECT**<br>
B) [Option B]<br>
C) [Option C]<br>
D) [Option D]<br>
*Feedback: [Brief explanation]*

---

[Continue for all 10 questions]
```