# Proper Orthogonal Decomposition

**Darryl Brown | Engineering Physics, Tecnológico de Costa Rica**

## Overview

Snapshot-based decomposition of a sinusoidal traveling wave using a Gram matrix, eigendecomposition and two-mode reconstruction.

## Getting started

Clone this repository and run:

```bash
python -m pip install -r requirements.txt
jupyter notebook notebooks/project.ipynb
```

[Open the academic notebook](notebooks/project.ipynb). Original cell source is preserved; cached outputs and platform metadata were removed. Run cells in order; interactive inputs or widgets may be required. Dependencies are unpinned and not yet validated.

## Technical review and limitations

Eigenvectors are indexed by rows rather than columns; eigenvalues are not explicitly sorted. Relative error is unstable near zeros. A traveling sinusoid has rank at most two; validate reconstruction using SVD and relative Frobenius norm.

This academic notebook has received a preliminary source review, but has not been executed or independently validated for this release.

[Author profile](https://github.com/darryl-brapa) · [Original portfolio](https://drive.google.com/drive/folders/1vthIRYNlqYG0z2O9dUxXrM33D2x9GMQ6?usp=sharing)
