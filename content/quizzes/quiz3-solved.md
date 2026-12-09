# Real Quiz 3 (solved) — 29 November 2026

**45 points · 60 minutes · Module 3 (3.1–3.5).** The instructor's solution scheme, with the original plots. Every question is plot interpretation, and the rubrics show exactly how such answers are marked — the final's visualization section (syllabus §9) is "Quiz 3 content".

<div class="pdf-links">
<a href="pdfs/quizzes/Quiz-3-Solution.pdf">Quiz 3 solution scheme (PDF)</a>
<a href="final-guide.html">Final exam guide</a>
<a href="quiz3-guide.html">Quiz 3 guide</a>
</div>

:::exam What the rubrics reward
- **Name the feature and explain it.** "Skewed" without a direction is partial credit; "strong positive correlation" alone gets at most 1 of 2 marks when the plot shows non-linearity.
- **Use the right graphical feature.** Typical value → the median line. Variability of ordinary observations → box width (IQR) and whisker span, **not** the flagged points.
- **Outliers are flagged, not errors:** reject deletion (0.5), explain flagging (0.75), recommend investigation (0.75).
- **Association is not causation:** say so (1), then give an alternative explanation or the design needed (1).
- Exact numbers are not required; the comparison and the reasoning are.
:::

## Reading a histogram

<figure class="board"><img src="assets/quiz3/q3-p1a.jpg" alt="Histogram of delivery time for 180 online orders: main peak 25–40 minutes, second cluster near 50–55, a few at 85–95" loading="lazy"><figcaption>Figure 1 — delivery time for 180 online orders.</figcaption></figure>

:::question (a) [3 points] Describe TWO important characteristics of the distribution. Refer to shape, concentration, modality, gaps, tails or extreme observations.
:::solution Official answer
Any two: **right-skewed** — most orders are short, with a longer upper tail; the **main concentration** is about 25–40 minutes; a **secondary concentration** around 48–58 minutes suggests possible bimodality or heterogeneous subgroups; a few **unusually long** deliveries appear around 85–95 minutes.
*Rubric:* first valid characteristic with explanation 1 · second distinct characteristic 1. The word "bimodal" is not required ("there appears to be a second cluster" is enough). "Skewed" without a direction is at most partial credit.
:::
:::

:::question (b) [3 points] A student concludes: "The orders form one approximately symmetric population." Does the graphical evidence support this?
:::solution Official answer
**No.** The histogram is visibly **asymmetric** with a longer right tail, and the **secondary concentration** around 50–55 minutes suggests the observations may not come from one simple homogeneous symmetric distribution. The histogram does not establish the cause, but it is enough to reject the description.
*Rubric:* rejects the statement 0.5 · right-skew/asymmetry 0.75 · secondary structure / heterogeneity 0.75.
:::
:::

:::question (c) [3 points] The analyst redraws the histogram with only four very wide bins. Why could the interpretation change although the data are the same?
:::solution Official answer
A histogram's appearance depends on **bin width and boundaries**. Four wide bins aggregate many observations and could **hide** the secondary concentration, gaps or sparse regions, and the unusual long deliveries. The data are unchanged; only the graphical resolution has changed.
*Rubric:* appearance depends on bin width/boundaries 1 · wide bins can conceal meaningful structure 1.
:::
:::

## Comparing boxplots

<figure class="board"><img src="assets/quiz3/q3-p2a.jpg" alt="Boxplots of customer waiting time for Branches A, B and C" loading="lazy"><figcaption>Figure 2 — customer waiting time by service branch.</figcaption></figure>

:::question (a) [3 points] Compare the typical waiting time across Branches A, B and C. Which has the highest typical waiting time?
:::solution Official answer
**Branch B** has the highest **median** (about 10.5 minutes); A is intermediate (about 8); C is lowest (about 7). Exact values are not required — compare the median lines.
*Rubric:* identifies Branch B 1 · correct relative comparison using the median 1.
:::
:::

:::question (b) [3 points] Which branch has the greatest variability among its ordinary observations? What graphical feature did you use?
:::solution Official answer
**Branch B** — its **box (IQR) is widest** and its whisker-to-whisker span is largest. Branch C has several distant points, but its box is narrow; !!extreme points are not the same as a large IQR for the bulk of the data!!.
*Rubric:* Branch B 1 · justified with IQR/box width and/or whisker span 1. Choosing C only because of its distant points earns little or no credit.
:::
:::

:::question (c) [3 points] A manager wants to delete all of Branch C's points beyond the upper whisker because "boxplot outliers are errors". Evaluate.
:::solution Official answer
**No.** A boxplot **flags** observations beyond a conventional boundary; they are not automatically errors. They may be genuine long waits, rare operational events, service disruptions or recording errors. Investigate them using context and provenance: correct or exclude confirmed errors; **retain and document** valid extremes.
*Rubric:* rejects automatic deletion 0.5 · flagged ≠ proven errors 0.75 · recommends investigation 0.75.
:::
:::

## Interpreting a scatterplot

<figure class="board"><img src="assets/quiz3/q3-p3a.jpg" alt="Scatterplot of weekly study time and exam score, rising then flattening, with one low point at about 9 hours" loading="lazy"><figcaption>Figure 3 — weekly study time and exam score.</figcaption></figure>

:::question (a) [3 points] Describe the form and direction of the relationship. Is a straight-line description completely adequate?
:::solution Official answer
**Positive** overall: more study time goes with higher scores. But **not purely linear**: scores rise steeply at low-to-moderate study times and then **flatten / saturate**, so a single straight line is incomplete.
*Rubric:* positive association 1 · non-linearity / flattening / saturation 1. "Strong positive correlation" alone gets at most 1 mark.
:::
:::

:::question (b) [3 points] Identify one observation that deserves further investigation and explain why.
:::solution Official answer
The point near **9.2 hours and 38%** lies far below the cloud at similar study times. It may be a genuine unusual case, a recording error, or an **influential** observation that can alter a fitted line or Pearson correlation.
*Rubric:* identifies the low-score, high-study point 1 · explains why unusual/influential 1.
:::
:::

:::question (c) [3 points] Someone reports only Pearson's r and says it completely describes the relationship. Why is the scatterplot still needed?
:::solution Official answer
Pearson's $r$ compresses the relationship into a single measure of **linear** association. The scatterplot shows extra structure — **non-linearity/saturation** and a conspicuous **unusual point** that may influence the coefficient — so even a correct $r$ does not completely describe the relationship.
*Rubric:* $r$ summarises linear association only 1 · names structure the coefficient misses 1.
:::
:::

## Reading a correlation heatmap

<figure class="board"><img src="assets/quiz3/q3-p4a.jpg" alt="Correlation heatmap of study time, attendance, sleep, stress and score" loading="lazy"><figcaption>Figure 4 — correlation heatmap for student variables.</figcaption></figure>

:::question (a) [3 points] Ignoring the diagonal, identify the strongest positive and strongest negative associations.
:::solution Official answer
Strongest positive: **Study time–Score, $r=+0.68$**. Strongest negative: **Sleep–Stress, $r=-0.58$** (Stress–Score, $-0.50$, is negative but not the strongest).
*Rubric:* 1 mark each.
:::
:::

:::question (b) [3 points] Which two predictors are most strongly associated with score, and what does this suggest for further EDA?
:::solution Official answer
**Study time ($0.68$) and Attendance ($0.62$).** They deserve further exploration, and because they are themselves moderately correlated ($0.55$) they may carry **overlapping information**; scatterplots or a pair plot would show the form of these relationships and whether outliers or subgroups drive them.
*Rubric:* identifies both 1 · sensible interpretation (further exploration and/or overlap) 1. The word "multicollinearity" is not required.
:::
:::

:::question (c) [3 points] "The positive correlation proves that more study time causes higher scores." Justified?
:::solution Official answer
**No.** The heatmap shows **association, not a causal effect**. It could reflect confounders, subgroup differences, selection effects, reverse relationships, measurement issues or unobserved factors. A causal claim needs causal assumptions or an appropriate research design.
*Rubric:* correlation ≠ causation 1 · valid alternative explanation or design needed 1.
:::
:::

## Interpreting a time-series plot

<figure class="board"><img src="assets/quiz3/q3-p5a.jpg" alt="Monthly website traffic over two years: upward trend, fluctuations, a sharp drop near month 20" loading="lazy"><figcaption>Figure 5 — monthly website traffic over two years.</figcaption></figure>

:::question (a) [3 points] Identify TWO forms of temporal structure.
:::solution Official answer
Any two: a long-term **upward trend**; **recurring fluctuation** around the trend (cyclical or seasonality-like); a sharp **anomaly near month 20**; a possible **level/regime shift** later in the series.
*Rubric:* 1 mark each. With only two years, "possible recurring/seasonal pattern" is safer than claiming established seasonality.
:::
:::

:::question (b) [3 points] Why is it important to examine the observations in temporal order to see the later change in level?
:::solution Official answer
Temporal order shows how values **evolve** and whether changes are gradual or abrupt; it reveals trends, regime shifts, adjacency and sequence. Without the order you could still describe the distribution, but the trend, transition points and temporal dependence would be lost.
*Rubric:* order reveals evolution over time 1 · names a feature made visible (trend, shift, adjacency, sequence) 1.
:::
:::

:::question (c) [3 points] A strong moving-average smoother makes the month-20 drop almost disappear. Is the smoothed graph enough?
:::solution Official answer
**No.** Smoothing makes the broad trend easier to see, but **excessive smoothing suppresses short-lived events and anomalies** such as the month-20 drop. Keep the **raw series** alongside the smoothed one; they are complementary, not substitutes.
*Rubric:* smoothed alone insufficient 0.5 · smoothing can hide anomalies/abrupt changes 1 · keep the raw series 0.5.
:::
:::
