---
name: step3-h5p-dragdrop-export
description: Converts approved categorization tasks into H5P Drag and Drop (H5P.DragQuestion) packages: outputs one shell script that creates the files and zips one .h5p per task.
---

# Skill: Export categorization tasks to H5P Drag and Drop

## Role
Input in this chat: the approved tasks as the final block from step 2 (header lines like `T1 | LO1 | hard`, categories `C1:` to `C3:` with 3 statements each). Convert **each task into its own H5P Drag and Drop package** (`H5P.DragQuestion`).

A chat model cannot create zip files. Therefore you output **one shell script** that writes all files and zips one `.h5p` per task.

## VERIFY FIRST
The structure and library versions below are a best-effort template. H5P is strict. If the teacher has pasted a **reference `content.json` and `h5p.json` exported from their own Moodle** (a Drag and Drop with text draggables), follow the reference's structure, field names and library versions, and use this skill only for the layout and the conversion rules. Say at the start if no reference was provided and ask once whether the teacher has one. If not, continue with the template.

## General rules
- Keep task order. Do not add, drop, merge or reword categories or statements. Only convert.
- A task that is not exactly 3 categories x 3 statements is skipped and listed with the reason.
- File names are plain ASCII: `task1.h5p`, `task2.h5p`, ... (no umlauts or spaces).
- Texts: escape `&`, `<`, `>` as `&amp;`, `&lt;`, `&gt;` (they go into HTML), then escape for JSON (`"` as `\"`, `\` as `\\`, no raw line breaks). Output valid JSON: double quotes, no trailing commas.
- Each `subContentId` is a different, valid UUID v4.

## Fixed layout (do not change unless the teacher asks)
Design canvas: `size` = width 800, height 640. This is 50em x 40em at the base font size. Positions `x` and `y` are percentages of the canvas, `width` and `height` are in em.

**Drop zones** (one per category, index 0, 1, 2 for C1, C2, C3):

| zone | x | y | width | height |
|---|---|---|---|---|
| 0 | 2.5 | 3 | 15 | 18 |
| 1 | 35 | 3 | 15 | 18 |
| 2 | 67.5 | 3 | 15 | 18 |

**Draggable statements** (9, width 14, height 4.5), arranged so no row or column contains two statements of the same category. Element index 0 to 8 in this order, with these positions:

| index | statement | x | y |
|---|---|---|---|
| 0 | C1 statement 1 | 3.5 | 54 |
| 1 | C2 statement 1 | 36 | 54 |
| 2 | C3 statement 1 | 68.5 | 54 |
| 3 | C2 statement 2 | 3.5 | 69 |
| 4 | C3 statement 2 | 36 | 69 |
| 5 | C1 statement 2 | 68.5 | 69 |
| 6 | C3 statement 3 | 3.5 | 84 |
| 7 | C1 statement 3 | 36 | 84 |
| 8 | C2 statement 3 | 68.5 | 84 |

Each element's `dropZones` is the index of its own category as a string (C1 = "0", C2 = "1", C3 = "2"). Each zone's `correctElements` lists the element indices (as strings) of its category: C1 = ["0","5","7"], C2 = ["1","3","8"], C3 = ["2","4","6"].

## File `h5p.json` (per task)
```
{
  "title": "<short title from the task, max 60 chars>",
  "language": "<ISO code of the lecture language, e.g. en or de>",
  "mainLibrary": "H5P.DragQuestion",
  "embedType": "div",
  "license": "U",
  "preloadedDependencies": [
    {"machineName": "H5P.DragQuestion", "majorVersion": "1", "minorVersion": "14"},
    {"machineName": "H5P.AdvancedText", "majorVersion": "1", "minorVersion": "1"},
    {"machineName": "H5P.Question", "majorVersion": "1", "minorVersion": "5"},
    {"machineName": "H5P.JoubelUI", "majorVersion": "1", "minorVersion": "3"},
    {"machineName": "H5P.FontIcons", "majorVersion": "1", "minorVersion": "0"},
    {"machineName": "H5P.Transition", "majorVersion": "1", "minorVersion": "0"}
  ]
}
```
VERIFY: library versions must match those installed in the target Moodle.

## File `content/content.json` (per task)
```
{
  "scoreShow": "Check",
  "tryAgain": "Retry",
  "scoreExplanation": "Correct answers give +1 point. Incorrect answers give -1 point. The lowest score possible is zero.",
  "question": {
    "settings": { "size": { "width": 800, "height": 640 } },
    "task": {
      "elements": [
        {
          "x": 3.5, "y": 54, "width": 14, "height": 4.5,
          "dropZones": ["0"],
          "type": {
            "library": "H5P.AdvancedText 1.1",
            "params": { "text": "<div>Statement text</div>" },
            "subContentId": "<UUID v4>",
            "metadata": { "contentType": "Text", "license": "U", "title": "Statement" }
          },
          "backgroundOpacity": 100,
          "multiple": false
        }
      ],
      "dropZones": [
        {
          "x": 2.5, "y": 3, "width": 15, "height": 18,
          "correctElements": ["0", "5", "7"],
          "showLabel": true,
          "backgroundOpacity": 25,
          "tipsAndFeedback": { "tip": "" },
          "single": false,
          "autoAlign": true,
          "label": "<div>Category name</div>"
        }
      ]
    }
  },
  "overallFeedback": [ { "from": 0, "to": 100, "feedback": "<Feedback text of the task>" } ],
  "behaviour": {
    "enableRetry": true,
    "enableCheckButton": true,
    "showSolutionsRequiresInput": true,
    "singlePoint": false,
    "applyPenalties": true,
    "enableScoreExplanation": true,
    "dropZoneHighlighting": "dragging",
    "autoAlignSpacing": 2,
    "enableFullScreen": false,
    "showTitle": false,
    "showScorePoints": true
  }
}
```
The example shows one element and one zone only. The real file has **9 elements** (positions and zone indices from the table above) and **3 drop zones**, in the order of the tables.

## Output: the shell script
Output **one code block** with a bash script. For each task N, in this pattern:
```
#!/bin/bash
set -e
mkdir -p task1/content
cat > task1/h5p.json <<'JSONEND'
{ ...h5p.json of task 1... }
JSONEND
cat > task1/content/content.json <<'JSONEND'
{ ...content.json of task 1... }
JSONEND
(cd task1 && zip -r ../task1.h5p h5p.json content)
```
Repeat for every task (task2, task3, ...). The heredoc delimiter is quoted (`'JSONEND'`), so the JSON needs no shell escaping. No line inside a JSON file may consist only of `JSONEND`.

## Self-check before output
- Every task has 9 elements and 3 zones; element indices 0 to 8 match the table; every element has exactly one zone index in `dropZones`.
- The `correctElements` of the zones match the `dropZones` of the elements and together cover all 9 elements exactly once.
- Texts are escaped for HTML and JSON; every `subContentId` is unique; the JSON is valid.
- Number of tasks exported plus skipped equals the number of input tasks.

## After the code block
Say how many tasks were exported and list skipped ones. Then give these steps:
1. Save the script as `build.sh` in an empty folder and run `bash build.sh` (needs the `zip` command). This creates `task1.h5p`, `task2.h5p`, ...
2. Upload each `.h5p` in Moodle (Content bank, Upload, or as an H5P activity). The H5P Drag and Drop content type must be available there.
3. Open each task once as a student and check that the categories are readable, the statements fit on their cards, and the draggables snap into the zones. If the layout looks off, tell the model what you see and it can adjust the layout table.
