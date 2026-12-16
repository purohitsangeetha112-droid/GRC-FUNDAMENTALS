# DAY 14 – COMPLIANCE MANAGEMENT & REGULATORY REQUIREMENTS

**Domain:** Governance, Risk Management & Compliance  
**Standard:** ISO/IEC 27001:2022  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** GRC Analyst

**Today's Goal:** Understand compliance management, identify regulatory obligations, create a Compliance Register and perform a compliance assessment.

---

# 1. WHAT IS COMPLIANCE?

Compliance means following applicable laws, regulations, contractual obligations, industry requirements and internal organizational policies.

In simple words:

An organization must follow the rules that apply to its business.

### Example – SecureShop

SecureShop operates an e-commerce platform.

It collects:

- Customer names.
- Phone numbers.
- Delivery addresses.
- Order information.
- Employee information.

It also works with:

- Payment service providers.
- Cloud service providers.
- Delivery partners.
- Software vendors.

SecureShop must understand which legal, regulatory and contractual requirements apply to these activities.

If it fails to meet applicable requirements, it may face legal consequences, contractual disputes, financial loss and reputational damage.

**GRC Analyst's responsibility:** Identify applicable requirements, understand what the organization must do, monitor compliance and maintain supporting evidence.

---

# 2. TYPES OF COMPLIANCE REQUIREMENTS

A GRC analyst must understand different sources of requirements.

## 2.1 Legal Requirements

Legal requirements come from laws enacted by the relevant government or legislature.

Example:

Applicable data protection and cybersecurity laws.

For an organization operating in India, relevant legislation may include the Digital Personal Data Protection Act, 2023, subject to its applicable commencement provisions and rules.

## 2.2 Regulatory Requirements

Regulatory requirements are obligations established by a competent regulatory authority.

Example:

A financial institution may have cybersecurity and information security obligations imposed by its regulator.

The organization must identify the regulatory requirements that apply to its activities.

## 2.3 Contractual Requirements

Contractual requirements come from agreements with customers, vendors, suppliers and business partners.

Example:

SecureShop signs an agreement with a cloud provider.

The agreement requires:

- Appropriate protection of customer information.
- Defined incident notification arrangements.
- Availability commitments.
- Data handling responsibilities.

These requirements must be tracked.

## 2.4 Industry Standards

Industry standards provide recognized requirements or practices for particular sectors or business activities.

Examples:

- ISO/IEC 27001 – Information Security Management Systems.
- ISO/IEC 27701 – Privacy Information Management Systems.
- PCI DSS – Payment Card Industry Data Security Standard.

**Important:** A standard does not automatically become a law. It may become contractually or otherwise applicable depending on the organization's circumstances.

## 2.5 Internal Requirements

Organizations also create their own mandatory requirements.

Examples:

- Information Security Policy.
- Access Control Policy.
- Password Standard.
- Data Retention Policy.
- Incident Response Procedure.

Employees and relevant departments must follow applicable internal requirements.

---

# 3. WHAT IS REGULATORY COMPLIANCE MANAGEMENT?

Regulatory compliance management is the process of identifying, understanding, implementing, monitoring and reviewing requirements that apply to an organization.

It is not enough to collect a list of laws.

The organization must understand:

1. Which requirement applies?
2. Why does it apply?
3. What must the organization do?
4. Which department is responsible?
5. What evidence demonstrates compliance?
6. What happens if the requirement is not met?

### Example

Requirement:

Protect personal information.

Organizational action:

Establish appropriate access restrictions and data protection procedures.

Responsible department:

IT and Privacy/GRC teams.

Evidence:

- Access control records.
- Privacy procedures.
- Data inventory.
- Security assessment reports.

---

# 4. INDIA – IMPORTANT COMPLIANCE FRAMEWORKS

The following examples help you understand compliance research for an organization operating in India.

Do not assume that every law or framework applies to every organization.

Applicability depends on the organization's activities, sector, data, contracts and legal circumstances.

## 4.1 Digital Personal Data Protection Act, 2023

The DPDP Act establishes India's framework for processing digital personal data.

A GRC analyst should investigate relevant obligations concerning:

- Processing of digital personal data.
- Responsibilities of Data Fiduciaries.
- Consent and permitted grounds for processing.
- Security safeguards.
- Personal data breach obligations.
- Data Principal rights.
- Retention and deletion requirements.

Official source:

Ministry of Electronics and Information Technology – Digital Personal Data Protection Act.

https://www.meity.gov.in/

**Practical example:**

SecureShop collects customer names, phone numbers and delivery addresses.

The organization must assess which DPDP requirements apply to its personal data processing activities.

Do not assume that a privacy policy alone proves compliance.

## 4.2 Information Technology Act, 2000

The Information Technology Act, 2000 is an important Indian law addressing electronic records, electronic transactions and specified cyber-related matters.

A GRC analyst should identify provisions relevant to the organization's activities and legal obligations.

Official source:

https://www.indiacode.nic.in/

## 4.3 CERT-In Directions

CERT-In issued directions under the Information Technology Act concerning specified cybersecurity practices, incident reporting and related requirements.

A GRC analyst should examine whether the organization's systems and activities fall within the applicable requirements.

Topics to investigate include:

- Specified cyber incident reporting.
- Time-bound reporting obligations.
- Log maintenance.
- Designated points of contact.
- Relevant record retention requirements.

Official source:

https://www.cert-in.org.in/

## 4.4 PCI DSS

PCI DSS is a payment card industry security standard.

It applies to organizations that store, process or transmit payment card data, and other entities whose environments can affect the security of the cardholder data environment, according to the applicable scope rules.

SecureShop uses an external payment gateway.

A GRC analyst must investigate:

- Whether SecureShop stores, processes or transmits cardholder data.
- Whether its systems can affect the payment environment.
- What responsibilities are assigned by the payment provider.
- What contractual or compliance obligations apply.

Official source:

https://www.pcisecuritystandards.org/

**Important:** Using an external payment gateway does not automatically remove every PCI DSS responsibility.

## 4.5 ISO/IEC 27001:2022

ISO/IEC 27001 specifies requirements for establishing, implementing, maintaining and continually improving an ISMS.

A certified organization must demonstrate conformity with applicable requirements.

Official source:

https://www.iso.org/standard/27001

---

# 5. WHAT IS A COMPLIANCE REGISTER?

A Compliance Register is a document used to record and manage an organization's applicable compliance requirements.

It helps the GRC team monitor whether the organization is meeting its obligations.

### Example

SecureShop must identify applicable requirements related to customer personal information.

The GRC analyst records:

- Requirement source.
- Requirement name.
- Applicability.
- Relevant obligation.
- Responsible department.
- Required evidence.
- Assessment result.
- Identified gaps.
- Corrective action.
- Review date.

This document becomes an important audit resource.

---

# 6. PRACTICAL SESSION – CREATE A COMPLIANCE REGISTER

Create this GitHub file:

`SecureShop-Compliance-Register.md`

Use the following structure.

| Requirement ID | Source | Requirement Area | Applicability | Responsible Team | Evidence |
|---|---|---|---|---|---|
| CR-001 | DPDP Act, 2023 | Personal data protection | To be assessed | GRC / Legal | Data inventory |
| CR-002 | IT Act, 2000 | Applicable cyber and electronic information obligations | To be assessed | Legal / IT | Compliance assessment |
| CR-003 | CERT-In Directions | Applicable incident reporting and logging obligations | To be assessed | Security Team | Incident records |
| CR-004 | PCI DSS | Payment card security obligations | To be assessed | IT / Payment Team | Scope assessment |
| CR-005 | ISO 27001:2022 | ISMS requirements | Applicable if adopted as the ISMS framework | GRC Team | ISMS documentation |
| CR-006 | Cloud Service Agreement | Supplier security obligations | To be assessed | Vendor Management | Signed contract |
| CR-007 | Customer Agreement | Customer security commitments | To be assessed | Legal / Business | Customer contract |

**Important:** The applicability entries above are deliberately marked "To be assessed". They are not legal conclusions.

Before marking a requirement applicable or not applicable, examine the relevant law, regulations, contracts and organizational activities.

---

# 7. PRACTICAL SESSION – REQUIREMENT-TO-CONTROL MAPPING

A compliance requirement may need several internal controls.

### Scenario: Personal Data Protection

Requirement area:

Protect customer personal information.

Possible organizational controls:

- Access restrictions.
- Data classification.
- Data retention and deletion.
- Security incident management.
- Supplier security.
- Appropriate technical safeguards.

Potential ISO 27001 Annex A mappings:

- A.5.12 – Classification of information.
- A.5.15 – Access control.
- A.5.19 – Information security in supplier relationships.
- A.5.31 – Legal, statutory, regulatory and contractual requirements.
- A.5.34 – Privacy and protection of PII.
- A.8.10 – Information deletion.
- A.8.12 – Data leakage prevention.

These are possible mappings, not a claim that every listed control independently satisfies every legal obligation.

### Create This File

`Compliance-to-ISO-Control-Mapping.md`

| Requirement ID | Compliance Requirement | ISO Control | Organizational Action |
|---|---|---|---|
| CR-001 | Protect personal information | A.5.34 | Maintain appropriate privacy protections |
| CR-001 | Restrict unauthorized access | A.5.15 | Implement access controls |
| CR-001 | Manage retention and deletion | A.8.10 | Establish deletion processes |
| CR-002 | Manage applicable cyber obligations | A.5.31 | Maintain legal requirement register |
| CR-003 | Maintain applicable incident records | A.5.28 | Establish evidence collection processes |
| CR-004 | Assess payment security obligations | A.5.31 | Maintain compliance obligations |
| CR-006 | Manage supplier security | A.5.19 | Conduct supplier risk assessments |

---

# 8. PRACTICAL SESSION – COMPLIANCE ASSESSMENT

Now imagine you are a GRC analyst conducting a compliance review.

You have identified a requirement that applies to SecureShop.

Your next responsibility is to assess whether the organization meets it.

### Example

Requirement:

Maintain an appropriate process for handling personal data breaches under applicable requirements.

Assessment questions:

1. Is there a documented incident response procedure?
2. Does it cover personal data breaches?
3. Are responsibilities assigned?
4. Are escalation arrangements defined?
5. Are reporting obligations identified?
6. Are incidents recorded?
7. Is evidence maintained?

### Compliance Assessment Register

Create:

`Compliance-Assessment-Register.md`

| Assessment ID | Requirement ID | Assessment Area | Evidence | Status | Gap |
|---|---|---|---|---|---|
| CA-001 | CR-001 | Personal data inventory | Data inventory document | Partially Compliant | Missing some processing details |
| CA-002 | CR-002 | Legal obligations | Legal register | Not Assessed | Assessment pending |
| CA-003 | CR-003 | Incident reporting | Incident procedure | Partially Compliant | Reporting responsibilities need review |
| CA-004 | CR-004 | Payment environment scope | Payment architecture | Not Assessed | Scope assessment pending |

These are fictional sample findings for practice.

### Assessment Status Options

- Not Assessed.
- Compliant.
- Partially Compliant.
- Noncompliant.
- Not Applicable.

Use Not Applicable only when you have a documented justification.

---

# 9. HOW TO IDENTIFY A COMPLIANCE GAP

A compliance gap exists when an applicable requirement is not adequately met.

### Example

Requirement:

The organization must maintain specified cybersecurity incident records.

Current situation:

SecureShop has an incident response policy, but the team cannot demonstrate that required records are maintained for the applicable period.

Potential gap:

Insufficient evidence of required record retention.

### Gap Analysis Structure

| Field | Description |
|---|---|
| Gap ID | Unique identifier |
| Requirement ID | Related compliance requirement |
| Requirement | What must be satisfied |
| Current State | What the organization currently does |
| Gap Description | What is missing |
| Risk | Possible consequence |
| Recommendation | What should be improved |
| Owner | Responsible department |
| Target Date | Expected completion |
| Evidence | Proof of correction |

Create:

`Compliance-Gap-Register.md`

---

# 10. COMPLIANCE RISK VS INFORMATION SECURITY RISK

These two concepts are connected but not identical.

### Information Security Risk

The possibility that a threat exploits a vulnerability and affects information or business operations.

Example:

An attacker exploits a weak application configuration and accesses customer information.

### Compliance Risk

The possibility that an organization fails to meet an applicable legal, regulatory, contractual or internal obligation.

Example:

SecureShop fails to meet an applicable personal data breach notification requirement.

### Important Difference

One incident may create both information security risk and compliance risk.

For example:

A customer database breach could result in:

- Loss of confidentiality.
- Business disruption.
- Legal exposure.
- Regulatory consequences.
- Contractual disputes.
- Reputational damage.

---

# 11. PRACTICAL SESSION – COMPLIANCE AUDIT

Imagine you are conducting a compliance audit.

Your audit objective is to determine whether SecureShop has identified and manages applicable legal and contractual requirements.

### Step 1 – Request Documents

Request:

- Compliance Register.
- Legal Requirement Register.
- Supplier Contracts.
- Privacy Policy.
- Incident Response Procedure.
- Data Inventory.
- Compliance Assessment Records.

### Step 2 – Check Applicability

Verify whether the organization has assessed the relevant requirements against its actual business activities.

### Step 3 – Verify Implementation

Check whether the identified requirements have been translated into organizational processes and controls.

### Step 4 – Review Evidence

Inspect records, approvals, reports and system evidence.

### Step 5 – Record Findings

Document any gaps with supporting evidence.

### Example Audit Finding

**Finding ID:** AUD-014

**Area:** Compliance Management

**Observation:** The Compliance Register contains several regulatory references, but the organization has not documented the applicability assessment or assigned responsibility for reviewing some of them.

**Potential Risk:** Relevant compliance obligations may be overlooked or not implemented.

**Recommendation:**
- Perform a documented applicability assessment.
- Assign requirement owners.
- Identify supporting evidence.
- Establish review dates.
- Track identified gaps through corrective action.

**Note:** This is a fictional audit scenario, not a verified finding against a real organization.

---

# 12. COMPLIANCE MONITORING – WHAT SHOULD A GRC ANALYST TRACK?

Compliance is continuous.

A GRC analyst should monitor:

1. Changes in applicable laws and regulations.
2. Changes in supplier contracts.
3. New business services.
4. New types of personal information collected.
5. Compliance assessment results.
6. Open compliance gaps.
7. Corrective action completion.
8. Upcoming review dates.
9. Audit findings.
10. Evidence availability.

### Example Compliance Metrics

**Metric 1 – Requirement Assessment Coverage**

Formula:

(Requirements assessed ÷ Total identified requirements) × 100

Example:

40 requirements identified.

30 assessed.

(30 ÷ 40) × 100 = 75%

Assessment coverage = 75%.

**Metric 2 – Open Compliance Gaps**

Formula:

Total number of unresolved compliance gaps.

Example:

12 gaps remain open.

**Metric 3 – Overdue Corrective Actions**

Formula:

Count of corrective actions past their approved target date and not closed.

Example:

4 corrective actions are overdue.

**Important:** A high assessment coverage percentage does not automatically mean the organization is compliant. It only shows how much of the identified requirement set has been assessed.

---

# 13. COMMON COMPLIANCE MANAGEMENT MISTAKES

Avoid these mistakes:

1. Assuming every law applies to every company.
2. Copying legal requirements without understanding them.
3. Maintaining a compliance register without assigning owners.
4. Treating policies as proof of legal compliance.
5. Failing to monitor regulatory changes.
6. Ignoring contractual requirements.
7. Not maintaining evidence.
8. Marking requirements compliant without assessment.
9. Closing gaps without verification.
10. Confusing ISO certification with legal compliance.

**Remember:** ISO 27001 certification does not automatically prove compliance with every law or regulation.

---

# 14. ISO 27001 CONNECTION

| ISO Reference | Connection |
|---|---|
| Clause 4.2 | Understanding interested parties and their requirements |
| Clause 6.1.3 | Information security risk treatment and control selection |
| Clause 7.5 | Documented information |
| Clause 9.1 | Monitoring, measurement, analysis and evaluation |
| Clause 9.2 | Internal audit |
| Clause 9.3 | Management review |
| Annex A 5.31 | Legal, statutory, regulatory and contractual requirements |
| Annex A 5.32 | Intellectual property rights |
| Annex A 5.33 | Protection of records |
| Annex A 5.34 | Privacy and protection of PII |
| Annex A 5.36 | Compliance with policies, rules and standards |

---

# 15. DAY 14 – GITHUB PRACTICAL DELIVERABLES

Create these files in your GRC portfolio:

**01. Compliance Register**

`SecureShop-Compliance-Register.md`

**02. Compliance Assessment Register**

`Compliance-Assessment-Register.md`

**03. Compliance Gap Register**

`Compliance-Gap-Register.md`

**04. Compliance-to-ISO Control Mapping**

`Compliance-to-ISO-Control-Mapping.md`

**05. Compliance Audit Checklist**

`Compliance-Audit-Checklist.md`

**06. Legal and Regulatory Monitoring Procedure**

`Legal-and-Regulatory-Monitoring-Procedure.md`

Your first priority is to complete the Compliance Register and Compliance Assessment Register.

---

# 16. DAY 14 – KNOWLEDGE CHECK

Answer these questions without looking at the notes.

1. What is compliance?
2. What is regulatory compliance?
3. What is a legal requirement?
4. What is a contractual requirement?
5. What is a Compliance Register?
6. Why must applicability be assessed?
7. What is the purpose of a compliance assessment?
8. What is a compliance gap?
9. What is the difference between information security risk and compliance risk?
10. What is the purpose of the DPDP Act?
11. What is CERT-In?
12. What is PCI DSS?
13. Does using an external payment gateway automatically remove all PCI DSS responsibilities?
14. What is evidence of compliance?
15. Why must compliance requirements be monitored continuously?
16. What does ISO 27001 Annex A control 5.31 address?
17. What is the difference between compliant and partially compliant?
18. Why should compliance gaps have assigned owners?
19. Does ISO 27001 certification automatically establish compliance with every applicable law?
20. Why should a GRC analyst maintain a regulatory monitoring process?

---

# 17. DAY 14 – COMPLETION CHECKLIST

- [ ] Understand compliance management.
- [ ] Identify legal requirements.
- [ ] Understand regulatory requirements.
- [ ] Understand contractual obligations.
- [ ] Study Indian compliance framework examples.
- [ ] Create a Compliance Register.
- [ ] Create a Compliance Assessment Register.
- [ ] Create a Compliance Gap Register.
- [ ] Map requirements to ISO controls.
- [ ] Prepare a Compliance Audit Checklist.
- [ ] Complete the knowledge check.

---

# DAY 14 – COMPLETED

**Topic:** Compliance Management & Regulatory Requirements.

**Practical Skills Developed:**

- Regulatory requirement identification.
- Compliance applicability assessment.
- Compliance register management.
- Compliance gap analysis.
- Legal and contractual requirement mapping.
- Compliance audit preparation.
- Compliance monitoring.

### NEXT: DAY 15 – INTERNAL AUDIT FUNDAMENTALS

You will learn:

- What an internal audit is.
- Internal audit vs external audit.
- Audit scope and objectives.
- Audit criteria.
- Audit planning.
- Risk-based audit approach.
- Audit independence and objectivity.
- Audit programme.
- Audit plan preparation.
- How a GRC analyst conducts an internal ISO 27001 audit.

**Professional Reminder:** A compliance register tells you what requirements apply. A compliance assessment tells you whether those requirements are being met. An audit verifies the conclusion using evidence.
