# Neural Truss Lab V1

**Public Research Showcase · Independent Research & Development · Established 2026**

[![DOI 10.5281/zenodo.25334836](https://zenodo.org/badge/DOI/10.5281/zenodo.25334836.svg)](https://doi.org/10.5281/zenodo.25334836)

**Ahmed Ibrahim — Engineer & AI Developer**  
Founder & Project Lead · [ORCID 0009-0001-6111-4162](https://orcid.org/0009-0001-6111-4162)

[Read the official research report on Zenodo](https://zenodo.org/records/25334836) · [Download the PDF](https://zenodo.org/records/25334836/files/Neural_Truss_Lab_V1_Research_Report.pdf?download=1)

Neural Truss Lab investigates when machine learning helps engineers search for better structural designs. V1 combined a finite element (FEM) reference solver, a graph neural network (GNN), and controlled design-search comparisons on synthetic planar trusses.

**The key finding:** Neural screening found lighter designs when FEM calls were limited. FEM-only evolution won when search time was limited. A simple exact-mass ranking reproduced the neural selections in the tested fixed-FEM comparisons. The study shows why engineers should compare learned methods with inexpensive controls under the resource constraint that matters to them.

[Research results](#research-results) · [Technical overview](#technical-overview) · [Limitations](#limitations) · [Citation and contributions](#citation-and-contributions)

## Research results

![Minimum-mass comparison. At 360 FEM calls, neural screening retained 33.3% of starting mass versus 49.3% for FEM-only evolution. At 0.22 seconds, the medians were 86.3% and 75.5%, respectively.](assets/search-budget-comparison.png)

*Each comparison uses 30 matched seeds. Lower retained mass is better among designs that passed verification.*

The study ran **1,380 trials**, including planned controls, across **seven synthetic challenges** and **30 matched seeds per challenge**. A separate **60-trial** follow-up examined the exact-mass control. The table reports the minimum-mass result against FEM-only evolution.

| Budget or control | Recorded outcome |
| --- | --- |
| **360 search FEM calls** | Neural screening won **30 of 30** pairs. Median retained starting mass was **33.3%** with neural screening and **49.3%** with FEM-only evolution. |
| **0.22 s CPU-host search deadline** | FEM-only evolution won **30 of 30** pairs. Median retained starting mass was **75.5%** with FEM-only evolution and **86.3%** with neural screening. |
| **Exact-mass screening under fixed FEM calls** | Exact-mass and neural rankings led to the same selected designs in **90 of 90** checks. This includes **30** planned minimum-mass comparisons and **60** follow-up comparisons for single removal and uncertain loads. |

Matched methods started from the same scenario within each seed. The search deadline covered proposals, ranking, and FEM solves. Startup and the final verification were measured separately. An in-flight operation could finish after the deadline. Paired outcomes prioritize passing the final FEM check before comparing the objective.

On **96** graphs from two held-out synthetic mechanisms, the constitutive-force GNN achieved a pooled displacement MAE of **0.227 mm** compared with **0.282 mm** for a zero predictor. Its member-force MAE was **4.513 kN** compared with **4.225 kN** for zero. The search used a separate data-only model. In the fixed-FEM multiple-removal challenge, **17 of 30** neural-guided and **9 of 30** FEM-only selections failed the held-back checks. These are descriptive counts for the tested scenarios.

![Held-out prediction errors. The GNN and zero predictor had displacement MAEs of 0.227 and 0.282 mm and force MAEs of 4.513 and 4.225 kN.](assets/held-out-prediction.png)

### Archived comparison across challenges

![Original trial summary comparing neural guidance against FEM-only evolution and random search across seven challenges under FEM-call and wall-clock budgets.](assets/matched-seed-outcomes.png)

*Positive values favor neural guidance. Feasibility is checked first. The intervals summarize variation across matched seeds.*

### Structural optimization replay

[Watch the six-second minimum-mass replay](assets/minimum-mass-replay.mp4). This replay compares random search, FEM-only evolution, neural guidance, and exact-mass screening on one synthetic case. The animations interpolate between recorded FEM checkpoints. Open **View raw** if GitHub shows a file page.

## Technical overview

- **Computational mechanics.** A planar, linear-elastic FEM solver provides displacements, axial forces, stresses, and reactions. Analytical checks and equilibrium tests were used to validate it.
- **Graph learning.** Graphs represent joints and members. The model predicts nodal displacements and signed axial forces. Frozen evaluation compared the predictions with simple baselines under a change in structural mechanism.
- **Search and verification.** The study separated proposal ranking from FEM scoring. Final FEM checks exposed failures under sampled load and member-removal scenarios.

![High-level architecture. Synthetic trusses pass through a FEM reference for graph-model evaluation. In the search path, proposals pass through screening, FEM scoring, and held-back verification.](assets/high-level-architecture.png)

![Concept illustration of three workbench views: FEM reference, GNN estimate, and error review.](assets/workbench-workflow.png)

*Workbench concept illustration. The symbols are generic. No application screenshot or run output is shown.*

## Limitations

The results apply to the synthetic scenarios and CPU setup studied. The FEM model assumes static loads, pin joints, axial members, linear elasticity, and small displacements. Real design requires separate treatment of buckling, connection failure, nonlinear behavior, and code compliance. The learned force predictions and damage results do not support structural certification or a general neural speed or accuracy claim.

This showcase presents the method and aggregate findings. The research implementation, trained models, detailed datasets, and experiment records are kept private. The work is an internal research case study and has no peer-review or external replication claim.

## Citation and contributions

**Research report citation**

> Ibrahim, A. (2026). *Neural Truss Lab V1: Budget-Constrained Search for Planar Trusses* (Version 1.0.0). Zenodo. [https://doi.org/10.5281/zenodo.25334836](https://doi.org/10.5281/zenodo.25334836)

Ahmed Ibrahim founded and led Neural Truss Lab, set its research direction and experimental scope, and directed its presentation. Automated tools assisted with implementation, analysis, and documentation.

The paired-outcome chart and replay come from the Neural Truss Lab V1 project archive. The replay omits its internal case identifier.

**Copyright © 2026 Ahmed Ibrahim. All rights reserved** for original showcase material for which Ahmed Ibrahim holds the applicable rights. This showcase grants no additional reuse license.
