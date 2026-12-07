# Control-Effectiveness Scoring Methodology

> **Portfolio notice:** Bayshore Ridge Financial and all vendors are fictional. Scores are illustrative.

Week 1 answered "how much risk does this vendor bring in?" (inherent risk, which sets the tier). Week 2 answers "how well do their controls hold it back?" and combines the two into a **residual risk** rating. Week 3 applies this model to the four Tier 1 vendors.

## Step 1. Score each question (0-3)

| Score | Response | Meaning |
|---|---|---|
| 0 | Not in place | No control, or no answer |
| 1 | Informal / partial | Practiced but undocumented, or covers only part of scope |
| 2 | Implemented, no evidence | Documented and in use; vendor attests only |
| 3 | Implemented and evidenced | Documented, in use, and backed by evidence |

An unanswered question scores 0. N/A needs a written reason and GRC approval, and it drops out of the average.

## Step 2. Domain score

Domain score = sum of question scores / (3 x number of counted questions). The result runs from 0% to 100%.

## Step 3. Control effectiveness

Control effectiveness = sum of (domain weight x domain score). The eight domain weights total 100%:

| Domain | Weight |
|---|---|
| Data Protection & Encryption | 20% |
| Access Control & Identity | 15% |
| Incident Response & Breach Notification | 15% |
| Governance & Risk Management | 10% |
| Vulnerability & Patch Management | 10% |
| Business Continuity & Disaster Recovery | 10% |
| Fourth-Party Management | 10% |
| Privacy & Regulatory Compliance | 10% |

Data protection carries the most weight because a vendor that holds client NPI is exposed mainly through that data. Access control and incident response follow, because they decide how likely a compromise is and how fast the firm hears about it.

## Step 4. Residual risk

**Residual risk = inherent risk x (1 - 0.60 x control effectiveness)**

The 0.60 mitigation factor caps the credit controls can earn. Even a perfect questionnaire cannot cut the inherent risk by more than 60%, because answers are self-reported and a vendor's data stays exposed whatever its controls look like on paper. With a Week 1 inherent score of 4.00, perfect controls leave a residual score of 1.60.

## Step 5. Rating and key-control gate

| Residual rating | Rule |
|---|---|
| High | Any key control (K) scores 0, **or** residual score is 3.00 or more |
| Moderate | Residual score 2.00 to 2.99 |
| Low | Residual score below 2.00 |

Four key controls act as a gate, because a strong average should not hide a missing basic control:

| ID | Key control |
|---|---|
| IAM-1 | MFA on remote, privileged and administrative access |
| DAT-1 | Encryption of client data at rest |
| INC-2 | Breach notice to the client within 72 hours |
| VUL-2 | Critical vulnerabilities patched within SLA |

A key control scoring 0 also creates a finding at the severity the TPRM policy assigns, with the 30/60/90/180-day remediation clock.

## Worked example (illustrative)

A sample vendor with an inherent score of 3.40 answers the full questionnaire. Its control effectiveness comes to 74.3%, so its residual score is 3.40 x (1 - 0.60 x 0.743) = 1.88, which would be Low on the score alone. But it scored 0 on INC-2 (no contractual 72-hour breach notice), so the gate rates it **High**. The regulatory duty under SEC Regulation S-P is the reason that control gates the rating. Remediation here means getting the notice clause into the contract, not buying a tool.

The spreadsheet `Control_Effectiveness_Scoring.xlsx` runs the full calculation. Yellow cells are inputs: change the vendor's scores, inherent risk, or switch the version to "Lite" and everything recalculates.

## Link to the Week 1 policy

Reassessment cycles stay as the Week 1 policy sets them by tier. This model adds one rule: a **High** residual rating moves the vendor to the next-shorter cycle until its findings are closed, and the findings follow the policy's remediation deadlines and exception approvals.
