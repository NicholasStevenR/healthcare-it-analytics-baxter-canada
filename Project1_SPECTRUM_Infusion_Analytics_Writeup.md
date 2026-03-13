# Project 1: SPECTRUM Infusion Drug Library Compliance Analytics

**Employer:** Baxter Canada | **Role:** Data Analyst, Infusion and Renal Analytics
**Methods:** XmR Control Chart (Drug Library Compliance Rate) + p-Chart (Soft-Limit Override Rate)
**Tools:** Python (numpy, matplotlib), SPC, ISMP Canada Guardrails Framework

---

## Business Context

Baxter Canada's SPECTRUM Infusion System with Dose Error Reduction Software (DERS) is deployed across ICU, oncology, medical/surgical, and emergency departments in Canadian hospitals. Ensuring pump compliance with the drug library — and minimising soft-limit overrides — is a core patient safety KPI aligned to ISMP Canada's high-alert medication standards. This project applied SPC to 24 months of infusion event data to identify assignable-cause variation and support library governance.

---

## XmR Analysis: Drug Library Compliance Rate (X-bar = 88.4%)

The Individual (X) chart tracked monthly SPECTRUM pump drug library compliance across all care settings. Control limits were derived as X-bar ± 3σ (σ = MR-bar / 1.128).

**Out-of-Control Events:**

1. **Month 5 — Formulary Expansion Without Library Update (below LCL, 78.2%):** A hospital formulary expansion added 14 new high-alert medications without a corresponding DERS library update. Compliance dropped 10.2pp below X-bar. Root cause confirmed via change management audit; corrective action: mandatory library review gate added to formulary change process.

2. **Month 13 — DERS v7.2 Library Optimisation (above UCL, 96.8%):** Deployment of the DERS v7.2 update consolidated redundant drug entries, tightened dosing parameters, and resolved 38 pump-library mismatches. Compliance rose 8.4pp above X-bar. Sustained improvement confirmed over 3 subsequent months.

3. **Month 21 — ICU Travel Nurse Onboarding Gap (below LCL, 77.8%):** A cohort of 22 agency ICU nurses joined without completing SPECTRUM certification training. Compliance fell 10.6pp below X-bar. Corrective action: mandatory pump certification added to agency onboarding checklist; compliance restored within 6 weeks.

**Analytical Value:** XmR distinguished seasonal noise from structural shifts — the library optimisation and onboarding gap represented true process changes, each requiring different interventions (technical vs. educational).

---

## p-Chart Analysis: Soft-Limit DERS Override Rate (p-bar = 6.24%, n = 500/month)

The p-chart tracked the proportion of infusion events triggering a soft-limit DERS alert that was overridden by the clinician. UCL and LCL were calculated as p-bar ± 3√(p-bar(1−p-bar)/n).

**Out-of-Control Events:**

1. **Month 6 — Opioid Formulary Update (above UCL, 9.4%):** An opioid analgesic formulary update tightened soft-limit thresholds without corresponding clinical communication. Override rate increased 3.2pp above UCL. Action: targeted pharmacy-nursing education session; override rate returned to baseline within 4 weeks.

2. **Month 14 — Library Re-Optimisation (below LCL, 3.6%):** Following the DERS v7.2 update, re-rationalised dosing thresholds reduced clinically unnecessary soft-limit alerts. Override rate fell 2.9pp below LCL — a favourable signal confirming alert specificity improvement.

3. **Month 22 — New ICU Nurse Cohort (above UCL, 9.6%):** Following the onboarding gap identified in the XmR chart, the same cohort generated elevated override rates (3.4pp above UCL) due to unfamiliarity with DERS alert logic. Addressed through targeted simulation training.

---

## Key Findings & Impact

- Drug library compliance averaged 88.4% — identifying a 11.6pp gap from the ISMP Canada 100% compliance target.
- SPC analysis isolated three distinct root causes: change management failure, technology improvement, and workforce onboarding — each requiring a different response.
- Override rate reduction from 9.4% to 3.6% following library optimisation represents a 62% relative improvement in DERS alert specificity.
- Results presented to Pharmacy and Patient Safety committees; library governance framework updated with SPC-based monitoring cycle.
