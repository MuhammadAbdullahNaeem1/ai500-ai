# Final numericals — confusion matrix to FDR

Every calculation on the final-exam syllabus, worked step by step. **No formulas are provided** for the confusion-matrix metrics, descriptive statistics and quantiles; formulas **are provided** for Platt scaling, Cohen's $\kappa$ and the basic FDR rule. All numbers were checked by computer.

**Everything you need is on this page:** every method is explained here, with a diagram for each idea, so you never have to leave mid-question. The links below are optional background.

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

<figure class="svgfig"><svg viewBox="0 0 540 310" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Which cells each metric uses</title><rect x="120" y="50" width="110" height="80" style="fill:var(--ex)" fill-opacity=".13" stroke="currentColor" stroke-opacity=".5"/><text x="175.0" y="88.0" font-size="20" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">TP</text><text x="175.0" y="108.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">hit</text><rect x="230" y="50" width="110" height="80" style="fill:var(--warn)" fill-opacity=".13" stroke="currentColor" stroke-opacity=".5"/><text x="285.0" y="88.0" font-size="20" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">FN</text><text x="285.0" y="108.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">miss</text><rect x="120" y="130" width="110" height="80" style="fill:var(--warn)" fill-opacity=".13" stroke="currentColor" stroke-opacity=".5"/><text x="175.0" y="168.0" font-size="20" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">FP</text><text x="175.0" y="188.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">false alarm</text><rect x="230" y="130" width="110" height="80" style="fill:var(--ex)" fill-opacity=".13" stroke="currentColor" stroke-opacity=".5"/><text x="285.0" y="168.0" font-size="20" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">TN</text><text x="285.0" y="188.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">correct rejection</text><text x="175.0" y="40.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">predicted +</text><text x="285.0" y="40.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">predicted −</text><text x="112.0" y="94.0" font-size="11.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">actual +</text><text x="112.0" y="174.0" font-size="11.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">actual −</text><rect x="116" y="53" width="228" height="74" rx="8" fill="none" stroke-width="2.6" style="stroke:var(--def)"/><rect x="116" y="133" width="228" height="74" rx="8" fill="none" stroke-width="2.6" style="stroke:var(--thm)"/><rect x="124" y="46" width="102" height="168" rx="8" fill="none" stroke-width="2.6" stroke-dasharray="6 4" style="stroke:var(--accent)"/><text x="352.0" y="84.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Recall = TPR = sensitivity</text><text x="352.0" y="100.0" font-size="11" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">= TP ÷ (TP + FN)   ← one row</text><text x="352.0" y="160.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--thm)" font-family="ui-sans-serif,system-ui,sans-serif">Specificity = TN ÷ (TN + FP)</text><text x="352.0" y="176.0" font-size="11" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">FPR = FP ÷ (FP + TN)</text><text x="352.0" y="191.0" font-size="11" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">= 1 − specificity   ← one row</text><text x="175.0" y="234.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">Precision = TP ÷ (TP + FP)</text><text x="175.0" y="249.0" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">↑ one column (mixes both rows)</text><text x="230.0" y="274.0" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Accuracy = (TP + TN) ÷ N uses all four cells</text></svg><figcaption>Rows are fixed by reality, columns by the model. Recall and specificity each stay inside one row, so prevalence cannot change them; precision reads down a column, so it mixes positives and negatives and falls when the condition is rare.</figcaption></figure>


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
**Step 3 — Negative row.** Actual negatives $=100-40=60$ healthy patients. Each one is either flagged (FP) or not (TN), so $FP+TN=60$ and $TN=60-20=40$.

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

<figure class="svgfig"><svg viewBox="0 0 540 292" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Two score distributions and a threshold</title><path d="M40.0,220.0 L40.0,217.6 L43.8,217.1 L47.7,216.5 L51.5,215.8 L55.3,214.9 L59.2,213.9 L63.0,212.7 L66.8,211.3 L70.7,209.8 L74.5,208.0 L78.3,205.9 L82.2,203.6 L86.0,201.0 L89.8,198.1 L93.7,194.9 L97.5,191.3 L101.3,187.4 L105.2,183.2 L109.0,178.6 L112.8,173.6 L116.7,168.3 L120.5,162.6 L124.3,156.6 L128.2,150.4 L132.0,143.9 L135.8,137.2 L139.7,130.3 L143.5,123.4 L147.3,116.4 L151.2,109.4 L155.0,102.5 L158.8,95.8 L162.7,89.4 L166.5,83.3 L170.3,77.5 L174.2,72.3 L178.0,67.6 L181.8,63.5 L185.7,60.1 L189.5,57.3 L193.3,55.4 L197.2,54.2 L201.0,53.8 L204.8,54.2 L208.7,55.4 L212.5,57.3 L216.3,60.1 L220.2,63.5 L224.0,67.6 L227.8,72.3 L231.7,77.5 L235.5,83.3 L239.3,89.4 L243.2,95.8 L247.0,102.5 L250.8,109.4 L254.7,116.4 L258.5,123.4 L262.3,130.3 L266.2,137.2 L270.0,143.9 L270.0,220.0 Z" style="fill:var(--def)" fill-opacity="0.32" stroke="none"/><path d="M270.0,220.0 L270.0,143.9 L273.8,150.4 L277.7,156.6 L281.5,162.6 L285.3,168.3 L289.2,173.6 L293.0,178.6 L296.8,183.2 L300.7,187.4 L304.5,191.3 L308.3,194.9 L312.2,198.1 L316.0,201.0 L319.8,203.6 L323.7,205.9 L327.5,208.0 L331.3,209.8 L335.2,211.3 L339.0,212.7 L342.8,213.9 L346.7,214.9 L350.5,215.8 L354.3,216.5 L358.2,217.1 L362.0,217.6 L365.8,218.1 L369.7,218.4 L373.5,218.7 L377.3,219.0 L381.2,219.2 L385.0,219.4 L388.8,219.5 L392.7,219.6 L396.5,219.7 L400.3,219.8 L404.2,219.8 L408.0,219.9 L411.8,219.9 L415.7,219.9 L419.5,219.9 L423.3,220.0 L427.2,220.0 L431.0,220.0 L434.8,220.0 L438.7,220.0 L442.5,220.0 L446.3,220.0 L450.2,220.0 L454.0,220.0 L457.8,220.0 L461.7,220.0 L465.5,220.0 L469.3,220.0 L473.2,220.0 L477.0,220.0 L480.8,220.0 L484.7,220.0 L488.5,220.0 L492.3,220.0 L496.2,220.0 L500.0,220.0 L500.0,220.0 Z" style="fill:var(--warn)" fill-opacity="0.32" stroke="none"/><path d="M40.0,220.0 L40.0,220.0 L43.8,220.0 L47.7,220.0 L51.5,220.0 L55.3,220.0 L59.2,220.0 L63.0,220.0 L66.8,220.0 L70.7,220.0 L74.5,220.0 L78.3,220.0 L82.2,220.0 L86.0,220.0 L89.8,220.0 L93.7,220.0 L97.5,220.0 L101.3,220.0 L105.2,220.0 L109.0,220.0 L112.8,220.0 L116.7,220.0 L120.5,219.9 L124.3,219.9 L128.2,219.9 L132.0,219.9 L135.8,219.8 L139.7,219.8 L143.5,219.7 L147.3,219.6 L151.2,219.5 L155.0,219.4 L158.8,219.2 L162.7,219.0 L166.5,218.7 L170.3,218.4 L174.2,218.1 L178.0,217.6 L181.8,217.1 L185.7,216.5 L189.5,215.8 L193.3,214.9 L197.2,213.9 L201.0,212.7 L204.8,211.3 L208.7,209.8 L212.5,208.0 L216.3,205.9 L220.2,203.6 L224.0,201.0 L227.8,198.1 L231.7,194.9 L235.5,191.3 L239.3,187.4 L243.2,183.2 L247.0,178.6 L250.8,173.6 L254.7,168.3 L258.5,162.6 L262.3,156.6 L266.2,150.4 L270.0,143.9 L270.0,220.0 Z" style="fill:var(--thm)" fill-opacity="0.32" stroke="none"/><path d="M270.0,220.0 L270.0,143.9 L273.8,137.2 L277.7,130.3 L281.5,123.4 L285.3,116.4 L289.2,109.4 L293.0,102.5 L296.8,95.8 L300.7,89.4 L304.5,83.3 L308.3,77.5 L312.2,72.3 L316.0,67.6 L319.8,63.5 L323.7,60.1 L327.5,57.3 L331.3,55.4 L335.2,54.2 L339.0,53.8 L342.8,54.2 L346.7,55.4 L350.5,57.3 L354.3,60.1 L358.2,63.5 L362.0,67.6 L365.8,72.3 L369.7,77.5 L373.5,83.3 L377.3,89.4 L381.2,95.8 L385.0,102.5 L388.8,109.4 L392.7,116.4 L396.5,123.4 L400.3,130.3 L404.2,137.2 L408.0,143.9 L411.8,150.4 L415.7,156.6 L419.5,162.6 L423.3,168.3 L427.2,173.6 L431.0,178.6 L434.8,183.2 L438.7,187.4 L442.5,191.3 L446.3,194.9 L450.2,198.1 L454.0,201.0 L457.8,203.6 L461.7,205.9 L465.5,208.0 L469.3,209.8 L473.2,211.3 L477.0,212.7 L480.8,213.9 L484.7,214.9 L488.5,215.8 L492.3,216.5 L496.2,217.1 L500.0,217.6 L500.0,220.0 Z" style="fill:var(--ex)" fill-opacity="0.32" stroke="none"/><path d="M40.0,217.6 L42.3,217.3 L44.6,217.0 L46.9,216.6 L49.2,216.2 L51.5,215.8 L53.8,215.3 L56.1,214.7 L58.4,214.1 L60.7,213.4 L63.0,212.7 L65.3,211.9 L67.6,211.0 L69.9,210.1 L72.2,209.1 L74.5,208.0 L76.8,206.8 L79.1,205.5 L81.4,204.1 L83.7,202.6 L86.0,201.0 L88.3,199.3 L90.6,197.5 L92.9,195.6 L95.2,193.5 L97.5,191.3 L99.8,189.0 L102.1,186.6 L104.4,184.1 L106.7,181.4 L109.0,178.6 L111.3,175.6 L113.6,172.5 L115.9,169.3 L118.2,166.0 L120.5,162.6 L122.8,159.1 L125.1,155.4 L127.4,151.7 L129.7,147.8 L132.0,143.9 L134.3,139.9 L136.6,135.8 L138.9,131.7 L141.2,127.6 L143.5,123.4 L145.8,119.2 L148.1,115.0 L150.4,110.8 L152.7,106.6 L155.0,102.5 L157.3,98.5 L159.6,94.5 L161.9,90.7 L164.2,86.9 L166.5,83.3 L168.8,79.8 L171.1,76.5 L173.4,73.3 L175.7,70.3 L178.0,67.6 L180.3,65.1 L182.6,62.8 L184.9,60.7 L187.2,58.9 L189.5,57.3 L191.8,56.1 L194.1,55.1 L196.4,54.4 L198.7,53.9 L201.0,53.8 L203.3,53.9 L205.6,54.4 L207.9,55.1 L210.2,56.1 L212.5,57.3 L214.8,58.9 L217.1,60.7 L219.4,62.8 L221.7,65.1 L224.0,67.6 L226.3,70.3 L228.6,73.3 L230.9,76.5 L233.2,79.8 L235.5,83.3 L237.8,86.9 L240.1,90.7 L242.4,94.5 L244.7,98.5 L247.0,102.5 L249.3,106.6 L251.6,110.8 L253.9,115.0 L256.2,119.2 L258.5,123.4 L260.8,127.6 L263.1,131.7 L265.4,135.8 L267.7,139.9 L270.0,143.9 L272.3,147.8 L274.6,151.7 L276.9,155.4 L279.2,159.1 L281.5,162.6 L283.8,166.0 L286.1,169.3 L288.4,172.5 L290.7,175.6 L293.0,178.6 L295.3,181.4 L297.6,184.1 L299.9,186.6 L302.2,189.0 L304.5,191.3 L306.8,193.5 L309.1,195.6 L311.4,197.5 L313.7,199.3 L316.0,201.0 L318.3,202.6 L320.6,204.1 L322.9,205.5 L325.2,206.8 L327.5,208.0 L329.8,209.1 L332.1,210.1 L334.4,211.0 L336.7,211.9 L339.0,212.7 L341.3,213.4 L343.6,214.1 L345.9,214.7 L348.2,215.3 L350.5,215.8 L352.8,216.2 L355.1,216.6 L357.4,217.0 L359.7,217.3 L362.0,217.6 L364.3,217.9 L366.6,218.2 L368.9,218.4 L371.2,218.6 L373.5,218.7 L375.8,218.9 L378.1,219.0 L380.4,219.2 L382.7,219.3 L385.0,219.4 L387.3,219.4 L389.6,219.5 L391.9,219.6 L394.2,219.6 L396.5,219.7 L398.8,219.7 L401.1,219.8 L403.4,219.8 L405.7,219.8 L408.0,219.9 L410.3,219.9 L412.6,219.9 L414.9,219.9 L417.2,219.9 L419.5,219.9 L421.8,219.9 L424.1,220.0 L426.4,220.0 L428.7,220.0 L431.0,220.0 L433.3,220.0 L435.6,220.0 L437.9,220.0 L440.2,220.0 L442.5,220.0 L444.8,220.0 L447.1,220.0 L449.4,220.0 L451.7,220.0 L454.0,220.0 L456.3,220.0 L458.6,220.0 L460.9,220.0 L463.2,220.0 L465.5,220.0 L467.8,220.0 L470.1,220.0 L472.4,220.0 L474.7,220.0 L477.0,220.0 L479.3,220.0 L481.6,220.0 L483.9,220.0 L486.2,220.0 L488.5,220.0 L490.8,220.0 L493.1,220.0 L495.4,220.0 L497.7,220.0 L500.0,220.0" fill="none" stroke-width="2.2" style="stroke:var(--def)"/><path d="M40.0,220.0 L42.3,220.0 L44.6,220.0 L46.9,220.0 L49.2,220.0 L51.5,220.0 L53.8,220.0 L56.1,220.0 L58.4,220.0 L60.7,220.0 L63.0,220.0 L65.3,220.0 L67.6,220.0 L69.9,220.0 L72.2,220.0 L74.5,220.0 L76.8,220.0 L79.1,220.0 L81.4,220.0 L83.7,220.0 L86.0,220.0 L88.3,220.0 L90.6,220.0 L92.9,220.0 L95.2,220.0 L97.5,220.0 L99.8,220.0 L102.1,220.0 L104.4,220.0 L106.7,220.0 L109.0,220.0 L111.3,220.0 L113.6,220.0 L115.9,220.0 L118.2,219.9 L120.5,219.9 L122.8,219.9 L125.1,219.9 L127.4,219.9 L129.7,219.9 L132.0,219.9 L134.3,219.8 L136.6,219.8 L138.9,219.8 L141.2,219.7 L143.5,219.7 L145.8,219.6 L148.1,219.6 L150.4,219.5 L152.7,219.4 L155.0,219.4 L157.3,219.3 L159.6,219.2 L161.9,219.0 L164.2,218.9 L166.5,218.7 L168.8,218.6 L171.1,218.4 L173.4,218.2 L175.7,217.9 L178.0,217.6 L180.3,217.3 L182.6,217.0 L184.9,216.6 L187.2,216.2 L189.5,215.8 L191.8,215.3 L194.1,214.7 L196.4,214.1 L198.7,213.4 L201.0,212.7 L203.3,211.9 L205.6,211.0 L207.9,210.1 L210.2,209.1 L212.5,208.0 L214.8,206.8 L217.1,205.5 L219.4,204.1 L221.7,202.6 L224.0,201.0 L226.3,199.3 L228.6,197.5 L230.9,195.6 L233.2,193.5 L235.5,191.3 L237.8,189.0 L240.1,186.6 L242.4,184.1 L244.7,181.4 L247.0,178.6 L249.3,175.6 L251.6,172.5 L253.9,169.3 L256.2,166.0 L258.5,162.6 L260.8,159.1 L263.1,155.4 L265.4,151.7 L267.7,147.8 L270.0,143.9 L272.3,139.9 L274.6,135.8 L276.9,131.7 L279.2,127.6 L281.5,123.4 L283.8,119.2 L286.1,115.0 L288.4,110.8 L290.7,106.6 L293.0,102.5 L295.3,98.5 L297.6,94.5 L299.9,90.7 L302.2,86.9 L304.5,83.3 L306.8,79.8 L309.1,76.5 L311.4,73.3 L313.7,70.3 L316.0,67.6 L318.3,65.1 L320.6,62.8 L322.9,60.7 L325.2,58.9 L327.5,57.3 L329.8,56.1 L332.1,55.1 L334.4,54.4 L336.7,53.9 L339.0,53.8 L341.3,53.9 L343.6,54.4 L345.9,55.1 L348.2,56.1 L350.5,57.3 L352.8,58.9 L355.1,60.7 L357.4,62.8 L359.7,65.1 L362.0,67.6 L364.3,70.3 L366.6,73.3 L368.9,76.5 L371.2,79.8 L373.5,83.3 L375.8,86.9 L378.1,90.7 L380.4,94.5 L382.7,98.5 L385.0,102.5 L387.3,106.6 L389.6,110.8 L391.9,115.0 L394.2,119.2 L396.5,123.4 L398.8,127.6 L401.1,131.7 L403.4,135.8 L405.7,139.9 L408.0,143.9 L410.3,147.8 L412.6,151.7 L414.9,155.4 L417.2,159.1 L419.5,162.6 L421.8,166.0 L424.1,169.3 L426.4,172.5 L428.7,175.6 L431.0,178.6 L433.3,181.4 L435.6,184.1 L437.9,186.6 L440.2,189.0 L442.5,191.3 L444.8,193.5 L447.1,195.6 L449.4,197.5 L451.7,199.3 L454.0,201.0 L456.3,202.6 L458.6,204.1 L460.9,205.5 L463.2,206.8 L465.5,208.0 L467.8,209.1 L470.1,210.1 L472.4,211.0 L474.7,211.9 L477.0,212.7 L479.3,213.4 L481.6,214.1 L483.9,214.7 L486.2,215.3 L488.5,215.8 L490.8,216.2 L493.1,216.6 L495.4,217.0 L497.7,217.3 L500.0,217.6" fill="none" stroke-width="2.2" style="stroke:var(--ex)"/><line x1="40.0" y1="220.0" x2="500.0" y2="220.0" stroke-width="1" stroke="currentColor"/><line x1="40.0" y1="220.0" x2="40.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="40.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="155.0" y1="220.0" x2="155.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="155.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.25</text><line x1="270.0" y1="220.0" x2="270.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="270.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.5</text><line x1="385.0" y1="220.0" x2="385.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="385.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.75</text><line x1="500.0" y1="220.0" x2="500.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="500.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><text x="270.0" y="254.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">model score p  (higher = more likely disease)</text><line x1="270.0" y1="30.0" x2="270.0" y2="220.0" stroke-width="2.4" style="stroke:var(--accent)"/><text x="270.0" y="24.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">threshold τ = 0.5   → predict + to the right</text><text x="201.0" y="45.8" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">actual negatives (healthy)</text><text x="339.0" y="45.8" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">actual positives (disease)</text><text x="164.2" y="150.0" font-size="15" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">TN</text><text x="375.8" y="150.0" font-size="15" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">TP</text><text x="309.1" y="202.5" font-size="12" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">FP</text><text x="230.9" y="202.5" font-size="12" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">FN</text><text x="270.0" y="282.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">Lower τ (move the line left): TP ↑ and FP ↑ → recall ↑, specificity ↓, a point further up-right on the ROC.</text></svg><figcaption>Each case is a point under one of the two humps. The threshold line splits each hump in two: the healthy hump into TN | FP, the disease hump into FN | TP. Where the humps overlap no threshold can be perfect — that overlap is what the ROC curve and AUROC measure.</figcaption></figure>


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
**Question.** A model gives these probabilities for 12 patients (1 = disease; 6 positives, 6 negatives). Plot the ROC curve for $\tau\in\{0.9,0.7,0.5,0.3,0.1\}$ and estimate the AUROC.

| patient | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| actual | 1 | 1 | 0 | 1 | 1 | 0 | 1 | 0 | 0 | 1 | 0 | 0 |
| $p$ | 0.95 | 0.85 | 0.80 | 0.70 | 0.65 | 0.55 | 0.45 | 0.40 | 0.30 | 0.25 | 0.15 | 0.05 |

**How to fill one row** (predict disease if $p\ge\tau$). For $\tau=0.7$: the patients with $p\ge0.7$ are 1, 2, 3, 4 (0.95, 0.85, 0.80, 0.70). Of these, patients 1, 2 and 4 are actual 1 → **TP = 3**; patient 3 is actual 0 → **FP = 1**. The other positives (5, 7, 10) are missed → **FN = 3**; the other negatives (6, 8, 9, 11, 12) are cleared → **TN = 5**. So TPR $=3/6=0.5$ and FPR $=1/6=0.167$. Repeat for every threshold:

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
| 1 | (0, 0) → (0, 0.167) | **0** (FPR does not change) | $(0+0.167)/2=0.083$ | $0\times0.083=0$ (a vertical line has no width) |
| 2 | (0, 0.167) → (0.167, 0.5) | 0.167 | $(0.167+0.5)/2=0.333$ | 0.056 |
| 3 | (0.167, 0.5) → (0.333, 0.667) | 0.167 | $(0.5+0.667)/2=0.583$ | 0.097 |
| 4 | (0.333, 0.667) → (0.667, 0.833) | 0.333 | $(0.667+0.833)/2=0.75$ | 0.250 |
| 5 | (0.667, 0.833) → (0.833, 1) | 0.167 | $(0.833+1)/2=0.917$ | 0.153 |
| 6 | (0.833, 1) → (1, 1) | 0.167 | $(1+1)/2=1$ | 0.167 |
| | | **sum = 1** | | **0.72** |

<figure class="svgfig"><svg viewBox="0 0 360 360" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:360px;width:100%;height:auto;color:var(--ink)"><title>Area under the ROC curve as trapezoid strips</title><line x1="52.0" y1="314.0" x2="346.0" y2="314.0" stroke-width="1" stroke="currentColor"/><line x1="52.0" y1="314.0" x2="52.0" y2="14.0" stroke-width="1" stroke="currentColor"/><line x1="52.0" y1="314.0" x2="52.0" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="52.0" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="110.8" y1="314.0" x2="110.8" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="110.8" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="169.6" y1="314.0" x2="169.6" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="169.6" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="228.4" y1="314.0" x2="228.4" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="228.4" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="287.2" y1="314.0" x2="287.2" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="287.2" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="346.0" y1="314.0" x2="346.0" y2="318.0" stroke-width="1" stroke="currentColor"/><text x="346.0" y="330.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="48.0" y1="314.0" x2="52.0" y2="314.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="318.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="52.0" y1="314.0" x2="346.0" y2="314.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="48.0" y1="254.0" x2="52.0" y2="254.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="258.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.2</text><line x1="52.0" y1="254.0" x2="346.0" y2="254.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="48.0" y1="194.0" x2="52.0" y2="194.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="198.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.4</text><line x1="52.0" y1="194.0" x2="346.0" y2="194.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="48.0" y1="134.0" x2="52.0" y2="134.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="138.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.6</text><line x1="52.0" y1="134.0" x2="346.0" y2="134.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="48.0" y1="74.0" x2="52.0" y2="74.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="78.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.8</text><line x1="52.0" y1="74.0" x2="346.0" y2="74.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="48.0" y1="14.0" x2="52.0" y2="14.0" stroke-width="1" stroke="currentColor"/><text x="45.0" y="18.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="52.0" y1="14.0" x2="346.0" y2="14.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><text x="199.0" y="348.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">FPR</text><text transform="translate(14,164.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">TPR</text><path d="M52.0,314.0 L52.0,264.0 L101.0,164.0 L101.0,314.0 Z" style="fill:var(--accent)" fill-opacity="0.14" stroke="none"/><line x1="101.0" y1="314.0" x2="101.0" y2="164.0" stroke-width="1" stroke-opacity="0.35" stroke="currentColor"/><text x="76.5" y="284.0" font-size="10" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">0.056</text><text x="76.5" y="298.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">#2</text><path d="M101.0,314.0 L101.0,164.0 L150.0,114.0 L150.0,314.0 Z" style="fill:var(--accent)" fill-opacity="0.3" stroke="none"/><line x1="150.0" y1="314.0" x2="150.0" y2="114.0" stroke-width="1" stroke-opacity="0.35" stroke="currentColor"/><text x="125.5" y="284.0" font-size="10" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">0.097</text><text x="125.5" y="298.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">#3</text><path d="M150.0,314.0 L150.0,114.0 L248.0,64.0 L248.0,314.0 Z" style="fill:var(--accent)" fill-opacity="0.14" stroke="none"/><line x1="248.0" y1="314.0" x2="248.0" y2="64.0" stroke-width="1" stroke-opacity="0.35" stroke="currentColor"/><text x="199.0" y="284.0" font-size="10" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">0.250</text><text x="199.0" y="298.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">#4</text><path d="M248.0,314.0 L248.0,64.0 L297.0,14.0 L297.0,314.0 Z" style="fill:var(--accent)" fill-opacity="0.3" stroke="none"/><line x1="297.0" y1="314.0" x2="297.0" y2="14.0" stroke-width="1" stroke-opacity="0.35" stroke="currentColor"/><text x="272.5" y="284.0" font-size="10" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">0.153</text><text x="272.5" y="298.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">#5</text><path d="M297.0,314.0 L297.0,14.0 L346.0,14.0 L346.0,314.0 Z" style="fill:var(--accent)" fill-opacity="0.14" stroke="none"/><line x1="346.0" y1="314.0" x2="346.0" y2="14.0" stroke-width="1" stroke-opacity="0.35" stroke="currentColor"/><text x="321.5" y="284.0" font-size="10" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">0.167</text><text x="321.5" y="298.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">#6</text><path d="M52.0,314.0 L52.0,264.0 L101.0,164.0 L150.0,114.0 L248.0,64.0 L297.0,14.0 L346.0,14.0" fill="none" stroke-width="2.6" style="stroke:var(--accent)"/><circle cx="52.0" cy="314.0" r="3.4" style="fill:var(--accent)"/><circle cx="52.0" cy="264.0" r="3.4" style="fill:var(--accent)"/><circle cx="101.0" cy="164.0" r="3.4" style="fill:var(--accent)"/><circle cx="150.0" cy="114.0" r="3.4" style="fill:var(--accent)"/><circle cx="248.0" cy="64.0" r="3.4" style="fill:var(--accent)"/><circle cx="297.0" cy="14.0" r="3.4" style="fill:var(--accent)"/><circle cx="346.0" cy="14.0" r="3.4" style="fill:var(--accent)"/><line x1="52.0" y1="314.0" x2="346.0" y2="14.0" stroke-width="1" stroke-dasharray="4 4" stroke-opacity="0.45" stroke="currentColor"/><text x="60.8" y="32.0" font-size="11" text-anchor="start" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">sum of the strips</text><text x="60.8" y="47.0" font-size="12" text-anchor="start" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">= 0.722</text></svg><figcaption>Each shaded strip is one trapezoid: width = change in FPR, height = average of the two TPRs. Strip 1 (the vertical jump at FPR = 0) has zero width, so zero area.</figcaption></figure>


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
**Question.** A clinic has 100 sick and 900 healthy patients a day and can review at most **120 alarms per day**. The model's ROC curve (measured on a validation set) gives these **(FPR, TPR) points** for four thresholds. Which threshold should it use, and what are recall and precision?

FPR and TPR are **given** — you only compute the alarms: alarms $=TP+FP=\text{TPR}\times100+\text{FPR}\times900$ (sick flagged + healthy flagged).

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

<figure class="svgfig"><svg viewBox="0 0 520 270" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:520px;width:100%;height:auto;color:var(--ink)"><title>Platt scaling curve for A = −1.5, B = 0.5</title><line x1="56.0" y1="230.0" x2="500.0" y2="230.0" stroke-width="1" stroke="currentColor"/><line x1="56.0" y1="230.0" x2="56.0" y2="20.0" stroke-width="1" stroke="currentColor"/><line x1="56.0" y1="230.0" x2="56.0" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="56.0" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-4</text><line x1="111.5" y1="230.0" x2="111.5" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="111.5" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-3</text><line x1="167.0" y1="230.0" x2="167.0" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="167.0" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-2</text><line x1="222.5" y1="230.0" x2="222.5" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="222.5" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-1</text><line x1="278.0" y1="230.0" x2="278.0" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="278.0" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="333.5" y1="230.0" x2="333.5" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="333.5" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="389.0" y1="230.0" x2="389.0" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="389.0" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">2</text><line x1="444.5" y1="230.0" x2="444.5" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="444.5" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">3</text><line x1="500.0" y1="230.0" x2="500.0" y2="234.0" stroke-width="1" stroke="currentColor"/><text x="500.0" y="246.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">4</text><line x1="52.0" y1="230.0" x2="56.0" y2="230.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="234.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="56.0" y1="230.0" x2="500.0" y2="230.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="177.5" x2="56.0" y2="177.5" stroke-width="1" stroke="currentColor"/><text x="49.0" y="181.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.25</text><line x1="56.0" y1="177.5" x2="500.0" y2="177.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="125.0" x2="56.0" y2="125.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="129.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.5</text><line x1="56.0" y1="125.0" x2="500.0" y2="125.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="72.5" x2="56.0" y2="72.5" stroke-width="1" stroke="currentColor"/><text x="49.0" y="76.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.75</text><line x1="56.0" y1="72.5" x2="500.0" y2="72.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="20.0" x2="56.0" y2="20.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="24.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="56.0" y1="20.0" x2="500.0" y2="20.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><text x="278.0" y="264.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">raw score s</text><text transform="translate(18,125.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">P(y = 1 | s)</text><path d="M56.0,229.7 L58.8,229.7 L61.6,229.6 L64.3,229.6 L67.1,229.6 L69.9,229.5 L72.6,229.5 L75.4,229.5 L78.2,229.4 L81.0,229.4 L83.8,229.3 L86.5,229.3 L89.3,229.2 L92.1,229.2 L94.9,229.1 L97.6,229.0 L100.4,229.0 L103.2,228.9 L105.9,228.8 L108.7,228.7 L111.5,228.6 L114.3,228.5 L117.1,228.4 L119.8,228.2 L122.6,228.1 L125.4,228.0 L128.1,227.8 L130.9,227.6 L133.7,227.5 L136.5,227.3 L139.2,227.0 L142.0,226.8 L144.8,226.6 L147.6,226.3 L150.4,226.0 L153.1,225.7 L155.9,225.4 L158.7,225.1 L161.5,224.7 L164.2,224.3 L167.0,223.8 L169.8,223.4 L172.6,222.9 L175.3,222.3 L178.1,221.8 L180.9,221.2 L183.7,220.5 L186.4,219.8 L189.2,219.0 L192.0,218.2 L194.8,217.4 L197.5,216.5 L200.3,215.5 L203.1,214.4 L205.9,213.3 L208.6,212.1 L211.4,210.9 L214.2,209.5 L217.0,208.1 L219.7,206.6 L222.5,205.0 L225.3,203.3 L228.1,201.5 L230.8,199.6 L233.6,197.6 L236.4,195.5 L239.2,193.2 L241.9,190.9 L244.7,188.5 L247.5,185.9 L250.2,183.2 L253.0,180.4 L255.8,177.6 L258.6,174.5 L261.4,171.4 L264.1,168.2 L266.9,164.9 L269.7,161.5 L272.5,158.0 L275.2,154.4 L278.0,150.7 L280.8,147.0 L283.6,143.2 L286.3,139.3 L289.1,135.5 L291.9,131.6 L294.6,127.6 L297.4,123.7 L300.2,119.8 L303.0,115.8 L305.8,111.9 L308.5,108.1 L311.3,104.3 L314.1,100.5 L316.9,96.8 L319.6,93.2 L322.4,89.7 L325.2,86.2 L328.0,82.9 L330.7,79.6 L333.5,76.5 L336.3,73.4 L339.1,70.5 L341.8,67.7 L344.6,65.0 L347.4,62.4 L350.2,59.9 L352.9,57.5 L355.7,55.3 L358.5,53.1 L361.2,51.1 L364.0,49.2 L366.8,47.3 L369.6,45.6 L372.4,44.0 L375.1,42.4 L377.9,40.9 L380.7,39.6 L383.5,38.3 L386.2,37.1 L389.0,35.9 L391.8,34.9 L394.6,33.9 L397.3,32.9 L400.1,32.0 L402.9,31.2 L405.7,30.4 L408.4,29.7 L411.2,29.1 L414.0,28.4 L416.8,27.8 L419.5,27.3 L422.3,26.8 L425.1,26.3 L427.9,25.9 L430.6,25.5 L433.4,25.1 L436.2,24.7 L439.0,24.4 L441.7,24.1 L444.5,23.8 L447.3,23.5 L450.1,23.3 L452.8,23.0 L455.6,22.8 L458.4,22.6 L461.2,22.4 L463.9,22.3 L466.7,22.1 L469.5,21.9 L472.2,21.8 L475.0,21.7 L477.8,21.6 L480.6,21.4 L483.4,21.3 L486.1,21.2 L488.9,21.2 L491.7,21.1 L494.5,21.0 L497.2,20.9 L500.0,20.9" fill="none" stroke-width="2.6" style="stroke:var(--accent)"/><line x1="389.0" y1="230.0" x2="389.0" y2="35.9" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><line x1="56.0" y1="35.9" x2="389.0" y2="35.9" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><circle cx="389.0" cy="35.9" r="4" style="fill:var(--def)"/><text x="397.0" y="49.9" font-size="11" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">s = 2 → P = 0.924</text><line x1="278.0" y1="230.0" x2="278.0" y2="150.7" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><line x1="56.0" y1="150.7" x2="278.0" y2="150.7" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><circle cx="278.0" cy="150.7" r="4" style="fill:var(--def)"/><text x="270.0" y="144.7" font-size="11" text-anchor="end" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">s = 0 → P = 0.378</text><line x1="222.5" y1="230.0" x2="222.5" y2="205.0" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><line x1="56.0" y1="205.0" x2="222.5" y2="205.0" stroke-width="1" stroke-dasharray="3 3" stroke-opacity="0.6" stroke="currentColor"/><circle cx="222.5" cy="205.0" r="4" style="fill:var(--def)"/><text x="230.5" y="221.0" font-size="11" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">s = -1 → P = 0.119</text><line x1="296.5" y1="125.0" x2="296.5" y2="230.0" stroke-width="1.6" stroke-dasharray="5 3" style="stroke:var(--warn)"/><text x="308.5" y="167.0" font-size="10.5" text-anchor="start" fill="currentColor" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">P = 0.5 where As + B = 0, i.e. s = −B/A = 0.33</text></svg><figcaption>Platt scaling squeezes any raw score into a probability between 0 and 1. Because A is negative the curve rises; B shifts where it crosses 0.5. The ranking of cases never changes — only the probabilities do, so AUROC is unchanged.</figcaption></figure>

## 5. Cohen's kappa (formula given)

$$
\kappa=\frac{P_o-P_e}{1-P_e},\qquad P_e=\sum_iP_{Ai}\times P_{Bi}
$$

:::example Two radiologists, 100 scans
**Question.** Both say abnormal: 40; A abnormal, B normal: 10; A normal, B abnormal: 5; both normal: 45. Find $\kappa$.

**Step 1.** $P_o=\frac{40+45}{100}=0.85$.
**Step 2 — Put the counts in a table and read each rater's totals.**

| A ↓ / B → | B abnormal | B normal | A total |
|---|---|---|---|
| A abnormal | **40** | 10 | 50 |
| A normal | 5 | **45** | 50 |
| B total | 45 | 55 | 100 |

A: abnormal $50/100=0.5$, normal $50/100=0.5$. B: abnormal $45/100=0.45$, normal $55/100=0.55$.
$P_e=\underbrace{0.5\times0.45}_{\text{both abnormal by chance}}+\underbrace{0.5\times0.55}_{\text{both normal by chance}}=0.225+0.275=0.50$.
**Step 3.** $\kappa=\frac{0.85-0.50}{1-0.50}=0.70$: **substantial** agreement (Landis–Koch 0.61–0.80).
:::

<figure class="svgfig"><svg viewBox="0 0 540 282" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Cohen’s kappa as a fraction of the room above chance</title><rect x="40" y="70" width="460" height="26" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".4"/><rect x="40.0" y="70" width="230.0" height="26" style="fill:var(--def)" fill-opacity=".25"/><rect x="270.0" y="70" width="161.0" height="26" style="fill:var(--ex)" fill-opacity=".45"/><line x1="40.0" y1="64.0" x2="40.0" y2="102.0" stroke-width="1" stroke="currentColor"/><text x="40.0" y="116.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="270.0" y1="64.0" x2="270.0" y2="102.0" stroke-width="1" stroke="currentColor"/><text x="270.0" y="116.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.5</text><line x1="431.0" y1="64.0" x2="431.0" y2="102.0" stroke-width="1" stroke="currentColor"/><text x="431.0" y="116.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.85</text><line x1="500.0" y1="64.0" x2="500.0" y2="102.0" stroke-width="1" stroke="currentColor"/><text x="500.0" y="116.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><text x="155.0" y="87.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">chance: Pₑ = 0.50</text><text x="350.5" y="87.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">beyond chance</text><text x="431.0" y="58.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">observed Pₒ = 0.85</text><line x1="270.0" y1="132.0" x2="431.0" y2="132.0" stroke-width="2" style="stroke:var(--ex)"/><line x1="270.0" y1="127.0" x2="270.0" y2="137.0" stroke-width="2" style="stroke:var(--ex)"/><line x1="431.0" y1="127.0" x2="431.0" y2="137.0" stroke-width="2" style="stroke:var(--ex)"/><text x="350.5" y="149.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">achieved above chance: Pₒ − Pₑ = 0.35</text><line x1="270.0" y1="172.0" x2="500.0" y2="172.0" stroke-width="2" style="stroke:var(--accent)"/><line x1="270.0" y1="167.0" x2="270.0" y2="177.0" stroke-width="2" style="stroke:var(--accent)"/><line x1="500.0" y1="167.0" x2="500.0" y2="177.0" stroke-width="2" style="stroke:var(--accent)"/><text x="385.0" y="189.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">possible above chance: 1 − Pₑ = 0.50</text><text x="270.0" y="214.0" font-size="13" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">κ = achieved ÷ possible = 0.35 ÷ 0.50 = 0.70</text><rect x="40.0" y="236" width="92.0" height="22" style="fill:var(--def)" fill-opacity="0.08" stroke="currentColor" stroke-opacity=".3"/><text x="86.0" y="251.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">slight</text><rect x="132.0" y="236" width="92.0" height="22" style="fill:var(--def)" fill-opacity="0.18" stroke="currentColor" stroke-opacity=".3"/><text x="178.0" y="251.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">fair</text><rect x="224.0" y="236" width="92.0" height="22" style="fill:var(--def)" fill-opacity="0.28" stroke="currentColor" stroke-opacity=".3"/><text x="270.0" y="251.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">moderate</text><rect x="316.0" y="236" width="92.0" height="22" style="fill:var(--def)" fill-opacity="0.38" stroke="currentColor" stroke-opacity=".3"/><text x="362.0" y="251.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">substantial</text><rect x="408.0" y="236" width="92.0" height="22" style="fill:var(--def)" fill-opacity="0.48" stroke="currentColor" stroke-opacity=".3"/><text x="454.0" y="251.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">almost perfect</text><polygon points="356.0,230 368.0,230 362.0,238" style="fill:var(--warn)"/><text x="362.0" y="274.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">κ = 0.70 → substantial</text></svg><figcaption>κ asks: of the agreement that was possible beyond chance, how much did the raters actually achieve? κ = 1 is perfect agreement, κ = 0 is chance-level, κ &lt; 0 is worse than chance. Scale: Landis–Koch.</figcaption></figure>

:::example A 3-category kappa (same formula, one product per category)
**Question.** Two doctors label 100 scans as Mild, Moderate or Severe. Rows are Doctor A, columns Doctor B:

| A ↓ / B → | Mild | Moderate | Severe | A total |
|---|---|---|---|---|
| Mild | **20** | 5 | 0 | 25 |
| Moderate | 10 | **25** | 5 | 40 |
| Severe | 0 | 5 | **30** | 35 |
| B total | 30 | 35 | 35 | 100 |

Find $P_o$, $P_e$ and $\kappa$.

**Step 1 — Observed agreement = the diagonal.** $P_o=\dfrac{20+25+30}{100}=0.75$.
**Step 2 — Chance agreement = for each category, (A's share) × (B's share), then add.** A's shares $0.25, 0.40, 0.35$; B's shares $0.30, 0.35, 0.35$.
$P_e=0.25(0.30)+0.40(0.35)+0.35(0.35)=0.075+0.140+0.1225=0.3375$.
**Step 3.** $\kappa=\dfrac{0.75-0.3375}{1-0.3375}=\dfrac{0.4125}{0.6625}\approx0.62$ → **substantial**.
:::

:::exam How the table is built (if you are given raw labels)
Put rater A on the rows and rater B on the columns. For each item, add 1 to the cell (A's label, B's label). The **diagonal** = items where they agree; row totals = how often A used each label; column totals = how often B did. Fleiss' κ (more than two raters) is not on the final syllabus — Cohen's is.
:::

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
**Step 5 — Quartiles (Type 7, method explained under the example).**
- $Q_1$: position $1+9(0.25)=3.25$ → $13+0.25(14-13)=13.25$.
- $Q_2$: position $5.5$ → $15+0.5(16-15)=15.5$.
- $Q_3$: position $7.75$ → $16+0.75(18-16)=17.5$.
- 90th percentile: position $1+9(0.9)=9.1$ → $20+0.1(25-20)=20.5$.

**Step 6 — IQR and fences.** IQR $=17.5-13.25=4.25$; fences $13.25-6.375=6.875$ and $17.5+6.375=23.875$. **25 is flagged.** The upper whisker ends at the largest value inside the fence, 20.

<figure class="svgfig"><svg viewBox="0 0 540 196" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Annotated boxplot of the recovery times</title><line x1="30.0" y1="150.0" x2="510.0" y2="150.0" stroke-width="1" stroke="currentColor"/><line x1="30.0" y1="150.0" x2="30.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="30.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">4</text><line x1="70.0" y1="150.0" x2="70.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="70.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">6</text><line x1="110.0" y1="150.0" x2="110.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="110.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">8</text><line x1="150.0" y1="150.0" x2="150.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="150.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">10</text><line x1="190.0" y1="150.0" x2="190.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="190.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">12</text><line x1="230.0" y1="150.0" x2="230.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="230.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">14</text><line x1="270.0" y1="150.0" x2="270.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="270.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">16</text><line x1="310.0" y1="150.0" x2="310.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="310.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">18</text><line x1="350.0" y1="150.0" x2="350.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="350.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">20</text><line x1="390.0" y1="150.0" x2="390.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="390.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">22</text><line x1="430.0" y1="150.0" x2="430.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="430.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">24</text><line x1="470.0" y1="150.0" x2="470.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="470.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">26</text><line x1="510.0" y1="150.0" x2="510.0" y2="154.0" stroke-width="1" stroke="currentColor"/><text x="510.0" y="166.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">28</text><text x="270.0" y="184.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">recovery time (days)</text><rect x="215.0" y="92" width="85.0" height="36" style="fill:var(--def)" fill-opacity=".14" stroke="currentColor"/><line x1="260.0" y1="92.0" x2="260.0" y2="128.0" stroke-width="3" style="stroke:var(--ex)"/><line x1="170.0" y1="110.0" x2="215.0" y2="110.0" stroke-width="1" stroke="currentColor"/><line x1="300.0" y1="110.0" x2="350.0" y2="110.0" stroke-width="1" stroke="currentColor"/><line x1="170.0" y1="101.0" x2="170.0" y2="119.0" stroke-width="1" stroke="currentColor"/><line x1="350.0" y1="101.0" x2="350.0" y2="119.0" stroke-width="1" stroke="currentColor"/><circle cx="450.0" cy="110.0" r="4.5" style="stroke:var(--warn)" fill="none" stroke-width="2"/><line x1="87.5" y1="40.0" x2="87.5" y2="140.0" stroke-width="1.6" stroke-dasharray="5 4" style="stroke:var(--warn)"/><text x="87.5" y="34.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">lower fence 6.875</text><line x1="427.5" y1="40.0" x2="427.5" y2="140.0" stroke-width="1.6" stroke-dasharray="5 4" style="stroke:var(--warn)"/><text x="427.5" y="34.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">upper fence 23.875</text><text x="215.0" y="144.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Q1 13.25</text><text x="300.0" y="144.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Q3 17.5</text><text x="260.0" y="86.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">median 15.5</text><line x1="215.0" y1="62.0" x2="300.0" y2="62.0" stroke-width="2" style="stroke:var(--def)"/><text x="257.5" y="57.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">IQR 4.25</text><line x1="300.0" y1="76.0" x2="427.5" y2="76.0" stroke-width="1.6" style="stroke:var(--warn)"/><text x="363.8" y="72.0" font-size="10" text-anchor="middle" fill="currentColor" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">1.5 × IQR = 6.375</text><text x="437.0" y="98.0" font-size="10.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">25 → outlier</text><text x="170.0" y="144.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">min 11</text><text x="350.0" y="144.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">whisker 20</text></svg><figcaption>Box = Q1 to Q3 (the middle 50%), line = median, whiskers stop at the most extreme values <b>inside</b> the fences Q1 − 1.5·IQR and Q3 + 1.5·IQR; anything beyond is drawn as a point.</figcaption></figure>
:::

### How to find any quartile or percentile (Type 7 — the notes' method)

The notes' Example 91 uses this rule; use it for every quartile, percentile and bootstrap percentile on this page.

:::exam Type 7 in three moves
1. **Sort** the data: $x_{(1)}\le x_{(2)}\le\dots\le x_{(n)}$.
2. **Position** $h=1+(n-1)p$ (for $Q_1$, $p=0.25$; median $0.5$; $Q_3$ $0.75$; 90th percentile $0.9$). This is a **position, not a value**.
3. **Interpolate:** whole part $j$ = the lower neighbour, decimal part $f$ = how far to move:
$$Q_p=x_{(j)}+f\,\big(x_{(j+1)}-x_{(j)}\big)$$
If $h$ is a whole number, $f=0$ and you just read off $x_{(h)}$.
:::

<figure class="svgfig"><svg viewBox="0 0 540 196" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Type 7 quartile positions on sorted data</title><rect x="40" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="61.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">11</text><text x="61.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 1</text><rect x="86" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="107.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">12</text><text x="107.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 2</text><rect x="132" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="153.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">13</text><text x="153.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 3</text><rect x="178" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="199.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">14</text><text x="199.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 4</text><rect x="224" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="245.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">15</text><text x="245.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 5</text><rect x="270" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="291.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">16</text><text x="291.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 6</text><rect x="316" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="337.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">16</text><text x="337.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 7</text><rect x="362" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="383.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">18</text><text x="383.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 8</text><rect x="408" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="429.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">20</text><text x="429.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 9</text><rect x="454" y="92" width="42" height="34" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="475.0" y="114.0" font-size="14" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">25</text><text x="475.0" y="142.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">pos 10</text><polygon points="158.5,78 170.5,78 164.5,89" style="fill:var(--def)"/><text x="164.5" y="56.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Q1: position 1 + 9×0.25 = 3.25</text><text x="164.5" y="72.0" font-size="11" text-anchor="middle" fill="currentColor" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">13 + 0.25×(14 − 13) = 13.25</text><polygon points="262.0,164 274.0,164 268.0,153" style="fill:var(--ex)"/><text x="268.0" y="180.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">Q2 (median): position 5.5 → halfway between 15 and 16 = 15.5</text><polygon points="365.5,78 377.5,78 371.5,89" style="fill:var(--accent)"/><text x="371.5" y="56.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">Q3: position 1 + 9×0.75 = 7.75</text><text x="371.5" y="72.0" font-size="11" text-anchor="middle" fill="currentColor" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">16 + 0.75×(18 − 16) = 17.5</text></svg><figcaption>Type 7: position = 1 + (n − 1)p on the <b>sorted</b> data. The whole part says which two neighbours; the decimal part says how far to go from the lower one to the upper one.</figcaption></figure>

:::example Odd $n$ — the positions land on whole numbers
**Question.** Data $7, 3, 12, 5, 20, 8, 15, 10, 13$ ($n=9$). Find $Q_1$, median, $Q_3$, IQR and the fences.

**Sort:** $3, 5, 7, 8, 10, 12, 13, 15, 20$.
- $Q_1$: $h=1+8(0.25)=3$ → $x_{(3)}=7$.
- Median: $h=1+8(0.5)=5$ → $x_{(5)}=10$.
- $Q_3$: $h=1+8(0.75)=7$ → $x_{(7)}=13$.

IQR $=13-7=6$; $1.5\times6=9$; fences $7-9=-2$ and $13+9=22$. Nothing lies outside, so **no outliers**.
:::

| word | meaning |
|---|---|
| **quantile** $Q_p$ | the value with a proportion $p$ of the data below it (any $p$ between 0 and 1) |
| **percentile** | the same thing on a 0–100 scale: 90th percentile $=Q_{0.9}$ |
| **quartiles** | the three cuts into quarters: $Q_1=Q_{0.25}$, $Q_2=$ median $=Q_{0.5}$, $Q_3=Q_{0.75}$ |
| **IQR** | $Q_3-Q_1$: the spread of the middle 50% of the data |
| **fences** | $Q_1-1.5\,\text{IQR}$ and $Q_3\,{+}\,1.5\,\text{IQR}$; points outside are flagged as possible outliers |

!!The notes print the upper fence with a minus sign — it is $Q_3+1.5\,\text{IQR}$.!!

**Why divide by $n-1$ for the sample variance?** The deviations are measured from $\bar x$, which was fitted to the same data, so they come out slightly too small; dividing by $n-1$ (the degrees of freedom) corrects this. Use $n-1$ for a sample unless told the data are the whole population.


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

:::example CI-class. The class example (28 Nov): the average exam score
**Question.** A sample of $n=10$ exams has mean $\bar x=70$ and sample SD $s=5$. Construct a 95% confidence interval for the population mean ($\alpha=0.05$).

**Why an interval?** We want the parameter of the whole population, but we cannot study every record — we only have a sample, so we can only **estimate**. $\bar x=70$ is the **point estimate**; the CI $[L,\ U]$ says how good that estimate is.

**Step 1 — Standard error** (how much the sample mean varies from sample to sample):
$$\text{SE}=\frac{s}{\sqrt n}=\frac{5}{\sqrt{10}}=\frac{5}{3.162}=1.581$$

**Step 2 — Critical value $t^*$.** $n$ is small and $s$ is the **sample** SD (not the population SD), so use the **t-distribution** with degrees of freedom $\text{df}=n-1=9$.
- two-sided: $t^*_{\,1-\alpha/2,\ \text{df}}=t^*_{\,0.975,\ 9}=2.262$
- one-sided would be $t^*_{\,1-\alpha,\ \text{df}}$.
(Excel `T.INV.2T(0.05, 9)`; Python `scipy.stats.t.ppf(0.975, 9)`.)

**Step 3 — Margin of error:** $\text{ME}=t^*\times\text{SE}=2.262\times1.581=3.577$.

**Step 4 — Interval:**
$$\text{CI}=\bar x\pm\text{ME}=70\pm3.577\quad\Rightarrow\quad L=66.42,\ \ U=73.58$$

**Conclusion (class wording):** we are 95% confident that the true average score of all the exams lies in $[66.42,\ 73.58]$ — meaning this procedure captures the true mean in 95% of repeated samples. (The class sheet rounds ME to 3.575.)

**If told to leave $t^*$:** $70\pm t^*_{0.975,\,9}\times\dfrac{5}{\sqrt{10}}=70\pm1.581\,t^*_{0.975,\,9}$.
:::

<figure class="svgfig"><svg viewBox="0 0 540 256" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>t distribution with df = 9 and the 95% critical values</title><path d="M146.1,210.0 L146.1,192.5 L148.1,191.4 L150.4,190.2 L152.7,188.8 L155.0,187.4 L157.3,185.8 L159.6,184.2 L161.9,182.5 L164.2,180.7 L166.5,178.7 L168.8,176.7 L171.1,174.6 L173.4,172.3 L175.7,170.0 L178.0,167.5 L180.3,164.9 L182.6,162.2 L184.9,159.3 L187.2,156.4 L189.5,153.3 L191.8,150.1 L194.1,146.8 L196.4,143.4 L198.7,139.8 L201.0,136.2 L203.3,132.5 L205.6,128.6 L207.9,124.7 L210.2,120.7 L212.5,116.7 L214.8,112.6 L217.1,108.5 L219.4,104.3 L221.7,100.1 L224.0,96.0 L226.3,91.8 L228.6,87.8 L230.9,83.7 L233.2,79.8 L235.5,76.0 L237.8,72.3 L240.1,68.7 L242.4,65.3 L244.7,62.1 L247.0,59.1 L249.3,56.3 L251.6,53.7 L253.9,51.5 L256.2,49.4 L258.5,47.7 L260.8,46.3 L263.1,45.2 L265.4,44.3 L267.7,43.9 L270.0,43.7 L272.3,43.9 L274.6,44.3 L276.9,45.2 L279.2,46.3 L281.5,47.7 L283.8,49.4 L286.1,51.5 L288.4,53.7 L290.7,56.3 L293.0,59.1 L295.3,62.1 L297.6,65.3 L299.9,68.7 L302.2,72.3 L304.5,76.0 L306.8,79.8 L309.1,83.7 L311.4,87.8 L313.7,91.8 L316.0,96.0 L318.3,100.1 L320.6,104.3 L322.9,108.5 L325.2,112.6 L327.5,116.7 L329.8,120.7 L332.1,124.7 L334.4,128.6 L336.7,132.5 L339.0,136.2 L341.3,139.8 L343.6,143.4 L345.9,146.8 L348.2,150.1 L350.5,153.3 L352.8,156.4 L355.1,159.3 L357.4,162.2 L359.7,164.9 L362.0,167.5 L364.3,170.0 L366.6,172.3 L368.9,174.6 L371.2,176.7 L373.5,178.7 L375.8,180.7 L378.1,182.5 L380.4,184.2 L382.7,185.8 L385.0,187.4 L387.3,188.8 L389.6,190.2 L391.9,191.4 L393.9,192.5 L393.9,210.0 Z" style="fill:var(--ex)" fill-opacity="0.25" stroke="none"/><path d="M40.0,210.0 L40.0,209.3 L42.3,209.2 L44.6,209.2 L46.9,209.1 L49.2,209.0 L51.5,209.0 L53.8,208.9 L56.1,208.8 L58.4,208.7 L60.7,208.7 L63.0,208.6 L65.3,208.5 L67.6,208.4 L69.9,208.2 L72.2,208.1 L74.5,208.0 L76.8,207.8 L79.1,207.7 L81.4,207.5 L83.7,207.3 L86.0,207.1 L88.3,206.9 L90.6,206.7 L92.9,206.5 L95.2,206.2 L97.5,206.0 L99.8,205.7 L102.1,205.3 L104.4,205.0 L106.7,204.6 L109.0,204.3 L111.3,203.8 L113.6,203.4 L115.9,202.9 L118.2,202.4 L120.5,201.9 L122.8,201.3 L125.1,200.6 L127.4,200.0 L129.7,199.2 L132.0,198.5 L134.3,197.7 L136.6,196.8 L138.9,195.8 L141.2,194.8 L143.5,193.8 L145.8,192.7 L146.1,192.5 L146.1,210.0 Z" style="fill:var(--warn)" fill-opacity="0.45" stroke="none"/><path d="M393.9,210.0 L393.9,192.5 L394.2,192.7 L396.5,193.8 L398.8,194.8 L401.1,195.8 L403.4,196.8 L405.7,197.7 L408.0,198.5 L410.3,199.2 L412.6,200.0 L414.9,200.6 L417.2,201.3 L419.5,201.9 L421.8,202.4 L424.1,202.9 L426.4,203.4 L428.7,203.8 L431.0,204.3 L433.3,204.6 L435.6,205.0 L437.9,205.3 L440.2,205.7 L442.5,206.0 L444.8,206.2 L447.1,206.5 L449.4,206.7 L451.7,206.9 L454.0,207.1 L456.3,207.3 L458.6,207.5 L460.9,207.7 L463.2,207.8 L465.5,208.0 L467.8,208.1 L470.1,208.2 L472.4,208.4 L474.7,208.5 L477.0,208.6 L479.3,208.7 L481.6,208.7 L483.9,208.8 L486.2,208.9 L488.5,209.0 L490.8,209.0 L493.1,209.1 L495.4,209.2 L497.7,209.2 L500.0,209.3 L500.0,210.0 Z" style="fill:var(--warn)" fill-opacity="0.45" stroke="none"/><path d="M40.0,210.0 L42.3,210.0 L44.6,210.0 L46.9,210.0 L49.2,209.9 L51.5,209.9 L53.8,209.9 L56.1,209.9 L58.4,209.9 L60.7,209.9 L63.0,209.9 L65.3,209.8 L67.6,209.8 L69.9,209.8 L72.2,209.7 L74.5,209.7 L76.8,209.7 L79.1,209.6 L81.4,209.5 L83.7,209.5 L86.0,209.4 L88.3,209.3 L90.6,209.2 L92.9,209.1 L95.2,209.0 L97.5,208.8 L99.8,208.6 L102.1,208.4 L104.4,208.2 L106.7,208.0 L109.0,207.7 L111.3,207.4 L113.6,207.1 L115.9,206.7 L118.2,206.3 L120.5,205.9 L122.8,205.4 L125.1,204.8 L127.4,204.2 L129.7,203.6 L132.0,202.9 L134.3,202.1 L136.6,201.2 L138.9,200.3 L141.2,199.2 L143.5,198.1 L145.8,196.9 L148.1,195.6 L150.4,194.3 L152.7,192.8 L155.0,191.1 L157.3,189.4 L159.6,187.6 L161.9,185.6 L164.2,183.6 L166.5,181.3 L168.8,179.0 L171.1,176.5 L173.4,173.9 L175.7,171.2 L178.0,168.3 L180.3,165.3 L182.6,162.2 L184.9,158.9 L187.2,155.5 L189.5,152.0 L191.8,148.3 L194.1,144.6 L196.4,140.7 L198.7,136.7 L201.0,132.7 L203.3,128.6 L205.6,124.4 L207.9,120.1 L210.2,115.8 L212.5,111.5 L214.8,107.1 L217.1,102.8 L219.4,98.4 L221.7,94.1 L224.0,89.9 L226.3,85.6 L228.6,81.5 L230.9,77.5 L233.2,73.6 L235.5,69.8 L237.8,66.2 L240.1,62.7 L242.4,59.4 L244.7,56.3 L247.0,53.5 L249.3,50.8 L251.6,48.4 L253.9,46.3 L256.2,44.4 L258.5,42.8 L260.8,41.4 L263.1,40.4 L265.4,39.6 L267.7,39.2 L270.0,39.0 L272.3,39.2 L274.6,39.6 L276.9,40.4 L279.2,41.4 L281.5,42.8 L283.8,44.4 L286.1,46.3 L288.4,48.4 L290.7,50.8 L293.0,53.5 L295.3,56.3 L297.6,59.4 L299.9,62.7 L302.2,66.2 L304.5,69.8 L306.8,73.6 L309.1,77.5 L311.4,81.5 L313.7,85.6 L316.0,89.9 L318.3,94.1 L320.6,98.4 L322.9,102.8 L325.2,107.1 L327.5,111.5 L329.8,115.8 L332.1,120.1 L334.4,124.4 L336.7,128.6 L339.0,132.7 L341.3,136.7 L343.6,140.7 L345.9,144.6 L348.2,148.3 L350.5,152.0 L352.8,155.5 L355.1,158.9 L357.4,162.2 L359.7,165.3 L362.0,168.3 L364.3,171.2 L366.6,173.9 L368.9,176.5 L371.2,179.0 L373.5,181.3 L375.8,183.6 L378.1,185.6 L380.4,187.6 L382.7,189.4 L385.0,191.1 L387.3,192.8 L389.6,194.3 L391.9,195.6 L394.2,196.9 L396.5,198.1 L398.8,199.2 L401.1,200.3 L403.4,201.2 L405.7,202.1 L408.0,202.9 L410.3,203.6 L412.6,204.2 L414.9,204.8 L417.2,205.4 L419.5,205.9 L421.8,206.3 L424.1,206.7 L426.4,207.1 L428.7,207.4 L431.0,207.7 L433.3,208.0 L435.6,208.2 L437.9,208.4 L440.2,208.6 L442.5,208.8 L444.8,209.0 L447.1,209.1 L449.4,209.2 L451.7,209.3 L454.0,209.4 L456.3,209.5 L458.6,209.5 L460.9,209.6 L463.2,209.7 L465.5,209.7 L467.8,209.7 L470.1,209.8 L472.4,209.8 L474.7,209.8 L477.0,209.9 L479.3,209.9 L481.6,209.9 L483.9,209.9 L486.2,209.9 L488.5,209.9 L490.8,209.9 L493.1,210.0 L495.4,210.0 L497.7,210.0 L500.0,210.0" fill="none" stroke-width="1.3" stroke-dasharray="4 4" style="stroke:currentColor"/><path d="M40.0,209.3 L42.3,209.2 L44.6,209.2 L46.9,209.1 L49.2,209.0 L51.5,209.0 L53.8,208.9 L56.1,208.8 L58.4,208.7 L60.7,208.7 L63.0,208.6 L65.3,208.5 L67.6,208.4 L69.9,208.2 L72.2,208.1 L74.5,208.0 L76.8,207.8 L79.1,207.7 L81.4,207.5 L83.7,207.3 L86.0,207.1 L88.3,206.9 L90.6,206.7 L92.9,206.5 L95.2,206.2 L97.5,206.0 L99.8,205.7 L102.1,205.3 L104.4,205.0 L106.7,204.6 L109.0,204.3 L111.3,203.8 L113.6,203.4 L115.9,202.9 L118.2,202.4 L120.5,201.9 L122.8,201.3 L125.1,200.6 L127.4,200.0 L129.7,199.2 L132.0,198.5 L134.3,197.7 L136.6,196.8 L138.9,195.8 L141.2,194.8 L143.5,193.8 L145.8,192.7 L148.1,191.4 L150.4,190.2 L152.7,188.8 L155.0,187.4 L157.3,185.8 L159.6,184.2 L161.9,182.5 L164.2,180.7 L166.5,178.7 L168.8,176.7 L171.1,174.6 L173.4,172.3 L175.7,170.0 L178.0,167.5 L180.3,164.9 L182.6,162.2 L184.9,159.3 L187.2,156.4 L189.5,153.3 L191.8,150.1 L194.1,146.8 L196.4,143.4 L198.7,139.8 L201.0,136.2 L203.3,132.5 L205.6,128.6 L207.9,124.7 L210.2,120.7 L212.5,116.7 L214.8,112.6 L217.1,108.5 L219.4,104.3 L221.7,100.1 L224.0,96.0 L226.3,91.8 L228.6,87.8 L230.9,83.7 L233.2,79.8 L235.5,76.0 L237.8,72.3 L240.1,68.7 L242.4,65.3 L244.7,62.1 L247.0,59.1 L249.3,56.3 L251.6,53.7 L253.9,51.5 L256.2,49.4 L258.5,47.7 L260.8,46.3 L263.1,45.2 L265.4,44.3 L267.7,43.9 L270.0,43.7 L272.3,43.9 L274.6,44.3 L276.9,45.2 L279.2,46.3 L281.5,47.7 L283.8,49.4 L286.1,51.5 L288.4,53.7 L290.7,56.3 L293.0,59.1 L295.3,62.1 L297.6,65.3 L299.9,68.7 L302.2,72.3 L304.5,76.0 L306.8,79.8 L309.1,83.7 L311.4,87.8 L313.7,91.8 L316.0,96.0 L318.3,100.1 L320.6,104.3 L322.9,108.5 L325.2,112.6 L327.5,116.7 L329.8,120.7 L332.1,124.7 L334.4,128.6 L336.7,132.5 L339.0,136.2 L341.3,139.8 L343.6,143.4 L345.9,146.8 L348.2,150.1 L350.5,153.3 L352.8,156.4 L355.1,159.3 L357.4,162.2 L359.7,164.9 L362.0,167.5 L364.3,170.0 L366.6,172.3 L368.9,174.6 L371.2,176.7 L373.5,178.7 L375.8,180.7 L378.1,182.5 L380.4,184.2 L382.7,185.8 L385.0,187.4 L387.3,188.8 L389.6,190.2 L391.9,191.4 L394.2,192.7 L396.5,193.8 L398.8,194.8 L401.1,195.8 L403.4,196.8 L405.7,197.7 L408.0,198.5 L410.3,199.2 L412.6,200.0 L414.9,200.6 L417.2,201.3 L419.5,201.9 L421.8,202.4 L424.1,202.9 L426.4,203.4 L428.7,203.8 L431.0,204.3 L433.3,204.6 L435.6,205.0 L437.9,205.3 L440.2,205.7 L442.5,206.0 L444.8,206.2 L447.1,206.5 L449.4,206.7 L451.7,206.9 L454.0,207.1 L456.3,207.3 L458.6,207.5 L460.9,207.7 L463.2,207.8 L465.5,208.0 L467.8,208.1 L470.1,208.2 L472.4,208.4 L474.7,208.5 L477.0,208.6 L479.3,208.7 L481.6,208.7 L483.9,208.8 L486.2,208.9 L488.5,209.0 L490.8,209.0 L493.1,209.1 L495.4,209.2 L497.7,209.2 L500.0,209.3" fill="none" stroke-width="2.6" style="stroke:var(--accent)"/><line x1="40.0" y1="210.0" x2="500.0" y2="210.0" stroke-width="1" stroke="currentColor"/><line x1="51.0" y1="210.0" x2="51.0" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="51.0" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-4</text><line x1="105.7" y1="210.0" x2="105.7" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="105.7" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-3</text><line x1="160.5" y1="210.0" x2="160.5" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="160.5" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-2</text><line x1="215.2" y1="210.0" x2="215.2" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="215.2" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-1</text><line x1="270.0" y1="210.0" x2="270.0" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="270.0" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="324.8" y1="210.0" x2="324.8" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="324.8" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="379.5" y1="210.0" x2="379.5" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="379.5" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">2</text><line x1="434.3" y1="210.0" x2="434.3" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="434.3" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">3</text><line x1="489.0" y1="210.0" x2="489.0" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="489.0" y="226.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">4</text><text x="270.0" y="137.1" font-size="13" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">95% = 1 − α</text><text x="270.0" y="153.1" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">middle area</text><line x1="146.1" y1="210.0" x2="146.1" y2="141.4" stroke-width="1.6" style="stroke:var(--warn)"/><text x="146.1" y="135.4" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">−t* = −2.262</text><text x="89.3" y="188.6" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">2.5% = α/2</text><line x1="393.9" y1="210.0" x2="393.9" y2="141.4" stroke-width="1.6" style="stroke:var(--warn)"/><text x="393.9" y="135.4" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">+t* = 2.262</text><text x="450.7" y="188.6" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">2.5% = α/2</text><text x="401.4" y="42.9" font-size="10.5" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">t, df = 9 (solid)</text><text x="401.4" y="56.9" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">normal z (dashed): ±1.96</text><text x="270.0" y="246.0" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">standardised distance from the true mean, in standard errors</text></svg><figcaption>For a two-sided 95% interval, put 2.5% in each tail; t* is the cut-off. With a small sample the t curve has fatter tails than the normal, so t* (2.262 for df = 9) is larger than 1.96 and the interval is wider.</figcaption></figure>

**Same data, change one thing** (the class's follow-up examples):

| version | SE $=s/\sqrt n$ | $t^*$ | ME $=t^*\times$SE | 95%/99% CI | width vs first row |
|---|---|---|---|---|---|
| 95%, $n=10$, $s=5$ | 1.581 | 2.262 (df 9) | 3.58 | [66.42, 73.58] | — |
| **99%** ($\alpha=0.01$), $n=10$, $s=5$ | 1.581 | **3.250** (df 9) | 5.14 | [64.86, 75.14] | **wider** — bigger $t^*$ |
| 95%, $n=10$, $s=8$ | **2.530** | 2.262 | 5.72 | [64.28, 75.72] | **wider** — bigger SE |
| 95%, **$n=5$**, $s=5$ | **2.236** | **2.776** (df 4) | 6.21 | [63.79, 76.21] | **wider** — bigger SE **and** $t^*$ |

<figure class="svgfig"><svg viewBox="0 0 540 222" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>How confidence level, spread and sample size change the CI</title><text x="160.0" y="34.0" font-size="11" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">95%, n = 10, s = 5</text><line x1="266.8" y1="30.0" x2="423.2" y2="30.0" stroke-width="4" style="stroke:var(--ex)"/><line x1="266.8" y1="23.0" x2="266.8" y2="37.0" stroke-width="2" style="stroke:var(--ex)"/><line x1="423.2" y1="23.0" x2="423.2" y2="37.0" stroke-width="2" style="stroke:var(--ex)"/><circle cx="345.0" cy="30.0" r="4" style="fill:var(--ex)"/><text x="345.0" y="21.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">±3.58</text><text x="262.8" y="48.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">66.42</text><text x="427.2" y="48.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">73.58</text><text x="160.0" y="72.0" font-size="11" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">99%, n = 10, s = 5</text><line x1="232.6" y1="68.0" x2="457.4" y2="68.0" stroke-width="4" style="stroke:var(--accent)"/><line x1="232.6" y1="61.0" x2="232.6" y2="75.0" stroke-width="2" style="stroke:var(--accent)"/><line x1="457.4" y1="61.0" x2="457.4" y2="75.0" stroke-width="2" style="stroke:var(--accent)"/><circle cx="345.0" cy="68.0" r="4" style="fill:var(--accent)"/><text x="345.0" y="59.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">±5.14</text><text x="228.6" y="86.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">64.86</text><text x="461.4" y="86.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">75.14</text><text x="160.0" y="110.0" font-size="11" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">95%, n = 10, s = 8</text><line x1="219.8" y1="106.0" x2="470.2" y2="106.0" stroke-width="4" style="stroke:var(--def)"/><line x1="219.8" y1="99.0" x2="219.8" y2="113.0" stroke-width="2" style="stroke:var(--def)"/><line x1="470.2" y1="99.0" x2="470.2" y2="113.0" stroke-width="2" style="stroke:var(--def)"/><circle cx="345.0" cy="106.0" r="4" style="fill:var(--def)"/><text x="345.0" y="97.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">±5.72</text><text x="215.8" y="124.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">64.28</text><text x="474.2" y="124.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">75.72</text><text x="160.0" y="148.0" font-size="11" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">95%, n = 5, s = 5</text><line x1="209.2" y1="144.0" x2="480.8" y2="144.0" stroke-width="4" style="stroke:var(--thm)"/><line x1="209.2" y1="137.0" x2="209.2" y2="151.0" stroke-width="2" style="stroke:var(--thm)"/><line x1="480.8" y1="137.0" x2="480.8" y2="151.0" stroke-width="2" style="stroke:var(--thm)"/><circle cx="345.0" cy="144.0" r="4" style="fill:var(--thm)"/><text x="345.0" y="135.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">±6.21</text><text x="205.2" y="162.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">63.79</text><text x="484.8" y="162.0" font-size="9.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">76.21</text><line x1="170.0" y1="176.0" x2="520.0" y2="176.0" stroke-width="1" stroke="currentColor"/><line x1="170.0" y1="176.0" x2="170.0" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="170.0" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">62</text><line x1="213.8" y1="176.0" x2="213.8" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="213.8" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">64</text><line x1="257.5" y1="176.0" x2="257.5" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="257.5" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">66</text><line x1="301.2" y1="176.0" x2="301.2" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="301.2" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">68</text><line x1="345.0" y1="176.0" x2="345.0" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="345.0" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">70</text><line x1="388.8" y1="176.0" x2="388.8" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="388.8" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">72</text><line x1="432.5" y1="176.0" x2="432.5" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="432.5" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">74</text><line x1="476.2" y1="176.0" x2="476.2" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="476.2" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">76</text><line x1="520.0" y1="176.0" x2="520.0" y2="180.0" stroke-width="1" stroke="currentColor"/><text x="520.0" y="192.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">78</text><text x="345.0" y="208.0" font-size="11" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">exam score (sample mean x̄ = 70 in every case)</text></svg><figcaption>The class example (x̄ = 70) four ways. Higher confidence → bigger t*; bigger s → bigger SE; smaller n → bigger SE <b>and</b> bigger t* (fewer degrees of freedom). Each makes the interval wider.</figcaption></figure>

**Critical values, in case they are given** (two-sided):

| df | 90% ($t^*_{0.95}$) | 95% ($t^*_{0.975}$) | 99% ($t^*_{0.995}$) |
|---|---|---|---|
| 4 | 2.132 | 2.776 | 4.604 |
| 9 | 1.833 | 2.262 | 3.250 |
| ∞ (normal $z^*$) | 1.645 | 1.960 | 2.576 |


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

:::example BS-class. The class bootstrap (28 Nov): how certain is $\bar x=70$?
**Question.** Five students scored $60, 65, 70, 75, 80$, so $\bar x=70$. How certain are we that the population mean is also about 70? Build a 95% bootstrap confidence interval for the mean.

The class introduced the bootstrap (Efron) as the **alternative to the t-distribution**: no $t^*$ and no formula for SE — the data themselves show how much the mean can vary.

**Steps (class):**
1. Start with the original values.
2. Randomly select **5** values **with replacement** — each value is put back before the next pick, so **duplicates are possible**.
3. Calculate the mean of this bootstrap sample.
4. Repeat many times (10,000 or 100,000).
5. Use the collected means to get the CI: the **2.5th and 97.5th percentiles**.

<figure class="svgfig"><svg viewBox="0 0 540 164" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Bootstrap resampling from the class example</title><text x="20.0" y="24.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">original sample (n = 5)</text><rect x="20" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="36.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">60</text><rect x="56" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="72.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">65</text><rect x="92" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="108.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">70</text><rect x="128" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="144.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">75</text><rect x="164" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="180.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">80</text><text x="208.0" y="51.0" font-size="12" text-anchor="start" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">x̄ = 70</text><text x="300.0" y="24.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">draw 5 WITH replacement, B times</text><rect x="300" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="316.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">60</text><rect x="336" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="352.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">65</text><rect x="372" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="388.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">70</text><rect x="408" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="424.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">75</text><rect x="444" y="34" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="460.0" y="50.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">80</text><text x="488.0" y="51.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">x̄* = 70</text><rect x="300" y="68" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="316.0" y="84.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">65</text><rect x="336" y="68" width="32" height="24" rx="5" style="fill:var(--accent)" fill-opacity=".3" stroke="currentColor" stroke-opacity=".45"/><text x="352.0" y="84.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">70</text><rect x="372" y="68" width="32" height="24" rx="5" style="fill:var(--accent)" fill-opacity=".3" stroke="currentColor" stroke-opacity=".45"/><text x="388.0" y="84.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">70</text><rect x="408" y="68" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="424.0" y="84.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">75</text><rect x="444" y="68" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="460.0" y="84.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">80</text><text x="488.0" y="85.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">x̄* = 72</text><rect x="300" y="102" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="316.0" y="118.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">60</text><rect x="336" y="102" width="32" height="24" rx="5" style="fill:var(--accent)" fill-opacity=".3" stroke="currentColor" stroke-opacity=".45"/><text x="352.0" y="118.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">65</text><rect x="372" y="102" width="32" height="24" rx="5" style="fill:var(--accent)" fill-opacity=".3" stroke="currentColor" stroke-opacity=".45"/><text x="388.0" y="118.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">65</text><rect x="408" y="102" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="424.0" y="118.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">75</text><rect x="444" y="102" width="32" height="24" rx="5" fill="currentColor" fill-opacity=".06" stroke="currentColor" stroke-opacity=".45"/><text x="460.0" y="118.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">80</text><text x="488.0" y="119.0" font-size="11.5" text-anchor="start" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">x̄* = 69</text><line x1="258.0" y1="46.0" x2="294.0" y2="46.0" stroke-width="1.6" style="stroke:var(--accent)"/><line x1="258.0" y1="46.0" x2="294.0" y2="80.0" stroke-width="1.6" style="stroke:var(--accent)"/><line x1="258.0" y1="46.0" x2="294.0" y2="114.0" stroke-width="1.6" style="stroke:var(--accent)"/><text x="300.0" y="152.0" font-size="11" text-anchor="start" fill="currentColor" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">… repeat 10,000 times → 10,000 values of x̄*</text><text x="20.0" y="90.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">shaded chips = a value</text><text x="20.0" y="104.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">picked twice (allowed);</text><text x="20.0" y="118.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">some values are left out</text></svg><figcaption>The three resamples written in class (28 Nov). Each resample has the same size as the data; because we put each value back before the next draw, duplicates are possible.</figcaption></figure>

| bootstrap sample (class) | mean |
|---|---|
| 60, 65, 70, 75, 80 | 70 |
| 65, 70, 70, 75, 80 | 72 |
| 60, 65, 65, 75, 80 | 69 |
| … | 75, 68, … |

**Step 6 — Draw the bootstrap distribution** (a histogram of all the collected means) and cut off 2.5% in each tail:

<figure class="svgfig"><svg viewBox="0 0 540 246" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Exact bootstrap distribution of the mean</title><line x1="50.0" y1="200.0" x2="510.0" y2="200.0" stroke-width="1" stroke="currentColor"/><line x1="50.0" y1="200.0" x2="50.0" y2="30.0" stroke-width="1" stroke="currentColor"/><line x1="70.9" y1="200.0" x2="70.9" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="70.9" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">60</text><line x1="112.7" y1="200.0" x2="112.7" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="112.7" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">62</text><line x1="154.5" y1="200.0" x2="154.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="154.5" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">64</text><line x1="196.4" y1="200.0" x2="196.4" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="196.4" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">66</text><line x1="238.2" y1="200.0" x2="238.2" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="238.2" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">68</text><line x1="280.0" y1="200.0" x2="280.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="280.0" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">70</text><line x1="321.8" y1="200.0" x2="321.8" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="321.8" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">72</text><line x1="363.6" y1="200.0" x2="363.6" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="363.6" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">74</text><line x1="405.5" y1="200.0" x2="405.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="405.5" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">76</text><line x1="447.3" y1="200.0" x2="447.3" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="447.3" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">78</text><line x1="489.1" y1="200.0" x2="489.1" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="489.1" y="216.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">80</text><line x1="46.0" y1="200.0" x2="50.0" y2="200.0" stroke-width="1" stroke="currentColor"/><text x="43.0" y="204.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="50.0" y1="200.0" x2="510.0" y2="200.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="46.0" y1="157.5" x2="50.0" y2="157.5" stroke-width="1" stroke="currentColor"/><text x="43.0" y="161.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">100</text><line x1="50.0" y1="157.5" x2="510.0" y2="157.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="46.0" y1="115.0" x2="50.0" y2="115.0" stroke-width="1" stroke="currentColor"/><text x="43.0" y="119.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">200</text><line x1="50.0" y1="115.0" x2="510.0" y2="115.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="46.0" y1="72.5" x2="50.0" y2="72.5" stroke-width="1" stroke="currentColor"/><text x="43.0" y="76.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">300</text><line x1="50.0" y1="72.5" x2="510.0" y2="72.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="46.0" y1="30.0" x2="50.0" y2="30.0" stroke-width="1" stroke="currentColor"/><text x="43.0" y="34.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">400</text><line x1="50.0" y1="30.0" x2="510.0" y2="30.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><text x="280.0" y="234.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">bootstrap sample mean x̄*</text><text transform="translate(12,115.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">how many of 3,125</text><rect x="62.3" y="199.6" width="17.1" height="0.4" style="fill:var(--warn)" fill-opacity=".55"/><rect x="83.2" y="197.9" width="17.1" height="2.1" style="fill:var(--warn)" fill-opacity=".55"/><rect x="104.2" y="193.6" width="17.1" height="6.4" style="fill:var(--warn)" fill-opacity=".55"/><rect x="125.1" y="185.1" width="17.1" height="14.9" style="fill:var(--warn)" fill-opacity=".55"/><rect x="146.0" y="170.2" width="17.1" height="29.8" style="fill:var(--ex)" fill-opacity=".55"/><rect x="166.9" y="148.6" width="17.1" height="51.4" style="fill:var(--ex)" fill-opacity=".55"/><rect x="187.8" y="121.4" width="17.1" height="78.6" style="fill:var(--ex)" fill-opacity=".55"/><rect x="208.7" y="91.6" width="17.1" height="108.4" style="fill:var(--ex)" fill-opacity=".55"/><rect x="229.6" y="64.0" width="17.1" height="136.0" style="fill:var(--ex)" fill-opacity=".55"/><rect x="250.5" y="44.9" width="17.1" height="155.1" style="fill:var(--ex)" fill-opacity=".55"/><rect x="271.4" y="38.1" width="17.1" height="161.9" style="fill:var(--ex)" fill-opacity=".55"/><rect x="292.3" y="44.9" width="17.1" height="155.1" style="fill:var(--ex)" fill-opacity=".55"/><rect x="313.2" y="64.0" width="17.1" height="136.0" style="fill:var(--ex)" fill-opacity=".55"/><rect x="334.2" y="91.6" width="17.1" height="108.4" style="fill:var(--ex)" fill-opacity=".55"/><rect x="355.1" y="121.4" width="17.1" height="78.6" style="fill:var(--ex)" fill-opacity=".55"/><rect x="376.0" y="148.6" width="17.1" height="51.4" style="fill:var(--ex)" fill-opacity=".55"/><rect x="396.9" y="170.2" width="17.1" height="29.8" style="fill:var(--ex)" fill-opacity=".55"/><rect x="417.8" y="185.1" width="17.1" height="14.9" style="fill:var(--warn)" fill-opacity=".55"/><rect x="438.7" y="193.6" width="17.1" height="6.4" style="fill:var(--warn)" fill-opacity=".55"/><rect x="459.6" y="197.9" width="17.1" height="2.1" style="fill:var(--warn)" fill-opacity=".55"/><rect x="480.5" y="199.6" width="17.1" height="0.4" style="fill:var(--warn)" fill-opacity=".55"/><line x1="154.5" y1="200.0" x2="154.5" y2="22.0" stroke-width="2" style="stroke:var(--accent)"/><text x="154.5" y="16.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">2.5th percentile = 64</text><line x1="405.5" y1="200.0" x2="405.5" y2="22.0" stroke-width="2" style="stroke:var(--accent)"/><text x="405.5" y="16.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">97.5th percentile = 76</text><text x="280.0" y="16.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">← middle 95% →</text></svg><figcaption>Every one of the 5⁵ = 3,125 equally likely resamples of {60, 65, 70, 75, 80}, computed exactly. Cutting off the lowest and highest 2.5% leaves <b>[64, 76]</b> — the class answer. (56 of 3,125 = 1.8% lie below 64; the same above 76.)</figcaption></figure>

**Result: 95% bootstrap CI = [64, 76].** We are 95% confident the population mean score lies between 64 and 76.

**Compare with the t-interval for the same data:** $s=\sqrt{250/4}=7.91$, $\text{SE}=7.91/\sqrt5=3.54$, $t^*_{0.975,4}=2.776$ → $70\pm9.82=[60.18,\ 79.82]$. The bootstrap interval is narrower here because with only 5 values the resamples can never go outside 60–80; ==the bootstrap works best when the sample is not tiny==.
:::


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

:::exam What the class said about the final (28 Nov)
- **Numerical problems; Module 3 is the exam.**
- **5–6 plots:** interpret them and answer short questions about them.
- **A problem to compute a CI.**
- **Scenarios: "do you think the CI will be narrower or wider?" — do the analysis.** Answer with the formula: width $=2\times t^*\times s/\sqrt n$, so ask what happens to $t^*$, to $s$ and to $n$.
:::

**Narrower or wider? (answers hidden — say which part of $t^*\times s/\sqrt n$ changes)**

:::question W1. A hospital increases its sample from 50 to 200 patients.
:::solution Answer
**Narrower** — about **half** as wide: $\sqrt{200/50}=2$, so the SE halves (and $t^*$ shrinks slightly with more df).
:::
:::

:::question W2. An analyst reports a 90% CI instead of a 95% CI from the same data.
:::solution Answer
**Narrower** — a lower confidence level needs a smaller critical value ($t^*_{0.95}<t^*_{0.975}$). The price: the procedure misses the true value more often (10% instead of 5%).
:::
:::

:::question W3. The same survey is run in a city where incomes vary much more.
:::solution Answer
**Wider** — larger $s$ gives a larger SE.
:::
:::

:::question W4. A sensor logs every minute; 10,000 strongly correlated readings are treated as 10,000 independent observations.
:::solution Answer
The reported CI is **too narrow** — the effective sample size is far smaller than 10,000 because neighbouring readings repeat each other. The honest CI is **wider** (use a block bootstrap or aggregate first).
:::
:::

:::question W5. The bootstrap is rerun with B = 100,000 resamples instead of 1,000.
:::solution Answer
**About the same width** — more resamples only make the percentiles more stable (less simulation noise). Only more **data** ($n$) narrows the interval.
:::
:::

:::question W6. A volunteer online poll of 1 million users estimates average screen time.
:::solution Answer
**Very narrow** (huge $n$), but probably around the **wrong value**: volunteers are not representative (selection bias). ==A narrow CI is precise, not necessarily accurate.==
:::
:::

:::question W7. Extreme values are removed before computing the CI.
:::solution Answer
**Narrower** ($s$ falls), but if those values were real the interval is now **biased** and overconfident — flag outliers, do not silently delete them.
:::
:::

:::question W8. A small pilot (n = 8) is compared with a study of the same size that uses the population SD σ (known) instead of s.
:::solution Answer
The known-σ interval is **narrower**: it uses $z^*=1.96$ instead of $t^*_{0.975,7}=2.365$. The t-interval is wider to pay for estimating the SD from only 8 points.
:::
:::

## 8. Hypotheses, p-values and the conclusion

### 8.0 Start here — what a hypothesis-testing question looks like

> **Notes wording** — “Hypothesis testing provides a formal framework for using sample data to evaluate claims about a population or data-generating process.” (§3.8)

**The idea in one picture: a courtroom.** $H_0$ is "innocent" — the boring, no-effect claim we assume unless the evidence is strong. The data are the evidence. The p-value says how surprising the evidence would be **if $H_0$ were true**. Very surprising (small $p$) → **reject $H_0$** ("guilty"). Not surprising enough → **fail to reject $H_0$** ("not guilty") — which is **not** the same as proving innocence.

:::exam The five steps — every hypothesis question is some of these
1. **Hypotheses.** $H_0$: no effect / no difference / equals the reference value. $H_1$: the departure you want to detect (two-sided "≠" unless a direction was fixed in advance). Give a one-line reason.
2. **Test statistic.** $T=\dfrac{\text{estimate}-\text{null value}}{\text{standard error}}$ — for a mean, $T=\dfrac{\bar x-\mu_0}{s/\sqrt n}$ (§3.8.2).
3. **p-value.** Usually **given**. Define it in the notes' words and interpret it.
4. **Decision.** $p\le\alpha$ → reject $H_0$; $p>\alpha$ → fail to reject.
5. **Conclusion in context**, plus (if asked) what a Type I / Type II error would mean here and what changes power.
:::

:::example H-0. A full exam-style question, answered the way you would write it
**Question.** A machine should fill bottles with 500 mL. A sample of $n=25$ bottles has mean $\bar x=503$ mL and SD $s=5$ mL.
(a) State $H_0$ and $H_1$ with reasoning. (b) Compute the test statistic. (c) The p-value is $0.006$: define it and interpret it. (d) Decide at $\alpha=0.05$ and write the conclusion. (e) What would a Type I and a Type II error mean here? (f) Give two ways to increase power.

**(a)** $H_0:\mu=500$ — the machine is correctly centred (the reference condition we test against). $H_1:\mu\neq500$ — it is off-centre in either direction; two-sided because over- and under-filling both matter and no direction was fixed in advance.

**(b)** $\text{SE}=\dfrac{s}{\sqrt n}=\dfrac{5}{\sqrt{25}}=1$, so $T=\dfrac{503-500}{1}=3$: the sample mean is 3 standard errors above 500.

**(c)** “A p-value is the probability, calculated under the null hypothesis and the specified statistical model, of obtaining a test statistic at least as incompatible with the null hypothesis as the value actually observed.” Here: **if** the machine were truly centred at 500 mL, a sample mean at least this far from 500 would occur only about 0.6% of the time. It is **not** a 0.6% chance that $H_0$ is true.

**(d)** $p=0.006\le0.05$ → **reject $H_0$**. Conclusion: there is statistically significant evidence at the 5% level that the mean fill differs from 500 mL (the sample suggests over-filling by about 3 mL).

**(e)** **Type I:** concluding the machine is off-centre when it is actually fine → unnecessary shutdown and recalibration. **Type II:** missing a real drift → wrongly filled bottles keep shipping.

**(f)** A larger sample, less variable (more precise) measurements, a larger true effect, or a less strict $\alpha$ — each raises power $=1-\beta$.
:::

| what the syllabus lists (§7) | how it is asked | answered in |
|---|---|---|
| formulate $H_0$/$H_1$ with reasoning | "State the hypotheses for this scenario" | H-0 (a), the table below, H-3 |
| define and interpret the p-value | "What does $p=0.03$ mean?" / true–false | H-0 (c), H-5 |
| reject or fail to reject; conclusion | "Decide at $\alpha=0.05$ and conclude" | H-0 (d), H-1 |
| Type I / Type II | "Which error is this, and what does it cost?" | H-0 (e), H-2 |
| Type I from a confusion matrix | "Estimate the Type I error rate" | §9 |
| power | "What increases power?" / $\beta\to$ power | H-0 (f), H-4 |

**Definitions to write word for word (notes, §3.8):**
- “A Type I error occurs when the null hypothesis is rejected even though it is true.” $\alpha=P(\text{reject }H_0\mid H_0\text{ true})$.
- “A Type II error occurs when the null hypothesis is not rejected even though the relevant alternative is true.” $\beta=P(\text{do not reject }H_0\mid H_1\text{ true})$.
- “Power is the probability that a specified effect will be detected by the statistical test under the assumed conditions.” Power $=1-\beta$.
- A non-significant result “should be interpreted as insufficient evidence to reject” $H_0$, not as proof that $H_0$ is true.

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

<figure class="svgfig"><svg viewBox="0 0 540 246" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>A two-sided p-value as tail area</title><path d="M40.0,200.0 L40.0,199.9 L42.3,199.9 L44.6,199.9 L46.9,199.9 L49.2,199.9 L51.5,199.9 L53.8,199.9 L56.1,199.8 L58.4,199.8 L60.7,199.8 L63.0,199.8 L65.3,199.7 L67.6,199.7 L69.9,199.6 L72.2,199.6 L74.5,199.5 L76.8,199.4 L79.1,199.3 L81.4,199.3 L83.7,199.2 L86.0,199.0 L88.3,198.9 L90.6,198.8 L92.9,198.6 L95.2,198.4 L97.5,198.2 L99.8,198.0 L102.1,197.7 L104.4,197.4 L106.7,197.1 L109.0,196.8 L111.3,196.4 L113.6,196.0 L115.9,195.5 L118.2,195.0 L120.5,194.5 L122.8,193.9 L125.1,193.3 L127.4,192.5 L129.7,191.8 L132.0,190.9 L134.3,190.0 L136.6,189.1 L138.9,188.0 L141.2,186.9 L143.5,185.6 L145.2,184.7 L145.2,200.0 Z" style="fill:var(--warn)" fill-opacity="0.55" stroke="none"/><path d="M394.8,200.0 L394.8,184.7 L396.5,185.6 L398.8,186.9 L401.1,188.0 L403.4,189.1 L405.7,190.0 L408.0,190.9 L410.3,191.8 L412.6,192.5 L414.9,193.3 L417.2,193.9 L419.5,194.5 L421.8,195.0 L424.1,195.5 L426.4,196.0 L428.7,196.4 L431.0,196.8 L433.3,197.1 L435.6,197.4 L437.9,197.7 L440.2,198.0 L442.5,198.2 L444.8,198.4 L447.1,198.6 L449.4,198.8 L451.7,198.9 L454.0,199.0 L456.3,199.2 L458.6,199.3 L460.9,199.3 L463.2,199.4 L465.5,199.5 L467.8,199.6 L470.1,199.6 L472.4,199.7 L474.7,199.7 L477.0,199.8 L479.3,199.8 L481.6,199.8 L483.9,199.8 L486.2,199.9 L488.5,199.9 L490.8,199.9 L493.1,199.9 L495.4,199.9 L497.7,199.9 L500.0,199.9 L500.0,200.0 Z" style="fill:var(--warn)" fill-opacity="0.55" stroke="none"/><path d="M40.0,199.9 L42.3,199.9 L44.6,199.9 L46.9,199.9 L49.2,199.9 L51.5,199.9 L53.8,199.9 L56.1,199.8 L58.4,199.8 L60.7,199.8 L63.0,199.8 L65.3,199.7 L67.6,199.7 L69.9,199.6 L72.2,199.6 L74.5,199.5 L76.8,199.4 L79.1,199.3 L81.4,199.3 L83.7,199.2 L86.0,199.0 L88.3,198.9 L90.6,198.8 L92.9,198.6 L95.2,198.4 L97.5,198.2 L99.8,198.0 L102.1,197.7 L104.4,197.4 L106.7,197.1 L109.0,196.8 L111.3,196.4 L113.6,196.0 L115.9,195.5 L118.2,195.0 L120.5,194.5 L122.8,193.9 L125.1,193.3 L127.4,192.5 L129.7,191.8 L132.0,190.9 L134.3,190.0 L136.6,189.1 L138.9,188.0 L141.2,186.9 L143.5,185.6 L145.8,184.3 L148.1,182.9 L150.4,181.4 L152.7,179.8 L155.0,178.1 L157.3,176.3 L159.6,174.4 L161.9,172.4 L164.2,170.3 L166.5,168.0 L168.8,165.7 L171.1,163.2 L173.4,160.6 L175.7,157.9 L178.0,155.1 L180.3,152.2 L182.6,149.1 L184.9,146.0 L187.2,142.7 L189.5,139.4 L191.8,136.0 L194.1,132.4 L196.4,128.8 L198.7,125.1 L201.0,121.4 L203.3,117.6 L205.6,113.8 L207.9,109.9 L210.2,106.0 L212.5,102.1 L214.8,98.1 L217.1,94.2 L219.4,90.4 L221.7,86.5 L224.0,82.7 L226.3,79.0 L228.6,75.4 L230.9,71.9 L233.2,68.4 L235.5,65.1 L237.8,62.0 L240.1,58.9 L242.4,56.1 L244.7,53.4 L247.0,50.9 L249.3,48.7 L251.6,46.6 L253.9,44.7 L256.2,43.1 L258.5,41.7 L260.8,40.6 L263.1,39.7 L265.4,39.0 L267.7,38.7 L270.0,38.5 L272.3,38.7 L274.6,39.0 L276.9,39.7 L279.2,40.6 L281.5,41.7 L283.8,43.1 L286.1,44.7 L288.4,46.6 L290.7,48.7 L293.0,50.9 L295.3,53.4 L297.6,56.1 L299.9,58.9 L302.2,62.0 L304.5,65.1 L306.8,68.4 L309.1,71.9 L311.4,75.4 L313.7,79.0 L316.0,82.7 L318.3,86.5 L320.6,90.4 L322.9,94.2 L325.2,98.1 L327.5,102.1 L329.8,106.0 L332.1,109.9 L334.4,113.8 L336.7,117.6 L339.0,121.4 L341.3,125.1 L343.6,128.8 L345.9,132.4 L348.2,136.0 L350.5,139.4 L352.8,142.7 L355.1,146.0 L357.4,149.1 L359.7,152.2 L362.0,155.1 L364.3,157.9 L366.6,160.6 L368.9,163.2 L371.2,165.7 L373.5,168.0 L375.8,170.3 L378.1,172.4 L380.4,174.4 L382.7,176.3 L385.0,178.1 L387.3,179.8 L389.6,181.4 L391.9,182.9 L394.2,184.3 L396.5,185.6 L398.8,186.9 L401.1,188.0 L403.4,189.1 L405.7,190.0 L408.0,190.9 L410.3,191.8 L412.6,192.5 L414.9,193.3 L417.2,193.9 L419.5,194.5 L421.8,195.0 L424.1,195.5 L426.4,196.0 L428.7,196.4 L431.0,196.8 L433.3,197.1 L435.6,197.4 L437.9,197.7 L440.2,198.0 L442.5,198.2 L444.8,198.4 L447.1,198.6 L449.4,198.8 L451.7,198.9 L454.0,199.0 L456.3,199.2 L458.6,199.3 L460.9,199.3 L463.2,199.4 L465.5,199.5 L467.8,199.6 L470.1,199.6 L472.4,199.7 L474.7,199.7 L477.0,199.8 L479.3,199.8 L481.6,199.8 L483.9,199.8 L486.2,199.9 L488.5,199.9 L490.8,199.9 L493.1,199.9 L495.4,199.9 L497.7,199.9 L500.0,199.9" fill="none" stroke-width="2.6" style="stroke:var(--def)"/><line x1="40.0" y1="200.0" x2="500.0" y2="200.0" stroke-width="1" stroke="currentColor"/><line x1="40.0" y1="200.0" x2="40.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="40.0" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-4</text><line x1="97.5" y1="200.0" x2="97.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="97.5" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-3</text><line x1="155.0" y1="200.0" x2="155.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="155.0" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-2</text><line x1="212.5" y1="200.0" x2="212.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="212.5" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">-1</text><line x1="270.0" y1="200.0" x2="270.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="270.0" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="327.5" y1="200.0" x2="327.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="327.5" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="385.0" y1="200.0" x2="385.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="385.0" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">2</text><line x1="442.5" y1="200.0" x2="442.5" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="442.5" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">3</text><line x1="500.0" y1="200.0" x2="500.0" y2="204.0" stroke-width="1" stroke="currentColor"/><text x="500.0" y="216.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">4</text><line x1="157.3" y1="200.0" x2="157.3" y2="119.0" stroke-width="1.4" stroke-dasharray="4 3" stroke="currentColor"/><text x="157.3" y="114.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">−1.96</text><line x1="382.7" y1="200.0" x2="382.7" y2="119.0" stroke-width="1.4" stroke-dasharray="4 3" stroke="currentColor"/><text x="382.7" y="114.0" font-size="10" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1.96</text><line x1="394.8" y1="200.0" x2="394.8" y2="78.6" stroke-width="2.2" style="stroke:var(--warn)"/><text x="398.8" y="72.6" font-size="11" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">observed z = 2.17</text><text x="178.0" y="46.2" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">distribution if H₀ were true</text><text x="454.0" y="159.5" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">p = both shaded tails</text><text x="454.0" y="173.5" font-size="10.5" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">= 0.030</text><text x="270.0" y="236.0" font-size="11.5" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">p = 0.030 ≤ α = 0.05 (observed z is beyond ±1.96) → reject H₀</text></svg><figcaption>The p-value is the area, under the H₀ curve, at least as extreme as what we observed (both tails for a two-sided test). It is a statement about the data assuming H₀ — not the probability that H₀ is true.</figcaption></figure>

**Class notes (§3.9.3):** $H_0$ — the intervention has **no impact**; $H_1$ — it **has** an impact. Report $p<0.05$ or $p<0.001$; ==a p-value is never exactly 0== (write $p<0.001$, not $p=0$).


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

<figure class="svgfig"><svg viewBox="0 0 540 240" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Type I and Type II errors as areas</title><path d="M289.1,200.0 L289.1,88.0 L291.8,82.8 L294.4,77.8 L297.0,72.9 L299.7,68.2 L302.3,63.7 L304.9,59.6 L307.6,55.7 L310.2,52.1 L312.8,48.9 L315.5,46.1 L318.1,43.7 L320.8,41.8 L323.4,40.3 L326.0,39.2 L328.7,38.6 L331.3,38.5 L333.9,38.9 L336.6,39.8 L339.2,41.1 L341.8,42.9 L344.5,45.1 L347.1,47.7 L349.8,50.8 L352.4,54.2 L355.0,57.9 L357.7,62.0 L360.3,66.3 L362.9,70.9 L365.6,75.7 L368.2,80.7 L370.8,85.8 L373.5,91.0 L376.1,96.3 L378.7,101.7 L381.4,107.0 L384.0,112.3 L386.7,117.5 L389.3,122.7 L391.9,127.7 L394.6,132.7 L397.2,137.4 L399.8,142.0 L402.5,146.5 L405.1,150.7 L407.7,154.7 L410.4,158.5 L413.0,162.2 L415.7,165.6 L418.3,168.8 L420.9,171.7 L423.6,174.5 L426.2,177.1 L428.8,179.4 L431.5,181.6 L434.1,183.6 L436.7,185.4 L439.4,187.1 L442.0,188.6 L444.6,190.0 L447.3,191.2 L449.9,192.3 L452.6,193.3 L455.2,194.1 L457.8,194.9 L460.5,195.6 L463.1,196.2 L465.7,196.7 L468.4,197.2 L471.0,197.6 L473.6,198.0 L476.3,198.3 L478.9,198.5 L481.5,198.8 L484.2,198.9 L486.8,199.1 L489.5,199.3 L492.1,199.4 L494.7,199.5 L497.4,199.6 L500.0,199.6 L500.0,200.0 Z" style="fill:var(--ex)" fill-opacity="0.2" stroke="none"/><path d="M40.0,200.0 L40.0,200.0 L43.1,200.0 L46.2,200.0 L49.3,200.0 L52.5,200.0 L55.6,200.0 L58.7,200.0 L61.8,200.0 L64.9,200.0 L68.0,200.0 L71.1,200.0 L74.3,200.0 L77.4,200.0 L80.5,200.0 L83.6,200.0 L86.7,200.0 L89.8,200.0 L92.9,200.0 L96.1,200.0 L99.2,200.0 L102.3,200.0 L105.4,200.0 L108.5,200.0 L111.6,200.0 L114.7,200.0 L117.9,200.0 L121.0,200.0 L124.1,200.0 L127.2,200.0 L130.3,200.0 L133.4,200.0 L136.5,199.9 L139.7,199.9 L142.8,199.9 L145.9,199.9 L149.0,199.9 L152.1,199.8 L155.2,199.8 L158.3,199.7 L161.4,199.6 L164.6,199.5 L167.7,199.4 L170.8,199.3 L173.9,199.1 L177.0,198.9 L180.1,198.7 L183.2,198.4 L186.4,198.1 L189.5,197.7 L192.6,197.2 L195.7,196.7 L198.8,196.0 L201.9,195.3 L205.0,194.4 L208.2,193.4 L211.3,192.2 L214.4,190.9 L217.5,189.4 L220.6,187.7 L223.7,185.8 L226.8,183.7 L230.0,181.3 L233.1,178.7 L236.2,175.8 L239.3,172.6 L242.4,169.2 L245.5,165.4 L248.6,161.4 L251.8,157.0 L254.9,152.4 L258.0,147.4 L261.1,142.2 L264.2,136.8 L267.3,131.1 L270.4,125.2 L273.6,119.2 L276.7,113.0 L279.8,106.8 L282.9,100.5 L286.0,94.2 L289.1,88.0 L289.1,200.0 Z" style="fill:var(--thm)" fill-opacity="0.45" stroke="none"/><path d="M289.1,200.0 L289.1,158.3 L291.8,161.9 L294.4,165.3 L297.0,168.5 L299.7,171.5 L302.3,174.3 L304.9,176.9 L307.6,179.3 L310.2,181.5 L312.8,183.5 L315.5,185.3 L318.1,187.0 L320.8,188.5 L323.4,189.9 L326.0,191.1 L328.7,192.2 L331.3,193.2 L333.9,194.1 L336.6,194.8 L339.2,195.5 L341.8,196.2 L344.5,196.7 L347.1,197.2 L349.8,197.6 L352.4,197.9 L355.0,198.2 L357.7,198.5 L360.3,198.7 L362.9,198.9 L365.6,199.1 L368.2,199.3 L370.8,199.4 L373.5,199.5 L376.1,199.6 L378.7,199.6 L381.4,199.7 L384.0,199.8 L386.7,199.8 L389.3,199.8 L391.9,199.9 L394.6,199.9 L397.2,199.9 L399.8,199.9 L402.5,199.9 L405.1,200.0 L407.7,200.0 L410.4,200.0 L413.0,200.0 L415.7,200.0 L418.3,200.0 L420.9,200.0 L423.6,200.0 L426.2,200.0 L428.8,200.0 L431.5,200.0 L434.1,200.0 L436.7,200.0 L439.4,200.0 L442.0,200.0 L444.6,200.0 L447.3,200.0 L449.9,200.0 L452.6,200.0 L455.2,200.0 L457.8,200.0 L460.5,200.0 L463.1,200.0 L465.7,200.0 L468.4,200.0 L471.0,200.0 L473.6,200.0 L476.3,200.0 L478.9,200.0 L481.5,200.0 L484.2,200.0 L486.8,200.0 L489.5,200.0 L492.1,200.0 L494.7,200.0 L497.4,200.0 L500.0,200.0 L500.0,200.0 Z" style="fill:var(--warn)" fill-opacity="0.6" stroke="none"/><path d="M40.0,199.6 L42.3,199.6 L44.6,199.5 L46.9,199.4 L49.2,199.3 L51.5,199.2 L53.8,199.1 L56.1,198.9 L58.4,198.8 L60.7,198.6 L63.0,198.3 L65.3,198.1 L67.6,197.8 L69.9,197.5 L72.2,197.1 L74.5,196.7 L76.8,196.2 L79.1,195.7 L81.4,195.1 L83.7,194.5 L86.0,193.7 L88.3,192.9 L90.6,192.1 L92.9,191.1 L95.2,190.0 L97.5,188.9 L99.8,187.6 L102.1,186.2 L104.4,184.7 L106.7,183.0 L109.0,181.2 L111.3,179.3 L113.6,177.3 L115.9,175.0 L118.2,172.7 L120.5,170.2 L122.8,167.5 L125.1,164.6 L127.4,161.6 L129.7,158.4 L132.0,155.1 L134.3,151.6 L136.6,148.0 L138.9,144.2 L141.2,140.2 L143.5,136.2 L145.8,132.0 L148.1,127.7 L150.4,123.3 L152.7,118.8 L155.0,114.2 L157.3,109.6 L159.6,105.0 L161.9,100.3 L164.2,95.7 L166.5,91.1 L168.8,86.5 L171.1,82.0 L173.4,77.7 L175.7,73.4 L178.0,69.3 L180.3,65.3 L182.6,61.6 L184.9,58.0 L187.2,54.7 L189.5,51.7 L191.8,48.9 L194.1,46.5 L196.4,44.3 L198.7,42.5 L201.0,41.0 L203.3,39.8 L205.6,39.0 L207.9,38.6 L210.2,38.5 L212.5,38.8 L214.8,39.5 L217.1,40.5 L219.4,41.9 L221.7,43.6 L224.0,45.6 L226.3,48.0 L228.6,50.6 L230.9,53.6 L233.2,56.8 L235.5,60.2 L237.8,63.9 L240.1,67.8 L242.4,71.9 L244.7,76.1 L247.0,80.4 L249.3,84.9 L251.6,89.4 L253.9,94.0 L256.2,98.6 L258.5,103.3 L260.8,107.9 L263.1,112.5 L265.4,117.1 L267.7,121.6 L270.0,126.1 L272.3,130.4 L274.6,134.6 L276.9,138.8 L279.2,142.7 L281.5,146.6 L283.8,150.3 L286.1,153.8 L288.4,157.2 L290.7,160.5 L293.0,163.5 L295.3,166.4 L297.6,169.2 L299.9,171.8 L302.2,174.2 L304.5,176.5 L306.8,178.6 L309.1,180.6 L311.4,182.4 L313.7,184.1 L316.0,185.6 L318.3,187.1 L320.6,188.4 L322.9,189.6 L325.2,190.7 L327.5,191.7 L329.8,192.6 L332.1,193.5 L334.4,194.2 L336.7,194.9 L339.0,195.5 L341.3,196.0 L343.6,196.5 L345.9,196.9 L348.2,197.3 L350.5,197.7 L352.8,198.0 L355.1,198.2 L357.4,198.5 L359.7,198.7 L362.0,198.9 L364.3,199.0 L366.6,199.2 L368.9,199.3 L371.2,199.4 L373.5,199.5 L375.8,199.6 L378.1,199.6 L380.4,199.7 L382.7,199.7 L385.0,199.8 L387.3,199.8 L389.6,199.8 L391.9,199.9 L394.2,199.9 L396.5,199.9 L398.8,199.9 L401.1,199.9 L403.4,199.9 L405.7,200.0 L408.0,200.0 L410.3,200.0 L412.6,200.0 L414.9,200.0 L417.2,200.0 L419.5,200.0 L421.8,200.0 L424.1,200.0 L426.4,200.0 L428.7,200.0 L431.0,200.0 L433.3,200.0 L435.6,200.0 L437.9,200.0 L440.2,200.0 L442.5,200.0 L444.8,200.0 L447.1,200.0 L449.4,200.0 L451.7,200.0 L454.0,200.0 L456.3,200.0 L458.6,200.0 L460.9,200.0 L463.2,200.0 L465.5,200.0 L467.8,200.0 L470.1,200.0 L472.4,200.0 L474.7,200.0 L477.0,200.0 L479.3,200.0 L481.6,200.0 L483.9,200.0 L486.2,200.0 L488.5,200.0 L490.8,200.0 L493.1,200.0 L495.4,200.0 L497.7,200.0 L500.0,200.0" fill="none" stroke-width="2.4" style="stroke:var(--def)"/><path d="M40.0,200.0 L42.3,200.0 L44.6,200.0 L46.9,200.0 L49.2,200.0 L51.5,200.0 L53.8,200.0 L56.1,200.0 L58.4,200.0 L60.7,200.0 L63.0,200.0 L65.3,200.0 L67.6,200.0 L69.9,200.0 L72.2,200.0 L74.5,200.0 L76.8,200.0 L79.1,200.0 L81.4,200.0 L83.7,200.0 L86.0,200.0 L88.3,200.0 L90.6,200.0 L92.9,200.0 L95.2,200.0 L97.5,200.0 L99.8,200.0 L102.1,200.0 L104.4,200.0 L106.7,200.0 L109.0,200.0 L111.3,200.0 L113.6,200.0 L115.9,200.0 L118.2,200.0 L120.5,200.0 L122.8,200.0 L125.1,200.0 L127.4,200.0 L129.7,200.0 L132.0,200.0 L134.3,200.0 L136.6,199.9 L138.9,199.9 L141.2,199.9 L143.5,199.9 L145.8,199.9 L148.1,199.9 L150.4,199.8 L152.7,199.8 L155.0,199.8 L157.3,199.7 L159.6,199.7 L161.9,199.6 L164.2,199.6 L166.5,199.5 L168.8,199.4 L171.1,199.3 L173.4,199.2 L175.7,199.0 L178.0,198.9 L180.3,198.7 L182.6,198.5 L184.9,198.2 L187.2,198.0 L189.5,197.7 L191.8,197.3 L194.1,196.9 L196.4,196.5 L198.7,196.0 L201.0,195.5 L203.3,194.9 L205.6,194.2 L207.9,193.5 L210.2,192.6 L212.5,191.7 L214.8,190.7 L217.1,189.6 L219.4,188.4 L221.7,187.1 L224.0,185.6 L226.3,184.1 L228.6,182.4 L230.9,180.6 L233.2,178.6 L235.5,176.5 L237.8,174.2 L240.1,171.8 L242.4,169.2 L244.7,166.4 L247.0,163.5 L249.3,160.5 L251.6,157.2 L253.9,153.8 L256.2,150.3 L258.5,146.6 L260.8,142.7 L263.1,138.8 L265.4,134.6 L267.7,130.4 L270.0,126.1 L272.3,121.6 L274.6,117.1 L276.9,112.5 L279.2,107.9 L281.5,103.3 L283.8,98.6 L286.1,94.0 L288.4,89.4 L290.7,84.9 L293.0,80.4 L295.3,76.1 L297.6,71.9 L299.9,67.8 L302.2,63.9 L304.5,60.2 L306.8,56.8 L309.1,53.6 L311.4,50.6 L313.7,48.0 L316.0,45.6 L318.3,43.6 L320.6,41.9 L322.9,40.5 L325.2,39.5 L327.5,38.8 L329.8,38.5 L332.1,38.6 L334.4,39.0 L336.7,39.8 L339.0,41.0 L341.3,42.5 L343.6,44.3 L345.9,46.5 L348.2,48.9 L350.5,51.7 L352.8,54.7 L355.1,58.0 L357.4,61.6 L359.7,65.3 L362.0,69.3 L364.3,73.4 L366.6,77.7 L368.9,82.0 L371.2,86.5 L373.5,91.1 L375.8,95.7 L378.1,100.3 L380.4,105.0 L382.7,109.6 L385.0,114.2 L387.3,118.8 L389.6,123.3 L391.9,127.7 L394.2,132.0 L396.5,136.2 L398.8,140.2 L401.1,144.2 L403.4,148.0 L405.7,151.6 L408.0,155.1 L410.3,158.4 L412.6,161.6 L414.9,164.6 L417.2,167.5 L419.5,170.2 L421.8,172.7 L424.1,175.0 L426.4,177.3 L428.7,179.3 L431.0,181.2 L433.3,183.0 L435.6,184.7 L437.9,186.2 L440.2,187.6 L442.5,188.9 L444.8,190.0 L447.1,191.1 L449.4,192.1 L451.7,192.9 L454.0,193.7 L456.3,194.5 L458.6,195.1 L460.9,195.7 L463.2,196.2 L465.5,196.7 L467.8,197.1 L470.1,197.5 L472.4,197.8 L474.7,198.1 L477.0,198.3 L479.3,198.6 L481.6,198.8 L483.9,198.9 L486.2,199.1 L488.5,199.2 L490.8,199.3 L493.1,199.4 L495.4,199.5 L497.7,199.6 L500.0,199.6" fill="none" stroke-width="2.4" style="stroke:var(--ex)"/><line x1="40.0" y1="200.0" x2="500.0" y2="200.0" stroke-width="1" stroke="currentColor"/><line x1="289.1" y1="26.0" x2="289.1" y2="200.0" stroke-width="2.4" style="stroke:var(--accent)"/><text x="289.1" y="20.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">cut-off: reject H₀ to the right</text><text x="209.5" y="34.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">H₀ true (no disease)</text><text x="374.1" y="34.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">H₁ true (disease)</text><text x="318.4" y="187.9" font-size="13" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">α</text><text x="267.6" y="175.7" font-size="13" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">β</text><text x="369.3" y="131.2" font-size="12" text-anchor="middle" fill="currentColor" font-weight="700" font-family="ui-sans-serif,system-ui,sans-serif">power</text><text x="270.0" y="228.0" font-size="11" text-anchor="middle" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">α = Type I = FP rate = 0.05   ·   β = Type II = FN rate = 0.20   ·   power = 1 − β = 0.80</text></svg><figcaption>This is the threshold picture from §1 with hypothesis names: the red sliver is α (healthy cases rejected = FP), the purple area is β (diseased cases missed = FN), and the green area is power (= recall). Moving the cut-off right shrinks α but grows β.</figcaption></figure>

:::example Error rates from a screening matrix
**Question.** TP = 45, FN = 15, FP = 30, TN = 210. Estimate the Type I error rate, the Type II error rate and the power.

$\alpha=\frac{30}{30+210}=\frac{30}{240}=0.125$; $\beta=\frac{15}{15+45}=\frac{15}{60}=0.25$; power $=1-0.25=0.75$ (= sensitivity). ==Type I is computed over the actual negatives only==, not over all 300 cases.
:::

## 10. Multiple testing: Bonferroni and FDR

$P(\text{at least one false positive among }m\text{ true nulls})=1-(1-\alpha)^m$: $m=10\to0.40$; $m=20\to0.64$.

**Where the formula comes from (class, §3.10.2).** With $m$ independent tests of true nulls, each avoids a false positive with probability $1-\alpha$, so
$$P(\#FP\ge1)=1-P(\#FP=0)=1-(1-\alpha)^m .$$
It can never be zero, because $\alpha$ is never zero — the real world is not error-free.

<figure class="svgfig"><svg viewBox="0 0 520 252" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:520px;width:100%;height:auto;color:var(--ink)"><title>Chance of at least one false positive versus number of tests</title><line x1="56.0" y1="210.0" x2="500.0" y2="210.0" stroke-width="1" stroke="currentColor"/><line x1="56.0" y1="210.0" x2="56.0" y2="20.0" stroke-width="1" stroke="currentColor"/><line x1="56.0" y1="210.0" x2="56.0" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="56.0" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="144.8" y1="210.0" x2="144.8" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="144.8" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">10</text><line x1="233.6" y1="210.0" x2="233.6" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="233.6" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">20</text><line x1="322.4" y1="210.0" x2="322.4" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="322.4" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">30</text><line x1="411.2" y1="210.0" x2="411.2" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="411.2" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">40</text><line x1="500.0" y1="210.0" x2="500.0" y2="214.0" stroke-width="1" stroke="currentColor"/><text x="500.0" y="226.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">50</text><line x1="52.0" y1="210.0" x2="56.0" y2="210.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="214.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0</text><line x1="56.0" y1="210.0" x2="500.0" y2="210.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="162.5" x2="56.0" y2="162.5" stroke-width="1" stroke="currentColor"/><text x="49.0" y="166.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.25</text><line x1="56.0" y1="162.5" x2="500.0" y2="162.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="115.0" x2="56.0" y2="115.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="119.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.5</text><line x1="56.0" y1="115.0" x2="500.0" y2="115.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="67.5" x2="56.0" y2="67.5" stroke-width="1" stroke="currentColor"/><text x="49.0" y="71.5" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.75</text><line x1="56.0" y1="67.5" x2="500.0" y2="67.5" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="52.0" y1="20.0" x2="56.0" y2="20.0" stroke-width="1" stroke="currentColor"/><text x="49.0" y="24.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="56.0" y1="20.0" x2="500.0" y2="20.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><text x="278.0" y="244.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">number of tests m (all nulls true)</text><text transform="translate(18,115.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">P(at least one FP)</text><path d="M64.9,200.5 L73.8,191.5 L82.6,182.9 L91.5,174.8 L100.4,167.0 L109.3,159.7 L118.2,152.7 L127.0,146.0 L135.9,139.7 L144.8,133.8 L153.7,128.1 L162.6,122.7 L171.4,117.5 L180.3,112.7 L189.2,108.0 L198.1,103.6 L207.0,99.4 L215.8,95.5 L224.7,91.7 L233.6,88.1 L242.5,84.7 L251.4,81.5 L260.2,78.4 L269.1,75.5 L278.0,72.7 L286.9,70.1 L295.8,67.6 L304.6,65.2 L313.5,62.9 L322.4,60.8 L331.3,58.7 L340.2,56.8 L349.0,55.0 L357.9,53.2 L366.8,51.6 L375.7,50.0 L384.6,48.5 L393.4,47.1 L402.3,45.7 L411.2,44.4 L420.1,43.2 L429.0,42.0 L437.8,40.9 L446.7,39.9 L455.6,38.9 L464.5,37.9 L473.4,37.1 L482.2,36.2 L491.1,35.4 L500.0,34.6" fill="none" stroke-width="2.6" style="stroke:var(--warn)"/><path d="M64.9,200.5 L73.8,200.6 L82.6,200.7 L91.5,200.7 L100.4,200.7 L109.3,200.7 L118.2,200.7 L127.0,200.7 L135.9,200.7 L144.8,200.7 L153.7,200.7 L162.6,200.7 L171.4,200.7 L180.3,200.7 L189.2,200.7 L198.1,200.7 L207.0,200.7 L215.8,200.7 L224.7,200.7 L233.6,200.7 L242.5,200.7 L251.4,200.7 L260.2,200.7 L269.1,200.7 L278.0,200.7 L286.9,200.7 L295.8,200.7 L304.6,200.7 L313.5,200.7 L322.4,200.7 L331.3,200.7 L340.2,200.7 L349.0,200.7 L357.9,200.7 L366.8,200.7 L375.7,200.7 L384.6,200.7 L393.4,200.7 L402.3,200.7 L411.2,200.7 L420.1,200.7 L429.0,200.7 L437.8,200.7 L446.7,200.7 L455.6,200.7 L464.5,200.7 L473.4,200.7 L482.2,200.7 L491.1,200.7 L500.0,200.7" fill="none" stroke-width="2.6" stroke-dasharray="7 4" style="stroke:var(--ex)"/><circle cx="144.8" cy="133.8" r="4" style="fill:var(--warn)"/><text x="151.8" y="147.8" font-size="11" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">m = 10: 0.40</text><circle cx="233.6" cy="88.1" r="4" style="fill:var(--warn)"/><text x="240.6" y="102.1" font-size="11" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">m = 20: 0.64</text><text x="349.0" y="92.2" font-size="11" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">no correction: 1 − 0.95ᵐ</text><text x="251.4" y="192.5" font-size="11" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">Bonferroni (test each at 0.05/m): stays ≈ 0.05</text></svg><figcaption>If each test has a 5% chance of a false positive and the tests are independent, the chance of <b>no</b> false positive is 0.95ᵐ, so the chance of at least one is 1 − 0.95ᵐ — already 40% at 10 tests. Bonferroni holds it near 5%.</figcaption></figure>


**Bonferroni:** reject if $p\le\alpha/m$. **Benjamini–Hochberg (FDR $q$):** sort, find the **largest** $k$ with $p_{(k)}\le\frac kmq$, reject $p_{(1)},\dots,p_{(k)}$.

:::example 10 hypotheses where the "largest k" rule matters
**Question.** $p$-values (sorted): $0.001,0.006,0.016,0.019,0.024,0.040,0.060,0.200,0.500,0.800$. Which nulls are rejected with Bonferroni ($\alpha=0.05$) and with BH ($q=0.05$)?

**Bonferroni:** $0.05/10=0.005$ → reject only $p=0.001$ (1 hypothesis).

**BH:** threshold $\frac{k}{10}(0.05)=0.005k$.

| $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 |
|---|---|---|---|---|---|---|---|---|---|---|
| $p_{(k)}$ | 0.001 | 0.006 | 0.016 | 0.019 | 0.024 | 0.040 | 0.060 | 0.200 | 0.500 | 0.800 |
| $0.005k$ | 0.005 | 0.010 | 0.015 | 0.020 | 0.025 | 0.030 | 0.035 | 0.040 | 0.045 | 0.050 |
| passes? ($p_{(k)}\le0.005k$) | ✓ | ✓ | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| **decision** (all ranks up to the last ✓) | reject | reject | **reject** | reject | reject | keep | keep | keep | keep | keep |

✓ means "this p-value is at or below its threshold" — a **candidate** for rejection. Only the **last** ✓ matters: reject every hypothesis up to it. "Keep" = fail to reject $H_0$.

<figure class="svgfig"><svg viewBox="0 0 540 262" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>Benjamini–Hochberg rule drawn as a line</title><line x1="60.0" y1="220.0" x2="500.0" y2="220.0" stroke-width="1" stroke="currentColor"/><line x1="60.0" y1="220.0" x2="60.0" y2="30.0" stroke-width="1" stroke="currentColor"/><line x1="82.0" y1="220.0" x2="82.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="82.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">1</text><line x1="126.0" y1="220.0" x2="126.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="126.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">2</text><line x1="170.0" y1="220.0" x2="170.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="170.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">3</text><line x1="214.0" y1="220.0" x2="214.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="214.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">4</text><line x1="258.0" y1="220.0" x2="258.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="258.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">5</text><line x1="302.0" y1="220.0" x2="302.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="302.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">6</text><line x1="346.0" y1="220.0" x2="346.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="346.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">7</text><line x1="390.0" y1="220.0" x2="390.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="390.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">8</text><line x1="434.0" y1="220.0" x2="434.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="434.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">9</text><line x1="478.0" y1="220.0" x2="478.0" y2="224.0" stroke-width="1" stroke="currentColor"/><text x="478.0" y="236.0" font-size="10.5" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">10</text><line x1="56.0" y1="220.0" x2="60.0" y2="220.0" stroke-width="1" stroke="currentColor"/><text x="53.0" y="224.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.00</text><line x1="60.0" y1="220.0" x2="500.0" y2="220.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="192.9" x2="60.0" y2="192.9" stroke-width="1" stroke="currentColor"/><text x="53.0" y="196.9" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.01</text><line x1="60.0" y1="192.9" x2="500.0" y2="192.9" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="165.7" x2="60.0" y2="165.7" stroke-width="1" stroke="currentColor"/><text x="53.0" y="169.7" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.02</text><line x1="60.0" y1="165.7" x2="500.0" y2="165.7" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="138.6" x2="60.0" y2="138.6" stroke-width="1" stroke="currentColor"/><text x="53.0" y="142.6" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.03</text><line x1="60.0" y1="138.6" x2="500.0" y2="138.6" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="111.4" x2="60.0" y2="111.4" stroke-width="1" stroke="currentColor"/><text x="53.0" y="115.4" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.04</text><line x1="60.0" y1="111.4" x2="500.0" y2="111.4" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="84.3" x2="60.0" y2="84.3" stroke-width="1" stroke="currentColor"/><text x="53.0" y="88.3" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.05</text><line x1="60.0" y1="84.3" x2="500.0" y2="84.3" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="57.1" x2="60.0" y2="57.1" stroke-width="1" stroke="currentColor"/><text x="53.0" y="61.1" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.06</text><line x1="60.0" y1="57.1" x2="500.0" y2="57.1" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><line x1="56.0" y1="30.0" x2="60.0" y2="30.0" stroke-width="1" stroke="currentColor"/><text x="53.0" y="34.0" font-size="10.5" text-anchor="end" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">0.07</text><line x1="60.0" y1="30.0" x2="500.0" y2="30.0" stroke-width="1" stroke-opacity="0.12" stroke="currentColor"/><text x="280.0" y="254.0" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">rank k of the sorted p-value</text><text transform="translate(22,125.0) rotate(-90)" font-size="12" text-anchor="middle" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">p-value</text><path d="M60.0,213.2 L500.0,77.5" fill="none" stroke-width="2.2" style="stroke:var(--accent)"/><line x1="60.0" y1="206.4" x2="500.0" y2="206.4" stroke-width="1.6" stroke-dasharray="6 4" style="stroke:var(--def)"/><circle cx="82.0" cy="217.3" r="5" style="fill:var(--ex)"/><circle cx="126.0" cy="203.7" r="5" style="fill:var(--ex)"/><circle cx="170.0" cy="176.6" r="5" style="stroke:var(--ex)" fill="none" stroke-width="2"/><circle cx="170.0" cy="176.6" r="5" style="stroke:var(--ex)" fill="none" stroke-width="2"/><circle cx="214.0" cy="168.4" r="5" style="fill:var(--ex)"/><circle cx="258.0" cy="154.9" r="5" style="fill:var(--ex)"/><circle cx="302.0" cy="111.4" r="5" style="fill:var(--warn)"/><circle cx="346.0" cy="57.1" r="5" style="fill:var(--warn)"/><text x="390.0" y="26.0" font-size="10" text-anchor="middle" fill="currentColor" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">↑0.2</text><text x="434.0" y="26.0" font-size="10" text-anchor="middle" fill="currentColor" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">↑0.5</text><text x="478.0" y="26.0" font-size="10" text-anchor="middle" fill="currentColor" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">↑0.8</text><circle cx="258.0" cy="154.9" r="10" style="stroke:var(--accent)" fill="none" stroke-width="2"/><text x="272.0" y="176.9" font-size="10.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">largest k below the line = 5</text><text x="82.0" y="111.4" font-size="10" text-anchor="start" fill="currentColor" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">k = 3 (hollow) is above its own line</text><text x="82.0" y="124.4" font-size="10" text-anchor="start" fill="currentColor" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">but still rejected, because k = 5 passes</text><text x="372.4" y="65.3" font-size="10.5" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">BH line: (k/m)·q = 0.005k</text><text x="315.2" y="201.4" font-size="10.5" text-anchor="start" fill="currentColor" font-weight="600" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Bonferroni: 0.05/10 = 0.005</text></svg><figcaption>Plot the sorted p-values against their rank and draw the line (k/m)q. Find the <b>last</b> point on or under the line (k = 5) and reject it and everything to its left — green. Bonferroni (dashed) rejects only what is under 0.005.</figcaption></figure>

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

## 12. Sampling methods and types of bias (no calculation, but on the syllabus)

Syllabus §11: sampling methods, bias and variance, sources of uncertainty (§3.6); types of bias (§3.2.5). Expect short scenario questions: **name it, say what goes wrong, give the consequence, suggest a fix.**

### 12.1 Sampling methods (§3.6.3)

| method | what it means | typical risk | notes example |
|---|---|---|---|
| **Simple random** | every eligible unit has an equal chance of selection | needs a complete list of the population | Ex. 115 (500 of 10,000 students) |
| **Stratified** | the population is split into meaningful groups (strata) and sampled within each | strata must be well defined | Ex. 116 (regions) |
| **Cluster** | whole natural groups are sampled (e.g. hospitals) | units in a cluster are alike → effective $n$ smaller | Ex. 117 (hospitals) |
| **Convenience** | selected because they are easy to reach | not representative | Ex. 118 (shoppers at one mall) |
| **Voluntary-response** | people decide themselves whether to take part | self-selection bias | Ex. 119 (online transport survey) |
| **Case-control** | selected partly by outcome status | sample prevalence ≠ real prevalence | Ex. 120 (rare disease) |

### 12.2 The six types of bias (§3.2.5)

> **Notes wording** — “Bias does not necessarily mean that an analyst has made an error; in many cases, it arises from the way data were collected, measured, selected, labeled, or inherited from an existing system.”

| bias | notes definition | notes example | the clue in a question |
|---|---|---|---|
| **Sampling** | “The observed sample differs systematically from the target population.” | Ex. 72: physical activity of all adults estimated from gym members → overestimated | who is **in the sample** ≠ who you want to describe (online, volunteers, workshop attendees) |
| **Measurement** | “A variable is measured differently across groups, locations, devices, or time periods.” | Ex. 73: Hospital B's older device reads blood pressure high | different instruments, tests, scales or reporting methods; a device changed over time |
| **Label** | “The recorded outcome does not perfectly represent the underlying construct of interest.” | Ex. 74: a transferred student recorded as a "dropout" | the target is a **proxy**: diagnosis for disease, past default for creditworthiness, complaint for dissatisfaction |
| **Survivorship** | “The dataset contains only units that have survived or remained observable through a particular process.” | Ex. 75: only companies operating 10+ years; failed ones are missing | "currently existing", "graduates only", "funds still open", "completed follow-up" |
| **Selection** | “Inclusion in the dataset depends on characteristics related to the variables or outcomes being studied.” | Ex. 76: smoking vs heart disease using only hospital patients | the rule for getting in is linked to the outcome → a **relationship** is distorted |
| **Historical** | “The data accurately reflect an existing historical system or social process that itself contains inequalities or systematic differences.” | Ex. 77: a hiring model trained on 20 years of unequal promotions | data are **correct** but the past was unfair (hiring, lending, policing) |

:::exam Pairs that are easy to mix up
- **Sampling vs selection:** sampling bias → the sample is unrepresentative, so **averages** are off. Selection bias → inclusion depends on the studied variables, so **associations** are distorted.
- **Survivorship vs sampling:** survivorship is the special case where the missing units are the ones that **failed or disappeared**.
- **Label vs measurement:** label bias is about the **outcome** being a poor proxy; measurement bias is about **how a variable is measured** differing across groups or time.
- **Historical vs label:** historical → the records are accurate but reflect unfair history; label → the label itself does not capture what you want.
:::

**How to write the answer:** (1) name the bias; (2) what goes wrong — who is missing, or what is measured or labelled wrongly; (3) the consequence — overestimate, underestimate or a distorted relationship; (4) a fix — random or stratified sampling, calibrate instruments, better labels, include the failures, audit by subgroup.

**Name the bias (answers hidden)**

:::question B1. A fitness app's users exercise 5 days a week on average, and this is reported as the national average.
:::solution Answer
**Sampling bias** — app users are more active than the general population, so activity is overestimated. Fix: a random sample of the population.
:::
:::

:::question B2. Two schools' maths scores are compared, but one school used a much harder exam.
:::solution Answer
**Measurement bias** — the instrument differs between the groups, so the difference partly reflects the test, not ability. Fix: a common standardised test.
:::
:::

:::question B3. A fraud model uses "flagged by investigators" as its label; many transactions were never checked.
:::solution Answer
**Label bias** — the label is a proxy for real fraud; unchecked fraud is labelled legitimate. Fix: audit a random sample to estimate missed fraud; better labels.
:::
:::

:::question B4. The average return of mutual funds that exist today is used to judge how funds perform in general.
:::solution Answer
**Survivorship bias** — poorly performing funds closed or merged and are missing, so returns look artificially high. Fix: include closed funds.
:::
:::

:::question B5. A loan model learns that one neighbourhood is "risky" because it was denied credit for decades.
:::solution Answer
**Historical bias** — the records are accurate but reflect past unequal access to credit. Fix: audit outcomes by group; question whether the historical pattern is appropriate for the decision.
:::
:::

:::question B6. Whether exercise lowers injury risk is studied using only patients at a sports-injury clinic.
:::solution Answer
**Selection bias** — being in the clinic depends on injury (the outcome), so the exercise–injury association is distorted. Fix: sample from the general population.
:::
:::

### 12.3 Bias, variance and MSE of an estimator (§3.6.6)

$$\text{Bias}(\hat\theta)=E[\hat\theta]-\theta,\qquad \text{Var}(\hat\theta)=E\big[(\hat\theta-E[\hat\theta])^2\big],\qquad \text{MSE}=E\big[(\hat\theta-\theta)^2\big]=\text{Bias}^2+\text{Var}$$

> **Notes wording** — “Bias describes systematic deviation from the target, whereas variance describes how much the estimator would fluctuate across repeated samples” (§3.6.6)

- Bias is the **average estimate over many samples** minus the truth — not $x_i-\bar x$ (that is a deviation, used for variance) and not $\bar x-\mu$ for one sample (that is one sample's error).
- !!A larger sample reduces variance, not bias.!! The notes' Ex. 121: about 2.3 million biased records did no better than about 400 random people.
- **Numerical:** A has bias 0, variance 9 → MSE 9. B has bias 2, variance 1 → MSE $4+1=5$. ==A biased estimator can have the lower MSE.==

### 12.4 Sources of uncertainty (§3.6.7)

Sampling variability is only one source. Others **a standard error does not capture**: measurement error, missing data, label uncertainty, parameter estimation, model specification, feature selection, hyperparameter selection, distribution shift, analyst decisions, unknown causal structure.
