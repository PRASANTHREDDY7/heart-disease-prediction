# ❤️ Heart Disease Prediction

Predicts whether a patient has heart disease from 11 clinical measurements (age, blood pressure, cholesterol, ECG, exercise test results).

## 📊 Data

- **918 patients**, 11 features + target (`heart.csv`)
- Target: `HeartDisease` (508 yes, 410 no), fairly balanced
- Numeric: age, resting BP, cholesterol, max heart rate, oldpeak
- Categorical: sex, chest pain type, resting ECG, exercise angina, ST slope

## 🧹 Data quality fix

The dataset had no missing values, but **172 patients had cholesterol = 0** (resting BP = 0 also appeared), which is impossible for a living person. These were really **missing values stored as 0**.

They were replaced with the mean of the valid values. Without this fix, the model would learn that "cholesterol 0" means something.

Then: one-hot encoding for categories, 75/25 train/test split, standard scaling.

## 🔍 EDA

- Box plots of cholesterol and max heart rate by diagnosis
- Count plots of every categorical feature split by diagnosis (chest pain type, exercise angina and ST slope differ clearly between groups)
- IQR outlier check: resting BP (28) and cholesterol (183, mostly the zeros)

## 🏆 Results: Logistic Regression (test set, 230 patients)

| Metric | Result |
|---|---|
| Accuracy | **86.5%** |
| Precision (disease) | 0.90 |
| Recall (disease) | 0.86 |
| F1 (disease) | 0.88 |

Confusion matrix:

| | Predicted no | Predicted yes |
|---|---|---|
| **Actually no** | 86 | 12 |
| **Actually yes** | 19 | 113 |

**Why recall matters here:** the 19 false negatives are sick patients the model missed. In a medical setting, missing a sick patient is worse than a false alarm, so the next step would be to raise recall (lower the decision threshold, or try tree models).

## 🧰 Tech stack

Python · pandas · scikit-learn · matplotlib · seaborn

## 🚀 Run

```bash
pip install -r requirements.txt
jupyter notebook model.ipynb
```
