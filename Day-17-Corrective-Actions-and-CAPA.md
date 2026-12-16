# DAY 17 – CORRECTIVE ACTIONS, ROOT CAUSE ANALYSIS & CAPA

**Domain:** Governance, Risk Management & Compliance  
**Standard:** ISO/IEC 27001:2022  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** GRC Analyst / Internal Auditor

**Today's Goal:** Learn how to manage audit findings from identification to verified closure using Root Cause Analysis and Corrective and Preventive Action (CAPA).

---

# 1. WHAT HAPPENS AFTER AN AUDIT FINDING?

In Day 16, we learned how an auditor identifies findings using evidence.

Now imagine this situation.

### SecureShop Audit Finding

The internal auditor checks 10 employee accounts.

The results show:

- Two accounts have no available approval evidence.
- One account has permissions that do not match the employee's job role.
- Two accounts have no available periodic access review evidence.

The auditor records these findings.

But what happens next?

The organization must:

1. Review the finding.
2. Understand the problem.
3. Investigate the root cause.
4. Decide corrective actions.
5. Assign an action owner.
6. Set a target completion date.
7. Implement the actions.
8. Verify effectiveness.
9. Close the finding with evidence.

This process helps prevent the same problem from happening again.

---

# 2. WHAT IS A CORRECTION?

A correction is an immediate action taken to fix an identified problem.

It addresses the existing issue.

### Example

Problem:

An employee has unnecessary access to the customer database.

Correction:

The IT administrator removes the unnecessary permission.

The immediate problem is fixed.

However, this does not explain why the employee received unnecessary access.

The organization must investigate the underlying cause.

---

# 3. WHAT IS A CORRECTIVE ACTION?

A corrective action is an action taken to eliminate the cause of a detected nonconformity or other undesirable situation to prevent recurrence.

### Example

Problem:

An employee received excessive database permissions.

Correction:

Remove the excessive permissions.

Investigation:

The access request process does not require a comparison between requested permissions and the employee's job responsibilities.

Corrective action:

Update the access approval procedure to require role-based permission verification before granting access.

The organization should also train relevant employees and verify that the updated process is followed.

### Remember the Difference

**Correction:** Fix the current problem.

**Corrective Action:** Address the cause so the problem does not happen again.

---

# 4. WHAT IS CAPA?

CAPA stands for:

**Corrective and Preventive Action.**

CAPA is a structured approach for identifying problems, investigating their causes, implementing actions and verifying improvements.

In some organizations, CAPA is used as a combined process name.

ISO/IEC 27001:2022 Clause 10.2 specifically addresses nonconformity and corrective action. Continual improvement is addressed in Clause 10.1.

### CAPA Workflow

```text
        AUDIT FINDING
              |
              v
      IDENTIFY THE ISSUE
              |
              v
       IMMEDIATE CORRECTION
              |
              v
       ROOT CAUSE ANALYSIS
              |
              v
      CORRECTIVE ACTION PLAN
              |
              v
       ASSIGN ACTION OWNER
              |
              v
       IMPLEMENT ACTION
              |
              v
      COLLECT IMPLEMENTATION
             EVIDENCE
              |
              v
       EFFECTIVENESS TESTING
              |
        +-----+-----+
        |           |
      Failed      Passed
        |           |
        v           v
   REOPEN /      CLOSE FINDING
   REVISE PLAN
```

This workflow ensures that an organization does not close findings simply because an action has been reported as completed.

---

# 5. WHAT IS ROOT CAUSE ANALYSIS?

Root Cause Analysis (RCA) is a systematic process used to identify the underlying reason why a problem occurred.

It goes deeper than identifying the visible symptom.

### Example

Problem:

A former employee's account remains active.

Possible visible explanation:

IT forgot to disable the account.

But why did IT forget?

Possible underlying reasons:

- HR did not notify IT.
- No termination checklist exists.
- Responsibilities are unclear.
- No account deactivation tracking exists.
- No periodic review identifies inactive employee accounts.

The auditor should investigate and verify the actual cause.

**Important:** Do not automatically assume that an employee made a mistake. Investigate the process, technology, responsibilities and management arrangements.

---

# 6. ROOT CAUSE ANALYSIS METHOD 1 – FIVE WHYS

The Five Whys technique involves repeatedly asking "Why?" to investigate the underlying cause of a problem.

### SecureShop Example

**Problem:** Former employee account remained active.

**Why 1: Why was the account active?**

Because the account was not disabled.

**Why 2: Why was the account not disabled?**

Because IT did not receive a termination notification.

**Why 3: Why did IT not receive the notification?**

Because HR and IT use separate communication processes.

**Why 4: Why are the processes not coordinated?**

Because no formal termination notification workflow exists.

**Why 5: Why was no workflow established?**

Because responsibility for coordinating employee termination access removal was not clearly assigned.

### Possible Root Cause

Lack of a formally defined HR-to-IT employee termination process.

### Corrective Action

- Establish a formal termination workflow.
- Assign responsibility to HR and IT.
- Introduce a termination checklist.
- Track account deactivation.
- Periodically review termination records against active accounts.

The five questions are a guide, not a mandatory number. Continue investigating until the cause is sufficiently understood and supported by evidence.

---

# 7. ROOT CAUSE ANALYSIS METHOD 2 – FISHBONE DIAGRAM

The Fishbone Diagram is also called an Ishikawa Diagram.

It helps organize possible causes into categories.

### Example Problem

**Problem:** Employee access approvals are missing.

Investigate these categories:

### 1. People

- Employees do not understand the approval process.
- Managers are not aware of their responsibilities.
- Responsibilities are unclear.

### 2. Process

- No formal approval workflow.
- No approval verification step.
- No periodic process review.

### 3. Technology

- Access request system does not enforce approval.
- Approval records are not retained.
- Notifications are not working.

### 4. Management

- No process owner assigned.
- Insufficient oversight.
- No defined performance monitoring.

### 5. Documentation

- Outdated procedure.
- Missing approval records.
- Unclear instructions.

### 6. Measurement

- Approval completion is not monitored.
- No exception reports.
- No regular access review metrics.

### Text Diagram

```text
 PEOPLE --------\
 PROCESS --------\
 TECHNOLOGY ------\
 MANAGEMENT --------> MISSING ACCESS APPROVALS
 DOCUMENTATION ----/
 MEASUREMENT -----/
```

This method helps the GRC analyst investigate multiple possible causes instead of blaming one individual.

---

# 8. ROOT CAUSE ANALYSIS METHOD 3 – PROCESS MAPPING

Process mapping means documenting the steps in a process to identify where a failure occurs.

### Example – Employee Onboarding

Expected SecureShop process:

```text
HR SELECTS EMPLOYEE
        |
        v
EMPLOYEE DETAILS SENT TO IT
        |
        v
MANAGER APPROVES ACCESS
        |
        v
IT CREATES USER ACCOUNT
        |
        v
ROLE-BASED PERMISSIONS ASSIGNED
        |
        v
ACCESS VERIFIED
        |
        v
RECORDS RETAINED
```

Suppose the audit discovers that IT creates accounts before approval.

The process map helps identify the weak point.

Possible corrective action:

Modify the account creation workflow so that documented approval is required before access is granted.

---

# 9. CORRECTION VS CORRECTIVE ACTION VS PREVENTIVE THINKING

Understand these differences.

| Term | Meaning | SecureShop Example |
|---|---|---|
| Correction | Fix the current issue | Remove unnecessary access |
| Corrective Action | Eliminate the cause of an identified issue | Improve access approval workflow |
| Preventive Thinking | Identify and address potential problems before they occur | Introduce automated checks for new access requests |

### Important ISO Context

Older ISO management system standards often used a separate requirement called preventive action.

In ISO/IEC 27001:2022, Clause 10.2 focuses on nonconformity and corrective action. Risks and opportunities are also addressed through the organization's risk-based approach.

Do not describe preventive action as a separate requirement in Clause 10.2.

---

# 10. WHAT IS A CORRECTIVE ACTION PLAN?

A Corrective Action Plan records how the organization will address an identified finding.

It defines:

- What needs to be fixed.
- Why the problem happened.
- What action will be taken.
- Who is responsible.
- When the action must be completed.
- What evidence will prove implementation.
- How effectiveness will be verified.

### Example

**Finding ID:** FIND-001

**Problem:** Missing access approval records.

**Immediate Correction:** Verify the affected accounts and obtain authorization or remove access where it is not justified.

**Root Cause:** The access request process does not consistently enforce approval record retention.

**Corrective Action:**

1. Update the access management procedure.
2. Introduce mandatory approval fields.
3. Assign an approval owner.
4. Train relevant IT and management personnel.
5. Review new access requests periodically.

**Action Owner:** IT Manager.

**Target Date:** 30 December 2026.

**Implementation Evidence:**

- Updated procedure.
- Approved access requests.
- Training records.
- Access review records.

**Effectiveness Verification:**

Select a new sample of access requests and verify that the approval process is followed.

---

# 11. WHAT IS A CORRECTIVE ACTION REGISTER?

A Corrective Action Register is a central record used to track findings and their corrective actions.

Create this GitHub file:

`Corrective-Action-Register.md`

### SAMPLE CORRECTIVE ACTION REGISTER

| CAPA ID | Finding ID | Issue | Root Cause | Action Owner | Target Date | Status |
|---|---|---|---|---|---|---|
| CAPA-001 | FIND-001 | Missing access approvals | Approval workflow weakness | IT Manager | 30 Dec 2026 | Open |
| CAPA-002 | FIND-002 | Access review evidence missing | Review tracking not defined | Security Manager | 28 Dec 2026 | In Progress |
| CAPA-003 | FIND-003 | Privileged review delayed | Review responsibility unclear | IT Manager | 05 Jan 2027 | Planned |

These are fictional training records.

### Additional Professional Fields

Include:

- CAPA ID.
- Audit ID.
- Finding ID.
- Finding description.
- Applicable requirement.
- Immediate correction.
- Root cause.
- Corrective action.
- Action owner.
- Department.
- Priority.
- Target date.
- Actual completion date.
- Implementation evidence.
- Effectiveness test.
- Verification result.
- Closure approval.
- Closure date.
- Status.

---

# 12. HOW TO VERIFY CORRECTIVE ACTION EFFECTIVENESS

This is one of the most important responsibilities in GRC.

Suppose SecureShop updates its access approval procedure.

Can the auditor immediately close the finding?

No.

The auditor must verify whether the action actually works.

### Example

Original finding:

Two sampled accounts had no approval evidence.

Corrective action:

SecureShop introduces mandatory manager approval before account creation.

### Effectiveness Testing

The auditor:

1. Requests the updated procedure.
2. Reviews the approval workflow.
3. Selects a new sample of access requests.
4. Checks approval records.
5. Verifies permission suitability.
6. Confirms that records are retained.
7. Documents the test result.

### Possible Results

**Passed:**

All selected requests contain appropriate approval evidence and permissions are consistent with assigned roles.

**Failed:**

Some selected accounts still have missing approvals.

The finding should remain open or be reopened, and further investigation or action is required.

**Remember:** Action implementation and action effectiveness are two different things.

---

# 13. CAPA STATUS MANAGEMENT

Use consistent status values in your register.

### 1. Open

The finding has been recorded, but action has not started.

### 2. Planned

Corrective actions have been defined and approved.

### 3. In Progress

The responsible owner is implementing the actions.

### 4. Implemented – Pending Verification

The action has been completed, but effectiveness has not yet been verified.

### 5. Verification Failed

The corrective action did not resolve the issue effectively.

### 6. Closed

Implementation and effectiveness have been verified and closure has been authorized.

### Important

Do not use "Closed" simply because the action owner says the task is completed.

Closure requires appropriate verification evidence.

---

# 14. CAPA PRIORITY MANAGEMENT

Not every corrective action has the same urgency.

Priority should consider:

- Business impact.
- Security risk.
- Regulatory or contractual importance.
- Criticality of affected assets.
- Likelihood of recurrence.
- Existing compensating controls.

### Example

| Finding | Potential Impact | Suggested Priority |
|---|---|---|
| Former employee retains privileged access | High | High |
| Missing approval for one low-risk application | Limited | Medium |
| Outdated document formatting | Minimal | Low |
| Backup restoration test repeatedly fails | High | High |

These priorities are illustrative. The organization should define its own prioritization criteria.

---

# 15. CAPA METRICS – HOW DOES GRC MONITOR IMPROVEMENT?

A GRC analyst should monitor whether corrective actions are progressing.

Useful metrics include:

### 1. Open CAPA Count

Number of corrective actions that are not closed.

### 2. Overdue CAPA Count

Number of corrective actions past their target dates.

### 3. CAPA Completion Rate

Formula:

(Closed CAPAs ÷ Total CAPAs) × 100

Example:

Total CAPAs = 20

Closed CAPAs = 15

Completion Rate:

(15 ÷ 20) × 100 = 75%

### 4. Overdue CAPA Rate

Formula:

(Overdue CAPAs ÷ Open CAPAs) × 100

Example:

Open CAPAs = 10

Overdue CAPAs = 3

Overdue Rate:

(3 ÷ 10) × 100 = 30%

### 5. Repeat Finding Rate

Formula:

(Repeat Findings ÷ Total Findings) × 100

Example:

Total findings = 20

Repeat findings = 4

Repeat Finding Rate:

(4 ÷ 20) × 100 = 20%

### Why These Metrics Matter

If corrective actions repeatedly become overdue, management may need to review ownership, resources or escalation procedures.

If the same finding keeps appearing, the organization may not be addressing its underlying causes effectively.

---

# 16. PRACTICAL CASE STUDY – SECURESHOP

You are now the GRC analyst responsible for following up on internal audit findings.

### Scenario 1 – Missing Access Approval

**Finding:** Approval evidence missing for employee accounts.

Your tasks:

- Identify the immediate correction.
- Perform root cause analysis.
- Define corrective action.
- Assign an owner.
- Define implementation evidence.
- Plan effectiveness testing.

### Scenario 2 – Backup Restoration Failure

**Finding:** A scheduled backup restoration test failed.

Your investigation should consider:

- Backup configuration.
- Storage availability.
- Backup integrity.
- Restoration procedure.
- Employee responsibilities.
- Monitoring and escalation.

Possible corrective actions:

- Investigate the failure.
- Repair the underlying issue.
- Update restoration procedures if necessary.
- Assign restoration test ownership.
- Perform a new restoration test.
- Retain the results.

Do not assume that simply running another backup resolves a restoration failure.

### Scenario 3 – Supplier Assessment Not Updated

**Finding:** A critical cloud supplier's security assessment is outdated.

Possible investigation areas:

- Supplier review schedule.
- Contractual requirements.
- Vendor ownership.
- Change notifications.
- Risk reassessment procedure.

Possible corrective actions:

- Perform an updated supplier assessment.
- Review relevant contractual security requirements.
- Assign a supplier relationship owner.
- Establish periodic reassessment.
- Retain approval and review records.

---

# 17. ISO 27001 CONNECTION

| ISO Reference | Relevance |
|---|---|
| Clause 6.1.2 | Information security risk assessment |
| Clause 6.1.3 | Information security risk treatment |
| Clause 9.2 | Internal audit |
| Clause 9.3 | Management review |
| Clause 10.1 | Continual improvement |
| Clause 10.2 | Nonconformity and corrective action |
| Annex A 5.27 | Learning from information security incidents |
| Annex A 5.36 | Compliance with policies, rules and standards |

**Important:** Annex A controls are relevant reference controls. The organization should determine their applicability through its risk assessment and Statement of Applicability.

---

# 18. DAY 17 – GITHUB PRACTICAL DELIVERABLES

Create these files in your GRC repository.

**01. Corrective Action Register**

`Corrective-Action-Register.md`

**02. Root Cause Analysis**

`Root-Cause-Analysis.md`

**03. Five Whys Analysis**

`Five-Whys-Analysis.md`

**04. Fishbone Analysis**

`Fishbone-Analysis.md`

**05. CAPA Procedure**

`CAPA-Procedure.md`

**06. Corrective Action Verification Checklist**

`Corrective-Action-Verification-Checklist.md`

**07. CAPA Metrics Dashboard**

`CAPA-Metrics-Dashboard.md`

### Recommended Practical Order

First complete:

1. `Root-Cause-Analysis.md`
2. `Corrective-Action-Register.md`
3. `Corrective-Action-Verification-Checklist.md`

---

# 19. DAY 17 – KNOWLEDGE CHECK

Answer independently.

1. What is CAPA?
2. What is correction?
3. What is corrective action?
4. Explain the difference between correction and corrective action.
5. What is Root Cause Analysis?
6. Explain the Five Whys technique.
7. What is a Fishbone Diagram?
8. What is process mapping?
9. What is a Corrective Action Plan?
10. What is a Corrective Action Register?
11. What is an action owner?
12. Why must corrective actions have target dates?
13. What is effectiveness verification?
14. Why should an implemented action not be closed immediately?
15. What is a repeat finding?
16. What is an overdue CAPA?
17. Explain CAPA completion rate.
18. Explain overdue CAPA rate.
19. What is the difference between implementation evidence and verification evidence?
20. Which ISO 27001 clause addresses nonconformity and corrective action?

---

# 20. DAY 17 – PRACTICAL ASSIGNMENT

### Your Role

You are a GRC Analyst at SecureShop.

The internal audit team identifies this issue:

**Finding ID:** FIND-010

**Audit Area:** Employee Account Management

**Finding:**

A former employee's account remained active after employment termination.

### Your Assignment

Prepare a complete CAPA record.

**Task 1 – Correction**

What immediate action should be taken?

**Task 2 – Root Cause Analysis**

Use the Five Whys method.

**Task 3 – Corrective Action**

Define actions to prevent recurrence.

**Task 4 – Ownership**

Assign the responsible department and action owner.

**Task 5 – Timeline**

Set a realistic target date.

**Task 6 – Implementation Evidence**

Identify which documents or system records will prove the actions were implemented.

**Task 7 – Effectiveness Verification**

Explain how an auditor can confirm that the new process is working.

**Task 8 – Closure**

Define the conditions required before closing the finding.

### Expected Professional Output

Your completed CAPA record should contain:

- Finding ID.
- Problem description.
- Requirement reference.
- Immediate correction.
- Root cause.
- Corrective action.
- Action owner.
- Target date.
- Implementation evidence.
- Verification procedure.
- Verification result.
- Closure status.

---

# DAY 17 – COMPLETION CHECKLIST

- [ ] Understand CAPA.
- [ ] Understand correction vs corrective action.
- [ ] Learn Root Cause Analysis.
- [ ] Practice Five Whys.
- [ ] Understand Fishbone Analysis.
- [ ] Learn process mapping.
- [ ] Create a Corrective Action Register.
- [ ] Create a CAPA Procedure.
- [ ] Learn effectiveness verification.
- [ ] Understand CAPA status management.
- [ ] Calculate CAPA metrics.
- [ ] Complete the SecureShop assignment.

---

# DAY 17 – COMPLETED

**Topic:** Corrective Actions, Root Cause Analysis & CAPA.

**Practical Skills Developed:**

- Root Cause Analysis.
- Five Whys.
- Fishbone Analysis.
- Corrective Action Planning.
- CAPA Register Management.
- Action Ownership.
- Effectiveness Verification.
- Audit Finding Closure.
- CAPA Performance Monitoring.

### NEXT: DAY 18 – THIRD-PARTY RISK MANAGEMENT

You will learn:

- What is third-party risk?
- Vendor identification and classification.
- Critical vs non-critical vendors.
- Vendor due diligence.
- Security questionnaires.
- Vendor risk scoring.
- Contractual security requirements.
- Supplier assessment.
- Vendor risk register.
- Third-party monitoring.
- Vendor reassessment and offboarding.

**Professional Reminder:** A GRC analyst does not close a finding just because someone says the problem has been fixed. The analyst verifies the evidence, checks whether the underlying cause has been addressed and confirms that the corrective action is effective.
