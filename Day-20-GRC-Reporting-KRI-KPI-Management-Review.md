# DAY 20 – GRC REPORTING, KRI, KPI & MANAGEMENT REVIEW

**Domain:** Governance, Risk Management & Compliance  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** GRC Analyst

**Today's Goal:** Understand how to monitor GRC activities, measure risk performance, prepare management reports and communicate important security information to decision-makers.

---

# 1. WHAT IS GRC REPORTING?

GRC Reporting is the process of collecting, analyzing and presenting information about an organization's governance, risk management and compliance activities.

A GRC analyst does not simply maintain registers.

The analyst must also communicate:

- What risks exist?
- Which risks are increasing?
- Which risks remain untreated?
- Are security controls working?
- Are audit findings being resolved?
- Is the organization meeting compliance requirements?
- Are vendors creating unacceptable risks?
- Are corrective actions completed on time?

### Example – SecureShop

SecureShop has:

- 15 information security risks.
- 8 medium risks.
- 7 low risks.
- 5 open audit findings.
- 3 overdue corrective actions.
- 12 critical vendors.

Management wants to understand the organization's current security position.

A GRC analyst collects the information and prepares a report.

The report should explain what is happening, why it matters and what action management needs to take.

**Remember:** GRC reporting converts operational information into management decisions.

---

# 2. WHO USES GRC REPORTS?

Different people need different types of GRC information.

### 1. Board of Directors

The board needs a high-level understanding of organizational risk.

They may ask:

- Are major business risks controlled?
- Are critical security risks increasing?
- Is management addressing significant weaknesses?
- Are resources sufficient?

### 2. Senior Management

Senior management focuses on organizational performance and accountability.

They may ask:

- Which risks need management attention?
- Are security objectives being achieved?
- Are departments completing assigned actions?
- Are there significant compliance gaps?

### 3. CISO / Information Security Manager

The CISO needs detailed security information.

Examples:

- High-risk findings.
- Security control effectiveness.
- Vulnerability remediation status.
- Incident trends.
- Risk treatment progress.

### 4. GRC Analyst

The GRC analyst maintains and analyzes the information used in reporting.

Responsibilities include:

- Collecting data.
- Validating evidence.
- Updating registers.
- Calculating metrics.
- Identifying trends.
- Preparing dashboards.
- Reporting exceptions.

### 5. Internal Auditor

An internal auditor may use GRC reports to identify areas requiring audit attention.

**Important:** A report should be designed according to the needs of its audience. The board usually needs concise risk information, while an operational control owner may need detailed testing results.

---

# 3. WHAT IS A KPI?

KPI stands for Key Performance Indicator.

A KPI measures how effectively an organization, team or process is achieving a defined objective.

It answers:

**"How well are we performing?"**

### Example – GRC Department

Suppose SecureShop wants to ensure that employees complete mandatory security awareness training.

The organization sets a target:

At least 95% of employees must complete training within the assigned period.

The KPI measures the actual completion rate.

### KPI Formula

Training Completion Rate:

`(Employees Who Completed Training / Total Employees Required to Complete Training) × 100`

Example:

- Employees required: 150.
- Employees completed: 135.

Calculation:

`(135 / 150) × 100 = 90%`

Actual performance = 90%.

Target = 95%.

The organization has not achieved its target.

### Other GRC KPIs

1. Security awareness training completion rate.
2. Risk assessment completion rate.
3. Audit plan completion rate.
4. Corrective action closure rate.
5. Policy review completion rate.
6. Vendor assessment completion rate.
7. Control testing completion rate.

### KPI Register

Create:

`KPI-Register.md`

| KPI ID | KPI Name | Formula | Target | Actual | Status |
|---|---|---|---|---|---|
| KPI-001 | Training Completion | Completed / Required × 100 | 95% | 90% | Below Target |
| KPI-002 | Audit Plan Completion | Completed Audits / Planned Audits × 100 | 100% | 80% | Below Target |
| KPI-003 | Risk Assessment Completion | Assessed Risks / Total Risks × 100 | 100% | 100% | Achieved |
| KPI-004 | Policy Review Completion | Reviewed Policies / Due Policies × 100 | 100% | 95% | Below Target |

These are fictional training figures.

**Important:** Always define the measurement period, data source, owner and target. A KPI without a clear definition may produce misleading results.

---

# 4. WHAT IS A KRI?

KRI stands for Key Risk Indicator.

A KRI is a measurement used to monitor changes in risk exposure or conditions that may indicate increasing risk.

It answers:

**"Are we moving towards a higher level of risk?"**

### Example – SecureShop

SecureShop monitors the number of privileged user accounts without a completed access review.

Suppose:

- Total privileged accounts: 20.
- Accounts without completed review: 6.

KRI:

`Number of Privileged Accounts Without Completed Review`

Current result = 6.

Management may define a threshold:

- Green: 0–1.
- Amber: 2–3.
- Red: 4 or more.

Since the result is 6, the KRI is Red.

This indicates that management attention is required.

### More KRI Examples

| KRI | What It Monitors |
|---|---|
| Overdue High-Risk Treatment Actions | Unresolved significant risks |
| Failed Backup Jobs | Potential data recovery problems |
| Privileged Accounts Without Review | Access governance weaknesses |
| Critical Vendor Assessment Overdue | Third-party risk exposure |
| Repeated Audit Findings | Recurring control weaknesses |
| Security Incidents | Security event trends |
| Unsupported Systems | Technology exposure |
| Expired Security Exceptions | Unresolved policy deviations |

### Important Difference

A KRI does not always prove that an incident will happen.

It provides an early warning that risk conditions may be changing.

---

# 5. KPI VS KRI

This is an important interview question.

| KPI | KRI |
|---|---|
| Key Performance Indicator | Key Risk Indicator |
| Measures performance | Monitors risk exposure |
| Measures progress towards objectives | Indicates changing risk conditions |
| Focuses on how well something is working | Focuses on whether risk is increasing |
| Example: Training completion rate | Example: Employees without security training |

### Simple Example

KPI:

95% of employees should complete security awareness training.

KRI:

Number of employees who have not completed mandatory training.

Both metrics can be related, but they measure different things.

**Remember:**

KPI = Performance.

KRI = Risk.

---

# 6. WHAT IS A KCI?

KCI stands for Key Control Indicator.

It measures whether a particular security control is operating or being performed as expected.

It answers:

**"Is this control functioning according to its defined requirements?"**

### Example

SecureShop has a control requiring monthly access reviews.

The KCI could measure:

`Percentage of Scheduled Access Reviews Completed`

Suppose:

- 10 reviews were scheduled.
- 8 reviews were completed.

`(8 / 10) × 100 = 80%`

Control review completion = 80%.

This suggests that the access review process is not being completed fully.

### KPI, KRI and KCI Together

| Metric | Example |
|---|---|
| KPI | Percentage of security training completed |
| KRI | Number of employees without mandatory training |
| KCI | Percentage of scheduled training-related control checks completed |

**Note:** KPI, KRI and KCI definitions and thresholds should be formally documented by the organization. The exact terminology and measurement method may vary between organizations.

---

# 7. WHAT IS A GRC DASHBOARD?

A GRC Dashboard is a visual summary of important governance, risk and compliance information.

It helps management understand the organization's current GRC position.

A dashboard may contain:

- Risk distribution.
- Risk treatment status.
- Audit findings.
- Corrective actions.
- Compliance assessment status.
- Vendor risk.
- KPI performance.
- KRI alerts.
- Control testing results.

### Example – SecureShop GRC Dashboard

**Reporting Period:** December 2026  
**Organization:** SecureShop  
**Report Type:** Monthly GRC Dashboard  
**Data Status:** Fictional training example

## A. Risk Overview

Total risks: 15

| Risk Rating | Number of Risks |
|---|---:|
| Critical | 0 |
| High | 0 |
| Medium | 8 |
| Low | 7 |

Interpretation:

The current register contains eight medium risks and seven low risks.

This does not automatically mean the organization is safe. Management must review the risk treatment status, risk owners, evidence and residual exposure.

## B. Audit Overview

| Audit Status | Number |
|---|---:|
| Completed | 8 |
| In Progress | 2 |
| Planned | 3 |

## C. Corrective Action Overview

| Status | Number |
|---|---:|
| Closed | 7 |
| In Progress | 3 |
| Overdue | 2 |
| Pending Verification | 1 |

## D. Compliance Overview

| Assessment Status | Number |
|---|---:|
| Compliant | 20 |
| Partially Compliant | 5 |
| Noncompliant | 2 |
| Not Assessed | 3 |

These are illustrative assessment records, not verified legal compliance conclusions.

## E. Vendor Overview

| Vendor Category | Number |
|---|---:|
| Critical | 3 |
| High | 4 |
| Medium | 5 |
| Low | 3 |

### Dashboard Interpretation

A GRC analyst should not simply display numbers.

The analyst must explain:

1. What changed?
2. Why did it change?
3. What is the business impact?
4. Who is responsible?
5. What action is required?
6. When should management review it?

---

# 8. HOW TO CALCULATE GRC METRICS

A GRC analyst should understand basic calculations.

## 8.1 Risk Treatment Completion Rate

Formula:

`(Completed Risk Treatments / Total Planned Risk Treatments) × 100`

Example:

- Planned treatments: 10.
- Completed treatments: 7.

`(7 / 10) × 100 = 70%`

Result = 70%.

## 8.2 Audit Completion Rate

Formula:

`(Completed Audits / Planned Audits) × 100`

Example:

- Planned audits: 10.
- Completed audits: 8.

`(8 / 10) × 100 = 80%`

## 8.3 CAPA Closure Rate

CAPA means Corrective and Preventive Action, although ISO/IEC 27001:2022 Clause 10.2 specifically refers to nonconformity and corrective action.

Formula:

`(Verified Closed Actions / Total Actions Due for the Reporting Period) × 100`

Example:

- Actions due: 10.
- Actions verified and closed: 7.

`(7 / 10) × 100 = 70%`

Be careful to define the reporting population. Do not count an action as closed just because the owner says implementation is complete.

## 8.4 Overdue Action Rate

Formula:

`(Overdue Actions / Total Open Actions) × 100`

Example:

- Open actions: 10.
- Overdue actions: 3.

`(3 / 10) × 100 = 30%`

## 8.5 Vendor Assessment Completion Rate

Formula:

`(Completed Vendor Assessments / Vendor Assessments Due) × 100`

Example:

- Assessments due: 20.
- Completed: 18.

`(18 / 20) × 100 = 90%`

### Important Measurement Rule

Always define:

- Numerator.
- Denominator.
- Reporting period.
- Data source.
- Metric owner.
- Target.
- Threshold.
- Calculation method.

Otherwise, different departments may calculate the same metric differently.

---

# 9. WHAT IS RISK TREATMENT MONITORING?

Risk treatment monitoring means tracking whether planned actions are being implemented and whether they actually reduce risk.

### Example – SecureShop

Risk ID: R-005

Risk: Unauthorized access to customer information.

Inherent Risk Score: 20.

Treatment Strategy: Modify the risk.

Planned Actions:

1. Implement role-based access control.
2. Enable multi-factor authentication.
3. Review privileged accounts.
4. Monitor access logs.
5. Conduct periodic access reviews.

The GRC analyst tracks:

- Action owner.
- Target date.
- Implementation status.
- Evidence reference.
- Control testing result.
- Residual risk.
- Risk owner approval.

### Risk Treatment Monitoring Register

Create:

`Risk-Treatment-Monitoring.md`

| Risk ID | Treatment Action | Owner | Target Date | Status | Evidence |
|---|---|---|---|---|---|
| R-005 | Enable MFA | IT Manager | 20-Dec-2026 | In Progress | MFA configuration evidence |
| R-006 | Review privileged access | Security Team | 18-Dec-2026 | Pending | Access review report |
| R-007 | Update backup procedure | IT Operations | 22-Dec-2026 | Completed – Pending Verification | Backup test report |

**Important:** Completed implementation does not automatically mean risk has been reduced. The control must be tested and residual risk reassessed.

---

# 10. WHAT IS MANAGEMENT REVIEW?

Management Review is a formal process in which top management evaluates whether the organization's Information Security Management System (ISMS) remains suitable, adequate and effective.

ISO/IEC 27001:2022 Clause 9.3 covers Management Review.

### Why Is Management Review Important?

Management needs to understand:

- Whether security objectives are achieved.
- Whether risks have changed.
- Whether audits identified significant problems.
- Whether corrective actions are effective.
- Whether resources are sufficient.
- Whether improvements are needed.

### Management Review Inputs

Examples include:

1. Status of previous management review actions.
2. Changes in internal and external issues.
3. Changes in interested-party requirements.
4. Information security performance.
5. Trends in nonconformities and corrective actions.
6. Monitoring and measurement results.
7. Audit results.
8. Achievement of information security objectives.
9. Feedback from interested parties.
10. Risk assessment results and risk treatment status.
11. Opportunities for continual improvement.

### Management Review Outputs

Management may decide:

- New risk treatment priorities.
- Changes to security policies.
- Additional resources.
- Updated security objectives.
- Improvements to controls.
- Changes to the ISMS.
- Actions to address significant findings.

### Example

The internal audit identifies repeated failures in access reviews.

Management decides:

- The IT Manager must establish a monthly review process.
- The GRC team must monitor completion.
- Evidence must be retained.
- The control must be tested during the next audit cycle.

This is a management decision resulting from review.

---

# 11. WHAT IS A MANAGEMENT REVIEW REPORT?

A Management Review Report documents the results of the management review.

Create:

`Management-Review-Report.md`

### SECURESHOP – MANAGEMENT REVIEW REPORT

**Document ID:** MR-001  
**Organization:** SecureShop  
**Review Period:** December 2026  
**Review Type:** ISMS Management Review  
**Status:** Training Example – Draft

## 1. Purpose

To evaluate the suitability, adequacy and effectiveness of SecureShop's ISMS.

## 2. Risk Management Summary

- Total risks: 15.
- Medium risks: 8.
- Low risks: 7.
- Critical risks: 0.
- High risks: 0.

## 3. Audit Summary

- Completed audits: 8.
- In-progress audits: 2.
- Planned audits: 3.

## 4. Corrective Action Summary

- Closed actions: 7.
- In-progress actions: 3.
- Overdue actions: 2.
- Pending verification: 1.

## 5. Key Issues Identified

- Some corrective actions remain overdue.
- Access review evidence requires improvement.
- Vendor assessment records need periodic review.
- Security training completion is below target.

## 6. Management Decisions

| Decision ID | Management Decision | Responsible Owner | Target Date |
|---|---|---|---|
| MD-001 | Complete overdue access reviews | IT Manager | 22-Dec-2026 |
| MD-002 | Review critical vendor assessments | Vendor Manager | 24-Dec-2026 |
| MD-003 | Improve security training completion | HR Manager | 28-Dec-2026 |

## 7. Follow-Up

The GRC team will monitor the decisions and verify completion evidence before closing the actions.

**Approval:** Pending Management Review.

**Important:** This is a fictional training report. Do not present it as an actual management review conducted by a real organization.

---

# 12. WHAT IS EXECUTIVE REPORTING?

Executive reporting means presenting important organizational risk and security information to senior decision-makers.

An executive report should be:

- Clear.
- Short.
- Accurate.
- Evidence-based.
- Focused on business impact.
- Action-oriented.

### Operational Report vs Executive Report

**Operational Report:**

Contains detailed information such as risk IDs, control owners, evidence references, testing results and target dates.

**Executive Report:**

Summarizes major risks, business consequences, trends, resource requirements and decisions needed.

### Example

Operational statement:

"Six privileged accounts have not completed the scheduled access review."

Executive statement:

"Privileged access governance requires management attention because six accounts remain without documented review. The IT Manager must complete the review and provide evidence by the agreed target date."

The second statement explains the issue and required action.

---

# 13. WHAT IS GRC REPORTING FREQUENCY?

GRC reports should be prepared according to organizational needs and risk levels.

Example:

| Report | Suggested Frequency |
|---|---|
| Critical Risk Review | Monthly or more frequently when necessary |
| Risk Register Review | Monthly or following significant changes |
| KRI Monitoring | Weekly or monthly, depending on the indicator |
| KPI Reporting | Monthly |
| Audit Findings | During audit reporting and follow-up |
| CAPA Monitoring | Weekly or monthly |
| Vendor Risk Review | According to vendor criticality and change |
| Management Review | At planned intervals |
| Compliance Review | According to applicable obligations and review schedules |

These are suggested examples, not universal ISO-mandated frequencies.

---

# 14. PRACTICAL GRC ANALYST SCENARIO

Imagine you are working as a GRC Analyst at SecureShop.

Your manager asks:

"Prepare a monthly GRC report for senior management."

You collect information from:

1. Enterprise Risk Register.
2. Risk Treatment Register.
3. Audit Findings Register.
4. CAPA Register.
5. Compliance Register.
6. Vendor Risk Register.
7. KPI Register.
8. KRI Register.
9. Control Testing Register.

You identify the following issues:

- Two corrective actions are overdue.
- Six privileged accounts have not completed access review.
- Security training completion is 90%, below the 95% target.
- One critical vendor assessment is overdue.
- Two audit findings are awaiting verification.

### Your Reporting Responsibilities

**Step 1:** Validate the source records.

**Step 2:** Confirm reporting dates.

**Step 3:** Calculate KPIs and KRIs.

**Step 4:** Identify significant trends.

**Step 5:** Explain business impact.

**Step 6:** Identify responsible owners.

**Step 7:** Recommend management actions.

**Step 8:** Prepare the report.

**Step 9:** Obtain the appropriate review and approval.

**Step 10:** Track management decisions.

This is a practical example of how a GRC analyst supports management.

---

# 15. FINAL GRC PORTFOLIO STRUCTURE

You have now covered the major activities in the 20-day GRC programme.

Organize your GitHub repository like this:

```text
GRC-Fundamentals-and-Practical-Operations/
|
|-- Day-01-GRC-Fundamentals.md
|-- Day-02-Organizational-Context.md
|-- Day-03-Security-Governance.md
|-- Day-04-Information-Asset-Management.md
|-- Day-05-Threats-and-Vulnerabilities.md
|-- Day-06-Information-Security-Risk-Assessment.md
|-- Day-07-Enterprise-Risk-Register.md
|-- Day-08-Risk-Treatment-and-Acceptance.md
|-- Day-09-Security-Controls.md
|-- Day-10-ISO-27001-and-ISMS-Fundamentals.md
|-- Day-11-ISO-27001-Clauses-4-to-10.md
|-- Day-12-ISO-27001-Annex-A-93-Controls.md
|-- Day-13-Information-Security-Policies.md
|-- Day-14-Compliance-Management.md
|-- Day-15-Internal-Audit-Fundamentals.md
|-- Day-16-Audit-Evidence-and-Findings.md
|-- Day-17-Corrective-Actions-and-CAPA.md
|-- Day-18-Third-Party-Risk-Management.md
|-- Day-19-Business-Continuity-and-BIA.md
|-- Day-20-GRC-Reporting-and-Management-Review.md
|
|-- Registers/
|   |-- Asset-Register.md
|   |-- Threat-and-Vulnerability-Register.md
|   |-- Enterprise-Risk-Register.md
|   |-- Risk-Treatment-Register.md
|   |-- Control-Register.md
|   |-- Statement-of-Applicability.md
|   |-- Compliance-Register.md
|   |-- Audit-Findings-Register.md
|   |-- Corrective-Action-Register.md
|   |-- Vendor-Risk-Register.md
|   |-- Business-Impact-Analysis-Register.md
|   |-- RTO-RPO-Register.md
|   |-- KPI-Register.md
|   |-- KRI-Register.md
|
|-- Reports/
|   |-- Internal-Audit-Report.md
|   |-- Management-Review-Report.md
|   |-- Monthly-GRC-Report.md
|   |-- GRC-Dashboard.md
|
|-- README.md
```

This is a suggested structure. Keep the actual filenames consistent with the files you have already created.

---

# 16. DAY 20 – FINAL PRACTICAL ASSIGNMENT

## Your Role: GRC Analyst at SecureShop

Your manager asks you to prepare a monthly GRC dashboard and management report.

Use the following fictional information.

### Risk Information

- Total risks: 15.
- High risks: 0.
- Medium risks: 8.
- Low risks: 7.
- Risk treatments planned: 10.
- Risk treatments completed: 7.

### Audit Information

- Planned audits: 10.
- Completed audits: 8.
- Open findings: 5.
- Findings awaiting verification: 2.

### Corrective Action Information

- Actions due: 10.
- Verified closed: 7.
- Overdue: 2.
- In progress: 3.

### Compliance Information

- Requirements assessed: 27.
- Compliant: 20.
- Partially compliant: 5.
- Noncompliant: 2.

### Your Tasks

**Task 1 – Calculate KPIs**

Calculate:

- Risk treatment completion rate.
- Audit completion rate.
- CAPA closure rate.

**Task 2 – Identify KRIs**

Identify at least five risk indicators.

**Task 3 – Create a GRC Dashboard**

Show:

- Risk distribution.
- Audit status.
- CAPA status.
- Compliance status.
- KPI performance.
- KRI alerts.

**Task 4 – Prepare an Executive Summary**

Explain the most important issues in simple business language.

**Task 5 – Prepare Management Decisions**

Recommend at least five actions with owners and target dates.

**Task 6 – Create a Management Review Report**

Include inputs, decisions, responsible owners and follow-up status.

**Task 7 – Define Evidence Requirements**

Identify which source records support each dashboard metric.

---

# 17. DAY 20 – KNOWLEDGE CHECK

Answer these questions independently.

1. What is GRC reporting?
2. What is a KPI?
3. What is a KRI?
4. What is a KCI?
5. Differentiate KPI and KRI.
6. What is a GRC dashboard?
7. What is risk treatment monitoring?
8. What is management review?
9. Which ISO 27001 clause addresses management review?
10. What are management review inputs?
11. What are management review outputs?
12. What is executive reporting?
13. Why must a GRC analyst validate reporting data?
14. What is an overdue action rate?
15. Why should management decisions be tracked?
16. What is a reporting threshold?
17. What is the purpose of a KRI?
18. Why is evidence important in GRC reporting?
19. What is the difference between operational and executive reporting?
20. How does a GRC analyst support senior management?

---

# 18. FINAL COMPLETION CHECKLIST

- [ ] Understand GRC reporting.
- [ ] Understand KPI.
- [ ] Understand KRI.
- [ ] Understand KCI.
- [ ] Differentiate KPI, KRI and KCI.
- [ ] Create a KPI Register.
- [ ] Create a KRI Register.
- [ ] Understand GRC dashboards.
- [ ] Calculate GRC metrics.
- [ ] Monitor risk treatment.
- [ ] Understand management review.
- [ ] Prepare an executive summary.
- [ ] Prepare a management review report.
- [ ] Complete the final SecureShop assignment.

---

# 19. IMPORTANT ISO/IEC 27001:2022 REFERENCES

| Clause / Control | Topic |
|---|---|
| Clause 6.2 | Information security objectives and planning |
| Clause 9.1 | Monitoring, measurement, analysis and evaluation |
| Clause 9.2 | Internal audit |
| Clause 9.3 | Management review |
| Clause 10.1 | Continual improvement |
| Clause 10.2 | Nonconformity and corrective action |
| Annex A 5.35 | Independent review of information security |
| Annex A 5.36 | Compliance with policies, rules and standards for information security |

---

# DAY 20 – COURSE COMPLETED

## What You Have Learned

You have completed a 20-day introduction to practical GRC operations.

You have studied:

1. GRC Fundamentals.
2. Organizational Context.
3. Security Governance.
4. Asset Management.
5. Threats and Vulnerabilities.
6. Risk Assessment.
7. Enterprise Risk Register.
8. Risk Treatment.
9. Security Controls.
10. ISO 27001 and ISMS.
11. ISO 27001 Clauses 4–10.
12. Annex A and Statement of Applicability.
13. Security Policies.
14. Compliance Management.
15. Internal Audit.
16. Audit Evidence and Findings.
17. Corrective Actions and CAPA.
18. Third-Party Risk Management.
19. Business Continuity and BIA.
20. GRC Reporting and Management Review.

## Your Practical GRC Skills

You have learned the purpose and structure of important GRC documents:

- Asset Register.
- Threat and Vulnerability Register.
- Risk Assessment.
- Enterprise Risk Register.
- Risk Treatment Plan.
- Control Register.
- Statement of Applicability.
- Policy Register.
- Compliance Register.
- Internal Audit Plan.
- Audit Evidence Register.
- Audit Findings Register.
- CAPA Register.
- Vendor Risk Assessment.
- Business Impact Analysis.
- RTO/RPO Register.
- KPI Register.
- KRI Register.
- GRC Dashboard.
- Management Review Report.

## Final Professional Reminder

A GRC analyst does more than create documents.

A good GRC analyst must be able to:

- Understand business objectives.
- Identify and evaluate risks.
- Review controls.
- Collect and validate evidence.
- Identify compliance gaps.
- Support internal audits.
- Monitor corrective actions.
- Assess third-party risks.
- Monitor business continuity arrangements.
- Communicate risk information to management.

**The objective is not to create more registers. The objective is to help an organization understand its risks, demonstrate control effectiveness and make informed decisions.**
