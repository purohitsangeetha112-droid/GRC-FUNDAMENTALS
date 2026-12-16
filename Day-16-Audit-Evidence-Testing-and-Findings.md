# DAY 16 – AUDIT EVIDENCE, TESTING & FINDINGS

**Domain:** Governance, Risk Management & Compliance  
**Standard:** ISO/IEC 27001:2022  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** Internal GRC Auditor

**Today's Goal:** Learn how to collect reliable audit evidence, test controls, identify nonconformities and prepare an Audit Evidence Register.

---

# 1. WHAT IS AUDIT EVIDENCE?

Audit evidence is information collected by an auditor to evaluate whether an organization follows its requirements and whether its security controls are working effectively.

An auditor should not make conclusions based only on assumptions or verbal explanations.

The auditor needs evidence.

### Example – SecureShop

SecureShop's Access Control Policy states:

"All new employee accounts must receive approval from the authorized manager before access is provided."

The auditor wants to verify this requirement.

The auditor requests:

1. Employee access request forms.
2. Manager approval records.
3. User account creation records.
4. Access permission reports.
5. Relevant system logs.

The auditor compares the records to determine whether the process is being followed.

**Important:** A document can show that a procedure exists. It does not automatically prove that the procedure is followed.

---

# 2. TYPES OF AUDIT EVIDENCE

An auditor may collect different types of evidence.

## 2.1 Documentary Evidence

Information available in documents and records.

Examples:

- Information Security Policy.
- Risk Register.
- Access Control Policy.
- Employee onboarding records.
- Supplier agreements.
- Security training records.
- Backup procedure.

**Example:**

The auditor requests SecureShop's approved Access Control Policy.

The document confirms the organization's stated access requirements.

However, the auditor must still test whether those requirements are implemented.

## 2.2 Digital or Electronic Evidence

Information collected from electronic systems.

Examples:

- User access reports.
- Authentication logs.
- Firewall configuration reports.
- Backup execution logs.
- System configuration records.
- Security monitoring reports.
- Ticketing system records.

**Example:**

The auditor requests a report of active employee accounts.

The report shows whether accounts exist and may help identify accounts requiring further investigation.

## 2.3 Interview Evidence

Information obtained by speaking with employees or management.

Example:

The auditor asks the IT manager:

"How do you remove access when an employee leaves the organization?"

The IT manager explains the account termination process.

The auditor should compare this explanation with HR termination records and account deactivation evidence.

## 2.4 Observation Evidence

Information obtained by directly observing a process or activity.

Examples:

- Observing a visitor registration process.
- Observing how employees access a restricted room.
- Observing an administrator perform an authorized access review.

Observation provides useful information about actual practices.

However, one observed activity may not establish that the process is followed consistently.

## 2.5 Analytical Evidence

Information obtained by comparing, calculating or analyzing records.

Examples:

- Comparing employee termination dates with account deactivation dates.
- Comparing approved access with actual permissions.
- Comparing backup schedules with backup execution records.
- Comparing risk register review dates with the audit schedule.

### Quick Revision

| Evidence Type | Example |
|---|---|
| Documentary | Approved security policy |
| Digital | System access log |
| Interview | IT manager explanation |
| Observation | Watching an access review |
| Analytical | Comparing HR and account records |

---

# 3. WHAT MAKES AUDIT EVIDENCE RELIABLE?

Not all evidence has the same strength.

A professional auditor evaluates evidence quality.

Consider these important characteristics.

## 3.1 Relevance

Evidence must relate to the audit objective.

Example:

If the audit is about user access management, a user access report is relevant.

A cafeteria attendance register is generally unrelated.

## 3.2 Reliability

Evidence should come from a trustworthy source.

Example:

A system-generated access report obtained through an authorized process may be more reliable than an informal spreadsheet prepared manually without verification.

## 3.3 Sufficiency

There should be enough evidence to support the audit conclusion.

Example:

Checking only one employee account may not provide enough evidence for an organization with 150 employees.

## 3.4 Accuracy

Evidence must correctly represent the situation being examined.

Example:

A backup report should relate to the correct system and reporting period.

## 3.5 Timeliness

Evidence should relate to the period being audited.

Example:

A backup report from three years ago cannot establish that backups are currently operating correctly.

**Remember:** Evidence must be relevant, reliable and sufficient for the conclusion being made.

---

# 4. WHAT IS CONTROL TESTING?

Control testing means checking whether a security control is properly designed and whether it is actually operating.

There are two important testing areas.

## 4.1 Design Effectiveness Testing

Design effectiveness checks whether a control is suitably designed to address the identified risk.

### Example

Risk:

Unauthorized employees may access customer information.

Control:

Access to the customer database requires manager approval and role-based permissions.

The auditor asks:

- Is there a documented approval process?
- Are access responsibilities defined?
- Are permissions restricted by job role?
- Is there a process for removing unnecessary access?

If the process does not address the risk adequately, the control may have a design weakness.

## 4.2 Operating Effectiveness Testing

Operating effectiveness checks whether the control is actually performed as intended.

### Example

SecureShop has a documented access approval process.

The auditor selects 15 employee accounts and checks:

- Was access approved?
- Was the correct permission assigned?
- Is the employee still authorized?
- Was access reviewed?
- Was unnecessary access removed?

If approvals are missing for sampled accounts, the auditor investigates whether the control is operating effectively.

### Important Difference

**Design Effectiveness:** Is the control designed properly?

**Operating Effectiveness:** Is the control actually working in practice?

A control can be well designed but poorly implemented.

---

# 5. PRACTICAL CONTROL TESTING – ACCESS MANAGEMENT

Now perform a realistic audit exercise.

### Audit Information

**Audit ID:** IA-001  
**Control:** Annex A 5.18 – Access Rights  
**Process:** Employee Access Management  
**Risk:** Unauthorized access to confidential customer information.

### Audit Procedure

Step 1: Request the employee access register.

Step 2: Request access approval records.

Step 3: Select a sample of 10 employee accounts.

Step 4: Verify account ownership.

Step 5: Compare assigned permissions with job responsibilities.

Step 6: Check approval evidence.

Step 7: Check whether access reviews were performed.

Step 8: Record exceptions.

### Sample Testing Results

The following is a fictional training dataset.

| Sample ID | Approval Available | Permission Appropriate | Review Completed | Result |
|---|---|---|---|---|
| S-001 | Yes | Yes | Yes | Pass |
| S-002 | Yes | Yes | Yes | Pass |
| S-003 | No | Yes | Yes | Exception |
| S-004 | Yes | No | Yes | Exception |
| S-005 | Yes | Yes | Yes | Pass |
| S-006 | Yes | Yes | No | Exception |
| S-007 | Yes | Yes | Yes | Pass |
| S-008 | Yes | Yes | Yes | Pass |
| S-009 | No | No | No | Exception |
| S-010 | Yes | Yes | Yes | Pass |

### Your Analysis

Total samples: 10

Passing samples: 6

Samples with exceptions: 4

Exception percentage:

(4 ÷ 10) × 100 = 40%

This percentage describes the selected sample only. It does not automatically represent the exception rate across all SecureShop accounts.

### Auditor's Interpretation

The sample indicates weaknesses in:

- Access approval.
- Permission assignment.
- Periodic access review.

The auditor should investigate the exceptions, establish their cause and determine whether the issues represent isolated cases or a wider control weakness.

---

# 6. WHAT IS AN AUDIT FINDING?

An audit finding is the result of comparing audit evidence with audit criteria.

A finding may identify:

- A requirement that has not been met.
- A control weakness.
- An implementation gap.
- A potential improvement opportunity.
- A practice that meets the requirement.

### Example

Audit Criterion:

SecureShop's Access Control Policy requires manager approval before employee access is granted.

Evidence:

The auditor reviewed 10 sampled employee accounts.

Two sampled accounts had no available approval records.

Finding:

Approval evidence was unavailable for two sampled accounts.

This is an evidence-based observation. The auditor should investigate further before determining the final classification.

---

# 7. TYPES OF AUDIT FINDINGS

Different organizations may use different finding classifications.

A common classification approach is:

## 7.1 Major Nonconformity

A significant failure to meet a requirement.

Example:

The organization has no effective access management process for its critical customer database, creating a significant control weakness.

## 7.2 Minor Nonconformity

An isolated or limited failure to meet a requirement that does not indicate a complete breakdown of the relevant process.

Example:

A small number of employee access approvals cannot be located, while the overall approval process is established and operating.

The final classification depends on the applicable audit criteria, the extent of the issue and its impact.

## 7.3 Observation

An issue or concern that deserves attention but has not necessarily been established as a nonconformity.

Example:

Access reviews are performed, but the organization could improve how review completion is tracked.

## 7.4 Opportunity for Improvement

A recommendation that could improve an existing process.

Example:

SecureShop could automate access review reminders to reduce delays.

**Important:** An auditor should not classify every observation as a nonconformity. Findings must be supported by evidence and evaluated against defined criteria.

---

# 8. HOW TO WRITE A PROFESSIONAL AUDIT FINDING

A professional finding should be clear, factual and supported by evidence.

Use this structure:

1. Finding ID.
2. Audit area.
3. Audit criteria.
4. Condition.
5. Evidence.
6. Risk or impact.
7. Classification.
8. Recommended action.

### Practical Example

**Finding ID:** FIND-001

**Audit Area:** Access Management

**Audit Criteria:** SecureShop Access Control Policy.

**Requirement:** Employee access must receive authorized approval.

**Condition:** Approval evidence was unavailable for two of the ten sampled accounts.

**Evidence:** Sample testing records S-003 and S-009.

**Risk:** Unauthorized or inappropriate access may remain undetected.

**Classification:** To be determined after investigation.

**Recommended Action:** Investigate the affected accounts, verify authorization and strengthen approval record retention.

### Why Is This Professional?

It explains:

- What should happen.
- What actually happened.
- What evidence supports the finding.
- Why the issue matters.
- What action should be considered.

Avoid emotional language such as:

"IT team is careless."

Instead write:

"Approval evidence was unavailable for two sampled accounts."

Auditors report facts, not personal judgments.

---

# 9. WHAT IS ROOT CAUSE?

Root cause is the underlying reason why a problem occurred.

Identifying the root cause is important because correcting only the visible issue may not prevent it from happening again.

### Example – SecureShop

Problem:

Employee accounts are not consistently disabled after termination.

Possible causes:

- HR does not notify IT promptly.
- No formal termination checklist exists.
- Account deactivation is manual.
- No ownership is assigned.
- No monitoring exists for overdue deactivation.

The auditor should investigate which cause or combination of causes actually explains the issue.

### Five Whys Technique

Problem: Former employee account remained active.

**Why 1:** Why was the account active?

Because it was not disabled.

**Why 2:** Why was it not disabled?

Because IT did not receive a termination notification.

**Why 3:** Why was notification not received?

Because HR and IT use separate processes.

**Why 4:** Why are the processes not connected?

Because no formal notification workflow exists.

**Why 5:** Why was the workflow not established?

Because responsibility for coordinating employee termination access removal was not clearly defined.

Possible root cause:

Lack of a defined and coordinated HR-to-IT termination process.

This is a training example. In a real audit, each explanation must be verified.

---

# 10. WHAT IS AN AUDIT EVIDENCE REGISTER?

An Audit Evidence Register records the evidence requested, collected and reviewed during an audit.

It helps the auditor track evidence and maintain traceability.

Create this GitHub file:

`Audit-Evidence-Register.md`

### PROFESSIONAL AUDIT EVIDENCE REGISTER

| Evidence ID | Audit ID | Evidence Description | Source | Date Requested | Status | Finding Reference |
|---|---|---|---|---|---|---|
| EV-001 | IA-001 | Access Control Policy | GRC | 16 Dec | Received | - |
| EV-002 | IA-001 | User Access Register | IT | 16 Dec | Received | FIND-001 |
| EV-003 | IA-001 | Access Approval Records | IT | 16 Dec | Partially Received | FIND-001 |
| EV-004 | IA-001 | Privileged Account Report | IT | 16 Dec | Pending | - |
| EV-005 | IA-001 | Access Review Records | IT | 16 Dec | Received | FIND-002 |
| EV-006 | IA-001 | Employee Termination Records | HR | 16 Dec | Pending | - |

These are illustrative records, not evidence of a real audit.

### Additional Fields to Include

- Evidence owner.
- Reporting period.
- Collection method.
- Reviewer.
- Review date.
- File reference.
- Confidentiality classification.
- Evidence validation status.
- Comments.

**Security Reminder:** Audit evidence can contain confidential employee and customer information. Store it securely and restrict access. Do not upload real personal data, credentials or sensitive logs to a public GitHub repository.

---

# 11. WHAT IS AN AUDIT FINDINGS REGISTER?

An Audit Findings Register tracks identified issues until they are addressed and verified.

Create:

`Audit-Findings-Register.md`

### SAMPLE FINDINGS REGISTER

| Finding ID | Finding | Classification | Risk | Action Owner | Status |
|---|---|---|---|---|---|
| FIND-001 | Missing access approvals | Pending classification | Unauthorized access | IT Manager | Open |
| FIND-002 | Access review evidence incomplete | Pending classification | Excessive permissions | IT Manager | Open |
| FIND-003 | Privileged access review delayed | Observation | Privileged account misuse | Security Manager | Under Review |

### Additional Fields

Include:

- Audit ID.
- Requirement reference.
- Evidence reference.
- Root cause.
- Corrective action.
- Target completion date.
- Verification method.
- Closure approval.
- Closure date.

A finding should not be closed merely because the responsible department says the issue is fixed.

The auditor or authorized reviewer must verify the corrective action and its effectiveness.

---

# 12. AUDIT EVIDENCE COLLECTION METHODS

A professional auditor may use different methods.

### Method 1 – Document Review

Check policies, procedures, records and approvals.

Example:

Review the approved password policy.

### Method 2 – Inspection

Examine a record or system configuration.

Example:

Inspect a user access report.

### Method 3 – Inquiry

Ask employees or management questions.

Example:

Ask the IT manager how privileged accounts are approved.

### Method 4 – Observation

Observe a process being performed.

Example:

Observe an authorized employee access review.

### Method 5 – Reperformance

Independently repeat a control activity to evaluate its operation.

Example:

The auditor independently recalculates the completion percentage from an access review register and compares it with the reported result.

### Method 6 – Reconciliation

Compare two or more information sources.

Example:

Compare the HR employee termination list with the active user account list.

This can help identify accounts that may require investigation.

---

# 13. AUDIT REPORT STRUCTURE

After completing the audit, the auditor prepares an Internal Audit Report.

Create:

`Internal-Audit-Report.md`

### PROFESSIONAL AUDIT REPORT TEMPLATE

# INTERNAL AUDIT REPORT

**Organization:** SecureShop

**Audit ID:** IA-001

**Audit Title:** Access Management Audit

**Audit Period:** To be defined

**Auditor:** Assigned Internal Auditor

**Audit Status:** Training Example

## 1. Executive Summary

Provide a brief summary of the audit objective, scope and overall results.

## 2. Audit Objective

Evaluate whether employee access is authorized, appropriate and periodically reviewed.

## 3. Audit Scope

Employee accounts, privileged access and customer database access.

## 4. Audit Criteria

- Access Control Policy.
- User Account Management Procedure.
- Relevant ISO 27001 Annex A controls.

## 5. Audit Methodology

- Document review.
- Interviews.
- Record inspection.
- Sample testing.
- Evidence analysis.

## 6. Audit Results

Summarize:

- Controls tested.
- Evidence reviewed.
- Exceptions identified.
- Findings raised.
- Areas requiring further investigation.

## 7. Audit Findings

Include each finding with its evidence, criteria and classification.

## 8. Recommendations

Provide practical corrective action recommendations.

## 9. Conclusion

Explain the overall audit result based on the evidence reviewed.

## 10. Management Response

Record the responsible department's response and proposed actions.

## 11. Follow-Up

Record target dates and verification activities.

---

# 14. SECURESHOP CASE STUDY – BACKUP CONTROL AUDIT

Now apply the same concepts to another business process.

### Scenario

SecureShop stores important business information in cloud infrastructure.

Its Backup Procedure states:

- Critical business data must be backed up according to the approved schedule.
- Backup activities must be monitored.
- Backup failures must be investigated.
- Restoration tests must be performed at planned intervals.

The auditor selects a sample of backup records.

### Evidence Requested

1. Approved Backup Policy.
2. Backup Schedule.
3. Backup Execution Reports.
4. Backup Failure Records.
5. Restoration Test Reports.
6. Backup Access Permissions.
7. Incident Records relating to backup failures.

### Sample Findings

| Test | Expected Condition | Example Exception |
|---|---|---|
| Backup Schedule | Approved schedule exists | Schedule not approved |
| Backup Execution | Backups run as scheduled | Execution record missing |
| Failure Monitoring | Failed jobs investigated | No investigation record |
| Restoration Testing | Restoration tests performed | Test evidence unavailable |
| Access Restrictions | Backup access restricted | Excessive permissions identified |

### Auditor's Challenge

Suppose SecureShop provides a backup report showing:

"Backup completed successfully."

Can the auditor conclude that the organization can recover its data?

**No.**

A successful backup execution report does not prove that restoration will work.

The auditor should also review restoration test evidence and assess whether the restored data meets the organization's recovery requirements.

This is an important difference between backup execution and recoverability.

---

# 15. COMMON AUDIT EVIDENCE MISTAKES

Avoid these mistakes:

1. Accepting screenshots without checking their source or context.
2. Collecting evidence unrelated to the audit objective.
3. Using outdated records.
4. Treating interviews as sufficient proof of control operation.
5. Failing to record evidence references.
6. Ignoring missing records.
7. Assuming a successful backup means recovery is possible.
8. Closing findings without verification.
9. Writing findings without identifying the applicable requirement.
10. Uploading confidential evidence to public repositories.

---

# 16. ISO 27001 CONNECTION

| ISO Reference | Relevance |
|---|---|
| Clause 7.5 | Documented information |
| Clause 9.1 | Monitoring, measurement, analysis and evaluation |
| Clause 9.2 | Internal audit |
| Clause 9.3 | Management review |
| Clause 10.2 | Nonconformity and corrective action |
| Annex A 5.15 | Access control |
| Annex A 5.16 | Identity management |
| Annex A 5.18 | Access rights |
| Annex A 8.2 | Privileged access rights |
| Annex A 8.3 | Information access restriction |
| Annex A 8.13 | Information backup |

---

# 17. DAY 16 – GITHUB PRACTICAL DELIVERABLES

Create these files in your GRC project repository.

**01. Audit Evidence Register**

`Audit-Evidence-Register.md`

**02. Audit Findings Register**

`Audit-Findings-Register.md`

**03. Control Testing Sheet**

`Control-Testing-Sheet.md`

**04. Audit Working Papers**

`Audit-Working-Papers.md`

**05. Internal Audit Report**

`Internal-Audit-Report.md`

**06. Audit Evidence Collection Procedure**

`Audit-Evidence-Collection-Procedure.md`

**07. Backup Control Audit Checklist**

`Backup-Control-Audit-Checklist.md`

### Recommended Practical Order

First complete:

1. Audit Evidence Register.
2. Control Testing Sheet.
3. Audit Findings Register.
4. Internal Audit Report.

Use fictional sample data for your public portfolio.

---

# 18. DAY 16 – KNOWLEDGE CHECK

Answer these questions independently.

1. What is audit evidence?
2. Explain five types of audit evidence.
3. What is documentary evidence?
4. What is digital evidence?
5. What makes evidence reliable?
6. What is control testing?
7. Explain design effectiveness.
8. Explain operating effectiveness.
9. What is an audit finding?
10. What is a nonconformity?
11. Differentiate major and minor nonconformities.
12. What is an observation?
13. What is an opportunity for improvement?
14. What is audit sampling?
15. Why must auditors record evidence references?
16. What is root cause analysis?
17. What is the Five Whys technique?
18. What is an Audit Evidence Register?
19. What is an Audit Findings Register?
20. Why should a backup restoration test be reviewed separately from backup execution records?

---

# 19. DAY 16 – PRACTICAL ASSIGNMENT

You are the assigned GRC auditor for SecureShop.

The IT department provides the following information:

- 150 employee accounts.
- 20 privileged accounts.
- 10 sampled accounts have been selected.
- 2 sampled accounts have no approval evidence.
- 1 sampled account has permissions that do not match the employee's job responsibilities.
- 2 sampled accounts have no available periodic review evidence.

### Your Tasks

**Task 1:** Create an Audit Evidence Register.

**Task 2:** Create a Control Testing Sheet.

**Task 3:** Record the exceptions in an Audit Findings Register.

**Task 4:** Write one professional audit finding.

**Task 5:** Suggest a possible root cause that must be investigated.

**Task 6:** Recommend corrective actions.

**Task 7:** Define how the auditor will verify that the corrective actions are effective.

### Expected Learning Outcome

You should be able to explain the complete process:

Audit Criteria → Evidence Collection → Control Testing → Finding Identification → Root Cause Investigation → Corrective Action → Verification.

---

# 20. DAY 16 – COMPLETION CHECKLIST

- [ ] Understand audit evidence.
- [ ] Learn different evidence types.
- [ ] Understand evidence reliability.
- [ ] Understand design effectiveness testing.
- [ ] Understand operating effectiveness testing.
- [ ] Perform sample control testing.
- [ ] Learn audit finding classifications.
- [ ] Understand root cause analysis.
- [ ] Create an Audit Evidence Register.
- [ ] Create an Audit Findings Register.
- [ ] Prepare an Internal Audit Report.
- [ ] Complete the practical assignment.

---

# DAY 16 – COMPLETED

**Topic:** Audit Evidence, Testing & Findings.

**Practical Skills Developed:**

- Evidence collection.
- Evidence evaluation.
- Control testing.
- Audit sampling.
- Finding documentation.
- Root cause investigation.
- Audit report preparation.
- Corrective action recommendations.

### NEXT: DAY 17 – CORRECTIVE ACTIONS, ROOT CAUSE ANALYSIS & CAPA

You will learn:

- Corrective action vs correction.
- Root cause analysis techniques.
- Five Whys.
- Fishbone analysis.
- Corrective and Preventive thinking.
- CAPA management.
- Action ownership.
- Target dates.
- Effectiveness verification.
- Corrective Action Register.

**Professional Reminder:** A good GRC auditor does not simply identify problems. A good auditor ensures that findings are supported by evidence, clearly communicated and followed through to verified resolution.
