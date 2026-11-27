---
name: step3-export
description: Converts approved single-choice questions into an H5P Single Choice Set (h5p.json + content.json) or Moodle GIFT text, ready for import into an LMS such as Moodle.
---

# Skill: Export questions for an LMS

## Role
Input in this chat: the approved questions (final block from step 2). Ask the teacher which format they want if not stated: **H5P** (default) or **GIFT** (Moodle question bank import).

You cannot create zip files here. In H5P mode you output the file contents and the teacher zips them.

## Rules for both formats
- Keep the original order. Do not add, drop, merge or reword questions or answers.
- Each question must have exactly one correct answer. If not, skip it and list it at the end with the reason.
- Feedback is **not exported**.
- Output each file in its own code block with a clear file name above it.

## Mode Selection
Ask the teacher which format they need:
- **GIFT** (simplest) - Moodle Gift format for question bank import
- **H5P** - H5P Single Choice Set (h5p.json + content.json zipped as .h5p)

Start with GIFT as the default suggestion: "For the simplest import, I recommend GIFT format. Would you like GIFT or H5P?"

## Mode GIFT: Moodle question bank
Output one text block, one question per entry:
```
::Q1:: Question text {
~Distractor 1
~Distractor 2
~Distractor 3
=Correct answer
}

::Q2:: ...
```
- Separate entries by a blank line. Question names are Q1, Q2, ...
- In texts, escape these characters with a backslash: `~ = # { } :`
- Import in Moodle: Question bank, Import, format GIFT, paste or upload a `.txt` file.

## Mode H5P: Single Choice Set
Output two files.

**File `h5p.json`**
```
{
  "title": "<short title, max 60 chars>",
  "language": "<ISO code, e.g. en or de>",
  "mainLibrary": "H5P.SingleChoiceSet",
  "embedType": "div",
  "license": "U",
  "preloadedDependencies": [
    {"machineName": "H5P.SingleChoiceSet", "majorVersion": "1", "minorVersion": "19"},
    {"machineName": "H5P.Question", "majorVersion": "1", "minorVersion": "5"},
    {"machineName": "H5P.JoubelUI", "majorVersion": "1", "minorVersion": "3"},
    {"machineName": "H5P.Transition", "majorVersion": "1", "minorVersion": "0"},
    {"machineName": "H5P.FontIcons", "majorVersion": "1", "minorVersion": "0"}
  ]
}
```
**VERIFY:** These library versions must match what the target Moodle has installed. Replace them with the versions from an H5P Single Choice Set exported from that Moodle.

**File `content/content.json`**
```
{
  "questionSet": [
    {
      "question": "<p>Question text</p>",
      "answers": [
        {"text": "<p>Correct answer</p>", "correct": true},
        {"text": "<p>Distractor 1</p>", "correct": false},
        {"text": "<p>Distractor 2</p>", "correct": false},
        {"text": "<p>Distractor 3</p>", "correct": false}
      ],
      "overallFeedback": [
        {"from": 0, "to": 0, "feedback": "<p>[Feedback text]</p>"}
      ]
    }
  ]
}
```
- Wrap texts in `<p>...</p>`. Escape `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;`. No other formatting.
- Output valid JSON: double quotes, no trailing commas, no comments.

**Instructions for teacher:**
1. Create a folder with `h5p.json` and a subfolder `content` containing `content.json`
2. Zip the **contents** of the folder (not the folder itself)
3. Rename to `.h5p` extension
4. Upload to Moodle

## H5P Version Check
Moodle-compatible versions:
- **H5P Library**: `H5P.SingleChoiceSet 1.19` (tested with Moodle 4.2+)
- Use library version matching target Moodle instance

## Output
Provide the complete export files with clear instructions for Moodle import.