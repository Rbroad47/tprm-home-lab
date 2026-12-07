# Vendor Security Questionnaire (Full and Lite)

> **Portfolio notice:** Bayshore Ridge Financial and all vendors are fictional. Created to demonstrate GRC skills.

Part of Week 2 of the TPRM Home Lab. The full questionnaire (40 questions, 8 domains) is sent to Tier 1 and Tier 2 vendors. The lite version (13 questions, marked **L**) goes to Tier 3 vendors. Tier 4 vendors receive no questionnaire. Questions marked **K** are key controls (see the scoring methodology).

## How vendors answer

Vendors pick one response per question and attach evidence where they can.

| Score | Response | Meaning |
|---|---|---|
| 0 | Not in place | No control, or no answer |
| 1 | Informal / partial | Practiced but undocumented, or covers only part of scope |
| 2 | Implemented, no evidence | Documented and in use; vendor attests but has not shown evidence |
| 3 | Implemented and evidenced | Documented, in use, and backed by evidence (report, screenshot, log, policy) |

Add a **N/A** only with a written reason, and GRC must approve it. An N/A removes the question from the domain average.

## Governance & Risk Management (10% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| GOV-1 | Does the vendor maintain a board- or executive-approved information security policy, reviewed at least annually? | L |  |
| GOV-2 | Is there a named individual accountable for information security (CISO or equivalent)? |  |  |
| GOV-3 | Does the vendor run a documented risk assessment at least annually and track remediation? |  |  |
| GOV-4 | Does the vendor hold an independent attestation (SOC 2 Type II, ISO 27001) covering the in-scope service? | L |  |
| GOV-5 | Are employees and contractors background-checked and trained on security at hire and annually? |  |  |

## Access Control & Identity (15% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| IAM-1 | Is multi-factor authentication required for all remote, privileged, and administrative access? | L | K |
| IAM-2 | Is access granted on least privilege and reviewed at least quarterly? | L |  |
| IAM-3 | Is access removed within one business day of termination or role change? |  |  |
| IAM-4 | Are privileged accounts separately managed, logged, and monitored? |  |  |
| IAM-5 | Does the client's data stay logically separated from other customers' data? |  |  |

## Data Protection & Encryption (20% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| DAT-1 | Is client data encrypted at rest using current industry-standard algorithms? | L | K |
| DAT-2 | Is client data encrypted in transit (TLS 1.2 or higher) on all external connections? | L |  |
| DAT-3 | Are encryption keys managed under documented procedures with restricted access and rotation? |  |  |
| DAT-4 | Is there a documented data retention and secure-disposal process that covers backups? |  |  |
| DAT-5 | Is client data kept out of non-production environments, or masked when it is used there? |  |  |

## Incident Response & Breach Notification (15% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| INC-1 | Does the vendor maintain a tested incident response plan with defined roles? | L |  |
| INC-2 | Is the vendor contractually able to notify the client of a confirmed breach within 72 hours? | L | K |
| INC-3 | Is 24x7 security monitoring (SIEM or managed detection) in place for in-scope systems? |  |  |
| INC-4 | Has the incident response plan been exercised in the last 12 months, with lessons captured? |  |  |
| INC-5 | Does the vendor disclose past security incidents that affected customers in the last 3 years? |  |  |

## Vulnerability & Patch Management (10% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| VUL-1 | Are authenticated vulnerability scans run at least monthly on in-scope systems? | L |  |
| VUL-2 | Are critical vulnerabilities patched within a defined SLA (for example 15 days)? | L | K |
| VUL-3 | Is an independent penetration test performed at least annually, with findings tracked to closure? |  |  |
| VUL-4 | Are endpoints protected by EDR with central management? |  |  |
| VUL-5 | Is a secure development lifecycle followed, including code review and dependency scanning? |  |  |

## Business Continuity & Disaster Recovery (10% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| BCP-1 | Is there a documented BCP/DR plan covering the in-scope service with defined RTO and RPO? | L |  |
| BCP-2 | Is the DR plan tested at least annually, with results shared on request? |  |  |
| BCP-3 | Are backups encrypted, stored off-site, and restore-tested? |  |  |
| BCP-4 | Do key systems run across more than one availability zone or site? |  |  |
| BCP-5 | Does the vendor commit to service levels that match the client's recovery needs? |  |  |

## Fourth-Party Management (10% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| FPM-1 | Does the vendor keep an inventory of subcontractors that touch client data? | L |  |
| FPM-2 | Are subcontractors assessed before onboarding and reassessed on a defined cycle? |  |  |
| FPM-3 | Do subcontractor contracts flow down the same security and breach-notice terms? |  |  |
| FPM-4 | Will the vendor notify the client before adding or replacing a subcontractor? |  |  |
| FPM-5 | Does the vendor have an exit plan for returning or destroying client data at contract end? |  |  |

## Privacy & Regulatory Compliance (10% of total score)

| ID | Question | L | K |
|---|---|:-:|:-:|
| PRV-1 | Does the vendor have a privacy program covering client NPI, with a named owner? | L |  |
| PRV-2 | Is client data processed only for the contracted purpose, and never sold or shared? |  |  |
| PRV-3 | Does the vendor support audit and information requests from the client and its regulators? |  |  |
| PRV-4 | Is client data stored and processed only in approved geographic locations? |  |  |
| PRV-5 | Does the vendor carry cyber liability insurance with limits that fit the contract? |  |  |
