# Robust and Explainable AI for Phishing Detection Under Adversarial Evasion

**Research project | URL-based phishing detection | Robustness evaluation | Explainable ML**

**Paper / preprint:** [ paper ](https://drive.google.com/file/d/1_H2x7OwMk-jAHXm-RI8_CGAM1Um5kvsX/view?usp=sharing)  
**Dataset:** PhiUSIIL Phishing URL Dataset  
**Primary language:** Python  
**Models:** Logistic Regression, Random Forest, XGBoost, Multi-Layer Perceptron (MLP)

---

## Overview

High-performing phishing-URL classifiers can still be sensitive to small changes in URL strings. A detector trained on a static benchmark may rely heavily on lexical patterns that can change when a URL is padded, simplified or edited.

This project investigates the robustness and explanation stability of machine-learning-based phishing URL detectors under **controlled, offline URL-string perturbations**.

Using the PhiUSIIL dataset, the pipeline:

1. Cleans URL records and creates train, validation and test splits grouped by registered domain.
2. Extracts lexical features from URL strings only.
3. Trains and evaluates four machine-learning model families.
4. Applies targeted URL perturbations and matched random-control perturbations to test examples.
5. Measures classification degradation and phishing evasion using attack success rate (ASR).
6. Uses SHAP to inspect feature importance and compare explanation stability for predictions that flip versus predictions that remain unchanged.

All perturbations are applied to strings in local datasets. The project does **not** resolve, visit, crawl or deploy perturbed URLs. It does not establish that a modified URL leads to a working phishing page. The experiments measure model sensitivity to controlled input changes, not real-world attack success.

## Research questions

- How do lexical phishing detectors respond to controlled changes to URL paths, subdomains and characters?
- Do targeted, benign-looking edits affect model behaviour differently from matched random controls?
- How does phishing recall change as perturbation severity increases?
- What fraction of phishing URLs correctly detected in the clean condition are classified as benign after perturbation?
- Are SHAP explanations less stable for samples whose predictions flip than for samples whose predictions remain unchanged?

## Dataset and split strategy

The project uses the **PhiUSIIL Phishing URL Dataset**. The pipeline reads the URL and label columns and intentionally excludes the dataset's other HTML-derived attributes. Labels are remapped so that:

- `1` = phishing
- `0` = legitimate / benign

Data cleaning removes records with missing URL or label values, URLs longer than 2,000 characters, exact duplicate URLs and URLs for which a registered domain cannot be parsed.

The saved dataset split is:

| Split | URLs | Phishing | Benign |
|---|---:|---:|---:|
| Train | 165,106 | 70,782 | 94,324 |
| Validation | 33,417 | 13,326 | 20,091 |
| Test | 36,233 | 15,798 | 20,435 |
| **Total** | **234,756** | **109,906** | **124,850** |

Splits use a **70/15/15 domain-grouped strategy** with seed `42`. Grouping by registered domain prevents the same registered domain from appearing across training, validation and test sets, reducing domain-level leakage.

## Feature engineering

The feature extractor in `src/features.py` computes **28 lexical features** directly from each URL string. Feature groups include:

- URL, host, path and query lengths.
- Counts of punctuation characters, separators and digits.
- Host dots, hyphens and digits.
- Number of subdomains and path depth.
- IP-address and port indicators.
- HTTPS indicator.
- Digit and letter ratios.
- Host-character entropy.
- Counts of suspicious URL keywords.
- A TLD-frequency feature fitted using the training split only.

The same feature extraction function and training-derived TLD mapping are used for clean and perturbed URLs. This keeps the feature representation consistent across evaluation conditions.

## Models

Four model families are implemented:

| Model | Implementation |
|---|---|
| Logistic Regression | scikit-learn |
| Random Forest | scikit-learn |
| XGBoost | XGBoost |
| MLP | scikit-learn `MLPClassifier` |

Models are wrapped in a `StandardScaler` + classifier pipeline and trained with seeds `0`, `1` and `2`. Random Forest and XGBoost hyperparameters are tuned using randomized search: training data is used for fitting and validation data for model selection. The test set is not used for hyperparameter selection.

The binary decision threshold is fixed at **0.5** throughout the baseline and robustness evaluations.

## Controlled perturbation design

The perturbation module creates deterministic, string-level edits. The same seed and input produce the same perturbation.

### Targeted perturbations

| Family | Operation | Severity settings |
|---|---|---|
| Path padding | Appends benign-looking path tokens | 1, 3 or 6 tokens |
| Subdomain padding | Prepends additional subdomain labels | 1, 2 or 4 labels |
| Character edits | Applies look-alike substitutions and/or hyphen insertions to eligible host/path characters | 10%, 20% or 40% |
| Path stripping | Removes query/fragment information, reduces the path, or removes it | Levels 1, 2 or 3 |

### Matched random controls

Three control families are also implemented:

- `control_path`
- `control_subdomain`
- `control_char`

These replace targeted tokens or character edits with random lowercase-letter changes designed to match the corresponding targeted perturbation's length change. They provide a comparison for whether the specific targeted edit pattern behaves differently from a less meaningful string alteration.

The perturbation code operates on URL strings only. It does not test DNS resolution, page availability or whether a modified URL is usable by an attacker.

## Evaluation methodology

The clean test set and each perturbed test set are featurized using the same feature extractor and TLD mapping. Every saved model is evaluated at the fixed threshold of `0.5`.

### Metrics

| Metric | Meaning |
|---|---|
| Accuracy | Overall fraction of correctly classified URLs |
| Precision | Fraction of predicted phishing URLs that are phishing |
| Recall | Fraction of phishing URLs detected |
| F1 | Harmonic mean of precision and recall |
| ROC-AUC | Ranking quality across classification thresholds |
| FPR | Fraction of benign URLs incorrectly classified as phishing |
| ASR | Among phishing URLs correctly detected in the clean condition, fraction classified as benign after perturbation |

For this project, ASR is calculated as:

\[
ASR =
\frac{\#\{\text{clean-correct phishing URLs predicted benign after perturbation}\}}
{\#\{\text{phishing URLs correctly detected in the clean condition}\}}
\]

This is an offline model-evasion metric. It should not be interpreted as the success rate of real phishing campaigns.

## Explainability and SHAP stability

The explainability pipeline uses SHAP to:

- Estimate global feature importance for Logistic Regression, Random Forest and XGBoost.
- Generate top-feature importance plots.
- Compare explanations for clean and perturbed versions of selected test examples.
- Compare samples whose predictions flip with samples whose predictions remain unchanged.

Explanation similarity is measured using:

- **Spearman rank correlation** between feature-attribution vectors.
- **Top-5 Jaccard overlap** between the sets of five most influential features.

The stability analysis samples up to 1,000 flipped and 1,000 non-flipped examples for the selected model, perturbation family and severity. Statistical analysis includes bootstrap confidence intervals, Mann–Whitney U tests and Holm correction for multiple comparisons. An HTTPS-only follow-up analysis is also included to examine a potential confounding effect.

## Results

### Clean-test baseline

The committed `results/baseline_summary.csv` reports mean performance across three seeds. Selected results:

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.9877 | 0.9997 | 0.9721 | 0.9857 | 0.9964 | 0.9969 |
| Random Forest | 0.9909 | 0.9994 | 0.9797 | 0.9895 | 0.9980 | 0.9983 |
| XGBoost | 0.9916 | 0.9998 | 0.9809 | 0.9903 | 0.9987 | 0.9989 |
| MLP | 0.9906 | 0.9994 | 0.9787 | 0.9890 | 0.9980 | 0.9982 |

Values are rounded from the saved baseline summary. The clean metrics are strong, which motivates testing whether performance remains reliable when URL strings change.

### Robustness snapshot

The following values are from `results/robustness_table.csv` and show recall and ASR at the maximum tested severity for each targeted perturbation family.

| Model | Perturbation | Max severity | Recall | ASR |
|---|---|---:|---:|---:|
| Logistic Regression | Path strip | 3 | 0.708 | 0.271 |
| Random Forest | Path strip | 3 | 0.820 | 0.163 |
| XGBoost | Path strip | 3 | 0.828 | 0.156 |
| MLP | Path strip | 3 | 0.811 | 0.172 |
| Logistic Regression | Path padding | 6 | 1.000 | 0.000 |
| Random Forest | Path padding | 6 | 1.000 | 0.000 |
| XGBoost | Path padding | 6 | 1.000 | 0.000 |
| MLP | Path padding | 6 | 1.000 | 0.000 |

The saved results show that perturbation effects depend on the perturbation family. In particular, path stripping causes a substantial recall reduction and non-zero evasion rates at its highest tested level, while path padding does not cause phishing evasion at the reported maximum severity. These findings describe this dataset, feature set and experimental perturbation design; they should not be generalized to all phishing detectors.

### Explainability stability snapshot

The saved SHAP stability analysis compares flipped and non-flipped samples for Random Forest and XGBoost under path stripping. For example, at severity 3, the mean Spearman correlation is lower for flipped samples than non-flipped samples:

| Model | Mean Spearman: flipped | Mean Spearman: non-flipped |
|---|---:|---:|
| Random Forest | 0.3675 | 0.4530 |
| XGBoost | 0.3536 | 0.4369 |

The HTTPS-only follow-up analysis is also available in `results/xai_stats_https_only.csv`. Top-5 Jaccard results are included in the same files; they should be interpreted separately from rank correlation because the two measures capture different aspects of explanation similarity.

## Figures

Generated figures are stored in `figures/`:

| File | Description |
|---|---|
| `roc_clean.png` | ROC curves on the clean test set |
| `pr_clean.png` | Precision-recall curves on the clean test set |
| `rob_evasion.png` / `.pdf` | Evasion robustness visualisation |
| `rob_false_alarm.png` / `.pdf` | False-alarm robustness visualisation |
| `rob_heatmap.png` / `.pdf` | Robustness comparison heatmap |
| `shap_top10_rf.png` | Top SHAP features for Random Forest |
| `shap_top10_xgb.png` | Top SHAP features for XGBoost |

## Repository structure

```text
phish-robustness/
├── configs/
│   └── config.yaml               # Seeds, paths, split and perturbation settings
├── data/
│   ├── raw/                      # Source dataset
│   └── processed/                # Splits, features and perturbed feature sets
├── figures/                      # ROC, PR, robustness and SHAP figures
├── models/                       # Feature-column metadata and local model files
├── notebooks/
│   └── 00_colab_setup.ipynb      # Google Colab setup notebook
├── paper/                        # Paper materials
├── results/                      # Metrics, tables, predictions and analysis outputs
├── src/
│   ├── data_prep.py              # Cleaning and domain-grouped splitting
│   ├── features.py               # URL lexical feature extraction
│   ├── tune.py                   # Validation-based hyperparameter search
│   ├── train.py                  # Model training and clean baseline evaluation
│   ├── perturb.py                # Deterministic URL perturbation functions
│   ├── evaluate_robustness.py    # Perturbed data generation and evaluation
│   ├── explain.py                # SHAP importance and explanation stability
│   ├── stats.py                  # Statistical analysis
│   ├── stats_https.py            # HTTPS-only follow-up analysis
│   ├── xai_checks.py             # Additional explanation checks
│   └── xai_extra.py              # Additional SHAP analysis
├── tests/
│   └── test_perturb.py           # Perturbation unit tests
├── Makefile
├── requirements.txt
└── README.md
```

## Setup

The project was developed for Python 3.11 or later.

```bash
git clone <YOUR_REPOSITORY_URL>
cd phish-robustness

python -m venv .venv

# Linux / macOS
source .venv/bin/activate

# Windows PowerShell
# .venv\Scripts\Activate.ps1

pip install --upgrade pip
pip install -r requirements.txt
```

The repository uses Parquet files through `pyarrow`, scikit-learn pipelines, XGBoost and SHAP. The raw PhiUSIIL dataset should be placed at `data/raw/phiusiil.csv` if it is not already present. Check the dataset provider's current terms and citation requirements before redistributing the data.

## Reproducing the experiments

Run commands from the repository root.

### 1. Prepare data

```bash
python src/data_prep.py
python src/features.py
```

This creates the cleaned domain-grouped split and lexical feature tables.

### 2. Tune and train models

```bash
python src/tune.py
python src/train.py
```

Hyperparameter search uses training data for fitting and validation data for selection. Training then fits the configured models across seeds `0`, `1` and `2`, and writes baseline metrics and ROC/PR plots.

To train using default rather than saved tuned hyperparameters:

```bash
python src/train.py --defaults
```

To train only selected models:

```bash
python src/train.py --models lr,rf
```

### 3. Generate perturbed data and evaluate robustness

```bash
python src/evaluate_robustness.py all
```

Or run the two stages separately:

```bash
python src/evaluate_robustness.py generate
python src/evaluate_robustness.py evaluate
```

The generation stage writes perturbed feature tables and perturbation statistics. The evaluation stage writes clean and perturbed metrics plus per-sample predictions.

### 4. Run explainability analysis

```bash
python src/explain.py global
python src/explain.py stability
```

The global step computes SHAP feature importance. The stability step compares explanations for selected path-stripping conditions.

### 5. Run the perturbation tests

```bash
pytest -q
```

The tests cover deterministic behaviour, supported perturbation families, URL parsing, severity behaviour and control-length matching.

> **Important:** The checked-in Makefile's `eval` target currently invokes `src/evaluate_robustness.py` without its required positional `step` argument. Use the explicit commands above, or update the Makefile target to `python src/evaluate_robustness.py all` before relying on `make all`. The `perturb` target also calls `src/perturb.py` directly, but that module exposes the perturbation function rather than a command-line pipeline. The supported data-generation command is `python src/evaluate_robustness.py generate`.

## Reproducibility notes

- Global experiment seed: `42`.
- Model seeds: `0`, `1`, `2`.
- Decision threshold: `0.5`.
- Data splits are grouped by registered domain.
- TLD frequency mapping is fitted on training data.
- Hyperparameter search uses the validation split, not the test split.
- Perturbations are deterministic for a given URL, family, severity and seed.
- Perturbed URLs are passed through the same feature extractor as clean URLs.

Model artifacts and some intermediate data files may be excluded from version control. Re-running the pipeline requires the source dataset and the intermediate outputs generated by preceding stages.

## Limitations and responsible use

- The study uses one dataset and lexical URL features; it does not include page content, WHOIS, DNS or network telemetry.
- Synthetic string perturbations do not verify that a resulting URL resolves or hosts a functioning page.
- Results may not transfer to other datasets, model families, languages or real-world threat distributions.
- A high clean-test score does not guarantee robustness to unseen evasion strategies.
- SHAP stability is evaluated on selected models and perturbation conditions, not every possible explanation method or attack.
- This is a defensive research and evaluation project. It is not a tool for generating, validating or deploying phishing URLs.

## Paper and citation

**Paper / preprint:** [paper URL](https://drive.google.com/file/d/1_H2x7OwMk-jAHXm-RI8_CGAM1Um5kvsX/view?usp=sharing)

Replace the placeholder with the public paper, preprint or project-report link when available. If the manuscript is not public, remove the link and use “Manuscript available upon request” only if that is accurate.

### Dataset reference

The project uses the PhiUSIIL Phishing URL Dataset. Verify the exact bibliographic details and dataset license on the UCI Machine Learning Repository before final publication or redistribution.



No license is currently specified in this repository. Add a `LICENSE` file if you intend to permit reuse, modification or redistribution of the code. Dataset redistribution is subject to the dataset provider's terms.
