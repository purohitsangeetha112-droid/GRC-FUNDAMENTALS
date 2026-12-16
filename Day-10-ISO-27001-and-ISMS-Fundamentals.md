# DAY 10 – ISO/IEC 27001:2022 & ISMS FUNDAMENTALS

**Domain:** Governance, Risk Management & Compliance  
**Topic:** ISO/IEC 27001:2022 and Information Security Management System  
**Organization:** SecureShop – Fictional E-commerce Company  
**Goal:** Understand ISO 27001, ISMS, the ISO 27000 family, certification and practical GRC documentation.

---

# 1. What Is ISO?

ISO stands for the International Organization for Standardization.

It is an international organization that develops standards to help organizations improve the quality, safety, consistency and reliability of products, services and management systems.

### Why Does ISO Exist?

Imagine different companies follow completely different methods to manage information security.

One company protects customer information properly.

Another company has no access control policy.

A third company does not perform risk assessments.

This creates inconsistent practices.

ISO standards provide internationally recognized requirements or guidance for different areas of organizational management.

### Examples of ISO Standards

| Standard | Purpose |
|---|---|
| ISO 9001 | Quality Management System |
| ISO 14001 | Environmental Management System |
| ISO 22301 | Business Continuity Management System |
| ISO/IEC 27001 | Information Security Management System |
| ISO/IEC 27002 | Information Security Controls Guidance |
| ISO/IEC 27701 | Privacy Information Management System |

**Remember:** ISO develops standards. Organizations can implement them to improve their management practices.

---

# 2. What Does ISO/IEC 27001 Mean?

ISO/IEC 27001 is an international standard that specifies requirements for establishing, implementing, maintaining and continually improving an Information Security Management System (ISMS).

Let's understand the name.

- ISO: International Organization for Standardization.
- IEC: International Electrotechnical Commission.
- 27001: The standard number.
- 2022: The edition published in 2022.

### What Is the Main Purpose?

The main purpose is to help organizations manage information security risks systematically.

It focuses on protecting:

1. Confidentiality.
2. Integrity.
3. Availability.

These three principles are known as the CIA Triad.

### Example – SecureShop

SecureShop stores customer information.

It must ensure:

- Confidentiality: Only authorized people can access customer information.
- Integrity: Customer information is accurate and not improperly modified.
- Availability: Authorized users can access the information when required.

ISO 27001 provides a management framework to help SecureShop establish and maintain appropriate information security practices.

---

# 3. What Is an ISMS?

ISMS stands for Information Security Management System.

An ISMS is a structured management system used to establish, implement, maintain and continually improve information security within an organization.

In simple words:

An ISMS is the complete system of policies, procedures, responsibilities, processes, risk assessments and security controls used to manage information security.

### What Does an ISMS Contain?

An ISMS may include:

- Information security policies.
- Risk assessment methodology.
- Risk Register.
- Risk Treatment Plan.
- Statement of Applicability.
- Asset Register.
- Control Register.
- Access control procedures.
- Incident management procedures.
- Internal audit records.
- Management review records.
- Corrective action records.
- Security awareness activities.

### Example

SecureShop wants to protect its customer database.

It establishes:

1. An information security policy.
2. A customer database asset record.
3. A risk assessment.
4. Access control requirements.
5. MFA implementation.
6. Database monitoring.
7. Access review procedures.
8. Internal audits.
9. Management reviews.

Together, these activities form part of its ISMS.

**Important:** An ISMS is not just a software application or a collection of security tools. It is a management system involving people, processes and technology.

---

# 4. Why Do Organizations Implement ISO 27001?

Organizations implement ISO 27001 to manage information security systematically.

### 1. Risk Management

Helps organizations identify, assess and treat information security risks.

Example: Identifying excessive access to customer information.

### 2. Information Protection

Helps protect sensitive business and customer information.

Example: Implementing access restrictions and encryption.

### 3. Business Trust

Demonstrates that the organization has established a structured approach to information security.

Example: A customer evaluates a service provider's security practices before sharing business information.

### 4. Regulatory and Contractual Support

Helps organizations establish processes to manage applicable legal, regulatory and contractual requirements.

**Important:** ISO 27001 certification does not automatically mean an organization complies with every law or regulation.

### 5. Business Continuity

Encourages organizations to consider risks that may affect information availability and business operations.

Example: Preparing backup and recovery arrangements.

### 6. Continual Improvement

Encourages organizations to review performance, identify weaknesses and improve their ISMS.

---

# 5. Understanding the CIA Triad in ISO 27001

The CIA Triad is one of the foundations of information security.

## 5.1 Confidentiality

Confidentiality means protecting information from unauthorized access or disclosure.

### Example

Only authorized customer service employees should access customer contact information.

Possible controls:

- MFA.
- Access control.
- Encryption.
- User permissions.
- Data classification.

## 5.2 Integrity

Integrity means maintaining the accuracy and completeness of information.

### Example

A customer's delivery address should not be modified without authorization.

Possible controls:

- Database access restrictions.
- Change approval.
- Audit logging.
- File integrity monitoring.
- Validation procedures.

## 5.3 Availability

Availability means ensuring information and systems are accessible when required by authorized users.

### Example

Customers should be able to access SecureShop's online shopping platform.

Possible controls:

- Backups.
- Disaster recovery.
- Redundant infrastructure.
- Monitoring.
- Business continuity arrangements.

### CIA Practical Exercise

Consider the following situations.

| Situation | CIA Principle Affected |
|---|---|
| Customer information is leaked | Confidentiality |
| Order details are modified without authorization | Integrity |
| Online store becomes unavailable | Availability |
| Employee records are disclosed | Confidentiality |
| Inventory quantities are incorrectly changed | Integrity |
| Payment application stops working | Availability |

**GRC Analyst Task:** Identify which CIA principle is affected when documenting information security risks.

---

# 6. ISO/IEC 27000 Family

ISO 27001 is not the only standard related to information security.

There is an entire family of standards that supports information security management.

### Important Standards

## ISO/IEC 27000 – Overview and Vocabulary

Provides an overview of the ISMS family and terminology.

Example:

Understanding terms such as:

- Information security.
- Risk.
- Asset.
- Threat.
- Vulnerability.
- Control.
- ISMS.

## ISO/IEC 27001 – ISMS Requirements

Specifies the requirements for establishing and maintaining an ISMS.

Example:

An organization must establish an information security risk assessment and treatment process.

This is the main standard used for ISMS certification.

## ISO/IEC 27002 – Information Security Controls Guidance

Provides guidance on information security controls.

Example:

Understanding how access control, logging, encryption and other controls can be implemented.

**Important difference:**

ISO 27001 specifies requirements.

ISO 27002 provides guidance for implementing security controls.

## ISO/IEC 27005 – Information Security Risk Management

Provides guidance on managing information security risks.

Example:

Understanding risk identification, analysis, evaluation and treatment.

## ISO/IEC 27017 – Cloud Security

Provides cloud-specific information security control guidance.

Example:

Managing security responsibilities when using cloud services.

## ISO/IEC 27018 – Protection of Personally Identifiable Information in Public Clouds

Provides guidance on protecting personally identifiable information in public cloud environments acting as PII processors.

## ISO/IEC 27701 – Privacy Information Management

Provides requirements and guidance for establishing and improving a Privacy Information Management System.

### Quick Revision

| Standard | Main Purpose |
|---|---|
| ISO 27000 | Overview and vocabulary |
| ISO 27001 | ISMS requirements |
| ISO 27002 | Security controls guidance |
| ISO 27005 | Information security risk management |
| ISO 27017 | Cloud security guidance |
| ISO 27018 | PII protection in public clouds |
| ISO 27701 | Privacy information management |

---

# 7. ISO 27001 Structure – Clauses 4 to 10

ISO/IEC 27001:2022 contains ten main clauses.

Clauses 1–3 provide introductory information and references.

Clauses 4–10 contain the core management system requirements.

You must understand all seven main requirement clauses.

## Clause 4 – Context of the Organization

The organization must understand its internal and external context.

It must identify:

- Internal issues.
- External issues.
- Interested parties.
- Relevant requirements.
- ISMS scope.

### Example

SecureShop identifies:

Internal issues:
- Limited security staff.
- Multiple business applications.
- Employee access management challenges.

External issues:
- Cybersecurity threats.
- Supplier security risks.
- Legal and regulatory requirements.

Interested parties:
- Customers.
- Employees.
- Suppliers.
- Management.
- Regulators.

**GRC Document:** Organizational Context Register.

## Clause 5 – Leadership

Top management must demonstrate leadership and commitment to the ISMS.

It includes:

- Leadership and commitment.
- Information security policy.
- Organizational roles, responsibilities and authorities.

### Example

SecureShop's management:

- Approves the information security policy.
- Assigns security responsibilities.
- Provides resources.
- Supports risk management.
- Reviews ISMS performance.

**GRC Documents:**

- Information Security Policy.
- RACI Matrix.
- Management Approval Record.

## Clause 6 – Planning

The organization must plan how to address risks and opportunities.

It includes:

- Actions to address risks and opportunities.
- Information security objectives.
- Planning changes.

### Example

SecureShop identifies unauthorized access as a major risk.

It plans:

- MFA implementation.
- Quarterly access reviews.
- Database monitoring.

**GRC Documents:**

- Risk Register.
- Risk Treatment Plan.
- Information Security Objectives Register.

## Clause 7 – Support

The organization must provide resources and support needed for the ISMS.

It includes:

- Resources.
- Competence.
- Awareness.
- Communication.
- Documented information.

### Example

SecureShop trains employees to recognize phishing attacks.

It also maintains documented procedures and provides resources for security operations.

**GRC Documents:**

- Training Register.
- Competency Records.
- Document Register.
- Communication Records.

## Clause 8 – Operation

The organization must plan, implement and control the processes needed to meet ISMS requirements.

It includes:

- Operational planning and control.
- Information security risk assessment.
- Information security risk treatment.

### Example

SecureShop:

- Performs risk assessments.
- Implements security controls.
- Tracks treatment activities.
- Maintains evidence.

**GRC Documents:**

- Risk Assessment Records.
- Risk Treatment Plan.
- Control Implementation Evidence.

## Clause 9 – Performance Evaluation

The organization must monitor and evaluate ISMS performance.

It includes:

- Monitoring, measurement, analysis and evaluation.
- Internal audit.
- Management review.

### Example

SecureShop:

- Monitors security control performance.
- Conducts internal audits.
- Reviews audit findings.
- Reports security performance to management.

**GRC Documents:**

- Internal Audit Plan.
- Audit Findings Register.
- KPI/KRI Reports.
- Management Review Minutes.

## Clause 10 – Improvement

The organization must identify and address nonconformities and continually improve the ISMS.

It includes:

- Nonconformity and corrective action.
- Continual improvement.

### Example

An internal audit discovers that quarterly access reviews are not being performed.

SecureShop:

1. Records the finding.
2. Investigates the root cause.
3. Assigns corrective action.
4. Implements the improvement.
5. Verifies effectiveness.

**GRC Documents:**

- Corrective Action Register.
- Root Cause Analysis.
- Improvement Records.

### Clause Revision

| Clause | Main Topic | Practical Document |
|---|---|---|
| 4 | Context | Organizational Context Register |
| 5 | Leadership | RACI Matrix and Policy |
| 6 | Planning | Risk Register and Treatment Plan |
| 7 | Support | Training and Document Register |
| 8 | Operation | Risk Treatment Evidence |
| 9 | Performance Evaluation | Audit Plan and Dashboard |
| 10 | Improvement | Corrective Action Register |

**Remember:** Clauses 4–10 are management system requirements. Annex A provides a reference set of information security controls.

---

# 8. What Is the Difference Between ISO 27001 and ISO 27002?

This is a frequently asked interview and examination question.

### ISO 27001

ISO 27001 specifies what an organization must establish and maintain to meet the ISMS requirements.

Example:

The organization must determine and treat information security risks.

### ISO 27002

ISO 27002 provides guidance on information security controls.

Example:

It explains control implementation considerations for access management and logging.

### Comparison

| ISO 27001 | ISO 27002 |
|---|---|
| ISMS requirements | Security control guidance |
| Used for ISMS certification | Used as implementation guidance |
| Contains Clauses 4–10 | Provides control guidance |
| Includes Annex A reference controls | Explains controls in greater detail |

**Remember:** An organization can be certified against ISO 27001. ISO 27002 itself is not an ISMS certification standard.

---

# 9. What Is ISO 27001 Certification?

ISO 27001 certification is an independent assessment confirming that an organization's ISMS conforms to the applicable requirements of ISO/IEC 27001 within the certified scope.

### Example

SecureShop wants to demonstrate that it manages information security systematically.

It establishes an ISMS and prepares:

- Information security policies.
- Risk assessments.
- Risk Treatment Plan.
- Statement of Applicability.
- Control evidence.
- Internal audit records.
- Management review records.

An independent certification body evaluates the ISMS.

If the organization meets the applicable certification requirements, the certification body may issue an ISO 27001 certificate.

### Important Terms

**Certification Body:** An organization that conducts certification audits and issues certificates within its accreditation and authorization arrangements.

**Accreditation Body:** An organization that evaluates and accredits certification bodies.

**Internal Audit:** An audit conducted by or on behalf of the organization to evaluate its own ISMS.

**External Certification Audit:** An independent audit conducted by a certification body.

### Certification Audit Stages

A typical initial certification process includes:

**Stage 1 – Documentation and Readiness Review**

The auditor reviews the ISMS documentation and evaluates readiness for the certification audit.

**Stage 2 – Implementation and Effectiveness Audit**

The auditor evaluates whether the ISMS has been implemented and operates effectively within the certification scope.

The certification body reviews the audit results before making a certification decision.

### Important

Having an ISO 27001 certificate does not mean an organization can never experience a cyberattack.

It means the certified ISMS has been independently assessed against the standard's requirements within the stated scope.

---

# 10. What Is the Scope of an ISMS?

ISMS scope defines the boundaries and applicability of the Information Security Management System.

It identifies which organizational activities, locations, services, systems and information are included.

### Example – SecureShop

SecureShop decides to include:

- Online shopping platform.
- Customer database.
- Employee database.
- Cloud infrastructure.
- Warehouse inventory application.
- IT support operations.

However, its scope must be clearly documented, including relevant interfaces and dependencies.

### Why Is Scope Important?

Without a defined scope, it may be unclear:

- Which assets are covered.
- Which business processes are included.
- Which departments are responsible.
- Which locations are covered.
- Which third-party services are relevant.

### Sample ISMS Scope Statement

"The Information Security Management System of SecureShop covers the management and protection of information assets, business applications, cloud infrastructure, customer information and supporting operations used to provide its e-commerce services, within the defined organizational and operational boundaries."

This is an illustrative scope statement. A real organization must define its actual boundaries, interfaces and exclusions.

**GRC Document:** `ISMS-Scope.md`

---

# 11. What Is the PDCA Cycle?

PDCA stands for:

- Plan.
- Do.
- Check.
- Act.

It is a continual improvement cycle commonly used in management systems.

### PLAN

Plan the ISMS activities.

Activities:
- Understand organizational context.
- Define ISMS scope.
- Identify risks.
- Establish security objectives.
- Plan risk treatment.

### DO

Implement the planned activities.

Activities:
- Implement security controls.
- Train employees.
- Apply access restrictions.
- Perform backup activities.
- Operate security procedures.

### CHECK

Evaluate whether the ISMS is working as intended.

Activities:
- Monitor controls.
- Measure performance.
- Conduct internal audits.
- Review security records.
- Evaluate results.

### ACT

Take action to improve the ISMS.

Activities:
- Correct identified weaknesses.
- Implement corrective actions.
- Improve security procedures.
- Update risk assessments.
- Improve control effectiveness.

### SecureShop Example

| PDCA Stage | Activity |
|---|---|
| Plan | Identify unauthorized database access risk |
| Do | Implement MFA and access restrictions |
| Check | Review access records and test controls |
| Act | Correct identified weaknesses and improve the process |

**Important:** PDCA is a useful management approach. ISO 27001:2022 does not require organizations to label every ISMS activity using these four headings.

---

# 12. What Is the Difference Between ISO 27001 and Cybersecurity Tools?

This is important for a GRC analyst.

Consider SecureShop.

It uses:

- Firewall.
- Antivirus.
- MFA.
- SIEM.
- Backup software.

Does using these tools automatically make SecureShop ISO 27001 compliant?

**No.**

Why?

Because ISO 27001 is a management system standard, not a list of security products.

The organization must also:

- Identify its context.
- Define the ISMS scope.
- Assess risks.
- Select necessary controls.
- Assign responsibilities.
- Maintain documented information.
- Monitor performance.
- Conduct internal audits.
- Perform management reviews.
- Continually improve the ISMS.

Technology supports the ISMS, but it does not replace management responsibility and processes.

---

# 13. Practical GRC Mapping – SecureShop

Now connect the documents you created during Days 01–09 to ISO 27001.

| Your Document | Related ISO 27001 Area |
|---|---|
| Organization Profile | Clause 4 |
| Stakeholder Register | Clause 4 |
| RACI Matrix | Clause 5 |
| Asset Register | Risk assessment support |
| Threat and Vulnerability Register | Clause 6.1.2 |
| Risk Assessment Sheet | Clause 6.1.2 |
| Enterprise Risk Register | Clause 6.1.2 |
| Risk Treatment Plan | Clause 6.1.3 and 8.3 |
| Control Register | Annex A mapping and control management |
| Training Register | Clause 7.2 and 7.3 |

This demonstrates how GRC documentation supports the ISMS.

**Important:** A document's existence alone does not establish conformity with an ISO clause. The organization must also satisfy the relevant requirements and maintain appropriate evidence.

---

# 14. Practical Assignment – Create an ISO 27001 Documentation Map

Create the following GitHub file:

**File Name:** `ISO-27001-Documentation-Mapping.md`

Use this structure:

| ISO Clause | Requirement Area | Required Activity | SecureShop Document | Evidence |
|---|---|---|---|---|
| Clause 4 | Organizational Context | Identify internal and external issues | Organization Profile | Approved context document |
| Clause 5 | Leadership | Define roles and responsibilities | RACI Matrix | Management approval |
| Clause 6 | Planning | Assess information security risks | Risk Register | Risk assessment records |
| Clause 6 | Risk Treatment | Plan risk treatment | Risk Treatment Plan | Approved treatment plan |
| Clause 7 | Awareness | Train employees | Training Register | Training completion records |
| Clause 8 | Operation | Implement risk treatment | Control Register | Implementation evidence |
| Clause 9 | Internal Audit | Evaluate ISMS conformity | Audit Plan | Audit reports |
| Clause 9 | Management Review | Review ISMS performance | Management Review Record | Meeting minutes |
| Clause 10 | Improvement | Correct nonconformities | Corrective Action Register | Closure and verification evidence |

### Your Task

Create a mapping with:

1. All seven clauses (4–10).
2. Main requirements of each clause.
3. Relevant GRC documents.
4. Required evidence.
5. Responsible department.
6. Current implementation status.

Use these status values:

- Not Started.
- In Progress.
- Implemented.
- Verified.
- Not Applicable, with justification where appropriate.

Do not mark an ISO requirement as implemented simply because you created a document. Verify that the required process is actually operating.

---

# 15. Day 10 Knowledge Check

Answer these questions without looking at the notes.

1. What does ISO stand for?
2. What is ISO/IEC 27001?
3. What is an ISMS?
4. What is the main purpose of ISO 27001?
5. Explain the CIA Triad.
6. What is the difference between ISO 27001 and ISO 27002?
7. What is ISO 27005 used for?
8. What is an ISMS scope?
9. What are the seven main ISO 27001 requirement clauses?
10. What does Clause 4 address?
11. What does Clause 5 address?
12. What does Clause 6 address?
13. What does Clause 7 address?
14. What does Clause 8 address?
15. What does Clause 9 address?
16. What does Clause 10 address?
17. What is the PDCA cycle?
18. What is the difference between an internal audit and an external certification audit?
19. Does using a firewall automatically make an organization ISO 27001 compliant?
20. Does ISO 27001 certification guarantee that cyberattacks will never happen?

---

# 16. Day 10 – Practical Submission Checklist

Before completing today's lesson, verify that you have:

- [ ] Created `Day-10-ISO-27001-and-ISMS-Fundamentals.md`.
- [ ] Created `ISMS-Scope.md`.
- [ ] Created `ISO-27001-Documentation-Mapping.md`.
- [ ] Understood the CIA Triad.
- [ ] Studied the ISO 27000 family.
- [ ] Understood Clauses 4–10.
- [ ] Understood ISO 27001 vs ISO 27002.
- [ ] Studied PDCA.
- [ ] Understood certification stages.
- [ ] Completed the knowledge check.

---

# DAY 10 – COMPLETION

**Today's Topic:** ISO/IEC 27001:2022 and ISMS Fundamentals.

**Main Practical Documents:**
1. ISMS Scope.
2. ISO 27001 Documentation Mapping.

**Skills Developed:**
- Understanding ISO standards.
- ISMS fundamentals.
- ISO 27001 clauses.
- CIA Triad.
- Certification concepts.
- PDCA cycle.
- GRC documentation mapping.

### NEXT: DAY 11 – ISO 27001 CLAUSES 4–10 IN DETAIL

We will study each clause more deeply, including:

- Exact clause requirements.
- What an organization must do.
- What a GRC analyst should verify.
- Practical organizational examples.
- Required documented information.
- Audit questions.
- Evidence collection.
- Clause compliance checklist.

**Professional Reminder:** ISO 27001 is not about collecting certificates or creating documents just for an audit. It is about establishing a working information security management system that continuously manages organizational risks.
