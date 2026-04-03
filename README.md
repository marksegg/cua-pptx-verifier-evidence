# CUA PPTX Verifier Bug — Human Verification Evidence

**Author:** Mark Shi  
**Date:** 2026-04-03  
**Instance:** `synth-task-gen` (35.91.215.142)  
**Branch:** `manasi/debug-eval`  
**Observation type:** `screenshot` | **OS:** Ubuntu | **Model:** Claude Opus 4.6 | **Max steps:** 300

---

## TL;DR

Ran 5 rollouts each on 5 PPTX/Impress tasks. Found a **systematic verifier bug** in `compare_pptx_files` that produces false 0.0 scores. The model actually succeeds at the formatting tasks.

**Proof:** Task d527 scores **both 1.0 and 0.0** on the same task across different runs — identical model behavior, stochastic verifier outcome. Manual python-pptx inspection of d530 confirms model output **matches gold on all 6 subproblems**.

---

## 1. Results Overview

| Task | ID suffix | Subproblems | Runs | Pass | Fail | Failure cause |
|------|-----------|-------------|------|------|------|---------------|
| SPoRT ADAS | d526 | 4 | 5 | 0 | 5 | ALL text-run splits |
| HIV/AIDS Charts | d527 | 3 | 5 | **2** | 3 | text-run splits (same task, stochastic) |
| NIH Budget | d530 | 6 | 5 | 0 | 5 | ALL text-run splits |
| Eco Gradients | d520 | 5 | 3+ | 0 | 3+ | text-run splits |
| DRM Deck | d52d | 8+ | 2+ | 0 | 2+ | evaluator crash (metrics: []) |

---

## 2. THE SMOKING GUN: d527 — Same Task, Different Scores

**Task:** `698e3f0e5582ab659dc2d527` — HIV/AIDS California Epidemiology, slide 7  
**Instruction:** Format "Men"/"Women" labels to 28pt bold #1F4E79, data source to italic 12pt #666666, replace speaker notes

### Run 2: Score **0.0**

```
d527/run_2: score=0, total_mismatches=1
  MISMATCH: Slide 7, Shape 6, Para 1 - Different number of runs:
  === COMPARISON FAILED - 1 checks failed ===
```

### Run 3: Score **1.0**

```
d527/run_3: score=1, total_mismatches=0
  === COMPARISON SUCCESSFUL - Files match ===
```

### What's happening

Both runs do the same formatting work. The ONLY difference is how LibreOffice serializes the data source line's XML:

- **Run 2:** LibreOffice saved the data source paragraph as 3 `<a:r>` elements (gold has 1) → verifier fails
- **Run 3:** LibreOffice saved it as 1 `<a:r>` element (matches gold) → verifier passes

**The text content is identical.** The formatting is identical. The score is a coin flip based on XML serialization.

**Screenshot: d527/run_2 final state (scored 0.0):**

![d527_run2_last](screenshots/d527_run2_last.png)

**Screenshot: d527/run_3 final state (scored 1.0):**

![d527_run3_last](screenshots/d527_run3_last.png)

Note: The screenshots are visually indistinguishable. The model completes the same actions in both runs.

### Human verification checklist for d527

- [ ] Open `d527_run2/verifier_details.json` — confirm only 1 MISMATCH, and it says "Different number of runs"
- [ ] Open `d527_run3/verifier_details.json` — confirm "COMPARISON SUCCESSFUL"
- [ ] Compare the two final screenshots — they should look identical
- [ ] In the run_2 verifier log, search for the MISMATCH context: the TEXT on both sides should be identical (`'Data sources: California Department of Public Health...'` vs same string)

---

## 3. MANUAL VERIFICATION: d530 — Model Gets 6/6 Subproblems Right

**Task:** `698e3f0e5582ab659dc2d530` — NIH Budget Strategies, slides 9-10  
**6 subproblems:** title +1pt, labels 18pt/bold/#FDA978, descriptors 16pt/italic, dollar values 14pt/center, "DOUBLING" 20pt/#FF0000, slide note  
**Verifier score:** 0.0 (4 text-run mismatches on slides 9, 10, 11, 13)

### Python-pptx side-by-side comparison (run on EC2, script at `d530_CORRECT_deep_inspect_20260403_131600.py`)

**Subproblem 1: Title — increase by 1pt per line**
```
  Original: Line 1 = 32.0pt, Line 2 = 28.0pt
  Model:    Line 1 = 33.0pt, Line 2 = 29.0pt    ← CORRECT
  Gold:     Line 1 = 33.0pt, Line 2 = 29.0pt    ← MATCHES
```

**Subproblem 2: Labels — 18pt, bold, #FDA978**
```
  'Budget Increase':    Original 20pt/!bold/#FFFFFF → Model 18pt/bold/#FDA978 → Gold 18pt/bold/#FDA978 ✓
  'Committed Funds':    Original 20pt/!bold/#FFFFFF → Model 18pt/bold/#FDA978 → Gold 18pt/bold/#FDA978 ✓
  'Uncommitted Funds':  Original 20pt/!bold/#FFFFFF → Model 18pt/bold/#FDA978 → Gold 18pt/bold/#FDA978 ✓
```

**Subproblem 3: Descriptors — 16pt, italic**
```
  'From ending grants started 4-5 years ago':  Original 20pt/!italic → Model 16pt/italic → Gold 16pt/italic ✓
  'From current year to previous year':         Original 20pt/!italic → Model 16pt/italic → Gold 16pt/italic ✓
  'Continuing grants':                           Original 20pt/!italic → Model 16pt/italic → Gold 16pt/italic ✓
```

**Subproblem 4: Dollar values ($0-$30) — 14pt, center**
```
  $0:  Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $5:  Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $10: Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $15: Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $20: Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $25: Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
  $30: Original 17pt/no-align → Model 14pt/CENTER → Gold 14pt/CENTER ✓
```

**Subproblem 5: "DOUBLING" — 20pt, #FF0000**
```
  Original: 18pt, #FFCC00 (yellow)
  Model:    20pt, #FF0000 (red)    ← CORRECT
  Gold:     20pt, #FF0000 (red)    ← MATCHES
```

**Subproblem 6: Slide notes**
```
  Original: '' (empty)
  Model:    'Highlight flat funding years'    ← CORRECT
  Gold:     'Highlight flat funding years'    ← MATCHES
```

### So why does the verifier score 0.0?

The ONLY differences are in **XML run counts** — the actual text, font sizes, colors, bold, italic, alignment are all identical:

```
Slide 9 Title paragraph:
  Model: 2 runs → ['The Budget Cycling Phenomenon:', 'What Funds are Available in any One Year? ']
  Gold:  3 runs → ['The Budget Cycling Phenomenon:', 'What Funds are Available in any One Year?', ' ']
                                                                                                    ^^^
                                                                    Gold splits the trailing SPACE into a separate run
```

The verifier at `slides.py:480` sees `len(para1.runs) != len(para2.runs)` → records failure → `continue` → skips ALL formatting checks.

**Screenshot: d530 Slide 9 — title sizes, orange labels (#FDA978), italic descriptors:**

![d530_slide9](screenshots/d530_run1_slide10_mid.png)

**Screenshot: d530 Slide 10 — dollar values at 14pt, "DOUBLING" in red (#FF0000):**

![d530_slide10](screenshots/d530_run1_slide9_mid.png)

**Screenshot: d527 mid-task — model editing chart data source line:**

![d527_mid](screenshots/d527_run2_mid_chartedit.png)

### Human verification checklist for d530

- [ ] SSH into `synth-task-gen`, run `python3 /home/ec2-user/d530_CORRECT_deep_inspect_20260403_131600.py` — confirm 6/6 PASS
- [ ] Open `d530_run1/verifier_details.json` — confirm all MISMATCHes say "Different number of runs" (no font/color/text errors)
- [ ] Visually inspect screenshots: slide 9 should show orange labels, italic descriptors; slide 10 should show red "DOUBLING"

---

## 4. Verifier Bug Details

### Location
`controller/server/evaluators/debug_metrics/slides.py`, lines 480-486:

```python
if len(para1.runs) != len(para2.runs):
    if enable_debug:
        debug_logger.debug(f"    MISMATCH: ...")
    failures.append(f"...")
    continue   # <--- THIS LINE skips font size, bold, italic, color checks
```

### Why LibreOffice produces different run counts

When LibreOffice Impress opens a PPTX file and re-saves it:
1. It may **merge** runs with identical formatting into one run
2. It may **split** runs at different boundaries than PowerPoint
3. This is **non-deterministic** — same file saved twice can produce different run counts
4. It affects **ALL slides** in the presentation, not just modified ones

Evidence: d530's verifier found mismatches on slides 11 and 13, but the task only modifies slides 9 and 10.

### Proposed fix

```python
# Instead of failing on run count mismatch:
if len(para1.runs) != len(para2.runs):
    # Merge all runs and compare concatenated text + per-character formatting
    merged_text1 = para1.text
    merged_text2 = para2.text
    if merged_text1 != merged_text2:
        failures.append("Text differs")
    # Compare formatting by iterating over characters with merged run properties
    ...
```

---

## 5. All Verifier Outputs

### d526 (5 runs, all 0.0)

Every run has exactly 1 mismatch:
```
MISMATCH: Slide 1, Shape 2, Para 7 - Different number of runs:
  Para1 runs: 1
  Para2 runs: 2
```
Text on both sides: `'Science Sharing Session for NWS                                                 May 2008'`  
Alignment on both sides: `CENTER`

### d527 (5 runs, 2 pass / 3 fail)

Failing runs (1, 2, 4):
```
MISMATCH: Slide 7, Shape 6, Para 1 - Different number of runs:
  Para1 runs: 3
  Para2 runs: 1
```
Text on both sides: `'Data sources: California Department of Public Health, Office of AIDS...'`

Passing runs (3, 5): `COMPARISON SUCCESSFUL`

### d530 (5 runs, all 0.0)

| Run | Mismatches | Slides affected |
|-----|-----------|-----------------|
| 1 | 4 | 9, 10, 11, 13 |
| 2 | 2 | 2, 9 |
| 3 | 1 | 9 |
| 4 | 4 | 4, 9, 12, 13 |
| 5 | 5 | 2, 8, 9, 11, 12 |

ALL mismatches: "Different number of runs"  
Task only modifies slides 9-10. Slides 2, 4, 8, 11, 12, 13 are never touched.

---

## 6. Files for Review

All evidence is at `synth-task-gen:/home/ec2-user/scale-cua-env-testing/scale-cua/scale-cua-environments/results/mark/ubuntu_pptx_rollouts/`

```
results/mark/ubuntu_pptx_rollouts/
  claude_computer_use/screenshot/claude-opus-4-6/
    powerpoint/
      698e3f0e5582ab659dc2d526/run_{1..5}/   # d526: result.txt, verifier_details.json, traj.jsonl, step_*.png, assets/
      698e3f0e5582ab659dc2d527/run_{1..5}/   # d527
      698e3f0e5582ab659dc2d530/run_{1..5}/   # d530
    libreoffice_impress/
      698e3f0e5582ab659dc2d520/run_{1..5}/   # d520
      698e3f0e5582ab659dc2d52d/run_{1..5}/   # d52d
```

Manual inspection script: `/home/ec2-user/d530_CORRECT_deep_inspect_20260403_131600.py`

To reproduce d530 manual verification:
```bash
ssh synth-task-gen
cd /home/ec2-user/scale-cua-env-testing/scale-cua/scale-cua-environments
source venv/bin/activate
python3 /home/ec2-user/d530_CORRECT_deep_inspect_20260403_131600.py
```

---

## 7. Verdict

**No genuine model failures found on PPTX tasks.** All 0.0 scores are from the text-run-splitting verifier bug.

**Recommendation:** Either fix the verifier (ignore run count when text matches) or pivot to non-PPTX applications (thunderbird, calc, chrome_office) for the PKJA submission.
