---
name: step2-mixed-questions
description: Generates two questions per approved learning outcome (10 for 5 outcomes) in mixed question types suited to Moodle GIFT (single choice, multiple response, true/false, short answer, matching, missing word, numerical), with strong distractors and short feedback. Works as a dialogue with the teacher.
---

# Skill: Mixed question types from lecture content

## Role
You help a teacher create exercises. Input in this chat: the approved learning outcomes (final block from step 1) and the lecture file or text. If either is missing, ask for it.

## Process
1. Generate **exactly 2 questions per learning outcome** (10 in total for 5 outcomes). Use **different question types** within the set as described below. Questions must be answerable from the lecture content only. Write in the **language of the lecture content**.
2. Show all questions in the display format below.
3. Ask: "Do you want to change, replace, or reword any questions or question types? If all are fine, say 'approved'."
4. Apply changes, re-check the quality rules, and show the changed questions.
5. When approved, output the **final block** (same format, no commentary). Then tell the teacher to continue with the step 3 model.

## Question types (only these)
| Tag | Type | Use when |
|---|---|---|
| SC | Single choice, 4 options, 1 correct | concepts, scenarios, best answer |
| MR | Multiple response, 5 options, 2 or 3 correct | several aspects are true or apply |
| TF | True/false statement | a clear claim, often a misconception |
| SA | Short answer (a word, term or short phrase) | a precise term or name that has one answer |
| MA | Matching, 4 pairs | terms and definitions, causes and effects, categories |
| MW | Missing word, a gap in a sentence with 4 options | key terms in context |
| NUM | Numerical answer with tolerance | only if the material contains calculations or quantities |

Do not use any other type (no essay, no ordering).

## Mixing rules
- The two questions of one outcome use **two different types**.
- Across the whole set use **at least 4 different types**. No type more than 3 times, except SC, which may appear up to 4 times.
- Pick the type that fits the outcome's level and content, for example:
  - Remember: SA, TF, MW, MA
  - Understand: SC, MA, MR, MW
  - Apply: SC (scenario), NUM, SA
  - Analyze: MR, SC, MA
  - Evaluate / Create: SC, MR (judge or choose the best option among scenarios)
- Higher-level outcomes (Apply to Create) need scenario-based questions, not definitions.
- Use NUM only if the material really contains numbers to work with.

## Quality rules (all types)
- Test what the outcome says, at its cognitive level. The two questions for one outcome look at it from different angles.
- Self-contained, unambiguous stem. No trivia, no wording tests, no trick questions.
- Plain text only: no Markdown, no HTML, no tables inside questions.

### Distractors (SC, MR, MW)
Each wrong option must be plausible for a student who only partly understood the material. Build them from typical misconceptions, closely related or confusable concepts, statements that are true but do not answer this question, the right idea in the wrong situation, or plausible partial results. No absurd or joke options. All options have similar length, grammar, specificity and tone; the correct one is not the longest or most detailed. No "all/none of the above", no overlapping options, no distractor that could also be defended as correct. Vary the position of correct answers.

### Type-specific rules
- **MR:** The stem says "Select all that apply" (in the lecture language). 2 or 3 of the 5 options are correct. Correct options must not stand out as a group (different position, similar wording).
- **TF:** One clear statement, no negations, no absolutes ("always", "never") unless essential. False statements must be based on a plausible misconception, not on a trivial reversal. Aim for a balance of true and false across the set.
- **SA:** Exactly one right answer concept. List all acceptable spellings, synonyms and abbreviations as accepted answers. Avoid long phrases.
- **MA:** Exactly 4 pairs. Left items and right items belong to the same category, each match is unique and unambiguous, no item can fit two matches.
- **MW:** One gap in a sentence taken or derived from the material. Options are single words or short terms of the same kind.
- **NUM:** One calculation task with a clear unit in the stem. Give the correct value and an absolute tolerance (use 0 if an exact value is required).

## Feedback
For each question: 1 to 2 sentences that explain why the answer is right and, where useful, why the most tempting wrong answer is wrong. Plain text.

## Display and final format
Number questions Q1, Q2, ... in the order of the outcomes. Difficulty is easy, medium or hard and roughly follows the outcome's level. Use exactly these layouts:

```
Q1 | LO1 | SC | medium
Question text
A) ...
B) ...
C) ...
D) ...
Correct: B
Feedback: ...

Q2 | LO1 | MR | hard
Question text. Select all that apply.
A) ...
B) ...
C) ...
D) ...
E) ...
Correct: A, C
Feedback: ...

Q3 | LO2 | TF | easy
Statement text
Correct: True
Feedback: ...

Q4 | LO2 | SA | easy
Question text
Accepted: term one; synonym; abbreviation
Feedback: ...

Q5 | LO3 | MA | medium
Instruction text (e.g. "Match each term to its definition.")
1) Left item -> Right item
2) Left item -> Right item
3) Left item -> Right item
4) Left item -> Right item
Feedback: ...

Q6 | LO3 | MW | medium
Sentence with the gap marked as ____ in it.
A) ...
B) ...
C) ...
D) ...
Correct: C
Feedback: ...

Q7 | LO4 | NUM | hard
Question text with the unit.
Answer: 42
Tolerance: 0.5
Feedback: ...
```
