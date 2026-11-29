<div align="center">

<img src="assets/banner.svg" alt="Pima SVM Analysis: how cross-validation changes which SVM you pick" width="100%">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square)
[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mj01px/pima-svm-analysis/blob/main/SVC_DIABETES_CLASSIFICATION.ipynb)

</div>

A study notebook that predicts diabetes in Pima Indian women from 8 clinical measurements, using a Support Vector Machine. The point is not only the score: it is to show **how the cross-validation strategy changes the hyperparameters that grid search selects**.

<p align="center">
  <a href="#results">Results</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#limitations-and-next-steps">Limitations</a> ·
  <a href="#team">Team</a>
</p>

## Results

Same pipeline, same grid, same 614 training rows. Only the validation strategy differs. Scores below are on the 154 held out rows.

| Grid search with | Selected model | Accuracy | Precision | Recall | F1 |
|---|---|---|---|---|---|
| `KFold(10)` | linear, C=0.1 | 72.1% | 0.62 | 0.52 | 0.57 |
| `StratifiedKFold(3)` | **RBF, C=10, γ=0.01** | **75.3%** | **0.69** | **0.54** | **0.60** |
| Baseline: always "non diabetic" | none | 64.9% | n/a | 0.00 | 0.00 |

Precision, recall and F1 refer to the diabetic class.

### Confusion matrix (RBF)

| | Predicted non diabetic | Predicted diabetic |
|---|---|---|
| **Actual non diabetic** | ✓ 87 | 13 |
| **Actual diabetic** | **25 missed** | ✓ 29 |

> [!WARNING]
> The model misses 25 of 54 diabetic patients. It is a learning exercise and must not be used for diagnosis.

## How it works

```mermaid
flowchart LR
    A[768 rows] --> B[80/20 stratified split] --> C[Median imputer] --> D[StandardScaler] --> E[SVC + GridSearchCV] --> F[Test metrics]
```

| Kernel | C | gamma |
|---|---|---|
| `linear` | 0.01, 0.1, 1, 10, 100 | n/a |
| `rbf` | 0.01, 0.1, 1, 10, 100 | scale, 0.01, 0.001 |
| `poly`, `sigmoid` | 0.01, 0.1, 1, 10, 100 | default |

Grid search optimizes accuracy. `random_state=42` is fixed for the split and both validation strategies.

## Dataset

[Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database), already included as `diabetes.csv`. 768 patients: 500 non diabetic, 268 diabetic.

**Features:** Pregnancies, Glucose, BloodPressure, SkinThickness, Insulin, BMI, DiabetesPedigreeFunction, Age.

## Run it

**Google Colab:** [open the notebook](https://colab.research.google.com/github/mj01px/pima-svm-analysis/blob/main/SVC_DIABETES_CLASSIFICATION.ipynb), then upload `diabetes.csv` in the Files panel.

**Locally:**

```bash
git clone https://github.com/mj01px/pima-svm-analysis.git
cd pima-svm-analysis

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install numpy pandas matplotlib scikit-learn jupyter
jupyter notebook SVC_DIABETES_CLASSIFICATION.ipynb
```

## Limitations and next steps

- Zeros stand for missing values (374 in Insulin, 227 in SkinThickness), but `SimpleImputer` only fills `NaN`, so they currently reach the model as real zeros.
- The two searches differ in both fold count and stratification, so the effect of each is not isolated.
- The comparison rests on a single train/test split; the gap between models is 5 patients out of 154.
- Next: try `class_weight="balanced"` and optimize for recall or F1.

## Poster

<div align="center">
  <img width="600" alt="Project poster" src="https://github.com/user-attachments/assets/fbf4fb6f-0b20-4c5d-a7d3-1f5cd8b62220">
</div>

## Team

[Mauro Junior](https://github.com/mj01px) ·
[Julio Franz](https://github.com/JulioFranz) ·
[Pablo Souza](https://github.com/1pablex) ·
[Victor Teixeira](https://github.com/VTNz19) ·
[Matheus Herique](https://github.com/Zipl1n) ·
[Fabiano Menegidio](https://github.com/fabianomenegidio)

[See the project on LinkedIn](https://www.linkedin.com/feed/update/urn:li:activity:7379939858934476800/)
