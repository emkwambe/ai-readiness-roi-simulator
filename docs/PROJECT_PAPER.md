# A Parameterized Multi-Criteria Decision Model for Strategic AI Investment Prioritization

## Abstract

Organizations increasingly face the challenge of allocating limited resources across competing artificial intelligence (AI) initiatives. This paper presents a parameterized Multi-Criteria Decision Analysis (MCDA) framework for systematically evaluating and prioritizing AI investments. The model employs weighted scoring across three dimensions—Readiness, Return on Investment (ROI), and Risk—with non-compensatory gates to filter unsuitable candidates. The parameters are illustrative assumptions, examined through sensitivity analysis that includes Monte Carlo simulation. In an illustrative application to 16 customer-support process categories, using volumes that total 8,469 tickets, the top-ranked process held its position in all 500 simulated parameter variations. The available ticket records look synthetic and their provenance is unconfirmed, so the results illustrate the method and are not empirical findings. The framework is designed for portability across domains including feature prioritization, vendor selection, and technical debt management.

**Keywords:** Multi-Criteria Decision Analysis, AI Strategy, ROI Modeling, Weighted Scoring, Sensitivity Analysis, Operations Research

---

## 1. Introduction

### 1.1 Problem Context

Organizations have more candidate uses for AI than they can fund at once. The fundamental question—*which processes should be automated?*—may be answered through intuition, vendor influence, or executive mandate rather than systematic analysis. That can lead to misallocated resources and to projects that start before the underlying process is ready.

### 1.2 Research Objective

This work addresses the prioritization problem through a quantitative decision framework that evaluates AI automation candidates across multiple criteria simultaneously. The model answers three essential questions:

1. **Readiness**: Is the process sufficiently mature for AI implementation?
2. **Return**: What financial value will automation deliver?
3. **Risk**: What operational, compliance, or reputational risks does automation introduce?

The framework produces a ranked priority list with actionable recommendations, to support structured discussion of resource allocation.

### 1.3 Contribution

This paper makes the following contributions:

- A fully parameterized MCDA implementation with documented formulas
- Stated reasoning for the model parameters, which are illustrative assumptions
- Sensitivity analysis of how rankings and savings respond to those assumptions
- Illustrative application to customer-support data of unconfirmed provenance
- Adaptation guidelines for cross-domain portability

---

## 2. Theoretical Foundation

### 2.1 Multi-Criteria Decision Analysis

Multi-Criteria Decision Analysis (MCDA) encompasses a family of methods for evaluating alternatives against multiple, often conflicting, objectives (Belton & Stewart, 2002). The approach is well-established in operations research, with applications spanning infrastructure planning, healthcare resource allocation, and environmental policy.

This implementation employs the Weighted Sum Model (WSM), one of the most widely used MCDA techniques. For a set of alternatives *A = {a₁, a₂, ..., aₙ}* evaluated against criteria *C = {c₁, c₂, ..., cₘ}*, the score for alternative *aᵢ* is computed as:

```
S(aᵢ) = Σⱼ wⱼ · vᵢⱼ
```

Where:
- *wⱼ* represents the weight assigned to criterion *cⱼ* (Σwⱼ = 1)
- *vᵢⱼ* represents the normalized score of alternative *aᵢ* on criterion *cⱼ*

### 2.2 Compensatory vs. Non-Compensatory Models

A key design decision in MCDA concerns whether high performance on one criterion can compensate for poor performance on another. Pure weighted sum models are fully compensatory—a sufficiently high ROI could theoretically offset unacceptable risk levels.

This framework incorporates non-compensatory **gates** that filter alternatives before scoring. Alternatives failing to meet minimum readiness thresholds or exceeding maximum risk tolerances are excluded regardless of other scores. This hybrid approach aligns with enterprise risk management principles (ISO 31000) and reflects the reality that certain deficiencies cannot be offset by other strengths.

### 2.3 Relationship to Other Parameterized Models

The mathematical structure employed here parallels parameterized models in other domains:

| Domain | Model | Parameters | Analogous Elements |
|--------|-------|------------|-------------------|
| Epidemiology | SIR/SEIR | β (transmission), γ (recovery) | Dimension weights |
| Finance | Credit Scoring | Factor weights, cutoff thresholds | Metric weights, gates |
| Economics | Cobb-Douglas | α, β (factor elasticities) | w_readiness, w_roi, w_risk |
| Options Pricing | Black-Scholes | σ (volatility), r (risk-free rate) | Risk parameters |

In each case, the model structure encodes domain knowledge through parameters that can be calibrated against empirical data or expert judgment.

---

## 3. Model Specification

### 3.1 Dimensional Structure

The model evaluates alternatives across three primary dimensions:

**Dimension 1: Readiness (R)**
Assesses whether prerequisite conditions for successful AI implementation exist. Comprised of four equally-weighted metrics:
- Data availability (M01)
- Data quality (M02)
- Process standardization (M03)
- Tool/integration readiness (M04)

**Dimension 2: Suitability (S)**
Evaluates the technical fit between the process and AI capabilities. Comprised of four metrics:
- Automation feasibility (M05, weight: 0.30)
- NLP/Pattern clarity (M06, weight: 0.25)
- Exception complexity (M07, weight: 0.20, inverted)
- Human-in-loop fit (M08, weight: 0.25)

**Dimension 3: Risk (K)**
Quantifies potential negative consequences of automation. Comprised of three metrics:
- Compliance/privacy sensitivity (M09, weight: 0.35)
- Customer harm potential (M10, weight: 0.35)
- Model error tolerance (M11, weight: 0.30, inverted)

### 3.2 Scoring Normalization

Raw scores are collected on a 1-5 Likert scale and normalized to [0, 1]:

```
v_norm = (score - scale_min) / (scale_max - scale_min) = (score - 1) / (5 - 1)
```

For metrics where higher values indicate worse outcomes (e.g., exception complexity), the normalized score is inverted when computing dimension scores but preserved when computing risk.

### 3.3 Dimension Score Computation

For each dimension *d* containing metrics *M_d*:

```
Score_d = 100 × Σ(w_m · v_m_adj) / Σ(w_m)
```

Where *v_m_adj* applies direction adjustment:
- HigherBetter: v_m_adj = v_m
- HigherWorse: v_m_adj = 1 - v_m

### 3.4 ROI Computation

Financial return is modeled through cost displacement:

```
Monthly Manual Cost = V × H × C × O
```

Where:
- V = Monthly ticket/task volume
- H = Average handle time (hours)
- C = Fully-loaded agent cost per hour
- O = Overhead multiplier

```
Monthly Savings = Manual Cost × α × φ
```

Where:
- α = Automation shift rate (Full: 0.70, Partial: 0.40, Assist: 0.20)
- φ = Adoption rate (default: 0.80)

```
Payback Period = Implementation Cost / Monthly Savings
ROI Ratio = Annual Savings / Implementation Cost
```

### 3.5 Priority Score with Gates

The final priority score applies strategy weights and non-compensatory gates:

```
Priority = G × (w_R · R + w_ROI · ROI + w_K · (100 - K))
```

Where the gate function G is defined as:

```
G = 1  if R ≥ R_min AND K ≤ K_max
G = 0  otherwise
```

---

## 4. Parameter Assumptions

The values below are illustrative assumptions. They were not estimated from data or taken from verified industry benchmarks. See `docs/PARAMETER_JUSTIFICATION.md` for the reasoning.

### 4.1 Dimension Weights

| Parameter | Value | Justification |
|-----------|-------|---------------|
| w_readiness | 0.35 | Illustrative assumption; weakest candidates are already gated |
| w_roi | 0.45 | Illustrative assumption; financial return weighted highest |
| w_risk | 0.20 | Illustrative assumption; risk is gated, so residual risk is weighted lower |

### 4.2 Gate Thresholds

| Parameter | Value | Justification |
|-----------|-------|---------------|
| min_readiness | 50 | Illustrative assumption; midpoint of the 0-100 scale |
| max_risk | 70 | Illustrative assumption; a judgment on the 0-100 scale |

### 4.3 Automation Shift Rates

| Type | Rate | Justification |
|------|------|---------------|
| Full Automation | 0.70 | Illustrative assumption |
| Partial Automation | 0.40 | Illustrative assumption |
| AI Assist | 0.20 | Illustrative assumption |

---

## 5. Illustrative Results

### 5.0 Data and Limitations

- **Ticket data:** The project cites a Kaggle customer-support dataset of 8,469 tickets. The raw file is not included. A public copy of what appears to be the same dataset looks synthetic, and it is not confirmed that the tickets represent real events.
- **Process inputs:** The ticket volumes in `data/ProcessSteps.csv` total 8,469. The origin of its handling-time, response-time and satisfaction values is not documented, and the handling times do not match the calculation in `notebooks/01_analyze_ticket_data.py`.
- **Scores and costs:** Readiness, suitability and risk scores are analyst-assigned. Costs, monthly volumes and adoption rates are assumptions.
- **Ticket script:** `notebooks/01_analyze_ticket_data.py` cannot run end-to-end as published, because the ticket file is absent. Its hard-coded input and output paths also require local configuration.
- **Simulation scenarios:** `python run_model.py --all` reproduces the four committed scenarios below from the included input files.
- **What reproduction shows:** Reproducing the simulations confirms the calculations. It does not validate the undocumented ticket data or the external parameter assumptions. The savings, ROI and payback figures are model estimates, not observed outcomes.

### 5.1 Baseline Scenario Rankings

| Rank | Process Step | Priority | Readiness | Risk | Modeled Annual Savings |
|------|--------------|----------|-----------|------|----------------|
| 1 | Product setup | 93 | 100 | 0 | $28,509 |
| 2 | Installation support | 89 | 94 | 9 | $22,071 |
| 3 | Product recommendation | 85 | 94 | 9 | $22,439 |
| 4 | Battery life | 81 | 75 | 9 | $20,179 |
| 5 | Display issue | 80 | 75 | 25 | $24,524 |

### 5.2 Financial Summary

| Metric | Value |
|--------|-------|
| Modeled Annual Savings | $288,651 |
| Assumed Implementation Cost | $266,200 |
| Modeled ROI Ratio | 1.08x |
| Modeled Payback Period | 11.1 months |

### 5.3 Scenario Comparison

| Scenario | Items Prioritized | Items Gated | Modeled Annual Savings | Modeled Payback |
|----------|-------------------|-------------|----------------|---------|
| Baseline | 14 | 2 | $288,651 | 11.1 mo |
| Cost Pressure | 14 | 2 | $423,563 | 6.3 mo |
| High Growth | 13 | 3 | $582,384 | 6.1 mo |
| Compliance Heavy | 11 | 5 | $221,601 | 15.1 mo |

---

## 6. Sensitivity Analysis

### 6.1 Monte Carlo Simulation (n=500)

These figures come from `src/sensitivity_analysis.py`, which varies the weights, adoption rate and agent cost. The chart in `outputs/figures/fig4_monte_carlo.png` varies only the weights, so it shows constant savings of about $289K.

| Metric | Value |
|--------|-------|
| Mean Simulated Annual Savings | $286,000 |
| Standard Deviation | $40,000 |
| Middle 90% of Simulated Savings | [$222K, $354K] |
| "Product Setup" Ranked #1 | 500/500 (100%) |

The simulation varies assumed parameter ranges. It tests how sensitive the rankings are to those assumptions, not whether the inputs or savings are accurate.

### 6.2 Weight Sensitivity

Top two priorities remained stable across all seven tested weight combinations, so the order of those two is not sensitive to the tested weights. Lower-ranked processes moved more: "Account access" ranged from #4 to #13. This does not test the accuracy of the input scores or cost assumptions.

---

## 7. Conclusion

This paper presented a parameterized MCDA framework for AI investment prioritization. In an illustrative application to customer-support data of unconfirmed provenance, the top two candidates kept their positions across the tested weights. Validating the framework would require documented operational data, supported parameter values and measured outcomes. The mathematical structure is portable to any multi-criteria prioritization problem.

---

## References

Belton, V., & Stewart, T. (2002). *Multiple Criteria Decision Analysis*. Springer.
ISO. (2018). *ISO 31000:2018 Risk Management Guidelines*.
NIST. (2023). *AI Risk Management Framework*.
