# 🛡️ Network Intrusion Detection System (IDS)

> A **machine learning** project that detects **network anomalies and attacks** from connection-level traffic data. It solves two problems: **binary classification** (Normal vs Attack) and **multi-class classification** (identifying the exact attack type). Case study from **AnalytixLabs**.

---

## 📑 Table of Contents
1. [Objective](#-objective)
2. [Dataset](#-dataset)
3. [Tools & Libraries](#-tools--libraries)
4. [Methodology: Step-by-Step](#-methodology-step-by-step)
5. [Results](#-results)
6. [Output Files](#-output-files)
7. [Limitations & Next Steps](#-limitations--next-steps)
8. [How to Run](#-how-to-run)
9. [Repository Structure](#-repository-structure)

---

## 🎯 Objective

Intrusion Detection Systems (IDS) monitor network traffic to flag **anomalies and attacks** before they compromise data. This project builds an ML-based IDS that solves **two tasks**:

- **1️⃣ Binary classification:** predict whether a network activity is **Normal** or an **Attack**
- **2️⃣ Multi-class classification:** predict the **type of activity**, one of 11 classes:
  `Normal`, `Back`, `Buffer Overflow`, `FTP Write`, `Guess Password`, `Neptune`, `N-Map`, `Port Sweep`, `Root Kit`, `Satan`, `Smurf`

A key challenge is **severe class imbalance**: some attack types have fewer than 10 records, while normal traffic has more than 570,000.

---

## 📂 Dataset

The data is split across **11 files**, one per activity type, all sharing the same **41 connection features**.

| Activity | Records |
|----------|--------:|
| **Normal** | 576,710 |
| **Neptune** | 227,228 |
| **Satan** | 5,019 |
| **Smurf** | 3,007 |
| **Port Sweep** | 2,964 |
| **N-Map** | 1,554 |
| **Back** | 968 |
| **Guess Password** | 53 |
| **Buffer Overflow** | 30 |
| **Root Kit** | 10 |
| **FTP Write** | 8 |
| **Total** | **817,551** |

**Feature groups (41 features)**
- 🔹 **Basic features:** duration, protocol type, service, flag, bytes transferred, etc.
- 🔹 **Content features:** failed logins, root shell, file creations, guest login, etc.
- 🔹 **Time-based traffic features:** connection counts and error rates over a 2-second window
- 🔹 **Host-based traffic features:** destination-host connection counts and error rates

**Feature types:** 3 nominal (`protocol_type`, `service`, `flag`), 6 binary (`land`, `logged_in`, `root_shell`, `su_attempted`, `is_host_login`, `is_guest_login`) and 32 numeric.

> ⚠️ The dataset belongs to **AnalytixLabs** and is **not included** in this repository.

---

## 🛠 Tools & Libraries

- **Python 3** (Google Colab / Jupyter)
- **pandas**, **NumPy**: data handling
- **Matplotlib**, **Seaborn**: visualisation
- **scikit-learn**: `OneHotEncoder`, `LabelEncoder`, `RFE`, `GridSearchCV`, metrics
- **imbalanced-learn**: `SMOTE` for oversampling
- **XGBoost**: `XGBClassifier`

---

## 🔍 Methodology: Step-by-Step

**Pipeline:** `Load → Combine → EDA → Train/Test split → Outlier capping → Encoding → Feature selection → SMOTE → Tuning → Evaluation → Save results`

### 1️⃣ Data loading & combining
- Loaded all **11 CSV files**
- Found that the **FTP Write** file had **no header row**, so it was reloaded with `header=None` and given the standard column names
- Created a new **`attack`** column from each file's activity name
- Appended everything into one dataset of **817,551 rows × 42 columns**
- Cleaned column names (stripped leading spaces and special characters)

### 2️⃣ Exploratory Data Analysis (EDA)
- Checked **missing values** (none) and **duplicate rows** (none)
- Reviewed **data types** and separated categorical from numeric features
- **Univariate analysis:** histograms and **skewness** for numeric features, count plots for categorical features
- **Bivariate analysis:** box plots of numeric features vs `attack`, and count plots of categorical features by `attack`
- **Findings:**
  - Severe **class imbalance** across attack types
  - Many features are **extremely right-skewed** (e.g. `wrong_fragment`, `urgent`, `num_failed_logins`, `duration`)
  - Because **XGBoost** is tree-based, skewed features were not transformed

### 3️⃣ Train / test split
- **80/20 split:** **654,040 train** and **163,511 test** records (`random_state=123`)
- All preprocessing was **fitted on the training set only**, to avoid data leakage

### 4️⃣ Outlier treatment
- **Winsorisation:** numeric features were capped at the **1st and 99th percentiles** of the training data, and the same limits were applied to the test data

### 5️⃣ Feature encoding
- **One-hot encoding** of the nominal features `protocol_type`, `service` and `flag` (`handle_unknown='ignore'`)
- Binary features were kept as they were
- Result: **118 features** after encoding

### 6️⃣ Feature selection
- **Recursive Feature Elimination (RFE)** with an XGBoost estimator
- **Binary task:** reduced to **10 features**: `src_bytes`, `srv_count`, `same_srv_rate`, `dst_host_srv_serror_rate`, plus one-hot columns for `protocol_type`, `service` and `flag`
- **Multi-class task:** reduced to **5 features**

### 7️⃣ Handling class imbalance
- **SMOTE** (Synthetic Minority Over-sampling Technique) was applied to the **training data only**, so the test set stays untouched

### 8️⃣ Model building & hyperparameter tuning
- **Algorithm:** **XGBoost Classifier**
- **Tuning:** `GridSearchCV` with **5-fold CV** over learning rate (0.5, 0.1) and max depth (3, 5), with 100 estimators and 0.8 row/column subsampling
- **Best parameters (both tasks):** `learning_rate=0.5`, `max_depth=5`, `n_estimators=100`, `subsample=0.8`, `colsample_bytree=0.8`

### 9️⃣ Evaluation
- **Binary:** classification report and confusion matrix on the **163,511-record held-out test set**
- **Multi-class:** cross-validation accuracy on the training data (see limitations below)

---

## 📊 Results

### Binary classification (Normal vs Attack)

| Metric | Value |
|--------|------:|
| **Best CV accuracy** | **99.97%** |
| **Test accuracy** | **~100%** |
| **Precision / Recall / F1** (both classes) | **1.00** |
| **Test samples** | 163,511 (115,461 Normal, 48,050 Attack) |

### Multi-class classification (11 classes)

| Metric | Value |
|--------|------:|
| **Best CV accuracy** (5-fold, 5 selected features) | **92.82%** |

**Class label mapping:** `0` Back, `1` Buffer Overflow, `2` FTP Write, `3` Guess Password, `4` N-Map, `5` Neptune, `6` Normal, `7` Port Sweep, `8` Root Kit, `9` Satan, `10` Smurf

---

## 📤 Output Files

| File | Content |
|------|---------|
| `binary_results.csv` | Predicted `Normal` / `Attack` label for each test record |
| `multiclass_results.csv` | Predicted activity type for each record |

---

## 🚧 Limitations & Next Steps

- **Multi-class test evaluation:** the multi-class model was validated by cross-validation, and a per-class report on the held-out test set is still to be added. This matters most for the very rare classes (**FTP Write, Root Kit, Buffer Overflow, Guess Password**).
- **SMOTE inside cross-validation:** SMOTE was applied *before* `GridSearchCV`, so synthetic samples can appear in validation folds and make CV scores optimistic. Using an `imblearn.pipeline.Pipeline` (SMOTE + model) fixes this.
- **Very rare classes:** with only 8–30 real examples, SMOTE-generated samples may not represent real attacks well. Techniques such as class weights, anomaly detection or collecting more samples could help.
- **Small tuning grid:** only 4 hyperparameter combinations were tried.
- **Near-perfect binary scores** are typical of this kind of benchmark data and may not carry over to real-world traffic. Validating on newer, unseen traffic is recommended.
- **Future improvements:** stratified splits, per-class precision/recall/F1 and confusion matrix for the multi-class model, feature importance analysis, and comparison with Random Forest and LightGBM.

---

⭐ If you found this useful, feel free to star the repo!
