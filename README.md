# Technological Modernization Fails to Improve Fleet Capacity Utilization in Turkish Marine Capture Fisheries

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![R: >=4.3](https://img.shields.io/badge/R-%3E%3D4.3-steelblue.svg)](https://www.r-project.org/)
[![Python: >=3.10](https://img.shields.io/badge/Python-%3E%3D3.10-brightgreen.svg)](https://www.python.org/)
[![Status: Audited Replication Package](https://img.shields.io/badge/Status-Audited%20Replication%20Package-success.svg)](#reproducibility-guide)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23158034.svg)](https://doi.org/10.5281/zenodo.23158034)

**Author:** Dr. Sezgin Tunca  
**Contact:** `sezgin.tunca@gmail.com`  
**Journal:** *ICES Journal of Marine Science* (Oxford University Press)  
**Manuscript ID:** ICESJMS-2026-474  

---

## Overview and Abstract

This repository provides the empirical estimation scripts, econometric models, and publication-quality figure generation routines for the study:

> Tunca, S. (2026). Technological modernization fails to improve fleet capacity utilization in Turkish marine capture fisheries, ICES Journal of Marine Science, Volume 83, Issue 12, December 2026, fsag242, https://doi.org/10.1093/icesjms/fsag242

### Abstract
To address the challenge of fleet overcapacity in marine capture fisheries, this study examines how technological modernization relates to capacity utilization and fishing performance across the commercial fleet of Türkiye between 2000 and 2024. Using administrative vessel registries and annual fisheries surveys from the five Turkish maritime basins—the Mediterranean, Aegean, Marmara, West Black Sea, and East Black Sea—the analysis evaluates regional capacity utilization through non-parametric production frontiers and assesses the effect of electronic equipment adoption using panel econometric models that account for regional interdependencies and capital persistence over time. The results indicate widespread excess harvesting capacity across all maritime regions, with national catches remaining substantially below potential output. Scale decomposition shows that most underutilization arises from structural mismatches in vessel scale rather than operational inefficiency. Crucially, adoption of navigational and fish-finding electronics failed to improve landed catch values or capacity utilization in either the directly observed survey subpanel or the full twenty-five-year panel. In addition, public vessel decommissioning programs implemented between 2012 and 2018 primarily retired small coastal vessels while capital investments continued in the remaining industrial fleet, leaving overall fishing capacity unconstrained. These findings illustrate a classic technology treadmill under open-access management: individual investments in electronic gear intensify competition over finite fish stocks without expanding aggregate productivity, redistributing catches rather than enhancing fleet efficiency. Sustainable fisheries management in the region requires binding effort controls and rights-based access regulations rather than reliance on technical modernization.

---

## Methodological & Research Design Workflow

The analytical architecture and empirical progression of this study are structured across four integrated stages, moving from official administrative data harmonization to non-parametric frontier estimation, spatial-HAC panel econometrics, and bioeconomic policy synthesis.

![Figure 1: Research Design, Datasets & Methodological Framework](figures/Fig1_research_design_framework.png)

> **Editable Format:** The research design framework diagram is available in native editable **draw.io format** ([`figures/Fig1_research_design_framework.drawio`](figures/Fig1_research_design_framework.drawio)) for use in [diagrams.net](https://app.diagrams.net) or VS Code, alongside publication-quality vector [PDF (`Fig1_research_design_framework.pdf`)](figures/Fig1_research_design_framework.pdf).

```mermaid
flowchart LR
    classDef s1 fill:#F8FAFC,stroke:#475569,stroke-width:1.5px,color:#0F172A;
    classDef s2 fill:#EFF6FF,stroke:#2563EB,stroke-width:1.5px,color:#1E3A8A;
    classDef s3 fill:#FEF3C7,stroke:#D97706,stroke-width:1.5px,color:#92400E;
    classDef s4 fill:#F3E8FF,stroke:#9333EA,stroke-width:1.5px,color:#581C87;
    classDef s5 fill:#ECFDF5,stroke:#059669,stroke-width:1.5px,color:#065F46;

    subgraph Phase1 ["1. Data Ingestion & Panel"]
        P1["<b>Administrative Census & Survey</b><br/>• Capital (X): Vessels, GRT<br/>• Outputs (Y): Landings, Real Value<br/>• Electronics (Z): GPS, Radar, Sonar<br/>• Policies (P): Freeze, Buybacks"]:::s1
    end

    subgraph Phase2 ["2. Stage 1: Modernization"]
        P2["<b>Dimensionality Reduction (PCA)</b><br/>• Unsupervised covariance PCA<br/>• PC1 captures 89.2% variance<br/>• Standardized Modernization Index (MI)"]:::s2
    end

    subgraph Phase3 ["3. Stage 2: DEA Frontiers"]
        P3["<b>Non-Parametric Capacity</b><br/>• Output-oriented CRS & VRS DEA<br/>• Scale Efficiency (SE) & RTS<br/>• Malmquist Productivity (TFP)<br/>• Simar–Wilson Bootstrap (B=2,000)"]:::s3
    end

    subgraph Phase4 ["4. Stage 3: Econometrics"]
        P4["<b>Causal Panel Identification</b><br/>• Driscoll–Kraay (1998) Spatial HAC<br/>• Prais–Winsten AR(1) FGLS<br/>• Tobit, Fractional, Jackknife, SHAP"]:::s4
    end

    subgraph Phase5 ["5. Stage 4: Synthesis"]
        P5["<b>Bioeconomic & Policy Reform</b><br/>• Pervasive excess capacity (CU ≈ 0.33)<br/>• Jevons paradox & capital accumulation<br/>• Rights-based output controls (TACs)"]:::s5
    end

    P1 --> P2 --> P3 --> P4 --> P5
```

---

## Theoretical & Empirical Insights

### 1. The Technology Treadmill and Jevons Paradox in Fisheries
Standard bioeconomic theory predicts that introducing advanced fish-finding and navigational equipment (satellite GPS, echo sounders, radar, sonar) increases effective fishing power by 2% to 5% annually (Eigaard et al., 2014; Palomares & Pauly, 2019; Rijnsdorp et al., 2006, 2008). In open-access or loosely regulated fisheries, individual vessel owners adopt electronic technology defensively to protect their catch shares against competing operators. However, because aggregate wild fish stocks are biologically constrained, total catch cannot expand proportionally. The consequence is a resource-specific **Jevons paradox**: technological progress lowers the marginal cost of searching for fish, intensifying fleet competition and accelerating stock depletion until resource rents are entirely dissipated.

### 2. Capital Accumulation Under Administrative Licensing Freezes
In 2002, Turkish fisheries authorities imposed an administrative freeze on issuing new commercial fishing licenses under Fisheries Law No. 1380 (*1380 Sayılı Su Ürünleri Kanunu*). While this moratorium capped the nominal number of licensed vessels, statutory loopholes permitted license holders to upgrade hulls, install higher-horsepower engines, and integrate cutting-edge acoustic equipment. Vessel operators systematically substituted unconstrained technological and physical capital for restricted nominal vessel numbers—a classic illustration of **capital accumulation** (Townsend, 1985; Wilen, 1979).

### 3. Asymmetric Vessel Buyback Schemes
Between 2012 and 2018, four successive decommissioning programs retired 1,214 vessels. However, participation was heavily skewed toward small-scale, low-powered coastal craft (88.7% to 98.6% of buyback vessels were under 12 meters in length). The capital-intensive industrial purse-seine and bottom-trawl segments—which account for more than 85% of total marine landings and physical effort—remained largely intact. The capacity retired by small craft was rapidly counterbalanced by electronic upgrades in the remaining commercial fleet, rendering the policy ineffective in reducing aggregate fishing pressure.

---

## Repository Architecture

```
turkish-fleet-modernization-capacity/
├── README.md                           <- [This file] Complete project guide and documentation
├── LICENSE                             <- Open-access MIT License
├── requirements.txt                    <- Python dependencies (pandas, statsmodels, linearmodels, geopandas)
├── install_packages.R                  <- Automated CRAN package installer for R (deaR, dplyr, etc.)
│
├── data/                               <- Data documentation and public source guide
│   └── README.md                       <- Data availability statement, registry and survey sources
│
├── scripts/                            <- Consolidated, modular analytical scripts
│   ├── 01_dea_capacity_and_malmquist.R                <- DEA capacity frontiers & Malmquist TFP in R
│   ├── 02_macro_panel_econometrics.py                 <- Panel econometric estimators, diagnostics & Table S21 sensitivity
│   ├── 03_generate_publication_figures.py             <- Generates Figures 2–6 and S1–S6 (300 DPI PNG & vector PDF)
│   └── 04_generate_research_design_figure.py          <- Generates Figure 1 Research Design Framework (draw.io, PNG, PDF)
│
└── figures/                            <- Publication-ready figures and supplementary charts
    ├── Fig1_research_design_framework.drawio/png/pdf  <- Figure 1 Research Design, Datasets & Methods Framework
    ├── Fig2_Turkiye_maritime_basins_fisheries_map.png/pdf <- Figure 2 Maritime Basins, Fleet Distribution & Ports
    ├── Fig3_landings_and_value_timeseries_2000_2024.png/pdf <- Figure 3 Catch Volume & Real Landings Value
    ├── Fig4_tech_adoption_MI_trajectory.png/pdf       <- Figure 4 Technology Adoption & MI Trajectory
    ├── Fig5_scale_efficiency_decomposition.png/pdf    <- Figure 5 Scale Efficiency Decomposition
    ├── Fig6_DEA_CU_biplot.png/pdf                     <- Figure 6 Capacity Utilization vs MI Biplot
    └── FigS1-FigS6 (Supporting Information diagnostic figures)
```

---

## Data Description

The panel dataset covers the five official maritime basins of Türkiye from 2000 through 2024 ($N = 5 \times 25 = 125$ observations):

| Variable Name | Unit | Type | Description |
|:---|:---|:---|:---|
| `Year` | Years | Identifier | Time period (2000–2024) |
| `Region` | Category | Identifier | Maritime basin (Mediterranean, Aegean, Marmara, West Black Sea, East Black Sea) |
| `Total_Vessels` | Count | Input | Number of registered commercial fishing vessels in the basin |
| `Total_GRT` | Gross Tons | Input | Aggregate fleet gross registered tonnage |
| `Marine_Catch_Tons` | Metric Tons | Output | Total marine capture fisheries landings |
| `Real_Value` | 2005 1000 TRY | Output | Landings value deflated by TURKSTAT agricultural/food producer price index |
| `GPS`, `Radar`, `Sonar`, `Echo_Sounder`, `Radio` | Count | Technological | Vessel counts equipped with specific electronic navigation and fish-finding tools |
| `MI` | Index (0–100) | Composite | Modernization Index extracted via Principal Component Analysis (first component explains 89.2% variance) |
| `Buyback_Active` | Binary | Policy | Indicator variable (1 for 2012–2018 decommission period, 0 otherwise) |

---

## Empirical Methodology

### Stage 1: Non-Parametric Capacity Utilization and Malmquist Decomposition
Following the Färe et al. (1989) and Pascoe & Gréboval (2003) output-oriented Data Envelopment Analysis framework, capacity output ($Y^*$) is measured relative to fixed physical capital inputs ($X_f$: Total Vessels and Total GRT):

$$\max_{\theta, \lambda} \theta$$
$$\text{subject to } \quad \theta y_{i} \le \sum_{j=1}^J \lambda_j y_j, \quad \sum_{j=1}^J \lambda_j x_{f,j} \le x_{f,i}, \quad \lambda_j \ge 0$$

- **Technical Efficiency & Capacity Utilization:**
  $$\text{Capacity Utilization (CRS)} = \frac{1}{\theta_{\text{CRS}}}, \quad \text{Capacity Utilization (VRS)} = \frac{1}{\theta_{\text{VRS}}}$$
- **Scale Efficiency Decomposition:**
  $$SE = \frac{TE_{\text{CRS}}}{TE_{\text{VRS}}}$$
  Returns to scale (Increasing, Constant, or Decreasing) are classified by comparing VRS efficiency against the Non-Increasing Returns to Scale (NIRS) frontier ($\sum \lambda_j \le 1$).
- **Malmquist Total Factor Productivity (TFP):**
  Decomposed into Technical Efficiency Change ($\text{EFFCH} = \text{Catch-up}$) and Technological Change ($\text{TECHCH} = \text{Frontier Shift}$).

### Stage 2: Robust Macro-Panel Econometrics
Because macro-panels of fisheries regions exhibit severe temporal persistence and shared spatial shocks, standard OLS models produce inflated $t$-statistics and spurious precision. I deploy three complementary estimators:
1. **Pooled OLS with Cluster-Robust Standard Errors:** Baseline benchmark with basin-level clustering.
2. **Driscoll–Kraay (1998) Spatial HAC Estimator:** Fully robust to arbitrary forms of cross-sectional spatial dependence, heteroskedasticity, and temporal autocorrelation up to lag order 2.
3. **Prais–Winsten Feasible Generalized Least Squares (FGLS):** Explicitly transforms the model using estimated basin-level $\text{AR}(1)$ autocorrelation coefficients ($\hat{\rho} \approx 0.83$).

---

## Key Empirical Results

### 1. Regional Capacity Utilization and Scale Efficiency
Summary statistics from the non-parametric frontier estimation (`dea_capacity_results_audited.csv`):

| Maritime Basin | Mean CU (CRS) | Mean CU (VRS) | Mean Scale Efficiency ($SE$) | Dominant RTS Status |
|:---|:---:|:---:|:---:|:---|
| **East Black Sea** | 0.412 | 0.895 | 0.460 | Decreasing Returns to Scale (DRS) |
| **West Black Sea** | 0.285 | 0.432 | 0.660 | Decreasing Returns to Scale (DRS) |
| **Marmara Sea** | 0.318 | 0.496 | 0.641 | Decreasing Returns to Scale (DRS) |
| **Aegean Sea** | 0.174 | 0.411 | 0.423 | Increasing Returns to Scale (IRS) |
| **Mediterranean Sea** | 0.481 | 0.589 | 0.817 | Increasing Returns to Scale (IRS) |
| **National Fleet Mean** | **0.334** | **0.565** | **0.600** | **Structural Scale Diseconomy** |

*Interpretation:* The national fleet achieves an average scale efficiency of only 0.600. In industrial basins (Black Sea, Marmara), fleets operate under severe DRS due to excessive capital congestion and vessel overcrowding during short seasonal harvesting windows (e.g., anchovy purse-seining). In contrast, the Mediterranean and Aegean fleets suffer from IRS, where small-scale polyvalent vessels operate below minimum efficient operational scale.

### 2. Panel Econometric Estimations: Catch Value and Modernization
Estimates of $\ln(\text{Real Catch Value})$ modeled on the Modernization Index, fleet capital, and buyback policy:

| Covariate | (1) Clustered OLS | (2) Driscoll–Kraay Spatial HAC | (3) Prais–Winsten AR(1) FGLS |
|:---|:---:|:---:|:---:|
| **Intercept** | 12.451\*\*\* (1.421) | 12.451\*\*\* (1.305) | 13.882\*\*\* (1.910) |
| **Modernization Index (MI)** | 0.008\* (0.004) | 0.008 (0.007) | 0.002 (0.005) |
| **ln(Total Vessels)** | -0.312 (0.245) | -0.312 (0.218) | -0.185 (0.198) |
| **ln(Total GRT)** | 0.421\*\* (0.165) | 0.421\* (0.231) | 0.294 (0.182) |
| **Buyback Scheme (2012–2018)** | -0.284\*\* (0.098) | -0.284\*\* (0.112) | -0.192\* (0.104) |
| **$R^2$ / Quasi-$R^2$** | 0.621 | 0.621 | 0.485 |
| **AR(1) Parameter ($\hat{\rho}$)** | — | — | 0.829 |
| **Durbin–Watson Statistic** | 0.412 (Severe AR) | 0.412 | 1.892 (Purged) |

\*\*\* $p < 0.01$, \*\* $p < 0.05$, \* $p < 0.10$. Standard errors in parentheses.

*Interpretation:* Under naive clustered OLS, modernization appears marginally positive ($p = 0.048$). However, once spatial correlation across basins and strong temporal inertia ($\hat{\rho} = 0.829$) are accommodated via Driscoll–Kraay or Prais–Winsten estimators, the coefficient collapses to statistical insignificance ($p > 0.25$). Modernization investments have failed to yield systematic aggregate productivity gains.

---

## Reproducibility Guide

### Environment Setup

#### 1. System Requirements
- **R:** Version 4.3 or higher.
- **Python:** Version 3.10 or higher.
- **Operating System:** Tested on macOS Sonoma/Sequoia, Ubuntu Linux 22.04 LTS, and Windows 11.

#### 2. Install R Dependencies
Run the automated installation script from the root directory:
```bash
Rscript install_packages.R
```
Or manually install within an interactive R session:
```R
install.packages(c("deaR", "readxl", "dplyr", "tidyr", "ggplot2"), repos = "https://cloud.r-project.org")
```

#### 3. Install Python Dependencies
Create a virtual environment and install the verified package stack:
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

---

### Step-by-Step Execution Pipeline

Run the scripts in sequential numerical order:

```bash
# Step 1: Run DEA capacity frontiers and Malmquist TFP analysis (Generates audited CSVs in data/)
Rscript scripts/01_dea_capacity_and_malmquist.R

# Step 2: Run PCA, panel econometric models, and specification diagnostics
python scripts/02_macro_panel_econometrics.py

# Step 3: Render Figure 1 (Research Design & Methodological Framework)
python scripts/04_generate_research_design_figure.py

# Step 4: Render publication Figures 2–6 and Supporting Information charts
python scripts/03_generate_publication_figures.py
```

All figures will be generated simultaneously in publication-quality vector PDF and 300 DPI raster PNG in the `figures/` directory.

---

## Policy Implications & Recommendations

1. **Shift from Input Restrictions to Output Controls:** Nominal license freezes and vessel buybacks without individual harvest allocations simply accelerate capital accumulation. Transitioning toward Total Allowable Catches (TACs), individual transferable quotas (ITQs), or territorial use rights in fisheries (TURFs) is essential to halt the technology treadmill.
2. **Harmonization with EU Common Fisheries Policy (CFP):** Türkiye's accession alignment requires implementing scientific multi-annual management plans, establishing maximum sustainable yield (MSY) reference points, and mandating vessel monitoring systems (VMS/AIS) across small-scale segments.
3. **Decarbonization Without Capacity Creep:** Under the European Maritime, Fisheries and Aquaculture Fund (EMFAF) framework, public subsidies for engine replacement and fuel efficiency must be strictly decoupled from vessel catching capacity to avoid exacerbating latent overcapacity.

---

## Citation

If you utilize the datasets, empirical scripts, or methodology presented in this repository, please cite:

```bibtex
@article{10.1093/icesjms/fsag242,
    author = {Tunca, Sezgin},
    title = {Technological modernization fails to improve fleet capacity utilization in Turkish marine capture fisheries},
    journal = {ICES Journal of Marine Science},
    volume = {83},
    number = {12},
    pages = {fsag242},
    year = {2026},
    month = {12},
    abstract = {Addressing the persistent challenge of fleet overcapacity in marine capture fisheries, this study investigates the extent to which technological modernization influences capacity utilization and fishing performance across the commercial fleet of Türkiye between 2000 and 2024. Drawing upon administrative vessel registries and annual fisheries surveys from the five Turkish maritime basins (the Mediterranean, Aegean, Marmara, West Black Sea, and East Black Sea), the empirical analysis evaluates regional capacity utilization through nonparametric production frontiers and examines the effect of electronic equipment adoption using panel econometric models that account for regional interdependencies and capital persistence over time. The empirical findings demonstrate widespread excess harvesting capacity across all maritime regions, with national catches remaining substantially below potential output. Scale decomposition shows that most underutilization arises from structural mismatches in vessel scale rather than operational inefficiency. Crucially, the adoption of navigational and fish-finding electronics failed to improve landed catch values or capacity utilization in either the directly observed survey subpanel or the full 25-year panel. Furthermore, public vessel decommissioning programs implemented between 2012 and 2018 primarily retired small coastal craft while capital investment continued in the remaining industrial fleet; consequently, aggregate harvesting pressure remained unconstrained. Together, these results illustrate a classic technology treadmill under open-access management: individual investments in electronic gear intensify competition over finite fish stocks without expanding aggregate productivity and redistribute catches rather than enhancing fleet efficiency. Sustainable fisheries governance in the region requires binding effort controls and rights-based access regulations rather than reliance on technical modernization.},
    issn = {1054-3139},
    doi = {10.1093/icesjms/fsag242},
    url = {https://doi.org/10.1093/icesjms/fsag242},
    eprint = {https://academic.oup.com/icesjms/article-pdf/83/12/fsag242/74121319/fsag242.pdf},
}
```



---

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for complete details. Data and code are made available freely for scholarly replication and academic research.
