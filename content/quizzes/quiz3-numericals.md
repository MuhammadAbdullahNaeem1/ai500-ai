# Quiz 3 numericals — Module 3, §3.1–3.5

Every calculation Module 3 (3.1–3.5) supports, taught step by step. Each worked example states the **question**, gives the **formula**, builds a **working table** so every number can be traced, shows each **substitution**, and ends with the **interpretation**. All numbers were checked by computer.

<div class="pdf-links">
<a href="quiz3-guide.html">Quiz 3 guide</a>
<a href="quiz3-formulas.html">Formula sheet</a>
<a href="quiz3-quick-mocks.html">Quick mocks</a>
<a href="m3-answers-1.html">Back questions Q1–36</a>
<a href="m3-answers-2.html">Back questions Q37–72</a>
<a href="m3b-notes.html">M3 Notes B</a>
</div>

<div class="hl-legend">
<span><mark class="hl">Yellow</mark> the one line to remember</span>
<span><span class="key">Blue</span> keywords a rubric looks for</span>
<span><mark class="trap">Coral</mark> a common trap</span>
</div>

:::exam How to write a numerical answer for full marks
1. **Formula** — write it in symbols first.
2. **Working** — a small table of the intermediate values (deviations, squares, ranks).
3. **Substitution** — put the numbers into the formula.
4. **Answer** — with units.
5. **Interpretation** — one or two sentences on what the number means *in the scenario*. This is often a mark on its own.

The notes' back questions that ask for a number are **Q19** (missingness rate), **Q38** (mean vs median of $\{2,3,3,4,100\}$) and **Q42** (80th percentile, Type 7 vs Type 6). The sections also define the formulas worked below.
:::

## 1. Centre: mean, weighted mean, median

**Formulas.**

$$
\bar x=\frac{1}{n}\sum_{i=1}^{n}x_i
\qquad\qquad
\bar x_w=\frac{\sum_i w_i x_i}{\sum_i w_i}
$$

**Median:** sort the data. If $n$ is odd, it is the value at position $\frac{n+1}{2}$. If $n$ is even, it is the average of the values at positions $\frac n2$ and $\frac n2+1$.

:::example Notes Q38: mean versus median
**Question.** Find the mean and median of $\{2,3,3,4,100\}$. Which one describes a typical value better, and what does the gap between them tell you?

**Step 1 — Mean.** Add the values and divide by $n=5$:
$$
\bar x=\frac{2+3+3+4+100}{5}=\frac{112}{5}=22.4
$$

**Step 2 — Median.** The data are already sorted: $2,\ 3,\ \mathbf{3},\ 4,\ 100$. With $n=5$ (odd), the median is at position $\frac{5+1}{2}=3$, so the median is $\mathbf{3}$.

**Step 3 — Compare.** The mean (22.4) is more than seven times the median (3).

**Interpretation.** Four of the five values lie between 2 and 4, so the typical value is about 3. The single value 100 drags the mean up to 22.4, a number that describes none of the observations. The median is ==resistant to the extreme value==, so it is the better summary here. A large mean–median gap signals @@right skew@@, an @@extreme observation@@, a @@mixture@@ of groups, or a @@data-quality problem@@; check which before choosing a summary.
:::

:::example Weighted mean
**Question.** Section A has 30 students with an average of 70; Section B has 10 students with an average of 80. What is the overall class average?

**Step 1 — Identify weights.** Each section's average must count in proportion to its number of students: $w_A=30$, $x_A=70$; $w_B=10$, $x_B=80$.

**Step 2 — Substitute.**
$$
\bar x_w=\frac{w_Ax_A+w_Bx_B}{w_A+w_B}=\frac{30(70)+10(80)}{30+10}=\frac{2100+800}{40}=\frac{2900}{40}=72.5
$$

**Step 3 — Check against the naive answer.** Averaging the two averages gives $(70+80)/2=75$, which is wrong.

**Interpretation.** The class average is **72.5**, closer to Section A's 70 because Section A has three times as many students. !!Averaging group means without weights over-counts the small group.!!
:::

## 2. Spread: variance, SD, IQR, fences, MAD

**Formulas.** The notes use $n-1$ for the sample variance (§3.4.5):

$$
s^2=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)^2,
\qquad s=\sqrt{s^2},
\qquad \text{IQR}=Q_3-Q_1,
$$
$$
\text{fences}=\big[\,Q_1-1.5\,\text{IQR},\ \ Q_3+1.5\,\text{IQR}\,\big],
\qquad \text{MAD}=\operatorname{median}\big|x_i-\tilde x\big|.
$$

**MAD** is the **median absolute deviation**: find the median $\tilde x$, measure each value's distance from it, then take the median of those distances. Because it uses medians, extreme values barely move it.

:::example Sample variance and standard deviation
**Question.** Compute the sample variance and standard deviation of $\{4,8,6,5,7\}$.

**Step 1 — Mean.** $\bar x=\dfrac{4+8+6+5+7}{5}=\dfrac{30}{5}=6$.

**Step 2 — Deviations and their squares.**

| $x_i$ | $x_i-\bar x$ | $(x_i-\bar x)^2$ |
|---|---|---|
| 4 | $4-6=-2$ | 4 |
| 8 | $8-6=2$ | 4 |
| 6 | $6-6=0$ | 0 |
| 5 | $5-6=-1$ | 1 |
| 7 | $7-6=1$ | 1 |
| **Sum** | **0** | **10** |

The deviations always sum to 0, which is a useful check.

**Step 3 — Variance.** Divide the sum of squares by $n-1=4$:
$$
s^2=\frac{10}{5-1}=\frac{10}{4}=2.5
$$

**Step 4 — Standard deviation.** $s=\sqrt{2.5}\approx1.58$.

**Interpretation.** A typical value lies about 1.58 units from the mean of 6. The variance is in **squared units**; the SD is back in the original units, which is why it is easier to interpret. Dividing by $n=5$ instead would give $2$, the population formula; !!the notes use $n-1$ for sample data!! because it is the unbiased estimator.
:::

:::example Ten ED waiting times
**Question.** Ten emergency-department waiting times (minutes) are $12,15,18,20,22,25,28,30,35,95$. Find the mean and median, the quartiles, IQR and fences, the SD with and without 95, and the MAD. Which summary would you report, and what should happen to the 95?

**Step 1 — Mean.** $\bar x=\dfrac{12+15+18+20+22+25+28+30+35+95}{10}=\dfrac{300}{10}=30$.

**Step 2 — Median.** $n=10$ is even, so average the values at positions 5 and 6: $\tilde x=\dfrac{22+25}{2}=23.5$. The mean (30) is above the median (23.5), which points to **right skew**.

**Step 3 — Quartiles by Type 7** (method in §3 below). Position $=1+(n-1)q$.
- $Q_1$: position $1+9(0.25)=3.25$ → a quarter of the way from the 3rd value (18) to the 4th (20): $Q_1=18+0.25(20-18)=18.5$.
- $Q_3$: position $1+9(0.75)=7.75$ → three-quarters of the way from the 7th value (28) to the 8th (30): $Q_3=28+0.75(30-28)=29.5$.
- $\text{IQR}=29.5-18.5=11$.

**Step 4 — Fences.**
$$
Q_1-1.5\,\text{IQR}=18.5-16.5=2,\qquad Q_3+1.5\,\text{IQR}=29.5+16.5=46
$$
Only **95** lies outside $[2,46]$, so it is **flagged**: drawn as a separate point on a boxplot.

**Step 5 — SD with the 95.**

| $x_i$ | 12 | 15 | 18 | 20 | 22 | 25 | 28 | 30 | 35 | 95 |
|---|---|---|---|---|---|---|---|---|---|---|
| $x_i-30$ | −18 | −15 | −12 | −10 | −8 | −5 | −2 | 0 | 5 | 65 |
| $(x_i-30)^2$ | 324 | 225 | 144 | 100 | 64 | 25 | 4 | 0 | 25 | **4225** |

Sum of squares $=5136$, so $s^2=\dfrac{5136}{9}=570.7$ and $s=\sqrt{570.7}\approx23.9$. The 95 alone contributes 4225 of the 5136.

**Step 6 — SD without the 95.** The nine remaining values have mean $\dfrac{205}{9}=22.78$ and sum of squared deviations $441.6$, so $s^2=\dfrac{441.6}{8}=55.2$ and $s\approx7.4$. ==One value triples the SD.==

**Step 7 — MAD.** Distances from the median 23.5, sorted: $1.5,\ 1.5,\ 3.5,\ 4.5,\ \mathbf{5.5},\ \mathbf{6.5},\ 8.5,\ 11.5,\ 11.5,\ 71.5$. With 10 distances, average the 5th and 6th: $\text{MAD}=\dfrac{5.5+6.5}{2}=6$. The MAD barely notices the 95.

**Interpretation.** Report the **median (23.5 min) and IQR (11 min)**, or the MAD (6 min), as the robust summary of a typical wait. Investigate the 95-minute wait before deciding anything: it may be a genuine long wait or a recording error. Do not delete it just because it is past the fence.
:::

## 3. Quantiles: the method matters (notes Q42 / Example 91)

For sorted data $x_{(1)}\le\dots\le x_{(n)}$, two common methods differ only in how they compute the **position**:

| method | position $h$ for quantile $p$ | software |
|---|---|---|
| **Type 7** | $1+(n-1)p$ | NumPy, pandas, R default, Excel PERCENTILE.INC |
| **Type 6** | $(n+1)p$ | Excel PERCENTILE.EXC, R type 6, Minitab |

### How to find a quartile by Type 7, step by step

This is the method the notes demonstrate (Example 91) and name for reports: "inclusive linear interpolation, Type 7". Use it in the quiz and write one line saying so.

**Rule:** sort the data, then

$$
\text{position}=1+(n-1)\times q,\qquad q=0.25\ (Q_1),\quad 0.5\ (\text{median}),\quad 0.75\ (Q_3).
$$

1. **Whole-number position** (such as 3): the quartile is that value.
2. **Position with a fraction** (such as 3.5 or 7.75): the whole part gives the **lower value** to start from, the fraction says **how far to move** towards the next value.
$$
\text{quartile}=\text{lower value}+\text{fraction}\times(\text{next value}-\text{lower value})
$$

The same rule works for odd and even $n$; only whether the position is whole or fractional changes.

:::example Odd count, positions land on whole numbers ($n=9$)
**Question.** Find $Q_1$, the median, $Q_3$, the IQR and the fences for $3,5,7,8,10,12,15,18,40$ using Type 7. Is any value flagged?

**Step 1 — Number the sorted values.**

| position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|
| value | 3 | 5 | **7** | 8 | **10** | 12 | **15** | 18 | 40 |

**Step 2 — Positions.**
- $Q_1$: $1+8(0.25)=3$ → the 3rd value, $Q_1=7$.
- Median: $1+8(0.5)=5$ → the 5th value, $10$.
- $Q_3$: $1+8(0.75)=7$ → the 7th value, $Q_3=15$.

**Step 3 — IQR and fences.** $\text{IQR}=15-7=8$. Fences: $7-1.5(8)=-5$ and $15+1.5(8)=27$.

**Interpretation.** 40 is above 27, so **40 is flagged** for investigation.
:::

:::example Odd count, positions land halfway ($n=11$)
**Question.** Find $Q_1$, $Q_3$, the IQR and the fences for the heart rates $67,68,69,70,71,72,73,74,75,76,180$ using Type 7. Is any value flagged?

**Step 1 — Number the sorted values.**

| position | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| value | 67 | 68 | **69** | **70** | 71 | 72 | 73 | **74** | **75** | 76 | 180 |

**Step 2 — Positions and interpolation.**
- $Q_1$: $1+10(0.25)=3.5$ → halfway from the 3rd value (69) to the 4th (70): $Q_1=69+0.5(70-69)=69.5$.
- $Q_3$: $1+10(0.75)=8.5$ → halfway from the 8th value (74) to the 9th (75): $Q_3=74+0.5(75-74)=74.5$.

**Step 3 — IQR and fences.** $\text{IQR}=74.5-69.5=5$. Fences: $69.5-7.5=62$ and $74.5+7.5=82$.

**Interpretation.** 180 is above 82, so **180 is flagged**. A resting heart rate of 180 is likely a recording error (perhaps 80) but must be checked against the source.
:::

:::example Even count ($n=10$)
**Question.** Find $Q_1$ and $Q_3$ for the waiting times $12,15,18,20,22,25,28,30,35,95$ using Type 7.

**Step 1 — Note the neighbours.** The 3rd and 4th values are 18 and 20; the 7th and 8th are 28 and 30.

**Step 2 — Positions and interpolation.**
- $Q_1$: $1+9(0.25)=3.25$ → a quarter of the way from 18 to 20: $Q_1=18+0.25(2)=18.5$.
- $Q_3$: $1+9(0.75)=7.75$ → three-quarters of the way from 28 to 30: $Q_3=28+0.75(2)=29.5$.

**Interpretation.** $Q_3$ is neither 28 nor 30 but between them, because the position 7.75 falls between the 7th and 8th values.
:::

:::note What "flagged" means
A value is **flagged** when it lies outside the fences $[Q_1-1.5\,\text{IQR},\ Q_3+1.5\,\text{IQR}]$. On a boxplot it is drawn as a separate point beyond the whisker. Flagged means **look at it more closely**, not delete it: a real extreme (a genuinely long wait) is kept, and a confirmed recording error is corrected. ==These methods identify observations for further investigation rather than providing automatic criteria for deletion.== (notes §2.5.2)
:::

:::warn Another hand method gives slightly different numbers
Splitting the data into halves and taking the median of each half gives $Q_1=18$, $Q_3=30$ for the waiting times. It is a valid method, but the notes demonstrate Type 7, so use Type 7 and state it. Here both methods flag the 95.
:::

:::example Latencies and the SLA (notes Example 91)
**Question.** Five server latencies are $120,135,142,150,165$ ms. The contract requires the 80th percentile to be at most 155 ms. Does the system pass? Compute it with Type 7 and with Type 6.

**Step 1 — Number the sorted values.**

| position | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| value | 120 | 135 | 142 | **150** | **165** |

**Step 2 — Type 7.** Position $=1+(5-1)(0.8)=4.2$ → 0.2 of the way from the 4th value (150) to the 5th (165):
$$
Q_{0.8}=150+0.2(165-150)=150+3=153\text{ ms}\ \Rightarrow\ 153\le155:\ \text{passes}
$$

**Step 3 — Type 6.** Position $=(5+1)(0.8)=4.8$ → 0.8 of the way from 150 to 165:
$$
Q_{0.8}=150+0.8(165-150)=150+12=162\text{ ms}\ \Rightarrow\ 162>155:\ \text{fails}
$$

**Interpretation.** The same five numbers give ==opposite verdicts==, a 9 ms gap caused only by the software default. With small samples (the notes flag $n<30$), the quantile method must be stated in the report and written into the contract.
:::

## 4. Shape: skewness

**Formula.** The notes give the population moment formula (§3.4.7):

$$
\gamma_1=\frac{\mathbb E[(X-\mu)^3]}{\sigma^3}
$$

For data, replace the expectation by an average over the $n$ values, and $\mu$, $\sigma$ by the data's mean and SD (dividing by $n$). Interpretation: $\gamma_1>0$ longer right tail; $\gamma_1<0$ longer left tail; $\gamma_1\approx0$ roughly symmetric, **not** necessarily normal.

:::example Skewness from one extreme value
**Question.** For $\{1,2,2,3,3,3,4,12\}$, compare the mean and median and find the sign of the skewness. What is causing it?

**Step 1 — Mean and median.** $\bar x=\dfrac{1+2+2+3+3+3+4+12}{8}=\dfrac{30}{8}=3.75$. With $n=8$, the median is the average of the 4th and 5th values: $\dfrac{3+3}{2}=3$. Mean > median already suggests right skew.

**Step 2 — Deviations, squares and cubes.**

| $x_i$ | $x_i-3.75$ | $(x_i-3.75)^2$ | $(x_i-3.75)^3$ |
|---|---|---|---|
| 1 | −2.75 | 7.5625 | −20.797 |
| 2 | −1.75 | 3.0625 | −5.359 |
| 2 | −1.75 | 3.0625 | −5.359 |
| 3 | −0.75 | 0.5625 | −0.422 |
| 3 | −0.75 | 0.5625 | −0.422 |
| 3 | −0.75 | 0.5625 | −0.422 |
| 4 | 0.25 | 0.0625 | 0.016 |
| 12 | 8.25 | 68.0625 | **561.516** |
| **Sum** | **0** | **83.5** | **528.75** |

**Step 3 — Numerator** (average cube): $\dfrac{528.75}{8}=66.09$.

**Step 4 — Denominator** ($\sigma^3$): $\sigma=\sqrt{\dfrac{83.5}{8}}=\sqrt{10.4375}=3.231$, so $\sigma^3=3.231^3=33.72$.

**Step 5 — Divide.** $\gamma_1=\dfrac{66.09}{33.72}\approx1.96$.

**Interpretation.** $\gamma_1>0$: a **long right tail**. Cubing keeps the sign and magnifies large distances, so the single value 12 contributes $+561.5$ while all seven other cubes together give only about $-32.8$. The skewness is created by one observation, which is why the notes warn that ==skewness statistics are themselves sensitive to extremes==: read them alongside a histogram or boxplot. (Using $s$ with $n-1$ in the denominator gives about 1.60: the same sign and the same conclusion. In the quiz the sign and its meaning matter most.)
:::

## 5. Association: covariance, Pearson, Spearman

**Formulas.** The notes use $n-1$ for the sample covariance (§3.4.8):

$$
s_{XY}=\frac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)(y_i-\bar y),
\qquad
r=\frac{s_{XY}}{s_X\,s_Y}=\frac{\sum(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum(x_i-\bar x)^2\,\sum(y_i-\bar y)^2}}
$$

Spearman's $\rho_S$ is Pearson's $r$ computed on the **ranks**. With no tied values it simplifies to

$$
\rho_S=1-\frac{6\sum d_i^2}{n(n^2-1)},\qquad d_i=\text{rank}(x_i)-\text{rank}(y_i).
$$

:::example Covariance, Pearson and Spearman by hand
**Question.** For $x=(1,2,3,4,5)$ and $y=(2,4,5,3,6)$, compute the covariance, Pearson $r$ and Spearman $\rho_S$, and interpret them.

**Step 1 — Means.** $\bar x=\dfrac{1+2+3+4+5}{5}=3$ and $\bar y=\dfrac{2+4+5+3+6}{5}=\dfrac{20}{5}=4$.

**Step 2 — Working table.**

| $x_i$ | $y_i$ | $x_i-\bar x$ | $y_i-\bar y$ | product | $(x_i-\bar x)^2$ | $(y_i-\bar y)^2$ |
|---|---|---|---|---|---|---|
| 1 | 2 | −2 | −2 | 4 | 4 | 4 |
| 2 | 4 | −1 | 0 | 0 | 1 | 0 |
| 3 | 5 | 0 | 1 | 0 | 0 | 1 |
| 4 | 3 | 1 | −1 | −1 | 1 | 1 |
| 5 | 6 | 2 | 2 | 4 | 4 | 4 |
| **Sum** | | **0** | **0** | **7** | **10** | **10** |

**Step 3 — Covariance.** Divide the sum of products by $n-1=4$:
$$
s_{XY}=\frac{7}{4}=1.75
$$
Its units are (units of $x$) × (units of $y$), so its size is hard to judge on its own.

**Step 4 — Pearson $r$.** Use the three column sums:
$$
r=\frac{7}{\sqrt{10\times10}}=\frac{7}{10}=0.70
$$
(Equivalently, $s_X=s_Y=\sqrt{10/4}=1.581$ and $r=\dfrac{1.75}{1.581\times1.581}=\dfrac{1.75}{2.5}=0.70$.)

**Step 5 — Spearman $\rho_S$.** Rank each variable from smallest (1) to largest (5).

| $x_i$ | $y_i$ | rank of $x$ | rank of $y$ | $d_i$ | $d_i^2$ |
|---|---|---|---|---|---|
| 1 | 2 | 1 | 1 | 0 | 0 |
| 2 | 4 | 2 | 3 | −1 | 1 |
| 3 | 5 | 3 | 4 | −1 | 1 |
| 4 | 3 | 4 | 2 | 2 | 4 |
| 5 | 6 | 5 | 5 | 0 | 0 |
| | | | | **Sum** | **6** |

$$
\rho_S=1-\frac{6\times6}{5\,(5^2-1)}=1-\frac{36}{120}=1-0.30=0.70
$$

**Interpretation.** Covariance is positive: larger $x$ tends to go with larger $y$. $r=0.70$ is a **moderately strong positive linear** association, and $\rho_S=0.70$ says the ranks agree to the same degree. The pair $(4,3)$ breaks the pattern, which is why neither reaches 1. Correlation describes association only; it does not show that $x$ causes $y$.
:::

:::example $r=0$ but a perfect relationship (notes Q48)
**Question.** Notes Q48: can two variables have Pearson $r=0$ and still be perfectly related? Show it with $X=(-2,-1,0,1,2)$ and $Y=X^2$.

**Step 1 — Build $Y$.** $Y=X^2=(4,1,0,1,4)$.

**Step 2 — Means.** $\bar X=\dfrac{-2-1+0+1+2}{5}=0$ and $\bar Y=\dfrac{4+1+0+1+4}{5}=\dfrac{10}{5}=2$.

**Step 3 — Working table.**

| $X_i$ | $Y_i$ | $X_i-\bar X$ | $Y_i-\bar Y$ | product |
|---|---|---|---|---|
| −2 | 4 | −2 | 2 | −4 |
| −1 | 1 | −1 | −1 | 1 |
| 0 | 0 | 0 | −2 | 0 |
| 1 | 1 | 1 | −1 | −1 |
| 2 | 4 | 2 | 2 | 4 |
| | | | **Sum** | **0** |

**Step 4 — Conclude.** The sum of products is 0, so $s_{XY}=0$ and therefore $r=0$.

**Interpretation.** $Y$ is completely determined by $X$, yet $r=0$. The relationship is a U shape: the left half goes down and the right half goes up, and the two halves cancel exactly. ==$r=0$ means no *linear* association, not no relationship==, so always look at the scatterplot before reading a correlation.
:::

:::example One outlier creates a correlation
**Question.** For $x=(1,2,\dots,10)$ and $y=(1,10,3,9,7,6,5,2,4,8)$, compute Pearson $r$. Then add one point at $(40,40)$ and compute $r$ and Spearman $\rho_S$ again. What should the analyst conclude?

**Step 1 — Before the outlier.** Both means are $5.5$. The working table (as in the first example) gives $\sum(x_i-\bar x)(y_i-\bar y)=1.5$ and $\sum(x_i-\bar x)^2=\sum(y_i-\bar y)^2=82.5$, so
$$
r=\frac{1.5}{\sqrt{82.5\times82.5}}=\frac{1.5}{82.5}\approx0.02
$$
There is essentially **no** linear relationship.

**Step 2 — After adding $(40,40)$.** With 11 points, both means become $\dfrac{55+40}{11}=8.64$. The new point sits far from both means in the same direction, so its product $(40-8.64)(40-8.64)\approx983$ swamps everything else. The new sums are about $1083.6$ (products) and $1164.6$ (squares), so
$$
r=\frac{1083.6}{1164.6}\approx0.93
$$

**Step 3 — Spearman.** On ranks, $(40,40)$ is simply rank 11 for both variables: one more agreeing pair, not a huge one. $\rho_S\approx0.26$.

**Interpretation.** One observation turned "no relationship" ($r\approx0.02$) into an apparently strong one ($r\approx0.93$), while Spearman stays weak. This is the notes' "influence of outliers" limitation: !!a strong $r$ may be one observation!!. Inspect the scatterplot, investigate the point, and compare with Spearman.
:::

**Covariance is unit-dependent.** Measuring $X$ in cm instead of m multiplies $s_{XY}$ by 100 but leaves $r$ unchanged, which is why covariances cannot be compared across pairs of variables and correlations can.

## 6. Missingness rates

**Formulas.**

$$
r_j=\frac{\#\text{ missing in feature }j}{n},\qquad r_i=\frac{\#\text{ missing features in record }i}{p},\qquad P(\text{feature }j\text{ missing}\mid G=g)
$$

Here $n$ is the number of records and $p$ the number of features.

:::example Notes Q19 and Example 71
**Question.** Notes Q19: income is missing for 450 of 2,000 patients. Compute the variable-level missingness rate and say how to check whether it is concentrated in some groups. Then: what is the record-level rate for a record missing 3 of 12 features? And in Example 71 (10,000 patients per insurance group, income missing 55%, 10% and 25%), how many complete cases remain per group, and why does it matter?

**Step 1 — Variable level.** $r_{\text{income}}=\dfrac{450}{2000}=0.225$, so **22.5%** of patients have no income recorded.

**Step 2 — Subgroup level.** Compute $P(\text{income missing}\mid G=g)$ separately for each age band, insurance type, hospital and so on. The overall 22.5% can hide one group at 60% and another at 5%.

**Step 3 — Record level.** $r_i=\dfrac{3}{12}=0.25$: this record is missing a quarter of its features.

**Step 4 — Complete cases in Example 71.** Each group starts with 10,000 patients; the complete cases are those with income present.

| group | income missing | complete cases kept |
|---|---|---|
| Medicare | 55% | $10{,}000\times0.45=4{,}500$ |
| Medicaid | 10% | $10{,}000\times0.90=9{,}000$ |
| Private | 25% | $10{,}000\times0.75=7{,}500$ |

**Interpretation.** Dropping incomplete rows leaves Medicaid with twice as many patients as Medicare, so Medicaid dominates what the model learns about income. ==Effective sample sizes become unequal==, and the model is least reliable for Medicare patients, which one overall accuracy figure would hide.
:::

## 7. Scaling and transformations

**Formulas.** All parameters come from the **training** set:

| method | formula |
|---|---|
| standardization | $z=(x-\mu_{\text{train}})/\sigma_{\text{train}}$ |
| min–max | $(x-x_{\min})/(x_{\max}-x_{\min})$ |
| robust | $(x-\text{median})/\text{IQR}$ |
| unit vector | $x/\lVert x\rVert_2$ |
| log | $\log(1+x)$ |

:::example Fit on training, apply to test
**Question.** Training ages are $20,30,40,50,60$. Standardize them, then standardize a test patient aged 70. Also give the min–max and robust-scaled values of 45.

**Step 1 — Training mean and SD.** $\mu=\dfrac{20+30+40+50+60}{5}=40$. Deviations $-20,-10,0,10,20$; squares $400,100,0,100,400$, sum $1000$. So $s=\sqrt{1000/4}=\sqrt{250}\approx15.81$.

**Step 2 — Standardize the training ages.**

| age | $(x-40)/15.81$ | $z$ |
|---|---|---|
| 20 | $-20/15.81$ | −1.26 |
| 30 | $-10/15.81$ | −0.63 |
| 40 | $0/15.81$ | 0 |
| 50 | $10/15.81$ | 0.63 |
| 60 | $20/15.81$ | 1.26 |

**Step 3 — The test patient.** A new patient aged 70 arrives. Reuse the mean and SD from Step 1, which came from the training ages only:
$$
z=\frac{70-40}{15.81}\approx1.90
$$
This is the correct method. Nothing leaks here.

:::warn The mistake to avoid
Do **not** add the test patient's 70 to the list and recompute the mean and SD from all six ages. That would give mean $=270/6=45$ and $s=\sqrt{1750/5}=18.71$, so $z=(70-45)/18.71\approx1.34$. The test patient's own age would have shaped the scale it is measured on, so it is no longer "unseen". !!Recomputing $\mu$ and $s$ with the test data included is leakage!! (notes §3.5.2): the notes call this train–test contamination.
:::

**Step 4 — Min–max of 45.** Training min 20, max 60: $\dfrac{45-20}{60-20}=\dfrac{25}{40}=0.625$.

**Step 5 — Robust scaling of 45.** Median 40. Type 7 quartiles of the training data: positions 2 and 4, so $Q_1=30$, $Q_3=50$, IQR $=20$. Robust value $=\dfrac{45-40}{20}=0.25$.

**Interpretation.** Every transform is fitted once on the training data and then applied, unchanged, to the test and production data.
:::

:::example Why min–max fails with an outlier
**Question.** Incomes are 30k, 45k, 60k, 80k and 2,000k. Min–max scale them. What goes wrong, and what would you use instead?

**Step 1 — Range.** $x_{\min}=30$k and $x_{\max}=2000$k, so the range is $1970$k.

**Step 2 — Scale each value.**

| income | $(x-30)/1970$ | scaled |
|---|---|---|
| 30k | $0/1970$ | 0 |
| 45k | $15/1970$ | 0.008 |
| 60k | $30/1970$ | 0.015 |
| 80k | $50/1970$ | 0.025 |
| 2,000k | $1970/1970$ | 1 |

**Interpretation.** The four ordinary incomes are squashed into $[0,\ 0.03]$ because ==one extreme value sets the range==, so the model can barely tell them apart. Robust scaling (median and IQR) or $\log(1+x)$ is better here.
:::

:::example Log and unit-vector transforms
**Question.** Apply $\log(1+x)$ to $0,9,99,999,9999$, and unit-vector scale $(3,4)$. What does each transformation do to the data?

**Step 1 — Log transform** (natural log):

| $x$ | $1+x$ | $\log(1+x)$ |
|---|---|---|
| 0 | 1 | 0 |
| 9 | 10 | 2.30 |
| 99 | 100 | 4.61 |
| 999 | 1000 | 6.91 |
| 9999 | 10000 | 9.21 |

Each tenfold increase adds about 2.30. The $+1$ makes $x=0$ allowed, since $\log 0$ is undefined.

**Step 2 — Unit vector.** Length $\lVert(3,4)\rVert_2=\sqrt{3^2+4^2}=\sqrt{25}=5$, so $(3,4)/5=(0.6,\ 0.8)$, which has length 1.

**Interpretation.** The log compresses large values, so the model reads **relative** changes rather than absolute ones. The unit vector keeps only the **direction** of the row and discards its size.
:::

## 8. Encoding categorical variables

:::example One-hot with a reference category (notes Example 100)
**Question.** Gender has three categories: Male, Female, Other. One-hot encode it for a linear model with Other as the reference. With $\beta_0=50$, $\beta_1=4$ (Male), $\beta_2=-2$ (Female), give each group's prediction. Why can't you keep all three dummies and an intercept?

**Step 1 — Encode.** Two dummy columns, Male and Female; Other is the row with both equal to 0.

| category | Male | Female |
|---|---|---|
| Male | 1 | 0 |
| Female | 0 | 1 |
| Other | 0 | 0 |

**Step 2 — Model.** $\hat y=\beta_0+\beta_1\,\text{Male}+\beta_2\,\text{Female}$.

**Step 3 — Predictions.**
- Other: $\hat y=\beta_0=50$.
- Male: $\hat y=\beta_0+\beta_1=50+4=54$.
- Female: $\hat y=\beta_0+\beta_2=50-2=48$.

**Step 4 — Why drop one.** With all three dummies, every row has Male + Female + Other = 1, which equals the intercept column. The columns are perfectly dependent, so the coefficients cannot be identified.

**Interpretation.** $\beta_1=4$ is the Male–Other difference, and $\beta_2=-2$ the Female–Other difference. $K$ categories need $K-1$ dummies with an intercept, so 40,000 ZIP codes would need 39,999 sparse columns: one-hot fails at **high cardinality**.
:::

:::example Frequency encoding (notes Example 101)
**Question.** Ten customers live in LHR (4), KHI (3), ISL (2) and PEW (1). Frequency-encode city. What is one limitation of this encoding?

**Step 1 — Divide each count by the total of 10.**

| city | count | frequency |
|---|---|---|
| LHR | 4 | $4/10=0.4$ |
| KHI | 3 | $3/10=0.3$ |
| ISL | 2 | $2/10=0.2$ |
| PEW | 1 | $1/10=0.1$ |

**Interpretation.** One numeric column replaces four dummies. !!Two cities with equal frequencies get the same value even if they behave very differently!! (notes Table 33).
:::

:::example Target encoding, smoothing, and the notes' slip (Examples 102–103)
**Question.** Default outcomes by occupation are Teacher $0,0,1$; Driver $1,1,0$; Engineer $1$ (one person). Target-encode occupation, explain the problem with the Engineer value, and smooth it with $\lambda=10$.

**Step 1 — Plain target encoding** (mean outcome per category):

| occupation | outcomes | encoding |
|---|---|---|
| Teacher | 0, 0, 1 | $1/3\approx0.33$ |
| Driver | 1, 1, 0 | $2/3\approx0.67$ |
| Engineer | 1 | $1/1=1.00$ |

**Step 2 — The problem.** The Engineer's encoding is built from that one person's own outcome, so ==the feature *is* the label==: target leakage.

**Step 3 — Global mean.** $\bar y=\dfrac{3}{6}=0.5$ (three defaults among six people).

**Step 4 — Smoothing.**
$$
\text{TE}(c)=\frac{n_c\bar y_c+\lambda\bar y}{n_c+\lambda}
$$
Engineer: $\dfrac{1(1)+10(0.5)}{1+10}=\dfrac{6}{11}\approx0.545$. Teacher: $\dfrac{3(1/3)+10(0.5)}{3+10}=\dfrac{6}{13}\approx0.46$.

!!The notes print 0.455 for the Engineer; that is an arithmetic slip, since $6/11=0.545$.!! The point is unchanged: the value moves from 1.00 towards the global 0.5.

**Interpretation.** Smoothing pulls small categories towards the global mean; larger $n_c$ means less pull. Compute the encodings **out-of-fold**, so a row's own outcome never enters its feature. A category absent from the other folds, or unseen at deployment, gets the global training mean.
:::

## 9. Interactions and polynomial features

:::example Interaction (notes §3.5.7)
**Question.** Expenditure $=5+0.3\,\text{income}+2\,\text{size}+0.1\,\text{income}\times\text{size}$. What is the effect of one more unit of income for a household of 2, and for a household of 5?

**Step 1 — General form.** For $\hat y=\beta_0+\beta_1x_1+\beta_2x_2+\beta_3x_1x_2$, increasing $x_1$ by one unit changes $\hat y$ by $\beta_1+\beta_3x_2$.

**Step 2 — Substitute** $\beta_1=0.3$, $\beta_3=0.1$:
- size 2: $0.3+0.1(2)=0.5$.
- size 5: $0.3+0.1(5)=0.8$.

**Interpretation.** One more unit of income raises expenditure by 0.5 for a household of 2 but by 0.8 for a household of 5. ==The effect of $x_1$ depends on $x_2$== whenever $\beta_3\neq0$.
:::

**Polynomial feature count.** Degree 2 on $p$ variables gives $p$ linear terms, $p$ squares and $\binom p2$ products: $p+\frac{p(p+1)}{2}$ in total. For $p=2$: $x_1,x_2,x_1^2,x_2^2,x_1x_2$ (5). For $p=10$: $10+55=65$. That rapid growth is the notes' "excessive dimensionality" risk.

## 10. Time-window features

:::example Lags, differences and rolling windows
**Question.** Daily spend on days 1–6 is $100,120,90,150,130,400$. To predict on day 6, compute lag-1, the difference, the percentage change, and the 3-day rolling mean and SD using only earlier days. Which window choice would leak?

**Step 1 — Allowed information.** Only days 1–5 are known when predicting day 6.

| day | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| spend | 100 | 120 | 90 | 150 | 130 | 400 (unknown yet) |

**Step 2 — Lag and changes.**
- lag-1 $=x_5=130$.
- difference $=x_5-x_4=130-150=-20$.
- percentage change $=\dfrac{-20}{150}=-13.3\%$.

**Step 3 — Rolling mean** over days 3–5: $\dfrac{90+150+130}{3}=\dfrac{370}{3}=123.3$.

**Step 4 — Rolling SD** over the same window (divide by $3-1=2$): deviations $-33.3$, $26.7$, $6.7$; squares $1111.1$, $711.1$, $44.4$, sum $1866.7$. So $s=\sqrt{1866.7/2}=\sqrt{933.3}\approx30.6$.

**Interpretation.** Day 6's 400 must not appear in day 6's features. !!A centred window (days 5–7) would include the future: temporal leakage.!! Once day 6 is observed, its difference is $400-130=270$, a $208\%$ jump, which is a flag-worthy change for fraud detection.
:::

## 11. Cyclical encoding

**Formulas.** For a cycle of length $P$:

$$
x_{\sin}=\sin\frac{2\pi x}{P},\qquad x_{\cos}=\cos\frac{2\pi x}{P}
$$

:::example Hours of the day
**Question.** Encode the hours 0, 6, 12, 18 and 23 cyclically with $P=24$. Show that 23:00 and 00:00 end up close together.

**Step 1 — Angle.** Each hour is $\frac{360°}{24}=15°$ round the circle, so hour $x$ sits at angle $15x$ degrees.

**Step 2 — Encode.**

| hour | angle | $\sin$ | $\cos$ |
|---|---|---|---|
| 0 | 0° | 0 | 1 |
| 6 | 90° | 1 | 0 |
| 12 | 180° | 0 | −1 |
| 18 | 270° | −1 | 0 |
| 23 | 345° | −0.259 | 0.966 |

**Step 3 — Distance between 23:00 and 00:00.**
$$
\sqrt{(-0.259-0)^2+(0.966-1)^2}=\sqrt{0.067+0.001}\approx0.26
$$
For comparison, 0:00 and 12:00 are $\sqrt{0^2+(1-(-1))^2}=2$ apart, the largest possible distance.

**Interpretation.** As plain integers, hours 23 and 0 are 23 apart; on the circle they are ==neighbours again==. Days of the week work the same way with $P=7$: Sunday–Monday distance is about 0.87, Monday–Thursday about 1.95.
:::

## 12. Plot sizes and screening counts

- **Correlation heatmap:** $p$ variables give $\binom p2=\frac{p(p-1)}{2}$ distinct pairs. $p=100$ gives $\frac{100\times99}{2}=$ **4,950** (notes). Expect some large values by chance.
- **Pair plot:** $p^2$ panels ($p$ diagonal plus $p(p-1)$ off-diagonal); $p=6$ gives 36 panels showing 15 distinct pairs.

:::example Equal-width versus equal-frequency bins
**Question.** Bin the data $1,2,2,3,4,5,6,8,15,40$ into 4 equal-width bins and into 4 equal-frequency bins. What does each show?

**Step 1 — Equal width.** Width $=\dfrac{x_{\max}-x_{\min}}{k}=\dfrac{40-1}{4}=9.75$.

| bin | range | values | count |
|---|---|---|---|
| 1 | 1 to 10.75 | 1, 2, 2, 3, 4, 5, 6, 8 | 8 |
| 2 | 10.75 to 20.5 | 15 | 1 |
| 3 | 20.5 to 30.25 | none | 0 |
| 4 | 30.25 to 40 | 40 | 1 |

**Step 2 — Equal frequency.** Use the quartiles as edges (Type 7): $Q_1=2.25$, median $=4.5$, $Q_3=7.5$. The bins $[1,2.25]$, $(2.25,4.5]$, $(4.5,7.5]$, $(7.5,40]$ hold 3, 2, 2 and 3 values.

**Interpretation.** With equal widths, the outlier 40 stretches the range so that 8 of 10 values fall into one bin, hiding all structure. Equal-frequency bins spread the values evenly but have unequal widths, which must be shown on the axis.
:::

## 13. Big Data paradox (Meng)

**Formula.**

$$
\bar X_S-\bar X_U=\rho_{R,X}\sqrt{\frac{N-n}{n}}\;\sigma_X
$$

Here $\bar X_S$ is the dataset's mean, $\bar X_U$ the true population mean, $\rho_{R,X}$ the correlation between being included and the value of $X$, $N$ the population size and $n$ the dataset size.

:::example A biased million
**Question.** A dataset of $n=1{,}000{,}000$ comes from a population of $N=10{,}000{,}000$, with inclusion–outcome correlation $\rho_{R,X}=0.05$ and $\sigma_X=1$. How large is the error in the mean, and how does it compare with a simple random sample of the same size?

**Step 1 — The square-root term.**
$$
\sqrt{\frac{N-n}{n}}=\sqrt{\frac{10{,}000{,}000-1{,}000{,}000}{1{,}000{,}000}}=\sqrt{9}=3
$$

**Step 2 — Error.** $0.05\times3\times1=0.15$.

**Step 3 — Random-sample comparison.** A simple random sample of the same size has $\rho_{R,X}=0$, so no bias, and a standard error of only $\dfrac{\sigma}{\sqrt n}=\dfrac{1}{1000}=0.001$: 150 times smaller.

**Step 4 — Shrinking the data.** With $n=100{,}000$: $\sqrt{\dfrac{9{,}900{,}000}{100{,}000}}=\sqrt{99}\approx9.95$, so the error is $0.05\times9.95\approx0.50$.

**Interpretation.** A million biased rows estimate the mean worse than a small random sample would. More data shrinks the square-root term only slowly, and ==no amount of $n$ removes $\rho_{R,X}$==. If inclusion is random ($\rho_{R,X}=0$), the bias term vanishes.
:::

## 14. Practice (answers hidden)

:::question P1. Data $\{5,7,8,9,10,11,12,40\}$. Find the mean, median, Type 7 $Q_1$ and $Q_3$, IQR and the fences. Is 40 an outlier by the rule? Should it be deleted?
:::solution Answer
**Mean:** $\dfrac{5+7+8+9+10+11+12+40}{8}=\dfrac{102}{8}=12.75$.

**Median:** $n=8$, so average the 4th and 5th values: $\dfrac{9+10}{2}=9.5$.

**Quartiles (Type 7):**
- $Q_1$: position $1+7(0.25)=2.75$ → three-quarters of the way from the 2nd value (7) to the 3rd (8): $7+0.75(1)=7.75$.
- $Q_3$: position $1+7(0.75)=6.25$ → a quarter of the way from the 6th value (11) to the 7th (12): $11+0.25(1)=11.25$.

**IQR** $=11.25-7.75=3.5$; $1.5\times3.5=5.25$. **Fences:** $7.75-5.25=2.5$ and $11.25+5.25=16.5$.

**Conclusion:** 40 lies beyond 16.5, so it is **flagged**. It should be **investigated, not deleted automatically**: it may be a genuine extreme or an error.
:::
:::

:::question P2. Compute the sample variance and SD of $\{2,4,4,4,5,5,7,9\}$.
:::solution Answer
**Mean:** $\dfrac{40}{8}=5$.

| $x_i$ | 2 | 4 | 4 | 4 | 5 | 5 | 7 | 9 |
|---|---|---|---|---|---|---|---|---|
| $x_i-5$ | −3 | −1 | −1 | −1 | 0 | 0 | 2 | 4 |
| $(x_i-5)^2$ | 9 | 1 | 1 | 1 | 0 | 0 | 4 | 16 |

Sum of squares $=32$. **Variance:** $s^2=\dfrac{32}{8-1}=\dfrac{32}{7}\approx4.57$. **SD:** $s=\sqrt{4.57}\approx2.14$. (Dividing by $n$ would give 4 and SD 2.)
:::
:::

:::question P3. $x=(1,2,3,4)$, $y=(10,20,40,80)$. Compute Pearson $r$ and Spearman $\rho_S$. Why do they differ?
:::solution Answer
**Means:** $\bar x=2.5$, $\bar y=\dfrac{150}{4}=37.5$.

| $x_i$ | $y_i$ | $x_i-\bar x$ | $y_i-\bar y$ | product | $(x_i-\bar x)^2$ | $(y_i-\bar y)^2$ |
|---|---|---|---|---|---|---|
| 1 | 10 | −1.5 | −27.5 | 41.25 | 2.25 | 756.25 |
| 2 | 20 | −0.5 | −17.5 | 8.75 | 0.25 | 306.25 |
| 3 | 40 | 0.5 | 2.5 | 1.25 | 0.25 | 6.25 |
| 4 | 80 | 1.5 | 42.5 | 63.75 | 2.25 | 1806.25 |
| **Sum** | | | | **115** | **5** | **2875** |

**Pearson:** $r=\dfrac{115}{\sqrt{5\times2875}}=\dfrac{115}{119.9}\approx0.96$.

**Spearman:** the ranks of $x$ and $y$ are both $1,2,3,4$, so every $d_i=0$ and $\rho_S=1$.

**Why they differ:** the relationship is perfectly **monotonic** (always increasing) but **not linear** ($y$ doubles each step), so Spearman is 1 while Pearson is below 1.
:::
:::

:::question P4. Training values $10,20,30,40,50$. Standardize the test value 65, and give its min–max value. What is unusual about the min–max result?
:::solution Answer
**Training mean:** $\mu=30$. **Training SD:** deviations $-20,-10,0,10,20$, squares sum to $1000$, so $s=\sqrt{1000/4}=15.81$.

**Standardize:** $z=\dfrac{65-30}{15.81}\approx2.21$.

**Min–max:** $\dfrac{65-10}{50-10}=\dfrac{55}{40}=1.375$.

**What is unusual:** the value is **outside $[0,1]$** because the test value exceeds the training maximum. That is expected and correct: you must not refit the min and max on test data.
:::
:::

:::question P5. A category has 4 rows with outcomes $1,1,1,0$; the global rate is 0.2. Give its plain and smoothed ($\lambda=6$) target encodings.
:::solution Answer
**Plain:** $\bar y_c=\dfrac{1+1+1+0}{4}=0.75$.

**Smoothed:** $\text{TE}=\dfrac{n_c\bar y_c+\lambda\bar y}{n_c+\lambda}=\dfrac{4(0.75)+6(0.2)}{4+6}=\dfrac{3+1.2}{10}=0.42$.

**Interpretation:** smoothing pulls a small category towards the global rate. Out-of-fold computation is still needed to keep each row's own outcome out of its feature.
:::
:::

:::question P6. Encode 3 AM and 9 PM cyclically ($P=24$). Which of 9 PM and 3 AM is closer to midnight?
:::solution Answer
**3 AM:** angle $15\times3=45°$, so $(\sin45°,\cos45°)=(0.707,\ 0.707)$.

**9 PM = 21:00:** angle $15\times21=315°$, so $(\sin315°,\cos315°)=(-0.707,\ 0.707)$.

**Midnight:** $(0,1)$.

**Distances:** 3 AM: $\sqrt{0.707^2+(0.707-1)^2}=\sqrt{0.5+0.086}\approx0.77$. 9 PM: $\sqrt{(-0.707)^2+(0.707-1)^2}\approx0.77$.

**Conclusion:** both are equally close (3 hours each way), which the integer encoding (3 vs 21) would hide.
:::
:::

:::question P7. A dataset has 1,200 rows; blood pressure is missing in 96 rows, heart rate in 90, and 85 rows are missing both. Compute $r_j$ for each and comment on the pattern.
:::solution Answer
**Rates:** $r_{\text{BP}}=\dfrac{96}{1200}=0.08$ and $r_{\text{HR}}=\dfrac{90}{1200}=0.075$.

**Pattern:** 85 of the 90 rows missing heart rate also miss blood pressure, that is $\frac{85}{90}\approx94\%$. This strong **co-missingness** suggests one cause (such as a failed monitoring device), not random gaps.

**Next step:** investigate the cause, and check whether it is concentrated in particular wards or times (subgroup-level missingness).
:::
:::

:::question P8. Model: $\hat y=2+0.5x_1+1.2x_2-0.3x_1x_2$. What is the effect of a one-unit increase in $x_1$ when $x_2=0$ and when $x_2=4$?
:::solution Answer
**Effect of $x_1$:** $\beta_1+\beta_3x_2=0.5-0.3x_2$.

- $x_2=0$: $0.5-0.3(0)=0.5$.
- $x_2=4$: $0.5-0.3(4)=0.5-1.2=-0.7$.

**Interpretation:** the effect of $x_1$ **changes sign** depending on $x_2$: a genuine interaction.
:::
:::
