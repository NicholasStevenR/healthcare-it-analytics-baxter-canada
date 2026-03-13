# Project 2: HOMECHOICE Peritoneal Dialysis Treatment Completion Analytics

**Employer:** Baxter Canada | **Role:** Data Analyst, Infusion and Renal Analytics
**Methods:** XmR Control Chart (PD Treatment Completion Rate) + p-Chart (30-Day Peritonitis Rate)
**Tools:** Python (numpy, matplotlib), SPC, ISPD Guidelines, CSN PD Adequacy Standards

---

## Business Context

Baxter Canada's HOMECHOICE and CLARIA automated peritoneal dialysis (APD) cyclers serve approximately 4,500 Canadian home PD patients. Treatment completion and peritonitis prevention are primary quality metrics aligned to International Society for Peritoneal Dialysis (ISPD) guidelines and Canadian Society of Nephrology (CSN) adequacy benchmarks. This project applied SPC to 24 months of home PD program data to detect assignable-cause variation in outcomes and support quality improvement initiatives.

---

## XmR Analysis: PD Treatment Completion Rate (X-bar = 84.2%)

The Individual (X) chart tracked the monthly proportion of prescribed PD treatments completed by home patients across Ontario renal programs. CAPD (28.4%), APD (48.4%), hybrid (14.4%), and urgent-start (8.8%) modalities were included.

**Out-of-Control Events:**

1. **Month 4 — COVID-19 Supply Chain Disruption (below LCL, 72.8%):** Supply chain disruption reduced PD solution availability, forcing 18% of patients to skip or abbreviate exchanges. Completion rate fell 11.4pp below X-bar. Response: 60-day emergency buffer stock policy implemented; bilateral supply agreements with two secondary distributors established.

2. **Month 13 — CLARIA Cycler Adoption + SHARESOURCE Remote Monitoring (above UCL, 94.4%):** Rollout of the CLARIA cycler with integrated SHARESOURCE remote monitoring enabled real-time therapy tracking and proactive nursing intervention for non-compliance. Completion rate rose 10.2pp above X-bar — a sustained improvement signal confirmed over 4 consecutive months.

3. **Month 21 — NIHB Coverage Gap / Supply Delay (below LCL, 73.2%):** An 8-week gap in Non-Insured Health Benefits (NIHB) coverage for First Nations patients caused supply delivery delays for 94 patients. Completion fell 11.0pp below X-bar. Corrective action: NIHB pre-authorization fast-track protocol implemented in collaboration with Indigenous health navigators.

---

## p-Chart Analysis: 30-Day Peritonitis Event Rate (p-bar = 4.24%, n = 250/month)

The p-chart tracked the proportion of PD patients experiencing a peritonitis episode within any 30-day window. UCL and LCL were calculated per ISPD-recommended SPC methodology.

**Out-of-Control Events:**

1. **Month 6 — Disconnect Technique Training Gap (above UCL, 7.4%):** An audit revealed that 31% of new home training graduates had not received standardised CLARIA disconnect technique certification. Peritonitis rate rose 3.2pp above UCL. Corrective action: mandatory video-validated technique certification added to home training programme.

2. **Month 14 — SHARESOURCE Remote Monitoring Intervention (below LCL, 1.8%):** Proactive nurse-initiated interventions triggered by SHARESOURCE therapy alerts — including early antibiotic prescription for cloudy effluent — reduced peritonitis rates to 1.8%, 2.4pp below LCL. This represented a sustained quality improvement signal confirmed over 5 consecutive months.

3. **Month 22 — Catheter Supply Shortage / Forced Reuse (above UCL, 7.6%):** A regional catheter supply shortage led to a small cohort of patients reusing disconnect caps beyond the manufacturer's recommended single-use limit. Peritonitis rate rose 3.4pp above UCL. Response: emergency supply escalation and patient safety advisory issued.

---

## Key Findings & Impact

- PD treatment completion averaged 84.2% — a 15.8pp gap from the 100% target, with identifiable modifiable root causes for each below-LCL signal.
- CLARIA + SHARESOURCE adoption produced the largest sustained improvement: +10.2pp completion and -2.4pp peritonitis rate simultaneously.
- Peritonitis rate of 4.24% maps to approximately 1 episode per 24 patient-months — above the ISPD target of <0.5 episodes/patient-year, validating the need for the SPC-driven monitoring programme.
- SPC analysis directly informed three policy changes: buffer stock policy, NIHB fast-track, and mandatory video certification — all implemented within the 24-month window.
