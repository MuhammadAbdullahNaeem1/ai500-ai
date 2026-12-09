# M3 · Notes C — Sampling, inference, testing and case studies (3.6–3.12)

Module 3 notes, Sections 3.6–3.12 (PDF pages 126–196): statistical foundations, confidence intervals, hypothesis testing, effect size, common analytical mistakes, Cohen's and Fleiss' $\kappa$, and three case studies. **All of this is on the final exam.** Definitions are quoted in the notes' own words.

<div class="pdf-links">
<a href="pdfs/notes/Module-3-Notes.pdf#page=126">Module 3 notes (PDF, from p.126)</a>
<a href="final-guide.html">Final exam guide</a>
<a href="m3-answers-3.html">Back questions Q73–100</a>
<a href="final-numericals.html">Final numericals</a>
</div>

## 3.6 Statistical foundations

### 3.6.1 Population versus sample

> **Notes wording** — “A population is the complete collection of units, observations, or potential outcomes about which an analysis intends to make a statement.” “A sample is the subset of that population that is actually observed and analyzed.” “Population quantities are generally called parameters, whereas quantities calculated from the observed sample are called statistics” (§3.6.1)

The purpose of inference is to use the sample to learn about population parameters **while accounting for uncertainty**. A statistic describes the data you have; a parameter describes a population quantity you usually cannot see.

:::figs
m3-p127|Figure 60 — population parameters versus sample statistics
:::

### 3.6.2 The target population must be explicit

A dataset can represent one population well and another poorly. Records from one hospital support conclusions about **that hospital's patients in that period**, not about all patients in the country, rural hospitals, people who never sought care, or future patients after protocols change.

> **Notes wording** — “Generalization is therefore not determined simply by sample size. It depends on the relationship between the observed sample, the sampling mechanism, and the intended target population.” (§3.6.2)

Example 114: 10,000 patients from one urban hospital; 100,000 volunteers in an online poll; one million existing-customer loan applications — all large, all possibly unrepresentative of the intended population.

### 3.6.3 Sampling methods — benefits and pitfalls

| method | how units are chosen | benefit | pitfall | notes example |
|---|---|---|---|---|
| **Simple random** | every eligible unit has an equal chance | foundation for classical procedures; no deliberate concentration | needs a complete list (sampling frame); small groups may be missed by chance | 500 of 10,000 students for study time (Ex. 115) |
| **Stratified** | population split into meaningful **strata**, sampled within each | every important group represented; improves **efficiency** when strata relate to the outcome | strata must be defined in advance; unequal sampling needs **weights** | 250 customers from each of North, South, East, West (Ex. 116) |
| **Cluster** | naturally occurring groups (schools, hospitals, villages) are sampled | cheaper and practical | units in a cluster are correlated; treating them as independent gives **standard errors that are too small** | 20 hospitals × 100 patients for recovery time (Ex. 117) |
| **Convenience** | whoever is easy to reach | quick, useful for exploration and generating hypotheses | **representativeness cannot be assumed** | 100 mall shoppers between 2 and 5 p.m. (Ex. 118) |
| **Voluntary response** | individuals decide to take part | easy to collect | respondents differ from non-respondents, often the very positive or very negative | online transport survey (Ex. 119) |
| **Case-control** | selected partly by outcome status (cases and controls) | enough cases of a **rare** outcome | the case proportion is **not** the population prevalence; analysis must account for the selection | 200 cancer cases + 200 controls (Ex. 120) |

> **Notes wording** — “Because observations within the same cluster may be correlated, treating them as completely independent can produce standard errors that are too small.” (§3.6.3) “Convenience samples can be useful for exploratory work, but their representativeness cannot be assumed.” (§3.6.3)

### 3.6.4 Sampling bias

> **Notes wording** — “Sampling bias occurs when the mechanism determining whether a unit enters the observed dataset is systematically related to the quantity being studied.” (§3.6.4)

With inclusion indicator $R_i=1$ if unit $i$ is included, $0$ otherwise: if $\text{Corr}(R,Y)\neq0$, the sample mean need not estimate the population mean without bias. Examples: online polls missing people without internet; patients who sought care; satisfaction surveys dominated by extremes; sensors that failed completely; social-media users.

> **Notes wording** — “Sampling bias is a form of systematic error. Increasing the number of observations can reduce random sampling variability, but it does not necessarily remove systematic selection bias.” “A large sample can provide a very precise estimate of the wrong population quantity.” (§3.6.4)

The other **types of bias** (measurement, label, survivorship, selection, historical) are in [§3.2.5](m3a-notes.html#3-2-5-identifying-bias).

### 3.6.5 Sampling variability

Different samples from the same population give different estimates. The standard error of the mean,

$$
\text{SE}(\bar x)=\frac{s}{\sqrt n},
$$

shrinks by the **square-root law**: to halve it you need four times as much data.

:::figs
m3-p135|Figure 61 — sampling variability and the standard error of the sample mean
:::

### 3.6.6 Bias and variance of an estimator

An **estimator** is a rule for estimating a parameter $\theta$ from data; $\hat\theta$ is its value.

$$
\text{Bias}(\hat\theta)=\mathbb E[\hat\theta]-\theta,\qquad \text{Var}(\hat\theta)=\mathbb E\big[(\hat\theta-\mathbb E[\hat\theta])^2\big],\qquad \text{MSE}=\mathbb E[(\hat\theta-\theta)^2]=\text{Bias}(\hat\theta)^2+\text{Var}(\hat\theta)
$$

> **Notes wording** — “Bias describes systematic deviation from the target, whereas variance describes how much the estimator would fluctuate across repeated samples” (§3.6.6) “An estimator can produce highly consistent results while being consistently wrong if it has substantial bias.” (§3.6.6)

:::figs
m3-p136|Figure 62 — bias, variance and MSE as bull's-eye plots
:::

:::example Ex. 121 — a precise but wrong income estimate
**Question.** A researcher estimates average national income from 10 million users of a professional networking site and gets \$60,000 with a tiny standard error. Is \$60,000 a good estimate?

**Solution.** No. The standard error is small because $n$ is huge, so the estimate of **this sample's** mean is precise. But users are more educated and more often formally employed than the population, so the estimate is **biased**; if the true mean is \$40,000, the huge dataset sits precisely around the wrong value. ==Precision and representativeness are different concepts.==
:::

### 3.6.7 Sources of uncertainty

Ordinary sampling variability is only one source. The notes list: **finite sampling, measurement error, missing data, label uncertainty, parameter estimation, model specification, feature selection, hyperparameter selection, distribution shift, analyst decisions, unknown causal structure.**

> **Notes wording** — “These sources of uncertainty do not necessarily appear in a conventional standard error.” (§3.6.7)

A rigorous analysis separates three questions: how much would the estimate vary if sampling were repeated; how much uncertainty comes from measurement, modelling and analytical decisions; how likely is the relationship to stay valid if the environment changes (Example 123: a narrow 15–25% CI for readmission risk covers only the first).

## 3.7 Confidence intervals

### 3.7.1–3.7.2 What a confidence interval is

A $100(1-\alpha)\%$ confidence interval is built so that, under the procedure's assumptions, $P_\theta\big(L(X)\le\theta\le U(X)\big)=1-\alpha$. $\alpha$ is the significance level and $1-\alpha$ the confidence level.

> **Notes wording** — “The probability statement refers to the procedure across repeated samples, not to the fixed parameter changing randomly from one sample to another.” (§3.7.1)

A **point estimate** is one value $\hat\theta$; an **interval estimate** is $[L(X),U(X)]$ and communicates the sampling uncertainty.

### 3.7.3 Confidence interval for a mean

When observations are roughly independent and the population variance is unknown:

$$
\bar x\ \pm\ t_{1-\alpha/2,\ n-1}\ \frac{s}{\sqrt n}
\qquad\Longleftrightarrow\qquad
\text{estimate}\ \pm\ \text{critical value}\times\text{standard error}
$$

$\bar x$ sample mean, $s$ sample SD, $n$ sample size, $t_{1-\alpha/2,n-1}$ the critical value from the $t$-distribution with $n-1$ degrees of freedom. The **margin of error** is $t_{1-\alpha/2,n-1}\,s/\sqrt n$.

:::warn The interpretation examiners look for
> **Notes wording** — “If the entire process of sampling observations and constructing the confidence interval were repeated many times under the same conditions, approximately 95% of the resulting intervals would contain the true population mean.” (§3.7.3)

It is **not** "a 95% probability that the true mean is in this interval": once computed, the interval either contains the fixed parameter or it does not. (A Bayesian **credible** interval does carry that probability statement, given the data and the prior.)
:::

### 3.7.4 What makes an interval wider or narrower

| factor | effect on width | why |
|---|---|---|
| higher confidence level | wider | larger critical $t$-value multiplies the SE |
| more variability ($s$) | wider | $\text{SE}=s/\sqrt n$ grows |
| smaller $n$ | wider | $\text{SE}\propto1/\sqrt n$ |
| dependence / clustering | true width larger than the naive formula | correlated observations carry less independent information; 10,000 correlated rows ≠ 10,000 independent ones |

> **Notes wording** — “A narrow confidence interval indicates relatively high precision under the assumptions of the procedure. It does not, by itself, establish that the estimate is accurate.” (§3.7.4) “Thus, precision does not imply validity.” (§3.7.4)

### 3.7.5 Bootstrap confidence intervals

For $b=1,\dots,B$: draw a sample of size $n$ **with replacement** from the data, compute the statistic $\hat\theta^{*(b)}$; the collection approximates the sampling distribution. **Percentile interval:** $[Q_{\alpha/2}(\hat\theta^*),\ Q_{1-\alpha/2}(\hat\theta^*)]$, i.e. the 2.5th and 97.5th percentiles for 95%.

- Useful when the sampling distribution is hard to derive (medians, quantiles, correlations, regression coefficients, prediction measures).
- **Respect the unit of sampling:** resample patients (with all their images), households, schools, subjects, pairs, or blocks of time — not individual correlated rows.

> **Notes wording** — “the bootstrap can quantify uncertainty around the information contained in the data, but it cannot manufacture information or remove systematic problems that are already present in the data-generating process.” (§3.7.5)

## 3.8 Hypothesis testing

### 3.8.1 Null and alternative hypotheses

| | meaning | examples |
|---|---|---|
| $H_0:\theta=\theta_0$ | the **reference** condition being tested ("no effect", "no difference") | $\mu_A=\mu_B$; $p_A=p_B$; $\rho=0$ |
| $H_1:\theta\neq\theta_0$ (two-sided) | a departure in either direction | |
| $H_1:\theta>\theta_0$ (one-sided) | a departure in a specified direction, when the scientific question is directional | |

Hypotheses should be specified **before** examining results, together with the outcome, population, test and significance level.

### 3.8.2 Test statistic

$$
T=\frac{\text{estimate}-\text{null value}}{\text{standard error}},\qquad\text{one-sample }t:\ T=\frac{\bar x-\mu_0}{s/\sqrt n}
$$

> **Notes wording** — “A test statistic is a numerical quantity calculated from the observed data that measures how far the data are from what would be expected under the null hypothesis.” (§3.8.2)

### 3.8.3–3.8.4 The $p$-value

> **Notes wording** — “A 𝑝-value is the probability, calculated under the null hypothesis and the specified statistical model, of obtaining a test statistic at least as incompatible with the null hypothesis as the value actually observed.” (§3.8.3) “Importantly, a 𝑝-value is not the probability that the null hypothesis is true.” (§3.8.3)

Two-sided: $p=P_{H_0}(|T|\ge|T_{\text{observed}}|)$. **Decision:** if $p\le\alpha$, reject $H_0$; if $p>\alpha$, fail to reject $H_0$.

| a $p$-value of 0.03 does **not** mean… | a small $p$ can come from… |
|---|---|
| a 3% probability that $H_0$ is true | a genuinely large, meaningful effect |
| a 97% probability that $H_1$ is true | a tiny effect detected with a huge sample |
| a 3% probability the result occurred by chance | violated model assumptions |
| the result is important | biased sampling or measurement |
| a 97% chance of replication | unmodelled dependence |
| the model is correctly specified | selective reporting / analysis choices |
| the association is causal | many tests without adjustment |

### 3.8.5 Type I and Type II errors, and power

:::figs
m3-p156|Table 42 — the four outcomes of a test
m3-p158|Table 43 — Type I and II errors in medical diagnosis
:::

$$
\alpha=P(\text{reject }H_0\mid H_0\text{ true})\qquad \beta=P(\text{do not reject }H_0\mid H_1\text{ true})\qquad \text{Power}=1-\beta
$$

> **Notes wording** — “A Type I error occurs when the null hypothesis is rejected even though it is true.” “A Type II error occurs when the null hypothesis is not rejected even though the relevant alternative is true.” “Power is the probability that a specified effect will be detected by the statistical test under the assumed conditions.” (§3.8.5)

**Power rises with:** larger effect size, larger sample, less variability, larger $\alpha$, more efficient design, better measurement quality.

> **Notes wording** — “Failure to reject 𝐻0 does not demonstrate that 𝐻0 is true.” (§3.8.5)

Example 128: $H_0:\mu=100$, $p=0.18>0.05$ → **"there is insufficient evidence to reject $H_0$ at the 5% significance level"** — not "we proved $\mu=100$".

## 3.9 Effect size and practical significance

> **Notes wording** — “An effect size quantifies the magnitude of a difference, relationship, or association observed in the data.” (§3.9.1)

| measure | formula | notes example |
|---|---|---|
| mean difference | $\Delta=\bar x_1-\bar x_2$ | $8-10=-2$ days |
| standardized mean difference | $d=\dfrac{\bar x_1-\bar x_2}{s_{\text{pooled}}}$, $s_{\text{pooled}}=\sqrt{\dfrac{(n_1-1)s_1^2+(n_2-1)s_2^2}{n_1+n_2-2}}$ | $n_1=20,s_1=4,n_2=30,s_2=5\Rightarrow s_{\text{pooled}}\approx4.63$ |
| risk difference | $P(Y=1\mid T=1)-P(Y=1\mid T=0)$ | $0.08-0.12=-0.04$ |
| risk ratio | $\dfrac{P(Y=1\mid T=1)}{P(Y=1\mid T=0)}$ | $0.08/0.12\approx0.67$ |
| odds ratio | $\dfrac{p_1/(1-p_1)}{p_0/(1-p_0)}$ | common in logistic regression and case-control studies |
| correlation | $r=\dfrac{\text{Cov}(X,Y)}{s_Xs_Y}$ | $r=0.35$ |

**Statistical significance** asks whether the data are inconsistent with the null model; **practical significance** asks whether the effect is large enough to matter. A 0.2-second engagement gain can give $p<10^{-8}$ with millions of users and still not matter. Judge practical significance by domain thresholds, cost, benefit, risks, feasibility, affected population, alternatives, and the uncertainty in the effect.

> **Notes wording** — “A statistically detectable effect can be too small to matter in practice, while an important effect can remain statistically uncertain when the available data are limited.” (§3.9.3)

## 3.10 Common analytical mistakes

### 3.10.1 $p$-hacking

> **Notes wording** — “𝑝-hacking refers to exploiting undisclosed analytical flexibility until a desirable or statistically significant result is obtained.” (§3.10.1)

**Examples:** stopping data collection once $p<0.05$; trying several outcome definitions; excluding observations after seeing results; testing many subgroups; picking covariates by significance; repeated transformations; reporting only favourable analyses; switching to a one-sided test afterwards; presenting an exploratory hypothesis as pre-specified.
**Prevention:** preregistration; separate exploratory from confirmatory; report all outcomes and exclusions; disclose post-hoc decisions; holdout data; sensitivity analyses; report null findings; replication; effect sizes and CIs with $p$-values.

### 3.10.2 Multiple comparisons

With $m$ independent true nulls at $\alpha=0.05$: $P(\text{at least one false positive})=1-(1-\alpha)^m$; for $m=20$, $\approx0.642$.

**Bonferroni** (controls the family-wise error rate): test each hypothesis at $\alpha_{\text{individual}}=\alpha/m$. Simple and valid without independence, but **conservative** — fewer false positives, lower power, more false negatives.

:::warn Slip in the notes (Example 129)
With 20 tests, $\alpha_{\text{individual}}=0.05/20=0.0025$. The notes then write "after the Bonferroni correction $0.01>0.05$"; it should read $0.01>0.0025$, so $p=0.01$ is **not** significant after correction.
:::

**False discovery rate (Benjamini–Hochberg)** — the expected proportion of false discoveries among the rejected hypotheses:

1. Sort: $p_{(1)}\le p_{(2)}\le\dots\le p_{(m)}$.
2. Find the **largest** $k$ with $p_{(k)}\le\dfrac{k}{m}q$.
3. Reject the hypotheses for $p_{(1)},\dots,p_{(k)}$.

:::figs
m3-p170|Table 44 — the notes' Benjamini–Hochberg example ($m=10$, $q=0.05$): reject the first four
:::

**Multiplicity in AI** (Example 131): 120 feature sets × 15 architectures × 40 hyperparameter settings × 10 thresholds × 8 preprocessing strategies × 6 seeds × 12 subgroups. Model 347's validation AUROC of 0.91 was **selected** from thousands of chances; the untouched test set gives 0.84. ==The relevant unit of analysis is not merely the final model. It is the entire search process that produced the final model.==

### 3.10.3 Correlation mistaken for causation

$P(Y\mid X)\neq P(Y\mid\text{do}(X))$. Mechanisms that create association without causation: **confounding** ($Z\to X$, $Z\to Y$), **reverse causation** ($Y\to X$), **selection bias**, **common temporal trend**, **measurement artifact**, **feedback**.

> **Notes wording** — “Therefore, causal conclusions require an appropriate experimental design or explicit causal assumptions supported by domain knowledge and evidence.” (§3.10.3)

### 3.10.4 Other recurring mistakes

Treating missing values as zeros · reporting only averages · examining only correlations · ignoring units · removing every outlier · **using the test set for EDA** · an inappropriate baseline · equating prediction with explanation.

:::figs
m3-p178|Figure 63 — recommended integrated workflow for EDA and predictive modelling
:::

## 3.11 Cohen's κ and Fleiss' κ

Worked step by step on [Quiz 2 numericals](quiz2-numericals.html#8-cohen-39-s-two-raters) and [Final numericals](final-numericals.html#5-cohen-39-s-kappa-formula-given). Formulas are **given** in the exam; you must know how to use them.

$$
\text{Cohen: }\kappa=\frac{P_o-P_e}{1-P_e},\quad P_e=\sum_iP_{Ai}P_{Bi}\qquad\text{Fleiss: }\kappa=\frac{\bar P-\bar P_e}{1-\bar P_e},\quad P_i=\frac{1}{n(n-1)}\Big(\sum_jn_{ij}^2-n\Big),\quad\bar P_e=\sum_jp_j^2
$$

Notes' examples: two teachers, $P_o=0.84$, $P_e=0.564$, $\kappa\approx0.633$ (substantial); three experts, $\bar P=0.60$, $\bar P_e=0.5022$, $\kappa\approx0.196$ (slight). Landis–Koch: ≤0 poor · 0.01–0.20 slight · 0.21–0.40 fair · 0.41–0.60 moderate · 0.61–0.80 substantial · 0.81–1.00 almost perfect.

## 3.12 Three case studies

### 3.12.1 Anscombe's quartet and the Datasaurus Dozen

Four datasets share means, variances, $r\approx0.816$ and the line $\hat y=3+0.5x$, yet show: **I** a linear relationship; **II** a curve; **III** an influential vertical outlier; **IV** a single high-leverage point that decides the whole line. A statistic is a many-to-one mapping $S:\mathcal D\to\mathbb R^k$, so very different datasets can share a summary. The Datasaurus Dozen does the same with circles, stars and a dinosaur.

> **Notes wording** — “Summary statistics describe selected properties; plots reveal structure.” (§3.12.1)

### 3.12.2 UC Berkeley admissions and Simpson's paradox

1973: about 44% of men and 35% of women admitted overall. By department, the gap largely vanished or reversed, because women applied more often to **more selective departments**. The aggregate rate is a weighted average, $P(Y=1\mid G)=\sum_dP(Y=1\mid G,D=d)\,P(D=d\mid G)$, so it differs when $P(D=d\mid G=M)\neq P(D=d\mid G=F)$.

> **Notes wording** — “Simpson’s paradox occurs when a relationship observed in aggregated data changes direction or substantially changes after conditioning on another variable.” (§3.12.2) “Aggregation can conceal, exaggerate, or reverse subgroup relationships.” (§3.12.2)

Whether to condition on department depends on the causal question (treated differently **within** departments, or did the **whole system** produce unequal opportunity?), and department may be a confounder, mediator or selection variable.

### 3.12.3 Many analysts, one dataset

29 teams (61 analysts), same data, same question (do referees give more red cards to darker-skinned players?): odds ratios from about **0.89 to 2.93**; 20 teams significant, 9 not. Choices about exclusions, aggregation, covariates, model family and repeated observations changed the estimand. Total uncertainty $=$ sampling uncertainty $+$ **specification uncertainty**; a single model's CI shows only the first. Remedies: pre-analysis plan, data dictionary, sensitivity / **multiverse** (specification-curve) analysis, effect sizes with CIs, labelling exploratory work, replication.

> **Notes wording** — “The central lesson is: Data do not determine one inevitable analysis; analytical choices are part of the evidence.” (§3.12.3)
