# MCWD-SNB: noise-budgeted channel dropout for multi-label networks

Code, protocol and results for the article

> Dzakiyullah, N. R., Burhanuddin, M. A., Raja Ikram, R. R., Pethuraj, M. S., Jaber, M. M., & Purbohadi, D. J.
> *Noise-Budgeted Channel Dropout for Multi-Label Networks: Theory and a Large-Scale Evaluation on Diabetes
> Complications and Comorbidities.* Submitted to Applied Soft Computing.

## What is here

| Folder / file | Content |
|---|---|
| `notebooks/01_Preprocessing_BRFSS.ipynb` | Builds the harmonised 2016–2025 BRFSS diabetes cohort from the raw CDC files (crosswalk, cohort rules, recoding) |
| `notebooks/02_MCWD_SNB_Experiments.ipynb` | All experiments E1–E11 (PyTorch). Contains the full `mcwd` package, one readable cell per module |
| `notebooks/03_Mathematical_Validation.ipynb` | Symbolic and numerical checks of every proposition and theorem (21 checks) |
| `notebooks/04_Descriptive_Analysis.ipynb` | Descriptive statistics of the cohort (Table 1, prevalence, co-occurrence) |
| `results/` | Raw results of the reported run (`results_v5_penuh`) and `RESULTS_V5.xlsx` with every table |
| `docs/PREREG_E7.md` | Protocol and success criterion of E7, written before the experiment |
| `requirements.txt` | Python packages |

The data are not stored here; they are archived separately (see *Data*).

## How to reproduce

1. Install Python 3.10–3.13 and the packages: `pip install -r requirements.txt`.
2. Download the dataset from Zenodo (DOI below) into a folder `Dataset/0. Final Dataset/`.
3. Open `notebooks/02_MCWD_SNB_Experiments.ipynb`, set `BASE` in *Langkah 0* to the folder that contains `Dataset/`,
   choose `MODE = "cepat"` (quick check, ~1 h) or `MODE = "penuh"` (full run, several hours on a laptop CPU), and run all
   cells. Every step resumes from its saved CSV files if interrupted.
4. The tables are written to `results_v5_<mode>/RESULTS_V5.xlsx`; E5–E11 write their own CSV files.

Benchmark datasets (emotions, scene, yeast, birds, enron, medical) are downloaded automatically from the Mulan repository.

## Method in one paragraph

A multi-label network `x → ReLU(W1 x) → dropout → sigmoid(W2 z)` shares one hidden layer among all labels. Standard dropout
penalises the output weights of label *j* in proportion to the curvature s_j(1 − s_j) of its loss, so rare labels are
regularized more weakly (Theorem 1). MCWD-SNB splits the hidden layer into K channels with their own rates and, after every
epoch, solves a small quadratic program that keeps the total dropout noise equal to standard dropout while moving the
per-label penalty towards a Fisher-calibrated target; a group-lasso step on W2 makes channels specialise by label.

## Data

Harmonised cohort (346,912 adults with diabetes, 31 inputs, 8 outcomes) and crosswalk:
【Zenodo DOI of the dataset】. Source data: CDC Behavioral Risk Factor Surveillance System,
https://www.cdc.gov/brfss/annual_data/annual_data.htm (public domain).

## Citation

See `CITATION.cff`. Code DOI: 【Zenodo DOI of this repository, created at the first release】.

## Licence

Code: MIT (see `LICENSE`). Results and documentation: CC BY 4.0.
