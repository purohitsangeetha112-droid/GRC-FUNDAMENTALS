# DAY 07 – ENTERPRISE INFORMATION SECURITY RISK REGISTER

**Domain:** Governance, Risk Management & Compliance  
**Topic:** Enterprise Risk Register, Risk Ownership, Inherent Risk and Residual Risk  
**Organization:** SecureShop E-Commerce  
**Learning Level:** Beginner to Professional  
**Practical Deliverable:** Enterprise Information Security Risk Register

---

# 1. LEARNING OBJECTIVES

By the end of Day 7, I should understand:

1. What an Enterprise Risk Register is.
2. Why organizations maintain risk registers.
3. The difference between a Risk Assessment Sheet and a Risk Register.
4. How to document organizational risks.
5. How to write professional risk statements.
6. Risk identification and ownership.
7. Inherent and residual risk.
8. Existing controls and control effectiveness.
9. Risk status and treatment status.
10. Risk acceptance and approval.
11. Risk review and monitoring.
12. How to maintain a professional Enterprise Risk Register.

---

# 2. WHAT IS A RISK REGISTER?

## Definition

A Risk Register is a structured document used by an organization to record, track, monitor and manage identified risks.

In simple words:

A Risk Register helps an organization understand:

- What risks exist?
- Which assets are affected?
- What could happen?
- How serious are the risks?
- Who is responsible?
- What controls currently exist?
- What actions are required?
- What is the current risk level?
- Has the risk been resolved or accepted?

### Example

SecureShop identifies a risk involving unauthorized access to customer information.

The organization documents:

- Risk ID.
- Asset.
- Threat.
- Vulnerability.
- Risk statement.
- Likelihood.
- Impact.
- Risk score.
- Existing controls.
- Risk owner.
- Treatment decision.
- Current status.

This information is maintained in the Enterprise Risk Register.

---

# 3. WHY DOES AN ORGANIZATION NEED A RISK REGISTER?

A Risk Register supports organizational decision-making.

Important purposes:

1. Maintains a centralized record of risks.
2. Identifies important security issues.
3. Assigns responsibility.
4. Tracks risk treatment activities.
5. Supports management decisions.
6. Helps prioritize resources.
7. Supports internal audits.
8. Helps monitor changes in risk.
9. Supports compliance activities.
10. Provides visibility into the organization's risk exposure.

### Real GRC Example

Suppose SecureShop identifies 25 information security risks.

Without a Risk Register:

- Risk information may be scattered.
- Owners may not be assigned.
- Treatment actions may be forgotten.
- Management may not know which risks are serious.

With a Risk Register:

- Every risk has a unique ID.
- Every risk has an owner.
- Every risk has an assessment.
- Every risk has a treatment decision.
- Every risk can be monitored.

---

# 4. RISK ASSESSMENT SHEET VS RISK REGISTER

These documents are related but serve different purposes.

## Risk Assessment Sheet

Used to assess and analyze identified risks.

It focuses on:

- Threats.
- Vulnerabilities.
- Likelihood.
- Impact.
- Risk calculation.
- Risk justification.

## Enterprise Risk Register

Used to manage risks throughout their lifecycle.

It focuses on:

- Risk identification.
- Risk ownership.
- Inherent risk.
- Existing controls.
- Residual risk.
- Treatment decisions.
- Action plans.
- Approval.
- Monitoring.
- Review.

### Difference

| Risk Assessment Sheet | Enterprise Risk Register |
|---|---|
| Focuses on risk analysis | Focuses on ongoing risk management |
| Calculates risk | Tracks and manages risk |
| Records likelihood and impact | Records assessment and treatment |
| Supports risk evaluation | Supports management oversight |
| May be used during assessment | Maintained throughout the risk lifecycle |

**Important:** An organization may combine both into one workbook or maintain separate documents. The structure depends on its risk management process.

---

# 5. HOW TO WRITE A PROFESSIONAL RISK STATEMENT

A risk statement should clearly explain:

1. The cause or weakness.
2. The uncertain event.
3. The possible consequence.

### Recommended Structure

**Because of [cause or vulnerability], [risk event] may occur, resulting in [business impact].**

### Example 1 – Weak Risk Statement

Customer database risk.

This statement is incomplete because it does not explain what could happen.

### Example 2 – Better Risk Statement

Because of excessive database access permissions, unauthorized individuals may access customer records, resulting in information exposure, regulatory consequences and reputational damage.

### Example 3 – Another Risk Statement

Because employee accounts are not consistently disabled during offboarding, former employees may retain unauthorized access to organizational systems, resulting in data exposure or unauthorized system activity.

### Example 4 – Third-Party Risk

Because SecureShop depends on an external payment provider without a sufficiently tested alternative arrangement, a provider outage may interrupt customer transactions, resulting in revenue loss and customer dissatisfaction.

### Professional Tip

Avoid writing vague statements such as:

- Security problem.
- Database issue.
- Network problem.
- Employee risk.

A professional risk statement must describe a possible event and its consequences.

---

# 6. WHAT IS INHERENT RISK?

## Definition

Inherent Risk is the level of risk before considering the effect of existing controls.

Example:

Asset: Customer Database.

Risk: Unauthorized access.

Likelihood = 4.

Impact = 5.

Inherent Risk Score:

4 × 5 = 20.

Risk Level = Critical under the SecureShop scoring criteria.

This represents the assessed risk before accounting for existing safeguards.

---

# 7. WHAT IS RESIDUAL RISK?

## Definition

Residual Risk is the risk that remains after considering the effect of existing controls.

Example:

Asset: Customer Database.

Inherent Risk:

Likelihood = 4.

Impact = 5.

Score = 20.

Existing controls:

- Role-Based Access Control.
- Multi-Factor Authentication.
- Database Audit Logging.
- Periodic Access Reviews.

After evaluating the controls, the organization assesses:

Residual Likelihood = 2.

Residual Impact = 5.

Residual Risk:

2 × 5 = 10.

Residual Risk Level = High.

### Important

Controls may reduce likelihood, impact or both, depending on their purpose and effectiveness.

Do not automatically reduce the impact rating simply because a control exists.

For example, MFA may reduce the likelihood of account compromise, but a successful compromise could still expose sensitive information.

### Comparison

| Inherent Risk | Residual Risk |
|---|---|
| Before considering existing controls | After considering existing controls |
| Shows initial exposure | Shows remaining exposure |
| Used to understand original risk | Used to understand current risk |

---

# 8. WHAT IS RISK OWNERSHIP?

## Definition

A Risk Owner is the person or role accountable for managing a particular risk.

Responsibilities include:

- Understanding the risk.
- Reviewing the risk assessment.
- Deciding or recommending treatment.
- Coordinating risk treatment.
- Monitoring changes.
- Escalating significant issues.
- Seeking approval where required.

### Example

Risk: Unauthorized access to customer information.

Risk Owner: Data Manager.

The Data Manager is responsible for ensuring the business risk is understood and appropriately managed.

The Database Administrator may implement technical safeguards.

### Important Difference

Risk Owner ≠ Control Owner.

**Risk Owner:**

Accountable for managing the risk.

**Control Owner:**

Responsible for ensuring a particular control is implemented and operating.

### Example

Risk: Unauthorized access to customer information.

Risk Owner: Data Manager.

Control: Database Access Control.

Control Owner: Database Administrator.

---

# 9. WHAT ARE EXISTING CONTROLS?

Existing controls are safeguards that are already implemented to manage identified risks.

Examples:

| Risk | Existing Control |
|---|---|
| Unauthorized Access | Role-Based Access Control |
| Account Compromise | MFA |
| Data Loss | Backup |
| Malware | Endpoint Protection |
| Physical Theft | Access Cards |
| Phishing | Employee Awareness Training |
| Unauthorized Network Traffic | Firewall |
| Unapproved Changes | Change Management |

### GRC Analyst Responsibility

The GRC Analyst should verify:

- Does the control exist?
- Is it appropriately designed?
- Is it implemented?
- Is it operating?
- Is there supporting evidence?
- Are there exceptions?

A policy document alone does not prove that a control is operating effectively.

---

# 10. WHAT IS A RISK TREATMENT DECISION?

After assessing a risk, the organization determines how to respond.

There are four commonly used risk treatment options.

## 1. Risk Modification

Implement controls to reduce the risk.

Example:

Weak database access control.

Treatment:

- Implement least privilege.
- Introduce MFA where appropriate.
- Review access permissions.
- Monitor database activity.

## 2. Risk Avoidance

Stop the activity that creates the risk.

Example:

An organization stops using an unnecessary application that exposes sensitive information.

## 3. Risk Sharing

Share or transfer part of the risk through arrangements such as insurance or contractual agreements.

Example:

Cyber insurance may help transfer certain financial consequences.

**Important:** Insurance does not eliminate the underlying cybersecurity risk or the organization's responsibility for information security.

## 4. Risk Retention

The organization decides to retain the risk after evaluating it and obtaining appropriate approval.

Example:

A low-level operational risk is accepted because the cost of additional treatment is disproportionate to the expected benefit.

Risk retention should be informed, documented and authorized.

---

# 11. WHAT IS A RISK TREATMENT PLAN?

## Definition

A Risk Treatment Plan is a document that describes the actions an organization will take to modify identified risks.

It typically includes:

- Risk ID.
- Risk description.
- Treatment option.
- Proposed controls.
- Action owner.
- Target date.
- Required resources.
- Implementation status.
- Verification evidence.
- Residual risk.

### Example

Risk ID: R-001.

Risk: Unauthorized access to customer information.

Treatment Option: Risk Modification.

Actions:

1. Review existing user permissions.
2. Remove unnecessary access.
3. Implement MFA where required.
4. Enable database audit logging.
5. Establish periodic access reviews.

Action Owner: Database Administrator.

Risk Owner: Data Manager.

Target Date: 30 days.

Verification Evidence:

- Approved access review.
- Updated permission list.
- MFA configuration evidence.
- Database audit logs.

---

# 12. WHAT IS RISK STATUS?

Risk status tells the organization the current state of a risk or its treatment.

Common statuses:

**Open**

Risk has been identified and requires further action.

**In Progress**

Treatment activities are underway.

**Under Review**

The risk or its treatment is being reviewed.

**Accepted**

An authorized person has approved retaining the risk.

**Closed**

The risk record has been formally closed according to the organization's process.

### Important

A risk should not automatically be marked Closed simply because one action has been completed.

The organization should verify that the risk has been addressed or that closure is justified.

---

# 13. WHAT IS RISK REVIEW?

Risk management is not a one-time activity.

A risk may change because of:

- New technology.
- New threats.
- New vulnerabilities.
- Organizational changes.
- New vendors.
- Changes in business processes.
- Security incidents.
- Changes in regulations.
- Control failures.

### Example

SecureShop previously assessed its payment gateway risk.

Later, the payment provider changes its service architecture.

The existing risk assessment may no longer reflect the current situation.

The GRC team should review the risk and determine whether reassessment is necessary.

### Common Review Activities

- Review likelihood.
- Review impact.
- Check control effectiveness.
- Verify treatment progress.
- Update residual risk.
- Confirm risk ownership.
- Record management decisions.

---

# 14. SECURESHOP – ENTERPRISE RISK REGISTER

## Organization Profile

- Industry: E-Commerce.
- Employees: 150.
- Customers: 50,000.
- Business Model: Online Shopping.
- Infrastructure: Cloud-Based.
- Payment Processing: External Provider.
- Main Assets: Customer Database, Web Application, Payment Application, Employee Records and Cloud Infrastructure.

## Risk Scoring Criteria

| Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

These are illustrative SecureShop criteria.

## SAMPLE ENTERPRISE RISK REGISTER

| Risk ID | Risk Description | Inherent Score | Existing Controls | Residual Score | Risk Owner | Status |
|---|---|---:|---|---:|---|---|
| R-001 | Unauthorized access to customer information due to excessive permissions | 20 | RBAC, MFA | 10 | Data Manager | Open |
| R-002 | Employee information exposure due to weak access reviews | 12 | Access Control | 8 | HR Manager | In Progress |
| R-003 | Web application compromise due to unpatched software | 16 | Patch Management | 8 | IT Manager | In Progress |
| R-004 | Cloud information exposure due to incorrect storage configuration | 15 | Cloud Access Restrictions | 5 | Cloud Manager | Open |
| R-005 | Data exposure following laptop theft due to missing encryption | 12 | Device Password | 6 | IT Manager | Open |
| R-006 | Payment interruption due to external provider disruption | 15 | Vendor SLA | 10 | Finance Manager | Open |
| R-007 | Backup recovery failure due to insufficient isolation and testing | 15 | Scheduled Backup | 8 | Infrastructure Manager | In Progress |
| R-008 | Employee account compromise through phishing | 16 | Email Filtering | 8 | IT Manager | In Progress |
| R-009 | Unauthorized server-room access due to weak physical controls | 8 | Visitor Register | 4 | Facilities Manager | Open |
| R-010 | Incorrect payroll records due to insufficient change verification | 9 | Approval Process | 4 | HR Manager | Open |

**Note:** All values and controls in this sample are illustrative. A real risk register must use verified existing controls and justified residual ratings. The status shown is an example of record tracking, not proof that treatment has been completed.

---

# 15. PROFESSIONAL RISK REGISTER FIELDS

For a professional GRC portfolio, your Enterprise Risk Register should include more than just risk scores.

Recommended columns:

| Field | Purpose |
|---|---|
| Risk ID | Unique risk reference |
| Risk Title | Short risk name |
| Risk Description | Complete risk statement |
| Asset ID | Related asset |
| Business Function | Affected department or service |
| Threat | Potential source of harm |
| Vulnerability | Identified weakness |
| Risk Category | Technical, operational, third-party, etc. |
| Inherent Likelihood | Initial likelihood |
| Inherent Impact | Initial impact |
| Inherent Score | Initial risk calculation |
| Inherent Level | Initial risk classification |
| Existing Controls | Current safeguards |
| Control Effectiveness | Evaluation of control performance |
| Residual Likelihood | Likelihood after considering controls |
| Residual Impact | Impact after considering controls |
| Residual Score | Remaining risk calculation |
| Residual Level | Remaining risk classification |
| Risk Owner | Accountable person |
| Treatment Option | Avoid, modify, share or retain |
| Treatment Status | Current action progress |
| Target Date | Expected completion |
| Evidence | Supporting documentation |
| Review Date | Next planned review |
| Approval | Required authorization |

---

# 16. HOW A GRC ANALYST MAINTAINS A RISK REGISTER

Follow this process:

**STEP 1 – Identify the Risk**

Use the Asset Register and Threat and Vulnerability Register.

↓

**STEP 2 – Write the Risk Statement**

Describe the cause, event and consequence.

↓

**STEP 3 – Calculate Inherent Risk**

Assess likelihood and impact before considering existing controls.

↓

**STEP 4 – Identify Existing Controls**

Record the safeguards already implemented.

↓

**STEP 5 – Evaluate Control Effectiveness**

Review design, implementation and operation.

↓

**STEP 6 – Assess Residual Risk**

Determine the remaining risk after considering controls.

↓

**STEP 7 – Assign Risk Owner**

Identify the person accountable for the risk.

↓

**STEP 8 – Decide Treatment**

Select an appropriate treatment option.

↓

**STEP 9 – Track Actions**

Monitor action owners, deadlines and evidence.

↓

**STEP 10 – Review and Update**

Update the risk record when circumstances change or at planned intervals.

---

# 17. AUDIT PERSPECTIVE – HOW TO VERIFY A RISK REGISTER

A GRC Analyst or Internal Auditor should not simply trust the Risk Register.

They should check whether the information is accurate and supported.

### Audit Questions

**Risk Identification**

- Are all important business areas covered?
- Are risks linked to actual assets?
- Are risk statements understandable?
- Are important dependencies considered?

**Risk Assessment**

- Is the scoring methodology documented?
- Are likelihood ratings justified?
- Are impact ratings justified?
- Are risk levels calculated correctly?

**Risk Ownership**

- Does every risk have an assigned owner?
- Does the owner understand the risk?
- Are responsibilities clearly documented?

**Existing Controls**

- Are controls actually implemented?
- Is there evidence of operation?
- Are control failures recorded?
- Are control weaknesses considered?

**Residual Risk**

- Is residual risk assessed after considering existing controls?
- Are ratings justified?
- Are unacceptable risks escalated?

**Risk Treatment**

- Is there an approved treatment plan?
- Are actions assigned?
- Are deadlines documented?
- Is implementation evidence available?

**Monitoring**

- Are review dates maintained?
- Are overdue actions identified?
- Are changes recorded?
- Are management decisions documented?

---

# 18. PRACTICAL ASSIGNMENT – BUILD YOUR ENTERPRISE RISK REGISTER

Create a file named:

`Enterprise-Information-Security-Risk-Register.xlsx`

### Required Columns

1. Risk ID.
2. Risk Title.
3. Risk Description.
4. Asset ID.
5. Asset Name.
6. Business Function.
7. Threat.
8. Vulnerability.
9. Risk Category.
10. Inherent Likelihood.
11. Inherent Impact.
12. Inherent Score.
13. Inherent Level.
14. Existing Controls.
15. Control Effectiveness.
16. Residual Likelihood.
17. Residual Impact.
18. Residual Score.
19. Residual Level.
20. Risk Owner.
21. Treatment Option.
22. Treatment Status.
23. Action Owner.
24. Target Date.
25. Evidence Required.
26. Review Date.
27. Approval Status.

### Excel Formulas

Inherent Risk Score:

`=J2*K2`

Residual Risk Score:

`=P2*Q2`

Inherent Risk Level:

`=IF(L2<=4,"Low",IF(L2<=9,"Medium",IF(L2<=16,"High","Critical")))`

Residual Risk Level:

`=IF(R2<=4,"Low",IF(R2<=9,"Medium",IF(R2<=16,"High","Critical")))`

These formulas use the SecureShop risk criteria established in Day 6.

### Assignment Requirements

- Create at least 15 risk records.
- Use your Day 4 Asset Register.
- Use your Day 5 Threat and Vulnerability Register.
- Use your Day 6 Risk Assessment Sheet.
- Write professional risk statements.
- Calculate inherent risk.
- Identify existing controls.
- Assess control effectiveness.
- Calculate residual risk.
- Assign risk owners.
- Select treatment options.
- Add evidence requirements.
- Assign review dates.

Do not claim a risk has been reduced simply because a control has been listed. The control must be evaluated and supported by evidence.

---

# 19. DAY 07 – KNOWLEDGE CHECK

## Section A – Definitions

1. What is an Enterprise Risk Register?
2. What is risk ownership?
3. What is a risk treatment plan?
4. What is inherent risk?
5. What is residual risk?
6. What is risk retention?
7. What is risk review?
8. What is treatment status?

## Section B – Differences

9. Differentiate between a Risk Assessment Sheet and a Risk Register.
10. Differentiate between Risk Owner and Control Owner.
11. Differentiate between inherent and residual risk.
12. Differentiate between risk acceptance and risk avoidance.
13. Differentiate between existing controls and proposed controls.

## Section C – Practical Questions

14. Why should every risk have an owner?
15. Why should residual risk be reassessed?
16. Why is evidence important in risk management?
17. Can a risk remain open after treatment activities begin?
18. Why should management review significant risks?
19. What should happen when a risk changes?
20. Why should an organization maintain a centralized Risk Register?

---

# 20. PROFESSIONAL REFERENCE – ISO/IEC 27001:2022

## Clause 6.1.2 – Information Security Risk Assessment

The organization establishes and applies its risk assessment process.

The process includes identifying, analyzing and evaluating information security risks.

## Clause 6.1.3 – Information Security Risk Treatment

The organization selects appropriate risk treatment options and determines the controls necessary to implement its treatment decisions.

It also prepares a Statement of Applicability.

## Clause 8.2 – Information Security Risk Assessment

Risk assessments are performed at planned intervals and when significant changes are proposed or occur.

## Clause 8.3 – Information Security Risk Treatment

The organization implements its information security risk treatment plan and retains documented information about the results.

## Clause 9.3 – Management Review

Management reviews the ISMS at planned intervals to ensure its continuing suitability, adequacy and effectiveness.

Risk information can support management review and decision-making.

---

# 21. DAY 07 – FINAL REVISION

Remember:

- Risk Register = Central record for managing risks.
- Risk Statement = Cause + Event + Consequence.
- Risk Owner = Person accountable for managing a risk.
- Control Owner = Person responsible for a control.
- Inherent Risk = Risk before considering existing controls.
- Residual Risk = Risk remaining after considering existing controls.
- Risk Treatment = Action taken to modify a risk.
- Risk Retention = Decision to retain a risk.
- Risk Review = Reassessment and monitoring of risks.
- Evidence = Information supporting the assessment and decisions.

### MOST IMPORTANT RISK MANAGEMENT FLOW

**Asset → Threat → Vulnerability → Risk Identification → Risk Assessment → Existing Controls → Residual Risk → Treatment → Approval → Monitoring**

---

# DAY 07 COMPLETION CHECKLIST

- [ ] Understand Enterprise Risk Registers.
- [ ] Differentiate Risk Assessment Sheet and Risk Register.
- [ ] Write professional risk statements.
- [ ] Understand inherent risk.
- [ ] Understand residual risk.
- [ ] Understand Risk Owner and Control Owner.
- [ ] Identify existing controls.
- [ ] Understand risk treatment options.
- [ ] Understand risk treatment plans.
- [ ] Understand risk status and review.
- [ ] Complete the practical assignment.
- [ ] Create the Enterprise Risk Register.

**DAY 07 STATUS:** Enterprise Information Security Risk Register.

**PRACTICAL DELIVERABLE:** Enterprise Risk Register.

**NEXT SESSION: DAY 08 – INFORMATION SECURITY RISK TREATMENT, RISK ACCEPTANCE AND STATEMENT OF APPLICABILITY.**
