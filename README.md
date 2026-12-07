# Third-Party Risk Management (TPRM) Home Lab

![TPRM Home Lab, Week 1](images/title-image.png)

A four-week portfolio project that builds a complete third-party risk management program for **Bayshore Ridge Financial**, a fictional Tampa-based wealth-management firm and SEC-registered investment adviser (about 400 employees).

> **Portfolio notice:** Bayshore Ridge Financial and every vendor in this repo are fictional. All names, scores, and results are illustrative and were created to demonstrate GRC skills.

📝 **Write-up:** [Building a Third-Party Risk Program from Scratch, Week 1](https://medium.com/@rbroad47/building-a-third-party-risk-program-from-scratch-week-1-policy-and-vendor-tiering-35041e666928) on Medium
📝 **Week 2 write-up:** [Building a Third-Party Risk Program from Scratch, Week 2: Scoring How Well Vendors Control Their Risk](https://medium.com/@rbroad47/building-a-third-party-risk-program-from-scratch-week-2-scoring-how-well-vendors-control-their-c8a95cdbbc72) on Medium
👤 **Author:** Russell "Dusty" Broad, CISA, Security+ · [Medium](https://medium.com/@rbroad47)

---

## Why TPRM

Most breaches that reach the news start at a vendor. Regulators now expect firms to prove they oversee the companies that touch their data. For an investment adviser, the 2024 amendments to SEC Regulation S-P require written service-provider oversight, including notice from a vendor within 72 hours of a breach. This lab builds that program end to end: policy, inventory, tiering, due diligence, findings, and reporting.

## Project roadmap

| Week | Deliverables | Status |
| --- | --- | --- |
| 1 | TPRM policy and procedure; vendor inventory with inherent-risk tiering | ✅ Complete |
| 2 | Vendor security questionnaire (full and lite) and control-effectiveness scoring | ✅ Complete |
| 3 | Assessments of the four Tier 1 vendors; findings, remediation, and exception logs | 🔜 Next |
| 4 | Executive risk dashboard and program summary | Planned |

## Week 1 deliverables

### 1. TPRM Policy & Procedure
[`policy/TPRM_Policy_and_Procedure.md`](policy/TPRM_Policy_and_Procedure.md) · [Word version](policy/TPRM_Policy_and_Procedure.docx)

- Scope, roles, and a RACI across six lifecycle stages
- Ten policy statements (inventory, tiering, due diligence before contract, 72-hour breach notice, fourth parties, exit)
- Due diligence and reassessment requirements by tier
- Finding severities with 30/60/90/180-day remediation deadlines and an exception approval matrix
- Framework mapping to NIST CSF 2.0 (GV.SC), NIST SP 800-53 (SR, SA-9), ISO/IEC 27001:2022 (A.5.19–A.5.23), SOC 2 (CC9.2), and SEC Regulation S-P

![Vendor lifecycle](images/vendor-lifecycle.png)

### 2. Vendor Inventory & Risk Tiering
[`vendor-inventory/Vendor_Inventory_and_Risk_Tiering.xlsx`](vendor-inventory/Vendor_Inventory_and_Risk_Tiering.xlsx) · [CSV](vendor-inventory/vendor_inventory.csv)

![Vendor inventory](images/vendor-inventory.png)

Sixteen fictional vendors scored on five weighted factors:

| Factor | Weight |
| --- | --- |
| Data sensitivity | 30% |
| Operational criticality | 25% |
| System access | 20% |
| Regulatory exposure | 15% |
| Concentration (how hard to replace) | 10% |

The weighted score (1.00–4.00) sets the tier. Formulas also apply two override floors and pull in the due-diligence package and reassessment cycle for each tier.

| Tier | Score | Vendors |
| --- | --- | --- |
| Tier 1, Critical | 3.25+ | 4 (custodian, 401(k) recordkeeper, managed IT provider, cloud host) |
| Tier 2, High | 2.50–3.24 | 6 |
| Tier 3, Moderate | 1.75–2.49 | 4 |
| Tier 4, Low | under 1.75 | 2 |

**Two judgment calls worth noting**

- **Harbor Shred Co.** (document destruction) scores 2.20, which is Moderate. It handles paper with client NPI, so the data-sensitivity override floors it at **Tier 2**. A pure weighted score would have under-tiered it.
- **Evergreen Facilities** (janitorial) scores 1.70, which is Low. Its crew has after-hours access to an office with paper client files, so GRC raised it to **Tier 3** and recorded the reason, as the policy requires.

## Week 2 deliverables

Week 1 measured how much risk each vendor brings in (inherent risk). Week 2 measures how well each vendor controls it, then combines the two into a residual risk rating.

### 3. Vendor Security Questionnaire
[`questionnaire/Vendor_Security_Questionnaire.md`](questionnaire/Vendor_Security_Questionnaire.md) · [CSV](questionnaire/vendor_questionnaire.csv)

- 40 questions across eight domains for Tier 1 and Tier 2 vendors
- A 13-question lite version for Tier 3 vendors
- Four key controls (MFA, encryption at rest, 72-hour breach notice, critical patching within SLA)
- Every answer uses a 0-3 scale that separates "we do this" from "here is the evidence"

### 4. Control-Effectiveness Scoring
[`scoring/Control_Effectiveness_Scoring_Methodology.md`](scoring/Control_Effectiveness_Scoring_Methodology.md) · [Workbook](scoring/Control_Effectiveness_Scoring.xlsx)

- Eight weighted domains, with data protection weighted highest at 20%
- Residual risk = inherent risk x (1 - 0.60 x control effectiveness)
- A key-control gate: any key control scoring 0 rates the vendor High, whatever the average says

![Week 2 scoring results](images/week2-scoring-results.png)

The worked example is a sample vendor with 74.3% control effectiveness and a residual score of 1.88, which would look Low. It scored 0 on the 72-hour breach notice, so the gate rates it **High**.

## Repo structure

```
tprm-home-lab/
├── README.md
├── images/
│   ├── title-image.png
│   ├── vendor-lifecycle.png
│   ├── vendor-inventory.png
│   ├── scoring-weights.png
│   ├── tier-thresholds.png
│   └── week2-scoring-results.png
├── policy/
│   ├── TPRM_Policy_and_Procedure.md
│   └── TPRM_Policy_and_Procedure.docx
├── vendor-inventory/
│   ├── Vendor_Inventory_and_Risk_Tiering.xlsx
│   └── vendor_inventory.csv
├── questionnaire/
│   ├── Vendor_Security_Questionnaire.md
│   └── vendor_questionnaire.csv
└── scoring/
    ├── Control_Effectiveness_Scoring_Methodology.md
    └── Control_Effectiveness_Scoring.xlsx
```

## Related projects

- [NIST 800-171 / CMMC Home Lab](https://github.com/Rbroad47/nist-800-171-cmmc-home-lab): SSP, control assessment, POA&M, and policies for a mock CUI environment
