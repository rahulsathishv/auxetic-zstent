# Auxetic Z-Stent Simulation Framework

Parametric finite element simulation of Z-ring stent-grafts for 
thoracic aortic repair, using open-source tools.

## Project status

**Phase 1 — Baseline validation (in progress)**  
Reproducing the single-ring crimping validation of Ramella et al. 2022  
(*Annals of Biomedical Engineering*, DOI: 10.1007/s10439-022-03014-y)  
using Build123d (geometry), PrePoMax/CalculiX (FEA), and Python 
(post-processing).

## Scientific context

Conventional Z-ring stent-grafts exhibit a trade-off between radial 
force and peak crimp strain. This project first establishes a validated 
open-source simulation baseline (Ramella 2022), then proposes and 
evaluates a re-entrant auxetic Z-ring topology aimed at improving 
radial force per unit peak strain.

## Repository structure

    src/stentsim/
    ├── geometry/      # Parametric Build123d geometry generation
    ├── meshing/       # STEP export and mesh utilities
    └── postproc/      # CalculiX .frd parsing and curve comparison

    experiments/       # Jupyter notebooks (one per milestone)
    prepomax_projects/ # PrePoMax .pmx files and exported .inp decks
    data/ramella_2022/ # Digitized experimental curves from baseline paper
    tests/             # Unit tests

## Setup

    uv sync --dev

## Reference

Ramella, A. et al. (2022). Validation and Verification of High-Fidelity 
Simulations of Thoracic Stent-Graft Implantation. *Annals of Biomedical 
Engineering*, 50(12), 1941–1953.