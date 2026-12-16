# DAY 15 – INTERNAL AUDIT FUNDAMENTALS

**Domain:** Governance, Risk Management & Compliance  
**Standard:** ISO/IEC 27001:2022  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** Internal GRC Auditor

**Today's Goal:** Understand internal auditing and prepare a professional risk-based internal audit plan for SecureShop.

---

# 1. WHAT IS AN INTERNAL AUDIT?

An internal audit is an independent and systematic examination of an organization's processes, controls, records and activities.

Its purpose is to determine whether the organization:

- Follows its established policies.
- Meets applicable requirements.
- Implements appropriate controls.
- Manages identified risks.
- Maintains sufficient evidence.
- Identifies and corrects weaknesses.

### Simple Example

SecureShop has an Access Control Policy.

The policy states:

"Access to customer information must be restricted to authorized employees."

The internal auditor wants to verify whether this requirement is actually followed.

The auditor:

1. Requests the Access Control Policy.
2. Requests the user access register.
3. Selects employee accounts.
4. Checks access approvals.
5. Reviews permissions.
6. Identifies exceptions.
7. Documents the audit result.

The auditor does not simply ask the IT manager whether access control is working.

The auditor checks evidence.

**Remember:** An internal audit evaluates evidence against defined audit criteria.

---

# 2. WHY DOES AN ORGANIZATION CONDUCT INTERNAL AUDITS?

Internal audits help organizations identify weaknesses before they become serious problems.

### Example – SecureShop

SecureShop operates an e-commerce platform.

Its critical assets include:

- Customer database.
- Employee database.
- Payment integration.
- Cloud infrastructure.
- Warehouse application.
- Business email systems.

An internal audit may identify:

- Former employees with active accounts.
- Missing backup restoration tests.
- Outdated security policies.
- Incomplete supplier assessments.
- Missing security training records.
- Unauthorized system changes.

The organization can then investigate and correct these issues.

### Main Benefits

1. Identifies control weaknesses.
2. Evaluates policy compliance.
3. Supports ISO 27001 conformity.
4. Improves risk management.
5. Identifies missing evidence.
6. Supports management decisions.
7. Encourages continual improvement.

---

# 3. INTERNAL AUDIT VS EXTERNAL AUDIT

These are two different types of audits.

### Internal Audit

Conducted by the organization's internal audit function or another competent auditor acting on its behalf.

Purpose:

Evaluate the organization's ISMS and identify areas requiring improvement.

### External Certification Audit

Conducted by an independent certification body when an organization seeks ISO 27001 certification or surveillance.

Purpose:

Evaluate whether the organization's ISMS conforms to the certification requirements.

### Comparison

| Area | Internal Audit | External Certification Audit |
|---|---|---|
| Conducted by | Internal audit function or assigned auditors | Certification body |
| Main purpose | Evaluate and improve the ISMS | Assess conformity for certification |
| Frequency | According to the audit programme | According to certification cycle |
| Scope | Defined by the organization | Agreed certification audit scope |
| Output | Internal audit report | Certification audit report |
| Independence | Auditors must be objective and impartial | Independent certification assessment |

**Important:** An organization should not confuse an internal audit with an external certification audit.

---

# 4. ISO 27001 – CLAUSE 9.2 INTERNAL AUDIT

ISO/IEC 27001:2022 Clause 9.2 addresses internal audits.

The organization must conduct internal audits at planned intervals to provide information on whether the ISMS:

1. Conforms to the organization's own ISMS requirements.
2. Conforms to the requirements of ISO/IEC 27001.
3. Is effectively implemented and maintained.

The organization must also establish and maintain an audit programme.

### Clause 9.2.1 – General

Internal audits must be conducted at planned intervals.

### Clause 9.2.2 – Internal Audit Programme

The audit programme must consider:

- Importance of the processes.
- Changes affecting the organization.
- Results of previous audits.

The organization must define:

- Audit criteria.
- Audit scope.
- Auditor selection.
- Audit process.
- Reporting arrangements.

Audit results must be reported to relevant management.

Appropriate documented information must be retained as evidence.

---

# 5. IMPORTANT AUDIT TERMS

Before planning an audit, understand these terms.

## 5.1 Audit Objective

An audit objective explains why the audit is being conducted.

Example:

To determine whether SecureShop's access management controls are appropriately implemented and operating effectively.

## 5.2 Audit Scope

The audit scope defines the boundaries of the audit.

It explains what will be examined.

Example:

The audit covers:

- Employee user accounts.
- Customer database access.
- Privileged accounts.
- Access approvals.
- User access reviews.

It does not cover physical security or supplier management in this particular audit.

## 5.3 Audit Criteria

Audit criteria are the requirements used as a reference for evaluating evidence.

Examples:

- ISO 27001 requirements.
- Annex A controls.
- Organizational policies.
- Procedures.
- Applicable contractual requirements.

Example:

The auditor uses SecureShop's Access Control Policy and relevant ISO 27001 controls as audit criteria.

## 5.4 Audit Evidence

Audit evidence is information that supports the auditor's evaluation.

Examples:

- Approved policies.
- Access reports.
- System logs.
- Configuration records.
- Training records.
- Meeting minutes.
- Signed agreements.

## 5.5 Audit Finding

An audit finding is the result of evaluating collected evidence against audit criteria.

Example:

The policy requires access approval, but the auditor cannot find approval evidence for a sampled account.

## 5.6 Audit Conclusion

The audit conclusion summarizes the overall result of the audit.

Example:

The access management process is generally implemented, but improvements are required in access approval documentation.

---

# 6. AUDIT PRINCIPLES

A professional auditor must follow appropriate audit principles.

### 1. Integrity

The auditor must act honestly and responsibly.

### 2. Fair Presentation

Audit results must accurately represent the evidence.

### 3. Due Professional Care

The auditor must use appropriate judgment and care.

### 4. Confidentiality

Sensitive information collected during an audit must be protected.

### 5. Independence

The auditor should avoid conflicts of interest and remain objective.

### 6. Evidence-Based Approach

Conclusions must be based on verifiable evidence.

### 7. Risk-Based Approach

Audit activities should consider the significance of risks and the organization's priorities.

These principles are described in ISO 19011, which provides guidance on auditing management systems.

---

# 7. WHAT IS A RISK-BASED AUDIT?

A risk-based audit focuses audit attention on areas with higher importance or risk.

An auditor should not spend the same amount of time on every department regardless of risk.

### Example – SecureShop

Consider these business areas:

| Area | Potential Risk | Audit Priority |
|---|---|---|
| Customer Database | Unauthorized access | High |
| Payment Integration | Payment security exposure | High |
| Cloud Infrastructure | Service disruption | High |
| Employee Awareness | Phishing incidents | Medium |
| Office Printing | Information disclosure | Medium |

The audit team may prioritize customer database access and cloud infrastructure because of their business importance and potential impact.

### Risk-Based Audit Workflow

1. Identify business processes.
2. Understand associated risks.
3. Review previous audit findings.
4. Identify critical controls.
5. Assign audit priorities.
6. Allocate audit resources.
7. Conduct audit testing.
8. Report results.

**Important:** Audit priority is not automatically the same as a risk register score. The auditor should consider business criticality, previous findings, changes and other relevant factors.

---

# 8. WHAT IS AN AUDIT PROGRAMME?

An audit programme is a planned arrangement of one or more audits over a defined period.

It identifies which areas will be audited and when.

### Example

SecureShop prepares an annual internal audit programme.

| Audit ID | Audit Area | Planned Period | Priority |
|---|---|---|---|
| IA-001 | Access Management | January | High |
| IA-002 | Asset Management | February | Medium |
| IA-003 | Supplier Security | March | High |
| IA-004 | Backup Management | April | High |
| IA-005 | Security Awareness | May | Medium |
| IA-006 | Incident Management | June | High |
| IA-007 | Change Management | July | High |
| IA-008 | Physical Security | August | Medium |

These are illustrative training dates.

### Difference Between Audit Programme and Audit Plan

**Audit Programme:**

The overall schedule and management of audits.

**Audit Plan:**

The detailed arrangement for a particular audit.

Example:

The annual audit programme contains an Access Management Audit.

The Access Management Audit Plan explains its objectives, scope, criteria, schedule, auditors and testing activities.

---

# 9. PRACTICAL SESSION – CREATE AN INTERNAL AUDIT PLAN

Now you are the internal GRC auditor at SecureShop.

Your manager assigns you:

**Audit Name:** Access Management Internal Audit

Create this GitHub file:

`Access-Management-Audit-Plan.md`

Use the following structure.

## INTERNAL AUDIT PLAN

**Audit ID:** IA-001

**Organization:** SecureShop

**Audit Area:** Access Management

**Audit Type:** Internal ISMS Audit

**Audit Priority:** High

### 1. Audit Objective

To assess whether user access is authorized, appropriately restricted, reviewed and removed when no longer required.

### 2. Audit Scope

The audit covers:

- Customer database access.
- Employee user accounts.
- Privileged accounts.
- Access approval processes.
- Periodic access reviews.
- Employee account termination.

### 3. Audit Criteria

- ISO/IEC 27001:2022 Clause 7.5.
- ISO/IEC 27001:2022 Clause 9.2.
- Annex A 5.15 – Access control.
- Annex A 5.16 – Identity management.
- Annex A 5.18 – Access rights.
- Annex A 8.2 – Privileged access rights.
- Annex A 8.3 – Information access restriction.
- SecureShop Access Control Policy.
- SecureShop User Account Management Procedure.

### 4. Audit Team

| Role | Responsibility |
|---|---|
| Lead Auditor | Plans and manages the audit |
| Auditor | Performs testing and collects evidence |
| IT Representative | Provides relevant records |
| GRC Manager | Receives audit results |

### 5. Audit Methodology

The auditor will use:

- Document review.
- Interviews.
- Record inspection.
- Sample testing.
- Observation.
- Configuration review where authorized.

### 6. Audit Schedule

| Activity | Planned Day |
|---|---|
| Opening Meeting | Day 1 |
| Document Review | Day 1 |
| Employee Access Testing | Day 2 |
| Privileged Access Review | Day 2 |
| Evidence Evaluation | Day 3 |
| Closing Meeting | Day 3 |
| Audit Report | Day 4 |

### 7. Expected Deliverables

- Audit Working Papers.
- Evidence Register.
- Audit Findings Register.
- Internal Audit Report.

**Status:** Planned – Training Example.

---

# 10. PRACTICAL SESSION – AUDIT INTERVIEW QUESTIONS

A GRC auditor must communicate with different departments.

For the access management audit, you may interview the IT manager.

### Questions to Ask

1. How are new employee accounts created?
2. Who approves access requests?
3. How are privileged accounts managed?
4. How frequently are access rights reviewed?
5. How are terminated employee accounts disabled?
6. How are access exceptions approved?
7. How is unauthorized access investigated?
8. What evidence is retained?

### Why Are Interviews Important?

Interviews help the auditor understand how a process works.

However, an interview alone may not prove that a control is operating effectively.

The auditor should verify important statements using appropriate evidence.

Example:

IT Manager says:

"We disable employee accounts immediately after termination."

Auditor should request:

- Employee termination records.
- Account deactivation records.
- Relevant system reports.

The auditor then compares the records.

---

# 11. PRACTICAL SESSION – AUDIT SAMPLING

An auditor may not be able to check every transaction or user account.

Sampling allows the auditor to select a portion of records for testing.

### Example

SecureShop has 150 employee accounts.

The auditor selects 15 accounts for testing.

The auditor checks:

- Account owner.
- Approval evidence.
- Assigned permissions.
- Role suitability.
- Review history.

### Sample Testing Register

| Sample ID | User ID | Approval | Permission Appropriate | Result |
|---|---|---|---|---|
| S-001 | USER-001 | Yes | Yes | Pass |
| S-002 | USER-002 | Yes | Yes | Pass |
| S-003 | USER-003 | No | No | Exception |
| S-004 | USER-004 | Yes | Yes | Pass |
| S-005 | USER-005 | Yes | No | Exception |

This is an illustrative sample, not actual organizational evidence.

### Important

Sampling has limitations.

If an auditor tests 15 accounts, the result does not automatically establish that all 150 accounts are correct.

The auditor should select an appropriate sample based on the audit objective, population, risk and available audit methodology.

---

# 12. PRACTICAL SESSION – AUDIT WORKING PAPERS

Audit working papers are records prepared and maintained by the auditor to document audit procedures, evidence, analysis and conclusions.

Create:

`Audit-Working-Papers.md`

### Example

**Audit ID:** IA-001

**Control:** A.5.18 – Access Rights

**Audit Objective:** Verify that access rights are approved and reviewed.

**Procedure:**

1. Obtain the user access register.
2. Select a sample of accounts.
3. Verify approval evidence.
4. Compare permissions with job responsibilities.
5. Check access review records.

**Evidence Collected:**

- User access register.
- Approval tickets.
- HR employee records.
- Access review report.

**Result:**

Two sampled accounts had exceptions.

**Auditor Conclusion:**

Further investigation is required to determine whether access rights are consistently approved and appropriate.

**Working Paper Reference:** WP-IA-001-01.

---

# 13. AUDIT INDEPENDENCE AND OBJECTIVITY

An auditor should not audit their own work where doing so creates a threat to objectivity.

### Example

An IT administrator creates user accounts and manages access permissions.

That administrator should not be the sole person independently auditing the effectiveness of the same access management process.

A suitable independent auditor or reviewer should perform the assessment.

### Why?

Because a person reviewing their own work may overlook mistakes or have a conflict of interest.

The organization must assign competent auditors and protect the objectivity of the audit process.

---

# 14. COMMON INTERNAL AUDIT MISTAKES

Avoid these mistakes:

1. Starting an audit without a defined scope.
2. Using unclear audit criteria.
3. Failing to understand the business process.
4. Accepting verbal statements without verification.
5. Collecting evidence without recording its source.
6. Ignoring previous audit findings.
7. Auditing one's own work without appropriate safeguards.
8. Selecting samples without a clear rationale.
9. Writing findings without supporting evidence.
10. Failing to communicate audit results.
11. Closing findings without verification.
12. Treating every observation as a nonconformity.

---

# 15. ISO 27001 CONNECTION

| ISO Reference | Relevance |
|---|---|
| Clause 4.1 | Understanding organizational context |
| Clause 6.1.2 | Information security risk assessment |
| Clause 7.5 | Documented information |
| Clause 9.1 | Monitoring and measurement |
| Clause 9.2 | Internal audit |
| Clause 9.3 | Management review |
| Clause 10.2 | Nonconformity and corrective action |
| Annex A 5.35 | Independent review of information security |
| Annex A 5.36 | Compliance with policies, rules and standards |

---

# 16. DAY 15 – GITHUB PRACTICAL DELIVERABLES

Create the following files:

**01. Internal Audit Programme**

`Internal-Audit-Programme.md`

**02. Access Management Audit Plan**

`Access-Management-Audit-Plan.md`

**03. Audit Working Papers**

`Audit-Working-Papers.md`

**04. Audit Sampling Register**

`Audit-Sampling-Register.md`

**05. Audit Interview Questions**

`Audit-Interview-Questions.md`

**06. Audit Scope and Criteria**

`Audit-Scope-and-Criteria.md`

**07. Internal Audit Checklist**

`Internal-Audit-Checklist.md`

Your first priority is to complete:

1. Internal Audit Programme.
2. Access Management Audit Plan.
3. Internal Audit Checklist.

---

# 17. DAY 15 – KNOWLEDGE CHECK

Answer these questions without looking at the notes.

1. What is an internal audit?
2. Why do organizations conduct internal audits?
3. What is ISO 27001 Clause 9.2?
4. What is an audit objective?
5. What is an audit scope?
6. What are audit criteria?
7. What is audit evidence?
8. What is an audit finding?
9. What is an audit conclusion?
10. What is the difference between an audit programme and an audit plan?
11. What is a risk-based audit?
12. Why is auditor independence important?
13. What is audit sampling?
14. What are audit working papers?
15. Why are interviews not always sufficient evidence?
16. What is the purpose of an opening meeting?
17. Why should auditors review previous audit findings?
18. What is the difference between an internal audit and a certification audit?
19. Why must audit conclusions be evidence-based?
20. What is the purpose of an audit report?

---

# 18. DAY 15 – COMPLETION CHECKLIST

- [ ] Understand internal auditing.
- [ ] Understand ISO 27001 Clause 9.2.
- [ ] Learn audit principles.
- [ ] Understand audit objectives, scope and criteria.
- [ ] Learn risk-based auditing.
- [ ] Understand audit programme vs audit plan.
- [ ] Create Internal Audit Programme.
- [ ] Create Access Management Audit Plan.
- [ ] Prepare an Internal Audit Checklist.
- [ ] Create Audit Working Papers.
- [ ] Understand audit sampling.
- [ ] Complete the knowledge check.

---

# DAY 15 – COMPLETED

**Topic:** Internal Audit Fundamentals.

**Practical Skills Developed:**

- Internal audit planning.
- Audit scope definition.
- Audit criteria identification.
- Risk-based audit preparation.
- Audit sampling.
- Evidence-based evaluation.
- Audit working paper preparation.
- Auditor independence and objectivity.

### NEXT: DAY 16 – AUDIT EVIDENCE, TESTING & FINDINGS

You will learn:

- Types of audit evidence.
- Sufficient and appropriate evidence.
- Evidence collection techniques.
- Control design testing.
- Operating effectiveness testing.
- Audit observations.
- Nonconformities.
- Finding severity and prioritization.
- Evidence registers.
- Professional audit finding writing.

**Professional Reminder:** An auditor does not audit documents alone. An auditor evaluates whether documented requirements are actually implemented and supported by reliable evidence.
