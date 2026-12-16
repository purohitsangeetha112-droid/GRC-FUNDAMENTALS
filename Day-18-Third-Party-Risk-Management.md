# DAY 18 – THIRD-PARTY RISK MANAGEMENT (TPRM)

**Domain:** Governance, Risk Management & Compliance  
**Standard:** ISO/IEC 27001:2022  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** GRC Analyst / Third-Party Risk Analyst

**Today's Goal:** Learn how organizations identify, assess, approve, monitor and manage risks associated with external vendors and service providers.

---

# 1. WHAT IS THIRD-PARTY RISK MANAGEMENT?

Third-Party Risk Management (TPRM) is the process of identifying, assessing, monitoring and managing risks associated with external organizations that provide products or services to a business.

A third party may access an organization's:

- Information.
- Systems.
- Networks.
- Customer data.
- Business applications.
- Physical facilities.
- Critical business processes.

### Simple Example – SecureShop

SecureShop operates an e-commerce business.

It uses external organizations for:

1. Cloud hosting.
2. Payment processing.
3. Email services.
4. Delivery services.
5. Customer support.
6. Website maintenance.

These external organizations are called third parties or vendors.

Suppose SecureShop uses a cloud provider to store its business information.

If the cloud provider experiences a security incident, SecureShop's business operations may also be affected.

Therefore, SecureShop must understand and manage the risks associated with that provider.

**Remember:** A vendor can introduce security risks even when the vendor does not directly belong to the organization.

---

# 2. WHAT IS A THIRD PARTY?

A third party is an external organization or service provider that has a business relationship with your organization.

### Types of Third Parties

## 2.1 Cloud Service Providers

Provide cloud infrastructure, storage, databases or computing services.

Example:

SecureShop uses an external cloud platform to host its website.

Potential risks:

- Cloud service disruption.
- Unauthorized access.
- Misconfiguration.
- Data exposure.
- Service provider security incidents.

## 2.2 Payment Service Providers

Provide payment processing services.

Example:

SecureShop uses an external payment gateway to process customer payments.

Potential risks:

- Payment service disruption.
- Payment data exposure.
- Integration vulnerabilities.
- Inadequate security controls.

## 2.3 Software Vendors

Provide software applications and business tools.

Examples:

- HR management software.
- CRM platforms.
- Accounting software.
- Email platforms.

Potential risks:

- Vulnerable software.
- Delayed security updates.
- Unauthorized data access.
- Poor vendor support.

## 2.4 Delivery and Logistics Partners

Handle transportation and delivery operations.

Potential risks:

- Customer address exposure.
- Employee misuse.
- Service disruption.
- Inadequate data protection.

## 2.5 IT Support Vendors

Provide technical support and maintenance.

Potential risks:

- Excessive privileged access.
- Unmonitored remote access.
- Weak authentication.
- Unauthorized system changes.

---

# 3. WHAT IS THIRD-PARTY RISK?

Third-party risk is the possibility that a vendor's actions, failures, weaknesses or security incidents may negatively affect your organization.

### Example

SecureShop provides a cloud vendor with access to its production infrastructure.

The vendor has weak privileged account controls.

A malicious actor compromises a vendor administrator account.

The attacker may gain unauthorized access to SecureShop's environment.

### Risk Statement

Because the cloud vendor has insufficient privileged access controls, an attacker may compromise a vendor administrator account, resulting in unauthorized access to SecureShop's cloud infrastructure and potential business disruption.

### Important

A professional GRC analyst should write a complete risk statement containing:

1. Cause or vulnerability.
2. Risk event.
3. Business impact.

---

# 4. TYPES OF THIRD-PARTY RISKS

A vendor assessment should not focus only on cybersecurity.

Organizations must consider several risk categories.

## 4.1 Information Security Risk

The vendor may expose, misuse or improperly protect organizational information.

Example:

A customer support vendor stores customer information without adequate access restrictions.

## 4.2 Privacy Risk

The vendor may process personal information without meeting applicable privacy requirements.

Example:

A service provider shares customer information with an unauthorized party.

## 4.3 Operational Risk

The vendor may fail to provide an important service.

Example:

SecureShop's payment gateway becomes unavailable.

Customers cannot complete online transactions.

## 4.4 Financial Risk

The vendor may face financial difficulties that affect service delivery.

Example:

A critical service provider cannot maintain its infrastructure because of financial problems.

## 4.5 Legal and Regulatory Risk

The vendor's activities may create contractual or regulatory exposure.

Example:

A vendor processes personal information without meeting applicable contractual security obligations.

## 4.6 Reputational Risk

A vendor incident may damage the organization's reputation.

Example:

Customer information handled by a service provider is exposed, affecting customer trust in SecureShop.

## 4.7 Concentration Risk

The organization depends heavily on one provider.

Example:

SecureShop depends on a single cloud provider for multiple critical business applications.

If that provider experiences a major disruption, several business services may be affected simultaneously.

## 4.8 Fourth-Party Risk

A fourth party is a service provider used by your direct vendor.

Example:

SecureShop hires a cloud provider.

The cloud provider uses another external company for a supporting service.

That supporting company is a fourth party from SecureShop's perspective.

**Important:** A vendor's own suppliers can also affect your organization's security and service continuity.

---

# 5. WHAT IS VENDOR INVENTORY?

A Vendor Inventory is a centralized list of all third parties that provide services to the organization.

Before assessing vendor risk, you must know which vendors exist.

Create:

`Vendor-Inventory.md`

### SECURESHOP – VENDOR INVENTORY

| Vendor ID | Vendor Name | Service | Data Access | Business Criticality |
|---|---|---|---|---|
| VEN-001 | Cloud Provider A | Cloud hosting | Customer and business data | Critical |
| VEN-002 | Payment Provider B | Payment processing | Payment-related information | Critical |
| VEN-003 | Email Provider C | Business email | Employee information | High |
| VEN-004 | Delivery Partner D | Product delivery | Customer addresses | High |
| VEN-005 | Support Vendor E | Customer support | Customer information | High |
| VEN-006 | Software Vendor F | HR application | Employee records | Medium |

These are fictional vendor names and illustrative records.

### Additional Fields

A professional vendor inventory should include:

- Vendor ID.
- Legal vendor name.
- Service description.
- Business owner.
- Vendor contact.
- Data classification.
- Data access level.
- System access.
- Contract start date.
- Contract expiry date.
- Business criticality.
- Vendor risk rating.
- Assessment status.
- Last assessment date.
- Next review date.
- Offboarding status.

---

# 6. VENDOR CLASSIFICATION

Not every vendor has the same level of risk.

A company that provides office stationery does not usually create the same information security exposure as a company hosting customer databases.

Therefore, vendors should be classified according to their importance and risk exposure.

### Example Classification

## Tier 1 – Critical Vendor

A vendor whose failure or security incident could seriously affect critical business operations.

Examples:

- Cloud infrastructure provider.
- Payment processing provider.
- Critical database hosting provider.

Typical assessment approach:

- Detailed security assessment.
- Contractual security review.
- Incident notification review.
- Business continuity review.
- Periodic reassessment.
- Senior management oversight where appropriate.

## Tier 2 – High-Risk Vendor

A vendor that has significant access to business information or important services.

Examples:

- Customer support provider.
- Delivery partner handling customer information.
- Managed IT service provider.

Typical assessment approach:

- Security questionnaire.
- Data protection review.
- Access control review.
- Contract review.
- Periodic monitoring.

## Tier 3 – Medium-Risk Vendor

A vendor with limited business or information access.

Examples:

- Non-critical business software provider.
- External training provider with limited employee data access.

Typical assessment approach:

- Basic security assessment.
- Contractual review.
- Risk-based reassessment.

## Tier 4 – Low-Risk Vendor

A vendor with minimal information access and limited business impact.

Example:

- Office stationery supplier.

Typical assessment approach:

- Basic vendor registration.
- Contract or purchase review where appropriate.
- Reassessment when circumstances change.

**Important:** These tiers are an illustrative classification model. Each organization should define its own criteria.

---

# 7. WHAT IS VENDOR DUE DILIGENCE?

Vendor due diligence is the process of examining a vendor before entering into a business relationship or allowing access to organizational information and systems.

The purpose is to understand whether the vendor can meet the organization's security and business requirements.

### What Should a GRC Analyst Check?

## 1. Company Information

- Legal company name.
- Business registration details.
- Service description.
- Business contact information.

## 2. Security Management

- Does the vendor have an information security policy?
- Does the vendor conduct risk assessments?
- Are security responsibilities defined?
- Does the vendor have an incident response process?

## 3. Access Management

- Is access restricted by role?
- Is privileged access controlled?
- Is multi-factor authentication used where appropriate?
- Are access rights periodically reviewed?

## 4. Data Protection

- What information does the vendor process?
- Where is the information stored?
- How is information protected?
- How is information deleted after service termination?

## 5. Business Continuity

- Does the vendor have a business continuity plan?
- Does the vendor test recovery procedures?
- Are service availability commitments defined?

## 6. Incident Management

- Does the vendor have an incident response procedure?
- How are incidents reported?
- Are contractual notification timelines defined?

## 7. Subcontractors

- Does the vendor use subcontractors?
- What information can subcontractors access?
- How are subcontractor risks assessed?

---

# 8. WHAT IS A VENDOR SECURITY QUESTIONNAIRE?

A Vendor Security Questionnaire is a document containing questions used to evaluate a vendor's security practices.

A GRC analyst sends the questionnaire to the vendor.

The vendor provides responses and supporting evidence.

### PRACTICAL VENDOR SECURITY QUESTIONNAIRE

**Vendor ID:** VEN-001

**Vendor Name:** Cloud Provider A

**Assessment Type:** Initial Security Assessment

| No. | Assessment Question | Vendor Response | Evidence Required |
|---|---|---|---|
| 1 | Does the organization maintain an information security policy? | To be assessed | Approved policy |
| 2 | Are user access rights restricted? | To be assessed | Access control procedure |
| 3 | Is privileged access controlled? | To be assessed | Privileged access policy |
| 4 | Is MFA implemented for administrative access? | To be assessed | Configuration evidence |
| 5 | Are security incidents documented? | To be assessed | Incident response procedure |
| 6 | Are backups performed? | To be assessed | Backup procedure |
| 7 | Are restoration tests conducted? | To be assessed | Restoration test records |
| 8 | Are security assessments conducted? | To be assessed | Assessment report |
| 9 | Are subcontractors assessed? | To be assessed | Third-party management procedure |
| 10 | Is information securely deleted after service termination? | To be assessed | Data deletion procedure |

**Important:** A vendor answering "Yes" does not prove that a control is effective. The GRC analyst should review appropriate supporting evidence.

---

# 9. WHAT IS VENDOR RISK ASSESSMENT?

Vendor Risk Assessment is the process of identifying and evaluating risks associated with a particular vendor.

It helps an organization decide whether the vendor can be approved, requires additional controls or should not be engaged.

### Vendor Assessment Workflow

```text
IDENTIFY VENDOR
       |
       v
UNDERSTAND SERVICE
       |
       v
IDENTIFY DATA AND ACCESS
       |
       v
CLASSIFY VENDOR
       |
       v
SEND SECURITY QUESTIONNAIRE
       |
       v
COLLECT SUPPORTING EVIDENCE
       |
       v
ASSESS VENDOR RISKS
       |
       v
CALCULATE RISK SCORE
       |
       v
REVIEW CONTRACTUAL CONTROLS
       |
       v
APPROVAL / MITIGATION / REJECTION
       |
       v
CONTINUOUS MONITORING
       |
       v
PERIODIC REASSESSMENT
```

---

# 10. PRACTICAL VENDOR RISK SCORING

For this training exercise, use a simple scoring model.

**Risk Score = Likelihood × Impact**

Likelihood: 1–5

Impact: 1–5

### Example Scale

Likelihood:

- 1 – Rare
- 2 – Unlikely
- 3 – Possible
- 4 – Likely
- 5 – Almost Certain

Impact:

- 1 – Insignificant
- 2 – Minor
- 3 – Moderate
- 4 – Major
- 5 – Severe

### Illustrative Risk Levels

- 1–4: Low
- 5–9: Medium
- 10–16: High
- 17–25: Critical

These thresholds are an example scoring model, not ISO-prescribed requirements.

### Example – Cloud Provider

Risk:

Unauthorized access to SecureShop's cloud environment through compromised vendor administrator credentials.

Likelihood = 4

Impact = 5

Risk Score:

4 × 5 = 20

Risk Level: Critical.

### Example – Delivery Partner

Risk:

Customer addresses may be exposed through unauthorized access to delivery records.

Likelihood = 3

Impact = 3

Risk Score:

3 × 3 = 9

Risk Level: Medium.

### Important

Do not assign a low score simply because a vendor has an ISO certificate.

Certification may provide useful assurance, but the organization must still assess the vendor's actual service, scope, controls and risks.

---

# 11. WHAT IS A VENDOR RISK REGISTER?

A Vendor Risk Register records risks identified during vendor assessments.

Create:

`Vendor-Risk-Register.md`

### SECURESHOP – VENDOR RISK REGISTER

| Risk ID | Vendor | Risk Description | Likelihood | Impact | Score | Level |
|---|---|---|---:|---:|---:|---|
| VR-001 | Cloud Provider A | Unauthorized cloud access | 4 | 5 | 20 | Critical |
| VR-002 | Payment Provider B | Payment service disruption | 3 | 5 | 15 | High |
| VR-003 | Delivery Partner D | Customer address exposure | 3 | 3 | 9 | Medium |
| VR-004 | Support Vendor E | Unauthorized customer data access | 4 | 4 | 16 | High |
| VR-005 | Email Provider C | Business email outage | 3 | 4 | 12 | High |
| VR-006 | Software Vendor F | HR information exposure | 2 | 3 | 6 | Medium |

These are fictional training scenarios.

### Additional Professional Fields

Include:

- Vendor ID.
- Risk ID.
- Service description.
- Risk cause.
- Risk event.
- Business impact.
- Existing controls.
- Control evidence.
- Inherent risk score.
- Treatment action.
- Residual risk score.
- Risk owner.
- Vendor owner.
- Review date.
- Approval status.

---

# 12. WHAT IS A VENDOR CONTRACT SECURITY REVIEW?

A contract defines the responsibilities and obligations between an organization and its vendor.

A GRC analyst should review relevant security and privacy requirements before a vendor relationship is approved.

### Important Contractual Areas

## 1. Confidentiality

The vendor must protect confidential information.

## 2. Data Protection

The contract should define applicable data protection responsibilities.

## 3. Access Restrictions

The vendor should receive only the access necessary to provide its service.

## 4. Incident Notification

The contract should define how and when security incidents must be reported.

## 5. Audit Rights

Where appropriate, the organization should have defined rights to obtain assurance about relevant vendor controls.

## 6. Subcontractor Management

The contract should address subcontractor use and relevant security obligations.

## 7. Business Continuity

Relevant service continuity and recovery responsibilities should be defined.

## 8. Data Return and Deletion

The contract should define what happens to organizational information when the relationship ends.

### Example

SecureShop terminates its contract with a customer support vendor.

The vendor must return or securely delete SecureShop information according to the agreed contractual requirements.

The organization should retain appropriate evidence of completion.

---

# 13. WHAT IS A VENDOR SLA?

SLA stands for Service Level Agreement.

An SLA defines agreed service performance expectations.

Examples:

- Service availability.
- Support response time.
- Incident response commitments.
- Recovery commitments.
- Service maintenance arrangements.

### Example

SecureShop's cloud provider contract includes an availability commitment.

The GRC analyst should understand:

- What service is covered?
- How is availability measured?
- What exclusions apply?
- What happens if the commitment is not met?
- What evidence is available?

**Important:** An SLA is not a complete security assessment. A vendor can meet an availability target while still having security weaknesses.

---

# 14. WHAT IS CONTINUOUS VENDOR MONITORING?

Vendor risk does not remain constant.

A vendor that was acceptable last year may become risky because of:

- A security incident.
- A major service change.
- New subcontractors.
- Ownership changes.
- New data processing activities.
- Expired certifications.
- Changes in business operations.
- Repeated service failures.

Therefore, organizations must monitor relevant vendors throughout the relationship.

### Example – SecureShop

Cloud Provider A was assessed six months ago.

Today, SecureShop receives information that the provider has changed its subcontractor arrangements.

The GRC analyst should:

1. Review the change.
2. Understand whether SecureShop information is affected.
3. Review contractual obligations.
4. Reassess relevant risks.
5. Request updated evidence where necessary.
6. Record the assessment.
7. Escalate significant concerns.

### Vendor Monitoring Methods

- Periodic security questionnaires.
- Review of independent assurance reports.
- Contractual compliance checks.
- Security incident monitoring.
- Service performance reviews.
- Change notifications.
- Periodic risk reassessment.

---

# 15. WHAT IS VENDOR OFFBOARDING?

Vendor offboarding is the controlled process of ending a vendor relationship.

A vendor should not retain unnecessary access after the business relationship ends.

### Example

SecureShop terminates its relationship with an IT support provider.

The GRC analyst coordinates relevant checks.

### Offboarding Checklist

- [ ] Contract termination documented.
- [ ] Vendor user accounts disabled.
- [ ] Remote access removed.
- [ ] API keys and credentials revoked or rotated where necessary.
- [ ] Physical access cards returned or disabled.
- [ ] Organizational data returned or securely deleted as agreed.
- [ ] Data deletion evidence obtained where required.
- [ ] Outstanding security incidents reviewed.
- [ ] Final vendor assessment completed where appropriate.
- [ ] Vendor inventory updated.

**Important:** Ending a contract does not automatically remove technical access. Access removal must be verified.

---

# 16. PRACTICAL CASE STUDY – PAYMENT PROVIDER ASSESSMENT

You are a GRC Analyst at SecureShop.

SecureShop wants to onboard a new payment processing provider.

The provider will process customer payment transactions.

### Your Assessment

**Vendor:** Payment Provider B

**Service:** Payment processing

**Business Criticality:** Critical

**Information Exposure:** Payment-related information and transaction data.

### Questions to Investigate

1. What information does the provider process?
2. Which systems connect to the provider?
3. What security responsibilities belong to SecureShop?
4. What security responsibilities belong to the provider?
5. Is the provider subject to relevant payment security requirements?
6. Does the contract define incident notification obligations?
7. Does the provider use subcontractors?
8. What service continuity arrangements exist?
9. What assurance evidence can the provider supply?
10. How will SecureShop monitor the provider?

### Possible Risks

| Risk | Potential Business Impact |
|---|---|
| Payment service disruption | Customers cannot complete transactions |
| Unauthorized payment system access | Transaction security may be affected |
| Vendor security incident | Customer trust and business operations may be affected |
| Inadequate incident notification | Delayed response |
| Subcontractor security weakness | Additional third-party exposure |

### Important GRC Thinking

Do not assume SecureShop stores payment card details.

First determine which payment information the provider processes and what information SecureShop itself stores or receives.

The security assessment must reflect the actual payment architecture and division of responsibilities.

---

# 17. ISO 27001 CONNECTION

| ISO Reference | Relevance |
|---|---|
| Clause 4.2 | Interested parties and their requirements |
| Clause 6.1.2 | Information security risk assessment |
| Clause 6.1.3 | Information security risk treatment |
| Clause 8.1 | Operational planning and control |
| Clause 9.1 | Monitoring and measurement |
| Annex A 5.19 | Information security in supplier relationships |
| Annex A 5.20 | Addressing information security within supplier agreements |
| Annex A 5.21 | Managing information security in the ICT supply chain |
| Annex A 5.22 | Monitoring, review and change management of supplier services |
| Annex A 5.23 | Information security for use of cloud services |

**Remember:** Supplier security is not only an IT responsibility. Procurement, legal, business owners, information security and management may all have responsibilities.

---

# 18. DAY 18 – GITHUB PRACTICAL DELIVERABLES

Create these files in your GRC repository.

**01. Vendor Inventory**

`Vendor-Inventory.md`

**02. Vendor Classification Register**

`Vendor-Classification-Register.md`

**03. Vendor Security Questionnaire**

`Vendor-Security-Questionnaire.md`

**04. Vendor Risk Assessment**

`Vendor-Risk-Assessment.md`

**05. Vendor Risk Register**

`Vendor-Risk-Register.md`

**06. Vendor Contract Security Checklist**

`Vendor-Contract-Security-Checklist.md`

**07. Vendor Monitoring Register**

`Vendor-Monitoring-Register.md`

**08. Vendor Offboarding Checklist**

`Vendor-Offboarding-Checklist.md`

### Recommended Practical Order

First complete:

1. Vendor Inventory.
2. Vendor Classification Register.
3. Vendor Security Questionnaire.
4. Vendor Risk Register.

These documents demonstrate the core stages of third-party risk management.

---

# 19. DAY 18 – KNOWLEDGE CHECK

Answer independently.

1. What is Third-Party Risk Management?
2. What is a third party?
3. What is fourth-party risk?
4. Why do organizations assess vendors?
5. What is vendor inventory?
6. What is vendor classification?
7. Differentiate critical and low-risk vendors.
8. What is vendor due diligence?
9. What is a Vendor Security Questionnaire?
10. Why is supporting evidence important?
11. What is vendor risk assessment?
12. Explain third-party information security risk.
13. What is concentration risk?
14. What is vendor risk scoring?
15. What is a contract security review?
16. What is an SLA?
17. Why is an SLA not a complete security assessment?
18. What is continuous vendor monitoring?
19. What is vendor offboarding?
20. Which ISO 27001 Annex A controls address supplier relationships?

---

# 20. DAY 18 – PRACTICAL ASSIGNMENT

### Your Role

You are a Third-Party Risk Analyst at SecureShop.

A new cloud service provider wants to host the company's customer-facing e-commerce application.

The provider may process or store customer and business information.

### Your Tasks

**Task 1 – Vendor Inventory**

Create a vendor record.

**Task 2 – Vendor Classification**

Decide the vendor's risk tier and explain your decision.

**Task 3 – Due Diligence**

Prepare at least 15 security assessment questions.

**Task 4 – Risk Identification**

Identify at least five possible vendor risks.

**Task 5 – Risk Scoring**

Calculate likelihood × impact.

**Task 6 – Contract Review**

Identify at least eight contractual security requirements.

**Task 7 – Risk Treatment**

Recommend appropriate risk treatment actions.

**Task 8 – Monitoring**

Define reassessment frequency based on risk and identify events that should trigger an earlier review.

**Task 9 – Offboarding**

Prepare a checklist for securely terminating the vendor relationship.

### Expected Professional Output

Your completed assessment should contain:

- Vendor profile.
- Business owner.
- Service description.
- Information access.
- Vendor classification.
- Questionnaire.
- Supporting evidence.
- Risk assessment.
- Risk treatment plan.
- Contract review.
- Approval decision.
- Monitoring schedule.

---

# DAY 18 – COMPLETION CHECKLIST

- [ ] Understand Third-Party Risk Management.
- [ ] Learn vendor categories.
- [ ] Understand third-party and fourth-party risks.
- [ ] Create a Vendor Inventory.
- [ ] Learn vendor classification.
- [ ] Understand due diligence.
- [ ] Prepare a Vendor Security Questionnaire.
- [ ] Perform vendor risk scoring.
- [ ] Create a Vendor Risk Register.
- [ ] Understand contract security reviews.
- [ ] Learn continuous vendor monitoring.
- [ ] Prepare a Vendor Offboarding Checklist.
- [ ] Complete the SecureShop case study.

---

# DAY 18 – COMPLETED

**Topic:** Third-Party Risk Management.

**Practical Skills Developed:**

- Vendor Identification.
- Vendor Classification.
- Third-Party Due Diligence.
- Security Questionnaire Preparation.
- Vendor Risk Assessment.
- Supplier Risk Register Management.
- Contract Security Review.
- Vendor Monitoring.
- Vendor Offboarding.

### NEXT: DAY 19 – BUSINESS CONTINUITY, BIA, RTO & RPO

You will learn:

- Business Continuity Management.
- Business Impact Analysis.
- Critical Business Functions.
- Maximum Tolerable Period of Disruption.
- Recovery Time Objective.
- Recovery Point Objective.
- Business continuity strategies.
- Disaster recovery.
- Recovery testing.
- Business Impact Analysis Register.

**Professional Reminder:** Your organization may have strong internal security controls, but an external vendor can still introduce significant risks. A GRC analyst must understand the entire supplier relationship, not just the vendor's security questionnaire.
