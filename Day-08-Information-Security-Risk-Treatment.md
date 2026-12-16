# DAY 08 – INFORMATION SECURITY RISK TREATMENT

**Domain:** Governance, Risk Management & Compliance (GRC)  
**Topic:** Risk Treatment & Risk Acceptance  
**Organization:** SecureShop (Fictional E-commerce Company)  
**Goal:** Learn how to select risk treatment options, assign responsibilities, implement security controls and document risk acceptance.

---

# 1. What Is Risk Treatment?

Risk treatment is the process of deciding what actions an organization will take to manage an identified information security risk.

In simple words:

- Day 05: We identified threats and vulnerabilities.
- Day 06: We assessed the risks.
- Day 07: We documented the risks in a Risk Register.
- **Day 08: We decide what to do about those risks.**

### Example

SecureShop has a customer database.

A security review identifies that several employees have unnecessary access to customer information.

**Asset:** Customer Database  
**Threat:** Insider misuse  
**Vulnerability:** Excessive user permissions  
**Risk:** Unauthorized access to customer information.

Now the organization must decide how to handle this risk.

Possible actions:

- Restrict unnecessary access.
- Introduce Multi-Factor Authentication (MFA).
- Review employee permissions regularly.
- Monitor database access.

These actions are examples of risk treatment.

**Important:** Risk treatment does not mean that every risk must disappear. The objective is to bring risk within an acceptable level.

---

# 2. Why Is Risk Treatment Important?

Identifying risks is not enough.

An organization must take action to protect its:

- Customer information.
- Employee information.
- Financial records.
- Business applications.
- Networks and infrastructure.
- Physical facilities.
- Business operations.
- Third-party services.

Without risk treatment, an organization may know about its security weaknesses but fail to address them.

### Real GRC Analyst Responsibility

A GRC analyst should:

1. Review the identified risk.
2. Understand the business impact.
3. Check existing security controls.
4. Recommend appropriate treatment.
5. Identify responsible owners.
6. Set target completion dates.
7. Collect implementation evidence.
8. Review residual risk.
9. Track approval and acceptance.

---

# 3. Four Main Risk Treatment Options

There are four commonly used risk treatment options.

## 3.1 Risk Modification (Risk Mitigation)

Risk modification means introducing or improving controls to reduce the likelihood or impact of a risk.

### Example

SecureShop discovers that employees use weak passwords.

**Risk:** Unauthorized access to employee accounts.

**Treatment actions:**

- Implement Multi-Factor Authentication.
- Introduce password requirements.
- Disable inactive accounts.
- Conduct access reviews.
- Monitor suspicious login attempts.

**Objective:** Reduce the likelihood of unauthorized access.

Other examples:

| Risk | Treatment Action |
|---|---|
| Weak passwords | Introduce MFA |
| Unpatched systems | Apply security patches |
| Excessive permissions | Implement least privilege |
| Data loss | Implement backup and recovery |
| Phishing attacks | Conduct security awareness training |
| Unmonitored database | Enable database audit logging |

**GRC documentation:** Record the proposed controls, control owner, action owner, target date and evidence requirements.

## 3.2 Risk Avoidance

Risk avoidance means stopping or not starting an activity that creates unacceptable risk.

### Example

SecureShop uses an outdated application that is no longer supported by its vendor.

The application contains sensitive business information and cannot be secured adequately.

Possible action:

- Stop using the application.
- Migrate the data to a supported system.
- Remove the old application.
- Revoke unnecessary access.
- Verify that the old system is safely decommissioned.

**Objective:** Eliminate the exposure created by that activity.

Other examples:

- Stop collecting unnecessary personal information.
- Discontinue an unsafe business process.
- Remove an unsupported application.
- Avoid using an unapproved third-party service.

**Important:** Avoidance does not mean ignoring the risk. The organization must manage the transition and any remaining risks.

## 3.3 Risk Sharing or Risk Transfer

Risk sharing means arranging for another party to take responsibility for or share certain financial or operational consequences of a risk.

### Example

SecureShop depends on an external cloud service provider.

If the provider experiences a service disruption, SecureShop's online store may become unavailable.

Possible actions:

- Establish a Service Level Agreement (SLA).
- Define service availability requirements.
- Review the provider's security certifications and assurance reports.
- Include incident notification requirements in the contract.
- Evaluate business continuity arrangements.
- Consider appropriate insurance coverage.

**Objective:** Share certain responsibilities or consequences and improve the organization's ability to manage the risk.

Other examples:

- Cyber insurance.
- Contractual security obligations.
- Outsourced security monitoring.
- Third-party backup services.

**Important GRC concept:**

Outsourcing a service does not remove the organization's accountability for protecting its information and managing its business risks.

For example, SecureShop may outsource cloud hosting, but it still needs to understand and manage risks associated with customer information.

## 3.4 Risk Retention (Risk Acceptance)

Risk retention means deciding to keep a risk rather than introduce additional treatment measures.

This decision should be based on the organization's risk appetite, applicable obligations and approval authority.

### Example

SecureShop identifies a minor risk involving a non-critical internal document.

The risk has:

- Low business impact.
- Low likelihood.
- Existing security protections.
- No identified legal or contractual conflict.

The authorized risk owner may decide to accept the remaining risk.

However, the decision must be documented.

**Required documentation:**

- Risk ID.
- Risk description.
- Current risk rating.
- Reason for acceptance.
- Business justification.
- Risk owner.
- Approval date.
- Review date.
- Expiry or reassessment date, where applicable.

**Important:** Risk acceptance does not mean that the risk is ignored.

The organization must continue monitoring it and reassess it when necessary.

---

# 4. Comparison of Four Risk Treatment Options

| Treatment Option | Meaning | Example |
|---|---|---|
| Modify | Reduce risk using controls | Implement MFA |
| Avoid | Stop the risky activity | Retire an unsafe application |
| Share/Transfer | Share certain consequences or responsibilities | Cyber insurance or contractual arrangements |
| Retain | Formally accept the risk | Accept a documented low risk |

### Remember

- Modify = Reduce the risk.
- Avoid = Stop the risky activity.
- Share = Share certain consequences or responsibilities.
- Retain = Accept the risk through an authorized decision.

---

# 5. How Does a GRC Analyst Select a Treatment Option?

A GRC analyst should not randomly select a treatment option.

The decision should consider several factors.

### 1. Risk Rating

Is the risk Low, Medium, High or Critical?

Higher risks usually require more attention and stronger treatment.

### 2. Risk Appetite

How much risk is the organization willing to accept?

For example, an organization may not permit unacceptable exposure of sensitive customer information.

### 3. Legal and Regulatory Requirements

Does the risk involve personal data, contractual obligations or regulatory requirements?

An organization cannot simply accept a risk to avoid complying with an applicable legal obligation.

### 4. Financial Cost

How much will the treatment cost?

Example:

Implementing an enterprise security monitoring solution may require additional budget.

### 5. Business Impact

Could the risk interrupt business operations?

Example:

If the payment system becomes unavailable, customers may be unable to complete purchases.

### 6. Technical Feasibility

Can the organization realistically implement the proposed control?

### 7. Existing Controls

Are existing controls working effectively?

A control listed in a document is not automatically an effective control.

The analyst must verify its implementation and operation.

---

# 6. What Is a Risk Treatment Plan?

A Risk Treatment Plan is a formal document that records how an organization intends to manage identified information security risks.

It connects the Risk Register to actual corrective or risk-reduction activities.

### Example

Risk ID: R-001

Risk: Unauthorized access to customer information.

Current Risk Rating: High.

Treatment Option: Modify.

Proposed Actions:

1. Implement MFA.
2. Review user access permissions.
3. Remove unnecessary privileges.
4. Enable database activity logging.
5. Review access periodically.

Responsible Owner: IT Security Manager.

Target Date: 30 January 2027.

Evidence Required:

- MFA configuration evidence.
- Approved access review report.
- User permission report.
- Database logging configuration.
- Review sign-off.

This is how risk management becomes an actionable business process.

---

# 7. Important Fields in a Professional Risk Treatment Plan

A professional treatment plan should include the following fields.

| Field | Explanation |
|---|---|
| Risk ID | Unique risk reference |
| Risk Description | Description of the identified risk |
| Inherent Risk | Risk level before considering controls |
| Existing Controls | Controls already implemented |
| Current Residual Risk | Remaining risk after existing controls |
| Treatment Option | Modify, Avoid, Share or Retain |
| Proposed Controls | Additional controls to be implemented |
| Control Reference | Relevant ISO Annex A reference, where applicable |
| Risk Owner | Person accountable for the risk |
| Control Owner | Person responsible for operating the control |
| Action Owner | Person responsible for completing the treatment action |
| Resources Required | Budget, tools, people or time |
| Target Date | Expected completion date |
| Evidence Required | Proof that the action was completed |
| Implementation Status | Not Started, In Progress, Completed or Blocked |
| Residual Risk After Treatment | Remaining risk after treatment |
| Approval Status | Pending, Approved or Rejected |
| Review Date | Date for reassessing the risk |

**Important distinction:**

- Risk Owner: Accountable for the risk and its management.
- Control Owner: Responsible for the control's operation.
- Action Owner: Responsible for completing a particular treatment activity.

These responsibilities may belong to different people.

---

# 8. Existing Controls vs Proposed Controls

This distinction is important in real GRC work.

## Existing Controls

Controls that are already implemented.

Example:

SecureShop already uses password authentication.

## Proposed Controls

Additional controls that the organization plans to implement.

Example:

SecureShop plans to introduce MFA and quarterly access reviews.

### Practical Example

**Risk:** Unauthorized access to the customer database.

Existing controls:

- Username and password authentication.
- Basic user access permissions.

Identified weakness:

- MFA is not enabled.
- Access reviews are not performed regularly.

Proposed controls:

- Implement MFA.
- Conduct quarterly access reviews.
- Enable database audit logging.
- Remove unnecessary privileges.

**GRC lesson:** Never record a proposed control as an existing control. The organization must first implement it and collect evidence.

---

# 9. Risk Acceptance – Detailed Explanation

Risk acceptance is an important responsibility in GRC.

A risk should not be accepted simply because someone says it is acceptable.

It requires a documented and authorized decision.

### Risk Acceptance Process

**Step 1: Identify the Risk**

Example: A low-impact internal application has limited security weaknesses.

**Step 2: Assess the Risk**

Calculate likelihood and impact.

**Step 3: Check Risk Appetite**

Determine whether the risk falls within the organization's acceptable limits.

**Step 4: Review Legal and Contractual Requirements**

Check whether accepting the risk would violate an obligation.

**Step 5: Prepare Justification**

Explain why additional treatment is not currently necessary.

**Step 6: Obtain Approval**

The authorized risk owner or delegated authority reviews and approves the decision.

**Step 7: Record the Decision**

Update the Risk Register and maintain the approval evidence.

**Step 8: Set a Review Date**

Reassess the risk periodically or when significant changes occur.

### Risk Acceptance Record

| Field | Example |
|---|---|
| Risk ID | R-015 |
| Risk | Minor exposure involving a non-critical internal document |
| Risk Rating | Low |
| Treatment | Retain |
| Reason | Limited business impact and existing access restrictions |
| Risk Owner | Department Manager |
| Approval | Approved by authorized risk owner |
| Review Date | 31 March 2027 |
| Status | Accepted – Under Monitoring |

This is an illustrative record, not evidence of an actual organizational approval.

### When Should Risk Acceptance Be Reconsidered?

- A security incident occurs.
- The threat environment changes.
- The asset becomes more critical.
- New vulnerabilities are discovered.
- Business operations change.
- Legal or contractual requirements change.
- The risk exceeds the organization's appetite.
- The acceptance period expires.

---

# 10. Practical Case Study – SecureShop

SecureShop is an e-commerce company with:

- 150 employees.
- 50,000 customers.
- An online shopping application.
- A customer database.
- A warehouse management system.
- Cloud infrastructure.
- A payment gateway.
- External delivery partners.

The GRC team has identified four risks.

## Scenario 1: Excessive Database Access

**Risk ID:** R-001

**Asset:** Customer Database.

**Threat:** Insider misuse.

**Vulnerability:** Employees have more database permissions than required.

**Risk:** Unauthorized access or misuse of customer information.

**Treatment Option:** Modify.

**Proposed Actions:**

1. Apply least-privilege access.
2. Introduce MFA.
3. Review database permissions.
4. Enable audit logging.
5. Remove unnecessary accounts.

**Evidence:**

- Approved access review.
- MFA configuration.
- Database user permission report.
- Audit log configuration.

## Scenario 2: Cloud Service Disruption

**Risk ID:** R-002

**Asset:** Cloud Infrastructure.

**Threat:** Cloud provider outage.

**Vulnerability:** Heavy dependence on one hosting provider without a sufficiently tested recovery arrangement.

**Risk:** Online shopping services may become unavailable.

**Treatment Option:** Modify and Share.

**Proposed Actions:**

1. Review the cloud provider's SLA.
2. Establish recovery requirements.
3. Test backup restoration.
4. Document contingency arrangements.
5. Review provider continuity assurance.

**Evidence:**

- SLA.
- Vendor assessment.
- Backup restoration report.
- Business continuity test report.

## Scenario 3: Unsupported Legacy Application

**Risk ID:** R-003

**Asset:** Legacy Inventory Application.

**Threat:** Exploitation of known vulnerabilities.

**Vulnerability:** The application is no longer supported.

**Risk:** Unauthorized access or disruption of inventory operations.

**Treatment Option:** Avoid.

**Proposed Actions:**

1. Stop using the unsupported application.
2. Migrate required information.
3. Introduce a supported replacement.
4. Revoke old access.
5. Verify secure decommissioning.

**Evidence:**

- Migration approval.
- Decommissioning record.
- Access revocation report.
- Replacement system approval.

## Scenario 4: Minor Internal Document Exposure

**Risk ID:** R-004

**Asset:** Non-critical internal document.

**Threat:** Unauthorized internal viewing.

**Vulnerability:** Access restrictions are not sufficiently detailed.

**Risk:** Limited exposure of internal business information.

**Treatment Option:** Retain temporarily, subject to authorized approval and monitoring.

**Proposed Actions:**

1. Document the business justification.
2. Confirm that no legal or contractual obligation is being violated.
3. Obtain risk owner approval.
4. Set a review date.
5. Monitor access.

**Evidence:**

- Risk acceptance record.
- Approval.
- Access review evidence.
- Review schedule.

---

# 11. Practical Exercise – Build a Risk Treatment Plan

Create the following file in your GitHub repository:

**File Name:** `Risk-Treatment-Plan.md`

Use this structure:

| Risk ID | Risk Description | Current Risk | Treatment Option | Proposed Action | Action Owner | Target Date | Evidence |
|---|---|---|---|---|---|---|---|
| R-001 | Excessive database access | High | Modify | Implement MFA and access reviews | IT Security | 30 Jan 2027 | MFA report |
| R-002 | Cloud service disruption | Medium | Modify/Share | Review SLA and recovery plan | IT Manager | 15 Feb 2027 | SLA and test report |
| R-003 | Unsupported application | High | Avoid | Retire and replace application | IT Manager | 20 Feb 2027 | Decommissioning record |
| R-004 | Minor document exposure | Low | Retain | Document and approve acceptance | Department Manager | 25 Jan 2027 | Approval record |

These dates and ratings are illustrative.

### Add These Additional Columns to Your Own File

- Existing Controls.
- Proposed Controls.
- Control Owner.
- Resources Required.
- Implementation Status.
- Residual Risk After Treatment.
- Risk Owner Approval.
- Review Date.

**Your task:** Create treatment plans for at least 10 risks from your Day 07 Enterprise Risk Register.

Do not copy treatment actions blindly. Each action must address the actual threat or vulnerability associated with its risk.

---

# 12. How Does a GRC Analyst Verify Treatment Completion?

One of the most important GRC responsibilities is verifying that treatment actions were actually completed.

Suppose the IT team reports:

"MFA has been implemented."

Should the GRC analyst immediately mark the risk as treated?

**No.**

The analyst should request evidence.

### Verification Process

1. Request MFA implementation evidence.
2. Review the system configuration.
3. Confirm that MFA applies to the intended users.
4. Check whether exceptions exist.
5. Record the evidence location.
6. Document the verification result.
7. Reassess residual risk.

### Example

| Verification Field | Details |
|---|---|
| Risk ID | R-001 |
| Treatment Action | Implement MFA |
| Responsible Team | IT Security |
| Evidence Requested | MFA configuration report |
| Evidence Received | Configuration report |
| Verification Result | Pending review |
| Verified By | GRC Analyst |
| Verification Date | To be completed |
| Final Status | In Progress |

**Important:** An action marked "Completed" does not automatically mean the risk is closed.

The organization must verify the control, assess the remaining risk and obtain any required approval.

---

# 13. What Is a Statement of Applicability (SoA)?

The Statement of Applicability (SoA) is an important document in ISO/IEC 27001.

It records:

- The necessary information security controls.
- Whether each control is applicable.
- The justification for including controls.
- The implementation status of applicable controls.
- The justification for excluding Annex A controls.

### Example

SecureShop identifies a risk involving unauthorized access to customer information.

The organization considers relevant access control measures.

Possible Annex A references include:

- A.5.15 – Access control.
- A.5.18 – Access rights.
- A.8.2 – Privileged access rights.
- A.8.3 – Information access restriction.

The organization must determine which controls are necessary based on its risk assessment and treatment process.

**Important:** ISO/IEC 27001 does not require every organization to implement all 93 Annex A controls automatically. The organization must determine the necessary controls and justify exclusions appropriately.

We will study the SoA in detail on Day 12.

---

# 14. ISO/IEC 27001:2022 – Relevant Requirements

Risk treatment is directly connected to ISO/IEC 27001:2022.

## Clause 6.1.3 – Information Security Risk Treatment

This clause requires the organization to:

1. Select appropriate risk treatment options.
2. Determine the controls necessary to implement the selected options.
3. Compare selected controls with Annex A to verify that no necessary controls have been omitted.
4. Produce a Statement of Applicability.
5. Formulate an Information Security Risk Treatment Plan.
6. Obtain risk owner approval of the treatment plan.
7. Obtain risk owner acceptance of residual information security risks.

## Clause 8.3 – Information Security Risk Treatment

The organization must implement its information security risk treatment plan.

In simple words:

Creating a treatment plan is not enough. The organization must carry out the planned activities and maintain appropriate documented information.

## Clause 9.3 – Management Review

Management reviews the ISMS at planned intervals.

Risk-related matters, changes, performance and opportunities for improvement may be considered as part of this review.

---

# 15. Practical GRC Analyst – Audit Questions

If you are working as a GRC analyst, an auditor may ask:

**Q1. How did you decide the treatment option?**

Answer: We reviewed the risk rating, business impact, risk appetite, existing controls, legal obligations and treatment feasibility.

**Q2. Who is responsible for the risk?**

Answer: The assigned risk owner is accountable for managing the risk.

**Q3. Who implements the treatment action?**

Answer: The assigned action owner is responsible for completing the action.

**Q4. How do you confirm that a control is implemented?**

Answer: We review implementation evidence and verify that the control is operating as intended.

**Q5. Can an organization accept every risk?**

Answer: No. Risk acceptance must follow the organization's risk appetite, applicable obligations and approval process.

**Q6. Does outsourcing remove the organization's responsibility?**

Answer: No. The organization remains accountable for managing risks associated with outsourced services.

**Q7. When can a risk be marked as treated?**

Answer: After the treatment action is implemented, evidence is verified, residual risk is reassessed and required approvals are completed.

---

# 16. Day 08 Knowledge Check

Answer these questions without looking at the notes.

1. What is risk treatment?
2. Name the four main risk treatment options.
3. What is the difference between risk modification and risk avoidance?
4. What does risk sharing mean?
5. What is risk retention?
6. Why must risk acceptance be documented?
7. Who is a risk owner?
8. Who is a control owner?
9. What is the purpose of a Risk Treatment Plan?
10. Why is evidence important in GRC?
11. Does outsourcing remove an organization's accountability?
12. What is the purpose of the Statement of Applicability?
13. What does ISO 27001 Clause 6.1.3 address?
14. Why should residual risk be reassessed after treatment?
15. Can an action be marked as effective without verification?

---

# 17. Day 08 Practical Submission Checklist

Before completing today's lesson, make sure you have created:

- [ ] `Day-08-Information-Security-Risk-Treatment.md`
- [ ] `Risk-Treatment-Plan.md`
- [ ] Four documented risk treatment examples.
- [ ] At least 10 risk treatment records.
- [ ] Assigned risk owners and action owners.
- [ ] Target dates and evidence requirements.
- [ ] Residual risk assessment fields.
- [ ] Risk acceptance documentation.
- [ ] Treatment verification fields.
- [ ] Answers to the knowledge check.

---

# DAY 08 – COMPLETION

**Today's Topic:** Information Security Risk Treatment  
**Main Document:** Risk Treatment Plan  
**Practical Skill:** Selecting treatment options and tracking treatment implementation.

### What You Learned

- Risk modification.
- Risk avoidance.
- Risk sharing and transfer.
- Risk retention and acceptance.
- Risk Treatment Plan.
- Risk owner and control owner responsibilities.
- Risk acceptance approval.
- Treatment evidence and verification.
- Statement of Applicability introduction.
- ISO/IEC 27001:2022 Clauses 6.1.3 and 8.3.

### NEXT: DAY 09 – SECURITY CONTROLS

**Topic:** Preventive, Detective and Corrective Security Controls.

You will learn how to identify security controls, understand how they work, evaluate their effectiveness and create a professional Control Register.

**Remember:** A GRC analyst does not simply identify risks. A GRC analyst helps the organization make decisions, assign responsibility, implement controls and verify that risks are being managed.
