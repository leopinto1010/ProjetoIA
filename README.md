# Heart Rate–Based Health Alert Classification

An academic machine learning project exploring whether statistical features extracted from heart rate time series can help classify physiological alert patterns in the context of COVID-19 monitoring.

Developed as a group project for **SSC0630 — Artificial Intelligence** at the **University of São Paulo (USP)**.

## Overview

The project implements three classical supervised learning algorithms using physiological time series and associated alert labels:

- **K-Nearest Neighbors (KNN)** — patient-level binary classification.
- **Support Vector Machine (SVM)** — patient-level binary classification using a linear kernel.
- **Decision Tree** — daily classification of normal, warning and alert states.

The goal is to investigate feature engineering, model behavior, evaluation metrics and the challenges of learning from small and imbalanced physiological datasets.

## Dataset and methodology

The notebooks process recordings from 20 patients. CSV files contain heart rate and activity-related measurements, while JSON files provide dated alert signals.

### Patient-level classification (KNN and SVM)

1. Extract the mean and standard deviation of each patient's heart rate recordings.
2. Assign a binary alert label when at least five level-2 alerts occur within a seven-record window.
3. Split the dataset into 16 training patients and 4 test patients using stratified sampling.
4. Standardize the features using training-set statistics.
5. Train the classifiers and visualize their decision boundaries.

### Daily classification (Decision Tree)

1. Filter observations corresponding to rest (`ST_Value == 0`).
2. Aggregate daily heart rate measurements into four features:
   - Mean resting heart rate.
   - Heart rate standard deviation.
   - 90th percentile of heart rate.
   - Deviation from the mean resting heart rate of the first five days.
3. Merge features with the daily alert labels (0 = normal, 1 = warning, 2 = alert).
4. Build a consolidated dataset of 3,732 daily observations.
5. Train a class-weighted decision tree with a maximum depth of 4 and a stratified 80/20 record-level split.

## Experimental results

The following values come from the saved notebook outputs, not from a new benchmark.

| Model | Prediction task | Test observations | Accuracy |
| --- | --- | ---: | ---: |
| KNN (k = 3) | Binary, patient level | 4 patients | 75% |
| Linear SVM (C = 1.0) | Binary, patient level | 4 patients | 50% |
| Balanced Decision Tree | Three classes, daily level | 747 daily records | 43% |

The decision tree achieved a recall of 64% for the alert class and a macro-averaged F1-score of 0.31. Class weighting was used to address the imbalance between normal, warning and alert records.

These results are exploratory. The models do not all solve the same prediction task, and the KNN and SVM notebooks do not necessarily use identical test patients. Their accuracy scores should therefore not be treated as a direct ranking of model quality.

### Decision tree visualizations

**Confusion matrix**

![Decision tree confusion matrix](dados/matriz_confusao_arvore.png)

**Feature importance**

![Decision tree feature importance](dados/feature_importance_arvore.png)

## Technologies

- Python
- NumPy and pandas
- scikit-learn
- Matplotlib
- Jupyter Notebook
- CSV and JSON data processing

## Repository structure

| File / directory | Description |
| --- | --- |
| [knn.ipynb](knn.ipynb) | KNN training, evaluation and decision boundary visualization |
| [svm.ipynb](svm.ipynb) | Linear SVM, classification metrics and support vector visualization |
| [arvore.ipynb](arvore.ipynb) | Daily feature engineering, decision tree training and evaluation |
| `dados/` | Input data, consolidated dataset and exported visualizations |
| [Slides_CC0630.pptx](Slides_CC0630.pptx) | Academic presentation |

## Getting started

Install Python 3 and Git, then clone the repository:

```bash
git clone https://github.com/leopinto1010/ProjetoIA.git
cd ProjetoIA
python -m pip install numpy pandas scikit-learn matplotlib notebook
python -m notebook
```

Open the desired notebook and execute its cells in order from the repository root. The notebooks expect the input files in the `dados/` directory. The decision tree notebook generates its consolidated dataset and figures in that same directory.

## Limitations and future work

- Patient-level evaluation is based on only four held-out patients; larger cohorts and repeated validation are needed.
- The KNN split is not seeded, so results may vary between runs.
- The decision tree uses a record-level split, which can place observations from the same patient in both training and test sets. Patient-grouped validation is needed to evaluate generalization to unseen individuals.
- Daily classes are highly imbalanced, making accuracy alone insufficient.
- Full-record patient-level features and the initial five-day baseline require careful temporal validation before any prospective monitoring application.
- Alert-derived labels are not equivalent to confirmed COVID-19 diagnoses.

This repository is an educational experiment, not a clinically validated diagnostic or medical decision-support tool.

## Contributors

Developed collaboratively as part of the Artificial Intelligence course at USP. Original authorship and individual contributions are preserved in the [commit history](https://github.com/leopinto1010/ProjetoIA/commits/main/).

