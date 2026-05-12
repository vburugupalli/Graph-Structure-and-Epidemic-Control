# Graph Structure and Epidemic Control

**Structural Transition and Targeted Intervention in Contact Networks**

> Graph Theory — Spring 2026 · Kennesaw State University · Advisor: Dr. Joe DeMaio

This project investigates how the **structural properties of real-world contact networks** govern the effectiveness of **epidemic intervention strategies**. Using high-resolution face-to-face contact data from a primary school in Lyon (SocioPatterns) and the Copenhagen Networks Study, we model disease spread as a **discrete-time stochastic SIR / SEIR process directly on graph edges** and compare classical graph-theoretic interventions (random, degree, betweenness, inter-community targeting).

The headline result: on the network's **structural backbone**, degree-based targeting reduces total infections by **78%**, versus **39%** for random vaccination — a **2× advantage** that emerges only after a structural transition reveals the graph's hidden vulnerabilities.

---

## Table of Contents

1. [Key Findings](#key-findings)
2. [Repository Structure](#repository-structure)
3. [Datasets](#datasets)
4. [Methodology](#methodology)
5. [Headline Results](#headline-results)
6. [Installation](#installation)
7. [How to Run](#how-to-run)
8. [Deliverables](#deliverables)
9. [Limitations and Future Work](#limitations-and-future-work)
10. [References](#references)
11. [Authors](#authors)

---

## Key Findings

1. **The fully aggregated school network is biconnected.** With density ρ = 0.285, it contains **zero articulation points and zero bridges**, making classical connectivity-based interventions inapplicable on the dense graph.
2. **A structural transition exists.** Filtering weak contacts (edge weight ≥ 10 intervals = 200s) yields a sparser **backbone graph** where centrality-based targeting becomes dramatically more effective. The first articulation point and bridge appear at threshold ≈ 13.
3. **Degree targeting wins on the backbone:** 78% infection reduction vs. 39% for random — a **2× advantage** under matched vaccination budgets (k = 24, ≈ 10% of nodes).
4. **Results are robust** across (i) vaccination budgets (k = 5%–25%), (ii) disease models (SIR and SEIR with incubation), and (iii) datasets (Lyon primary school + Copenhagen, 705 nodes).
5. **Exact eigenvalue-based R₀ ≈ 2.3–2.4** confirms experiments are run in the structurally informative regime near the epidemic threshold.

---

## Repository Structure

```
.
├── graph_theory_add_on.ipynb     # Full analysis notebook (17 sections, end-to-end)
├── Report.pdf                    # 21-page final report
├── README.md                     # You are here
├── data/                         # Place raw datasets here (see Datasets section)
│   ├── primaryschool.csv
│   ├── metadata_primaryschool.txt
│   └── copenhagen/
│       └── bt_symmetric.csv
└── figures/                      # Generated plots (created by the notebook)
```

> **Note:** The datasets are **not redistributed** in this repository. Please download them directly from the original sources listed under [Datasets](#datasets).

---

## Datasets

### Primary Dataset — SocioPatterns Primary School (Lyon, France)

High-resolution RFID proximity contacts among 242 students and teachers over 2 school days.

| Metric                    | Value                          |
| ------------------------- | ------------------------------ |
| Total interaction records | 125,773                        |
| Unique individuals        | 242                            |
| Contact pairs (edges)     | 8,317                          |
| Temporal resolution       | 20 seconds                     |
| Classes                   | 11 (1A–5B + Teachers)          |

Download: http://www.sociopatterns.org/datasets/primary-school-cumulative-networks/

### Validation Dataset — Copenhagen Networks Study (CNS)

Bluetooth proximity data among 705 university students at DTU over 4 weeks. RSSI filter ≥ −75 dBm applied to retain close-proximity contacts.

| Metric                    | Value                                  |
| ------------------------- | -------------------------------------- |
| Nodes                     | 705                                    |
| Edges (after RSSI filter) | 25,013                                 |
| Density                   | 0.101                                  |
| Articulation points       | 2                                      |
| Bridge edges              | 4                                      |

Download: https://figshare.com/articles/dataset/The_Copenhagen_Networks_Study_interaction_data/7267433

---

## Methodology

### 1. Graph Construction
Temporal contacts are aggregated into a static weighted undirected graph **G = (V, E, w)** where edge weight `w(u,v)` equals the number of 20-second intervals during which `u` and `v` were in close proximity. Each node carries a class label as a metadata attribute.

### 2. Community Detection
Communities are detected with the **Louvain algorithm**, which greedily optimizes modularity Q. Detected partitions are compared against ground-truth class labels using **Adjusted Rand Index (ARI)** and **Normalized Mutual Information (NMI)**.

- Modularity Q = **0.6727**
- ARI = **0.6165**, NMI = **0.8051**
- Louvain merges adjacent grade pairs (e.g., 5A+5B) into single communities — a structurally meaningful result driven by shared recess/lunch/hallway interactions.

### 3. Discrete-Time Stochastic SIR
At each timestep:
- Each infected node `i` transmits independently to each susceptible neighbor `j` with probability **β** (per-edge, per-step).
- Each infected node recovers with probability **γ**.
- All transitions are computed on the state vector at time `t` and applied **simultaneously** to produce `t+1`.

Unlike the continuous ODE SIR, this preserves explicit graph structure and per-edge stochasticity.

### 4. Parameter Calibration

We calibrate β so the epidemic sits near the threshold (R\* ≈ 2.0):

```
β = R* · γ / ⟨k⟩
```

A heuristic R\* = β⟨k⟩/γ is used for fast calibration; the **exact eigenvalue-based R₀ = (β/γ)·λₘₐₓ(A)** is reported post-hoc to confirm the chosen regime.

### 5. Intervention Strategies

All strategies remove the **same number of nodes k** to ensure a fair, budget-constrained comparison.

| Strategy           | Target Selection                            | Graph Theory Basis          |
| ------------------ | ------------------------------------------- | --------------------------- |
| No Intervention    | None (baseline)                             | —                           |
| Random             | k uniformly random nodes                    | Null model                  |
| Degree             | k nodes with highest deg(v)                 | Hub removal                 |
| Betweenness        | k nodes with highest C_B(v)                 | Pathway disruption          |
| Inter-Community    | k nodes with highest cross-community fraction | Functional bridge removal |

### 6. Monte Carlo Evaluation
**500 independent SIR trials per strategy**, plus extensions:
- **k-sweep** at 5%, 10%, 15%, 20%, 25% budget
- **SEIR model** with σ = 0.25 (mean incubation 4 timesteps)
- **Cross-dataset validation** on Copenhagen

Statistical comparisons use the **Mann–Whitney U test** (non-parametric) with **Cohen's d** effect sizes.

---

## Headline Results

### Backbone Experiment (edge weight ≥ 10, k = 24, 500 trials)

| Strategy           | Mean Infected | Std Dev | Reduction  |
| ------------------ | ------------: | ------: | ---------: |
| No Intervention    | 81.2          | 80.1    | —          |
| Random             | 49.7          | 60.7    | 38.8%      |
| Inter-Community    | 30.9          | 41.7    | 62.0%      |
| Betweenness        | 31.7          | 45.5    | 61.0%      |
| **Degree**         | **17.9**      | **29.0**| **78.0%**  |

### Statistical Validation (Backbone)

| Comparison                       | p-value          | Cohen's d | Significant? |
| -------------------------------- | ---------------- | --------- | ------------ |
| No Intervention vs. Random       | 4.18 × 10⁻¹⁰     | 0.443     | Yes          |
| No Intervention vs. Betweenness  | 3.92 × 10⁻¹⁷     | 0.760     | Yes          |
| Random vs. Degree                | 1.40 × 10⁻⁸      | 0.669     | Yes          |
| Random vs. Betweenness           | 3.26 × 10⁻⁴      | 0.336     | Yes          |

### Cross-Dataset Consistency

| Strategy        | Primary School | Copenhagen | Consistent? |
| --------------- | -------------- | ---------- | ----------- |
| Random          | 28.2%          | 33.9%      | ✓           |
| Degree          | 46.1%          | 62.1%      | ✓           |
| Betweenness     | 45.8%          | 56.7%      | ✓           |
| Inter-Community | 33.5%          | 29.3%      | ✗           |

### Eigenvalue-Based R₀

| Graph    | ⟨k⟩    | λₘₐₓ(A) | Heuristic R\* | Exact R₀ |
| -------- | -----: | ------: | ------------: | -------: |
| Full     | 68.74  | 80.25   | 2.000         | 2.335    |
| Backbone | 20.43  | 24.80   | 2.000         | 2.428    |

---

## Installation

### Prerequisites
- Python ≥ 3.9
- Jupyter Notebook or JupyterLab
- ~4 GB free RAM (Monte Carlo sweep is memory-modest but CPU-heavy)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/graph-epidemic-control.git
cd graph-epidemic-control

# 2. (Recommended) Create a virtual environment
python -m venv venv
source venv/bin/activate    # On Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt
```

### `requirements.txt`

```text
numpy
pandas
networkx
python-louvain
matplotlib
seaborn
scipy
scikit-learn
jupyter
```

---

## How to Run

1. **Download the datasets** from the links in [Datasets](#datasets) and place them under `data/` as shown in the repository structure.
2. **Launch Jupyter:**
   ```bash
   jupyter notebook graph_theory_add_on.ipynb
   ```
3. **Run cells top-to-bottom.** The notebook is structured in 17 sections, each self-contained:
   - Sections 1–5: Setup, data loading, graph construction, visualization
   - Sections 6–7: Community detection (Louvain) and structural vulnerability
   - Sections 8–9: SIR model and intervention strategies
   - Sections 10–13: Monte Carlo on full graph, sensitivity analysis, backbone experiment
   - Section 14: Edge-weight threshold sweep → structural transition
   - Section 15: Copenhagen cross-validation
   - Section 16: Extensions — exact R₀, k-sweep, SEIR
   - Section 17: Summary and conclusions
4. **Reproducibility:** A global seed (`SEED = 42`) is set at the top. Monte Carlo experiments will produce the same results across runs.

> ⚠️ The full Monte Carlo sweep (500 trials × 5 strategies × multiple graphs) takes **~30–60 minutes** on a standard laptop. Each section can be run independently after the graph-construction cells.

---

## Deliverables

This repository accompanies a suite of deliverables produced for the Graph Theory course:

- 📓 **Jupyter Notebook** — `graph_theory_add_on.ipynb` (16 sections, end-to-end analysis)
- 📄 **Final Report** — `Report.pdf` (21 pages, LaTeX-typeset)
- 🖼️ **All figures** — auto-generated by the notebook into `figures/`

---

## Limitations and Future Work

1. **Static network.** Temporal contacts are aggregated into a single snapshot. Temporal-graph models would capture time-dependent spreading dynamics.
2. **Simple disease model.** SIR/SEIR are tested; SIS (reinfection) and SEIRS remain untested.
3. **Heuristic strategies.** Optimal vaccination (minimizing total infected subject to a k-removal budget) is NP-hard; the strategies here are interpretable heuristics.
4. **Pre-epidemic intervention only.** Real-time dynamic intervention is not modeled.
5. **Two datasets only.** Generalization to hospitals, offices, and city-scale networks requires further validation.
6. **Approximate R\* used for calibration.** The exact eigenvalue-based R₀ is reported post-hoc rather than used for parameter tuning.

---

## References

1. Stehlé, J., Voirin, N., Barrat, A., et al. (2011). High-resolution measurements of face-to-face contact patterns in a primary school. *PLoS ONE*, 6(8):e23176.
2. Gemmetto, V., Barrat, A., & Cattuto, C. (2014). Mitigation of infectious disease at school: targeted class closure vs. school closure. *BMC Infectious Diseases*, 14:695.
3. Sapiezynski, P., Stopczynski, A., Lassen, D. D., & Lehmann, S. (2019). Interaction data from the Copenhagen Networks Study. *Scientific Data*, 6:315.
4. Blondel, V. D., Guillaume, J.-L., Lambiotte, R., & Lefebvre, E. (2008). Fast unfolding of communities in large networks. *J. Stat. Mech.*, P10008.
5. Wang, Y., Chakrabarti, D., Wang, C., & Faloutsos, C. (2003). Epidemic spreading in real networks: an eigenvalue viewpoint. *Proc. 22nd IEEE Symp. Reliable Distributed Systems*, 25–34.
6. Kermack, W. O., & McKendrick, A. G. (1927). A contribution to the mathematical theory of epidemics. *Proc. Royal Society A*, 115(772):700–721.
7. Newman, M. E. J. (2010). *Networks: An Introduction.* Oxford University Press.
8. Pastor-Satorras, R., & Vespignani, A. (2001). Epidemic spreading in scale-free networks. *Phys. Rev. Lett.*, 86(14):3200–3203.
9. Freeman, L. C. (1977). A set of measures of centrality based on betweenness. *Sociometry*, 40(1):35–41.
10. Mann, H. B., & Whitney, D. R. (1947). On a test of whether one of two random variables is stochastically larger than the other. *Annals of Mathematical Statistics*, 18(1):50–60.

---

## Authors

- **Poojitha (Vineetha) Burugupalli** — School of Data Science and Analytics, Kennesaw State University  
  📧 vburugup@students.kennesaw.edu
- **Nong Ming** — School of Data Science and Analytics, Kennesaw State University  
  📧 nming@students.kennesaw.edu

**Advisor:** Dr. Joe DeMaio · *Graph Theory, Spring 2026*

---

## Citation

If you reference this work, please cite:

```bibtex
@misc{burugupalli2026graphepidemic,
  author       = {Burugupalli, Vineetha and Ming, Nong},
  title        = {Graph Structure and Epidemic Control:
                  Structural Transition and Targeted Intervention in Contact Networks},
  year         = {2026},
  howpublished = {Course project, Graph Theory (Spring 2026),
                  Kennesaw State University},
  note         = {Advisor: Dr. Joe DeMaio}
}
```

---

## License

This project is released under the MIT License. The underlying datasets are subject to their own licenses (see SocioPatterns and Copenhagen Networks Study terms).
