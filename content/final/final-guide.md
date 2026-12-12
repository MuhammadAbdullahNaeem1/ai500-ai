# Final exam guide — AI 500

**In class · no cheat sheet · simple calculator only · semi-objective, "quite similar to quizzes".** Scope: **Module 3**, which uses the fundamentals of Modules 1 and 2. You may not leave the room, and seating is assigned.

<div class="pdf-links">
<a href="final-numericals.html">★ Final numericals</a>
<a href="final-mock-a.html">★ Mock Final A</a>
<a href="final-code.html">★ Code questions</a>
<a href="m3-examples.html">★ All notes examples as questions</a>
<a href="m3c-notes.html">M3 Notes C (3.6–3.12)</a>
<a href="m3-answers-3.html">Back questions Q73–100</a>
<a href="quiz3-solved.html">Real Quiz 3 (solved)</a>
<a href="mid-solved.html">Real Midterm (solved)</a>
</div>

:::exam What Sir said about the final (class, 28 Nov)
- Numerical problems; **Module 3 is the exam**.
- **5–6 plots** to interpret, with short questions about them.
- **A problem to compute a confidence interval** (t* with df = n − 1), and **scenarios: "will the CI be narrower or wider?"** — see [Final numericals §7](final-numericals.html#7-confidence-interval-expression-leave).
- The bootstrap (Efron) was taught as the alternative to the t-distribution — class example: [Final numericals §7.1](final-numericals.html#7-1-bootstrap-confidence-interval-percentile-method).
:::

## 1. Syllabus map

| # | topic | formulas given? | study here |
|---|---|---|---|
| 2 | confusion matrix, TP/FP/TN/FN, TPR, FPR, sensitivity, specificity, precision, recall, F1 — **with definitions** | **no** | [Final numericals §1](final-numericals.html#1-confusion-matrix-from-data) · [§1.1 reverse & what-if](final-numericals.html#1-1-question-types-working-backwards-and-quot-what-if-quot) · [Quiz 2 numericals](quiz2-numericals.html) |
| 3 | plot a ROC from a probability table; analyse ROC curves; AUROC | no | [Final numericals §2–3](final-numericals.html#2-roc-curve-from-a-probability-table) |
| 4 | Platt scaling; Cohen's κ | **yes** — know how to use them | [Final numericals §4](final-numericals.html#4-platt-scaling-formula-given) |
| 5 | mean, median, variance, SD, **SE**, percentiles, Q1–Q3, IQR | **no** | [Final numericals §6](final-numericals.html#6-descriptive-statistics-no-formulas-given) · [Quiz 3 numericals](quiz3-numericals.html) |
| 6 | write the CI expression; place the critical value; leave $t^*$ | — | [Final numericals §7](final-numericals.html#7-confidence-interval-expression-leave) · [Notes C §3.7](m3c-notes.html#3-7-confidence-intervals) |
| 6b | **bootstrap confidence intervals** (percentile method) — not in the PDF, but announced in class as included | — | [Final numericals §7.1](final-numericals.html#7-1-bootstrap-confidence-interval-percentile-method) · [Notes C §3.7.5](m3c-notes.html#3-7-5-bootstrap-confidence-intervals) · Q86–87 |
| extra | effect sizes (**not in the syllabus PDF** — optional, notes §3.9) | — | [Final numericals §8.2](final-numericals.html#8-2-effect-size-calculations-3-9-2) |
| 7 | $H_0$/$H_1$ with reasoning; define and interpret $p$; reject / fail to reject; conclusion; Type I/II; **Type I from a confusion matrix**; power | — | [Final numericals §8–9](final-numericals.html#8-hypotheses-p-values-and-the-conclusion) · [Notes C §3.8](m3c-notes.html#3-8-hypothesis-testing) |
| 8 | FDR with 10 hypotheses; Bonferroni | only the basic FDR rule | [Final numericals §10](final-numericals.html#10-multiple-testing-bonferroni-and-fdr) |
| 9 | pair plots, boxplots, other plots; which plots for a scenario; hypotheses from summaries (**Quiz 3 content**) | — | [Real Quiz 3](quiz3-solved.html) · [Quiz 3 guide](quiz3-guide.html) · [Quick mocks](quiz3-quick-mocks.html) |
| 10 | read code; order of operations; data-engineering mistakes; train/validation/test and temporal splits | — | [Code questions](final-code.html) |
| 11 | sampling methods (§3.6), bias and variance (§3.6), sources of uncertainty (§3.6), types of bias (§3.2.5) | — | [Notes C §3.6](m3c-notes.html#3-6-statistical-foundations) · [Notes A §3.2.5](m3a-notes.html#3-2-5-identifying-bias) · [Final numericals §12](final-numericals.html#12-sampling-methods-and-types-of-bias-no-calculation-but-on-the-syllabus) |

## 2. What to memorise (no formulas given)

| quantity | formula |
|---|---|
| TPR = sensitivity = recall | $TP/(TP+FN)$ |
| specificity | $TN/(TN+FP)$ |
| FPR | $FP/(FP+TN)=1-\text{specificity}$ |
| precision | $TP/(TP+FP)$ |
| $F_1$ | $2PR/(P+R)=2TP/(2TP+FP+FN)$ |
| accuracy | $(TP+TN)/N$ |
| mean, variance, SD | $\bar x=\sum x_i/n$; $s^2=\sum(x_i-\bar x)^2/(n-1)$; $s=\sqrt{s^2}$ |
| standard error | $\text{SE}=s/\sqrt n$ |
| quartile position (Type 7) | $1+(n-1)p$, then interpolate |
| IQR, fences | $Q_3-Q_1$; $Q_1-1.5\,\text{IQR}$, $Q_3+1.5\,\text{IQR}$ |
| CI for a mean | $\bar x\pm t^*_{1-\alpha/2,n-1}\,s/\sqrt n$ |
| bootstrap percentile CI | resample with replacement $B$ times, compute the statistic, sort, take the $\alpha/2$ and $1-\alpha/2$ quantiles |
| Type I / II from a confusion matrix ($H_0$ = no condition) | $\alpha\approx FP/(FP+TN)$; $\beta\approx FN/(FN+TP)$; power $=1-\beta$ |
| Bonferroni | reject if $p\le\alpha/m$ |
| BH procedure steps | sort; **largest** $k$ with $p_{(k)}\le\frac kmq$; reject $1..k$ |

## 3. Lessons from the real Quiz 3 rubric

- Every part is **2 marks of content**: name the feature, then explain it in context.
- "Skewed" without a direction, or "strong positive correlation" when the plot curves, earns at most half.
- Typical value → median line; spread of ordinary observations → box width and whiskers, not flagged points.
- Outliers: reject deletion → flagged ≠ error → investigate.
- Correlation: say it is not causation, then give an alternative explanation or the design needed.

## 4. Exact lines worth writing

| topic | notes wording |
|---|---|
| sampling bias | “Sampling bias occurs when the mechanism determining whether a unit enters the observed dataset is systematically related to the quantity being studied.” |
| precision vs representativeness | “A large sample can provide a very precise estimate of the wrong population quantity.” |
| bias vs variance | “Bias describes systematic deviation from the target, whereas variance describes how much the estimator would fluctuate across repeated samples” |
| CI interpretation | “If the entire process of sampling observations and constructing the confidence interval were repeated many times under the same conditions, approximately 95% of the resulting intervals would contain the true population mean.” |
| precision ≠ validity | “Thus, precision does not imply validity.” |
| p-value | “A 𝑝-value is the probability, calculated under the null hypothesis and the specified statistical model, of obtaining a test statistic at least as incompatible with the null hypothesis as the value actually observed.” |
| not P(H0) | “Importantly, a 𝑝-value is not the probability that the null hypothesis is true.” |
| failing to reject | “Failure to reject 𝐻0 does not demonstrate that 𝐻0 is true.” |
| contamination | “Train-test contamination occurs when information from the evaluation dataset influences model development, parameter estimation, or model selection.” |
| analytical choices | “Data do not determine one inevitable analysis; analytical choices are part of the evidence.” |

## 5. Corrections to the notes

- **§2.5.2:** the upper IQR fence is $Q_3+1.5\,\text{IQR}$ (the text prints a minus).
- **§2.5.4, Example 52:** the second heading should read "Correct approach".
- **§3.5.6, Example 103:** the smoothed target encoding is $6/11=0.545$, not 0.455.
- **§3.10.2, Example 129:** after Bonferroni, $0.01>0.0025$ (the notes print $0.01>0.05$).

## 6. Revision order

1. [Real Quiz 3](quiz3-solved.html) rubrics (15 min).
2. [Final numericals](final-numericals.html) sections 1–9, then its practice set without looking.
3. [All notes examples as questions](m3-examples.html) — every Example 65–131.
4. [Notes C](m3c-notes.html) and [Q73–100](m3-answers-3.html) — use **Test me** on the answers page.
4. [Code questions](final-code.html).
5. [Mock Final A](final-mock-a.html), timed.
6. Scenarios [S5, R4, R5](m3-scenarios-2.html) for the hypothesis-testing write-ups.
