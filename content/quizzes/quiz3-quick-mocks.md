# Quiz 3 quick mocks — the gist of each answer

Module 3, §3.1–3.5. Short exam-style questions in the six types announced for Quiz 3, each with a **minimal answer**: the points that earn the marks, not a full essay. Say your answer aloud first, then open the gist. For full model answers see [Mock 3A](quiz3-mock-a.html), [3B](quiz3-mock-b.html) and [3C](quiz3-mock-c.html).

<div class="pdf-links">
<a href="quiz3-guide.html">Quiz 3 guide</a>
<a href="quiz3-numericals.html">Quiz 3 numericals</a>
<a href="m3a-notes.html">M3 Notes A</a>
<a href="m3b-notes.html">M3 Notes B</a>
</div>

:::exam How to turn a gist into full marks
Each bullet is one mark-earning point. In the quiz, write each as a full sentence **tied to the scenario**: name the tool or problem, say what it shows, and say why it matters here.
:::

## Type 1 — Which exploratory tool would you choose?

:::question 1.1 A hospital wants to know the typical length of stay and how long the longest stays are. Which tool(s)?
:::solution Gist
- **Hybrid:** histogram or ECDF for the shape, plus numbers.
- **Median** for the typical stay (stays are right-skewed); **90th/95th percentiles** for the long stays; IQR for spread.
- Split by ward or diagnosis, because one pooled figure mixes very different patients.
:::
:::

:::question 1.2 Is income related to spending in a dataset of 50,000 customers?
:::solution Gist
- **Scatterplot first**, with transparency or hexbin to avoid overplotting.
- Then **Spearman** if the relationship is monotonic but curved or income is skewed; Pearson only if it looks linear.
- Consider log scales for both, since money is right-skewed.
:::
:::

:::question 1.3 Compare exam scores across 12 schools.
:::solution Gist
- **Side-by-side boxplots** with the points overlaid, plus each school's $n$, median and IQR.
- Boxplots compare centre, spread and extremes across many groups at once.
- Show $n$: a school with 8 students can look extreme by chance.
:::
:::

:::question 1.4 You have 80 numerical variables and want to find which ones move together.
:::solution Gist
- **Correlation heatmap** to screen, using a symmetric $-1$ to $1$ colour scale.
- Then **scatterplots** of the striking pairs to check form and outliers.
- Remember $\binom{80}{2}=3{,}160$ pairs: some strong values will appear by chance.
:::
:::

:::question 1.5 Daily electricity demand over three years.
:::solution Gist
- **Time-series line plot** of the raw series plus a moving average.
- Look for trend, weekly and yearly seasonality, level shifts and missing periods.
- Rolling mean/SD to quantify changes; never shuffle the order.
:::
:::

:::question 1.6 Has the proportion of patients missing a lab value changed across hospitals?
:::solution Gist
- Missingness rate **per subgroup**: $P(\text{missing}\mid\text{hospital}=g)$, shown as a bar chart.
- A table of counts behind each rate.
- Also check missingness by time, in case one hospital changed its system.
:::
:::

## Type 2 — Advantages and limitations of a tool

:::question 2.1 Advantages and limitations of a histogram.
:::solution Gist
- **Shows:** shape, skew, modes, gaps, spikes, tails.
- **Limitation:** depends on **bin width and start point**; too wide hides modes, too narrow shows noise.
- **Limitation:** one variable only; poor for comparing many groups.
- **Fix:** try at least two bin widths, or use an ECDF.
:::
:::

:::question 2.2 Advantages and limitations of a boxplot.
:::solution Gist
- **Shows:** median, IQR, spread, asymmetry and flagged points; compact for **comparing groups**.
- **Hides:** **multimodality**, gaps and clusters; two very different distributions can have the same box.
- Says nothing about sample size; points beyond the fence are prompts to investigate, not errors.
- **Fix:** overlay the points, or use a violin plot, and report $n$.
:::
:::

:::question 2.3 Advantages and limitations of Pearson's $r$.
:::solution Gist
- **Shows:** strength and direction of **linear** association in one number.
- **Misses:** curved relationships ($r=0$ with $Y=X^2$).
- **Distorted by:** a single outlier, which can create or destroy a correlation.
- Correlation is not causation. **Fix:** scatterplot first, plus Spearman.
:::
:::

:::question 2.4 Advantages and limitations of a correlation heatmap.
:::solution Gist
- **Good for** screening many variables quickly.
- **Limitations:** linear only; sensitive to outliers; **multiple comparisons** make chance patterns look real; categorical codes treated as numbers mislead.
- **Fix:** follow up the striking pairs with scatterplots.
:::
:::

:::question 2.5 Mean versus median as a summary.
:::solution Gist
- **Mean:** uses every value and has nice maths, but is pulled by extremes and skew.
- **Median:** robust to extremes, and is the typical value for skewed data.
- **A big gap** between them signals skew, outliers, a mixture or a data problem.
:::
:::

:::question 2.6 Advantages and limitations of a pair plot.
:::solution Gist
- **Shows** every pairwise scatterplot plus each variable's distribution on the diagonal; colour by group reveals clusters.
- **Limitation:** grows as $p^2$ panels, so it is unreadable beyond a handful of variables.
- Shows only **pairs**; higher-order patterns stay hidden. Overplotting with large $n$.
:::
:::

## Type 3 — Analyse a plot or summary

:::question 3.1 A histogram of customer age shows two clear peaks, at 22 and 58. What do you conclude?
:::solution Gist
- **Bimodal**: likely a **mixture** of two groups, such as students and retirees, or two product lines.
- A single mean (about 40) would describe almost nobody.
- **Next:** colour or split by a candidate grouping variable, and summarise each group separately.
:::
:::

:::question 3.2 A histogram of self-reported weight has spikes at 50, 60, 70 and 80 kg.
:::solution Gist
- **Heaping:** people round to convenient numbers.
- A measurement or recording artefact, not real structure.
- It reduces precision; compare with measured weights, and consider wider bins or treating it as a data-quality issue.
:::
:::

:::question 3.3 A scatterplot of income against spending fans out: spending varies much more at high incomes.
:::solution Gist
- **Heteroscedasticity** (a funnel): $\operatorname{Var}(Y\mid X)$ grows with $X$.
- It breaks the constant-variance assumption of many methods, and predictions are less certain at high income.
- **Fix:** a log transform often stabilises it; report the spread by income band.
:::
:::

:::question 3.4 Overall, hours of training and productivity are positively correlated, but within each department the relation is flat or negative.
:::solution Gist
- **Simpson's-paradox-style reversal:** the aggregate trend comes from **differences between departments**.
- Department confounds the relationship: some departments both train more and are more productive.
- **Report by subgroup**; do not draw a single conclusion from the pooled data.
:::
:::

:::question 3.5 A histogram of "number of hospital visits last year" has a huge bar at 0 and a long thin tail.
:::solution Gist
- **Zero-inflation** plus right skew: many people had no visits.
- The mean is misleading, so report the share of zeros and the median among those with visits.
- Models may need to treat "any visit?" and "how many?" separately; $\log(1+x)$ handles the zeros.
:::
:::

:::question 3.6 A boxplot of delivery times shows hundreds of points above the upper whisker.
:::solution Gist
- Strong **right skew / heavy tail**: many points beyond $1.5\times$IQR are expected and not errors.
- **Do not delete** them: flag → verify → explain → correct or keep → document.
- Check whether they cluster in a region, carrier or time period, and whether some are recording errors.
:::
:::

:::question 3.7 Mean income is 95,000 and median income is 52,000. Interpret.
:::solution Gist
- Mean far above median → **right skew**, a few very high incomes pull the mean up.
- The median is the better "typical" value.
- Check the top values for errors before trusting either.
:::
:::

:::question 3.8 Pearson $r=0.92$ between two variables in a sample of 15 points.
:::solution Gist
- Strong linear association, **but** with $n=15$ it could hinge on one or two points.
- Check the scatterplot for an outlier creating the correlation, and compare with Spearman.
- It is association only; name possible confounders before any causal reading.
:::
:::

## Type 4 — Is one analysis enough? What else, and why?

:::question 4.1 A hospital looks only at the overall histogram of patient age and concludes the data "represent our patients". Enough?
:::solution Gist
- **No.** One histogram shows the marginal age shape only.
- **Also:** compare with the target population (census or catchment) for **representativeness**; check other key variables (sex, insurance, ward); check **missingness by subgroup**; check that the unit is patients, not visits.
:::
:::

:::question 4.2 An analyst computes the correlation between study hours and grades ($r=0.3$) and stops. Enough?
:::solution Gist
- **No.** $r$ says nothing about form, outliers or groups.
- **Also:** a scatterplot (non-linear? outliers?); Spearman; **subgroups** by course or year; **confounders** such as prior grades; remember it cannot show causation.
:::
:::

:::question 4.3 A model's input features were all summarised with means and SDs only. Enough?
:::solution Gist
- **No.** Means and SDs hide skew, multimodality, outliers, zero-inflation and impossible values.
- **Also:** histograms or ECDFs, medians and quantiles, min/max checks for impossible values, and missingness rates.
:::
:::

:::question 4.4 One scatterplot of sales against advertising spend looks linear. Enough before building a model?
:::solution Gist
- **No.** Also check for **time trends** (both may rise with the season), **lagged effects**, outliers, and **subgroups** by region or product.
- Look at missingness, and confirm that every feature will be available at prediction time.
:::
:::

:::question 4.5 A school's average test score rose this year. The principal shows one bar chart of the two averages. Enough?
:::solution Gist
- **No.** Also check: the **distributions** (did everyone improve or only the top?); whether the **student mix** changed (a selection effect); the number tested; whether the test changed.
- Report the medians and spread too, not just two means.
:::
:::

:::question 4.6 A missingness rate of 5% for income is reported for the whole dataset. Enough?
:::solution Gist
- **No.** 5% overall can hide 40% in one group.
- **Also:** missingness **by subgroup** and by time, **record-level** rates, **co-missing patterns** (variables missing together), and the **reason** for missingness, since it may be informative.
:::
:::

## Type 5 — Pathological visualizations

:::question 5.1 A KDE (density plot) of waiting times shows many tiny bumps. Another with a different setting shows one smooth hump. Which is right?
:::solution Gist
- Neither automatically: a KDE depends on its **bandwidth**.
- Too small invents spurious peaks; too large erases real ones.
- **Check** with a histogram at two bin widths or an ECDF, which needs no smoothing.
:::
:::

:::question 5.2 A Q–Q plot against the normal distribution bends away from the line at both ends, in an S shape.
:::solution Gist
- **Heavy tails:** more extreme values than a normal distribution allows.
- Methods assuming normality may underestimate the risk of extremes.
- Use robust summaries such as the median and IQR, and investigate the extreme values.
:::
:::

:::question 5.3 A histogram of exam scores has a tall bar exactly at 100 and nothing above it.
:::solution Gist
- **Ceiling effect / truncation:** the test cannot measure beyond 100.
- Students at 100 may differ in true ability, so the variable underestimates the top end.
- Treat top scores with care; the spread is artificially compressed.
:::
:::

:::question 5.4 An ECDF of sensor readings has a long flat section and then a vertical jump at one value.
:::solution Gist
- **Flat section:** a **gap**, with no observations in that range.
- **Vertical jump:** many identical values, such as a default code, a sensor stuck at one value, or rounding.
- Investigate the jump value, which may be a placeholder for missing data.
:::
:::

:::question 5.5 A scatterplot of 200,000 transactions looks like a solid blob.
:::solution Gist
- **Overplotting:** overlapping points hide the density and the pattern.
- **Fix:** transparency, hexagonal binning, density contours, or plot a random sample.
:::
:::

:::question 5.6 A bar chart starts its y-axis at 95 instead of 0, making a 96 vs 98 difference look huge.
:::solution Gist
- **Truncated axis** exaggerates differences: a misleading visualization.
- Bars should start at zero; show the actual values or the difference with its uncertainty.
- One of the notes' principles of responsible visualization.
:::
:::

## Type 6 — Mixed: unit of analysis, features and leakage

:::question 6.1 A dataset has one row per hospital visit, and a model predicts patient-level risk. Why does this matter for EDA?
:::solution Gist
- **Unit mismatch:** frequent visitors are over-represented, and rows are not independent.
- Summaries such as mean age describe visits, not patients.
- **Fix:** aggregate to the patient level or account for repeats, and split by patient for modelling.
:::
:::

:::question 6.2 An analyst standardizes all features using the mean and SD of the full dataset before splitting into train and test. Problem?
:::solution Gist
- **Leakage:** the test data influenced the scaling.
- **Fix:** fit the scaler on the training data only, then apply it to the test data.
- The same applies to imputation, binning edges and target encoding.
:::
:::

:::question 6.3 Should hour of day be encoded as the number 0–23?
:::solution Gist
- **No:** 23 and 0 are adjacent but numerically far apart.
- Use **cyclical encoding**: $\sin(2\pi h/24)$ and $\cos(2\pi h/24)$.
:::
:::

:::question 6.4 A city column has 3,000 distinct values. How would you encode it?
:::solution Gist
- One-hot gives 2,999 sparse columns, too many.
- Use **frequency** or **target encoding**; target encoding must be **out-of-fold** and smoothed to avoid leakage and noise from rare cities.
- Or group rare cities into "Other".
:::
:::

:::question 6.5 Someone says: "We have 10 million rows, so bias doesn't matter." Respond.
:::solution Gist
- The **Big Data paradox:** error $=\rho_{R,X}\sqrt{(N-n)/n}\,\sigma_X$.
- A small selection correlation $\rho_{R,X}$ creates bias that **more data cannot remove**.
- A small random sample can beat a huge biased one.
:::
:::

:::question 6.6 After seeing the data, an analyst picks the strongest of 20 relationships and reports it as confirmed. Problem?
:::solution Gist
- **Exploration used as confirmation:** with 20 tries, one strong pattern can appear by chance.
- EDA generates hypotheses; it does not confirm them.
- **Fix:** test on new or held-out data, or pre-register the analysis.
:::
:::
