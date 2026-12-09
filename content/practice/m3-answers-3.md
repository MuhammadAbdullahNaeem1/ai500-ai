# M3 · Back questions Q73–100 (Final exam)

Answers to the end-of-module practice questions in the Module 3 notes (PDF pp. 208–210), sections **3.6–3.12**: sampling, bias and variance, uncertainty, confidence intervals, bootstrap, hypothesis testing, effect size, multiple comparisons and the case studies. Definitions follow the notes' own wording. Numerical parts are worked in full on [Final numericals](final-numericals.html).

<div class="pdf-links">
<a href="m3c-notes.html">M3 Notes C (3.6–3.12)</a>
<a href="m3-scenarios-2.html">Scenarios S5 · Reflections R4–R5</a>
<a href="final-numericals.html">Final numericals</a>
<a href="pdfs/notes/Module-3-Notes.pdf#page=208">Questions in the PDF (p.208)</a>
</div>

<div class="hl-legend">
<span><mark class="hl">Yellow</mark> the one line to remember</span>
<span><span class="key">Blue</span> keywords a rubric looks for</span>
<span><mark class="trap">Coral</mark> a common trap</span>
</div>

## Population, Sampling, Bias and Variance

:::question Q73. Distinguish between a population and a sample. Why must the target population be explicitly defined before making statistical claims?
:::solution Answer
> **Notes wording** — “A population is the complete collection of units, observations, or potential outcomes about which an analysis intends to make a statement.” “A sample is the subset of that population that is actually observed and analyzed.” (§3.6.1)

Inference uses the sample to learn about the population **while accounting for uncertainty**. The target population must be named first because ==a dataset can be highly representative of one population while being poorly representative of another==: records from one hospital support claims about that hospital's patients in that period, not about rural hospitals, people who never sought care, or future patients after protocols change. Generalisation depends on the relationship between the sample, the **sampling mechanism** and the intended population, @@not on sample size@@ (Example 114: 100,000 online-poll volunteers can predict worse than a small probability sample).
:::
:::

:::question Q74. Compare simple random sampling, stratified sampling, cluster sampling, systematic sampling, and convenience sampling.
:::solution Answer
| method | how | strength | weakness |
|---|---|---|---|
| **Simple random** | every eligible unit has an **equal probability** of selection | foundation for classical procedures; no deliberate concentration | needs a full list; small groups may be missed by chance |
| **Stratified** | population split into meaningful **strata**; sample within each | guarantees each group is represented; improves **efficiency** when strata relate to the outcome | strata must be defined beforehand; unequal sampling needs weights |
| **Cluster** | sample natural groups (schools, hospitals, villages), observe units inside | cheap, practical | units in a cluster are correlated: ==treating them as independent gives standard errors that are too small== |
| **Systematic** | every $k$-th unit from an ordered list after a random start | simple to run | biased if the list has a cycle matching $k$ (e.g. every 7th day is always a Monday) |
| **Convenience** | whoever is easy to reach | quick; good for exploration and generating hypotheses | !!representativeness cannot be assumed!! |

(The notes also cover **voluntary-response** sampling, where respondents self-select, and **case-control** sampling, where selection depends on outcome status. Systematic sampling is not described in the notes; the row above uses its standard definition.)
:::
:::

:::question Q75. How can sampling bias arise when the probability of inclusion in a dataset is related to the characteristic being estimated?
:::solution Answer
> **Notes wording** — “Sampling bias occurs when the mechanism determining whether a unit enters the observed dataset is systematically related to the quantity being studied.” (§3.6.4)

Let $R_i=1$ if unit $i$ is included. If $\text{Corr}(R,Y)\neq0$, the units we see differ systematically in $Y$ from those we do not, so the sample mean is a biased estimate of the population mean. Examples: online polls exclude people without internet; medical datasets contain only patients who sought care; satisfaction surveys attract the very happy and very angry; sensor datasets lose devices that failed completely. Because it is **systematic**, more data does not fix it: ==a large sample can provide a very precise estimate of the wrong population quantity.==
:::
:::

:::question Q76. Define sampling variability and explain why two independently selected samples from the same population may produce different estimates.
:::solution Answer
**Sampling variability** is the natural variation of an estimate from one sample to another: even with a well-designed method, different random samples contain different units, so their statistics differ. It is measured by the **standard error**; for the mean, $\text{SE}(\bar x)=s/\sqrt n$, which shrinks by the **square-root law** (four times the data halves the SE). Two samples of 500 students give two slightly different average study times purely by chance; this is random error, unlike bias, which pushes every sample the same way.
:::
:::

:::question Q77. Distinguish between a population parameter, sample statistic, estimator, and point estimate.
:::solution Answer
- **Parameter** ($\theta$): a fixed, usually unknown population quantity, such as the true mean income of all adults.
- **Statistic**: a number calculated from the observed sample, such as the sample mean.
- **Estimator** ($\hat\theta$): the **rule or procedure** used to estimate a parameter, such as "take the sample mean".
- **Point estimate**: the single value the estimator produces for this particular sample, such as $\bar x=72.4$.

> **Notes wording** — “A statistic describes the data that were observed; a parameter describes a population quantity that may not be directly observable.” (§3.6.1)
:::
:::

:::question Q78. Define bias and variance of an estimator. Interpret Bias$(\hat\theta)=\mathbb E[\hat\theta]-\theta$ and Var$(\hat\theta)=\mathbb E[(\hat\theta-\mathbb E[\hat\theta])^2]$.
:::solution Answer
- $\text{Bias}(\hat\theta)=\mathbb E[\hat\theta]-\theta$: the gap between the estimator's **average over repeated samples** and the true value. Zero means the estimator is right on average.
- $\text{Var}(\hat\theta)=\mathbb E[(\hat\theta-\mathbb E[\hat\theta])^2]$: how much the estimate **scatters** around its own average from sample to sample.

> **Notes wording** — “Bias describes systematic deviation from the target, whereas variance describes how much the estimator would fluctuate across repeated samples” (§3.6.6)

Bull's-eye picture (Figure 62): low bias + low variance = tight cluster on the centre; high bias + low variance = tight cluster off-centre (precise but wrong); low bias + high variance = scattered around the centre.
:::
:::

:::question Q79. Explain the MSE decomposition MSE$(\hat\theta)$ = Var$(\hat\theta)$ + Bias$(\hat\theta)^2$. Why does this matter when comparing estimators?
:::solution Answer
$\text{MSE}=\mathbb E[(\hat\theta-\theta)^2]$ is the average squared distance from the **truth**. It splits into how far the estimator's average is from the truth (bias²) plus how much it scatters (variance).

It matters because ==an estimator with low variance is not necessarily accurate==: a very large non-representative dataset gives a tiny standard error (low variance) but a large bias, so its MSE can be worse than a smaller, unbiased random sample. Choosing estimators by variance or standard error alone rewards "precisely wrong" answers; MSE accounts for both.

> **Notes wording** — “An estimator can produce highly consistent results while being consistently wrong if it has substantial bias.” (§3.6.6)
:::
:::

:::question Q80. Identify the major sources of uncertainty in AI and statistical analysis.
:::solution Answer
| source | example from the notes (Ex. 122) |
|---|---|
| finite sampling | blood pressure measured in only 5,000 adults |
| measurement error | house price or size recorded wrongly |
| missing data | 150 of 1,000 patients miss the final assessment |
| label uncertainty | doctors disagree on pneumonia images |
| parameter estimation | regression coefficients estimated, not known |
| model specification | logistic regression may miss non-linearity or interactions |
| feature selection | 20 of 500 predictors chosen using the data |
| hyperparameter selection | tuning chosen on one validation set |
| distribution shift | fraudsters change tactics in 2026 |
| analyst decisions | exclusions, missing-data handling, transformations, adjustments |
| unknown causal structure | education–income has competing explanations |

> **Notes wording** — “These sources of uncertainty do not necessarily appear in a conventional standard error.” (§3.6.7)

A confidence interval usually covers only sampling variability, conditional on one model.
:::
:::

## Confidence Intervals and Bootstrap Inference

:::question Q81. Define a confidence interval and distinguish it from a point estimate.
:::solution Answer
A **point estimate** is one value, $\hat\theta$ (e.g. $\bar x=72.4$). A $100(1-\alpha)\%$ **confidence interval** $[L(X),U(X)]$ is produced by a procedure designed so that $P_\theta(L(X)\le\theta\le U(X))=1-\alpha$ over repeated samples; it communicates **how much sampling uncertainty** surrounds the estimate (e.g. $[69.1,\ 76.3]$).

> **Notes wording** — “The point estimate communicates the central estimate, while the interval communicates how much sampling uncertainty is associated with the estimation procedure.” (§3.7.2)
:::
:::

:::question Q82. What is the correct frequentist interpretation of a 95% confidence interval? Why is it not a 95% probability that the parameter lies in the observed interval?
:::solution Answer
> **Notes wording** — “If the entire process of sampling observations and constructing the confidence interval were repeated many times under the same conditions, approximately 95% of the resulting intervals would contain the true population mean.” (§3.7.3)

The 95% describes the **procedure's long-run coverage**. In the frequentist view the parameter is **fixed**, not random; once one interval has been computed it either contains the parameter or it does not, so there is no 95% probability attached to that particular interval. !!"There is a 95% probability that the true mean is in [48, 52]" is the Bayesian credible-interval statement!!, which needs a prior and a posterior.
:::
:::

:::question Q83. Write the conventional confidence interval for a population mean when the population standard deviation is unknown. Explain the roles of the sample mean, standard deviation, sample size, and critical value.
:::solution Answer
$$
\bar x\ \pm\ t_{1-\alpha/2,\ n-1}\,\frac{s}{\sqrt n}\qquad(\text{estimate}\pm\text{critical value}\times\text{standard error})
$$

- $\bar x$: the **point estimate**, the centre of the interval.
- $s$: sample SD, measures variability; larger $s$ widens the interval.
- $n$: sample size; the SE $s/\sqrt n$ shrinks as $n$ grows.
- $t_{1-\alpha/2,\,n-1}$: the **critical value** from the $t$-distribution with $n-1$ degrees of freedom; sets the confidence level, and **multiplies the standard error**.
- Margin of error $=t_{1-\alpha/2,n-1}\,s/\sqrt n$.
:::
:::

:::question Q84. A researcher records examination scores from 100 students: sample mean 72, SD 15. Calculate an approximate 95% CI using the normal critical value 1.96.
:::solution Answer
**Step 1 — Standard error.** $\text{SE}=\dfrac{s}{\sqrt n}=\dfrac{15}{\sqrt{100}}=\dfrac{15}{10}=1.5$.

**Step 2 — Margin of error.** $1.96\times1.5=2.94$.

**Step 3 — Interval.** $72\pm2.94=[69.06,\ 74.94]$.

**Interpretation.** If this sampling-and-interval procedure were repeated many times, about 95% of the intervals would contain the true mean score. (In the final, you may be asked to leave the answer as $72\pm t^*\times1.5$ without calculating $t^*$.)
:::
:::

:::question Q85. Explain how sample size, variability, confidence level, and dependence among observations influence the width of a confidence interval.
:::solution Answer
- **Confidence level ↑ → wider:** a higher level lowers $\alpha$, raises the critical $t$, which multiplies the SE.
- **Variability ↑ → wider:** $\text{SE}=s/\sqrt n$ grows with $s$.
- **Sample size ↑ → narrower**, but only at a **square-root rate** ($\text{SE}\propto1/\sqrt n$).
- **Dependence:** correlated observations (repeated measurements, clusters, time series) carry less independent information; ==treating 10,000 correlated observations as 10,000 independent ones gives an artificially narrow interval==. Use cluster-robust, repeated-measures, survey-weighted or time-series methods.

!!A narrow interval shows precision, not validity!!: a biased sample can give a very narrow interval around the wrong value.
:::
:::

:::question Q86. Define the bootstrap and describe the procedure for a percentile bootstrap CI for a sample median.
:::solution Answer
The **bootstrap** approximates the sampling distribution of a statistic by **resampling the observed data with replacement** (Efron, 1979).

1. From the $n$ observations, draw a bootstrap sample of size $n$ **with replacement**.
2. Compute its median, $\hat\theta^{*(b)}$.
3. Repeat for $b=1,\dots,B$ (e.g. $B=2{,}000$) to get $\hat\theta^{*(1)},\dots,\hat\theta^{*(B)}$.
4. The 95% percentile interval is $[Q_{0.025}(\hat\theta^*),\ Q_{0.975}(\hat\theta^*)]$: the 2.5th and 97.5th percentiles of the bootstrap medians.

Useful because the median's sampling distribution is hard to derive by formula.
:::
:::

:::question Q87. Why should bootstrap resampling respect the original sampling or dependence structure? Use repeated measurements from individual patients.
:::solution Answer
Suppose 2,000 patients contribute 50,000 measurements. Measurements from one patient are correlated, so the real number of independent units is about 2,000, not 50,000. Resampling individual measurements breaks that dependence and treats the data as if there were 50,000 independent units, so the bootstrap **underestimates** uncertainty and the intervals are too narrow. ==Resample patients, keeping all of each selected patient's measurements together.==

> **Notes wording** — “the resampling unit should correspond to the unit at which the data were sampled or at which the relevant dependence structure exists.” (§3.7.5)

Same idea: resample households, schools, subjects or pairs; use a **block bootstrap** for time series.
:::
:::

## Hypothesis Testing, Effect Sizes and Statistical Significance

:::question Q88. Define the null and alternative hypotheses and explain their roles.
:::solution Answer
- $H_0:\theta=\theta_0$ — the **reference value or condition** being tested, usually "no effect / no difference" (e.g. $\mu_A=\mu_B$, $p_A=p_B$, $\rho=0$).
- $H_1$ — the **departure** the analysis is designed to detect: two-sided $\theta\neq\theta_0$, or one-sided $\theta>\theta_0$ when the question has a direction.

The test asks how **compatible** the data are with $H_0$; strong incompatibility leads to rejecting $H_0$ in favour of $H_1$. Both should be **specified before** looking at the results, with the outcome, population, test and $\alpha$, to avoid choosing hypotheses that flatter the data.
:::
:::

:::question Q89. What is a test statistic, and how does it connect the observed data with the null hypothesis?
:::solution Answer
> **Notes wording** — “A test statistic is a numerical quantity calculated from the observed data that measures how far the data are from what would be expected under the null hypothesis.” (§3.8.2)

Standard form: $T=\dfrac{\text{estimate}-\text{null value}}{\text{standard error}}$, e.g. $T=\dfrac{\bar x-\mu_0}{s/\sqrt n}$. The numerator is the observed departure from $H_0$; the denominator scales it by sampling variability. Comparing $T$ with its **null distribution** (what $T$ would look like if $H_0$ were true) gives the $p$-value.
:::
:::

:::question Q90. Define a p-value and explain why it is not the probability that the null hypothesis is true.
:::solution Answer
> **Notes wording** — “A 𝑝-value is the probability, calculated under the null hypothesis and the specified statistical model, of obtaining a test statistic at least as incompatible with the null hypothesis as the value actually observed.” (§3.8.3)

It is calculated **assuming $H_0$ is true**, so it is a probability about the **data** given $H_0$, not about $H_0$ given the data. ==$p=0.03$ does not mean a 3% chance that $H_0$ is true==, nor a 97% chance that $H_1$ is true, nor that the result is important or causal. It means: if $H_0$ and the model were correct, results at least this extreme would occur with probability 0.03.
:::
:::

:::question Q91. Distinguish between Type I and Type II errors. Explain the roles of significance level and statistical power.
:::solution Answer
| | $H_0$ true | $H_1$ true |
|---|---|---|
| **reject $H_0$** | **Type I error** (false positive), probability $\alpha$ | correct detection, probability $1-\beta$ = **power** |
| **do not reject $H_0$** | correct, probability $1-\alpha$ | **Type II error** (false negative), probability $\beta$ |

- **Significance level $\alpha$** is the Type I error rate you accept (commonly 0.05); lowering it means fewer false positives but more missed effects.
- **Power $=1-\beta$** is the probability of detecting a specified real effect; it rises with effect size, sample size, lower variability, larger $\alpha$, efficient design and good measurement.

!!Failing to reject $H_0$ does not prove $H_0$!! — the study may simply lack power.
:::
:::

:::question Q92. What is an effect size, and why report it alongside p-values and confidence intervals?
:::solution Answer
> **Notes wording** — “An effect size quantifies the magnitude of a difference, relationship, or association observed in the data.” (§3.9.1)

A $p$-value says only whether the data are inconsistent with $H_0$; it mixes effect size with sample size. The effect size says **how big** the effect is on an interpretable scale (4 mmHg lower blood pressure; a 2-point lower risk), and the CI shows **how precisely** that size is known. Together they let readers judge practical importance, which the $p$-value cannot.
:::
:::

:::question Q93. Compare mean differences, standardized mean differences, risk differences, risk ratios, odds ratios, and correlation coefficients as effect sizes.
:::solution Answer
| measure | formula | use | notes example |
|---|---|---|---|
| mean difference | $\bar x_1-\bar x_2$ | numerical outcome, interpretable units | $8-10=-2$ days |
| standardized mean difference | $(\bar x_1-\bar x_2)/s_{\text{pooled}}$ | unclear units; comparing across studies | difference in SD units |
| risk difference | $P(Y{=}1\mid T{=}1)-P(Y{=}1\mid T{=}0)$ | binary outcome, **absolute** change | $0.08-0.12=-0.04$ |
| risk ratio | $P(Y{=}1\mid T{=}1)/P(Y{=}1\mid T{=}0)$ | binary outcome, **relative** change | $0.08/0.12\approx0.67$ |
| odds ratio | $\dfrac{p_1/(1-p_1)}{p_0/(1-p_0)}$ | logistic regression, case-control studies | compares odds, not probabilities |
| correlation | $r=\text{Cov}(X,Y)/(s_Xs_Y)$ | strength of **linear** association, $-1$ to $1$ | $r=0.35$ |

No universal threshold makes an effect "important"; interpret on its scale, in context, with its uncertainty.
:::
:::

:::question Q94. How can a very small effect become statistically significant in a large dataset while remaining practically unimportant?
:::solution Answer
The test statistic is effect ÷ SE, and $\text{SE}\propto1/\sqrt n$. With millions of observations the SE becomes tiny, so even a minute effect gives a huge $T$ and a tiny $p$. Notes example: a platform change raises engagement by **0.2 seconds** per user; with millions of users $p<10^{-8}$. ==Statistical evidence that the effect is not exactly zero does not say the effect matters.== Whether 0.2 s is worth anything depends on revenue, costs and user experience.
:::
:::

:::question Q95. What is the difference between statistical and practical significance? Illustrate with an AI system that gives a statistically detectable but negligible improvement.
:::solution Answer
- **Statistical significance:** are the data sufficiently inconsistent with the null model to provide evidence against it?
- **Practical significance:** is the effect large enough to matter in the real-world context?

**AI example:** a new fraud model raises AUROC from 0.900 to 0.903 on 10 million transactions with $p<0.001$. The improvement is real but tiny, may not change any blocking decision, and may require much more computation, retraining and maintenance. Judge it by the domain threshold for a meaningful change, cost, benefit, risk, feasibility, affected population, simpler alternatives, and the effect's CI. !!A small $p$ is not a measure of importance.!!
:::
:::

## Common Analytical Mistakes, Reproducibility and Case Studies

:::question Q96. Define p-hacking and explain how selective reporting, repeated testing, outcome switching, and data-dependent decisions produce misleading findings.
:::solution Answer
> **Notes wording** — “𝑝-hacking refers to exploiting undisclosed analytical flexibility until a desirable or statistically significant result is obtained.” (§3.10.1)

Each test has a chance of a false positive. Testing again and again (more subgroups, more outcome definitions, dropping observations after seeing results, stopping when $p<0.05$, switching to a one-sided test) gives many chances, and reporting only the "hit" hides the misses, so the published $p$-value is far too optimistic. It need not be deliberate (Simmons, Nelson and Simonsohn). **Prevention:** preregistration, separating exploration from confirmation, reporting all outcomes and exclusions, holdout data, sensitivity analysis, replication, and effect sizes with CIs.
:::
:::

:::question Q97. Why do multiple comparisons increase false positives? Compare the objectives of Bonferroni correction and FDR control.
:::solution Answer
With $m$ independent true nulls tested at $\alpha$: $P(\text{at least one false positive})=1-(1-\alpha)^m$; $m=20$ gives $\approx0.642$.

| | Bonferroni | Benjamini–Hochberg FDR |
|---|---|---|
| controls | **family-wise error rate**: probability of **any** false positive | **false discovery rate**: expected **proportion** of false discoveries among rejections |
| rule | test each at $\alpha/m$ | sort $p$-values; largest $k$ with $p_{(k)}\le\frac kmq$; reject $p_{(1)},\dots,p_{(k)}$ |
| strength | simple, needs no independence | more **power** when many hypotheses are tested |
| weakness | **conservative**: lower power, more Type II errors | allows some false discoveries |
:::
:::

:::question Q98. Explain the central lesson of the UC Berkeley admissions case. How can Simpson's paradox arise when overall rates ignore departments?
:::solution Answer
Overall about 44% of men and 35% of women were admitted, suggesting bias. Within departments the gap largely disappeared, because women applied more often to **more selective** departments. The overall rate is a **weighted average**:
$$
P(Y=1\mid G)=\sum_dP(Y=1\mid G,D=d)\,P(D=d\mid G)
$$
so it can differ, or reverse, when men and women are **distributed differently across departments**, even if within-department rates are equal.

> **Notes wording** — “Aggregation can conceal, exaggerate, or reverse subgroup relationships.” (§3.12.2)

Whether to adjust for department depends on the **causal question**: equal treatment within a department, or equal opportunity across the whole system.
:::
:::

:::question Q99. What does "Many Analysts, One Dataset" show about analytical flexibility, model specification, and reproducibility?
:::solution Answer
29 teams (61 analysts) analysed the same data and question (red cards and skin tone) and got odds ratios from about **0.89 to 2.93**; 20 found a significant effect, 9 did not. None made a simple error: they made **different defensible choices** (exclusions, aggregation by player, covariates, model family, handling repeated observations), and each choice changed the effective estimand.

Total uncertainty = sampling uncertainty + **specification uncertainty**; one model's CI shows only the first. Safeguards: pre-analysis plans, a data dictionary, multiverse / specification-curve analysis, effect sizes with CIs, labelling exploratory work, replication.

> **Notes wording** — “The central lesson is: Data do not determine one inevitable analysis; analytical choices are part of the evidence.” (§3.12.3)
:::
:::

:::question Q100. Develop a comprehensive EDA and modelling protocol for a new AI project.
:::solution Answer
1. **Define** the target population, unit of analysis, outcome, prediction time and decision context.
2. **Partition first**: training, validation and test (by patient/customer and by time where relevant); lock the test set away.
3. **EDA on training data only**: distributions, missingness (variable, record, pattern, subgroup), anomalies (flag → verify → explain → correct or keep → document), relationships, temporal behaviour, subgroups.
4. **Specify transformations** (scaling, encoding, imputation, binning) with their fitting data (training only), parameters, interpretation and leakage risks; fit them inside the pipeline.
5. **Choose models and metrics** suited to the decision (precision/recall, calibration, subgroup metrics), compared against a meaningful baseline.
6. **Report** uncertainty (CIs, bootstrap at the right unit), effect sizes, subgroup behaviour and sensitivity analyses; account for the search process (multiplicity).
7. **Document** every analytical decision for reproducibility (versions, seeds, exclusions).
8. **Evaluate once** on the untouched test set.
9. **Communicate limitations**: what population the claims cover, what was exploratory, and what is association rather than causation.
:::
:::
