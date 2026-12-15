# Portfolio Loss and Importance Sampling

**Carlos Gerardo Castillo Campos**  
Individual course project — Monte Carlo Simulations, Aarhus University  
October 2026

[Read the full report (PDF)](report.pdf) · [View the original Jupyter notebook](project.ipynb) · [View the project description (PDF)](MC_project_description.pdf)

## Overview

This project investigates the estimation of portfolio loss exceedance probabilities under Gaussian price changes and a quadratic loss function. It compares crude Monte Carlo with variance reduction methods in one- and two-dimensional settings, combining analytical derivations with reproducible numerical experiments.

## Methods

- Crude Monte Carlo and control variates.
- Importance sampling with alternative Gaussian proposal distributions.
- Cholesky factorisation and orthogonal diagonalisation for correlated Gaussian inputs.
- Exponential tilting of the Gaussian inputs and of the loss distribution.
- Comparison of estimator variance and computational cost.
- A proposed stratified sampling scheme (analytical discussion).

## Key findings

A central observation is that a shifted Gaussian proposal can appear highly efficient in finite simulations while missing rare, heavily weighted left-tail events. An analytical second-moment calculation revealed that the variance of the narrow shifted proposal exceeded that of crude Monte Carlo, motivating a wider proposal.

| Method / experiment | Reported result |
| --- | --- |
| One-dimensional exact exceedance probability | 0.0102700 |
| Wider shifted Gaussian proposal, one-dimensional model | 93.8% lower estimated variance than crude Monte Carlo |
| Gaussian mean shift, two-dimensional model | 0.1307 variance ratio relative to crude Monte Carlo |
| Exponential loss tilting, two-dimensional model | 0.0768 variance ratio relative to crude Monte Carlo (approximately 13-fold reduction) |
| Exponential loss tilting, two-dimensional model | 0.0833 variance-times-runtime ratio relative to crude Monte Carlo |

The two-dimensional comparison uses a fresh simulation sample after parameter selection. The runtime comparison excludes parameter-selection time; timings vary by machine. These results describe the models and experimental settings in the report, not a general performance guarantee.

## Repository contents

- [report.pdf](report.pdf): original submitted report, including derivations and numerical results.
- [project.ipynb](project.ipynb): original notebook with code and saved outputs.
- [requirements.txt](requirements.txt): Python dependencies for running the notebook.

## Reproducing the experiments

The notebook records Python 3.10.12 as its original environment. Create a virtual environment and install the dependencies:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m jupyter notebook project.ipynb
```

Select the Python kernel associated with the environment and run all cells in order. The notebook uses explicit random seeds and simulated data; no external dataset is needed. Dependency versions were not recorded in the original notebook, so exact numerical and timing reproducibility across environments is not guaranteed.

## Academic context

This is an undergraduate course project, not a peer-reviewed publication. The original notebook and report refer to the course supplementary notes by their printed page numbers. The course materials and assignment statement are not distributed in this repository.
