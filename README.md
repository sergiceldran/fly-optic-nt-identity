# fly-optic-nt-identity

**Project question:** does the neurotransmitter (NT) predicted from electron microscopy in the FlyWire connectome (Eckstein et al. 2024) agree with the NT inferred from gene expression in the adult optic lobe scRNA-seq atlas (Özel et al. 2021)?

## Status
- Phase 0 (data feasibility): done.
- Phase 1 (scRNA-seq pipeline): next.

## Phase 0 in short
62 adult optic lobe cell types from the scRNA-seq atlas could be matched to FlyWire cell types (47 by name, 15 manually via Virtual Fly Brain). Of these, 16 are in the ground truth used to train the FlyWire neurotransmitter predictor, and all of them come from transcriptomic evidence. They are therefore expected to agree with the atlas and serve as a positive control. The remaining 46 types (45 excluding photoreceptors, whose transmitter, histamine, is not a predictor class) were not among the training labels and form the real test set.

## Repository structure
- `notebooks/`: analysis notebooks, run in order.
- `results/p0/`: phase 0 outputs (CSV).
- `data/`: raw data, not included (see `data/README.md`).

## How to reproduce
1. Download the data listed in `data/README.md`.
2. `conda env create -f environment.yml` and `conda activate fly-optic-nt`.
3. Run the notebooks in `notebooks/` in order: phase 0 step 1 (p0_s1*.ipynb), phase 0 step 2 (p0_s2*.ipynb),...

## Data sources
Özel et al. 2021 (Nature); FlyWire (Schlegel et al. 2024; Matsliah et al. 2024);
Eckstein et al. 2024 (Cell).