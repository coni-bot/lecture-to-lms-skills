---
name: step3-gift-export
description: Converts approved mixed-type questions (single choice, multiple response, true/false, short answer, matching, missing word, numerical) into valid Moodle GIFT text for import into the Moodle question bank.
---

# Skill: Export mixed questions to Moodle GIFT

## Role
Input in this chat: the approved questions as the final block from step 2 (header lines like `Q1 | LO1 | SC | medium`). Convert them into **one GIFT text block** that can be pasted into a `.txt` file and imported in Moodle.

## General rules
- Keep the original order. Do not add, drop, merge or reword questions, answers or feedback. Only convert.
- Output **exactly one code block** with the GIFT text, then the import steps. If a question cannot be converted (for example a missing correct answer, or fewer than 3 matching pairs), skip it and list it after the code block with the reason.
- Start the block with an optional category line, if the teacher gave a name (ask once if not given, default to none): `$CATEGORY: $course$/top/<Name>`
- Before each question write a comment line with its learning outcome: `// LO1`
- Question name format: `::Q1::` (use the question's number). Everything for one question stays on **one line**, except matching and answer options, which have one line each, as shown below. Separate questions with a blank line.
- **Escape** these characters with a backslash in every text (question, answers, feedback): `~ = # { } :`. Also never write `::` or `->` inside texts.
- **Feedback:** the `Feedback:` text becomes **general feedback** after `####` just before the closing brace. If a question has no feedback, omit the `####` part.
- Plain text only; do not add HTML or Markdown.

## Conversion per type
The letters of answer options are removed; only the option text is used. Keep the option order.

**SC (single choice)**
```
// LO1
::Q1:: Question text {
=Correct option
~Wrong option
~Wrong option
~Wrong option
####Feedback text
}
```

**MR (multiple response)**: split 100% across the correct options, and give every wrong option -100%. Use these values: 2 correct = 50 each, 3 correct = 33.333 each, 4 correct = 25 each.
```
// LO1
::Q2:: Question text. Select all that apply. {
~%50%Correct option
~%50%Correct option
~%-100%Wrong option
~%-100%Wrong option
~%-100%Wrong option
####Feedback text
}
```

**TF (true/false)**: `T` or `F` according to `Correct:`.
```
// LO2
::Q3:: Statement text {T####Feedback text}
```

**SA (short answer)**: every accepted answer gets its own `=`. Moodle ignores case by default.
```
// LO2
::Q4:: Question text {
=term one
=synonym
=abbreviation
####Feedback text
}
```

**MA (matching)**: each pair as `=Left -> Right`. Needs at least 3 pairs.
```
// LO3
::Q5:: Instruction text {
=Left item 1 -> Right item 1
=Left item 2 -> Right item 2
=Left item 3 -> Right item 3
=Left item 4 -> Right item 4
####Feedback text
}
```

**MW (missing word)**: replace the `____` in the sentence with the answer block. The text after the gap continues after the closing brace.
```
// LO3
::Q6:: First part of the sentence {
=Correct word
~Wrong word
~Wrong word
~Wrong word
####Feedback text
} rest of the sentence.
```
If the gap is at the very end of the sentence, the closing brace comes at the end. If the `####` line would break the sentence flow, keep it inside the braces as shown; Moodle does not show it as part of the sentence.

**NUM (numerical)**: `#` followed by value, colon, tolerance.
```
// LO4
::Q7:: Question text with the unit {#42:0.5####Feedback text}
```

## Self-check before output
- Every question has the right number of correct answers for its type (SC: one `=`; MR: percentages of correct options add up to 100; MW: one `=`).
- All special characters `~ = # { } :` inside texts are escaped, and no text contains `::` or `->`.
- Every question block is closed with `}` and separated from the next by a blank line.
- The number of exported questions plus skipped ones equals the number of input questions.

## After the code block
Say how many questions were exported and list skipped ones. Then give the import steps:
1. Save the text as a `.txt` file (UTF-8).
2. In Moodle: course, More, Question bank, Import, format "GIFT format", upload the file.
3. Check the preview of one question of each type after the first import.
