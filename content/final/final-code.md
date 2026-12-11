# Final · code comprehension and data engineering

Syllabus §10: read a short snippet, say what it does, check the **order of operations**, and find the **conceptual** data-engineering mistake (not syntax). The snippets follow the style of the course's computational tutorial (`data.py`, `model.py`, `main.py`), which splits **by patient first** with `GroupShuffleSplit` and fits all preprocessing inside a `Pipeline` on the training data only.

<div class="pdf-links">
<a href="final-guide.html">Final exam guide</a>
<a href="assignments.html#computational-training-module-2-in-code">Computational tutorial scripts</a>
<a href="m2b-notes.html">M2 Notes B (leakage)</a>
<a href="files/model-training/main.py">Course code: main.py</a>
<a href="files/model-training/data.py">data.py</a>
<a href="files/model-training/model.py">model.py</a>
<a href="files/model-training/evaluation.py">evaluation.py</a>
</div>

:::exam How to answer a code question
1. **What it does** — one sentence per step, in plain words.
2. **Order** — the correct order is: define prediction time → **split** (by group and/or time) → **fit** preprocessing on training → **transform** validation/test with the fitted values → train → tune on validation → evaluate **once** on test.
3. **Mistake** — name it (preprocessing contamination, group leakage, temporal leakage, target leakage, test-set reuse) and say which line causes it.
4. **Consequence** — "information from the test data influences training, so performance is **over-optimistic**".
5. **Fix** — the corrected order.
:::

> **Notes wording** — “Train-test contamination occurs when information from the evaluation dataset influences model development, parameter estimation, or model selection.” (§2.6.3)

## The order of operations

<figure class="svgfig"><svg viewBox="0 0 540 324" role="img" xmlns="http://www.w3.org/2000/svg" style="max-width:540px;width:100%;height:auto;color:var(--ink)"><title>The order of operations in a modelling pipeline</title><rect x="10" y="12" width="520" height="44" rx="8" style="fill:var(--def)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="12" width="34" height="44" rx="8" style="fill:var(--def)" fill-opacity=".75"/><text x="27.0" y="40.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">A</text><text x="54.0" y="30.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Understand the data</text><text x="522.0" y="30.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">safe on all data (nothing learned)</text><text x="54.0" y="47.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">load · inventory · profile · validate · flag outliers · deduplicate · fix units/labels</text><text x="270.0" y="62.0" font-size="9" text-anchor="middle" fill="currentColor" style="fill:var(--muted)" font-family="ui-sans-serif,system-ui,sans-serif">▼</text><rect x="10" y="64" width="520" height="44" rx="8" style="fill:var(--def)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="64" width="34" height="44" rx="8" style="fill:var(--def)" fill-opacity=".75"/><text x="27.0" y="92.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">B</text><text x="54.0" y="82.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--def)" font-family="ui-sans-serif,system-ui,sans-serif">Define the problem</text><text x="522.0" y="82.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">safe (row-wise rules)</text><text x="54.0" y="99.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">prediction time + target; mask features available only after that time</text><text x="270.0" y="114.0" font-size="9" text-anchor="middle" fill="currentColor" style="fill:var(--muted)" font-family="ui-sans-serif,system-ui,sans-serif">▼</text><rect x="10" y="116" width="520" height="44" rx="8" style="fill:var(--warn)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="116" width="34" height="44" rx="8" style="fill:var(--warn)" fill-opacity=".75"/><text x="27.0" y="144.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">C</text><text x="54.0" y="134.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--warn)" font-family="ui-sans-serif,system-ui,sans-serif">SPLIT</text><text x="522.0" y="134.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">split BEFORE anything is learned</text><text x="54.0" y="151.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">by patient/group · by time · stratified only if neither applies → test set LOCKED</text><text x="270.0" y="166.0" font-size="9" text-anchor="middle" fill="currentColor" style="fill:var(--muted)" font-family="ui-sans-serif,system-ui,sans-serif">▼</text><rect x="10" y="168" width="520" height="44" rx="8" style="fill:var(--ex)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="168" width="34" height="44" rx="8" style="fill:var(--ex)" fill-opacity=".75"/><text x="27.0" y="196.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">D</text><text x="54.0" y="186.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--ex)" font-family="ui-sans-serif,system-ui,sans-serif">Learn from TRAIN only</text><text x="522.0" y="186.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">fit / fit_transform on train</text><text x="54.0" y="203.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">impute · scale · encode · bin · SMOTE · select features · fit model (inside a Pipeline)</text><text x="270.0" y="218.0" font-size="9" text-anchor="middle" fill="currentColor" style="fill:var(--muted)" font-family="ui-sans-serif,system-ui,sans-serif">▼</text><rect x="10" y="220" width="520" height="44" rx="8" style="fill:var(--accent)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="220" width="34" height="44" rx="8" style="fill:var(--accent)" fill-opacity=".75"/><text x="27.0" y="248.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">E</text><text x="54.0" y="238.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--accent)" font-family="ui-sans-serif,system-ui,sans-serif">Evaluate once</text><text x="522.0" y="238.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">transform only</text><text x="54.0" y="255.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">transform (never fit) test → predict → metrics · permutation importance</text><text x="270.0" y="270.0" font-size="9" text-anchor="middle" fill="currentColor" style="fill:var(--muted)" font-family="ui-sans-serif,system-ui,sans-serif">▼</text><rect x="10" y="272" width="520" height="44" rx="8" style="fill:var(--thm)" fill-opacity=".12" stroke-width="1.5" stroke="currentColor" stroke-opacity=".35"/><rect x="10" y="272" width="34" height="44" rx="8" style="fill:var(--thm)" fill-opacity=".75"/><text x="27.0" y="300.0" font-size="16" text-anchor="middle" fill="currentColor" font-weight="700" style="fill:var(--bg)" font-family="ui-sans-serif,system-ui,sans-serif">F</text><text x="54.0" y="290.0" font-size="12.5" text-anchor="start" fill="currentColor" font-weight="700" style="fill:var(--thm)" font-family="ui-sans-serif,system-ui,sans-serif">Deploy</text><text x="522.0" y="290.0" font-size="10.5" text-anchor="end" fill="currentColor" font-weight="600" font-family="ui-sans-serif,system-ui,sans-serif">no re-fitting</text><text x="54.0" y="307.0" font-size="10.5" text-anchor="start" fill="currentColor" font-family="ui-sans-serif,system-ui,sans-serif">save the WHOLE fitted pipeline; same make_features + pipeline on new data</text></svg><figcaption>Phases A–B only describe or apply fixed rules, so they are safe on all the data. From C onwards the test set is locked: anything that <b>learns a number</b> from data (a median, mean, SD, category list, bin edge, selected feature, synthetic row) is fitted on training data only.</figcaption></figure>

> **Notes wording** — the one test that decides every case (§2.6.1): “Could this feature, preprocessing statistic, or related record genuinely be available in the same form at the time a prediction is made for a new observation?” If the answer is no, it is leakage.

## fit vs transform — the idea behind most code questions

| method | what it does | use it on |
|---|---|---|
| `.fit(X)` | **learns** numbers from X (a median, mean, SD, category list, bin edges, PCA axes) | training data only |
| `.transform(X)` | **applies** the numbers already learned | train, validation, test, new data |
| `.fit_transform(X)` | learns and applies in one step | training data only |

| object | what `fit` learns |
|---|---|
| `SimpleImputer(strategy="median")` / `"most_frequent"` | the median / mode of each column |
| `KNNImputer` | stores the training rows to find neighbours |
| `StandardScaler` | mean $\mu$ and SD $\sigma$; applies $z=(x-\mu)/\sigma$ |
| `MinMaxScaler` | min and max; maps to $[0,1]$ |
| `RobustScaler` | median and IQR |
| `OneHotEncoder` / `OrdinalEncoder` | the category list / the category → integer map |
| `KBinsDiscretizer(strategy="quantile")` | the bin edges |
| `PCA` | the component directions |
| `SMOTE` / `RandomOverSampler` | which minority rows to interpolate / copy |
| frequency map (`value_counts`) | each category's proportion |
| the model | its weights, trees… |

Notes formula (§2.6.3): $x'=\dfrac{x-\mu_{\text{train}}}{\sigma_{\text{train}}}$ applied to every partition — never $\mu_{\text{all}}$.

**Row-wise (stateless) steps learn nothing**, so they are safe before or after the split: unit conversion (lb → kg), `str.lower()` label cleaning, `pd.to_datetime`, masking values outside a fixed range (30–250 bpm), masking by timestamp. ==Rule of thumb: if one row's output could change when other rows change, the step learns from the data.==

**What a `Pipeline` guarantees:** `pipeline.fit(X_train, y_train)` runs `fit_transform` on each preprocessing step and `fit` on the model using training data only; `pipeline.predict(X_test)` runs only `transform`, then `predict`. Inside cross-validation it is re-fitted in every training fold (§2.6.4).

## The six types of leakage (§2.6)

| type | what happens | tutorial example | fix |
|---|---|---|---|
| **Target** (§2.6.2) | a feature reveals the outcome, often recorded after the prediction time | `icu_transfer_within_12h`, `rapid_response_called_next_12h`, `discharge_disposition`, `length_of_stay_days` | drop anything not available at prediction time |
| **Train–test contamination** (§2.6.3) | test information influences training: preprocessing on all data, duplicates across the split, selection/tuning on test, SMOTE before splitting | topics 07, 11, 23, 24, 25 fit on the full data | split first; fit inside a Pipeline on train |
| **Cross-validation** (§2.6.4) | preprocessing fitted once outside the CV loop | `scaler.fit(X)` then `cross_val_score` | put preprocessing in the Pipeline passed to CV |
| **Temporal** (§2.6.5) | the future predicts the past: shuffled time data, late-arriving labs | `make_features` masks values arriving after `prediction_timestamp` | require $t_{\text{availability}}\le t_{\text{prediction}}$; split chronologically |
| **Group** (§2.6.6) | the same patient/household/device in train and test | `KFold` shows patient overlap > 0 | `GroupKFold` / `GroupShuffleSplit` on `patient_id` |
| **Site** (§2.6.7) | the model is for new hospitals, but test patients come from training hospitals | any patient-level split | hold out whole hospitals |

**Symptom:** a suspiciously high score — in the tutorial the "leaked-feature AUC" beats the "safe AUC". The notes' checklist: “investigate variables with unexpectedly high predictive power.”

## The correct reference pipeline

```python
splitter = GroupShuffleSplit(n_splits=1, test_size=0.20, random_state=500)
tr, te   = next(splitter.split(df, df[TARGET], groups=df["patient_id"]))   # 1. split by patient
train, test = df.iloc[tr], df.iloc[te]

pipeline = Pipeline([("preprocess", ColumnTransformer([
                          ("num", Pipeline([("impute", SimpleImputer(strategy="median")),
                                            ("scale",  StandardScaler())]), NUM_COLS),
                          ("cat", OneHotEncoder(handle_unknown="ignore"), CAT_COLS)])),
                     ("classifier", RandomForestClassifier(random_state=500))])
pipeline.fit(train[FEATURES], train[TARGET])                                 # 2. fit on training only
scores = pipeline.predict_proba(test[FEATURES])[:, 1]                        # 3. apply to test
```

## How the course project runs (`main.py`)

```text
1. df = load_csv(csv)                    data.py: read + remove exact and near duplicates
2. train, test = grouped_split(df)       SPLIT BY PATIENT, before anything is learned
3. if SVM: train = train.sample(10000)   subsample TRAIN only; test stays complete
4. X_train = make_features(train)        row-wise cleaning + leakage masking
   X_test  = make_features(test)
5. pipeline.fit(X_train, y_train)        the ONLY place anything is learned
6. joblib.dump(pipeline, ...)            save the WHOLE pipeline, not just the model
7. evaluate(pipeline, X_test, y_test)    test set touched once
8. feature_importance(...)               permutation importance on held-out data
inference.py: joblib.load -> make_features(new_df) -> predict   (never re-fitted)
```

**Exam points hidden in the files:**
- `FEATURES` excludes the target, `patient_id`, `encounter_id`, timestamps and leaked fields — IDs would let the model memorise patients.
- `make_features` masks a vital to NaN unless it was recorded **and arrived** by the prediction time (a 10:00 reading that arrives at 10:30 is unavailable at 10:15). It masks rather than deletes, and `add_indicator=True` records "not available".
- `GroupShuffleSplit(test_size=0.20)` holds out 20% of **patients**, not exactly 20% of rows; the `assert ... isdisjoint` guards against group leakage. It does not stratify, it is not chronological, and it is not a hospital hold-out.
- In `build_pipeline`: numeric = impute → scale (scaling first would break on NaN); categorical = impute → one-hot with `handle_unknown="ignore"`; `class_weight="balanced"` handles imbalance without resampling.
- `confusion_matrix(...).ravel()` returns **tn, fp, fn, tp** — scikit-learn puts actual 0 in the first row, the opposite of the textbook table. !!Always check the order.!!
- ROC-AUC and average precision need **continuous scores** (`predict_proba(X)[:, 1]` or `decision_function`); SVM margins are not probabilities — Platt scaling converts them.
- PR curve / average precision is more informative than ROC under imbalance; its baseline equals the prevalence.
- Permutation importance: shuffle one feature and measure the drop in score. Correlated features share importance; importance ≠ causation; choosing features by **test** importance and retraining would be contamination.
- `decision_boundary.py` trains a separate 2-D model on PCA components only for the picture: `fit_transform` on train, `transform` on test.

## Snippets — find the conceptual error

:::question C1. What does this code do, and what is wrong?
```python
X = df[FEATURES]; y = df[TARGET]
scaler   = StandardScaler()
X_scaled = scaler.fit_transform(X)
X_train, X_test, y_train, y_test = train_test_split(X_scaled, y, test_size=0.2, random_state=500)
model.fit(X_train, y_train); print(model.score(X_test, y_test))
```
:::solution Answer
**Does:** standardises every feature, then splits 80/20, trains, and scores on the test set.
**Error — wrong order:** `fit_transform` on **all** of `X` computes the mean and SD using the test rows, so test information shapes the training features: **preprocessing contamination** (train–test contamination). The test score is optimistic.
**Fix:** split first; `scaler.fit` on `X_train` only; `transform` both — or put the scaler in a `Pipeline` and fit the pipeline on the training data.
:::
:::

:::question C2. What is wrong here?
```python
df["lab_value"] = df["lab_value"].fillna(df["lab_value"].median())
train, test = train_test_split(df, test_size=0.2, stratify=df[TARGET], random_state=500)
```
:::solution Answer
The median used for imputation is computed from the **whole dataset**, including the test rows: **preprocessing contamination**. Split first, compute the median on training data, and apply that same value to the test data (`SimpleImputer` inside the pipeline). Also consider a **missingness indicator**, since missing labs can be informative.
:::
:::

:::question C3. Each patient has several admissions. Is this split correct?
```python
train, test = train_test_split(admissions, test_size=0.2, random_state=500)
```
:::solution Answer
**No — group leakage.** Admissions of the same patient can land in both training and test, so the model partly **recognises patients** rather than generalising to new ones. Use `GroupShuffleSplit` (or `GroupKFold`) with `groups = admissions["patient_id"]`, so that $G_{\text{train}}\cap G_{\text{test}}=\emptyset$.
:::
:::

:::question C4. The model must forecast next month's demand. Is this split correct?
```python
train, test = train_test_split(daily_sales, test_size=0.2, shuffle=True, random_state=500)
```
:::solution Answer
**No — temporal leakage.** Shuffling puts future days in training and past days in test, so the model learns from the future. Use a **temporal split**: train on the earlier period (e.g. up to 30 June), validate on the next block, test on the latest period; `TimeSeriesSplit` for cross-validation. Rolling features must use only past days.
:::
:::

:::question C5. What is wrong?
```python
X_res, y_res = SMOTE(random_state=500).fit_resample(X, y)
X_train, X_test, y_train, y_test = train_test_split(X_res, y_res, test_size=0.2)
```
:::solution Answer
Oversampling **before** splitting: synthetic minority cases are interpolations of real ones, so near-copies end up in both sets, and the test set no longer has the real prevalence. Over-optimistic recall/accuracy. **Fix:** split first; apply SMOTE **only to the training set** (or inside each training fold); evaluate on the untouched test set at natural prevalence.
:::
:::

:::question C6. What is wrong?
```python
selector = SelectKBest(f_classif, k=20).fit(X, y)
X_sel = selector.transform(X)
scores = cross_val_score(model, X_sel, y, cv=5)
```
:::solution Answer
The 20 features were chosen using **all** rows' labels, including each fold's validation rows, so cross-validation scores are optimistic (feature selection is a data-dependent step). **Fix:** put `SelectKBest` inside a `Pipeline` with the model, so it is refitted within each training fold.
:::
:::

:::question C7. What is wrong?
```python
df["occupation_te"] = df.groupby("occupation")[TARGET].transform("mean")
train, test = train_test_split(df, test_size=0.2, random_state=500)
```
:::solution Answer
**Target encoding on the full dataset:** each row's own label (and test labels) enters its feature — target leakage; rare occupations get encodings equal to their label. **Fix:** split first; compute **out-of-fold**, smoothed encodings on training data; give unseen categories the global training mean.
:::
:::

:::question C8. A team tunes 200 hyperparameter settings and reports the best test score. Is the procedure correct?
```python
for params in grid:
    model.set_params(**params).fit(X_train, y_train)
    results.append(model.score(X_test, y_test))
print(max(results))
```
:::solution Answer
**No.** The test set is used for **model selection**, so the reported maximum is selected from 200 chances and is optimistic (train–test contamination / the multiplicity problem of §3.10.2). **Fix:** tune on a **validation** set or with cross-validation on training data; evaluate the single chosen model **once** on the untouched test set.
:::
:::

:::question C9. Judge this described split: 60/20/20 train/validation/test, stratified by outcome, done first; scaler fitted on train; model chosen by validation AUROC; test used once.
:::solution Answer
**Correct**, provided records are independent. If patients repeat, the split must also be **grouped by patient**; if the model predicts the future, the split must be **temporal**.
:::
:::

:::question C10. What is wrong?
```python
imp = SimpleImputer(strategy="median").fit(X_train)
X_train = imp.transform(X_train)
X_test  = SimpleImputer(strategy="median").fit_transform(X_test)
```
:::solution Answer
**Inconsistent preprocessing / contamination:** the test set is imputed with **its own** medians, so it learns from test data and treats train and test differently. **Fix:** `X_test = imp.transform(X_test)` — use the training medians.
:::
:::

:::question C11. At admission, predict deterioration within 12 hours. What is wrong with these features?
```python
features = ["age", "heart_rate", "lactate", "icu_transfer_within_12h", "length_of_stay_days"]
```
:::solution Answer
**Target leakage:** ICU transfer in the next 12 h is a **consequence** of deterioration, and length of stay is known only at discharge — neither exists at prediction time. Remove them; in general mask any feature whose availability time is after the prediction time.
:::
:::

:::question C12. What is wrong with this evaluation?
```python
auc = roc_auc_score(y_test, model.predict(X_test))
```
:::solution Answer
`predict` returns hard 0/1 labels at one threshold, so the "ROC curve" collapses to a single point. AUROC needs **continuous scores**: `model.predict_proba(X_test)[:, 1]` or `model.decision_function(X_test)`.
:::
:::

:::question C13. The SVM row cap is moved before the split: `df = df.sample(10000)`, then `grouped_split(df)`. Is that a leak?
:::solution Answer
**Not a leak** — the sample is random and the split is still by patient. But the test set shrinks to about 2,000 rows, so the evaluation is noisier and less representative. The original design caps only the **training** set and keeps the full test set.
:::
:::

:::question C14. A student writes `tp, fp, fn, tn = confusion_matrix(y, pred).ravel()`. What goes wrong?
:::solution Answer
scikit-learn's matrix is `[[TN, FP], [FN, TP]]`, so `.ravel()` gives **tn, fp, fn, tp**. The student's names are swapped (their "tp" is really TN), so every metric is wrong. Use `tn, fp, fn, tp = confusion_matrix(y, pred, labels=[0, 1]).ravel()`.
:::
:::

:::question C15. Judge: train = admissions 2021–2023, validation = Jan–Jun 2024, test = Jul–Dec 2024. Patients who appear in several years remain.
:::solution Answer
The **chronology is correct** (past → validation → future), so it measures future performance. But the same patients appear across periods, so it does **not** measure performance on new patients. If both matter, also remove from validation and test any patient seen in training, and fit all preprocessing on 2021–2023 only.
:::
:::

:::question C16. Only the classifier is saved: `joblib.dump(pipeline.named_steps["classifier"], "model.joblib")`. Problem?
:::solution Answer
The imputer medians, scaler parameters and encoder categories are lost, so new data would have to be preprocessed by **re-fitting** on it — wrong and inconsistent (training–serving skew). Save the **whole fitted pipeline**.
:::
:::

:::exam Checklist to memorise (§2.6.8, in order)
1. Define the prediction time and build the data timeline. 2. Identify grouping variables (patient, hospital). 3. Deduplicate (exact and near-duplicate). 4. Exclude the target and post-prediction fields. 5. Split **before** fitting any preprocessing, mirroring deployment (patients, time, sites). 6. Fit all preprocessing on training data only, inside a Pipeline. 7. Resample only within training (or training folds). 8. Tune on validation or CV; use the test set once. 9. Investigate features that look unexpectedly powerful. 10. Document when each feature becomes available.
:::
