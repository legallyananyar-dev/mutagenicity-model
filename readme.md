# amespk

Strain-resolved Ames mutagenicity and predicted pharmacokinetics for in vivo genotoxicity prediction.

## Status

Research prototype. Data curation and Stage 1 model development are in progress. Results are not yet final.

## What this repository does

This project tests two questions:

1. Does a model trained on all five Ames strain results recognise more true mutagens on structurally new chemicals than a model trained only on the Overall label, at the same false-alarm rate?
2. Does adding predicted pharmacokinetic parameters to structure and Ames probabilities improve prediction of in vivo micronucleus and carcinogenicity endpoints more than it improves in vitro DNA-damage controls?

## Study design

Stage 1 uses molecular fingerprints and chemical-cluster cross-validation to compare an Overall-only model with a strain-aware model.

Stage 2 compares three feature sets on identical chemicals and folds:

- A: chemical structure only
- B: chemical structure plus five Ames strain probabilities
- C: chemical structure plus Ames probabilities plus five PK predictions

SR-p53 and SR-ATAD5 are used as in vitro controls. A shuffled-PK model tests whether any observed gain is specific to real PK information.

## Data sources

- Ames benchmark dataset
- Tox21 SR-p53 and SR-ATAD5
- ISSMIC and OASIS in vivo micronucleus data
- TDC Carcinogens_Lagunin, subject to access
- PKSmart predictions for clearance, fraction unbound, Vdss, half-life and mean residence time

Raw data are not committed. See `data/README.md` for download instructions and licence terms.

## Installation

```bash
git clone https://github.com/<your-username>/amespk.git
cd amespk
pip install -e .
```

## Planned quick start

```bash
amespk audit --config configs/ames.yaml
amespk folds --config configs/ames.yaml
amespk train-stage1 --config configs/ames.yaml
amespk make-oof --config configs/ames.yaml
amespk train-stage2 --config configs/stage2.yaml
```

These commands are part of the target interface and may not all be implemented yet.

## Evaluation

Models are evaluated using sensitivity at fixed specificity, MCC, PR-AUC and 95% bootstrap confidence intervals. The primary comparison is the gain in sensitivity at matched specificity, not accuracy.

## What this repository does not claim

This is not the first multi-strain Ames model. Prior work has already trained models across Ames strains jointly. The contribution is a leakage-aware comparison, an in vivo PK increment test, and a reproducible open-source pipeline.

## Reproducibility

All split assignments, model configurations and evaluation scripts are versioned. Out-of-fold predictions are saved so Stage 2 never uses in-sample Ames predictions.

## Licence

Code is released under the MIT Licence. Datasets retain their original licences.

## Citation

Citation information will be added when the manuscript is available.

## Repository Structure

```text
amespk/
├── README.md
├── LICENSE
├── CITATION.cff
├── pyproject.toml
├── environment.yml
├── .gitignore
│
├── src/
│   └── amespk/
│       ├── __init__.py
│       ├── standardize.py
│       ├── features.py
│       ├── splits.py
│       ├── models.py
│       ├── stage1.py
│       ├── stage2.py
│       ├── pk.py
│       ├── evaluate.py
│       ├── stats.py
│       └── cli.py
│
├── scripts/
│   ├── download_data.py
│   ├── audit_ames.py
│   ├── make_folds.py
│   ├── train_stage1.py
│   ├── make_oof.py
│   ├── train_stage2.py
│   └── make_figures.py
│
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_stage1_baseline.ipynb
│   ├── 03_stage2_comparison.ipynb
│   └── 04_final_figures.ipynb
│
├── configs/
│   ├── ames.yaml
│   ├── stage2.yaml
│   └── paths.example.yaml
│
├── data/
│   ├── raw/
│   │   └── .gitkeep
│   ├── interim/
│   │   └── .gitkeep
│   ├── processed/
│   │   └── .gitkeep
│   └── README.md
│
├── results/
│   ├── tables/
│   └── figures/
│
├── tests/
│   ├── test_standardize.py
│   ├── test_splits.py
│   ├── test_metrics.py
│   └── test_no_leakage.py
│
├── docs/
│   ├── data_dictionary.md
│   ├── methods.md
│   ├── decisions.md
│   └── data_sources.md
│
└── .github/
    └── workflows/
        └── tests.yml
```
