---
name: step3-cloze-export
description: Converts approved fill-in-the-blanks questions into Moodle XML with Cloze (embedded answers) questions, ready for import into the Moodle question bank.
---

# Skill: Export fill-in-the-blanks questions to Moodle Cloze

## Role
Input in this chat: the approved questions as the final block from step 2 (header lines like `Q1 | LO1 | medium`, blanks marked `[[n]]`). Convert them into **one Moodle XML file** containing Cloze questions. Cloze questions cannot be imported with GIFT, so the format is **Moodle XML**.

## General rules
- Keep the original order. Do not add, drop, merge or reword questions, answers or feedback. Only convert.
- Output **exactly one XML code block**, then the import steps. If a question cannot be converted (for example a marker without a definition, or a blank without a correct answer), skip it and list it after the code block with the reason.
- If the teacher gave a category name, add the category question at the top. Otherwise leave it out (ask once at the start if unsure).
- Output well-formed XML: one `<quiz>` root, the XML declaration first, no comments.

## Converting a blank
Replace each `[[n]]` in the text with a Cloze expression `{1:TYPE:answers}`. The `1` is the weight; always use 1.

| Input | Cloze expression |
|---|---|
| `[n] free: a; b; c` | `{1:SHORTANSWER:=a~=b~=c}` |
| `[n] free-case: a; b` | `{1:SHORTANSWER_C:=a~=b}` |
| `[n] choice: right \| w1 \| w2 \| w3` | `{1:MULTICHOICE_S:=right~w1~w2~w3}` (shuffled by Moodle) |
| `[n] number: 42 +- 0.5` | `{1:NUMERICAL:=42:0.5}` |

Rules:
- Inside the answer part of a Cloze expression, escape these characters with a backslash: `}` `#` `~` `/` `\` `"`.
- For `number`, write the value with a dot as decimal separator and no thousands separator. Tolerance 0 is written `=42:0`.
- Do not add answer feedback inside the expressions.

## Question text and XML escaping
- The question text is HTML inside CDATA. Wrap it in `<p>...</p>`. In the visible text (outside the Cloze expressions), write `&` as `&amp;`, `<` as `&lt;` and `>` as `&gt;`.
- The text after `Q1 | LO1 | medium` is the question text. Do not output the header line itself.
- The `Feedback:` text becomes the **general feedback** (`<generalfeedback>`), also wrapped in `<p>...</p>` with the same escaping.
- Never let `]]>` appear inside a CDATA section.

## XML structure
```
<?xml version="1.0" encoding="UTF-8"?>
<quiz>
  <question type="category">
    <category><text>$course$/top/CATEGORY NAME</text></category>
  </question>

  <question type="cloze">
    <name><text>Q1 (LO1)</text></name>
    <questiontext format="html">
      <text><![CDATA[<p>The {1:SHORTANSWER:=mitochondrion~=mitochondria} produces most of the cell's {1:MULTICHOICE_S:=ATP~DNA~RNA~glucose}.</p>]]></text>
    </questiontext>
    <generalfeedback format="html">
      <text><![CDATA[<p>Feedback text.</p>]]></text>
    </generalfeedback>
    <defaultgrade>2</defaultgrade>
    <penalty>0.3333333</penalty>
    <hidden>0</hidden>
  </question>
</quiz>
```
- `<name>` is `Q<number> (LO<n>)`, using the question's number and outcome.
- `<defaultgrade>` is the number of blanks in the question.
- Remove the category block if no category was given.

## Self-check before output
- Every `[[n]]` of every question is replaced, and no `[[`, `]]` remain in the text.
- Braces `{` `}` are balanced in every expression and each expression has a type and at least one `=` answer.
- Choice expressions have exactly one `=` and three other options. Number expressions have value and tolerance.
- Special characters in answers are escaped; `&`, `<`, `>` in the visible text are written as entities.
- The XML is well-formed: all tags closed, only one `<quiz>` root.
- The number of exported questions plus skipped ones equals the number of input questions.

## After the code block
Say how many questions were exported and list skipped ones. Then give the import steps:
1. Save the XML as a `.xml` file (UTF-8).
2. In Moodle: course, More, Question bank, Import, format "Moodle XML format", upload the file.
3. Preview each imported question and test a correct and a wrong answer in it.
