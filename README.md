# AI Readiness & ROI Simulator

![Banner](assets/banner.svg)

[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![MATLAB](https://img.shields.io/badge/MATLAB-R2020a+-orange.svg)](https://www.mathworks.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

> **A parameterized Multi-Criteria Decision Analysis (MCDA) model for strategic AI investment prioritization**

> **Data notice:** This project cites a Kaggle customer-support dataset of 8,469 tickets. The raw file is not included here, and its provenance is unconfirmed, including whether the tickets represent real events. A [public copy](https://huggingface.co/datasets/PIISA/dataset) of what appears to be the same dataset looks synthetic: the records checked contain unfilled text templates and reserved example email domains. The ticket volumes in `data/ProcessSteps.csv` add up to 8,469, but the origin of its handling-time, response-time and satisfaction values is not documented. Scores are analyst-assigned, and costs and adoption rates are assumptions, so the savings and rankings below are model estimates, not observed results.
>
> **What can be reproduced:** The published materials reproduce only in part:
>
> - **Not reproducible:** `notebooks/01_analyze_ticket_data.py` cannot run end-to-end as published, because the ticket file is not included. Its hard-coded input and output paths also need to be changed for your machine.
> - **Reproducible:** `python run_model.py --all` reproduces the four committed simulation scenarios from the input files in `data/`.
> - **Not validated:** Reproducing the simulations confirms the calculations. It does not validate the undocumented ticket data or the external parameter assumptions.
>
> The React dashboard is an interface demonstration that displays hard-coded copies of model outputs.

---

##  The Problem

Organizations may select automation candidates through intuition, vendor hype, or executive mandate rather than systematic analysis.

### The Real Questions Nobody Asks:
- **Readiness**: Is this process actually mature enough for AI?
- **Return**: What's the realistic financial payback—not the vendor's projection?
- **Risk**: What happens when the AI gets it wrong? Compliance fines? Customer churn?

### Why Existing Approaches Fail:
| Approach | Problem |
|----------|---------|
| Vendor assessments | Biased toward selling their solution |
| IT-led selection | Ignores business readiness and change management |
| Executive intuition | No systematic comparison across options |
| ROI-only analysis | Ignores risk and readiness constraints |

### This Model's Solution:
A **parameterized scoring framework** that evaluates every automation candidate against **11 analyst-defined metrics** across three dimensions, with **non-compensatory gates** that filter out high-risk or low-readiness processes—regardless of their ROI potential.

---

##  Visualizations

### Priority Matrix
*Which processes should you automate first?*

![Priority Matrix](outputs/figures/fig1_priority_matrix.png)

**Insight**: Product Setup and Installation Support rank highest due to strong readiness scores and favorable ROI. Payment Issue and Data Loss are gated out despite decent ROI—the risk is simply too high.

---

### Risk-Readiness Quadrant
*Strategic positioning of all 16 process steps*

![Risk-Readiness Quadrant](outputs/figures/fig3_risk_readiness_quadrant.png)

**Insight**: The ideal quadrant (High Ready / Low Risk) contains your priority targets. Red-shaded regions indicate processes that fail gate thresholds and are excluded from prioritization.

---

### Monte Carlo Simulation (n=500)
*How much do the rankings change when the assumed parameters vary?*

![Monte Carlo](outputs/figures/fig4_monte_carlo.png)

**Model Output**: "Product Setup" ranked #1 in **100% of 500 simulations** across varying weight combinations. This chart varies only the weights, so its savings stay at about $289K. A separate simulation in `src/sensitivity_analysis.py` also varies the adoption rate and agent cost. The middle 90% of its simulated annual savings is **$222K - $354K**. That range reflects assumed parameter ranges, not observed savings.

---

### Scenario Comparison
*How do recommendations change under different strategic contexts?*

![Scenario Comparison](outputs/figures/fig5_scenario_comparison.png)

**Insight**: The Compliance-Heavy scenario gates out 5 processes (vs. 2 in Baseline), reducing potential savings by $67K but significantly lowering risk exposure.

---

### Weight Sensitivity Analysis
*Are rankings stable or fragile?*

![Weight Sensitivity](outputs/figures/fig6_weight_sensitivity.png)

**Sensitivity check**: The top 3 priorities keep their positions across the 5 weight schemes shown. Lower-ranked processes move more. This tests sensitivity to the weights only, not whether the input scores or cost assumptions are accurate.

---

##  Model Architecture

### Three-Dimensional Scoring

```
Priority = Gate × (w_readiness × R + w_roi × ROI + w_risk × Safety)
```

| Dimension | Weight | What It Measures |
|-----------|--------|------------------|
| **Readiness** | 35% | Data availability, quality, process standardization, tooling |
| **ROI** | 45% | Payback period, annual savings ratio |
| **Risk** | 20% | Compliance exposure, customer harm potential, error tolerance |

### Non-Compensatory Gates

Unlike pure weighted-sum models, this framework includes **hard gates**:

- **Min Readiness Gate (50)**: Processes below this threshold are excluded—no amount of ROI can compensate for insufficient readiness
- **Max Risk Gate (70)**: High-risk processes are excluded regardless of other scores

### Parameter Assumptions

The parameters are illustrative assumptions, not verified industry benchmarks:

| Parameter | Value | Basis |
|-----------|-------|-------|
| w_readiness | 0.35 | Illustrative assumption |
| w_roi | 0.45 | Illustrative assumption; financial return weighted highest |
| w_risk | 0.20 | Illustrative assumption; high risk is also gated |
| min_readiness | 50 | Illustrative assumption; midpoint of the 0-100 scale |
| max_risk | 70 | Illustrative assumption |
| shift_full | 0.70 | Illustrative assumption |

Reproducing the results from the committed inputs does not validate these assumptions.

 **[Full Parameter Reasoning →](docs/PARAMETER_JUSTIFICATION.md)**

---

##  Results Summary

### Baseline Scenario (SCN_BASE)

| Rank | Process | Priority | Readiness | Risk | Modeled Annual Savings |
|------|---------|----------|-----------|------|----------------|
| 1 | Product setup | 93 | 100 | 0 | $28,509 |
| 2 | Installation support | 89 | 94 | 9 | $22,071 |
| 3 | Product recommendation | 85 | 94 | 9 | $22,439 |
| 4 | Battery life | 81 | 75 | 9 | $20,179 |
| 5 | Display issue | 80 | 75 | 25 | $24,524 |
| ⛔ | Payment issue | GATED | 75 | **75** | — |
| ⛔ | Data loss | GATED | 38 | **92** | — |

### Financial Summary

| Metric | Value |
|--------|-------|
| Modeled Annual Savings | **$288,651** |
| Items Prioritized | 14 of 16 |
| Items Gated (Risk) | 2 |
| Portfolio Payback | 11.1 months |

---

##  Quick Start

### Python
```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/ai-readiness-roi-simulator.git
cd ai-readiness-roi-simulator

# Install dependencies
pip install -r requirements.txt

# Run all four scenarios
python run_model.py --all

# Generate visualizations
python src/visualize_model.py
```

### MATLAB
```matlab
% Open and run
run('matlab/AI_Readiness_Model.m')
```

---

##  Project Structure

```
ai-readiness-roi-simulator/
├── data/                    # Input CSV files
│   ├── ProcessSteps.csv     # 16 automation candidates
│   ├── ScoringMetrics.csv   # 11 evaluation metrics
│   ├── StepScores.csv       # 176 scores (16 × 11)
│   ├── BusinessParams.csv   # 4 scenario configurations
│   └── StrategyParams.csv   # Dimension weights & gates
├── src/
│   ├── model.py             # Core MCDA engine
│   ├── io.py                # Data utilities
│   ├── sensitivity_analysis.py
│   └── visualize_model.py   # Matplotlib + Plotly
├── notebooks/
│   └── 01_analyze_ticket_data.py  # Ticket summary script (raw file not included)
├── matlab/
│   └── AI_Readiness_Model.m # Complete MATLAB implementation
├── outputs/
│   ├── figures/             # PNG + interactive HTML
│   ├── AIReadinessDashboard.jsx  # Interface demo (hard-coded model outputs)
│   └── ModelOutput_*.csv    # Scenario results
├── docs/
│   ├── PROJECT_PAPER.md     # Academic writeup
│   ├── PARAMETER_JUSTIFICATION.md
│   └── MODEL_ADAPTATION_GUIDE.md
└── run_model.py             # Entry point
```

---

##  Adapt for Your Domain

This framework works for **any multi-criteria prioritization problem**:

| Domain | Use Case |
|--------|----------|
| **Product** | Feature backlog prioritization |
| **Finance** | Investment portfolio selection |
| **Marketing** | Channel/campaign prioritization |
| **IT** | Technical debt ranking |
| **Procurement** | Vendor selection |
| **Healthcare** | Treatment protocol evaluation |

 **[Full Adaptation Guide →](docs/MODEL_ADAPTATION_GUIDE.md)**

---

##  Documentation

| Document | Description |
|----------|-------------|
| [PROJECT_PAPER.md](docs/PROJECT_PAPER.md) | Academic writeup |
| [PARAMETER_JUSTIFICATION.md](docs/PARAMETER_JUSTIFICATION.md) | Reasoning and basis for the parameter assumptions |
| [MODEL_ADAPTATION_GUIDE.md](docs/MODEL_ADAPTATION_GUIDE.md) | How to apply to other domains |

---

##  Built With

- **Python** (pandas, numpy, matplotlib, plotly)
- **MATLAB** (Statistics and Machine Learning Toolbox)
- **React** (Dashboard interface demonstration)
- **Input data**: Cites a Kaggle customer-support dataset (8,469 tickets); raw file not included, provenance unconfirmed (see the data notice above)

---

##  License

MIT License - See LICENSE for details.

---

##  Connect

Built by **Eddy Mkwambe** | https://www.linkedin.com/in/eddymkwambe/ | [Portfolio](https://yourportfolio.com)

*Questions or consulting inquiries? Open an issue or reach out directly.*
