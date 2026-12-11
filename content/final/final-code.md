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
