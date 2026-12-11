# M3 · All notes worked examples (Ex. 65–131) as questions

Every numbered example in the Module 3 notes, turned into an exam-style **question** with a **solution** built from the notes' own points, in order. Infographic examples show the notes' figure. Calculations are worked in full on [Final numericals](final-numericals.html) and [Quiz 3 numericals](quiz3-numericals.html).

<div class="pdf-links">
<a href="final-guide.html">Final exam guide</a>
<a href="m3a-notes.html">Notes A</a>
<a href="m3b-notes.html">Notes B</a>
<a href="m3c-notes.html">Notes C</a>
<a href="pdfs/notes/Module-3-Notes.pdf">Module 3 notes (PDF)</a>
</div>

<div class="hl-legend">
<span><mark class="hl">Yellow</mark> the one line to remember</span>
<span><span class="key">Blue</span> keywords a rubric looks for</span>
<span><mark class="trap">Coral</mark> a common trap</span>
</div>

## 3.1 EDA, exploration vs confirmation, units of analysis

:::question Ex. 65 — Students sleeping 7–8 hours score higher than those sleeping under 5. Can the researcher conclude that sleep causes higher scores? What should happen next?
:::solution Solution
- No. EDA has produced a **hypothesis**, not a causal finding: the pattern could be **chance**, a **selection effect**, or due to other characteristics — longer sleepers may have less stress, better study habits or steadier schedules.
- Next: a separate **confirmatory analysis**, e.g. a regression of score on sleep **controlling for study time and stress**.
- ==EDA discovers patterns and formulates hypotheses; formal inference evaluates them.== Keeping the stages separate stops an interesting pattern from being treated as established evidence.
:::
:::

:::question Ex. 66 — A researcher explores 500 students' data, finds sleep related to scores, chooses controls and a model that make the relationship strongest, and reports it as significant using the same data. What is the problem?
:::solution Solution
- The **same data** were used to **discover** the relationship and to **provide evidence** for it. With many variables examined (sleep, exercise, screen time, breakfast, caffeine, study time), a noteworthy relationship can appear **by chance**; the usual test ignores that many relationships were explored first.
- The exploration was still useful — it found a hypothesis — but the hypothesis should be identified as exploratory and **tested on new data, a held-out sample, or a preregistered analysis**.
:::
:::

:::question Ex. 67 — For hospital readmission, customer churn and crop yield, identify the unit of observation, prediction, sampling and evaluation. Why does the distinction matter?
:::solution Solution
| application | observation | prediction | sampling | evaluation |
|---|---|---|---|---|
| readmission | a hospital admission (a patient may contribute several) | the admission | hospital or department, if selected first | the admission |
| churn | a customer-month | the customer | region or account group | the customer |
| crop yield | a field plot in one season | a field | a farm, if farms are sampled first | the field |

Repeated observations from the same patient, customer or farm are **related**: treating them as independent **underestimates uncertainty**, and letting the same entity appear in training and test leaks information.
:::
:::

## 3.2 Relationships, missingness, bias and subgroups

:::question Ex. 68 — Across 1,000 adults, exercise and blood pressure show a strong negative relationship. Stratified by age it is weak (young), moderate (middle-aged), strong (older). Interpret.
:::solution Solution
- Age influences the relationship. The strong aggregate association partly reflects **differences between age groups** (older adults exercise less and have higher blood pressure), not a uniform relationship within every group.
- ==An aggregate relationship does not necessarily describe the relationship within individual subgroups==; stratification shows whether it is consistent, weaker, stronger, or reversed.
:::
:::

:::question Ex. 69 — EDA of 2,000 adults shows people who exercise more have lower blood pressure. What can EDA establish, and what explanations remain?
:::solution Solution
EDA shows the **direction, strength and form** of the association, not **why** it exists. Explanations: exercise lowers BP; **reverse causation** (high BP → less exercise); **confounding** (diet, stress, healthcare access); **selection effects** (those who choose to exercise differ). A stronger causal claim needs a **randomised intervention** or a causal model with stated assumptions.
:::
:::

:::question Ex. 70 — A 10,000-patient dataset has missing values. How should missingness be examined at the variable, record, pattern and subgroup levels? Give the notes' findings.
:::solution Solution
- **Variable:** % missing per variable — BP 5%, heart rate 6%, **income 25%**, employment 18%, lab 3%.
- **Record:** missing count per patient (0, 1, 4, 7) — dropping incomplete records can lose much information.
- **Pattern:** BP and heart rate missing **together** (same monitoring device failed); income and employment missing together (sensitive questions) → missingness has identifiable causes, not random.
- **Subgroup:** labs missing for 2% low-risk, 4% moderate, **15% high-risk** → available labs under-represent high-risk patients: unequal effective sample sizes, less reliable imputation, weaker models where they matter most.
:::
:::

:::question Ex. 71 — Income is missing for 55% of Medicare, 10% of Medicaid and 25% of privately insured patients. Explain why, and the consequences of dropping incomplete rows.
:::solution Solution
- **Why:** Medicare (elderly, retired) find income irrelevant or have complex sources; Medicaid patients **must document** income to qualify; private patients — collected inconsistently.
- **Consequences:** complete cases leave 4,500 / 9,000 / 7,500 of 10,000 — **unequal effective sample sizes**, so Medicaid dominates what the model learns about income; imputation least accurate for Medicare; observed Medicare incomes may be unrepresentative; predictions least reliable for Medicare, hidden in one overall metric.
- **Remedies:** report missingness by subgroup, **missingness indicators**, evaluate per subgroup, consider not using income where mostly missing.
:::
:::

:::question Ex. 72 — For each study, identify the bias and its consequence: (a) online healthcare survey; (b) students at an optional study-skills workshop; (c) satisfaction survey of recent purchasers; (d) activity study recruiting at gyms.
:::solution Solution
All are **sampling bias** — the sample differs systematically from the target population:
- (a) people without internet under-represented → satisfaction estimate unrepresentative;
- (b) more motivated students → study time **overestimated**;
- (c) dissatisfied customers who stopped buying excluded → satisfaction **overestimated**;
- (d) gym members more active → activity **overestimated**.
:::
:::

:::question Ex. 73 — Identify the bias: Hospital B's BP device reads high; one school uses an easier test; a sensor reads 2 °C high; one group's income from tax records, the other self-reported; a new weighing scale with an offset.
:::solution Solution
**Measurement bias** — a variable measured differently across groups, locations, devices or time. Each creates **apparent differences** (higher BP, worse maths, warmer location, income gap, weight change) that partly reflect the **measurement procedure**, not the underlying phenomenon.
:::
:::

:::question Ex. 74 — Explain the bias in: university "dropout" records; physician diagnoses; past loan defaults as creditworthiness; manager ratings as productivity.
:::solution Solution
**Label bias** — the recorded label is an imperfect **proxy** for the construct: transfers recorded as dropouts; diagnosis depends on experience, tests and resources; people never given credit never "default", and a temporary shock can cause default; ratings reflect managerial judgement and visibility. A model learns the **recorded label**, not the construct.
:::
:::

:::question Ex. 75 — Identify the bias: studying firms that survived 10 years; returns of currently existing funds; graduates' grades; employees with 5+ years' tenure; completers of a 5-year treatment.
:::solution Solution
**Survivorship bias** — only units that "survived" a process remain. Failed firms, closed funds, dropouts, leavers and patients who died or discontinued are missing, so success, returns, grades, satisfaction or treatment benefit look **better than they are**.
:::
:::

:::question Ex. 76 — Identify the bias: smoking and heart disease using hospital patients only; school grades vs university performance at a selective university; health vs income among the employed; satisfaction vs repeat purchase among recent buyers.
:::solution Solution
**Selection bias** — inclusion depends on variables related to the outcome, which **creates or distorts associations**: hospitalisation depends on health and smoking; admission depends on grades (range restricted, relationship weakened); employment depends on health; purchasing depends on satisfaction.
:::
:::

:::question Ex. 77 — A model is trained on 20 years of hiring, past admissions, past treatment decisions, or decades of lending records. What bias can arise even if the records are accurate?
:::solution Solution
**Historical bias** — the data faithfully record an **unequal past**: fewer opportunities for some groups, unequal access to schools, healthcare or credit. ==Accurate historical data can reproduce historical inequalities==; past decisions should not automatically be treated as desirable targets.
:::
:::

:::question Ex. 78 — How should subgroups be chosen for (a) a blood-pressure treatment, (b) study time vs performance, (c) a readmission model? What should be avoided?
:::solution Solution
Choose **a small number of predefined, meaningful** subgroups with adequate sample sizes: (a) age groups (plausibly affect response); (b) undergraduate vs postgraduate; (c) age, clinical category, department if operationally important. **Avoid** testing dozens of arbitrary subgroups (birth month, shoe size, device type) or hundreds of tiny ones and reporting only striking results — differences may be random variation.
:::
:::

## 3.3 Visualization (infographic examples)

:::question Ex. 79 — What does a histogram reveal, and how can binning mislead? How should groups be compared?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p059.jpg" class="zoom"><img src="assets/fig/m3-p059.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.59</figcaption></figure>

Reveals **shape, skewness, multimodality, gaps, extremes and concentration**. Too few bins hide structure; too many exaggerate noise. For groups: **common bins and scales**, proportions when sizes differ, faceted displays when overlap is unclear.
:::
:::

:::question Ex. 80 — What does a boxplot summarise, what is it good for, and what can it hide?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p061.jpg" class="zoom"><img src="assets/fig/m3-p061.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.61</figcaption></figure>

Median, Q1, Q3, IQR, whiskers and points beyond the fences. Good for **comparing groups** on centre, spread, asymmetry and extremes. Hides **multimodality, gaps, clusters, small-sample behaviour** and detailed shape — supplement with the individual points, density or **violin** plots.
:::
:::

:::question Ex. 81 — What can a scatterplot reveal, and how do you handle dense data?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p063.jpg" class="zoom"><img src="assets/fig/m3-p063.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.63</figcaption></figure>

Direction, strength and **form**; clusters, outliers, influential points, **changing variance** (a funnel = heteroscedasticity), subgroup structure. Dense data: **transparency, jittering, hexagonal binning, density contours, subsampling, aggregation**. Extra variables via colour, shape, size or facets — used selectively.
:::
:::

:::question Ex. 82 — What is a correlation heatmap useful for, and when is it misleading?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p065.jpg" class="zoom"><img src="assets/fig/m3-p065.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.65</figcaption></figure>

Screens for highly related features, groups of similar variables, multicollinearity, redundancy, unexpected associations. Misleading with **nonlinear** relationships, **outliers**, missing data changing effective $n$, **temporal dependence**, exaggerated colour scales. A screening device; correlation is not causation.
:::
:::

:::question Ex. 83 — (a) Age and blood pressure are U-shaped. (b) 100 salaries of \$30k–\$100k plus one \$5 million executive. What does a heatmap show in each case, and what should be done?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p071.jpg" class="zoom"><img src="assets/fig/m3-p071.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.71</figcaption></figure>

- (a) Pearson $r$ may be **near zero** although the relationship is strong and **nonlinear**. ==A weak correlation does not mean unrelated.== Use scatterplots; Spearman for monotonic nonlinear relationships.
- (b) One extreme value can **create a strong correlation**. Check scatterplots and outlier diagnostics; use robust measures (Spearman, biweight midcorrelation).
:::
:::

:::question Ex. 84 — What is a pair plot, what does it reveal, and why does it stop being useful with many variables?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p072.jpg" class="zoom"><img src="assets/fig/m3-p072.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.72</figcaption></figure>

Univariate distributions on the **diagonal**, pairwise scatterplots off it, optional colour by group. Reveals linear and nonlinear associations, **clusters, class separation**, marginal differences. Panels grow like $p^2$, so use it for a few variables chosen from a **hypothesis or domain knowledge**.
:::
:::

:::question Ex. 85 — What can a time-series plot reveal, and what are the cautions?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p074.jpg" class="zoom"><img src="assets/fig/m3-p074.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.74</figcaption></figure>

**Trends, seasonality, cycles, abrupt changes, regime shifts, missing periods, anomalies, changing variability, measurement drift.** Smoothing shows broad patterns but **excessive smoothing hides short events**. Connect only meaningfully ordered points; features must use information available **at or before** the prediction time.
:::
:::

:::question Ex. 86 — How should categorical data be summarised and ordered?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p075.jpg" class="zoom"><img src="assets/fig/m3-p075.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.75</figcaption></figure>

Count plots, proportion plots, grouped or stacked bars, mosaic plots, contingency tables. **Counts** show absolute frequency; **proportions** are better for groups of unequal size. Keep **ordinal** categories in order; arrange nominal ones alphabetically, by frequency, outcome rate or importance.
:::
:::

:::question Ex. 87 — List the principles of responsible visualization shown in the air-quality example.
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p077.jpg" class="zoom"><img src="assets/fig/m3-p077.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.77</figcaption></figure>

Appropriate **chart selection**, clear **labelling**, **honest scales** (no truncated axes or 3-D distortion), **uncertainty** display, **disclosure of missing data** and analytical choices, consistent comparisons, accessible design, and complementary summaries.
:::
:::

## 3.4 Descriptive statistics (infographic and numerical examples)

:::question Ex. 88 — Why can mean and median household income differ greatly, and what should be reported?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p080.jpg" class="zoom"><img src="assets/fig/m3-p080.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.80</figcaption></figure>

In a **right-skewed** distribution a few very high incomes pull the **mean** up; the **median** stays near the typical household. A large gap signals skewness, extremes, heterogeneous subpopulations or data-quality issues. ==Report both.==
:::
:::

:::question Ex. 89 — In a tech company with a few very high earners, which measures of spread are distorted and which are robust?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p082.jpg" class="zoom"><img src="assets/fig/m3-p082.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.82</figcaption></figure>

The **mean, variance and SD** are inflated by the few high earners; the **median, IQR and MAD** are robust. Department boxplots show different variability and extremes. Report traditional and robust measures together.
:::
:::

:::question Ex. 90 — For emergency-department waiting times, which quantiles answer which operational questions?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p084.jpg" class="zoom"><img src="assets/fig/m3-p084.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.84</figcaption></figure>

**Median** = typical patient experience; **90th/95th percentiles** = upper-tail delays (targets, service-level monitoring, anomaly screening); group-specific quantiles compare triage categories fairly; IQR and boxplots give robust spread.
:::
:::

:::question Ex. 91 — Latencies 120, 135, 142, 150, 165 ms; the SLA requires the 80th percentile ≤ 155 ms. Does it pass?
:::solution Solution
Type 7: position $1+4(0.8)=4.2$ → $150+0.2(15)=153$ ms → **passes**. Type 6: position $6(0.8)=4.8$ → $150+0.8(15)=162$ ms → **fails**. Same data, opposite verdicts: flag quantiles on small samples ($n<30$), **document the method**, and define the interpolation in the contract. [Worked in full](quiz3-numericals.html#3-quantiles-the-method-matters-notes-q42-example-91).
:::
:::

:::question Ex. 92 — Why are healthcare costs right-skewed, and how should skewness statistics be read?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p087.jpg" class="zoom"><img src="assets/fig/m3-p087.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.87</figcaption></figure>

Most patients incur modest costs; a few complex cases are very expensive → **long right tail**, mean above median. ==Skewness statistics are sensitive to extreme observations==, so read them with histograms, density plots and boxplots.
:::
:::

:::question Ex. 93 — House prices are strongly right-skewed. What does $\log(1+x)$ do, and when should it be used?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p088.jpg" class="zoom"><img src="assets/fig/m3-p088.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.88</figcaption></figure>

Compresses large values, reduces skewness, makes broad structure easier to summarise and model — but only when the **transformed scale remains meaningful** for the task, not just to make the plot look symmetric.
:::
:::

:::question Ex. 94 — In a multi-asset portfolio, what does the covariance matrix contain, and why compare with correlation?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p089.jpg" class="zoom"><img src="assets/fig/m3-p089.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.89</figcaption></figure>

Off-diagonal: pairwise **covariances**; diagonal: each asset's **variance** — the basis of portfolio variance and diversification. Covariance depends on **units and scale**, so its size is not comparable across pairs; **correlation** is used to compare strength.
:::
:::

:::question Ex. 95 — Using lifestyle factors and blood pressure, list the limitations of correlation and when to prefer Spearman.
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p092.jpg" class="zoom"><img src="assets/fig/m3-p092.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.92</figcaption></figure>

Sensitive to **outliers, restricted ranges, nonlinearity, subgroup mixtures, temporal trends, selection effects**; measures association, not causation. **Spearman** for monotonic but nonlinear, or ordinal, relationships.
:::
:::

## 3.5 Feature engineering

:::question Ex. 96 — Should you transform: skewed household income; hospital length of stay with zeros; website visits vs sales; age and mortality; a fraud model trained on log(amount) but served raw amounts; a transform that lifts accuracy 82% → 84% but cannot be explained?
:::solution Solution
Income → log (less skew, but explain the scale); length of stay → $\log(1+x)$ (handles zeros, helps constant-variance models; report in days); visits & sales → log–log (closer to linear; coefficients as % changes); age → squared terms, splines or bands for a nonlinear effect; fraud model → **train–serving inconsistency** — production must apply the same transform; 82→84% unexplained → not worth the loss of interpretability and reproducibility.
:::
:::

:::question Ex. 97 — Compare equal-width, equal-frequency, domain-defined and supervised binning using AQI and respiratory risk. What are the risks of binning?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p101.jpg" class="zoom"><img src="assets/fig/m3-p101.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.101</figcaption></figure>

Binning can reveal **threshold behaviour** and simplify communication (AQI risk bands). Risks: **discards information, artificial discontinuities, instability near cut points, hidden within-bin variation, target leakage** if outcome-informed bins use evaluation data. Prefer **domain-defined** thresholds; fit data-driven bins on training only.
:::
:::

:::question Ex. 98 — What can go wrong when systolic blood pressure is converted into categories?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p102.jpg" class="zoom"><img src="assets/fig/m3-p102.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.102</figcaption></figure>

Lost information, artificial jumps at cut points, unstable predictions near them, hidden clinically important variation, and **target leakage** if cut points are chosen using evaluation outcomes. Use domain thresholds; learn supervised bins within training and validate independently.
:::
:::

:::question Ex. 99 — One-hot encode device_type ∈ {Android, iOS, Web}. When does one-hot encoding fail?
:::solution Solution
Android $=[1,0,0]$, iOS $=[0,1,0]$, Web $=[0,0,1]$. Simple, safe, widely used, but **not scalable**: ZIP code (1,972 in Pakistan, 40,000 in the USA) gives huge **sparse** vectors — memory blow-up and **overfitting**.
:::
:::

:::question Ex. 100 — Gender ∈ {Male, Female, Other} in a linear model with an intercept. Why drop a column, and how are the coefficients interpreted?
:::solution Solution
Male + Female + Other $=1$ for everyone, duplicating the intercept → coefficients not identifiable. Drop **Other** (the baseline): $y=\beta_0+\beta_1\text{Male}+\beta_2\text{Female}$. Other → $\beta_0$; Male → $\beta_0+\beta_1$; Female → $\beta_0+\beta_2$. $\beta_1$, $\beta_2$ = differences from **Other**.
:::
:::

:::question Ex. 101 — Cities {LHR ×4, KHI ×3, ISL ×2, PEW ×1}. Frequency-encode them. How does this compare with one-hot, and what can go wrong?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p105.jpg" class="zoom"><img src="assets/fig/m3-p105.jpg" alt="Module 3 notes table" loading="lazy"></a><figcaption>Module 3 notes · PDF p.105</figcaption></figure>

LHR 0.4, KHI 0.3, ISL 0.2, PEW 0.1 — **one number** per category instead of a column each (100,000 cities → 1 column, not 100,000). Problem: two cities with the **same frequency** (e.g. both 0.1) get the same value even if they relate very differently to the outcome.
:::
:::

:::question Ex. 102 — Target-encode occupation for loan default (Teacher 0, 0, 1; Driver 1, 1, 0; Engineer G defaulted, alone). What goes wrong, and how is it fixed?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p106.jpg" class="zoom"><img src="assets/fig/m3-p106.jpg" alt="Module 3 notes table" loading="lazy"></a><figcaption>Module 3 notes · PDF p.106</figcaption></figure>

Teacher $1/3=0.33$; Driver $2/3=0.67$; Engineer $1/1=1.00$. Each customer's **own outcome** enters its own feature — for the lone Engineer the feature **is** the label (**target leakage**): great training scores, misleading. Fixes: use **other** observations; if none, the **global** rate $3/6=0.5$; or **smoothing** $\text{TE}=\frac{n_c\bar y_c+\lambda\bar y}{n_c+\lambda}$. (The notes print 0.455 for the smoothed value; with $\lambda=10$ it is $6/11=0.545$.)
:::
:::

:::question Ex. 103 — With two folds, compute out-of-fold target encodings for occupations. Why is this better?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p109.jpg" class="zoom"><img src="assets/fig/m3-p109.jpg" alt="Module 3 notes table" loading="lazy"></a><figcaption>Module 3 notes · PDF p.109</figcaption></figure>

Encode **Fold 1 using only Fold 2** (and vice versa): e.g. Teacher $0/1=0$, Driver $1/1=1.00$, Engineer $(1+0)/2=0.5$ from Fold 2. A row's own outcome never enters its feature → no target leakage. Categories absent from the other fold get the global (or smoothed) training mean.
:::
:::

:::question Ex. 104 — Employers include "Small Company X" (2 customers) and "Small Company Y" (1 customer, defaulted). How should rare and unseen categories be handled?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p111.jpg" class="zoom"><img src="assets/fig/m3-p111.jpg" alt="Module 3 notes table" loading="lazy"></a><figcaption>Module 3 notes · PDF p.111</figcaption></figure>

Rare levels give unreliable estimates (Y's "100% default" rests on one person). Options: **combine rare levels into "Other"** (minimum frequency, e.g. 5); **hashing** into a fixed number of buckets (millions of employers, new ones expected); **hierarchical grouping** (company → industry → sector); **unseen categories** at deployment → "unknown"/global training mean.
:::
:::

:::question Ex. 105 — Expenditure is predicted with income, household size and their interaction. What does the interaction term do?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p115.jpg" class="zoom"><img src="assets/fig/m3-p115.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.115</figcaption></figure>

The effect of income becomes $\beta_1+\beta_3\times\text{size}$ — it **changes with household size**, so equal incomes can give different predicted expenditures. With a nonzero interaction coefficient the model is no longer purely additive.
:::
:::

:::question Ex. 106–107 — What do polynomial features add for spending and house prices, and what are their risks?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p116.jpg" class="zoom"><img src="assets/fig/m3-p116.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.116</figcaption></figure>

Squared terms capture **diminishing growth** (curvature); multivariable expansions add curvature and interactions. Risks: rapid **growth in features, multicollinearity, scale sensitivity, unstable extrapolation, overfitting** at high degree. Choose the degree by validation / cross-validation, use scaling and **regularisation**.
:::
:::

:::question Ex. 108 — For credit-card fraud, which time-window features help, and what rule governs them? List calendar features.
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p118.jpg" class="zoom"><img src="assets/fig/m3-p118.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.118</figcaption></figure>

Lags, rolling means and SDs, differences, % changes, event counts, time since last event — capturing persistence, trends, variability, rapid activity, unusual changes. **Compute only from information available up to the prediction time**; choose windows by domain knowledge and validation. Calendar: hour, day of week, month, holiday, season, working-day indicator.
:::
:::

:::question Ex. 109 — Convert "Saturday, 15 August, 7 PM" into features. What is the critical requirement?
:::solution Solution
Hour = 19, Day = 5 (Monday = 0), Month = 8, Holiday = 0, Season (category), Working day = 0. **Temporal availability**: features for an event at time $t$ use only information available before $t$; a rolling statistic that includes future observations is **temporal leakage** — good in development, impossible prospectively.
:::
:::

:::question Ex. 110 — For 30-day readmission, contrast a valid and an invalid rolling feature.
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p120.jpg" class="zoom"><img src="assets/fig/m3-p120.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.120</figcaption></figure>

Valid: a **backward-looking** window ending at discharge. Invalid: a **centred** window using values after discharge → temporal leakage, optimistic development performance, not reproducible at deployment. Requires alignment to prediction time, chronological splits, time-aware validation and documented feature timestamps.
:::
:::

:::question Ex. 111 — Why encode hour of day and day of week cyclically? How do Transformers use the same idea?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p122.jpg" class="zoom"><img src="assets/fig/m3-p122.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.122</figcaption></figure>

23:00 and 00:00 are 1 hour apart but 23 apart as integers; Sunday (7) and Monday (1) are neighbours. $x_{\sin}=\sin(2\pi x/P)$, $x_{\cos}=\cos(2\pi x/P)$ with $P=24$ or $7$ places them close on a circle. Transformers add **sinusoidal positional encodings** so "The cat chased the mouse" differs from "The mouse chased the cat".
:::
:::

:::question Ex. 112 — A lending model uses ZIP code. What risk does this create?
:::solution Solution
**Proxy discrimination**: ZIP code correlates with racial or socioeconomic composition, so decisions can differ by a sensitive characteristic **indirectly** represented by the feature, even though race is not an input.
:::
:::

:::question Ex. 113 — An e-commerce model uses customer ID as a feature. What goes wrong?
:::solution Solution
**Unstable high-cardinality feature**: each ID appears only a few times, so the model learns patterns of **individual customers**, not general behaviour; for new customers it gives no useful information → poor generalisation.
:::
:::

## 3.6 Statistical foundations

:::question Ex. 114 — 10,000 patients from one urban hospital; 100,000 volunteers in an online poll; one million existing-customer loan applications. Why might each fail to generalise despite its size?
:::solution Solution
In each, the **sampling mechanism** makes the sample differ from the target population: the hospital serves older or urban patients; online volunteers differ from all voters (a smaller probability sample could do better); existing customers differ from new customers in other regions or economies. ==The problem is not the sample size.==
:::
:::

:::question Ex. 115–120 — Name the sampling method and its benefit or pitfall: (a) 500 of 10,000 students drawn by computer; (b) 250 customers from each of North, South, East, West; (c) 20 hospitals × 100 patients; (d) 100 mall shoppers, 2–5 p.m.; (e) an online transport survey anyone can answer; (f) 200 cancer cases + 200 controls.
:::solution Solution
(a) **Simple random**: equal chance, no deliberate concentration. (b) **Stratified**: every region represented; more efficient if regions relate to satisfaction. (c) **Cluster**: patients in a hospital are correlated — treating 2,000 as independent makes the SE **too small**; use cluster-robust SEs or a multilevel model. (d) **Convenience**: fine for exploration, not representative. (e) **Voluntary response**: those with very good or very bad experiences respond. (f) **Case-control**: enough cases of a rare disease, but 50% cases ≠ population prevalence — analysis must account for selection.
:::
:::

:::question Ex. 121 — Average income estimated from 10 million professional-network users: \$60,000 with a tiny SE. Is it trustworthy?
:::solution Solution
Precise but likely **biased**: users are more educated and formally employed. If the true mean is \$40,000, the huge dataset still lands precisely near \$60,000. ==Precision and representativeness are different concepts.==
:::
:::

:::question Ex. 122 — Give an example of each source of uncertainty from the notes.
:::solution Solution
Finite sampling (BP of 5,000 adults); measurement error (mis-entered house prices); missing data (150 of 1,000 patients lost to follow-up); label uncertainty (doctors disagree on pneumonia); parameter estimation (regression coefficients); model specification (logistic regression misses interactions); feature selection (20 of 500 predictors); hyperparameter selection (tuned on one validation set); distribution shift (fraud tactics change); analyst decisions (exclusions, missing data, adjustments); unknown causal structure (education and income).
:::
:::

:::question Ex. 123 — A readmission model reports a 20% higher risk with 95% CI 15%–25%. Does the CI capture all uncertainty?
:::solution Solution
No — only **sampling variability** under the model's assumptions. It does not cover **measurement, modelling and analytical** choices (diagnosis accuracy, other models, missing-data procedures) or a **changing environment** (protocols, populations next year). A narrow CI can still be wrong in future.
:::
:::

## 3.8 Hypothesis testing

:::question Ex. 124 — A diagnostic test with $H_0$: no disease. Describe the Type I and Type II errors; with $\alpha=0.05$ and $\beta=0.20$, give the power.
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p158.jpg" class="zoom"><img src="assets/fig/m3-p158.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.158</figcaption></figure>

**Type I:** a healthy patient classified as diseased (false positive); $\alpha=0.05$ = 5% chance of rejecting a true $H_0$. **Type II:** a diseased patient gets a negative result (false negative); $\beta=0.20$. **Power** $=1-\beta=0.80$.
:::
:::

:::question Ex. 125 — $H_0$: a new teaching method does not improve scores. It truly does, but the study is non-significant. Which error? With $\beta=0.25$, what is the power, and what can be concluded?
:::solution Solution
**Type II error** (failed to reject a false $H_0$). Power $=1-0.25=0.75$. The non-significant result **does not prove** the method has no effect — perhaps too few students or too much variation.
:::
:::

:::question Ex. 126 — Bottles should hold 500 mL. State $H_0$ and $H_1$ and the practical cost of each error.
:::solution Solution
$H_0$: process centred at 500 mL; $H_1$: not centred. **Type I:** stopping or investigating a process that is fine. **Type II:** defective production continues. Both errors have costs, so the choice of $\alpha$ depends on the consequences.
:::
:::

:::question Ex. 127 — How does sample size affect power for a blood-pressure drug study?
:::solution Solution
Small sample: random variation large relative to the effect, $\beta=0.40$ → power 0.60. Large sample: more precise, $\beta=0.10$ → power 0.90. ==Increasing sample size generally increases the ability to detect a specified effect.==
:::
:::

:::question Ex. 128 — $H_0:\mu=100$, $H_1:\mu\neq100$, $p=0.18$. State the conclusion.
:::solution Solution
$0.18>0.05$ → do not reject $H_0$: "**insufficient evidence to reject $H_0$ at the 5% level**". !!Not "the test proved $\mu=100$"!! — the result may reflect small $n$, high variability, noisy measurement or low power.
:::
:::

## 3.10 Multiple comparisons

:::question Ex. 129 — 20 hypotheses at overall $\alpha=0.05$; one test gives $p=0.01$. Significant with and without Bonferroni?
:::solution Solution
Without correction: $0.01<0.05$ → significant. Bonferroni: $0.05/20=0.0025$; $0.01>0.0025$ → **not significant** (the notes misprint this as "0.01 > 0.05"). Bonferroni is **conservative**: fewer Type I errors, more Type II errors.
:::
:::

:::question Ex. 130 — $p$-values $0.001,0.008,0.012,0.020,0.035,0.041,0.070,0.120,0.300,0.600$; FDR $q=0.05$. Which are rejected by Benjamini–Hochberg?
:::solution Solution

<figure class="board"><a href="assets/fig/m3-p170.jpg" class="zoom"><img src="assets/fig/m3-p170.jpg" alt="Module 3 notes figure" loading="lazy"></a><figcaption>Module 3 notes · PDF p.170</figcaption></figure>

Thresholds $\frac{k}{10}(0.05)=0.005k$: $0.001\le0.005$, $0.008\le0.010$, $0.012\le0.015$, $0.020\le0.020$ ✓; $0.035>0.025$ ✗ and beyond. Largest $k=4$ → reject the first **four** (0.001, 0.008, 0.012, 0.020).
:::
:::

:::question Ex. 131 — After trying 120 feature sets, 15 architectures, 40 hyperparameter settings, 10 thresholds, 8 preprocessing strategies, 6 seeds and 12 subgroups, a team reports validation AUROC 0.91; the untouched test set gives 0.84. Explain and give remedies.
:::solution Solution
The 0.91 was **selected** from thousands of chances, so it benefits from favourable random variation — the validation set became part of the search (**selection bias / multiplicity**). The test 0.84 is the more honest estimate. ==The relevant unit of analysis is the entire search process, not merely the final model.== Remedies: an untouched test set, (nested) cross-validation, prespecified outcomes, accounting for multiplicity, not reusing validation results as final claims, reporting the extent of the search, independent data.
:::
:::
