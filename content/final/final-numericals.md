# Final numericals — confusion matrix to FDR

Every calculation on the final-exam syllabus, worked step by step. **No formulas are provided** for the confusion-matrix metrics, descriptive statistics and quantiles; formulas **are provided** for Platt scaling, Cohen's $\kappa$ and the basic FDR rule. All numbers were checked by computer.

<div class="pdf-links">
<a href="final-guide.html">Final exam guide</a>
<a href="m3c-notes.html">M3 Notes C</a>
<a href="quiz2-numericals.html">Quiz 2 numericals (confusion matrix, IQR, κ)</a>
<a href="quiz3-numericals.html">Quiz 3 numericals (Type 7, variance)</a>
</div>

<div class="hl-legend">
<span><mark class="hl">Yellow</mark> the one line to remember</span>
<span><span class="key">Blue</span> keywords a rubric looks for</span>
<span><mark class="trap">Coral</mark> a common trap</span>
</div>

## 1. Confusion matrix from data

**Definitions** (Module 1, §1.7.11):
- **True positive (hit):** “Correctly taking a positive action (e.g., flagging, treating, or blocking) when a condition is actually present.”
- **False negative (miss):** “Taking a negative action (e.g., ignoring, clearing, or approving) when a condition is actually present.”
- **False positive (false alarm):** “Taking a positive action when a condition is actually absent.”
- **True negative (correct rejection):** “Correctly taking a negative action when a condition is actually absent.”

| metric | formula | in words |
|---|---|---|
| Sensitivity = Recall = **TPR** | $\dfrac{TP}{TP+FN}$ | of all actual positives, the share caught |
| Specificity = TNR | $\dfrac{TN}{TN+FP}$ | of all actual negatives, the share correctly cleared |
| **FPR** | $\dfrac{FP}{FP+TN}=1-\text{specificity}$ | of all actual negatives, the share falsely flagged |
| Precision | $\dfrac{TP}{TP+FP}$ | of all flagged, the share that are real |
| $F_1$ | $\dfrac{2\cdot P\cdot R}{P+R}=\dfrac{2TP}{2TP+FP+FN}$ | harmonic mean of precision and recall |
| Accuracy | $\dfrac{TP+TN}{N}$ | share of all predictions correct |

:::example Building the matrix from a probability table
**Question.** A model gives these probabilities for 12 patients (1 = disease). Using threshold $\tau=0.5$ (predict disease if $p\ge0.5$), build the confusion matrix and compute TPR, FPR, sensitivity, specificity, precision, recall, $F_1$ and accuracy.

| patient | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| actual | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| $p$ | 0.95 | 0.85 | 0.80 | 0.70 | 0.65 | 0.55 | 0.45 | 0.40 | 0.30 | 0.25 | 0.15 | 0.05 |
| predicted ($p\ge0.5$) | 1 | 1 | 1 | 1 | 1 | 1 | 0 | 0 | 0 | 0 | 0 | 0 |
| outcome | TP | TP | FP | TP | TP | FP | FN | TN | TN | FN | TN | TN |

**Step 1 — Count.** TP = 4 (patients 1, 2, 4, 5), FP = 2 (3, 6), FN = 2 (7, 10), TN = 4 (8, 9, 11, 12). Check: $4+2+2+4=12$.

| actual ↓ / predicted → | disease | no disease | total |
|---|---|---|---|
| disease | TP = 4 | FN = 2 | 6 |
| no disease | FP = 2 | TN = 4 | 6 |

**Step 2 — Metrics.** TPR = sensitivity = recall $=\frac{4}{6}=0.667$; specificity $=\frac46=0.667$; FPR $=\frac26=0.333$; precision $=\frac{4}{4+2}=0.667$; $F_1=\frac{2(4)}{2(4)+2+2}=\frac{8}{12}=0.667$; accuracy $=\frac{4+4}{12}=0.667$.
:::

## 1.1 Question types: working backwards and "what if"

The exam can give you **some** of the numbers and ask for the rest, or ask what one metric being extreme tells you. Every one of these is solved with the same three facts.

> **Notes wording** — “Sensitivity (also called true positive rate or recall) is a performance metric that measures a model’s ability to correctly identify all actual positive cases, calculated as the proportion of true positives among all real positives” (M1, footnote 137)

:::exam The three facts behind every reverse question
1. **Rows are fixed by reality.** Actual positives $P=TP+FN$; actual negatives $N=FP+TN$. Recall/sensitivity and FNR live in the **positive row**; specificity and FPR live in the **negative row**.
2. **Complements:** recall $+$ FNR $=1$; specificity $+$ FPR $=1$.
3. **Precision uses the predicted-positive column:** $TP/(TP+FP)$ — the only common metric that mixes both rows, so it depends on **prevalence**.
:::

### What an extreme value forces

| if… | then… | what it does **not** tell you |
|---|---|---|
| recall $=100\%$ | $FN=0$ (every real positive caught); FNR $=0$ | nothing about FP: precision and specificity can be anything |
| specificity $=100\%$ | $FP=0$, so FPR $=0$ and precision $=1$ (if $TP>0$) | nothing about FN: recall can be low |
| precision $=100\%$ | $FP=0$ (every flag is real) | recall can still be low |
| the model predicts **everyone positive** | recall $=1$, specificity $=0$, FPR $=1$, precision $=$ prevalence | — |
| the model predicts **everyone negative** | recall $=0$, specificity $=1$, $F_1=0$, precision undefined ($0/0$), accuracy $=$ share of negatives | — |
| recall $=$ precision $=100\%$ | $FP=FN=0$: a perfect classifier | — |

==A single extreme metric never describes the model==: recall 100% is trivially reached by flagging everyone.

:::example R1. Recall is 100% — fill in the rest
**Question.** Of 100 patients, 40 have the disease. The model's recall is 100% and it raises 60 alarms in total. Build the confusion matrix and find precision, specificity, FPR, accuracy and $F_1$.

**Step 1 — Positive row.** Recall $=1$ means $FN=0$, so $TP=40$.
**Step 2 — Predicted-positive column.** 60 alarms $=TP+FP$, so $FP=60-40=20$.
**Step 3 — Negative row.** 60 negatives, so $TN=60-20=40$.

| | predicted + | predicted − | total |
|---|---|---|---|
| actual + | TP = 40 | FN = 0 | 40 |
| actual − | FP = 20 | TN = 40 | 60 |

**Step 4 — Metrics.** Precision $=40/60=0.667$; specificity $=40/60=0.667$; FPR $=20/60=0.333$; accuracy $=(40+40)/100=0.80$; $F_1=\dfrac{2(0.667)(1)}{0.667+1}=0.80$.

**Interpretation.** Catching every case cost 20 false alarms. If the model flagged all 100, recall would still be 100% but precision would fall to $40/100=0.40$ (the prevalence) and specificity to 0.
:::

:::example R2. Build the matrix from N, prevalence, sensitivity and specificity
**Question.** 1,000 patients, prevalence 10%, sensitivity 0.90, specificity 0.80. Build the matrix and find precision, accuracy and $F_1$.

**Step 1 — Split by reality.** Positives $=0.10\times1000=100$; negatives $=900$.
**Step 2 — Positive row.** $TP=0.90\times100=90$; $FN=100-90=10$.
**Step 3 — Negative row.** $TN=0.80\times900=720$; $FP=900-720=180$.

| | predicted + | predicted − | total |
|---|---|---|---|
| actual + | 90 | 10 | 100 |
| actual − | 180 | 720 | 900 |

**Step 4 — Metrics.** Precision $=90/(90+180)=0.333$; accuracy $=(90+720)/1000=0.81$; $F_1=\dfrac{2(0.333)(0.9)}{0.333+0.9}=0.486$.

**Interpretation.** Good sensitivity and specificity, yet **two of every three alarms are false**, because negatives outnumber positives 9 to 1. !!High sensitivity and specificity do not guarantee high precision when prevalence is low.!!
:::

:::example R3. Same test, rarer disease — precision collapses
**Question.** Keep sensitivity 0.90 and specificity 0.80 but use 10,000 patients with prevalence 1%. What is the precision?

Positives $=100$: $TP=90$, $FN=10$. Negatives $=9{,}900$: $TN=0.8\times9900=7920$, $FP=1980$. Precision $=90/(90+1980)\approx0.043$.

Only about **4%** of alarms are real, although sensitivity and specificity did not change. Recall, specificity and FPR are computed **within a row**, so prevalence does not affect them; precision mixes rows, so it does.
:::

:::example R4. From precision and recall back to the counts
**Question.** A model has $TP=40$, precision $0.8$ and recall $0.5$. Find FP, FN and $F_1$.

- Precision $=\dfrac{TP}{TP+FP}$ → $0.8=\dfrac{40}{40+FP}$ → $40+FP=50$ → $FP=10$.
- Recall $=\dfrac{TP}{TP+FN}$ → $0.5=\dfrac{40}{40+FN}$ → $40+FN=80$ → $FN=40$.
- $F_1=\dfrac{2(0.8)(0.5)}{0.8+0.5}=\dfrac{0.8}{1.3}\approx0.615$ (check: $\dfrac{2(40)}{2(40)+10+40}=\dfrac{80}{130}$).

TN cannot be found without the total or the number of negatives.
:::

:::example R5. From accuracy and recall to the full matrix
**Question.** 200 cases, 50 actual positives, accuracy 0.85, recall 0.80. Find TP, FN, TN, FP, precision and specificity.

- Recall: $TP=0.8\times50=40$, $FN=10$.
- Accuracy: correct $=0.85\times200=170=TP+TN$, so $TN=170-40=130$.
- Negatives $=150$, so $FP=150-130=20$.
- Precision $=40/60=0.667$; specificity $=130/150=0.867$.
:::

:::example R6. The "always negative" model
**Question.** 1,000 transactions, 50 fraudulent. A model labels every transaction legitimate. Give accuracy, recall, specificity, precision and $F_1$.

$TP=0$, $FN=50$, $FP=0$, $TN=950$. Accuracy $=950/1000=0.95$; recall $=0$; specificity $=1$; precision $=0/0$, undefined; $F_1=0$. ==95% accuracy while catching no fraud at all== — the accuracy paradox.
:::

### What changes when the threshold moves

| lower the threshold $\tau$ (flag more) | raise the threshold (flag less) |
|---|---|
| TP ↑, FN ↓ → **recall ↑** | recall ↓ |
| FP ↑, TN ↓ → **specificity ↓, FPR ↑** | specificity ↑, FPR ↓ |
| precision usually ↓ (more false alarms) | precision usually ↑ |
| moves **up and right** along the ROC curve | moves down and left |

The ROC curve and AUROC do **not** change with the threshold; only the operating point on the curve does.

### Practice (answers hidden)

:::question R-P1. N = 400, prevalence 20%, sensitivity 0.90, specificity 0.8875. Build the matrix; give precision, accuracy and F1.
:::solution Answer
Positives 80: $TP=72$, $FN=8$. Negatives 320: $TN=0.8875\times320=284$, $FP=36$. Precision $=72/108=0.667$; accuracy $=(72+284)/400=0.89$; $F_1=2(0.667)(0.9)/(1.567)=0.766$.
:::
:::

:::question R-P2. 100 cases, 25 positive. The model flags everyone. Give recall, specificity, FPR, precision, accuracy and F1.
:::solution Answer
$TP=25$, $FN=0$, $FP=75$, $TN=0$. Recall $=1$; specificity $=0$; FPR $=1$; precision $=0.25$ (= prevalence); accuracy $=0.25$; $F_1=2(0.25)(1)/1.25=0.40$.
:::
:::

:::question R-P3. TP = 60, precision 0.75, recall 0.60. Find FP, FN and F1.
:::solution Answer
$FP=60/0.75-60=20$; $FN=60/0.6-60=40$; $F_1=\dfrac{2(60)}{2(60)+20+40}=\dfrac{120}{180}=0.667$.
:::
:::

:::question R-P4. Specificity is 100% and recall is 60% with 50 positives and 150 negatives. Fill the matrix and give precision and accuracy.
:::solution Answer
$FP=0$, $TN=150$; $TP=30$, $FN=20$. Precision $=30/30=1$; accuracy $=(30+150)/200=0.90$. Perfect precision, yet 20 cases missed.
:::
:::

## 2. ROC curve from a probability table

**Method:** for each threshold, classify, count TP and FP, then plot the point (FPR, TPR). Add $(0,0)$ (threshold above every score) and $(1,1)$ (threshold 0). ==Lowering the threshold moves you up and to the right.==

:::example Plotting the ROC for thresholds 0.9, 0.7, 0.5, 0.3, 0.1
**Question.** Using the 12 patients above (6 positives, 6 negatives), plot the ROC curve for $\tau\in\{0.9,0.7,0.5,0.3,0.1\}$ and estimate the AUROC.

**Step 1 — One row per threshold.**

| $\tau$ | TP | FN | FP | TN | TPR = TP/6 | FPR = FP/6 |
|---|---|---|---|---|---|---|
| above 0.95 | 0 | 6 | 0 | 6 | 0 | 0 |
| 0.9 | 1 | 5 | 0 | 6 | 0.167 | 0 |
| 0.7 | 3 | 3 | 1 | 5 | 0.5 | 0.167 |
| 0.5 | 4 | 2 | 2 | 4 | 0.667 | 0.333 |
| 0.3 | 5 | 1 | 4 | 2 | 0.833 | 0.667 |
| 0.1 | 6 | 0 | 5 | 1 | 1 | 0.833 |
| 0 | 6 | 0 | 6 | 0 | 1 | 1 |

**Step 2 — Plot the points and join them.**

<figure class="svgfig"><svg viewBox="0 0 360 360" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:360px;width:100%;height:auto;color:var(--ink)"><title>ROC curve for the 12-patient example</title><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="14" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="318" stroke="currentColor"/><text x="52" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="110.80000000000001" y1="314" x2="110.80000000000001" y2="318" stroke="currentColor"/><text x="110.80000000000001" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="169.60000000000002" y1="314" x2="169.60000000000002" y2="318" stroke="currentColor"/><text x="169.60000000000002" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="228.4" y1="314" x2="228.4" y2="318" stroke="currentColor"/><text x="228.4" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="287.20000000000005" y1="314" x2="287.20000000000005" y2="318" stroke="currentColor"/><text x="287.20000000000005" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="346" y1="314" x2="346" y2="318" stroke="currentColor"/><text x="346" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="48" y1="314" x2="52" y2="314" stroke="currentColor"/><text x="45" y="318" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="254.0" x2="52" y2="254.0" stroke="currentColor"/><text x="45" y="258.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="52" y1="254.0" x2="346" y2="254.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="194.0" x2="52" y2="194.0" stroke="currentColor"/><text x="45" y="198.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="52" y1="194.0" x2="346" y2="194.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="134.0" x2="52" y2="134.0" stroke="currentColor"/><text x="45" y="138.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="52" y1="134.0" x2="346" y2="134.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="74.0" x2="52" y2="74.0" stroke="currentColor"/><text x="45" y="78.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="52" y1="74.0" x2="346" y2="74.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="14" x2="52" y2="14" stroke="currentColor"/><text x="45" y="18" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="52" y1="14" x2="346" y2="14" stroke="currentColor" stroke-opacity="0.12"/><text x="199.0" y="348" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">False positive rate (1 − specificity)</text><text transform="translate(14,164.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">True positive rate (sensitivity)</text><line x1="52" y1="314" x2="346" y2="14" stroke="currentColor" stroke-dasharray="4 4" stroke-opacity="0.5"/><path d="M52.0,314.0 L52.0,264.0 L101.0,164.0 L150.0,114.0 L248.0,64.0 L297.0,14.0 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--accent)"/><circle cx="52.0" cy="314.0" r="3.6" style="fill:var(--accent)"/><circle cx="52.0" cy="264.0" r="3.6" style="fill:var(--accent)"/><circle cx="101.0" cy="164.0" r="3.6" style="fill:var(--accent)"/><circle cx="150.0" cy="114.0" r="3.6" style="fill:var(--accent)"/><circle cx="248.0" cy="64.0" r="3.6" style="fill:var(--accent)"/><circle cx="297.0" cy="14.0" r="3.6" style="fill:var(--accent)"/><circle cx="346.0" cy="14.0" r="3.6" style="fill:var(--accent)"/><text x="58.0" y="258.0" font-size="10.5" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">τ=0.9</text><text x="107.0" y="158.0" font-size="10.5" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">τ=0.7</text><text x="156.0" y="108.0" font-size="10.5" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">τ=0.5</text><text x="254.0" y="58.0" font-size="10.5" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">τ=0.3</text><text x="303.0" y="8.0" font-size="10.5" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">τ=0.1</text></svg></figure>

**Step 3 — Area by trapezoids.** Cut the area under the curve into vertical **strips**, one between each pair of neighbouring points. Each strip has a flat bottom, two vertical sides of heights $y_1$ and $y_2$ (the TPRs) and a slanted top, so it is a **trapezoid**:
$$
\text{strip area}=\underbrace{(x_2-x_1)}_{\text{width (change in FPR)}}\times\underbrace{\frac{y_1+y_2}{2}}_{\text{average height (TPR)}}
$$

| strip | from → to | width | average height | area |
|---|---|---|---|---|
| 1 | (0, 0) → (0, 0.167) | 0 | — | 0 (vertical jump) |
| 2 | (0, 0.167) → (0.167, 0.5) | 0.167 | $(0.167+0.5)/2=0.333$ | 0.056 |
| 3 | (0.167, 0.5) → (0.333, 0.667) | 0.167 | $(0.5+0.667)/2=0.583$ | 0.097 |
| 4 | (0.333, 0.667) → (0.667, 0.833) | 0.333 | $(0.667+0.833)/2=0.75$ | 0.250 |
| 5 | (0.667, 0.833) → (0.833, 1) | 0.167 | $(0.833+1)/2=0.917$ | 0.153 |
| 6 | (0.833, 1) → (1, 1) | 0.167 | $(1+1)/2=1$ | 0.167 |
| | | **sum = 1** | | **0.72** |

**Calculator shortcut:** with 6 negatives every FPR is a multiple of $\tfrac16$, so
$$
\text{AUC}=\frac{1}{6}\cdot\frac{1+3}{12}+\frac16\cdot\frac{3+4}{12}+\frac26\cdot\frac{4+5}{12}+\frac16\cdot\frac{5+6}{12}+\frac16\cdot\frac{6+6}{12}=\frac{52}{72}\approx0.722
$$
**Checks:** the widths add to 1; the answer lies between 0 and 1; a curve above the diagonal gives more than 0.5.

**Step 4 — The exact AUROC (0.78) by counting pairs.** AUROC is the probability that a randomly chosen **positive** case scores higher than a randomly chosen **negative** case. With 6 positives and 6 negatives there are $6\times6=36$ pairs; count the pairs the positive wins (a tie counts ½).

| positive score | negatives it beats (0.80, 0.55, 0.40, 0.30, 0.15, 0.05) | wins |
|---|---|---|
| 0.95 | all six | 6 |
| 0.85 | all six | 6 |
| 0.70 | 0.55, 0.40, 0.30, 0.15, 0.05 | 5 |
| 0.65 | 0.55, 0.40, 0.30, 0.15, 0.05 | 5 |
| 0.45 | 0.40, 0.30, 0.15, 0.05 | 4 |
| 0.25 | 0.15, 0.05 | 2 |
| | **total** | **28** |

$$
\text{AUROC}=\frac{28}{36}\approx0.78
$$
This equals the trapezoid area when **every** score is used as a threshold. ==With only a few thresholds, the curve skips corners and the trapezoids slightly underestimate the area== (0.72 here). In the exam, use the thresholds you are given.

**Interpretation.** AUROC ≈ 0.72–0.78: moderate **discrimination** — a randomly chosen patient with the disease gets a higher score than a randomly chosen healthy one about three times in four.
:::

## 3. Analysing ROC curves

<figure class="svgfig"><svg viewBox="0 0 360 360" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:360px;width:100%;height:auto;color:var(--ink)"><title>Four ROC curves</title><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="14" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="318" stroke="currentColor"/><text x="52" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="110.80000000000001" y1="314" x2="110.80000000000001" y2="318" stroke="currentColor"/><text x="110.80000000000001" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="169.60000000000002" y1="314" x2="169.60000000000002" y2="318" stroke="currentColor"/><text x="169.60000000000002" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="228.4" y1="314" x2="228.4" y2="318" stroke="currentColor"/><text x="228.4" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="287.20000000000005" y1="314" x2="287.20000000000005" y2="318" stroke="currentColor"/><text x="287.20000000000005" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="346" y1="314" x2="346" y2="318" stroke="currentColor"/><text x="346" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="48" y1="314" x2="52" y2="314" stroke="currentColor"/><text x="45" y="318" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="254.0" x2="52" y2="254.0" stroke="currentColor"/><text x="45" y="258.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="52" y1="254.0" x2="346" y2="254.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="194.0" x2="52" y2="194.0" stroke="currentColor"/><text x="45" y="198.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="52" y1="194.0" x2="346" y2="194.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="134.0" x2="52" y2="134.0" stroke="currentColor"/><text x="45" y="138.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="52" y1="134.0" x2="346" y2="134.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="74.0" x2="52" y2="74.0" stroke="currentColor"/><text x="45" y="78.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="52" y1="74.0" x2="346" y2="74.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="14" x2="52" y2="14" stroke="currentColor"/><text x="45" y="18" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="52" y1="14" x2="346" y2="14" stroke="currentColor" stroke-opacity="0.12"/><text x="199.0" y="348" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">False positive rate (1 − specificity)</text><text transform="translate(14,164.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">True positive rate (sensitivity)</text><line x1="52" y1="314" x2="346" y2="14" stroke="currentColor" stroke-dasharray="4 4" stroke-opacity="0.5"/><path d="M52.0,314.0 L59.4,114.9 L66.7,98.9 L74.0,89.0 L81.4,81.7 L88.8,75.9 L96.1,71.0 L103.4,66.8 L110.8,63.1 L118.2,59.8 L125.5,56.8 L132.9,54.1 L140.2,51.6 L147.6,49.2 L154.9,47.0 L162.2,45.0 L169.6,43.0 L176.9,41.2 L184.3,39.5 L191.7,37.8 L199.0,36.2 L206.3,34.7 L213.7,33.3 L221.0,31.9 L228.4,30.6 L235.8,29.3 L243.1,28.0 L250.5,26.8 L257.8,25.7 L265.1,24.5 L272.5,23.4 L279.9,22.4 L287.2,21.3 L294.5,20.3 L301.9,19.4 L309.2,18.4 L316.6,17.5 L323.9,16.6 L331.3,15.7 L338.6,14.8 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--accent)"/><line x1="213.70000000000002" y1="224.0" x2="235.70000000000002" y2="224.0" stroke-width="2.4" style="stroke:var(--accent)"/><text x="241.70000000000002" y="228.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">A (AUC ≈ 0.90)</text><path d="M52.0,314.0 L59.4,226.3 L66.7,203.5 L74.0,187.5 L81.4,174.8 L88.8,164.0 L96.1,154.6 L103.4,146.2 L110.8,138.6 L118.2,131.5 L125.5,125.0 L132.9,118.9 L140.2,113.2 L147.6,107.7 L154.9,102.6 L162.2,97.7 L169.6,93.0 L176.9,88.4 L184.3,84.1 L191.7,79.9 L199.0,75.9 L206.3,72.0 L213.7,68.2 L221.0,64.5 L228.4,61.0 L235.8,57.5 L243.1,54.1 L250.5,50.8 L257.8,47.6 L265.1,44.5 L272.5,41.4 L279.9,38.4 L287.2,35.5 L294.5,32.6 L301.9,29.8 L309.2,27.1 L316.6,24.4 L323.9,21.7 L331.3,19.1 L338.6,16.5 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--def)"/><line x1="213.70000000000002" y1="248.0" x2="235.70000000000002" y2="248.0" stroke-width="2.4" style="stroke:var(--def)"/><text x="241.70000000000002" y="252.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">B (AUC ≈ 0.75)</text><path d="M52.0,314.0 L346.0,14.0" fill="none" stroke-width="2.4" stroke-dasharray="7 4" style="stroke:var(--ex)"/><line x1="213.70000000000002" y1="272.0" x2="235.70000000000002" y2="272.0" stroke-width="2.4" stroke-dasharray="7 4" style="stroke:var(--ex)"/><text x="241.70000000000002" y="276.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">C (AUC = 0.50)</text><path d="M52.0,314.0 L59.4,313.9 L66.7,313.7 L74.0,313.3 L81.4,312.6 L88.8,311.7 L96.1,310.4 L103.4,308.9 L110.8,307.0 L118.2,304.8 L125.5,302.2 L132.9,299.3 L140.2,296.0 L147.6,292.3 L154.9,288.2 L162.2,283.7 L169.6,278.7 L176.9,273.4 L184.3,267.6 L191.7,261.3 L199.0,254.6 L206.3,247.4 L213.7,239.8 L221.0,231.7 L228.4,223.1 L235.8,214.0 L243.1,204.4 L250.5,194.2 L257.8,183.6 L265.1,172.5 L272.5,160.8 L279.9,148.6 L287.2,135.9 L294.5,122.6 L301.9,108.8 L309.2,94.4 L316.6,79.5 L323.9,64.0 L331.3,47.9 L338.6,31.2 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--warn)"/><line x1="213.70000000000002" y1="296.0" x2="235.70000000000002" y2="296.0" stroke-width="2.4" style="stroke:var(--warn)"/><text x="241.70000000000002" y="300.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">D (AUC ≈ 0.30)</text></svg></figure>

| curve | AUROC | reading |
|---|---|---|
| A | ≈ 0.90 | bows strongly to the top-left: **best discrimination** |
| B | ≈ 0.75 | useful but weaker |
| C | 0.50 | the diagonal: **no better than chance** |
| D | ≈ 0.30 | below the diagonal: worse than chance — the scores are probably **reversed** (flipping them gives 0.70) |

- **Perfect** classifier: passes through $(0,1)$, AUROC = 1.
- Moving **along** a curve is the threshold **trade-off**: more sensitivity costs more false positives. The best point depends on error costs and capacity, not on AUC.

<figure class="svgfig"><svg viewBox="0 0 360 360" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:360px;width:100%;height:auto;color:var(--ink)"><title>Two crossing ROC curves</title><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="14" stroke="currentColor"/><line x1="52" y1="314" x2="52" y2="318" stroke="currentColor"/><text x="52" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="110.80000000000001" y1="314" x2="110.80000000000001" y2="318" stroke="currentColor"/><text x="110.80000000000001" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="169.60000000000002" y1="314" x2="169.60000000000002" y2="318" stroke="currentColor"/><text x="169.60000000000002" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="228.4" y1="314" x2="228.4" y2="318" stroke="currentColor"/><text x="228.4" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="287.20000000000005" y1="314" x2="287.20000000000005" y2="318" stroke="currentColor"/><text x="287.20000000000005" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="346" y1="314" x2="346" y2="318" stroke="currentColor"/><text x="346" y="330" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="48" y1="314" x2="52" y2="314" stroke="currentColor"/><text x="45" y="318" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="52" y1="314" x2="346" y2="314" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="254.0" x2="52" y2="254.0" stroke="currentColor"/><text x="45" y="258.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="52" y1="254.0" x2="346" y2="254.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="194.0" x2="52" y2="194.0" stroke="currentColor"/><text x="45" y="198.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="52" y1="194.0" x2="346" y2="194.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="134.0" x2="52" y2="134.0" stroke="currentColor"/><text x="45" y="138.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="52" y1="134.0" x2="346" y2="134.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="74.0" x2="52" y2="74.0" stroke="currentColor"/><text x="45" y="78.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="52" y1="74.0" x2="346" y2="74.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="48" y1="14" x2="52" y2="14" stroke="currentColor"/><text x="45" y="18" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="52" y1="14" x2="346" y2="14" stroke="currentColor" stroke-opacity="0.12"/><text x="199.0" y="348" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">False positive rate (1 − specificity)</text><text transform="translate(14,164.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">True positive rate (sensitivity)</text><line x1="52" y1="314" x2="346" y2="14" stroke="currentColor" stroke-dasharray="4 4" stroke-opacity="0.5"/><path d="M52.0,314.0 L66.7,149.0 L81.4,110.0 L110.8,86.0 L169.6,56.0 L228.4,38.0 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--accent)"/><line x1="213.70000000000002" y1="224.0" x2="235.70000000000002" y2="224.0" stroke-width="2.4" style="stroke:var(--accent)"/><text x="241.70000000000002" y="228.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Model P</text><path d="M52.0,314.0 L66.7,239.0 L81.4,179.0 L110.8,104.0 L169.6,35.0 L228.4,20.0 L346.0,14.0" fill="none" stroke-width="2.4" style="stroke:var(--def)"/><line x1="213.70000000000002" y1="248.0" x2="235.70000000000002" y2="248.0" stroke-width="2.4" style="stroke:var(--def)"/><text x="241.70000000000002" y="252.0" font-size="11" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Model Q</text></svg></figure>

**Crossing curves:** P is better at low FPR (high-specificity screening, few false alarms tolerated); Q is better at high sensitivity. Equal or similar AUCs can hide this, so ==choose by the operating region that matters, not only by AUROC==. AUROC measures ranking only, not calibration.

## 3.1 ROC question types

:::exam The facts behind ROC questions
- A ROC point is $(\text{FPR},\ \text{TPR})$ for **one** threshold. Multiply back: $TP=\text{TPR}\times P$, $FP=\text{FPR}\times N$.
- ROC uses rates **within rows**, so it does **not** change with prevalence — but precision, alarm volume and accuracy do.
- AUROC = probability a random positive outscores a random negative. 1 perfect, 0.5 chance, below 0.5 scores reversed.
- The threshold chooses the **point**; it never changes the **curve** or the AUROC.
:::

:::example ROC-1. From a ROC point back to counts
**Question.** At threshold τ, a model sits at (FPR 0.2, TPR 0.8). The test set has 50 positives and 200 negatives. Give TP, FN, FP, TN, precision and accuracy.

$TP=0.8\times50=40$, $FN=10$; $FP=0.2\times200=40$, $TN=160$. Precision $=40/80=0.5$; accuracy $=200/250=0.80$. Half the alarms are false although the point looks good on the ROC plot — because negatives outnumber positives 4 to 1.
:::

:::example ROC-2. Choose a threshold under a constraint
**Question.** A clinic has 100 sick and 900 healthy patients a day and can review at most **120 alarms per day**. Which threshold should it use, and what are recall and precision?

| τ | FPR | TPR | alarms $=100\,\text{TPR}+900\,\text{FPR}$ | fits? |
|---|---|---|---|---|
| 0.8 | 0.02 | 0.40 | $40+18=58$ | yes |
| 0.6 | 0.05 | 0.65 | $65+45=110$ | **yes** |
| 0.4 | 0.12 | 0.85 | $85+108=193$ | no |
| 0.2 | 0.30 | 0.95 | $95+270=365$ | no |

Choose **τ = 0.6**: the lowest threshold within capacity, so the highest recall (0.65). Precision $=65/110=0.59$. ==The best threshold comes from costs and capacity, not from the ROC curve alone.==
:::

:::example ROC-3. "FPR must stay at or below 10%"
**Question.** For the 12-patient example, which listed threshold gives the highest TPR with FPR ≤ 0.10?
Points: τ 0.9 → (0, 0.167); τ 0.7 → (0.167, 0.5). Only τ = 0.9 keeps FPR ≤ 0.10, giving TPR 0.167. Loosening the constraint to FPR ≤ 0.2 allows τ = 0.7 and TPR 0.5.
:::

:::example ROC-4. Quick-fire interpretations
- **AUROC 0.5:** the curve lies on the diagonal — no better than random ranking.
- **AUROC 0.3:** worse than chance; reversing the scores gives 0.7. Check for a flipped label or sign.
- **AUROC 0.95 but badly calibrated:** ranking is excellent, but the probabilities cannot be read as risks; recalibrate (Platt).
- **Two curves cross:** neither model dominates; pick by the region that matters (low FPR for screening with few false alarms allowed, high TPR when misses are costly).
- **Same AUROC, different prevalence:** the curve is the same, but precision falls as the condition becomes rarer.
:::

:::question ROC-P1. At (FPR 0.1, TPR 0.7) with 30 positives and 270 negatives: TP, FP, precision?
:::solution Answer
$TP=21$, $FP=27$, precision $=21/48=0.44$.
:::
:::

:::question ROC-P2. True or false: lowering the threshold increases the AUROC.
:::solution Answer
**False.** It moves the operating point up and right along the same curve; the AUROC is unchanged.
:::
:::

## 4. Platt scaling (formula given)

$$
P(y=1\mid s)=\frac{1}{1+\exp(As+B)}
$$
$s$ is the classifier's raw score; $A$ and $B$ are fitted by logistic regression on a **validation** set (not the test set).

:::example Converting scores to probabilities
**Question.** With $A=-1.5$, $B=0.5$, convert scores $s=2$, $0$ and $-1$ to probabilities.

| $s$ | $As+B$ | $\exp(As+B)$ | $P=1/(1+\exp)$ |
|---|---|---|---|
| 2 | $-3+0.5=-2.5$ | 0.082 | 0.924 |
| 0 | $0+0.5=0.5$ | 1.649 | 0.378 |
| −1 | $1.5+0.5=2$ | 7.389 | 0.119 |

Because $A<0$, a higher score gives a higher probability. Notes' Example 54: $A=-1.3$, $B=0.4$, $s=1.6$ → $P\approx0.84$.
:::

## 5. Cohen's kappa (formula given)

$$
\kappa=\frac{P_o-P_e}{1-P_e},\qquad P_e=\sum_iP_{Ai}\times P_{Bi}
$$

:::example Two radiologists, 100 scans
**Question.** Both say abnormal: 40; A abnormal, B normal: 10; A normal, B abnormal: 5; both normal: 45. Find $\kappa$.

**Step 1.** $P_o=\frac{40+45}{100}=0.85$.
**Step 2.** A abnormal $=\frac{50}{100}=0.5$; B abnormal $=\frac{45}{100}=0.45$. $P_e=0.5(0.45)+0.5(0.55)=0.225+0.275=0.50$.
**Step 3.** $\kappa=\frac{0.85-0.50}{1-0.50}=0.70$: **substantial** agreement (Landis–Koch 0.61–0.80).
:::

Fleiss' κ and a 3-category Cohen example: [Quiz 2 numericals](quiz2-numericals.html#8-cohen-39-s-two-raters).

## 6. Descriptive statistics (no formulas given)

$$
\bar x=\frac{\sum x_i}{n},\quad s^2=\frac{\sum(x_i-\bar x)^2}{n-1},\quad s=\sqrt{s^2},\quad \text{SE}=\frac{s}{\sqrt n},\quad \text{position of }Q_p=1+(n-1)p\ (\text{Type 7}),\quad \text{IQR}=Q_3-Q_1
$$

:::example Ten recovery times
**Question.** Recovery times (days): $12,15,11,18,14,20,13,16,25,16$. Find the mean, median, variance, SD, SE, $Q_1$, $Q_2$, $Q_3$, IQR, the 90th percentile, and draw the boxplot.

**Step 1 — Sort.** $11,12,13,14,15,16,16,18,20,25$ ($n=10$).
**Step 2 — Mean.** $\bar x=160/10=16$. **Median:** average of the 5th and 6th: $(15+16)/2=15.5$.
**Step 3 — Variance and SD.** Deviations from 16: $-4,-1,-5,2,-2,4,-3,0,9,0$; squares $16,1,25,4,4,16,9,0,81,0$, sum $156$. $s^2=156/9=17.33$, $s=\sqrt{17.33}=4.16$.
**Step 4 — SE.** $\text{SE}=4.16/\sqrt{10}=4.16/3.162=1.32$. (SE measures the precision of the **mean**; SD measures the spread of the **data**.)
**Step 5 — Quartiles (Type 7).**
- $Q_1$: position $1+9(0.25)=3.25$ → $13+0.25(14-13)=13.25$.
- $Q_2$: position $5.5$ → $15+0.5(16-15)=15.5$.
- $Q_3$: position $7.75$ → $16+0.75(18-16)=17.5$.
- 90th percentile: position $1+9(0.9)=9.1$ → $20+0.1(25-20)=20.5$.

**Step 6 — IQR and fences.** IQR $=17.5-13.25=4.25$; fences $13.25-6.375=6.875$ and $17.5+6.375=23.875$. **25 is flagged.** The upper whisker ends at the largest value inside the fence, 20.

<figure class="svgfig"><svg viewBox="0 0 260 300" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:260px;width:100%;height:auto;color:var(--ink)"><title>Boxplot of the 10 recovery times</title><line x1="56" y1="256" x2="246" y2="256" stroke="currentColor"/><line x1="56" y1="256" x2="56" y2="14" stroke="currentColor"/><line x1="52" y1="256.0" x2="56" y2="256.0" stroke="currentColor"/><text x="49" y="260.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">8</text><line x1="56" y1="256.0" x2="246" y2="256.0" stroke="currentColor" stroke-opacity="0.12"/><line x1="52" y1="207.6" x2="56" y2="207.6" stroke="currentColor"/><text x="49" y="211.6" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">12</text><line x1="56" y1="207.6" x2="246" y2="207.6" stroke="currentColor" stroke-opacity="0.12"/><line x1="52" y1="159.2" x2="56" y2="159.2" stroke="currentColor"/><text x="49" y="163.2" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">16</text><line x1="56" y1="159.2" x2="246" y2="159.2" stroke="currentColor" stroke-opacity="0.12"/><line x1="52" y1="110.80000000000001" x2="56" y2="110.80000000000001" stroke="currentColor"/><text x="49" y="114.80000000000001" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">20</text><line x1="56" y1="110.80000000000001" x2="246" y2="110.80000000000001" stroke="currentColor" stroke-opacity="0.12"/><line x1="52" y1="62.400000000000006" x2="56" y2="62.400000000000006" stroke="currentColor"/><text x="49" y="66.4" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">24</text><line x1="56" y1="62.400000000000006" x2="246" y2="62.400000000000006" stroke="currentColor" stroke-opacity="0.12"/><line x1="52" y1="14.0" x2="56" y2="14.0" stroke="currentColor"/><text x="49" y="18.0" font-size="11" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">28</text><line x1="56" y1="14.0" x2="246" y2="14.0" stroke="currentColor" stroke-opacity="0.12"/><text x="151.0" y="290" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif"></text><text transform="translate(18,135.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Days</text><line x1="151.0" y1="219.7" x2="151.0" y2="192.475" stroke="currentColor"/><line x1="151.0" y1="141.05" x2="151.0" y2="110.80000000000001" stroke="currentColor"/><line x1="133.5" y1="219.7" x2="168.5" y2="219.7" stroke="currentColor"/><line x1="133.5" y1="110.80000000000001" x2="168.5" y2="110.80000000000001" stroke="currentColor"/><rect x="116.0" y="141.05" width="70" height="51.42499999999998" fill="currentColor" fill-opacity="0.08" stroke="currentColor"/><line x1="116.0" y1="165.25" x2="186.0" y2="165.25" stroke-width="2.6" style="stroke:var(--accent)"/><circle cx="151.0" cy="50.30000000000001" r="3.4" fill="none" stroke="currentColor"/><text x="151.0" y="274" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Recovery days</text></svg></figure>
:::

## 6.1 Descriptive statistics: "what if" questions

| change to the data | mean | median | SD / variance | IQR |
|---|---|---|---|---|
| add a constant $c$ to every value | $+c$ | $+c$ | **unchanged** | unchanged |
| multiply every value by $k>0$ | $\times k$ | $\times k$ | SD $\times k$, variance $\times k^2$ | $\times k$ |
| replace the largest value with a huge one | rises a lot | unchanged | rises a lot | usually unchanged |
| add values equal to the mean | unchanged | may move | SD shrinks | may change |

:::example D-1. The effect of one extreme value
**Question.** Data $2,4,6,8,10$. Find the mean, median, SD and IQR (Type 7). Then replace 10 with 100 and recompute.

**Original.** Mean $=30/5=6$; median $=6$; squared deviations $16,4,0,4,16$, sum $40$, $s^2=40/4=10$, $s=3.16$; $Q_1$ position $2$ → 4, $Q_3$ position $4$ → 8, IQR $=4$.
**With 100.** Mean $=120/5=24$; median $=6$; deviations from 24: $-22,-20,-18,-16,76$, squares sum $7240$, $s^2=1810$, $s=42.5$; $Q_1=4$, $Q_3=8$, IQR $=4$.

The mean quadruples and the SD grows thirteen-fold, while the **median and IQR do not move**: ==they are resistant to extreme values==.
:::

:::example D-2. Rescaling
**Question.** The same data in grams ($\times1000$) and shifted by $+5$. What happens?
$\times1000$: mean 6000, SD 3162, IQR 4000. $+5$: mean 11, median 11, **SD still 3.16**, IQR still 4. Shifting moves the centre, not the spread.
:::

:::example D-3. SE versus SD as $n$ changes
**Question.** $s=12$. Find the SE for $n=36$ and $n=144$.
$12/\sqrt{36}=2$; $12/\sqrt{144}=1$. **Four times the data halves the SE**; the SD of the data stays about 12. SE describes the precision of the mean, SD the spread of individuals.
:::

## 7. Confidence interval expression (leave $t^*$)

$$
\bar x\ \pm\ t^*_{1-\alpha/2,\ n-1}\times\frac{s}{\sqrt n}
$$
==The critical value multiplies the standard error==, never the mean or $s$ alone.

:::example Writing the interval
**Question.** Write the 95% CI for the mean recovery time above.

$$
16\ \pm\ t^*_{0.975,\ 9}\times\frac{4.16}{\sqrt{10}}=16\ \pm\ t^*_{0.975,9}\times1.32
$$
Leave $t^*$ unevaluated if told to. **Notes Q84** (normal critical value given): $72\pm1.96\times\frac{15}{\sqrt{100}}=72\pm2.94=[69.06,\ 74.94]$.
:::

## 7.1 Bootstrap confidence interval (percentile method)

**Idea:** we have one sample but want to know how much a statistic (mean, median…) would vary across samples. Resample the data **with replacement**, recompute the statistic each time, and use the spread of those values.

**Steps** (notes §3.7.5):
1. Draw a bootstrap sample of size $n$ **with replacement** from the data (some values repeat, some are left out).
2. Compute the statistic, $\hat\theta^{*(b)}$.
3. Repeat $B$ times; **sort** the $B$ values.
4. Percentile interval: $\big[Q_{\alpha/2}(\hat\theta^*),\ Q_{1-\alpha/2}(\hat\theta^*)\big]$ — for 95%, the 2.5th and 97.5th percentiles.
5. (Optional) **bootstrap SE** = the standard deviation of the $B$ values.

:::example Bootstrap CI for the median recovery time
**Question.** Recovery times (days) for 6 patients: $4,6,7,9,12,20$. Ten bootstrap samples were drawn with replacement (below). Compute each sample's median and mean, the 95% percentile bootstrap CI for the median, and the bootstrap SE of the mean.

**Step 1 — The original statistics.** Sorted data $4,6,7,9,12,20$: median $=(7+9)/2=8$; mean $=58/6=9.67$.

**Step 2 — Statistic for each bootstrap sample** (sort each sample, median = average of the 3rd and 4th values).

| $b$ | bootstrap sample (size 6, with replacement) | sorted | median | mean |
|---|---|---|---|---|
| 1 | 9, 12, 9, 9, 12, 12 | 9, 9, 9, 12, 12, 12 | 10.5 | 10.50 |
| 2 | 6, 6, 12, 9, 20, 12 | 6, 6, 9, 12, 12, 20 | 10.5 | 10.83 |
| 3 | 6, 4, 9, 7, 6, 4 | 4, 4, 6, 6, 7, 9 | 6.0 | 6.00 |
| 4 | 12, 20, 20, 4, 12, 9 | 4, 9, 12, 12, 20, 20 | 12.0 | 12.83 |
| 5 | 9, 20, 20, 12, 20, 6 | 6, 9, 12, 20, 20, 20 | 16.0 | 14.50 |
| 6 | 12, 4, 12, 4, 4, 4 | 4, 4, 4, 4, 12, 12 | 4.0 | 6.67 |
| 7 | 6, 6, 12, 4, 9, 7 | 4, 6, 6, 7, 9, 12 | 6.5 | 7.33 |
| 8 | 9, 12, 6, 12, 6, 20 | 6, 6, 9, 12, 12, 20 | 10.5 | 10.83 |
| 9 | 7, 9, 4, 20, 4, 9 | 4, 4, 7, 9, 9, 20 | 8.0 | 8.83 |
| 10 | 20, 7, 9, 12, 4, 20 | 4, 7, 9, 12, 20, 20 | 10.5 | 12.00 |

**Step 3 — Sort the 10 bootstrap medians.** $4.0,\ 6.0,\ 6.5,\ 8.0,\ 10.5,\ 10.5,\ 10.5,\ 10.5,\ 12.0,\ 16.0$.

**Step 4 — Percentiles (Type 7, $B=10$).**
- 2.5th percentile: position $1+9(0.025)=1.225$ → $4.0+0.225(6.0-4.0)=4.45$.
- 97.5th percentile: position $1+9(0.975)=9.775$ → $12.0+0.775(16.0-12.0)=15.1$.

**95% percentile bootstrap CI for the median: $[4.45,\ 15.1]$ days.**

**Step 5 — Bootstrap SE of the mean.** The 10 bootstrap means have SD $\approx2.78$ (compare the formula $s/\sqrt n=2.35$).

**Interpretation.** The interval is wide because $n=6$ and $B=10$; in practice $B$ is 1,000 or more. ==The bootstrap quantifies sampling uncertainty from the data; it cannot remove bias.== If records were clustered (several per patient), resample **patients**, not records.
:::

:::warn Common mistakes
- Resampling **without** replacement (you just get the original data back, reordered).
- Forgetting to **sort** the bootstrap statistics before taking percentiles.
- Using the wrong tails: 95% needs the 2.5th and 97.5th percentiles, 90% the 5th and 95th.
- Resampling individual rows when observations are dependent (patients, schools, time series — use the right unit or a block bootstrap).
:::

## 7.2 Confidence interval and bootstrap question types

:::example CI-1. What happens to the width?
| change | width | why |
|---|---|---|
| 90% → 99% confidence | wider | larger critical value $t^*$ |
| $n$ quadruples | halves | $\text{SE}=s/\sqrt n$ |
| more variable data ($s$ doubles) | doubles | SE doubles |
| correlated rows treated as independent | **too narrow** | effective $n$ is smaller than the row count |
| biased sample, huge $n$ | very narrow around the **wrong** value | precision does not imply validity |
:::

:::example CI-2. True or false: interpreting a 95% CI of [48, 52]
- "There is a 95% probability the true mean is in [48, 52]." **False** (frequentist): the parameter is fixed; the 95% refers to the procedure.
- "If we repeated the sampling many times, about 95% of such intervals would contain the true mean." **True.**
- "95% of individual values lie between 48 and 52." **False**: the CI is about the mean, not individuals.
- "A 99% CI from the same data would be narrower." **False**: wider.
:::

:::example CI-3. Reading a test result from a CI
**Question.** A 95% CI for a mean difference (new − old) is [0.4, 3.1]. Another study gives [−0.5, 2.0]. What do they say about $H_0$: difference = 0 at $\alpha=0.05$?
The first **excludes 0** → reject $H_0$; the second **includes 0** → fail to reject. ==A 95% CI that excludes the null value corresponds to rejecting at the 5% level== (two-sided).
:::

:::example CI-4. Bootstrap quick checks
- Resample **with** replacement, same size $n$.
- 95% percentile CI = 2.5th and 97.5th percentiles of the **sorted** bootstrap statistics; 90% = 5th and 95th.
- Patients with many records → resample **patients**; time series → **block** bootstrap.
- A bootstrap from a biased sample is still biased.
:::

## 8. Hypotheses, p-values and the conclusion

**Template:** "$H_0$: [no effect / no difference / parameter equals reference]; $H_1$: [difference, or a stated direction]." Reasoning: $H_0$ is the **reference condition** we test against; the direction goes in $H_1$ only if fixed in advance.

| scenario | $H_0$ | $H_1$ |
|---|---|---|
| does a new drug change mean blood pressure? | $\mu_{\text{new}}=\mu_{\text{old}}$ | $\mu_{\text{new}}\neq\mu_{\text{old}}$ |
| bottles should hold 500 mL | $\mu=500$ | $\mu\neq500$ |
| does the new model raise conversion? (prespecified direction) | $p_B=p_A$ | $p_B>p_A$ |
| are study time and score correlated? | $\rho=0$ | $\rho\neq0$ |

**Decision and conclusion** (at $\alpha=0.05$):
- $p=0.012\le0.05$ → **reject $H_0$**: "there is statistically significant evidence at the 5% level that [the means differ]".
- $p=0.18>0.05$ → **fail to reject $H_0$**: "there is insufficient evidence to reject $H_0$ at the 5% level". !!Never write "we accept/prove $H_0$".!!

## 8.1 Hypothesis-testing question types

:::example H-1. Decide and conclude
| $p$ | $\alpha$ | decision | conclusion sentence |
|---|---|---|---|
| 0.003 | 0.05 | reject $H_0$ | statistically significant evidence at the 5% level that … |
| 0.04 | 0.05 | reject $H_0$ | significant at 5% |
| 0.04 | 0.01 | fail to reject | insufficient evidence at the 1% level |
| 0.20 | 0.05 | fail to reject | insufficient evidence to reject $H_0$ at the 5% level — **not** "$H_0$ is true" |

The same $p$ can lead to different decisions at different $\alpha$; that is why $\alpha$ is fixed **before** the analysis.
:::

:::example H-2. Which error is it, and what is its cost?
**Question.** For each, name the error type.
1. $H_0$: the drug has no effect. The study finds an effect, but the drug truly does nothing. → **Type I** (false positive): an ineffective drug is approved.
2. $H_0$: the machine is centred at 500 mL. It is off-centre, but the test does not detect it. → **Type II** (false negative): defective bottles keep shipping.
3. $H_0$: the transaction is legitimate. A legitimate transaction is blocked. → **Type I**: an annoyed customer.
4. $H_0$: the patient is healthy. A sick patient is cleared. → **Type II**: a missed diagnosis.
:::

:::example H-3. One-sided or two-sided?
- "Does the new method **change** the mean score?" → two-sided, $H_1:\mu\neq\mu_0$.
- "Does the new drug **lower** blood pressure?" (stated in advance) → one-sided, $H_1:\mu_{\text{new}}<\mu_{\text{old}}$.
- !!Switching to one-sided after seeing the data is $p$-hacking!! (§3.10.1).
:::

:::example H-4. What changes power?
| change | power | Type II error $\beta$ |
|---|---|---|
| larger sample | ↑ | ↓ |
| larger true effect | ↑ | ↓ |
| more variable data | ↓ | ↑ |
| stricter $\alpha$ (0.05 → 0.01) | ↓ | ↑ (fewer Type I errors) |
| noisier measurement | ↓ | ↑ |

**Numerical:** $\beta=0.25$ → power $=0.75$; a study with power 0.60 misses a real effect of that size 40% of the time.
:::

:::example H-5. True or false about $p=0.03$
- "3% chance $H_0$ is true." **False.**
- "If $H_0$ and the model were true, results at least this extreme would occur 3% of the time." **True.**
- "The effect is large." **False** — need the effect size.
- "With $n=10^6$, $p<0.001$ proves the effect matters." **False** — tiny effects become significant with huge $n$.
- "A non-significant result proves no effect." **False** — it may be low power.
:::

:::question H-P1. $H_0$: a new website layout does not change the conversion rate. Write $H_1$, then the conclusion for $p=0.07$ at $\alpha=0.05$.
:::solution Answer
$H_1$: the conversion rate differs (two-sided). $0.07>0.05$ → fail to reject: insufficient evidence at the 5% level that the layout changes conversion — not proof that it has no effect.
:::
:::

:::question H-P2. A spam filter tests $H_0$: "the email is legitimate". Which error is a real email sent to spam, and which is spam reaching the inbox?
:::solution Answer
Real email to spam = rejecting a true $H_0$ = **Type I**. Spam in the inbox = failing to reject a false $H_0$ = **Type II**.
:::
:::

## 8.2 Effect size calculations (§3.9.2)

Effect sizes say **how large** a difference or association is; a $p$-value does not. Notes' worked numbers:

:::example ES-1. Mean difference and standardized mean difference
**Question.** Mean recovery is 8 days with a new treatment ($n_1=20$, $s_1=4$) and 10 days with the old ($n_2=30$, $s_2=5$). Find the mean difference, the pooled SD and $d$.

- Mean difference: $\Delta=\bar x_1-\bar x_2=8-10=-2$ days (the new group recovers 2 days sooner).
- Pooled SD: $s_{\text{pooled}}=\sqrt{\dfrac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}}=\sqrt{\dfrac{19(16)+29(25)}{48}}=\sqrt{\dfrac{304+725}{48}}=\sqrt{21.44}\approx4.63$.
- Standardized: $d=\dfrac{-2}{4.63}\approx-0.43$ — the difference is about 0.43 within-group SDs.
:::

:::example ES-2. Risk difference, risk ratio and odds ratio
**Question.** An adverse event occurs in 8% of a treatment group and 12% of a comparison group. Compute RD, RR and OR.

- **Risk difference:** $0.08-0.12=-0.04$ → an **absolute** risk reduction of 4 percentage points.
- **Risk ratio:** $0.08/0.12\approx0.67$ → the treatment group's risk is about two-thirds of the comparison group's.
- **Odds ratio:** odds $=p/(1-p)$: $0.08/0.92=0.0870$ and $0.12/0.88=0.1364$; $\text{OR}=0.0870/0.1364\approx0.64$.

The OR is close to the RR when the outcome is rare; report the absolute RD too, because "33% lower risk" sounds bigger than "4 points".
:::

:::question ES-P1. Conversion is 12% with a new system and 10% with the old (S5). Give RD, RR and OR.
:::solution Answer
RD $=0.02$ (2 points); RR $=1.2$ (20% relative increase); OR $=\dfrac{0.12/0.88}{0.10/0.90}=\dfrac{0.1364}{0.1111}\approx1.23$.
:::
:::

## 9. Type I error from a confusion matrix

Treat each case as a test of $H_0$: "no disease". Then **rejecting $H_0$ = predicting disease**.

| | $H_0$ true (no disease) | $H_1$ true (disease) |
|---|---|---|
| reject $H_0$ (predict disease) | **FP = Type I error** | TP |
| do not reject (predict healthy) | TN | **FN = Type II error** |

$$
\alpha\approx\frac{FP}{FP+TN}=\text{FPR}=1-\text{specificity},\qquad \beta\approx\frac{FN}{FN+TP},\qquad \text{power}=1-\beta=\text{TPR}
$$

:::example Error rates from a screening matrix
**Question.** TP = 45, FN = 15, FP = 30, TN = 210. Estimate the Type I error rate, the Type II error rate and the power.

$\alpha=\frac{30}{30+210}=\frac{30}{240}=0.125$; $\beta=\frac{15}{15+45}=\frac{15}{60}=0.25$; power $=1-0.25=0.75$ (= sensitivity). ==Type I is computed over the actual negatives only==, not over all 300 cases.
:::

## 10. Multiple testing: Bonferroni and FDR

$P(\text{at least one false positive among }m\text{ true nulls})=1-(1-\alpha)^m$: $m=10\to0.40$; $m=20\to0.64$.

**Bonferroni:** reject if $p\le\alpha/m$. **Benjamini–Hochberg (FDR $q$):** sort, find the **largest** $k$ with $p_{(k)}\le\frac kmq$, reject $p_{(1)},\dots,p_{(k)}$.

:::example 10 hypotheses where the "largest k" rule matters
**Question.** $p$-values (sorted): $0.001,0.006,0.016,0.019,0.024,0.040,0.060,0.200,0.500,0.800$. Which nulls are rejected with Bonferroni ($\alpha=0.05$) and with BH ($q=0.05$)?

**Bonferroni:** $0.05/10=0.005$ → reject only $p=0.001$ (1 hypothesis).

**BH:** threshold $\frac{k}{10}(0.05)=0.005k$.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $p_{(k)}$ | 0.001 | 0.006 | 0.016 | 0.019 | 0.024 | 0.040 | 0.060 | 0.200 | 0.500 | 0.800 |
| $0.005k$ | 0.005 | 0.010 | 0.015 | 0.020 | 0.025 | 0.030 | 0.035 | 0.040 | 0.045 | 0.050 |
| $p_{(k)}\le0.005k$? | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |

Largest $k$ that passes is **5**, so reject the first **five**: $0.001,0.006,0.016,0.019,0.024$. !!$p_{(3)}=0.016$ fails its own check but is still rejected, because a later $k$ passes!! — do not stop at the first failure.

**Comparison:** Bonferroni 1 rejection vs BH 5: BH has more power; Bonferroni controls any false positive.
:::

Notes' Example 130 ($0.001,0.008,0.012,0.020,\dots$): largest $k=4$, reject four.

## 10.1 Multiple-testing question types

:::example M-1. Expected false positives and family-wise risk
**Question.** 20 hypotheses, all truly null, each tested at $\alpha=0.05$. Expected number of false positives? Probability of at least one?
Expected $=20\times0.05=1$. $P(\ge1)=1-0.95^{20}\approx0.64$. With Bonferroni each test uses $0.05/20=0.0025$.
:::

:::example M-2. Same data, different procedures
**Question.** $p$-values $0.004, 0.010, 0.030, 0.045$ ($m=4$, level 0.05). Which are rejected with no correction, Bonferroni, and BH?
- **No correction:** all four ($\le0.05$).
- **Bonferroni** ($0.05/4=0.0125$): $0.004$, $0.010$.
- **BH** (thresholds $0.0125, 0.025, 0.0375, 0.05$): $0.004\le0.0125$ ✓, $0.010\le0.025$ ✓, $0.030\le0.0375$ ✓, $0.045\le0.05$ ✓ → largest $k=4$ → all four.
BH rejects more than Bonferroni because it controls the **proportion** of false discoveries, not the chance of any.
:::

:::example M-3. "Adding hypotheses" questions
- More tests → Bonferroni threshold $\alpha/m$ shrinks → each test is harder to pass (lower power).
- In BH, a hypothesis that fails its own threshold is still rejected if a **later** rank passes.
- Reporting only the significant results of many tests hides the multiplicity: report all tests.
:::

## 11. Practice (answers hidden)

:::question P1. Probabilities for 10 cases (actual, p): (1, 0.92), (0, 0.81), (1, 0.77), (1, 0.64), (0, 0.58), (1, 0.49), (0, 0.35), (0, 0.28), (1, 0.22), (0, 0.10). At τ = 0.5 build the confusion matrix and compute precision, recall, specificity, F1 and accuracy. Then give the ROC points for τ = 0.8, 0.6, 0.4, 0.2.
:::solution Answer
τ = 0.5: predicted positive = 0.92, 0.81, 0.77, 0.64, 0.58 → TP = 3, FP = 2, FN = 2, TN = 3. Precision $3/5=0.6$, recall $3/5=0.6$, specificity $3/5=0.6$, $F_1=0.6$, accuracy $6/10=0.6$.
ROC (FPR, TPR): τ 0.8 → (0.2, 0.2); 0.6 → (0.2, 0.6); 0.4 → (0.4, 0.8); 0.2 → (0.8, 1.0); plus (0, 0) and (1, 1). Trapezoid AUC $=0.72$.
:::
:::

:::question P2. Data: 8, 11, 9, 14, 10, 12, 30, 9, 13, 10, 11, 15. Find mean, median, SD, SE, Q1, Q3, IQR and the fences.
:::solution Answer
Sorted: 8, 9, 9, 10, 10, 11, 11, 12, 13, 14, 15, 30. Mean $=152/12=12.67$; median $=(11+11)/2=11$. Sum of squared deviations $=376.67$, $s^2=376.67/11=34.24$, $s=5.85$, SE $=5.85/\sqrt{12}=1.69$. Type 7: $Q_1$ position 3.75 → $9+0.75(1)=9.75$; $Q_3$ position 9.25 → $13+0.25(1)=13.25$. IQR $=3.5$; fences $4.5$ and $18.5$ → **30 is flagged**.
:::
:::

:::question P3. p-values: 0.003, 0.012, 0.004, 0.041, 0.027, 0.090, 0.019, 0.300, 0.008, 0.650. Apply Bonferroni and BH at 0.05.
:::solution Answer
Bonferroni ($0.005$): reject 0.003, 0.004. BH: sorted $0.003,0.004,0.008,0.012,0.019,0.027,0.041,0.090,0.300,0.650$ vs $0.005k$: passes for $k=1$–$6$ (0.027 ≤ 0.030), fails at $k=7$ (0.041 > 0.035) and beyond → reject **six**: 0.003, 0.004, 0.008, 0.012, 0.019, 0.027.
:::
:::

:::question P4. Two raters: both yes 52, A yes/B no 8, A no/B yes 12, both no 28 (κ formula given). Find κ.
:::solution Answer
$P_o=(52+28)/100=0.80$. A yes $=0.60$, B yes $=0.64$. $P_e=0.6(0.64)+0.4(0.36)=0.384+0.144=0.528$. $\kappa=(0.80-0.528)/(1-0.528)=0.272/0.472\approx0.58$: **moderate**.
:::
:::

:::question P5. Platt with A = −1.2, B = 0.3. Find P for scores 2.5, 0 and −1.5.
:::solution Answer
$s=2.5$: $As+B=-2.7$, $P=1/(1+e^{-2.7})=0.937$. $s=0$: $0.3$, $P=1/(1+1.350)=0.426$. $s=-1.5$: $2.1$, $P=1/(1+8.166)=0.109$.
:::
:::

:::question P6. Bootstrap medians from B = 10 resamples: 12, 9, 15, 11, 10, 14, 9, 13, 11, 18. Give the 90% percentile bootstrap CI for the median (Type 7).
:::solution Answer
Sorted: 9, 9, 10, 11, 11, 12, 13, 14, 15, 18. 5th percentile: position $1+9(0.05)=1.45$ → $9+0.45(9-9)=9$. 95th percentile: position $1+9(0.95)=9.55$ → $15+0.55(18-15)=16.65$. **90% CI: [9, 16.65].**
:::
:::
