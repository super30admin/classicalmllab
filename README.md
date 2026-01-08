# Classical ML Lab — Training Pipelines, CV, Baselines (Titanic)

**Goal:** Build an end-to-end classical ML pipeline the way FAANG expects: correct splitting, leakage-safe preprocessing, cross-validation, baselines, and clean reporting.

**Outcome:** Students can:
- load Kaggle Titanic reliably,
- build a sklearn `Pipeline` + `ColumnTransformer`,
- compare multiple models under cross-validation,
- perform slice-based error analysis.

---

# How to Start

1. **Fork** this repository.  
2. Open `ml_lab_student.ipynb` in **Google Colab**.  
3. Complete all **TODO** sections.  
4. **Restart runtime → Run All** cells.  
5. Push changes and submit a **Pull Request**.  

⚠️ **Do NOT edit notebooks directly on GitHub.**

---

## Lab Rules (FAANG Style)

- ✅ Pipelines only (no manual preprocessing that leaks)
- ✅ Compare to baselines
- ✅ Use CV for model selection
- ✅ Keep a final untouched holdout split
- ✅ Explain decisions and tradeoffs

---

# Dataset — Kaggle Titanic

Expected path:
- `data/titanic/train.csv`

Download:
- Kaggle competition: https://www.kaggle.com/competitions/titanic/data

---

## Section 1 — Baselines

### Task 1.1: Majority class baseline

**Checkpoint Questions:**

- What does this baseline tell you?

---

### Task 1.2: Simple logistic regression baseline

- minimal features
- pipeline with imputation + encoding

---

## Section 2 — Proper Preprocessing (ColumnTransformer)

### Task 2.1: Build preprocessing pipeline

- numeric: impute + scale
- categorical: impute + one-hot

**FAANG Gotcha:**

- If you fit preprocessing on full data before splitting, you leak.

---

## Section 3 — Model Comparison (CV)

### Task 3.1: Compare models

- LogisticRegression
- RandomForestClassifier
- GradientBoostingClassifier

Use stratified CV.

**Checkpoint Questions:**

- Why can CV outperform a single split?

---

## Section 4 — Error Analysis

### Task 4.1: Slice analysis

- Sex
- Pclass
- Age bucket

---

## Submission Expectations

- Completed notebook
- Table of CV results
- Final holdout evaluation
- Slice analysis findings

---

## FAANG Interview Evaluation Rubric

| Skill                       | Evaluated |
|----------------------------|-----------|
| Pipeline correctness        | ✅        |
| Validation discipline       | ✅        |
| Baseline thinking           | ✅        |
| Error analysis              | ✅        |
| Communication clarity       | ✅        |

---

## Stretch Problems (Optional)

- Add calibration (ECE) for the final model
- Add GroupKFold by Ticket prefix
- Add permutation importance
