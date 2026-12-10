<img src="assets/readme.png" width="100%" alt="Pima SVM Analysis, presented at UMC Summit 2025. How the choice of cross-validation changes which SVM you pick. Grid search with KFold(10) selects a linear SVM, C=0.1: 72.1% accuracy, F1 0.57. With StratifiedKFold(3) it selects RBF, C=10, gamma=0.01: 75.3% accuracy, F1 0.60. Baseline: 64.9%. The RBF model still misses 25 of 54 diabetic patients, so it is not a diagnostic tool. Pipeline: 768 patients, 80/20 stratified split, median imputer, StandardScaler, SVC with GridSearchCV, metrics on 154 held-out patients. Limitations: zeros stand in for missing values, fold count and stratification changed together, single split. Team: Mauro Junior, Julio Franz, Pablo Souza, Victor Teixeira, Matheus Herique, Fabiano Menegidio." />

<p align="center">
  <a href="https://colab.research.google.com/github/mj01px/pima-svm-analysis/blob/main/SVC_DIABETES_CLASSIFICATION.ipynb">Open in Colab</a> ·
  <a href="./SVC_DIABETES_CLASSIFICATION.ipynb">Notebook</a> ·
  <a href="https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database">Dataset</a> ·
  <a href="https://www.linkedin.com/feed/update/urn:li:activity:7379939858934476800/">LinkedIn post</a>
</p>

<p align="center">
  <a href="https://github.com/mj01px">Mauro Junior</a> ·
  <a href="https://github.com/JulioFranz">Julio Franz</a> ·
  <a href="https://github.com/1pablex">Pablo Souza</a> ·
  <a href="https://github.com/VTNz19">Victor Teixeira</a> ·
  <a href="https://github.com/Zipl1n">Matheus Herique</a> ·
  <a href="https://github.com/fabianomenegidio">Fabiano Menegidio</a>
</p>

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook SVC_DIABETES_CLASSIFICATION.ipynb
```

`random_state` is fixed at 42, so the notebook reproduces the numbers above. The pinned versions in `requirements.txt` were checked against them.

## Dataset

[Pima Indians Diabetes Database](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database), originally from the National Institute of Diabetes and Digestive and Kidney Diseases and published on Kaggle by UCI Machine Learning under CC0 (public domain). It is included as `diabetes.csv`.

## License

[MIT](LICENSE). The dataset keeps its own CC0 license.
