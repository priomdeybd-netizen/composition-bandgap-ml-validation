# Results

Raw outputs from the Colab runs (seed 42). One folder per notebook.

| Folder | Notebook | Main files |
|---|---|---|
| part1 | 01_Part1_baseline | cv_results.csv, leave_one_element_out.csv, conformal_*.csv, shap_importance.csv, error_by_anion.csv (note: the anion table is superseded by part2/error_by_family.csv; Ridge under random CV in cv_results.csv is a numerical artefact, fixed in Part 2) |
| part2 | 02_Part2_analysis | repeated_cv_raw.csv, random_vs_grouped_gap.csv, two_stage_comparison.csv, error_by_family.csv, error_by_gap_range.csv, loeo_with_ci.csv, grouped_permutation_importance.csv, conformal_* |
| part3 | 03_Part3_final_checks | audit_zero_gap_by_family.csv, audit_example_formulas.csv, two_stage_repeats_*.csv, learning_curve_*.csv |
| part4 | 04_Part4_label_robustness | robustness_*.csv (three data versions) |
| part5 | 05_Part5_strengthening | loeo_multiple_comparison.csv, applicability_domain*.csv/json, mondrian_*.csv, label_crosstab.csv |
| part6 | 06_Part6_matbench_official_folds | matbench_official_folds.csv, matbench_official_summary.csv |

`run_metadata*.json` in each folder records package versions.
