# Neural Truss Lab V1

**Public Research Showcase · Independent Research & Development · Established 2026**

**Ahmed Ibrahim — Engineer & AI Developer**  
Founder & Project Lead

Neural Truss Lab investigates when machine learning helps engineers search for better structural designs. V1 combined a finite element (FEM) reference solver, a graph neural network (GNN), and controlled design-search comparisons on synthetic planar trusses.

**The key finding:** Neural screening found lighter designs when FEM calls were limited. FEM-only evolution won when search time was limited. A simple exact-mass ranking reproduced the neural selections in the tested fixed-FEM comparisons. The study shows why engineers should compare learned methods with inexpensive controls under the resource constraint that matters to them.

[Research results](#research-results) · [Technical overview](#technical-overview) · [Limitations](#limitations) · [Citation and contributions](#citation-and-contributions)

## Research results

The study ran **1,380 trials**, including planned controls, across **seven synthetic challenges** and **30 matched seeds per challenge**. A separate **60-trial** follow-up examined the exact-mass control. The table reports the minimum-mass result against FEM-only evolution.

| Budget or control | Recorded outcome |
| --- | --- |
| **360 search FEM calls** | Neural screening won **30 of 30** pairs. Median retained starting mass was **33.3%** with neural screening and **49.3%** with FEM-only evolution. |
| **0.22 s CPU-host search deadline** | FEM-only evolution won **30 of 30** pairs. Median retained starting mass was **75.5%** with FEM-only evolution and **86.3%** with neural screening. |
| **Exact-mass screening under fixed FEM calls** | Exact-mass and neural rankings led to the same selected designs in **90 of 90** checks. This includes **30** planned minimum-mass comparisons and **60** follow-up comparisons for single removal and uncertain loads. |

Matched methods started from the same scenario within each seed. The search deadline covered proposals, ranking, and FEM solves. Startup and the final verification were measured separately. An in-flight operation could finish after the deadline. Paired outcomes prioritize passing the final FEM check before comparing the objective.

On **96** graphs from two held-out synthetic mechanisms, the constitutive-force GNN achieved a pooled displacement MAE of **0.227 mm** compared with **0.282 mm** for a zero predictor. Its member-force MAE was **4.513 kN** compared with **4.225 kN** for zero. The search used a separate data-only model. In the fixed-FEM multiple-removal challenge, **17 of 30** neural-guided and **9 of 30** FEM-only selections failed the held-back checks. These are descriptive counts for the tested scenarios.

## Technical overview

- **Computational mechanics.** A planar, linear-elastic FEM solver provides displacements, axial forces, stresses, and reactions. Analytical checks and equilibrium tests were used to validate it.
- **Graph learning.** Graphs represent joints and members. The model predicts nodal displacements and signed axial forces. Frozen evaluation compared the predictions with simple baselines under a change in structural mechanism.
- **Search and verification.** The study separated proposal ranking from FEM scoring. Final FEM checks exposed failures under sampled load and member-removal scenarios.

```text
Synthetic trusses → FEM reference → Graph-model evaluation
Candidate proposals → Screening policy → FEM scoring → Held-back verification
```

## Limitations

The results apply to the synthetic scenarios and CPU setup studied. The FEM model assumes static loads, pin joints, axial members, linear elasticity, and small displacements. Real design requires separate treatment of buckling, connection failure, nonlinear behavior, and code compliance. The learned force predictions and damage results do not support structural certification or a general neural speed or accuracy claim.

This showcase presents the method and aggregate findings. The research implementation, trained models, detailed datasets, and experiment records are kept private. The work is an internal research case study and has no peer-review or external replication claim.

## Citation and contributions

**Suggested citation:** Ahmed Ibrahim (2026). *Neural Truss Lab V1 — Public Research Showcase*. Version 1.0.0.

Ahmed Ibrahim founded and led Neural Truss Lab, set its research direction and experimental scope, and directed its presentation. Automated tools assisted with implementation, analysis, and documentation.

**Copyright © 2026 Ahmed Ibrahim. All rights reserved** for original showcase material for which Ahmed Ibrahim holds the applicable rights. This showcase grants no additional reuse license.
