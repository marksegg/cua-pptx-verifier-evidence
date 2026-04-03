# pptx verifier bug — evidence dump

mark shi, 2026-04-03  
instance: `synth-task-gen` / branch `manasi/debug-eval`  
ubuntu, screenshot-only, opus 4.6, max_steps=300

---

## what happened

ran 5 rollouts each on 5 pptx/impress tasks. every single 0.0 score traces back to the same verifier issue — `compare_pptx_files` fails on xml text-run count differences that have nothing to do with actual formatting.

the model seems to actually get these tasks right. the scores are just wrong.

two pieces of evidence convinced me:

1. **d527 scores both 1.0 and 0.0 on the exact same task** across runs — same model behavior, stochastic xml serialization determines the score
2. **d530 manual python-pptx inspection** — model output matches gold file on all 6 subproblems. every font size, color, bold, italic, alignment, note. 0.0 anyway.

---

## results at a glance

| task | id | subprobs | runs done | pass | what failed |
|------|----|----------|-----------|------|-------------|
| SPoRT ADAS | d526 | 4 | 5 | 0 | text-run splits, all 5 |
| HIV/AIDS charts | d527 | 3 | 5 | **2** | text-run splits on the 3 that failed |
| NIH budget | d530 | 6 | 5 | 0 | text-run splits, all 5 |
| eco gradients | d520 | 5 | 3+ | 0 | text-run splits |
| DRM deck | d52d | 8+ | 2+ | 0 | evaluator crashed (empty metrics) |

d527 having 2 passes is the giveaway. same task, model does the same thing, score depends on how libreoffice decides to serialize the xml that day.

---

## the smoking gun: d527

task `698e3f0e5582ab659dc2d527` — HIV/AIDS slide 7. format "Men"/"Women" labels to 28pt bold #1F4E79, data source to italic 12pt #666666, replace speaker notes.

run 2 scored 0.0:
```
MISMATCH: Slide 7, Shape 6, Para 1 - Different number of runs:
=== COMPARISON FAILED - 1 checks failed ===
```

run 3 scored 1.0:
```
=== COMPARISON SUCCESSFUL - Files match ===
```

one mismatch. that's it. the text on both sides is identical (`'Data sources: California Department of Public Health, Office of AIDS...'`). libreoffice just happened to split it into 3 xml runs in run 2, and 1 run in run 3. gold has 1 run. coin flip.

### run 2 final state (scored 0.0):

![d527_run2_last](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d527_run2_last.png)

### run 3 final state (scored 1.0):

![d527_run3_last](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d527_run3_last.png)

spot the difference? there isn't one. both did the same work.

### mid-task — model working on chart data source:

![d527_mid](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d527_run2_mid_chartedit.png)

---

## manual verification: d530 — 6/6 subproblems correct, scored 0.0

task `698e3f0e5582ab659dc2d530` — NIH budget slides 9-10. six subproblems: title +1pt per line, labels to 18pt/bold/#FDA978, descriptors to 16pt/italic, dollar values to 14pt/center, "DOUBLING" to 20pt/#FF0000, add slide note.

wrote a python-pptx script that opens the original input, the model output, and the gold file side by side. compared every property the task asks for. script is on the instance at `/home/ec2-user/d530_CORRECT_deep_inspect_20260403_131600.py`.

**sp1 — title, increase by 1pt per line:**
```
original: line 1 = 32pt,  line 2 = 28pt
model:    line 1 = 33pt,  line 2 = 29pt     ← correct
gold:     line 1 = 33pt,  line 2 = 29pt     ← match
```

**sp2 — labels to 18pt, bold, #FDA978:**
```
'Budget Increase':    orig 20pt/!bold/#FFF → model 18pt/bold/#FDA978 → gold 18pt/bold/#FDA978 ✓
'Committed Funds':    orig 20pt/!bold/#FFF → model 18pt/bold/#FDA978 → gold 18pt/bold/#FDA978 ✓
'Uncommitted Funds':  orig 20pt/!bold/#FFF → model 18pt/bold/#FDA978 → gold 18pt/bold/#FDA978 ✓
```

**sp3 — descriptors to 16pt italic:**
```
'From ending grants started 4-5 years ago':  orig 20pt → model 16pt/italic → gold 16pt/italic ✓
'From current year to previous year':         orig 20pt → model 16pt/italic → gold 16pt/italic ✓
'Continuing grants':                           orig 20pt → model 16pt/italic → gold 16pt/italic ✓
```

**sp4 — dollar values $0-$30, 14pt center:**
```
all 7 values ($0 through $30): orig 17pt/no-align → model 14pt/CENTER → gold 14pt/CENTER ✓
```

**sp5 — "DOUBLING" to 20pt red:**
```
orig: 18pt, #FFCC00  →  model: 20pt, #FF0000  →  gold: 20pt, #FF0000 ✓
```

**sp6 — slide note:**
```
orig: ''  →  model: 'Highlight flat funding years'  →  gold: 'Highlight flat funding years' ✓
```

6/6. model nailed it. so why 0.0?

the verifier found this on the title paragraph:
```
model: 2 runs → ['The Budget Cycling Phenomenon:', 'What Funds are Available in any One Year? ']
gold:  3 runs → ['The Budget Cycling Phenomenon:', 'What Funds are Available in any One Year?', ' ']
```

the gold file splits a trailing space into its own xml run. the model's save doesn't. verifier sees 2 != 3, records failure, `continue`s past all formatting checks.

### slide 9 — orange labels, italic descriptors:

![d530_slide9](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d530_run1_slide10_mid.png)

### slide 10 — dollar values, red "DOUBLING":

![d530_slide10](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d530_run1_slide9_mid.png)

### model reviewing its work at the end:

![d530_last](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d530_run1_last.png)

---

## d526 — same story

task asks: set title to 48pt, "Science Sharing Session" to 24pt italic, slide 10 body to 20pt italic, add speaker note. model does all of it in 29-49 steps.

every run, same 1 mismatch:
```
Slide 1, Shape 2, Para 7 - Different number of runs (1 vs 2)
```
text on both sides is identical. alignment identical.

![d526_last](https://raw.githubusercontent.com/marksegg/cua-pptx-verifier-evidence/main/screenshots/d526_run3_last.png)

---

## where the bug is

`controller/server/evaluators/debug_metrics/slides.py`, lines 480-486:

```python
if len(para1.runs) != len(para2.runs):
    if enable_debug:
        debug_logger.debug(f"    MISMATCH: ...")
    failures.append(f"...")
    continue   # skips font size, bold, italic, color checks entirely
```

when the run count doesn't match, it bails. never checks if the formatting is actually right.

libreoffice restructures xml runs on every save — merging, splitting, whatever it feels like. it's nondeterministic and it hits slides the model never even touched. d530 had mismatches on slides 2, 4, 8, 11, 12, 13 depending on the run. task only modifies slides 9-10.

---

## all verifier outputs

**d526** — 5 runs, all 0.0, all same mismatch:
```
Slide 1, Shape 2, Para 7: runs 1 vs 2
```

**d527** — 5 runs, 2 pass / 3 fail:
```
failing: Slide 7, Shape 6, Para 1: runs 3 vs 1
passing: COMPARISON SUCCESSFUL
```

**d530** — 5 runs, all 0.0:

| run | mismatches | slides hit | task touches |
|-----|-----------|------------|-------------|
| 1 | 4 | 9, 10, 11, 13 | 9-10 |
| 2 | 2 | 2, 9 | 9-10 |
| 3 | 1 | 9 | 9-10 |
| 4 | 4 | 4, 9, 12, 13 | 9-10 |
| 5 | 5 | 2, 8, 9, 11, 12 | 9-10 |

every single mismatch: "Different number of runs". no font size wrong, no color wrong, no text wrong.

---

## to verify yourself

```bash
ssh synth-task-gen
cd /home/ec2-user/scale-cua-env-testing/scale-cua/scale-cua-environments
source venv/bin/activate

# run the d530 manual inspection
python3 /home/ec2-user/d530_CORRECT_deep_inspect_20260403_131600.py

# check any verifier_details.json
python3 -c "
import json
with open('results/mark/ubuntu_pptx_rollouts/claude_computer_use/screenshot/claude-opus-4-6/powerpoint/698e3f0e5582ab659dc2d527/run_2/verifier_details.json') as f:
    d = json.load(f)
print('Score:', d['overall_score'])
for l in d['metrics'][0]['debug_log'].split('\n'):
    if 'MISMATCH' in l or 'COMPARISON' in l:
        print(l.strip())
"
```

results live at `results/mark/ubuntu_pptx_rollouts/` on the instance.

---

## what i think we should do

can't submit any of these pptx tasks as genuine model failures. the model actually handles them fine — even the 6-subproblem one with relative font size changes and hex colors.

options:
- fix the verifier (compare concatenated text + formatting instead of strict run count)
- pivot to other app categories (thunderbird at 24% pass, calc at 40%, chrome_office at 44%)
- manual pptx comparison for tasks where we suspect the model genuinely struggles (haven't found one yet though)
