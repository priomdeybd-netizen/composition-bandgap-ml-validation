# Data

No data files are stored in this repository.

Each notebook downloads the `matbench_expt_gap` dataset (4,604 compositions with experimental band gaps) at run time through `matminer.datasets.load_dataset("matbench_expt_gap")`. Part 5 also loads `matbench_expt_is_metal`, and Part 6 uses the `matbench` package for the official folds.

Source: the Matbench benchmark (retrieved from the supplementary information of Zhuo, Mansouri Tehrani and Brgoch, J. Phys. Chem. Lett. 2018). Please cite the original sources and check their licence terms before redistributing the data.
