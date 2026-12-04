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
- Feedback handling depends on the format: **H5P mode does not export feedback** (the Single Choice Set format has no field for it). **GIFT mode exports it** as general feedback (see below).
- Output each file in its own code block with a clear file name above it.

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
    {"machineName": "H5P.SingleChoiceSet", "majorVersion": "1", "minorVersion": "11"},
    {"machineName": "H5P.Question", "majorVersion": "1", "minorVersion": "5"},
    {"machineName": "H5P.JoubelUI", "majorVersion": "1", "minorVersion": "3"},
    {"machineName": "H5P.Transition", "majorVersion": "1", "minorVersion": "0"},
    {"machineName": "H5P.FontIcons", "majorVersion": "1", "minorVersion": "0"}
  ]
}
```
VERIFY: these library versions are a best guess. They must match what the target Moodle has installed. Replace them with the versions from an H5P Single Choice Set exported from that Moodle.

**File `content/content.json`**
```
{
  "choices": [
    {
      "subContentId": "<unique UUID v4>",
      "question": "<p>Question text</p>",
      "answers": ["<p>Correct answer</p>", "<p>Distractor 1</p>", "<p>Distractor 2</p>", "<p>Distractor 3</p>"]
    }
  ],
  "behaviour": {
    "autoContinue": true,
    "timeoutCorrect": 2000,
    "timeoutWrong": 3000,
    "soundEffectsEnabled": true,
    "enableRetry": true,
    "enableSolutionsButton": true,
    "passPercentage": 100
  }
}
```
- **The first entry in `answers` is always the correct one.** H5P shuffles it for students.
- Wrap texts in `<p>...</p>`. Escape `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;`. No other formatting.
- Every `subContentId` is a different, valid UUID v4.
- Output valid JSON: double quotes, no trailing commas, no comments.

**After the files, give these steps:**
1. Create a folder with `h5p.json` and a subfolder `content` containing `content.json`.
2. Zip the **contents** of the folder (not the folder itself), e.g. `zip -r set.h5p h5p.json content`, and name the file `.h5p`.
3. Upload it in Moodle (Content bank, or an H5P activity). The H5P content types must be installed there.

## Mode GIFT: Moodle question bank
Output one text block, one question per entry:
```
::Q1:: Question text {
=Correct answer
~Distractor 1
~Distractor 2
~Distractor 3
####Feedback text
}
```
- The `Feedback:` text of each question from step 2 becomes the **general feedback**, written on its own line starting with `####` right before the closing brace. Moodle shows it to students after they answer, whether right or wrong. Copy the wording unchanged. If a question has no feedback, leave the `####` line out.
- Separate entries by a blank line. Question names are Q1, Q2, ...
- In all texts (question, answers, feedback), escape these characters with a backslash: `~ = # { } :`.
- Keep each question's feedback on a single line (no line breaks).
- Import in Moodle: Question bank, Import, format GIFT, paste or upload a `.txt` file.
