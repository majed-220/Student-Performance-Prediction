# Secondary School Students’ Academic Performance Prediction

**MSC 520 – Artificial Intelligence | Decision Tree and Support Vector Machine**

## Overview

The project examines whether the availability of previous period grades (G1 and G2) improves final academic performance classification. Decision Tree (DT) and radial basis function Support Vector Machine (SVM) classifiers are compared using the UCI Portuguese-language student performance dataset. The outcome classes are Low (0–9), Medium (10–14), and High (15–20).

## Methodology

The 649 records are split into 519 training and 130 independent test records using stratified sampling (seed 42). Both models are evaluated with and without G1/G2 using identical partitions. Each model and scenario uses 24 hyperparameter configurations with five-fold stratified cross-validation on training records; macro F1 is the selection metric. Preprocessing is fitted within the training folds. The selected models are refitted on the training subset and evaluated on the held-out test subset. Uncertainty is estimated with 1,000 stratified paired bootstrap resamples.

## Main results

| Scenario | Model | Accuracy | Macro precision | Macro recall | Macro F1 |
|---|---|---:|---:|---:|---:|
| Without G1/G2 | DT | 46.15% | 44.16% | 51.71% | 44.48% |
| Without G1/G2 | SVM | 54.62% | 52.77% | 62.27% | 53.45% |
| With G1/G2 | DT | 88.46% | 86.76% | 84.16% | 85.38% |
| With G1/G2 | SVM | 86.15% | 85.19% | 81.58% | 83.25% |

Previous grades improve observed performance substantially. The paired bootstrap intervals do not establish clear superiority of one algorithm over the other. Results are limited to this dataset and split; no causal or enrollment-time prediction claim is made. The class imbalance and small subgroup counts also limit interpretation.

![Held-out test metrics](results/figures/03_test_comparison.png)

## Setup and execution

**Google Colab (recommended):** download or open [the notebook](notebooks/MSC520_POR_DT_SVM.ipynb) in Colab, choose a CPU runtime, run all cells sequentially, and upload `student-por.csv` when prompted. The final cell exports `MSC520_POR_Complete_Results.zip`. If notebook capture is unavailable, download the executed notebook manually.

**Local Jupyter:** the recorded run used Python 3.13.18; use an isolated environment with the recorded dependency versions. From the repository root:

```bash
python -m venv .venv
# Windows: .venv\Scripts\activate
# macOS/Linux: source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install jupyterlab
jupyter lab
```

Download the CSV according to [data/README.md](data/README.md), place it alongside the notebook, open the notebook in JupyterLab, and run all cells in order. Local execution creates the results ZIP in the working directory; Colab-specific downloads are not needed locally. A standard CPU is sufficient; no GPU or pretrained models are required.

## Repository contents

- `notebooks/` — complete implementation (notebook outputs cleared for sharing; computational code unchanged).
- `data/README.md` — dataset provenance, license, and access instructions.
- `results/figures/` — six figures in PNG and SVG.
- `results/tables/` — aggregate performance, cross-validation, confusion counts, uncertainty, feature importance, and subgroup analyses.
- `results/summary.json` — recorded execution summary.
- `report/` — technical report (PDF).
- `slides/` — presentation (PPTX).
- `requirements.txt` — package versions recorded in the experiment.
- `AI_USAGE.md` — assistance declaration and external resources.

Raw data, row-linked outputs, serialized models and captured cell outputs are not distributed. These can be regenerated privately by running the notebook. Do not publish individual student predictions or use this experimental system to deny educational opportunities.

## References

- Cortez, P. (2008). Student Performance. UCI Machine Learning Repository. https://doi.org/10.24432/C5TG7T
- Cortez, P., & Silva, A. (2008). Using Data Mining to Predict Secondary School Student Performance. https://hdl.handle.net/1822/8024
- Breiman, L., Friedman, J., Olshen, R., & Stone, C. (1984). Classification and Regression Trees. https://doi.org/10.1201/9781315139470
- Cortes, C., & Vapnik, V. (1995). Support-vector networks. https://doi.org/10.1007/BF00994018
- Scikit-learn documentation: https://scikit-learn.org/1.6/user_guide.html
- NumPy, pandas, Matplotlib, SciPy, joblib and threadpoolctl versions: [requirements.txt](requirements.txt).

See the technical report for further references and [AI_USAGE.md](AI_USAGE.md) for the declaration of assistance.
