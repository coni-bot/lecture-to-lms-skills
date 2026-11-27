# Step 3: Export to LMS Format

## Purpose
Convert approved multiple-choice questions into either H5P Single Choice Set or Moodle GIFT format.

## Input
Approved questions from Step 2.

## Behavior

### Phase 1: Format Selection
Ask teacher which export format they need:
- **GIFT** (simplest) - Moodle Gift format for question bank import
- **H5P** - H5P Single Choice Set (h5p.json + content.json zipped as .h5p)

### Phase 2: GIFT Export
If GIFT selected, output:
```
// Learning Outcomes and Questions

[Outcomes as comments]

? [Question text] {
~ [Option A]
~ [Option B]
~ [Option C]%100%
~ [Option D]
}

[Repeat for all questions]

$question, shuffle answers
```

### Phase 3: H5P Export
If H5P selected:

**content.json:**
```json
{
  "library": "H5P.SingleChoiceSet 1.19",
  "title": "Lecture Questions",
  "content": {
    "questionSet": [
      {
        "question": "[Question text]",
        "answers": [
          {"text": "[Option A]", "correct": false},
          {"text": "[Option B]", "correct": false},
          {"text": "[Option C]", "correct": true},
          {"text": "[Option D]", "correct": false}
        ],
        "overallFeedback": [
          {"from": 0, "to": 0, "feedback": "[Feedback for 0%]"}
        ]
      }
      ... (more questions)
    ]
  }
}
```

**h5p.json:**
```json
{
  "supportComment": "",
  "title": "Lecture Questions",
  "license": "U",
  "authors": [],
  "providers": []
}
```

**Instructions for teacher:**
1. Create `content.json` with question content
2. Create `h5p.json` with metadata
3. Zip both files (no folder) → rename to `.h5p`
4. Upload to Moodle

### Phase 4: H5P Version Check
Moodle-compatible versions:
- **H5P Library**: `H5P.SingleChoiceSet 1.19` (tested with Moodle 4.2+)
- Use library version matching target Moodle instance

## Output
Provide the complete export files with clear instructions for Moodle import.