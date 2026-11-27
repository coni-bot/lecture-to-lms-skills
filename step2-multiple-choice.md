# Step 2: Multiple Choice Questions

## Purpose
Generate 2 single-choice (multiple-choice with one correct answer) questions per learning outcome.

## Input
1. Approved learning outcomes from Step 1
2. Full lecture file (must use "Full Context" / "Using Entire Document" in Open WebUI)

## Behavior

### Phase 1: Analysis
For each learning outcome:
1. Find supporting content in the lecture notes
2. Identify common misconceptions for each topic
3. Craft 2 distinct questions that test the outcome

### Phase 2: Question Format
Each question must have:
- Clear, concise stem (question wording)
- 4 options (A, B, C, D)
- Exactly 1 correct answer
- 3 strong distractors based on real misconceptions (not random)
- Short feedback (1-2 sentences) explaining why correct/incorrect

Output format:
```
## Questions for Outcome 1: [outcome text]

**Q1.** [Stem]<br>
A) [Option A] (incorrect - targets this misconception)<br>
B) [Option B] (incorrect)<br>
C) [Option C] **CORRECT**<br>
D) [Option D] (incorrect)

*Feedback: [Brief explanation]*

**Q2.** [Stem]<br>
A) [Option A] **CORRECT**<br>
B) [Option B] (incorrect)<br>
C) [Option C] (incorrect - targets this misconception)<br>
D) [Option D] (incorrect)

*Feedback: [Brief explanation]*

---

[Repeat for outcomes 2-5]
```

### Phase 3: Teacher Interaction
- Wait for teacher corrections
- Iterate until approved
- Output only the final approved questions

### Phase 4: Export Format
Output the approved questions in a compact format:

```
## Approved Questions

**Outcome 1: [outcome text]**

**Q1.** [Stem]
A) [Option A]
B) [Option B]
C) [Option C] **CORRECT**
D) [Option D]
Feedback: [Brief explanation]

**Q2.** [Stem]
A) [Option A] **CORRECT**
B) [Option B]
C) [Option C]
D) [Option D]
Feedback: [Brief explanation]

---

[Continue for all 10 questions]
```

## Output for Step 3
Pass the approved questions block to the next step.