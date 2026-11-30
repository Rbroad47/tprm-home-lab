# Third-Party Risk Management Policy & Procedure

Version 1.0 · November 30, 2026 · Russell Broad

> **Portfolio notice:** Bayshore Ridge Financial is a fictional company created for a GRC home-lab project. All vendors, names, and results in this program are illustrative.

## Document control

This policy sets the rules for selecting, assessing, contracting, monitoring, and exiting every third party that touches Bayshore Ridge data, systems, or critical operations.

| Field          | Value                                                                                                                                                            |
|----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Company        | Bayshore Ridge Financial, LLC (fictional): Tampa, FL wealth-management and retirement-plan services firm, about 400 employees, SEC-registered investment adviser |
| Document ID    | BRF-POL-TPRM-001                                                                                                                                                 |
| Version        | 1.0 (initial release)                                                                                                                                            |
| Policy owner   | Director, Governance, Risk & Compliance                                                                                                                          |
| Approver       | Chief Information Security Officer, on behalf of the Risk Committee                                                                                              |
| Effective date | December 1, 2026                                                                                                                                                 |
| Review cycle   | Annually, or after a material vendor incident, regulatory change, or audit finding                                                                               |
| Classification | Internal                                                                                                                                                         |

## Purpose, scope, and applicability

Every third party is tiered by inherent risk before contract signature, and the tier decides how much due diligence, contract protection, and monitoring it gets.

**Purpose.** Protect client nonpublic personal information (NPI), keep critical services running, and meet Bayshore Ridge's regulatory obligations for service-provider oversight. As an SEC-registered investment adviser, the firm is a covered institution under [Regulation S-P](https://www.goodwinlaw.com/en/insights/publications/2025/11/alerts-practices-dpc-approaching-effective-date-for-regulation), which requires oversight of service providers that access customer information, including notice to the firm within 72 hours of a breach.

**In scope.** Any external party that does one or more of the following:

- Stores, processes, transmits, or can access Bayshore Ridge client or employee data

- Has logical or physical access to Bayshore Ridge systems, networks, or facilities

- Delivers a service whose loss would disrupt client-facing operations for more than one business day

- Provides software, cloud infrastructure, or managed services used in production

- Acts as a subcontractor (fourth party) to an in-scope vendor for any of the above

**Out of scope.** One-time purchases under \$5,000 with no data or system access (office supplies, catering, event venues), utilities, and government agencies. Procurement still records these in the vendor inventory as Tier 4.

**Applicability.** All Bayshore Ridge employees, contractors, and business units that request, approve, or manage a third-party relationship. Existing vendors are brought into this program within 180 days of the effective date, Tier 1 first.

## Roles and responsibilities

The business owner is accountable for each vendor; GRC runs the program and sets the risk rating; Security, Legal, and Procurement each own one gate.

| Role                     | Responsibilities                                                                                                                                                                         |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Risk Committee           | Approves this policy and risk appetite; reviews Tier 1 vendors and open High/Critical findings quarterly; approves exceptions rated High or above                                        |
| CISO                     | Approves the policy on the committee's behalf; signs off on Tier 1 onboarding; approves Medium exceptions                                                                                |
| GRC (TPRM program owner) | Runs intake and inherent-risk tiering; sends and scores questionnaires; keeps the vendor inventory; tracks findings, exceptions, and reassessment dates; reports program metrics monthly |
| Business owner           | Requests the vendor; describes the data, access, and criticality honestly at intake; owns the relationship and remediation follow-up; certifies the vendor annually                      |
| Information Security     | Reviews SOC reports, pen-test summaries, and technical controls; validates access provisioning and removal                                                                               |
| Legal / Contracts        | Inserts required security, privacy, breach-notice, right-to-audit, and termination clauses; reviews BAAs/DPAs where relevant                                                             |
| Procurement              | Blocks purchase orders until GRC clears the vendor; routes renewals to GRC 90 days before expiry                                                                                         |
| Business Continuity      | Confirms exit plans and alternates for Tier 1 vendors and critical services                                                                                                              |

**RACI by lifecycle stage** (R = responsible, A = accountable, C = consulted, I = informed)

| Stage                 | Business owner | GRC | InfoSec | Legal | Procurement | CISO          |
|-----------------------|----------------|-----|---------|-------|-------------|---------------|
| Intake                | R              | A   | I       | I     | C           | I             |
| Inherent risk tiering | C              | A/R | C       | I     | I           | I             |
| Due diligence         | C              | A/R | R       | I     | I           | I (Tier 1: A) |
| Contracting           | A              | C   | C       | R     | R           | I             |
| Ongoing monitoring    | A              | R   | C       | I     | I           | I             |
| Offboarding           | A/R            | C   | R       | C     | R           | I             |

## Policy statements

No in-scope vendor receives data, access, or payment until GRC has tiered it and the required due diligence for that tier is complete.

1.  **Inventory.** GRC keeps one authoritative vendor inventory. Every in-scope vendor is recorded with its business owner, data types, access level, criticality, tier, and next review date.

2.  **Risk-based tiering.** Every vendor is assigned an inherent-risk tier (1 Critical to 4 Low) at intake using the scoring model in this policy. The tier is re-scored when the scope of the relationship changes.

3.  **Due diligence before contract.** Due diligence scaled to the tier is completed and documented before contract signature, purchase order, or any data transfer.

4.  **Contract protections.** Tier 1-3 contracts include, at minimum: security and confidentiality obligations; breach notification to Bayshore Ridge within 72 hours of discovery; right to audit or to receive independent assurance reports; sub-processor disclosure and flow-down of obligations; data return and certified destruction at exit; and termination rights for material security failure.

5.  **Minimum necessary.** Vendors receive only the data and access needed for the contracted service. Access is provisioned through named accounts with MFA and is reviewed at least quarterly for Tier 1-2 vendors.

6.  **Ongoing monitoring.** Vendors are reassessed on the schedule set by their tier, and sooner after a vendor incident, ownership change, adverse news, or a material change in service.

7.  **Fourth parties.** Tier 1-2 vendors disclose sub-processors that handle Bayshore Ridge data and notify the firm before adding new ones.

8.  **Findings and exceptions.** Control gaps are logged as findings with an owner and due date. Any departure from this policy needs a documented, time-bound exception approved at the level set in this policy.

9.  **Exit.** Tier 1 vendors have a documented exit plan. At offboarding, all access is removed within 24 hours of service end and data return or destruction is confirmed in writing within 30 days.

10. **Records.** Due diligence records, contracts, and assessment results are kept for at least five years after the relationship ends.

## Vendor lifecycle procedure

Each vendor moves through six stages; the risk gate after due diligence is the only path to a contract.

![Vendor lifecycle: intake, risk tiering, due diligence, risk gate, contract and onboard, ongoing monitoring, offboarding](../images/vendor-lifecycle.png)

*Vendor lifecycle: 6 stages, 1 risk gate*

A vendor that fails the gate loops back through remediation or an approved exception; live vendors return to due diligence on their tier's schedule.

1.  **Intake.** The business owner submits a vendor request describing the service, data types, system access, users, and expected spend. Procurement will not issue a PO without a GRC intake ID.

2.  **Inherent risk tiering.** GRC scores the five factors with the business owner and assigns a tier within 3 business days.

3.  **Due diligence.** GRC sends the tier's questionnaire and evidence request. InfoSec reviews technical evidence. GRC scores control effectiveness and calculates residual risk.

4.  **Risk gate.** Residual Low or Medium proceeds. Residual High or Critical needs remediation of driving findings or an approved exception before contract.

5.  **Contracting and onboarding.** Legal applies the required clauses for the tier. Access is provisioned least-privilege with MFA. GRC sets the next review date in the inventory.

6.  **Ongoing monitoring.** GRC reassesses on schedule, reviews new SOC reports within 30 days of receipt, and re-tiers on any scope change or vendor incident.

7.  **Offboarding.** InfoSec removes all access within 24 hours of service end. The business owner obtains written confirmation of data return or destruction within 30 days. GRC closes the inventory record.

**Due diligence and monitoring by tier**

| Requirement                  | Tier 1, Critical                                                    | Tier 2, High                           | Tier 3, Moderate                | Tier 4, Low  |
|------------------------------|---------------------------------------------------------------------|----------------------------------------|---------------------------------|--------------|
| Security questionnaire       | Full (about 100 questions)                                          | Full                                   | Lite (about 30 questions)       | None         |
| Independent assurance        | SOC 2 Type II or ISO 27001 certificate with SoA, plus bridge letter | SOC 2 Type II or ISO 27001 certificate | SOC 2 or ISO 27001 if available | None         |
| Penetration test summary     | Required, within 12 months                                          | Required, within 18 months             | Not required                    | Not required |
| BC/DR plan and test evidence | Required, plus exit plan                                            | Plan summary                           | Not required                    | Not required |
| Cyber insurance              | At least \$5M                                                       | At least \$2M                          | Certificate if available        | Not required |
| Financial viability review   | Required                                                            | Required                               | Not required                    | Not required |
| Sub-processor list           | Required                                                            | Required                               | Not required                    | Not required |
| Full reassessment            | Annually                                                            | Every 2 years, with annual SOC review  | Every 3 years                   | At renewal   |
| Continuous monitoring        | Security rating, breach and news alerts                             | Breach and news alerts                 | None                            | None         |

## Risk tiering criteria and scoring model

Inherent risk is a weighted score from 1.00 to 4.00 across five factors; the score sets the tier, and two overrides keep high-exposure vendors from scoring too low.

**Inherent risk factors** (each rated 1-4 at intake)

| Factor                  | Weight | 1                                          | 2                                                            | 3                                                                 | 4                                                                                    |
|-------------------------|--------|--------------------------------------------|--------------------------------------------------------------|-------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| Data sensitivity        | 30%    | None or public data                        | Internal business data                                       | Confidential data or employee PII                                 | Client NPI or financial account data                                                 |
| System access           | 20%    | No access                                  | Limited user access to a vendor-hosted app or non-production | Standard user access to Bayshore Ridge network or production apps | Privileged, admin, or remote access to production                                    |
| Operational criticality | 25%    | No business impact if lost                 | Workaround available for up to 1 week                        | Disrupts operations for more than 1 business day                  | Client-facing outage or missed regulatory deadline within hours                      |
| Regulatory exposure     | 15%    | None                                       | Minor contractual obligations                                | Vendor holds regulated records                                    | Vendor performs a regulated function (custody, recordkeeping, client communications) |
| Concentration           | 10%    | Many alternatives, switch in under 30 days | Alternatives, switch in 1-3 months                           | Few alternatives, switch in 3-6 months                            | Sole source or switch takes over 6 months                                            |

**Inherent score = 0.30 × Data + 0.20 × Access + 0.25 × Criticality + 0.15 × Regulatory + 0.10 × Concentration**

**Tier thresholds and overrides**

| Tier             | Inherent score | Meaning                                                                   |
|------------------|----------------|---------------------------------------------------------------------------|
| Tier 1, Critical | 3.25 to 4.00   | Failure or breach would cause major client, financial, or regulatory harm |
| Tier 2, High     | 2.50 to 3.24   | Significant data or operational exposure                                  |
| Tier 3, Moderate | 1.75 to 2.49   | Limited data or access; manageable disruption                             |
| Tier 4, Low      | 1.00 to 1.74   | No sensitive data, no system access, easily replaced                      |

- **Override 1:** any vendor rated 4 for data sensitivity (client NPI) is at least Tier 2.

- **Override 2:** any vendor rated 4 for system access (privileged access to production) is at least Tier 2.

- GRC may raise a tier on judgment and records the reason. Lowering a calculated tier needs CISO approval.

**Residual risk.** After due diligence, the vendor's control assessment score sets a control-effectiveness rating: Strong (85% or more), Adequate (70-84%), Weak (50-69%), or Deficient (under 50%). Residual risk combines inherent tier and control effectiveness:

| Inherent tier    | Strong | Adequate | Weak     | Deficient |
|------------------|--------|----------|----------|-----------|
| Tier 1, Critical | Medium | High     | Critical | Critical  |
| Tier 2, High     | Low    | Medium   | High     | Critical  |
| Tier 3, Moderate | Low    | Low      | Medium   | High      |
| Tier 4, Low      | Low    | Low      | Low      | Medium    |

Residual High or Critical vendors cannot go live without remediation of the driving findings or an approved exception.

## Findings, remediation, and exceptions

Every control gap becomes a tracked finding with a severity-based due date; anything that cannot be fixed in time needs a time-bound exception.

| Finding severity | Example                                                                       | Remediation due           | Escalation if overdue               |
|------------------|-------------------------------------------------------------------------------|---------------------------|-------------------------------------|
| Critical         | No MFA on admin access to systems holding client NPI; active breach           | 30 days, or block go-live | CISO and Risk Committee immediately |
| High             | Expired SOC 2 report; no tested incident response plan; no encryption at rest | 60 days                   | CISO                                |
| Medium           | Annual access reviews only; pen test older than 18 months                     | 90 days                   | Director, GRC                       |
| Low              | Policy documents overdue for review; minor documentation gaps                 | 180 days                  | Business owner                      |

**Finding workflow.** GRC logs each finding with the vendor, control reference, severity, owner, and due date. The business owner gets the vendor's remediation plan within 15 business days. GRC verifies closure with evidence, not attestation alone.

**Exceptions.** An exception documents the gap, the business reason, compensating controls, and an expiry date no later than 12 months out.

| Residual risk of the exception | Approver       |
|--------------------------------|----------------|
| Low                            | Director, GRC  |
| Medium                         | CISO           |
| High or Critical               | Risk Committee |

Expired exceptions revert to open findings. Renewing an exception requires fresh approval at the same level or higher.

## Framework mapping

This one program is built to satisfy the supplier-risk requirements of five frameworks at once, so a single body of evidence answers each auditor.

| Policy area            | NIST CSF 2.0                 | NIST SP 800-53 Rev. 5 | ISO/IEC 27001:2022 Annex A | SOC 2 (TSC 2017) | SEC Reg S-P (17 CFR 248.30)                                               |
|------------------------|------------------------------|-----------------------|----------------------------|------------------|---------------------------------------------------------------------------|
| Program, roles, policy | GV.SC-01, GV.SC-02, GV.SC-03 | SR-1, SR-2            | A.5.19                     | CC9.2            | Written service-provider oversight policies and procedures                |
| Inventory and tiering  | GV.SC-04                     | SR-3, SA-9            | A.5.19, A.5.21             | CC9.2, CC3.2     | Identify service providers with access to customer information            |
| Due diligence          | GV.SC-06                     | SR-5, SR-6            | A.5.19, A.5.21, A.5.23     | CC9.2            | Due diligence before engagement                                           |
| Contract protections   | GV.SC-05                     | SA-4, SA-9, SR-8      | A.5.20                     | CC9.2            | Contracts requiring safeguards and 72-hour breach notice                  |
| Ongoing monitoring     | GV.SC-07                     | SR-6, SA-9(2)         | A.5.22                     | CC9.2, CC4.1     | Ongoing monitoring of service providers                                   |
| Incident coordination  | GV.SC-08                     | SR-8, IR-6(3)         | A.5.24                     | CC7.3, CC9.2     | Service-provider breach notice feeds the firm's incident response program |
| Offboarding and exit   | GV.SC-10                     | SR-12, PS-7           | A.5.22                     | CC6.5, CC9.2     | Disposal of customer information                                          |

Mapping reflects the program owner's reading of each framework; confirm against the current published text before an external audit.

## Definitions

| Term                 | Meaning                                                                                                                      |
|----------------------|------------------------------------------------------------------------------------------------------------------------------|
| Third party / vendor | Any external organization or individual that provides goods or services to Bayshore Ridge under contract                     |
| Fourth party         | A subcontractor or sub-processor used by a third party to deliver its service to Bayshore Ridge                              |
| NPI                  | Nonpublic personal information about clients, as defined under GLBA and Regulation S-P                                       |
| Inherent risk        | Risk posed by the relationship before considering the vendor's controls                                                      |
| Residual risk        | Risk remaining after the vendor's controls are assessed                                                                      |
| Business owner       | The Bayshore Ridge manager who requested the vendor and is accountable for the relationship                                  |
| SOC 2 Type II        | An independent auditor's report on the design and operating effectiveness of a service organization's controls over a period |

## Revision history

| Version | Date              | Author             | Change                                |
|---------|-------------------|--------------------|---------------------------------------|
| 1.0     | November 30, 2026 | Russell Broad, GRC | Initial release for the TPRM home lab |
