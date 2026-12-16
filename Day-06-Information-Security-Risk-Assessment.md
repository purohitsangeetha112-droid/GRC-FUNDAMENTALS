# DAY 06 – INFORMATION SECURITY RISK ASSESSMENT

**Domain:** Governance, Risk Management & Compliance  
**Topic:** Risk Identification, Likelihood, Impact, Risk Scoring and Risk Matrix  
**Organization:** SecureShop E-Commerce  
**Learning Level:** Beginner to Professional  
**Practical Deliverable:** Risk Assessment Sheet

---

# 1. LEARNING OBJECTIVES

By the end of Day 6, I should understand:

1. What information security risk assessment means.
2. Why organizations perform risk assessments.
3. The difference between risk identification and risk analysis.
4. What likelihood means.
5. What impact means.
6. How to calculate a risk score.
7. How to use a 5 × 5 risk matrix.
8. How to determine risk levels.
9. How to identify inherent risk.
10. How to understand residual risk.
11. How to document risk assessment results.
12. How to justify risk ratings.
13. How to perform a practical risk assessment using SecureShop.

---

# 2. WHAT IS INFORMATION SECURITY RISK ASSESSMENT?

## Definition

Information Security Risk Assessment is the process of identifying, analyzing and evaluating risks that could affect an organization's information security.

In simple words:

It helps an organization understand:

- What could go wrong?
- How likely is it to happen?
- What would happen if it occurred?
- How serious is the risk?
- Does the organization need to take action?

### Example

SecureShop stores customer information in a database.

The database has excessive access permissions.

A cybercriminal or unauthorized user may gain access to customer records.

Possible consequences:

- Customer information exposure.
- Financial loss.
- Regulatory consequences.
- Reputational damage.

The GRC team must assess this risk and decide what action is necessary.

---

# 3. WHY IS RISK ASSESSMENT IMPORTANT?

Organizations perform risk assessments to:

1. Identify security risks.
2. Protect information assets.
3. Understand business impact.
4. Prioritize security improvements.
5. Support management decisions.
6. Allocate security resources.
7. Meet compliance requirements.
8. Reduce the likelihood of security incidents.
9. Support business continuity.
10. Monitor changing risks.

### Practical Example

SecureShop identifies 20 security risks.

However, the organization has limited resources.

It cannot address every risk at the same time.

Risk assessment helps management identify which risks require the most urgent attention.

---

# 4. THE THREE MAIN STAGES OF RISK ASSESSMENT

ISO/IEC 27001:2022 Clause 6.1.2 requires organizations to establish and apply an information security risk assessment process.

A commonly used risk assessment structure has three stages.

## Stage 1 – Risk Identification

Identify what could go wrong.

Example:

Customer database may be accessed by unauthorized individuals.

## Stage 2 – Risk Analysis

Analyze the identified risk.

Consider:

- Likelihood.
- Impact.
- Existing controls.
- Risk level.

Example:

Likelihood = 4

Impact = 5

Risk Score = 20

## Stage 3 – Risk Evaluation

Compare the risk analysis results against the organization's risk criteria.

Determine whether the risk is acceptable or requires treatment.

Example:

Risk Score = 20.

Risk Level = High.

Decision = Treatment required according to the organization's risk acceptance criteria.

### Remember

**Risk Identification → Risk Analysis → Risk Evaluation**

---

# 5. WHAT IS LIKELIHOOD?

## Definition

Likelihood is the possibility or chance that a particular risk event may occur.

In simple words:

How likely is the event to happen?

For this practical exercise, we will use a 1–5 likelihood scale.

## LIKELIHOOD SCALE

### Level 1 – Rare

The event is extremely unlikely to occur.

Example:

A highly unusual equipment failure with multiple independent safeguards in place.

### Level 2 – Unlikely

The event could happen, but it is not expected under normal conditions.

Example:

A minor technical failure with reliable maintenance arrangements.

### Level 3 – Possible

The event may occur under certain circumstances.

Example:

An employee accidentally sends information to the wrong recipient.

### Level 4 – Likely

The event has a strong possibility of occurring.

Example:

Repeated phishing attempts against employees with limited security awareness.

### Level 5 – Almost Certain

The event is expected to occur frequently or under normal operating conditions.

Example:

A recurring system failure that has not been corrected.

### Likelihood Table

| Score | Level | Meaning |
|---|---|---|
| 1 | Rare | Extremely unlikely |
| 2 | Unlikely | Not expected, but possible |
| 3 | Possible | May occur |
| 4 | Likely | Strong possibility |
| 5 | Almost Certain | Expected to occur frequently |

**Important:** Likelihood ratings should be supported by available information such as incident history, vulnerability information, threat intelligence and control performance. Do not assign ratings randomly.

---

# 6. WHAT IS IMPACT?

## Definition

Impact describes the consequences or damage an organization may experience if a risk event occurs.

In simple words:

How much damage could happen?

Impact can affect different business areas.

### A. Financial Impact

Examples:

- Revenue loss.
- Recovery expenses.
- Compensation costs.
- Regulatory penalties where applicable.

### B. Operational Impact

Examples:

- Website downtime.
- Payment processing interruption.
- Warehouse disruption.
- Employee productivity loss.

### C. Reputational Impact

Examples:

- Customer trust decreases.
- Negative public attention.
- Loss of business relationships.

### D. Legal and Compliance Impact

Examples:

- Data protection obligations may be affected.
- Contractual requirements may be violated.
- Regulatory investigations may occur.

### E. Information Security Impact

Examples:

- Confidentiality loss.
- Integrity loss.
- Availability loss.

---

# 7. IMPACT SCALE – 1 TO 5

For SecureShop, we will use the following illustrative impact scale.

### Level 1 – Insignificant

Very limited impact.

Example:

A minor issue affecting a non-critical internal document.

### Level 2 – Minor

Small disruption that can be resolved quickly.

Example:

A short interruption to a non-critical internal application.

### Level 3 – Moderate

Noticeable operational or business impact.

Example:

A department experiences temporary disruption.

### Level 4 – Major

Significant financial, operational or reputational impact.

Example:

Customer support operations become unavailable for an extended period.

### Level 5 – Severe

Serious impact on critical business services or sensitive information.

Example:

A major compromise of the customer database or prolonged unavailability of the online shopping platform.

### Impact Table

| Score | Level | Meaning |
|---|---|---|
| 1 | Insignificant | Very limited impact |
| 2 | Minor | Small impact |
| 3 | Moderate | Noticeable impact |
| 4 | Major | Significant impact |
| 5 | Severe | Serious business impact |

**Important:** An organization should define measurable impact criteria. For example, it may define financial thresholds, downtime limits, customer impact and regulatory consequences for each level.

---

# 8. HOW TO CALCULATE RISK SCORE

Now we come to the practical calculation.

For this exercise, we will use:

## Risk Score = Likelihood × Impact

Where:

- Likelihood = Possibility of occurrence.
- Impact = Severity of consequences.

### Example 1

Asset: Customer Database.

Threat: Cybercriminal.

Vulnerability: Weak access controls.

Likelihood = 4

Impact = 5

Calculation:

4 × 5 = 20

Risk Score = 20.

### Example 2

Asset: Internal Office Printer.

Threat: Equipment failure.

Vulnerability: Lack of maintenance.

Likelihood = 2

Impact = 2

Calculation:

2 × 2 = 4

Risk Score = 4.

### Example 3

Asset: Payment Application.

Threat: Service disruption.

Vulnerability: Dependency on a single external provider without an adequate alternative.

Likelihood = 3

Impact = 5

Calculation:

3 × 5 = 15

Risk Score = 15.

### Important

A numerical score is a decision-support tool. It does not automatically tell the organization everything about a risk.

A GRC Analyst must also consider:

- Business context.
- Existing controls.
- Risk appetite.
- Legal obligations.
- Dependencies.
- Management priorities.

---

# 9. WHAT IS A RISK MATRIX?

## Definition

A Risk Matrix is a visual tool used to evaluate and prioritize risks based on likelihood and impact.

For this exercise, we will use a 5 × 5 risk matrix.

### SECURESHOP RISK MATRIX

| Likelihood / Impact | 1 | 2 | 3 | 4 | 5 |
|---|---:|---:|---:|---:|---:|
| 5 – Almost Certain | 5 | 10 | 15 | 20 | 25 |
| 4 – Likely | 4 | 8 | 12 | 16 | 20 |
| 3 – Possible | 3 | 6 | 9 | 12 | 15 |
| 2 – Unlikely | 2 | 4 | 6 | 8 | 10 |
| 1 – Rare | 1 | 2 | 3 | 4 | 5 |

### Risk Classification

For this practical exercise, use these categories:

| Risk Score | Risk Level |
|---|---|
| 1–4 | Low |
| 5–9 | Medium |
| 10–16 | High |
| 17–25 | Critical |

These are example thresholds, not universal ISO requirements.

Each organization must establish its own risk evaluation and acceptance criteria.

### Example

Likelihood = 4

Impact = 5

Score = 20

Risk Level = Critical.

Management should review the risk and determine appropriate treatment.

---

# 10. WHAT IS INHERENT RISK?

## Definition

Inherent Risk is the level of risk before considering the effect of existing controls.

In simple words:

What is the risk if we do not consider the protection measures currently in place?

### Example

SecureShop's customer database contains sensitive personal information.

Threat: Unauthorized access.

Vulnerability: Excessive access permissions.

Likelihood = 4

Impact = 5

Inherent Risk Score = 20.

The inherent risk represents the exposure before accounting for existing controls.

### Important

Inherent risk is not necessarily a situation where absolutely no security controls exist anywhere.

It is the assessed risk before considering the effect of relevant controls.

---

# 11. WHAT ARE EXISTING CONTROLS?

## Definition

Controls are measures used to modify or manage risks.

Controls may be:

- Technical.
- Administrative.
- Physical.
- Organizational.

### Examples

| Risk Area | Existing Control |
|---|---|
| Unauthorized Access | Access Control |
| Account Compromise | MFA |
| Data Loss | Backup |
| Malware | Endpoint Protection |
| Physical Theft | CCTV and Access Cards |
| Employee Misuse | Security Awareness Training |
| Network Exposure | Firewall |

### Example

Asset: Customer Database.

Existing controls:

- Role-Based Access Control.
- MFA for privileged accounts.
- Database audit logging.
- Regular access reviews.

However, access reviews are not always completed on time.

The GRC Analyst must assess whether the controls are properly designed and operating effectively.

**Important:** A control being documented does not prove that it works.

---

# 12. WHAT IS RESIDUAL RISK?

## Definition

Residual Risk is the risk remaining after considering the effect of existing controls.

In simple words:

What risk still remains after protection measures are considered?

### Example

Asset: Customer Database.

Inherent Risk Score = 20.

Existing controls:

- MFA.
- Access Control.
- Database Monitoring.
- Regular Access Reviews.

After evaluating the controls, the organization determines:

Residual Likelihood = 2.

Residual Impact = 5.

Residual Risk Score:

2 × 5 = 10.

Residual Risk Level = High.

### Important Difference

| Inherent Risk | Residual Risk |
|---|---|
| Before considering existing controls | After considering existing controls |
| Shows initial exposure | Shows remaining exposure |
| Helps understand original risk | Helps understand current risk |

**Important:** Residual risk is not always lower than inherent risk in every assessment. Weak or ineffective controls may not reduce the risk. Impact may also remain unchanged even when controls reduce likelihood.

---

# 13. CONTROL EFFECTIVENESS

## Definition

Control Effectiveness describes how well a security control is designed and operating to achieve its intended purpose.

### Example

Control: Employee Access Review.

Expected activity:

Managers review employee access periodically and remove unnecessary permissions.

However:

The organization has not completed access reviews for several months.

Conclusion:

The control may be poorly operating or ineffective.

### Two Important Questions

**1. Design Effectiveness**

Is the control designed appropriately to address the risk?

**2. Operating Effectiveness**

Is the control actually operating as intended?

### Example

Control: Backup Process.

Design Effectiveness:

A documented backup policy exists.

Operating Effectiveness:

Backups are performed, monitored and successfully restored during testing.

A documented policy alone does not demonstrate operating effectiveness.

---

# 14. PRACTICAL CASE STUDY – SECURESHOP

SecureShop has identified several threats and vulnerabilities.

The GRC team now needs to perform an initial risk assessment.

### SAMPLE RISK ASSESSMENT SHEET

| Risk ID | Asset | Threat | Vulnerability | Likelihood | Impact | Score | Level |
|---|---|---|---|---:|---:|---:|---|
| R-001 | Customer Database | Cybercriminal | Excessive access | 4 | 5 | 20 | Critical |
| R-002 | Employee Database | Insider Misuse | Weak access review | 3 | 4 | 12 | High |
| R-003 | Web Application | External Attacker | Unpatched software | 4 | 4 | 16 | High |
| R-004 | Cloud Storage | Unauthorized Access | Public configuration | 3 | 5 | 15 | High |
| R-005 | Company Laptop | Theft | Missing encryption | 3 | 4 | 12 | High |
| R-006 | Payment Application | Service Disruption | Provider dependency | 3 | 5 | 15 | High |
| R-007 | Backup Storage | Ransomware | Insufficient backup isolation | 3 | 5 | 15 | High |
| R-008 | Email System | Phishing | Weak awareness | 4 | 4 | 16 | High |
| R-009 | Server Room | Unauthorized Entry | Weak physical access | 2 | 4 | 8 | Medium |
| R-010 | HR Payroll System | Human Error | Weak change verification | 3 | 3 | 9 | Medium |

**Note:** These are fictional examples. The scores are illustrative assessment judgments, not measured results from a real company.

---

# 15. HOW TO JUSTIFY LIKELIHOOD AND IMPACT

A professional GRC Analyst should never write only:

Likelihood = 4.

Impact = 5.

The assessment should include a justification.

### Example

Risk: Unauthorized access to customer information.

Likelihood: 4 – Likely.

Justification:

The database has excessive user permissions, and access reviews are not consistently completed.

Impact: 5 – Severe.

Justification:

The database contains customer personal information. Unauthorized disclosure could cause serious privacy, legal, financial and reputational consequences.

Risk Score:

4 × 5 = 20.

Risk Level:

Critical.

### Why Is Justification Important?

It helps:

- Management understand the assessment.
- Auditors review the decision.
- Risk owners challenge incorrect ratings.
- The organization maintain consistency.
- Future assessments compare changes.

---

# 16. WHAT IS RISK APPETITE?

## Definition

Risk Appetite is the amount and type of risk an organization is willing to accept while pursuing its objectives.

### Example

SecureShop decides that risks involving serious exposure of customer information should not be accepted without appropriate management review.

This is part of its risk appetite and acceptance approach.

### Risk Appetite vs Risk Tolerance

**Risk Appetite:**

The overall amount and type of risk the organization is willing to accept.

**Risk Tolerance:**

The acceptable variation or boundary around a particular risk or objective.

### Example

Risk Appetite:

The organization has a low appetite for customer data exposure.

Risk Tolerance:

A defined service may have a maximum acceptable downtime of two hours.

These concepts help management establish risk criteria.

---

# 17. RISK ACCEPTANCE CRITERIA

An organization should establish criteria for deciding which risks are acceptable and which require treatment.

For this practical exercise, SecureShop uses:

| Risk Score | Risk Level | Example Decision |
|---|---|---|
| 1–4 | Low | May be accepted with documented approval |
| 5–9 | Medium | Monitor and consider additional treatment |
| 10–16 | High | Treatment plan and management review |
| 17–25 | Critical | Urgent management attention and treatment |

**Important:** These are fictional SecureShop criteria for learning purposes. Real acceptance decisions must also consider legal obligations, contractual requirements, business objectives and approved authority.

A risk score alone does not give an employee permission to accept a risk.

---

# 18. RISK ASSESSMENT WORKFLOW

A practical GRC risk assessment can follow this sequence:

**STEP 1 – Identify Asset**

Example: Customer Database.

↓

**STEP 2 – Identify Threat**

Example: Cybercriminal.

↓

**STEP 3 – Identify Vulnerability**

Example: Excessive access permissions.

↓

**STEP 4 – Identify Potential Risk Event**

Example: Unauthorized access to customer information.

↓

**STEP 5 – Identify Business Impact**

Example: Privacy consequences and reputational damage.

↓

**STEP 6 – Assign Likelihood**

Example: 4.

↓

**STEP 7 – Assign Impact**

Example: 5.

↓

**STEP 8 – Calculate Inherent Risk**

4 × 5 = 20.

↓

**STEP 9 – Evaluate Existing Controls**

Example: MFA and access reviews.

↓

**STEP 10 – Assess Residual Risk**

Consider the actual effectiveness of existing controls.

↓

**STEP 11 – Evaluate Against Risk Criteria**

Determine whether the risk is acceptable.

↓

**STEP 12 – Document Assessment**

Record the decision, justification and responsible owner.

---

# 19. PRACTICAL EXERCISE – CALCULATE THE RISK

You are a Junior GRC Analyst at SecureShop.

Calculate the risk score for each scenario using:

Risk Score = Likelihood × Impact.

Use the risk classification defined in this lesson.

### Scenario 1

Asset: Customer Database.

Threat: Cybercriminal.

Vulnerability: Weak access control.

Likelihood = 4.

Impact = 5.

Calculate the score and risk level.

### Scenario 2

Asset: Employee Laptop.

Threat: Physical Theft.

Vulnerability: Missing device encryption.

Likelihood = 3.

Impact = 4.

Calculate the score and risk level.

### Scenario 3

Asset: Internal Printer.

Threat: Equipment Failure.

Vulnerability: Lack of maintenance.

Likelihood = 2.

Impact = 2.

Calculate the score and risk level.

### Scenario 4

Asset: Payment Application.

Threat: Third-Party Service Disruption.

Vulnerability: No suitable alternative payment arrangement.

Likelihood = 3.

Impact = 5.

Calculate the score and risk level.

### Scenario 5

Asset: Backup Storage.

Threat: Ransomware.

Vulnerability: Insufficient backup isolation.

Likelihood = 4.

Impact = 5.

Calculate the score and risk level.

---

# 20. PRACTICAL ASSIGNMENT – CREATE A RISK ASSESSMENT SHEET

Create a file named:

`Risk-Assessment-Sheet.xlsx`

### Required Columns

| Column | Field |
|---|---|
| A | Risk ID |
| B | Asset ID |
| C | Asset Name |
| D | Business Function |
| E | Threat |
| F | Vulnerability |
| G | Risk Event |
| H | Business Impact |
| I | Existing Controls |
| J | Likelihood |
| K | Impact |
| L | Inherent Risk Score |
| M | Inherent Risk Level |
| N | Likelihood Justification |
| O | Impact Justification |
| P | Risk Owner |
| Q | Assessment Date |
| R | Review Date |

### Excel Formula

For Inherent Risk Score:

`=J2*K2`

For Risk Level:

`=IF(L2<=4,"Low",IF(L2<=9,"Medium",IF(L2<=16,"High","Critical")))`

These formulas use the SecureShop scoring criteria from this lesson.

### Assignment Requirements

1. Assess at least 15 risks.
2. Use assets from Day 4.
3. Use threats and vulnerabilities from Day 5.
4. Assign likelihood ratings.
5. Assign impact ratings.
6. Calculate risk scores.
7. Determine risk levels.
8. Write likelihood justifications.
9. Write impact justifications.
10. Assign appropriate risk owners.

Do not invent existing controls. Record only controls that are actually identified and supported by evidence in a real assessment.

---

# 21. DAY 06 – KNOWLEDGE CHECK

## Section A – Definitions

1. What is information security risk assessment?
2. What is likelihood?
3. What is impact?
4. What is a risk matrix?
5. What is inherent risk?
6. What is residual risk?
7. What is control effectiveness?
8. What is risk appetite?
9. What is risk tolerance?
10. What are risk acceptance criteria?

## Section B – Differences

11. Differentiate between risk identification and risk analysis.
12. Differentiate between inherent and residual risk.
13. Differentiate between design and operating effectiveness.
14. Differentiate between risk appetite and risk tolerance.
15. Differentiate between likelihood and impact.

## Section C – Practical Questions

16. Why is risk scoring important?
17. Why should likelihood and impact be justified?
18. Why can two assets have different impact ratings?
19. Can existing controls fail to reduce risk?
20. Why should management approve significant risk acceptance decisions?

---

# 22. PROFESSIONAL REFERENCE – ISO/IEC 27001:2022

## Clause 6.1.2 – Information Security Risk Assessment

Organizations must establish and apply an information security risk assessment process.

The process includes:

- Establishing risk criteria.
- Identifying information security risks.
- Analyzing risks.
- Evaluating risks.

## Clause 6.1.3 – Information Security Risk Treatment

Organizations must establish and apply an information security risk treatment process.

This includes selecting appropriate risk treatment options, determining necessary controls and preparing a Statement of Applicability.

## Clause 8.2 – Information Security Risk Assessment

Organizations must perform information security risk assessments at planned intervals and when significant changes are proposed or occur, according to their established criteria.

## Clause 8.3 – Information Security Risk Treatment

Organizations must implement the information security risk treatment plan and retain documented information about the results.

**Important:** ISO/IEC 27001 does not prescribe one universal 1–5 scoring formula or a mandatory risk matrix. Organizations define suitable risk assessment methods and criteria.

---

# 23. DAY 06 – FINAL REVISION

Remember:

- Risk Assessment = Identifying, analyzing and evaluating risks.
- Likelihood = Possibility of occurrence.
- Impact = Severity of consequences.
- Risk Score = Likelihood × Impact in our exercise.
- Risk Matrix = Tool for evaluating and prioritizing risks.
- Inherent Risk = Risk before considering existing controls.
- Residual Risk = Risk remaining after considering existing controls.
- Control Effectiveness = How well a control is designed and operating.
- Risk Appetite = Amount and type of risk an organization is willing to accept.
- Risk Tolerance = Acceptable variation or boundary around a particular risk or objective.

### MOST IMPORTANT FORMULA

**Risk Score = Likelihood × Impact**

Example:

Likelihood = 4

Impact = 5

Risk Score = 20.

Risk Level = Critical under the SecureShop criteria.

---

# DAY 06 COMPLETION CHECKLIST

- [ ] Understand information security risk assessment.
- [ ] Understand risk identification.
- [ ] Understand likelihood.
- [ ] Understand impact.
- [ ] Understand risk scoring.
- [ ] Understand the 5 × 5 risk matrix.
- [ ] Understand inherent risk.
- [ ] Understand residual risk.
- [ ] Understand control effectiveness.
- [ ] Understand risk appetite.
- [ ] Complete five risk calculation scenarios.
- [ ] Create the Risk Assessment Sheet.

**DAY 06 STATUS:** Information Security Risk Assessment.

**PRACTICAL DELIVERABLE:** Risk Assessment Sheet.

**NEXT SESSION: DAY 07 – ENTERPRISE RISK REGISTER, INHERENT RISK, RESIDUAL RISK AND RISK OWNERSHIP.**
