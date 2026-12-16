# DAY 05 – THREATS, VULNERABILITIES & SECURITY RISK IDENTIFICATION

**Domain:** Governance, Risk Management & Compliance  
**Topic:** Threat Identification, Vulnerability Identification and Risk Discovery  
**Organization:** SecureShop E-Commerce  
**Learning Level:** Beginner to Professional  
**Practical Deliverable:** Threat and Vulnerability Register

---

# 1. LEARNING OBJECTIVES

By the end of Day 5, I should understand:

1. What a threat is.
2. What a vulnerability is.
3. What a security risk is.
4. The difference between threat, vulnerability and risk.
5. Different categories of threats.
6. Different types of vulnerabilities.
7. Internal and external threats.
8. Natural, physical, technical and human threats.
9. Attack vectors.
10. Threat actors.
11. Security weaknesses in organizational assets.
12. How to identify threats and vulnerabilities.
13. How to create a Threat and Vulnerability Register.
14. How to connect assets, threats, vulnerabilities and business impacts.

---

# 2. WHAT IS A THREAT?

## Definition

A threat is a potential event, action or circumstance that could cause harm to an organization's information, systems, operations or assets.

In simple words:

A threat is something that could potentially cause damage.

### Example

SecureShop maintains a customer database.

A cybercriminal attempts to steal customer information.

The cybercriminal's malicious activity represents a threat.

### Common Threat Examples

- Ransomware.
- Phishing.
- Malware.
- Insider misuse.
- Unauthorized access.
- Data theft.
- Fire.
- Flood.
- Power failure.
- Hardware failure.
- Software failure.
- Third-party service disruption.

**Important:** A threat does not always mean a cyberattack. Natural disasters, human mistakes and technical failures can also create threats.

---

# 3. CATEGORIES OF THREATS

Threats can be classified into different categories.

## A. Cybersecurity Threats

These threats target computers, networks, applications or digital information.

Examples:

**1. Ransomware**

Malicious software that can encrypt or otherwise make organizational data unavailable while attackers demand payment.

Possible impact:
- Business disruption.
- Data unavailability.
- Recovery expenses.
- Reputational damage.

**2. Phishing**

A deceptive message designed to trick someone into revealing information, opening a malicious attachment or visiting a harmful website.

Possible impact:
- Credential theft.
- Unauthorized access.
- Malware infection.

**3. Malware**

Malicious software designed to perform harmful activities.

Examples:
- Viruses.
- Trojans.
- Spyware.
- Worms.
- Ransomware.

**4. Denial-of-Service Attack**

An attack intended to make a system or service unavailable to legitimate users.

Possible impact:
- Website downtime.
- Failed transactions.
- Customer dissatisfaction.

**5. Credential Theft**

Unauthorized acquisition of usernames, passwords or other authentication information.

Possible impact:
- Account compromise.
- Unauthorized access.
- Data exposure.

## B. Human Threats

Human threats arise from intentional or accidental human actions.

Examples:

- Employee sharing confidential information.
- Weak password practices.
- Accidental deletion of records.
- Unauthorized software installation.
- Misuse of privileged access.
- Sending information to the wrong recipient.

### Example

An HR employee accidentally sends an employee salary spreadsheet to an external recipient.

The information may be exposed to an unauthorized person.

This is a human-related security event.

## C. Physical Threats

Physical threats affect buildings, devices and physical infrastructure.

Examples:

- Theft of laptops.
- Unauthorized entry.
- Physical damage to servers.
- Fire.
- Water leakage.
- Vandalism.

### Example

An unauthorized visitor enters SecureShop's server room.

The visitor may access or damage critical equipment.

## D. Natural Threats

Natural events may affect organizational assets and operations.

Examples:

- Flood.
- Earthquake.
- Cyclone.
- Lightning.
- Extreme weather.

### Example

Flooding affects a warehouse and damages its inventory management equipment.

The organization may experience operational disruption.

## E. Technical Threats

Technical failures can affect the confidentiality, integrity or availability of assets.

Examples:

- Server failure.
- Database corruption.
- Hardware malfunction.
- Software defects.
- Network outages.
- Storage failure.
- Backup failure.

### Example

SecureShop's database server suddenly fails.

The customer database becomes unavailable.

This can interrupt order processing.

## F. Third-Party Threats

These threats arise through suppliers, service providers and external dependencies.

Examples:

- Cloud provider outage.
- Payment gateway disruption.
- Vendor data breach.
- Delivery partner system compromise.
- Third-party software compromise.

### Example

SecureShop depends on an external payment gateway.

The provider experiences a service disruption.

SecureShop customers cannot complete payments.

---

# 4. INTERNAL VS EXTERNAL THREATS

## Internal Threats

Internal threats originate from people, activities or conditions within the organization.

Examples:

- Employee misuse.
- Accidental data deletion.
- Unauthorized access by staff.
- Weak internal procedures.
- Misconfigured internal systems.

## External Threats

External threats originate outside the organization.

Examples:

- Cybercriminals.
- Phishing campaigns.
- External attackers.
- Third-party service failures.
- Natural disasters.

### Comparison

| Internal Threat | External Threat |
|---|---|
| Employee misuse | Cybercriminal attack |
| Accidental deletion | External ransomware |
| Unauthorized internal access | External account compromise |
| Weak internal procedures | Third-party service disruption |

**Important:** Internal and external describe where a threat originates. They do not automatically determine how serious it is.

---

# 5. WHAT IS A THREAT ACTOR?

## Definition

A threat actor is an individual, group or organization that performs an action capable of causing harm to an information system or organization.

### Common Threat Actors

**1. Cybercriminals**

Individuals or groups that conduct cybercrime for financial or other illegal benefits.

Example: Stealing customer information.

**2. Malicious Insiders**

Employees or contractors who intentionally misuse their authorized access.

Example: An employee deliberately shares confidential business information.

**3. Hacktivists**

Individuals or groups who conduct cyber activities to promote a political, social or ideological cause.

**4. Nation-State Actors**

Groups supported by or associated with governments that conduct cyber operations for strategic purposes.

**5. Opportunistic Attackers**

Individuals who exploit exposed or poorly secured systems without necessarily targeting a particular organization.

**6. Negligent or Untrained Users**

People whose mistakes unintentionally create security problems.

Example: An employee uses a weak password or shares a sensitive file incorrectly.

---

# 6. WHAT IS A VULNERABILITY?

## Definition

A vulnerability is a weakness in an asset, system, process, configuration or security control that could be exploited or triggered and cause harm.

In simple words:

A vulnerability is a weakness that makes an asset easier to damage or compromise.

### Example

SecureShop uses a server that has not received important security updates.

The unpatched software may contain a known security weakness.

That weakness is a vulnerability.

### Common Vulnerability Examples

- Weak passwords.
- Missing security patches.
- Misconfigured firewalls.
- Excessive user permissions.
- Unencrypted sensitive data.
- No multi-factor authentication.
- Inadequate backups.
- Poor access control.
- Insecure application configuration.
- Lack of employee awareness.
- Missing security procedures.
- Unrestricted physical access.

---

# 7. CATEGORIES OF VULNERABILITIES

## A. Technical Vulnerabilities

Weaknesses in technology or system configuration.

Examples:

- Outdated operating systems.
- Unpatched applications.
- Weak encryption configurations.
- Open unnecessary network services.
- Insecure APIs.
- Misconfigured cloud storage.

### Example

A cloud storage service containing confidential information is accidentally configured for public access.

Vulnerability: Incorrect access configuration.

## B. Human Vulnerabilities

Weaknesses associated with human knowledge, behaviour or practices.

Examples:

- Poor password practices.
- Lack of security awareness.
- Falling for phishing.
- Sharing credentials.
- Mishandling confidential information.

### Example

An employee shares their login credentials with another employee.

Vulnerability: Poor credential-handling practices.

## C. Physical Vulnerabilities

Weaknesses in physical security.

Examples:

- No CCTV coverage.
- Unlocked server rooms.
- No visitor verification.
- Poor equipment protection.
- Unrestricted access to storage areas.

### Example

The server room has no access restrictions.

Vulnerability: Inadequate physical access control.

## D. Process Vulnerabilities

Weaknesses in organizational procedures and processes.

Examples:

- No access review process.
- No vendor assessment procedure.
- No documented backup process.
- No employee offboarding checklist.
- No formal change approval.

### Example

An employee leaves the company, but their system account remains active.

Vulnerability: Inadequate user deprovisioning process.

## E. Configuration Vulnerabilities

Weaknesses caused by incorrect system settings.

Examples:

- Public cloud storage.
- Default passwords.
- Excessive permissions.
- Insecure firewall rules.
- Unnecessary enabled services.

### Example

A database is accessible from networks that do not require access.

Vulnerability: Excessive network exposure.

---

# 8. THREAT VS VULNERABILITY VS RISK

This is one of the most important concepts in GRC.

## Threat

Something that could cause harm.

## Vulnerability

A weakness that can be exploited or triggered.

## Risk

The possibility that a threat will exploit or trigger a vulnerability and cause an adverse business impact.

### Practical Example

Asset: SecureShop Customer Database.

Threat: Cybercriminal.

Vulnerability: Weak access controls.

Potential Event: Unauthorized access to customer records.

Business Impact:
- Customer information exposure.
- Regulatory consequences.
- Financial loss.
- Reputational damage.

Potential Risk:

Unauthorized individuals may access SecureShop's customer database because of weak access controls, resulting in customer data exposure and business consequences.

### Remember This Relationship

**Asset → Threat → Vulnerability → Risk → Business Impact**

Example:

Customer Database  
↓  
Cybercriminal  
↓  
Weak Access Control  
↓  
Unauthorized Access  
↓  
Customer Data Exposure  
↓  
Financial and Reputational Damage

---

# 9. WHAT IS AN ATTACK VECTOR?

## Definition

An attack vector is the path or method used by a threat actor to reach or compromise a target.

In simple words:

It is how an attacker attempts to enter or affect a system.

### Common Attack Vectors

**1. Email**

Example: A phishing email containing a malicious attachment.

**2. Web Applications**

Example: Exploiting a weakness in an online application.

**3. Weak Credentials**

Example: Using compromised or easily guessed passwords.

**4. Removable Media**

Example: Connecting an infected USB device.

**5. Remote Access**

Example: Abusing an exposed remote-access service.

**6. Third-Party Software**

Example: Compromising an application through a vulnerable software dependency.

### Threat Actor vs Attack Vector

Threat Actor = Who performs the activity.

Attack Vector = How the activity reaches the target.

Example:

Threat Actor: Cybercriminal.

Attack Vector: Phishing email.

Target: Employee account.

---

# 10. WHAT IS A SECURITY EVENT?

## Definition

A security event is an observable occurrence related to information security.

Examples:

- Multiple failed login attempts.
- Unexpected account creation.
- Antivirus detection.
- Unusual network activity.
- Unauthorized file access.

A security event does not automatically mean a security incident has occurred.

## What Is a Security Incident?

A security incident is an event or series of events that actually or potentially compromises information security or violates established security policies.

Example:

A suspicious login attempt may be a security event.

If investigation confirms that an unauthorized person accessed confidential customer information, it may be handled as a security incident.

### Difference

| Security Event | Security Incident |
|---|---|
| Observable occurrence | Event involving actual or potential security compromise |
| May be harmless | Requires appropriate incident handling |
| Failed login attempt | Confirmed unauthorized access |
| Antivirus alert | Confirmed malware infection |

---

# 11. HOW DOES A GRC ANALYST IDENTIFY THREATS?

A GRC Analyst should not randomly write threats into a register.

Threat identification should be based on assets, business activities, dependencies and available evidence.

### Step 1 – Review the Asset Register

Use the asset inventory created on Day 4.

Example:

Asset: Customer Database.

### Step 2 – Understand the Asset

Ask:

- What information does it contain?
- Where is it stored?
- Who can access it?
- Which applications depend on it?
- Is it managed internally or by a third party?

### Step 3 – Identify Threats

Ask:

- Who could cause harm?
- What could happen?
- Could the asset become unavailable?
- Could information be exposed?
- Could information be modified?
- Could physical damage occur?

### Step 4 – Identify Vulnerabilities

Ask:

- Are access permissions appropriate?
- Is MFA enabled where required?
- Are patches current?
- Are backups available?
- Are procedures documented?
- Are physical protections adequate?

### Step 5 – Identify Business Impact

Ask:

- Could revenue be affected?
- Could customer information be exposed?
- Could operations stop?
- Could the organization face legal consequences?
- Could customer trust decrease?

### Step 6 – Document the Findings

Record the identified threats and vulnerabilities in a structured register.

---

# 12. THREAT AND VULNERABILITY REGISTER

## Definition

A Threat and Vulnerability Register is a document used to record identified threats, weaknesses, affected assets and possible consequences.

It helps GRC teams organize information before performing a formal risk assessment.

### Important Fields

| Field | Purpose |
|---|---|
| Finding ID | Unique reference |
| Asset ID | Identifies the affected asset |
| Asset Name | Name of the asset |
| Threat | Potential source of harm |
| Vulnerability | Identified weakness |
| Threat Category | Type of threat |
| Vulnerability Category | Type of weakness |
| Potential Event | What could happen |
| Business Impact | Possible consequence |
| Existing Controls | Current safeguards |
| Evidence | Supporting information |
| Recommendation | Suggested improvement |
| Status | Open, In Progress or Closed |

---

# 13. PRACTICAL CASE STUDY – SECURESHOP

## Organization Profile

SecureShop is an e-commerce organization with:

- 150 employees.
- 50,000 customers.
- Online shopping application.
- Customer database.
- Employee database.
- Cloud infrastructure.
- Warehouse operations.
- External payment provider.
- Customer support department.

The GRC team has completed an initial Asset Register.

Now the team must identify threats and vulnerabilities affecting these assets.

## SAMPLE THREAT AND VULNERABILITY REGISTER

| Finding ID | Asset | Threat | Vulnerability | Potential Impact |
|---|---|---|---|---|
| TV-001 | Customer Database | Cybercriminal | Excessive access permissions | Customer information exposure |
| TV-002 | Employee Database | Malicious Insider | Inadequate access reviews | Unauthorized employee-data access |
| TV-003 | Web Application | External Attacker | Unpatched software | Application compromise |
| TV-004 | Cloud Storage | Unauthorized User | Public access configuration | Information exposure |
| TV-005 | Company Laptop | Theft | Missing device encryption | Data exposure |
| TV-006 | Payment Application | Service Disruption | Dependency on external provider | Payment interruption |
| TV-007 | Backup Storage | Ransomware | Insufficient backup isolation | Data recovery difficulties |
| TV-008 | Email System | Phishing | Insufficient user awareness | Account compromise |
| TV-009 | Server Room | Unauthorized Visitor | Inadequate physical access control | Equipment damage or unauthorized access |
| TV-010 | HR Payroll System | Human Error | Inadequate change verification | Incorrect payroll records |
| TV-011 | Network Firewall | External Attacker | Incorrect firewall configuration | Unauthorized network access |
| TV-012 | Warehouse System | Power Failure | Insufficient power continuity arrangements | Warehouse operation disruption |

**Important:** These are hypothetical assessment scenarios, not confirmed findings about a real organization. A GRC Analyst must verify each vulnerability through evidence before reporting it as an actual finding.

---

# 14. THREAT IDENTIFICATION VS VULNERABILITY ASSESSMENT

These activities are related but different.

## Threat Identification

Focuses on understanding what could cause harm.

Example:

A cybercriminal may attempt to access customer records.

## Vulnerability Assessment

Focuses on identifying weaknesses that could allow an event to occur or increase its impact.

Example:

The customer database has excessive user permissions.

### Difference

| Threat Identification | Vulnerability Assessment |
|---|---|
| Identifies potential sources of harm | Identifies weaknesses |
| Focuses on what could happen | Focuses on why an asset may be exposed |
| Cybercriminal | Weak access control |
| Power failure | No backup power arrangement |
| Employee misuse | Excessive employee permissions |

**GRC Note:** A vulnerability assessment can involve document reviews, interviews, configuration reviews and technical testing. A GRC Analyst should not claim a technical vulnerability is confirmed without suitable supporting evidence.

---

# 15. HOW TO IDENTIFY HIDDEN VULNERABILITIES

A professional GRC Analyst looks beyond obvious technical weaknesses.

Consider these examples.

## Example 1 – Employee Offboarding

Situation:

An employee resigns.

The employee's system account remains active.

Potential Vulnerability:

Inadequate employee access-removal procedure.

## Example 2 – Backup Management

Situation:

The organization takes backups but never tests restoration.

Potential Vulnerability:

Lack of backup restoration testing.

Why is it important?

A backup may exist but may not be usable when required.

## Example 3 – Vendor Management

Situation:

A third-party provider has access to company information.

The organization has not reviewed the provider's access permissions.

Potential Vulnerability:

Inadequate third-party access review.

## Example 4 – Change Management

Situation:

A developer modifies a production system without proper approval.

Potential Vulnerability:

Weak change approval and review process.

## Example 5 – Data Disposal

Situation:

Old storage devices are discarded without verified data sanitization.

Potential Vulnerability:

Inadequate secure disposal procedure.

## Example 6 – Privileged Access

Situation:

Several employees share one administrator account.

Potential Vulnerability:

Poor privileged account management and accountability.

---

# 16. EVIDENCE COLLECTION – WHAT SHOULD A GRC ANALYST CHECK?

A GRC Analyst should support findings with appropriate evidence.

Examples:

| Area | Evidence to Request |
|---|---|
| Access Control | User access list |
| Password Management | Password policy |
| MFA | MFA configuration evidence |
| Patch Management | Patch compliance report |
| Backup | Backup logs |
| Backup Recovery | Restoration test records |
| Employee Offboarding | Deactivation records |
| Vendor Security | Vendor assessment reports |
| Physical Security | Visitor logs and access records |
| Firewall | Approved configuration review |
| Cloud Security | Access and configuration reports |
| Change Management | Change approval records |

### Important Audit Principle

A statement is not automatically evidence.

Example:

IT Manager says:

"We review access every month."

The GRC Analyst should request evidence such as:

- Access review schedule.
- Completed review records.
- Reviewer approval.
- Identified exceptions.
- Corrective action records.

This helps distinguish a documented process from a process that is actually operating.

---

# 17. PRACTICAL EXERCISE – IDENTIFY THE THREAT AND VULNERABILITY

You are working as a Junior GRC Analyst at SecureShop.

Identify the threat, vulnerability and potential business impact in each scenario.

### Scenario 1 – Customer Database

The customer database contains personal information.

Several employees have access even though their job responsibilities do not require it.

Identify:

- Asset.
- Threat.
- Vulnerability.
- Potential Event.
- Business Impact.
- Recommended Control.

### Scenario 2 – Employee Laptop

An employee takes a company laptop home.

The laptop does not have full-disk encryption enabled.

Identify:

- Asset.
- Threat.
- Vulnerability.
- Potential Event.
- Business Impact.
- Recommended Control.

### Scenario 3 – Cloud Storage

A cloud storage location containing internal business documents is accidentally made publicly accessible.

Identify:

- Asset.
- Threat.
- Vulnerability.
- Potential Event.
- Business Impact.
- Recommended Control.

### Scenario 4 – Backup System

The organization creates backups but does not conduct restoration tests.

Identify:

- Asset.
- Threat.
- Vulnerability.
- Potential Event.
- Business Impact.
- Recommended Control.

### Scenario 5 – Employee Offboarding

An employee leaves the organization, but the account remains active.

Identify:

- Asset.
- Threat.
- Vulnerability.
- Potential Event.
- Business Impact.
- Recommended Control.

---

# 18. PRACTICAL ASSIGNMENT – CREATE YOUR OWN REGISTER

Create a file named:

`Threat-and-Vulnerability-Register.md`

Use the following structure:

| Finding ID | Asset ID | Asset Name | Threat | Vulnerability | Potential Event | Business Impact | Evidence | Recommendation | Status |
|---|---|---|---|---|---|---|---|---|---|

### Assignment Requirements

1. Identify at least 15 threats.
2. Identify at least 15 vulnerabilities.
3. Connect each finding to an asset from Day 4.
4. Write a clear potential event.
5. Explain the business impact.
6. Identify existing controls, if any.
7. Mention the evidence needed to verify each finding.
8. Recommend appropriate security improvements.

Do not invent evidence or mark a weakness as verified without supporting information.

---

# 19. DAY 05 – KNOWLEDGE CHECK

## Section A – Definitions

1. What is a threat?
2. What is a vulnerability?
3. What is a security risk?
4. What is a threat actor?
5. What is an attack vector?
6. What is a security event?
7. What is a security incident?
8. What is a vulnerability assessment?

## Section B – Differences

9. Differentiate between threat and vulnerability.
10. Differentiate between internal and external threats.
11. Differentiate between threat actor and attack vector.
12. Differentiate between security event and security incident.
13. Differentiate between threat identification and vulnerability assessment.

## Section C – Practical Questions

14. Give five examples of cybersecurity threats.
15. Give five examples of process vulnerabilities.
16. Explain how ransomware can affect an e-commerce organization.
17. Why is weak access control a vulnerability?
18. Why is an untested backup a business risk?
19. How can a GRC Analyst identify vulnerabilities?
20. Why is evidence important when documenting a vulnerability?

---

# 20. PROFESSIONAL REFERENCE – ISO/IEC 27001:2022

Today's concepts support the information security risk assessment process.

## Clause 6.1.2 – Information Security Risk Assessment

Organizations must define and apply an information security risk assessment process.

This includes identifying information security risks associated with loss of confidentiality, integrity and availability.

Threats and vulnerabilities are important inputs when identifying and analyzing those risks.

## Clause 6.1.3 – Information Security Risk Treatment

After risks are assessed, the organization determines how to treat them.

Examples:

- Modify the risk through controls.
- Avoid the risk.
- Share the risk.
- Retain the risk through an informed decision.

## Relevant Annex A Controls

**A.5.7 – Threat Intelligence**

Information relating to information security threats should be collected and analyzed to produce threat intelligence.

**A.5.15 – Access Control**

Rules to control physical and logical access to information and associated assets should be established and implemented.

**A.5.18 – Access Rights**

Access rights should be provisioned, reviewed, modified and removed in accordance with organizational access control policies and rules.

**A.8.8 – Management of Technical Vulnerabilities**

Information about technical vulnerabilities should be obtained, exposure evaluated and appropriate measures taken.

**A.8.9 – Configuration Management**

Security configurations of hardware, software, services and networks should be established, documented, implemented, monitored and reviewed.

**A.8.13 – Information Backup**

Backup copies of information, software and systems should be maintained and regularly tested in accordance with an agreed backup policy.

**Important:** Annex A controls are considered through the organization's risk treatment process and Statement of Applicability. Not every control automatically applies in exactly the same way to every organization.

---

# 21. DAY 05 – FINAL REVISION

Remember these concepts:

- Threat = Something that could cause harm.
- Vulnerability = A weakness.
- Risk = Potential for harm when an uncertain event affects an objective.
- Threat Actor = Who performs the harmful activity.
- Attack Vector = How the activity reaches the target.
- Security Event = An observable security-related occurrence.
- Security Incident = An event or series of events involving actual or potential security compromise.
- Evidence = Information supporting an assessment or finding.
- Threat Register = Documents identified threats.
- Vulnerability Register = Documents identified weaknesses.

### MOST IMPORTANT RELATIONSHIP

**Asset → Threat → Vulnerability → Potential Event → Business Impact → Risk**

---

# DAY 05 COMPLETION CHECKLIST

- [ ] Understand threats.
- [ ] Understand vulnerabilities.
- [ ] Identify different threat categories.
- [ ] Understand threat actors.
- [ ] Understand attack vectors.
- [ ] Differentiate security events and incidents.
- [ ] Identify technical and process vulnerabilities.
- [ ] Understand evidence collection.
- [ ] Create a Threat and Vulnerability Register.
- [ ] Complete all five practical scenarios.

**DAY 05 STATUS:** Threats, Vulnerabilities and Security Risk Identification.

**PRACTICAL DELIVERABLE:** Threat and Vulnerability Register.

**NEXT SESSION: DAY 06 – INFORMATION SECURITY RISK ASSESSMENT: LIKELIHOOD, IMPACT, RISK SCORING AND RISK MATRIX.**
