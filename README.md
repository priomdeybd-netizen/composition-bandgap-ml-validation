# Composition-only ML of experimental band gaps: chemistry-aware validation, unseen-element extrapolation and calibrated uncertainty

Code, results and figures for the manuscript *"How Honest Are Composition-Only Machine-Learning Models of Band Gaps?"* by Priom Dey (Department of Chemistry, Shahjalal University of Science and Technology, Sylhet, Bangladesh).

[![DOI](https://zenodo.org/badge/1483246332.svg)](https://doi.org/10.5281/zenodo.24821476)

> Status: manuscript submitted/in preparation. Archived at https://doi.org/10.5281/zenodo.24821476 (all versions). Add the paper link here when available.

## What this repository contains
Six Google Colab notebooks that reproduce every number and figure in the manuscript, using the public Matbench dataset `matbench_expt_gap` (4,604 compositions, experimental band gaps) and 132 Magpie composition features.

| Notebook | Purpose | Run in Colab |
|---|---|---|
| `01_Part1_baseline_colab.ipynb` | Data checks, random vs grouped CV, leave-element-out, conformal, SHAP | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/01_Part1_baseline_colab.ipynb) |
| `02_Part2_analysis_colab.ipynb` | Repeated CV, two-stage model, error analysis, unseen-element CIs, permutation importance, adaptive conformal | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/02_Part2_analysis_colab.ipynb) |
| `03_Part3_final_checks_colab.ipynb` | Zero-gap audit, two-stage repeats, learning curve | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/03_Part3_final_checks_colab.ipynb) |
| `04_Part4_label_robustness_colab.ipynb` | Robustness to the gap = 0 label (three data versions) | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/04_Part4_label_robustness_colab.ipynb) |
| `05_Part5_strengthening_colab.ipynb` | Holm/BH correction, applicability-domain test, Mondrian conformal, label cross-check | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/05_Part5_strengthening_colab.ipynb) |
| `06_Part6_matbench_official_folds_colab.ipynb` | Official Matbench folds | [Open](https://colab.research.google.com/github/USERNAME/composition-bandgap-ml-validation/blob/main/notebooks/06_Part6_matbench_official_folds_colab.ipynb) |

The Colab links use the repository's GitHub username; replace `USERNAME` if it is still present.

## How to run
1. Open a notebook in Google Colab (free CPU is enough). Colab needs internet access to download the data.
2. Runtime > Run all. Each notebook ends by downloading a zip of its outputs. Approximate time: 10-30 minutes per notebook.
3. If a NumPy/binary-compatibility error appears after the install cell, use Runtime > Restart session and run all again.
4. Notebook 06: run cells 1 and 2, restart the session, then run the rest.

Fixed seed 42. Package versions used (from `results/*/run_metadata*.json`): scikit-learn 1.6.1, matminer 0.10.1, pymatgen 2026.10.24, numpy 2.4.6, pandas 2.2.3, scipy 1.18.1, matbench 0.6 (see `requirements.txt`).

## Main results (all from the runs stored in `results/`)
- Mean predictor MAE 1.144 eV; HistGB with Magpie features: 0.432 eV under chemistry-grouped CV.
- Grouped CV was worse than random CV in all five repeats: +3.6% (HistGB), +6.3% (ExtraTrees), +0.9% (clipped ridge). The same direction held in all three data versions.
- Removing an element from training raised error significantly for 19 of 24 elements (15 after Holm correction). Ten elements stayed significant after Holm and in both reduced data versions: Bi, Cu, Ga, In, Mo, Pb, Sb, Sn, V, Zn.
- A soft-gate two-stage (zero-gap / non-zero-gap) model lowered MAE from 0.432 to 0.377 eV and RMSE from 0.806 to 0.792 eV (better in 5/5 repeats). Hard gates lowered MAE more but raised RMSE.
- Conformal intervals (90% target): marginal coverage 0.905; wide-gap compounds are undercovered (coverage above 4 eV: 0.466 standard, 0.738 Mondrian, 0.785 normalised).
- Distance from the training set did not explain the element penalties (Spearman 0.06, 95% CI -0.37 to 0.51, n = 24).
- Official Matbench folds: HistGB + Magpie 0.417 eV; the mean predictor reproduces the leaderboard Dummy value (1.1435 eV), confirming the splits. No state-of-the-art claim is made.

## Known issues and limits
- 54.9% of oxides and 67.0% of fluorides carry a gap of exactly 0 eV in the dataset, including compositions not obviously metallic. The zero label should not be read as proof of metallicity (see notebook 03 and the manuscript).
- Notebook 01 is the first-pass analysis. In its outputs, Ridge under random CV is a numerical artefact and the "anion family" table mislabels intermetallics; both are corrected in notebook 02 (`results/part2`).
- Conformal and permutation-importance analyses were run on the full data only. The hard-gate threshold was examined on the evaluation folds. Official-fold results use one untuned model.
- Element-level conclusions for some elements (for example Ti) weaken when zero-gap entries are removed.

## Data
No data is stored in this repository; see `data/README.md`.

## Use of generative AI
Claude (Anthropic; model Claude Sonnet 5.5, via the claude.ai web interface, December 2026) was used to help plan the study design and analyses, to write and revise the Python analysis code and figures, to cross-check reported numbers against the result files, and to draft and revise the manuscript text. The author ran the notebooks, edited and revised the drafts, reviewed the final manuscript, and takes full responsibility for its content. No AI tool is listed as an author.

## Citation
See `CITATION.cff` (Zenodo DOI 10.5281/zenodo.24821476, all versions). Please also cite Matbench (Dunn et al., npj Comput. Mater. 2020) and the original experimental band-gap source (Zhuo et al., J. Phys. Chem. Lett. 2018).

## Licence
Code: MIT (see `LICENSE`). The dataset is not redistributed here and keeps its original terms.

## Contact
Priom Dey, Department of Chemistry, Shahjalal University of Science and Technology. Email: 2023131044@student.sust.edu.ac.bd.
