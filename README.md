# Deep Learning for PDEs in Engineering Physics

**Rémy Tribout** — Student ID: 03813035

Course project for *Deep Learning for PDEs in Engineering Physics* (TUM, School of Engineering and Design).

## Overview

Four deep learning approaches applied to different PDE problems:

- **Problem A** — Inverse VPINN: recovering the spatially varying Young's modulus $k(x)$ of a rod from noisy, sparse displacement observations.
- **Problem B** — Deep Ritz Method: solving a 2D Darcy pressure equation with a discontinuous permeability field.
- **Problem C** — Fourier Neural Operator (FNO): learning the solution operator of a steady heat conduction equation from FEM data.
- **Problem D** — Physics-Informed Neural Operator (PINO): semi-supervised operator learning for the viscous Burgers' equation, combining labeled data with a PDE-residual loss.

## Contents

- `Problem_A_Remy_Tribout.ipynb` — VPINN inverse problem
- `Problem_B_Remy_Tribout.ipynb` — Deep Ritz Method
- `Problem_C_Remy_Tribout.ipynb` — FNO
- `Problem_D_Remy_Tribout.ipynb` — PINO
- `Deep_Learning_PDEs_Report_Remy_Tribout.pdf` — full report
