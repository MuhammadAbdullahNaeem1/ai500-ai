# M3 · Scenario S5 and Reflections R4–R5 (Final exam)

The notes' scenario and reflection questions on **hypothesis testing, multiple comparisons, effect size and analytical flexibility** (Module 3 notes, PDF pp. 213–222). The reflections have "no single correct answer"; these answers give the points a marker looks for, in the notes' terms.

<div class="pdf-links">
<a href="m3c-notes.html">M3 Notes C (3.6–3.12)</a>
<a href="m3-answers-3.html">Back questions Q73–100</a>
<a href="m3-scenarios.html">Scenarios S1–S4 · Reflections R1–R3</a>
<a href="final-numericals.html">Final numericals</a>
</div>

## S5 · E-commerce A/B testing and statistical inference

:::orig S5: E-Commerce A/B Testing and Statistical Inference
An online retailer develops a new AI recommendation system intended to increase purchases. It runs an A/B test with **40,000 randomly assigned customers**: Group A gets the existing system, Group B the new AI system.

| measure | Group A | Group B |
|---|---|---|
| number of customers | 20,000 | 20,000 |
| customers making a purchase | 2,000 | 2,400 |
| conversion rate | 10% | 12% |
| average purchase value | \$80 | \$82 |

A test comparing conversion rates gives $p<0.05$. The team also runs **30 additional tests** across segments, product categories, spending, browsing time and engagement, and **reports only the significant ones**. The new system needs much more computation, and management argues that statistical significance alone justifies replacing the old model.
:::

:::question S5(a). Formulate the null and alternative hypotheses for comparing the conversion rates of Groups A and B.
:::solution Answer
Let $p_A$ and $p_B$ be the population conversion rates under the old and new systems.

$$
H_0:\ p_A=p_B\qquad H_1:\ p_A\neq p_B\quad(\text{two-sided})
$$

**Reasoning.** $H_0$ is the reference condition, "the new system makes no difference". Two-sided is the safer default, since the new system could also be worse; if the question was fixed in advance as "does B increase conversion?", the one-sided $H_1:p_B>p_A$ is defensible, but it must be chosen **before** seeing the data.
:::
:::

:::question S5(b). Calculate the absolute and relative improvement in conversion rate.
:::solution Answer
- **Absolute** (risk difference): $p_B-p_A=0.12-0.10=0.02$, i.e. **2 percentage points**.
- **Relative**: $\dfrac{0.12-0.10}{0.10}=0.20$, i.e. **20%** higher (risk ratio $0.12/0.10=1.2$).

The two describe the same effect; ==report both, because a "20% increase" sounds larger than "2 points"==.
:::
:::

:::question S5(c). What does a p-value below 0.05 indicate for the prespecified conversion-rate test?
:::solution Answer
If $H_0$ were true (equal conversion rates) and the test's model were right, a difference at least as large as the observed 2 points would occur less than 5% of the time. At $\alpha=0.05$ we **reject $H_0$**: the data provide evidence that conversion differs between the systems. It does **not** mean a 95% chance that B is better, does not say the effect is large or worth the cost, and relies on the randomisation and on this being the **one prespecified** test.
:::
:::

:::question S5(d). Why can conducting 30 additional tests increase the risk of false-positive findings?
:::solution Answer
Each test at $\alpha=0.05$ has a 5% chance of a false positive when its null is true. Over many tests, the chance of at least one false positive grows: for 30 independent true nulls, $1-(1-0.05)^{30}\approx0.785$. ==Reporting only the significant results hides how many were tried==, so the reported findings are likely to include chance results (selective reporting, a form of $p$-hacking).
:::
:::

:::question S5(e). Explain how the Bonferroni correction or FDR control could address the multiple-comparison problem.
:::solution Answer
- **Bonferroni:** with $m=31$ tests (the primary plus 30), test each at $0.05/31\approx0.0016$. Controls the probability of **any** false positive; conservative, so real but modest segment effects may be missed.
- **FDR (Benjamini–Hochberg):** sort the 31 $p$-values, find the largest $k$ with $p_{(k)}\le\frac{k}{31}(0.05)$, reject those $k$. Controls the expected **proportion** of false discoveries; more power for exploring many segments.
- Either way, **report all 31 tests**, keep the conversion test as the single primary outcome, and treat the segment findings as exploratory hypotheses to confirm in a new experiment.
:::
:::

:::question S5(f). Why should practical significance, effect size, uncertainty, cost and operational requirements be considered alongside statistical significance?
:::solution Answer
Statistical significance only says the difference is unlikely to be zero. The deployment decision needs: the **effect size** (2 points, 20% relative; and \$80 → \$82 per purchase); its **CI** (a 2-point estimate could plausibly be much smaller); the **extra revenue** against the much higher **computational cost**; latency and maintenance; whether the gain holds for all customer groups; and whether it persists beyond the test period. ==A statistically detectable effect can be too small to matter in practice.== Management's claim confuses statistical with practical significance.
:::
:::

## R4 · A university-wide AI tutoring experiment

:::orig R4: A University-Wide AI Tutoring Experiment
4,000 students; half **randomly assigned** access to an AI tutoring platform, half keep existing support. Assigned students score on average **2.5% higher**, $p=0.03$. Complications: actual usage varies; strong students use it more; departments differ in exams and grading; some students share AI explanations with the control group; **25 additional outcomes and subgroups** were tested and several were significant; the platform is costly. Leadership wants to make it compulsory because the result is significant.
:::

:::question R4(a). Formulate the statistical question precisely: target population, experimental unit, primary outcome, H0, H1, effect size. Distinguish assignment from usage.
:::solution Answer
- **Target population:** students at this university in comparable courses (the conclusion should not be stretched beyond it).
- **Experimental unit:** the **student** (the unit that was randomised).
- **Primary outcome:** end-of-semester exam score (prespecified; ideally standardised within department).
- $H_0:\mu_{\text{assigned}}=\mu_{\text{control}}$; $H_1:\mu_{\text{assigned}}\neq\mu_{\text{control}}$.
- **Effect size:** mean difference (2.5 points/%), with its CI; also the standardized mean difference.
- **Assignment vs usage:** the randomised comparison estimates the effect of **being offered** the platform (intention-to-treat). Comparing heavy users with non-users is **not** randomised: strong students use it more, so usage is confounded with prior achievement.
:::
:::

:::question R4(b). Design the exploratory analysis.
:::solution Answer
- Score distributions by arm: **histograms/ECDFs and boxplots**, median, IQR, SD.
- Prior achievement by arm: confirms randomisation balanced it.
- Platform usage: histogram (likely right-skewed), usage vs prior GPA scatterplot.
- Department: side-by-side boxplots of scores by department and arm; department counts.
- Unusual observations: flag and investigate extreme scores, zero-usage students, grade-entry errors.
:::
:::

:::question R4(c). How do random assignment, unequal usage, sharing of materials and departmental differences affect interpretation?
:::solution Answer
- **Random assignment** balances prior achievement and other confounders **on average**, so the assigned-vs-control difference supports a causal claim about being offered the platform.
- **Unequal usage** dilutes the effect and makes usage-based comparisons confounded.
- **Sharing with controls** (contamination) gives control students partial treatment, biasing the difference **towards zero**.
- **Departments** with different exams add variability and may hide heterogeneous effects; analyse within department or standardise scores.
:::
:::

:::question R4(d). What does p = 0.03 establish, and what does it not?
:::solution Answer
**Establishes:** if there were truly no difference between arms (and the model held), a difference at least this large would occur about 3% of the time; at $\alpha=0.05$ we reject $H_0$ for the prespecified primary outcome.
**Does not establish:** a 97% probability the platform works; that the 2.5% effect is large or worth its cost; that it holds in every department; that it would replicate; or that the 25 extra significant findings are real. ==Significance alone is not a reason to make the platform compulsory.==
:::
:::

:::question R4(e). How do 25 additional comparisons affect credibility? Compare preregistration, Bonferroni, FDR and replication.
:::solution Answer
With 26 tests, $1-0.95^{26}\approx0.74$ chance of at least one false positive if all nulls are true, so "several significant results" are expected by chance.
- **Preregistration** fixes the primary outcome and analysis in advance, separating confirmation from exploration.
- **Bonferroni** ($0.05/26\approx0.0019$ each) controls any false positive; conservative.
- **FDR** controls the proportion of false discoveries; better power for exploring many subgroups.
- **Independent replication** in a new semester is the strongest check of the secondary findings.
:::
:::

:::question R4(f). How would you judge whether a 2.5% improvement justifies the costs?
:::solution Answer
Compare the effect (and its CI, which may extend close to zero) with a meaningful educational threshold (does 2.5% change grades or pass rates?), with the financial, computational, technical-support and training costs, with cheaper alternatives (tutoring hours, practice banks), and with who benefits. A modest gain spread over thousands of students may still matter; a gain concentrated among already strong students may widen gaps.
:::
:::

:::question R4(g). How would you check whether benefits are similar across departments and prior-achievement groups without fishing?
:::solution Answer
Prespecify a **small number** of subgroups with a reason (department, prior-achievement tertile), with adequate sample sizes; estimate **effect sizes with CIs** in each rather than hunting for significant ones; test for differences between subgroups (interaction) rather than comparing $p$-values; adjust for multiplicity; and label any further subgroup findings as exploratory.
:::
:::

:::question R4(h). Develop a responsible reporting framework.
:::solution Answer
Report the primary effect (mean difference and standardized difference) with its CI and $p$-value; all 25 secondary analyses, with the multiplicity correction used; usage and contamination; subgroup results with CIs; costs and implementation requirements; the population the results apply to; and limitations (one semester, one university, contamination, intention-to-treat vs actual use). Recommend replication before making the platform compulsory.
:::
:::

## R5 · Predicting agricultural yield and analytical flexibility

:::orig R5: Predicting Agricultural Yield and the Problem of Analytical Flexibility
100,000 field-season observations from **12,000 farms over ten years**. Five teams analyse the same data with different choices (removing or keeping very low yields, log transforms, interaction features, different missing-data handling, partitioning by farm and season) and reach different conclusions about the most important predictor. Most data come from **large commercial farms**; smallholders are under-represented; some farms contribute many more observations. Management wants to pick the analysis with the highest accuracy for national recommendations.
:::

:::question R5(a). Define the statistical units and explain how repeated observations from the same farm affect independence.
:::solution Answer
- **Observation:** a field-season record. **Farm** and **growing season** are grouping levels.
- **Unit of prediction:** a field in a coming season; **unit of evaluation:** new farms and/or future seasons, matching deployment.
- Records from one farm share soil, management and climate, so they are **correlated**. Treating 100,000 rows as independent overstates the information, makes standard errors and CIs too small, and lets random splits put the same farm in training and test (**group leakage**). Split and bootstrap by farm.
:::
:::

:::question R5(b). Develop a comprehensive EDA strategy.
:::solution Answer
Yield distributions (histograms, ECDFs, boxplots by region and farm type, median/IQR); missingness by variable, farm type, region and year; anomaly investigation of very low yields; maps or region-level summaries; yield over the ten seasons (time-series plots); scatterplots and a pair plot of rainfall, temperature, soil, irrigation and fertiliser against yield, coloured by farm type; checks for non-linearity and interactions.
:::
:::

:::question R5(c). How would you distinguish erroneous yield records from genuine crop failures?
:::solution Answer
Flag low values, then verify against weather (drought, floods), pest and disease reports, satellite vegetation indices, and data-entry patterns (zeros, unit errors). Genuine failures are **kept**: they are exactly the outcomes a national advisory model must anticipate. Removing them (Team A) makes the model look more accurate on paper but useless in bad years; keeping them (Team B) changes which predictors appear important. Document the rule either way.
:::
:::

:::question R5(d). Evaluate the competing feature-engineering strategies.
:::solution Answer
Log transforms tame skew and give relative-change interpretations but change the scale of conclusions; polynomial and interaction terms capture threshold effects (rainfall × temperature) but add dimensionality and instability; temporal aggregation can smooth away critical short events; encoding choices for region or soil type affect rare categories; different missing-data treatments change who is analysed. ==Each is a defensible analytical choice, and each changes the estimand==; compare them openly rather than picking the most flattering.
:::
:::

:::question R5(e). Why might 100,000 observations give misleadingly precise estimates for the national farming population?
:::solution Answer
The sample over-represents large commercial farms, so inclusion is related to farm characteristics that affect yield ($\rho_{R,X}\neq0$). By the **Big Data paradox**, $\bar X_S-\bar X_U=\rho_{R,X}\sqrt{(N-n)/n}\,\sigma_X$: more rows do not remove that bias, and CIs become narrow around a biased value. Farms contributing many records add weight without adding independent information. Precision is not representativeness; reweight or collect smallholder data.
:::
:::

:::question R5(f). Design a defensible validation strategy.
:::solution Answer
Train / validation / test split **by farm and by season**: hold out entire farms (new-farm generalisation), later seasons (temporal), and whole regions (spatial). Use validation data for all choices, and touch the final test set **once**. Report performance by farm type, especially smallholders.
:::
:::

:::question R5(g). Does disagreement among the five teams mean some made errors?
:::solution Answer
Not necessarily. As in **Many Analysts, One Dataset**, defensible choices produce different results. A **multiverse / specification-curve analysis** runs all reasonable combinations, plots the estimated effects with CIs, and shows whether conclusions are stable or hinge on one arbitrary decision.
:::
:::

:::question R5(h). Why does a strong predictive role for fertiliser not show that more fertiliser raises yield?
:::solution Answer
Prediction is association: fertiliser use may proxy farm wealth, irrigation, soil quality or management skill (**confounding**), or farmers may fertilise more where they expect good yields (**reverse causation / selection**). Intervention advice needs **randomised field trials** or an explicit causal model with justified assumptions.
:::
:::

:::question R5(i). How should the institute communicate predictive performance and uncertainty?
:::solution Answer
Report performance on held-out farms and seasons with CIs, effect sizes for key predictors, sensitivity to the analytical choices (the multiverse), subgroup results for smallholders versus commercial farms, and uncertainty from model and feature selection, stating clearly what is prediction and what would need causal evidence.
:::
:::

:::question R5(j). Recommend a reproducible protocol for reconciling the five teams.
:::solution Answer
Agree a **pre-analysis plan** (outcome, units, exclusion rules, primary metric); a common **data dictionary**; a shared, untouched test set and evaluation procedure; documented analytical choices; a joint sensitivity (multiverse) analysis; and **independent confirmation** on new seasons. Never choose the analysis simply because it reported the highest accuracy.
:::
:::

## R1–R3 · Remaining parts: evaluation, uncertainty and deployment

The EDA parts of R1–R3 are answered on the [first scenarios page](m3-scenarios.html). These are the parts that use §3.6–3.10.

:::question R1 (evaluation, dashboard, decision). Why can a random split of hourly readings mislead? Redesign the dashboard, and define a decision criterion for alerts.
:::solution Answer
- **Evaluation:** neighbouring hours are strongly dependent, so a random split puts near-copies in training and test (temporal leakage) and overstates performance. Split **chronologically** (train earlier, test later), hold out **whole stations** for unseen-station deployment, and block-bootstrap by time for uncertainty.
- **Dashboard:** median and upper percentiles by neighbourhood (not only the citywide mean), time-series with raw and smoothed lines, honest axes (no 3-D, no truncation), disclosed missing periods, uncertainty bands, and extreme episodes shown, not averaged away.
- **Decision:** threshold by the costs of a **missed hazardous episode** (health harm) vs a **false alarm** (lost trust, disruption); calibrated probabilities; staged warnings; monitoring of false-alarm and miss rates by area.
:::
:::

:::question R2 (units, evaluation, uncertainty, rural recall, deployment). Define the statistical units, design patient- and hospital-level evaluation with CIs and bootstrap, interpret poorer rural recall, and decide deployment.
:::solution Answer
- **Units:** observation = an admission/record; prediction = a patient at a time point (deterioration in 12 h); sampling = hospital; evaluation = admission or patient within held-out hospitals. Repeated admissions are **correlated**: SEs too small if treated as independent; split **by patient**.
- **Evaluation:** patient-grouped splits plus **leave-one-hospital-out**; subgroup recall, precision and calibration by hospital, age, rural/urban; 95% CIs by **bootstrap resampling patients (or hospitals)**, not records.
- **Leakage:** medication orders placed **after** deterioration (temporal/target leakage); imputation and scaling fitted on the full data (contamination) — fit inside the pipeline on training data.
- **Rural recall:** check population differences, measurement practices, missing labs, prevalence and sample size (wide CIs?) before blaming the model; compare calibration and feature distributions.
- **Deployment:** restrict to settings where validated performance and CIs are acceptable; collect more rural data; prospective silent trial; report subgroup limitations to clinicians.
:::
:::

:::question R3 (accuracy, evaluation, asymmetric errors, monitoring). Critique 99.6% accuracy with 0.4% fraud, design the split, set the threshold, and plan monitoring.
:::solution Answer
- **Accuracy:** labelling every transaction legitimate already gives **99.6%** while catching no fraud. Use recall, precision, **PR-AUC**, cost-weighted loss, and recall at a fixed alert budget.
- **Split:** **chronological** (train past, test future months) for new transactions; additionally hold out **unseen customers** to test generalisation to new accounts; rolling features use only past transactions; merchant fraud rates computed out-of-fold on training data.
- **Asymmetric errors:** a missed fraud costs money; a false block costs customer goodwill and manual review time. Choose the threshold by expected cost and investigator capacity, not 0.5.
- **Monitoring:** drift in fraud patterns, merchant mix, volumes; calibration and recall over time; feature availability — fall back to rules or human review if key features become unavailable.
:::
:::
