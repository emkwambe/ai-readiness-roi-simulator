# Parameter Justification & Calibration Guide

## Overview

This document explains the reasoning behind the parameters used in the AI Readiness & ROI Simulator.

> **Basis of the parameters:** The weights, gates, automation shift rates, adoption rate and implementation costs are **illustrative assumptions** chosen by the analyst. They were not estimated from data or taken from verified industry benchmarks. Earlier versions of this document attributed specific figures to consulting and vendor research. Those figures could not be verified against accessible primary sources and have been removed. Two external figures were verified and are linked where they are used: the BLS median wage (Section 4.3) and the GDPR maximum fine (Section 3.3).
>
> Reproducing the model's results from the committed inputs shows that the calculations are consistent. It does not show that these assumptions are valid. Replace them with your own organization's data before using the model for a decision.

Each parameter is:

1. **Defined** - What it measures and why it matters
2. **Explained** - The reasoning behind the assumed value
3. **Bounded** - Suggested ranges (also assumptions) and edge cases
4. **Calibratable** - How to adjust based on organizational data

---

## 1. Scoring Dimension Weights

### 1.1 The Weight Selection Problem

In weighted scoring models, weight selection is the most scrutinized parameter choice. Common approaches include:

| Method | Description | When to Use |
|--------|-------------|-------------|
| **Equal Weights** | All criteria = 1/n | No prior knowledge; baseline |
| **Expert Elicitation** | Domain experts assign weights | Most common in practice |
| **Data-Driven (AHP/ANP)** | Pairwise comparisons → eigenvector | When stakeholder consensus needed |
| **Regression-Based** | Fit weights to historical outcomes | When outcome data exists |

**Our Approach:** Analyst-assigned illustrative weights, examined with scenario-based sensitivity analysis. No expert panel was surveyed and no outcome data was fitted.

---

### 1.2 Baseline Weights: Readiness (35%), ROI (45%), Risk (20%)

#### ROI Weight = 0.45 (Highest)

**Reasoning (illustrative assumption):**
- The model is meant to support an investment decision, so expected financial return gets the largest weight
- The specific value 0.45 is a judgment, not an estimate

**Suggested Range:** 0.30 - 0.60
- Below 0.30: Organization may be pursuing "innovation theater"
- Above 0.60: May underweight implementation feasibility

---

#### Readiness Weight = 0.35 (Second)

**Reasoning (illustrative assumption):**
- Automation depends on usable data and a reasonably standardized process
- Readiness is weighted below ROI because the readiness gate already removes the weakest candidates
- The specific value 0.35 is a judgment, not an estimate

**Suggested Range:** 0.25 - 0.45
- Below 0.25: Ignoring implementation reality
- Above 0.45: Over-indexing on preparation vs. action

---

#### Risk Weight = 0.20 (Lowest in Baseline)

**Reasoning (illustrative assumption):**
- Risk is a **gate**, not just a weight: candidates above the risk threshold are filtered before ranking
- The weight therefore applies only to the risk that remains after gating
- The specific value 0.20 is a judgment. ISO 31000 and the NIST AI RMF are general risk-management references and do not prescribe it

**Suggested Range:** 0.10 - 0.40
- Below 0.10: Reckless automation
- Above 0.40: Risk-averse paralysis (see SCN_COMPLIANCE scenario)

---

### 1.3 Scenario-Specific Weight Rationale

| Scenario | Weights (R/ROI/Risk) | Rationale |
|----------|---------------------|-----------|
| **Baseline** | 35/45/20 | Balanced; typical enterprise |
| **Cost Pressure** | 25/60/15 | Aggressive cost reduction mandate; higher risk tolerance |
| **High Growth** | 40/40/20 | Scaling requires solid foundation; balanced value |
| **Compliance Heavy** | 30/35/35 | Regulated industry; risk dominates (healthcare, finance) |

**Illustrative Weight Profiles (assumptions, not benchmarks):**

| Industry | Example R/ROI/Risk | Reasoning |
|----------|-------------------|--------|
| Technology/SaaS | 30/50/20 | High risk tolerance, growth focus |
| Financial Services | 35/30/35 | Regulatory pressure, compliance costs |
| Healthcare | 40/25/35 | Patient safety, HIPAA constraints |
| Retail/E-commerce | 25/55/20 | Speed to market, competitive pressure |
| Government | 45/25/30 | Process compliance, accountability |

---

## 2. Gate Parameters

### 2.1 Minimum Readiness Gate

**Parameter:** `min_readiness_gate` (default: 50)

**Definition:** Process steps scoring below this threshold on Readiness are excluded from prioritization regardless of ROI potential.

**Justification:**
The gate keeps poorly prepared processes out of the ranking, however attractive their ROI looks.

**Gate = 50 Rationale (illustrative assumption):**
- 50 is the midpoint of the 0-100 readiness scale
- It is not a success probability, and no relationship between readiness score and success rate has been estimated

**Scenario Variations:**
| Scenario | Gate | Rationale |
|----------|------|-----------|
| Baseline | 50 | Standard threshold |
| Cost Pressure | 40 | Accept higher implementation risk for ROI |
| High Growth | 55 | Can't afford failed implementations while scaling |
| Compliance | 60 | Regulatory scrutiny requires higher confidence |

---

### 2.2 Maximum Risk Gate

**Parameter:** `max_risk_gate` (default: 70)

**Definition:** Process steps scoring above this threshold on Risk are excluded regardless of other factors.

**Justification:**
Risk gating is a **non-compensatory** decision rule—high risk cannot be offset by high ROI. This aligns with:

- **Loss aversion (Kahneman & Tversky, 1979):** Losses loom larger than gains
- **Risk appetite:** An organization may treat certain risks as "no-go" regardless of upside
- **Prohibited activities:** Some activities may be ruled out, not just penalized

These ideas support having a gate. They do not establish the value 70, which is an illustrative assumption.

**Risk Score Interpretation:**
| Risk Score | Interpretation | Recommended Action |
|------------|----------------|-------------------|
| 0-30 | Low risk | Automate freely |
| 31-50 | Moderate risk | Automate with monitoring |
| 51-70 | Elevated risk | Automate with human-in-loop |
| 71-100 | High risk | Do not automate; human-only |

**Gate = 70 Rationale:**
- Allows elevated-risk processes with safeguards
- Blocks truly high-risk processes (financial decisions, safety-critical)
- The value is a judgment on the 0-100 risk scale, not a percentile or an estimate from data

---

## 3. Metric Weights Within Dimensions

### 3.1 Readiness Dimension (4 metrics, equal weights)

| Metric | Weight | Justification |
|--------|--------|---------------|
| Data Availability | 0.25 | Foundation—no data, no automation |
| Data Quality | 0.25 | Garbage in = garbage out |
| Process Standardization | 0.25 | Variability is the enemy of automation |
| Tool Integration | 0.25 | Technical feasibility constraint |

**Why Equal Weights?**
- Readiness is a **conjunctive** requirement—weakness in any area is fatal
- There is no outcome data in this project to support unequal weights
- Equal weighting is a common simple baseline for linear models (see Dawes, 1979)

---

### 3.2 Suitability Dimension (4 metrics)

| Metric | Weight | Justification |
|--------|--------|---------------|
| Automation Feasibility | 0.30 | Primary determinant—can it be done? |
| NLP/Pattern Clarity | 0.25 | Language-based automation depends on consistency |
| Exception Complexity | 0.20 | Edge cases determine human workload |
| Human-in-Loop Fit | 0.25 | Hybrid approaches often outperform full automation |

**Feasibility Overweighted (0.30) Because:**
- Infeasible automation wastes all investment
- Other factors matter only if automation is possible

---

### 3.3 Risk Dimension (3 metrics)

| Metric | Weight | Justification |
|--------|--------|---------------|
| Compliance/Privacy | 0.35 | Regulatory fines can exceed project value |
| Customer Harm | 0.35 | Brand damage and churn are existential |
| Error Tolerance | 0.30 | Determines recoverability |

**Compliance and Customer Harm Equally Weighted (0.35) Because:**
- Both represent catastrophic risk categories
- Fines can be large: for the most serious infringements, GDPR allows up to EUR 20 million or, for an undertaking, up to 4% of total worldwide annual turnover, whichever is higher ([Regulation (EU) 2016/679 (GDPR), Article 83(5)](https://gdpr-info.eu/art-83-gdpr/))
- Poor automated service may cause customers to leave; no churn rate is assumed or estimated here

These points explain the ordering. The 0.35 and 0.30 values are illustrative assumptions.

---

## 4. ROI Model Parameters

### 4.1 Automation Shift Rates

**Definition:** Percentage of manual work that shifts to AI for each automation type.

| Automation Type | Shift Rate | Basis |
|-----------------|------------|-------|
| Full | 70% | Illustrative assumption: most work shifts, with human fallback |
| Partial | 40% | Illustrative assumption: work is shared between AI and staff |
| Assist | 20% | Illustrative assumption: AI supports staff, who still do most of the work |

**Why Not 100% for Full Automation?**
- Edge cases always require human handling
- System downtime and errors create fallback volume
- Some customers prefer human contact

---

### 4.2 Adoption Rate

**Parameter:** `automation_adoption_rate` (default: 0.80)

**Definition:** Percentage of theoretical automation potential actually realized.

**Justification:**
Automation projects may not achieve all of their projected benefits, for example because of:
- Change management resistance
- Integration challenges
- Scope creep during implementation
- Training and ramp-up period

No verified benchmark is used for this value.

**Default = 0.80 Rationale:**
- Assumes reasonably mature organization
- An illustrative assumption, not a measured or benchmarked rate
- Scenario-adjustable for context

---

### 4.3 Cost Parameters

| Parameter | Default | Justification |
|-----------|---------|---------------|
| `agent_cost_per_hour` | $28 | BLS median wage plus assumed loadings (derivation below) |
| `overhead_multiplier` | 1.15 | Assumed: management, facilities, tools (15% of direct labor) |
| `base_implementation_cost` | $25,000 | Assumed: per-process AI implementation (vendor + internal) |

**Agent Cost Derivation:**
- Verified: U.S. median hourly wage for customer service representatives, May 2022 = $18.16 ([BLS, *Occupational Employment and Wages, May 2022: 43-4051 Customer Service Representatives*](https://www.bls.gov/oes/2022/may/oes434051.htm))
- Assumed benefits loading: 30% (healthcare, PTO, retirement)
- Fully loaded: $18.16 × 1.30 = $23.61
- Assumed supervision/management overhead of 18%: $23.61 × 1.18 = $27.86 ≈ $28

**Illustrative Implementation Cost Breakdown (assumptions, not vendor quotes):**

| Cost Component | Assumed Range | Note |
|----------------|----------|--------|
| Vendor/platform fees | $10,000-15,000 | Per-process |
| Integration development | $5,000-10,000 | 40-80 dev hours |
| Training and change management | $3,000-5,000 | Per-process |
| Testing and validation | $2,000-5,000 | QA cycles |
| **Total Range** | **$20,000-35,000** | |

---

## 5. Sensitivity Analysis Framework

### 5.1 Purpose

Sensitivity analysis answers: **"How much do the rankings and savings change when the assumed parameters change?"** It does not test whether the assumptions or the input data are accurate.

This is critical because:
- Parameters are assumptions, not ground truth
- Stakeholders may disagree on weights
- Conditions change over time

### 5.2 Key Sensitivity Tests

| Test | Parameters Varied | Question Answered |
|------|-------------------|-------------------|
| **Weight Sensitivity** | w_readiness, w_roi, w_risk | Do top priorities change with different strategies? |
| **Gate Sensitivity** | min_readiness, max_risk | How many items move in/out of consideration? |
| **Cost Sensitivity** | agent_cost, impl_cost | How does ROI change with cost assumptions? |
| **Adoption Sensitivity** | adoption_rate | What's the downside if adoption is slower? |

### 5.3 Interpreting Sensitivity Results

**Stable Ranking:** Keeps its position across the tested parameter ranges
- Example: "Product setup" ranks #1 in all 7 tested weight schemes and in all 500 simulations

**Sensitive Ranking:** Position depends heavily on parameter choices
- Example: "Account access" ranges from #4 to #13 across the 7 tested weight schemes

**Reading the Results:** A stable ranking is stable only within the tested ranges and for the given input scores. Scrutinize sensitive rankings, and validate the inputs before acting on either.

---

## 6. Proposed Validation Approach

The checks below are proposals. None of them has been carried out for this project.

### 6.1 Face Validity

**Test:** Do experts agree with the rankings?
- Present top 5 and bottom 5 to domain experts
- Calculate agreement rate (target: >80%)

### 6.2 Construct Validity

**Test:** Do scores correlate with expected proxies?
- Readiness score should correlate with process maturity (CMM level)
- Risk score should correlate with escalation rates
- ROI score should correlate with automation success in similar orgs

### 6.3 Predictive Validity (Post-Implementation)

**Test:** Do high-priority items actually deliver projected value?
- Track implemented projects
- Compare actual vs. predicted savings
- Calibrate parameters based on variance

### 6.4 Calibration Cycle

```
Initial Parameters (illustrative assumptions)
        ↓
Run Model → Generate Priorities
        ↓
Implement Top Priorities
        ↓
Measure Actual Outcomes
        ↓
Compare to Predictions
        ↓
Adjust Parameters ← Feedback Loop
        ↓
Re-run Model (improved)
```

---

## 7. Limitations and Assumptions

### 7.1 Key Assumptions

1. **Unvalidated inputs:** Parameter values are illustrative assumptions, and the ticket data has unconfirmed provenance
2. **Linearity:** Weighted sum assumes linear relationship between scores and value
3. **Compensatory:** High ROI can compensate for moderate readiness (within gates)
4. **Independence:** Metrics are assumed independent (no interaction effects)
5. **Static:** Parameters don't change during implementation

### 7.2 Known Limitations

| Limitation | Impact | Mitigation |
|------------|--------|------------|
| No learning curve modeling | May underestimate early costs | Test lower adoption rates |
| No dependency modeling | Ignores process interactions | Manual sequencing review |
| Point estimates | Base scenarios carry no uncertainty | Sensitivity analysis |
| Manual scoring | Subjective assessment | Multiple scorer averaging |

### 7.3 When to Update Parameters

| Trigger | Action |
|---------|--------|
| New verified research | Review and adjust assumptions |
| Post-implementation data | Calibrate shift rates and costs |
| Organizational change | Re-elicit strategy weights |
| Regulatory change | Adjust risk weights and gates |

---

## 8. References

### Academic

1. Dawes, R. M. (1979). "The robust beauty of improper linear models in decision making." *American Psychologist*, 34(7), 571-582.
2. Kahneman, D., & Tversky, A. (1979). "Prospect theory: An analysis of decision under risk." *Econometrica*, 47(2), 263-291.
3. Saaty, T. L. (1980). *The Analytic Hierarchy Process.* McGraw-Hill.

### Verified External Figures

4. U.S. Bureau of Labor Statistics. *Occupational Employment and Wages, May 2022: 43-4051 Customer Service Representatives.* https://www.bls.gov/oes/2022/may/oes434051.htm
5. European Union. *Regulation (EU) 2016/679 (General Data Protection Regulation), Article 83.* https://gdpr-info.eu/art-83-gdpr/

### Standards

6. ISO 31000:2018. Risk Management Guidelines.
7. NIST AI Risk Management Framework (AI RMF 1.0). January 2023.

---

## Appendix: Parameter Quick Reference

```yaml
# All values and ranges are illustrative assumptions

# Dimension Weights (must sum to 1.0)
weights:
  readiness: 0.35   # Range: 0.25-0.45
  roi: 0.45         # Range: 0.30-0.60
  risk: 0.20        # Range: 0.10-0.40

# Gates (non-compensatory thresholds)
gates:
  min_readiness: 50  # Range: 40-60
  max_risk: 70       # Range: 55-75

# Automation Shift Rates
shift_rates:
  full: 0.70        # Range: 0.60-0.80
  partial: 0.40     # Range: 0.30-0.50
  assist: 0.20      # Range: 0.15-0.25

# Adoption Rate
adoption_rate: 0.80  # Range: 0.60-0.90

# Cost Parameters
costs:
  agent_per_hour: 28         # Adjust for geography
  overhead_multiplier: 1.15  # Range: 1.10-1.25
  base_implementation: 25000 # Per-process estimate
```

---

*Document Version: 1.0*
*Originally written January 2025; parameter basis revised December 2026*
*Model Version: ai-readiness-roi v1.0*
