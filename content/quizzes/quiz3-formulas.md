# Quiz 3 formulas — Module 3, §3.1–3.5

Every formula for Quiz 3 on one page, for quick revision. Each comes with what it is for and its usual trap. Worked examples for all of them are on [Quiz 3 numericals](quiz3-numericals.html).

<div class="pdf-links">
<a href="quiz3-numericals.html">Quiz 3 numericals</a>
<a href="quiz3-guide.html">Quiz 3 guide</a>
<a href="quiz3-quick-mocks.html">Quick mocks</a>
</div>

## 1. Centre

| quantity | formula | use it for | trap |
|---|---|---|---|
| Mean | $\bar x=\dfrac{1}{n}\sum_{i=1}^{n}x_i$ | typical value of roughly symmetric data | pulled by extremes and skew |
| Weighted mean | $\bar x_w=\dfrac{\sum w_ix_i}{\sum w_i}$ | combining group averages | averaging group means without weights over-counts small groups |
| Median | middle value of the sorted data: position $\frac{n+1}{2}$ ($n$ odd); average of positions $\frac n2$ and $\frac n2+1$ ($n$ even) | typical value of skewed data | must sort first |

A big gap between mean and median signals skew, an extreme value, a mixture of groups, or a data problem.

## 2. Spread

| quantity | formula | use it for | trap |
|---|---|---|---|
| Sample variance | $s^2=\dfrac{1}{n-1}\sum_{i=1}^{n}(x_i-\bar x)^2$ | spread around the mean | the notes use $n-1$, not $n$; units are squared |
| Standard deviation | $s=\sqrt{s^2}$ | spread in the original units | inflated by one extreme value |
| IQR | $\text{IQR}=Q_3-Q_1$ | robust spread of the middle 50% | depends slightly on the quartile method |
| Boxplot fences | $Q_1-1.5\,\text{IQR}$ and $Q_3+1.5\,\text{IQR}$ | flagging unusual values | flagged means investigate, not delete |
| MAD (median absolute deviation) | $\text{MAD}=\operatorname{median}\big\lvert x_i-\tilde x\big\rvert$ | robust spread | take the median of the distances, not the mean |

## 3. Quantiles

| method | position of quantile $p$ | software |
|---|---|---|
| **Type 7** (use this) | $h=1+(n-1)p$ | NumPy, pandas, R default, Excel PERCENTILE.INC |
| Type 6 | $h=(n+1)p$ | Excel PERCENTILE.EXC, R type 6 |

**Interpolation:** if $h$ falls between ranks $k$ and $k+1$,

$$
Q=x_{(k)}+(h-k)\big(x_{(k+1)}-x_{(k)}\big)
$$

$Q_1$: $p=0.25$. Median: $p=0.5$. $Q_3$: $p=0.75$. With small $n$ (the notes flag $n<30$), state the method you used.

## 4. Shape

| quantity | formula | read it as |
|---|---|---|
| Skewness | $\gamma_1=\dfrac{\mathbb E[(X-\mu)^3]}{\sigma^3}$ | $\gamma_1>0$ long right tail; $\gamma_1<0$ long left tail; $\gamma_1\approx0$ roughly symmetric, not necessarily normal |

For data, average the cubed deviations and divide by $\sigma^3$. Skewness is sensitive to extremes, so read it with a histogram or boxplot. Quick check: mean > median suggests right skew.

## 5. Association

| quantity | formula | use it for | trap |
|---|---|---|---|
| Sample covariance | $s_{XY}=\dfrac{1}{n-1}\sum(x_i-\bar x)(y_i-\bar y)$ | direction of joint variation | depends on units, so sizes cannot be compared |
| Pearson correlation | $r=\dfrac{s_{XY}}{s_Xs_Y}=\dfrac{\sum(x_i-\bar x)(y_i-\bar y)}{\sqrt{\sum(x_i-\bar x)^2\sum(y_i-\bar y)^2}}$ | strength of **linear** association, $-1\le r\le1$ | $r=0$ does not mean no relationship; one outlier can create or destroy $r$ |
| Spearman correlation | $\rho_S=1-\dfrac{6\sum d_i^2}{n(n^2-1)}$, with $d_i=\text{rank}(x_i)-\text{rank}(y_i)$ | **monotonic** association; robust to outliers | shortcut formula assumes no tied ranks |

Always look at the scatterplot first. Correlation is not causation.

## 6. Missingness

| level | formula | meaning |
|---|---|---|
| Variable | $r_j=\dfrac{\#\text{ missing in feature }j}{n}$ | share of records missing feature $j$ |
| Record | $r_i=\dfrac{\#\text{ missing features in record }i}{p}$ | share of features missing in record $i$ |
| Subgroup | $P(\text{feature }j\text{ missing}\mid G=g)$ | whether missingness is concentrated in some groups |
| Complete cases left | $n_g\times(1-\text{missing rate}_g)$ | effective sample size per group after dropping incomplete rows |

Also check **patterns**: which variables go missing together.

## 7. Scaling and transformations

All parameters come from the **training** data and are applied unchanged to test data. Refitting on test data is train–test contamination.

| method | formula | when | trap |
|---|---|---|---|
| Standardization | $z=\dfrac{x-\mu_{\text{train}}}{\sigma_{\text{train}}}$ | features on different scales | sensitive to outliers |
| Min–max | $x'=\dfrac{x-x_{\min}}{x_{\max}-x_{\min}}$ | bounded range $[0,1]$ | one outlier squashes everything else; test values can fall outside $[0,1]$ |
| Robust | $x'=\dfrac{x-\text{median}}{\text{IQR}}$ | data with outliers | |
| Unit vector | $x'=\dfrac{x}{\lVert x\rVert_2}$, with $\lVert x\rVert_2=\sqrt{\sum x_j^2}$ | only direction matters | discards magnitude |
| Log | $x'=\log(1+x)$ | strong right skew, values $\ge0$ | the $+1$ allows zeros; the scale must still make sense |

## 8. Encoding categorical variables

| method | formula | trap |
|---|---|---|
| One-hot | $K$ categories → $K-1$ dummy columns (with an intercept) | keeping all $K$ with an intercept makes columns perfectly dependent; fails at high cardinality |
| Frequency | $\text{FE}(c)=\dfrac{n_c}{n}$ | different categories with equal counts get the same value |
| Target encoding | $\text{TE}(c)=\bar y_c=\dfrac{1}{n_c}\sum_{i\in c}y_i$ | the category's own outcomes leak into the feature |
| Smoothed target encoding | $\text{TE}(c)=\dfrac{n_c\bar y_c+\lambda\bar y}{n_c+\lambda}$ | still compute **out-of-fold**; unseen categories get the global mean $\bar y$ |

## 9. Interactions and polynomial features

| quantity | formula | meaning |
|---|---|---|
| Interaction model | $\hat y=\beta_0+\beta_1x_1+\beta_2x_2+\beta_3x_1x_2$ | |
| Effect of $x_1$ | $\beta_1+\beta_3x_2$ | the effect of $x_1$ depends on $x_2$ when $\beta_3\neq0$ |
| Degree-2 feature count | $p+p+\binom p2=p+\dfrac{p(p+1)}{2}$ | grows fast: $p=10$ gives 65 features |

## 10. Time-window features

Use only information available **before** the prediction time. A centred window that includes later values is temporal leakage.

| feature | formula |
|---|---|
| Lag $k$ | $x_{t-k}$ |
| Difference | $\Delta x_t=x_t-x_{t-1}$ |
| Percentage change | $\dfrac{x_t-x_{t-1}}{x_{t-1}}\times100\%$ |
| Rolling mean (window $w$) | $\dfrac{1}{w}\sum_{k=1}^{w}x_{t-k}$ |
| Rolling SD (window $w$) | $\sqrt{\dfrac{1}{w-1}\sum_{k=1}^{w}\big(x_{t-k}-\text{rolling mean}\big)^2}$ |

## 11. Cyclical encoding

For a cycle of length $P$ (24 for hours, 7 for weekdays, 12 for months):

$$
x_{\sin}=\sin\frac{2\pi x}{P},\qquad x_{\cos}=\cos\frac{2\pi x}{P}
$$

Distance between two encoded values: $\sqrt{(\Delta\sin)^2+(\Delta\cos)^2}$. Hours 23 and 0 end up about 0.26 apart; opposite points (0 and 12) are 2 apart, the maximum.

## 12. Plot sizes and bins

| quantity | formula | example |
|---|---|---|
| Correlation heatmap pairs | $\binom p2=\dfrac{p(p-1)}{2}$ | $p=100$ gives 4,950 pairs |
| Pair plot panels | $p^2$ (with $p$ on the diagonal) | $p=6$ gives 36 panels, 15 distinct pairs |
| Equal-width bin size | $\dfrac{x_{\max}-x_{\min}}{k}$ for $k$ bins | one outlier can push most values into one bin |

## 13. Big Data paradox (Meng)

$$
\bar X_S-\bar X_U=\rho_{R,X}\sqrt{\frac{N-n}{n}}\;\sigma_X
$$

| symbol | meaning |
|---|---|
| $\bar X_S-\bar X_U$ | error of the dataset's mean |
| $\rho_{R,X}$ | correlation between being included and the value of $X$ |
| $N$, $n$ | population size, dataset size |
| $\sigma_X$ | standard deviation of $X$ |

For comparison, a simple random sample has no bias ($\rho_{R,X}=0$) and standard error $\dfrac{\sigma}{\sqrt n}$. More data cannot remove $\rho_{R,X}$.
