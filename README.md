<div align="center">

<br/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=30&pause=1000&color=F7931E&center=true&vCenter=true&width=600&lines=Pima+SVM+Analysis;Predict.+Tune.+Evaluate." alt="Typing SVG" />
</a>

<br/>

<p>
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=flat-square&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white"/>
  <img src="https://img.shields.io/badge/license-MIT-green?style=flat-square"/>
</p>

</div>

<br/>

---

## `~/about`

```python
pima_svm_analysis = {
    "type":     "Machine Learning Notebook",
    "stack":    ["Python", "scikit-learn", "pandas", "numpy", "seaborn", "matplotlib"],
    "model":    "Support Vector Machine (SVM)",
    "dataset":  "Pima Indians Diabetes Database — 768 patients",
    "goal":     "Predict diabetes (0/1) from clinical and biometric data",
    "authors":  ["Mauro Junior", "Julio Franz", "Pablo Souza",
                 "Victor Teixeira", "Matheus Herique", "Fabiano Menegidio"],
}
```

**Pima SVM Analysis** is a machine learning notebook that predicts diabetes among Pima Indian women using clinical and biometric data. It implements a complete ML workflow — from preprocessing and hyperparameter tuning to cross-validation and model export — focused on exploring how kernel choice, regularization, and validation strategy affect SVM performance.

---

## `~/methodology`

<table>
  <tr>
    <td valign="top" width="50%">
      <b>⚙️ Pipeline</b><br/><br/>
      <ul>
        <li>Median imputation for missing/zero values</li>
        <li><code>StandardScaler()</code> normalization</li>
        <li><code>class_weight="balanced"</code> for fairness</li>
        <li>GridSearchCV for hyperparameter tuning</li>
        <li>Model export with <code>.joblib</code></li>
      </ul>
    </td>
    <td valign="top" width="50%">
      <b>📊 Evaluation</b><br/><br/>
      <ul>
        <li><code>KFold(10)</code> — general estimation</li>
        <li><code>StratifiedKFold(3)</code> — preserves label ratio</li>
        <li>Accuracy, Precision, Recall, F1-score</li>
        <li>Confusion Matrix visualization</li>
        <li>Classification report → DataFrame export</li>
      </ul>
    </td>
  </tr>
</table>

**Tuned parameters:** kernel (`linear`, `rbf`, `poly`, `sigmoid`), C (regularization), gamma (kernel coefficient).

---

## `~/results`

<div align="center">

| Model / CV | Kernel | Accuracy | F1 | Recall | CV Type |
|---|---|---|---|---|---|
| SVM | RBF | ≈ 75.3% | 0.74 | 0.72 | KFold(10) |
| SVM | RBF | ≈ 72.0% | 0.71 | 0.68 | StratifiedKFold(3) |
| Fixed RBF (C=10, γ=0.01) | RBF | ≈ 76.4% | 0.75 | 0.73 | Hold-out |

</div>

**Top features:** Glucose · BMI · Age

**Key insights:**
- Stratified CV is essential for imbalanced medical data
- RBF kernel provides the best bias–variance balance
- Recall matters more than accuracy in healthcare contexts
- Feature scaling strongly improves SVM performance

---

## `~/getting-started`

### Run on Google Colab

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/mj01px/pima-svm-analysis/blob/main/pima_svm.ipynb)

### Run locally

```bash
git clone https://github.com/mj01px/pima-svm-analysis.git
cd pima-svm-analysis

# Setup
python -m venv venv
venv\Scripts\activate          # Windows
source venv/bin/activate       # Linux / macOS

pip install -r requirements.txt
jupyter notebook
```

### Dataset

Download from Kaggle and place `diabetes.csv` in the project root:

[Pima Indians Diabetes Database → Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)

---

## `~/stack`

<div align="center">

| Layer | Technologies |
|---|---|
| **Language** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| **ML** | ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![joblib](https://img.shields.io/badge/joblib-3776AB?style=flat-square&logo=python&logoColor=white) |
| **Data** | ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) |
| **Visualization** | ![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white) ![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white) |
| **Notebook** | ![Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat-square&logo=googlecolab&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white) |

</div>

---

## `~/poster`

<div align="center">
  <img width="600" alt="poster" src="https://github.com/user-attachments/assets/fbf4fb6f-0b20-4c5d-a7d3-1f5cd8b62220" />
</div>

---

<div align="center">
  <br/>
  <sub>
    Built by
    <a href="https://github.com/mj01px"><strong> Mauro Junior</strong></a>,
    <a href="https://github.com/JulioFranz"><strong>Julio Franz</strong></a>,
    <strong>Pablo Souza</strong>,
    <strong>Victor Teixeira</strong>,
    <strong>Matheus Herique</strong>
    &amp;
    <a href="https://github.com/fabianomenegidio"><strong>Fabiano Menegidio</strong></a>,
    &nbsp;·&nbsp;
    <a href="https://www.linkedin.com/feed/update/urn:li:activity:7379939858934476800/">LinkedIn</a>
  </sub>
  <br/><br/>
</div>

  <sub>
  </sub>
