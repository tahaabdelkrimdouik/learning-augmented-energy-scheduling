# Learning-augmented energy minimization (M1 research project)

M1 research project (TER) at Université Paris-Saclay, 2026. We studied how machine-learned predictions of future workload can cut the energy a processor spends on scheduling, and what happens when those predictions are wrong.

The code starts from the reference implementation of LAS (Learning-Augmented Scheduling) from *Learning Augmented Energy Minimization via Speed Scaling* (Bamas, Maggiori, Rohwedder, Svensson, NeurIPS 2020), published at [andreasr27/LAS](https://github.com/andreasr27/LAS). The original algorithms and notebooks are theirs; see the license and history.

## What we added

- Dynamic trust filter: `apply_dynamic_confidence` blends the predicted workload with a safe fallback. A trust level drops when recent predictions miss reality by more than a tolerance and slowly regains when they are accurate again (parameters: `window`, `drop`, `regain`, `min_trust`, `tolerance_ratio`). LAS then runs on the filtered prediction.
- 30-day evaluation on real data: `run_brightkite_30days_stats.py` compares plain LAS with LAS plus the trust filter on the Brightkite check-in dataset, against the offline optimum, Average Rate and Optimal Online baselines. It reports means, standard deviations and a paired Wilcoxon test.
- Hyperparameter search: `run_hyperparameter_grid.py` tests combinations of `drop`, `regain` and `window` on an adversarial scenario.
- Noise robustness: the introduction notebook now runs 30 trials per noise level and plots the competitive ratio with error bars.

## Results

![Crash tests](Crash_Tests_Results_Corrected.svg)

Results on the real dataset over 15 days:

![Real data, 15 days](final_real_plot_15_jours.svg)

## Repository layout

| File | Content |
| --- | --- |
| `scheduling_algorithms.py` | LAS, Optimal Online, Average Rate, BKP and offline optimum (original code) |
| `scheduling_functions.py` | Energy computation and helpers (original code) |
| `Fast_Introduction.ipynb` | Walkthrough of the algorithms, plus our noise experiments |
| `Real_Data_alltogether.ipynb` | Brightkite experiments, including the trust filter |
| `Artificial_Data_alltogether.ipynb`, `Alpha_parameter_experiments.ipynb` | Experiments from the original paper |
| `run_brightkite_30days_stats.py` | 30-day evaluation with statistical tests |
| `run_hyperparameter_grid.py` | Grid search over the trust filter parameters |

## How to run

```bash
pip install -r requirements.txt
```

Download `loc-brightkite_totalCheckins.txt` from [SNAP](https://snap.stanford.edu/data/loc-Brightkite.html) and place it at the repository root (it is not committed because of its size). Then:

```bash
python run_brightkite_30days_stats.py > results_30days.txt
python run_hyperparameter_grid.py > results_hyperparam.txt
```

The real-data notebook can take more than an hour.

## Authors

Taha Abdelkrim Douik and Amine Menadi (M1, Université Paris-Saclay). Original LAS code by the paper's authors.

Stack: Python, NumPy, Matplotlib, Jupyter.
