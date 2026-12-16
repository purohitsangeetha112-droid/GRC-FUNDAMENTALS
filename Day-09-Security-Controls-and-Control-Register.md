# DAY 09 – SECURITY CONTROLS

**Domain:** Governance, Risk Management & Compliance (GRC)  
**Topic:** Preventive, Detective and Corrective Security Controls  
**Organization:** SecureShop (Fictional E-commerce Company)  
**Goal:** Understand security controls, classify them, evaluate their effectiveness and create a professional Control Register.

---

# 1. What Is a Security Control?

A security control is a safeguard or measure used by an organization to protect its information, systems, people and business operations.

In simple words:

A security control is something an organization puts in place to prevent security problems, identify them or reduce their impact.

### Example

SecureShop has a customer database containing:

- Customer names.
- Phone numbers.
- Delivery addresses.
- Order information.

What happens if an unauthorized employee accesses this database?

The organization needs security controls to protect it.

Examples:

- MFA.
- Access restrictions.
- Database monitoring.
- Security awareness training.
- Backup and recovery.
- Incident response procedures.

These are security controls.

### Why Are Security Controls Important?

Security controls help organizations:

1. Protect confidential information.
2. Prevent unauthorized access.
3. Maintain data integrity.
4. Improve system availability.
5. Reduce security risks.
6. Meet compliance requirements.
7. Protect business operations.
8. Demonstrate security accountability.

---

# 2. Three Main Types of Security Controls

Security controls are commonly classified by their purpose.

The three important categories are:

1. Preventive Controls.
2. Detective Controls.
3. Corrective Controls.

## 2.1 Preventive Controls

Preventive controls are designed to stop a security incident or reduce the possibility of it occurring.

**Main purpose:** Prevent problems before they happen.

### Example 1: Multi-Factor Authentication (MFA)

MFA requires users to verify their identity using more than one authentication factor.

For example:

- Something you know: Password.
- Something you have: Authentication application or security key.
- Something you are: Biometric characteristic.

If an attacker obtains an employee's password, MFA can provide an additional barrier to unauthorized access.

### Example 2: Firewall

A firewall controls network traffic according to configured security rules.

It can block unauthorized network connections.

### Example 3: Access Control

Employees should only access information required for their job.

Example:

A warehouse employee may need inventory information but should not automatically receive access to customer payment administration.

### Other Preventive Controls

| Control | Purpose |
|---|---|
| MFA | Strengthens authentication |
| Firewall | Filters network traffic |
| Encryption | Protects information from unauthorized disclosure |
| Access restrictions | Limits access to authorized users |
| Security awareness training | Helps employees recognize security threats |
| Secure configuration | Reduces insecure system settings |
| Patch management | Addresses known software vulnerabilities |
| Network segmentation | Limits unnecessary communication between network areas |

**GRC example:**

Risk: Unauthorized access to customer information.

Preventive control: Implement MFA and role-based access control.

---

## 2.2 Detective Controls

Detective controls identify or alert the organization when a security event or suspicious activity occurs.

**Main purpose:** Detect problems.

### Example 1: Security Logs

Systems record activities such as:

- Successful logins.
- Failed login attempts.
- Account changes.
- Privileged access.
- Database activities.

Security teams can review these records to identify suspicious activity.

### Example 2: Intrusion Detection System (IDS)

An IDS monitors network or system activities and identifies suspicious patterns.

It can generate alerts when potentially malicious activity is detected.

### Example 3: CCTV Monitoring

CCTV helps identify suspicious physical activities within an organization's premises.

### Other Detective Controls

| Control | Purpose |
|---|---|
| Security log monitoring | Identifies suspicious activities |
| IDS | Detects potentially malicious network activity |
| SIEM monitoring | Correlates security events and generates alerts |
| CCTV | Detects suspicious physical activities |
| Access review | Identifies inappropriate access permissions |
| Vulnerability scanning | Identifies known technical weaknesses |
| File integrity monitoring | Detects unexpected file changes |
| Audit reviews | Identify control failures and non-compliance |

**GRC example:**

Risk: An employee accesses customer records without authorization.

Detective control: Database activity monitoring and access log reviews.

---

## 2.3 Corrective Controls

Corrective controls help an organization respond to an identified problem and restore systems or operations.

**Main purpose:** Correct problems and reduce their consequences.

### Example 1: Backup Restoration

Suppose ransomware affects SecureShop's business application.

The organization may restore affected information from verified backups.

### Example 2: Security Patching

A vulnerability is discovered in a business application.

The IT team applies an appropriate security patch to correct the weakness.

### Example 3: Account Disabling

An employee leaves the organization, but their account remains active.

The IT team disables the account and removes unnecessary access.

### Other Corrective Controls

| Control | Purpose |
|---|---|
| Backup restoration | Recovers information |
| Security patching | Corrects known vulnerabilities |
| Incident response | Coordinates actions following security incidents |
| Account removal | Removes inappropriate access |
| System recovery | Restores affected services |
| Malware removal | Removes malicious software |
| Configuration correction | Fixes insecure system settings |
| Corrective action plan | Addresses identified control weaknesses |

**GRC example:**

Risk: Ransomware disrupts business operations.

Corrective control: Restore systems using verified backups and follow the incident recovery procedure.

---

# 3. Understand the Difference

Consider one situation.

An employee receives a phishing email.

How can an organization use all three control types?

### Preventive

Security awareness training teaches employees to identify suspicious emails.

Email filtering blocks known malicious messages.

### Detective

Email security monitoring identifies suspicious messages.

Security logs record unusual activity.

### Corrective

The security team removes malicious emails, resets compromised credentials and investigates the incident.

### Remember

| Control Type | Main Question | Example |
|---|---|---|
| Preventive | How can we stop it? | MFA |
| Detective | How can we identify it? | Security monitoring |
| Corrective | How can we fix or recover from it? | Backup restoration |

**Important:** One security control may support more than one objective depending on its implementation. Classify controls according to their primary purpose in the specific context.

---

# 4. Another Classification: Administrative, Technical and Physical Controls

Security controls can also be classified according to how they are implemented.

These categories are different from preventive, detective and corrective classifications.

## 4.1 Administrative Controls

Administrative controls are policies, procedures, rules and management activities.

Examples:

- Information security policy.
- Password policy.
- Employee background verification.
- Security awareness training.
- Risk assessment procedure.
- Vendor security policy.
- Incident response procedure.
- Employee termination procedure.

**Example:**

SecureShop creates an access control policy that explains who can access customer information and how access is approved.

This is an administrative control.

## 4.2 Technical Controls

Technical controls are implemented using technology.

Examples:

- Firewalls.
- Antivirus.
- MFA.
- Encryption.
- IDS/IPS.
- SIEM.
- Endpoint detection tools.
- Access control systems.
- Network segmentation.

**Example:**

SecureShop configures MFA for employees accessing sensitive business systems.

This is a technical control.

## 4.3 Physical Controls

Physical controls protect buildings, equipment, people and physical information assets.

Examples:

- CCTV.
- Security guards.
- Door access cards.
- Biometric entry systems.
- Security locks.
- Fire detection systems.
- Visitor registration.
- Restricted server rooms.

**Example:**

SecureShop restricts access to its server room using an access card system.

This is a physical control.

### Classification Example

| Security Control | Administrative / Technical / Physical |
|---|---|
| Password policy | Administrative |
| Firewall | Technical |
| CCTV | Physical |
| MFA | Technical |
| Security awareness training | Administrative |
| Server room access card | Physical |
| Encryption | Technical |
| Employee termination procedure | Administrative |

---

# 5. Preventive, Detective and Corrective vs Administrative, Technical and Physical

Do not confuse these two classification methods.

They answer different questions.

**Classification 1:** What is the purpose of the control?

- Preventive.
- Detective.
- Corrective.

**Classification 2:** How is the control implemented?

- Administrative.
- Technical.
- Physical.

### Example: CCTV

Purpose: Detective.

Implementation: Physical.

### Example: Security Awareness Training

Purpose: Preventive.

Implementation: Administrative.

### Example: Firewall

Purpose: Preventive.

Implementation: Technical.

A single control can therefore have two classifications.

---

# 6. What Is a Control Owner?

A Control Owner is the person responsible for ensuring that a particular security control is properly implemented and operated.

### Example

Control: MFA implementation.

Control Owner: IT Security Manager.

Responsibilities:

- Ensure MFA is configured.
- Monitor MFA coverage.
- Review exceptions.
- Coordinate troubleshooting.
- Maintain implementation evidence.
- Report control weaknesses.

### Risk Owner vs Control Owner vs Action Owner

| Role | Responsibility |
|---|---|
| Risk Owner | Accountable for managing a particular risk |
| Control Owner | Responsible for the operation of a security control |
| Action Owner | Responsible for completing an assigned action |

### Example

Risk: Unauthorized access to customer information.

Risk Owner: Head of Information Security.

Control Owner: IT Security Manager.

Action Owner: Systems Administrator.

The names and titles are illustrative.

---

# 7. What Is a Control Register?

A Control Register is a document that records the organization's security controls and their management information.

It helps GRC teams understand:

- Which controls exist.
- What risks they address.
- Who owns them.
- How they operate.
- Whether they are implemented.
- How their effectiveness is tested.
- What evidence supports them.

### Why Is a Control Register Important?

Imagine SecureShop has 100 security controls.

Without a proper record, the GRC team may not know:

- Which controls are implemented.
- Which controls are missing.
- Which controls have failed.
- Which controls require improvement.
- Who is responsible for each control.

A Control Register provides a structured record.

---

# 8. Important Fields in a Professional Control Register

A professional Control Register can contain the following fields.

| Field | Explanation |
|---|---|
| Control ID | Unique control reference |
| Control Name | Name of the control |
| Control Description | What the control does |
| Control Objective | What the control is intended to achieve |
| Control Category | Preventive, Detective or Corrective |
| Control Type | Administrative, Technical or Physical |
| Related Risk ID | Risk addressed by the control |
| Asset | Asset protected by the control |
| Control Owner | Person responsible for the control |
| Implementation Status | Implemented, Partial or Not Implemented |
| Frequency | How often the control operates |
| Evidence Required | Documents or records proving operation |
| Testing Method | How the control will be tested |
| Test Result | Pass, Fail or Needs Improvement |
| Effectiveness | Effective, Partially Effective or Ineffective |
| Last Review Date | Most recent review date |
| Next Review Date | Planned review date |
| Improvement Action | Required corrective or improvement activity |

**Important:** A control register is not just a list of tools. It should describe what the control achieves, who operates it and how its effectiveness is verified.

---

# 9. Practical Control Register – SecureShop

Below are illustrative control records.

| Control ID | Control Name | Category | Type | Related Risk | Owner | Status |
|---|---|---|---|---|---|---|
| C-001 | Multi-Factor Authentication | Preventive | Technical | R-001 | IT Security | Implemented |
| C-002 | Database Access Review | Detective | Administrative | R-001 | Database Manager | Partial |
| C-003 | Database Activity Logging | Detective | Technical | R-001 | IT Security | Implemented |
| C-004 | Data Backup and Restoration | Corrective | Technical | R-002 | IT Operations | Implemented |
| C-005 | Security Awareness Training | Preventive | Administrative | R-003 | HR | Implemented |
| C-006 | Server Room Access Card | Preventive | Physical | R-004 | Facilities Manager | Implemented |
| C-007 | Vulnerability Management | Preventive | Technical | R-005 | IT Security | Partial |
| C-008 | Incident Response Procedure | Corrective | Administrative | R-006 | Security Manager | Implemented |

These are example records for the fictional SecureShop organization. They do not represent verified implementation evidence.

---

# 10. Control Design vs Operating Effectiveness

This is an important concept for IT audit and GRC.

A control may be properly designed but still fail in practice.

There are two important questions:

1. Is the control designed correctly?
2. Does the control actually operate as intended?

## 10.1 Design Effectiveness

Design effectiveness checks whether a control is appropriately designed to address the identified risk.

### Example

SecureShop has an access control policy.

The policy states that only authorized employees should access customer information.

However, it does not explain:

- Who approves access.
- How access is granted.
- How access is removed.
- How often access is reviewed.

The control may have a design weakness because important responsibilities and procedures are missing.

## 10.2 Operating Effectiveness

Operating effectiveness checks whether the control actually works in practice.

### Example

SecureShop has an access review procedure requiring quarterly reviews.

But the IT team has not performed any reviews for the last two quarters.

The control may be appropriately designed but is not operating effectively.

### Comparison

| Design Effectiveness | Operating Effectiveness |
|---|---|
| Checks control design | Checks actual operation |
| Reviews policies and procedures | Reviews operational records |
| Checks whether the control addresses the risk | Checks whether the control is performed |
| Identifies design gaps | Identifies execution failures |

**Remember:** A policy existing in a folder does not prove that employees follow it.

---

# 11. How Does a GRC Analyst Test a Security Control?

Control testing is the process of checking whether a security control is properly designed and operating as intended.

### Example: Quarterly User Access Review

Control ID: C-002.

Control Objective: Ensure employees have only the access required for their jobs.

Control Frequency: Quarterly.

### Testing Steps

**Step 1: Understand the Control**

Request the access review policy and procedure.

**Step 2: Identify the Population**

Obtain the list of users whose access should be reviewed.

**Step 3: Select Samples**

Select a sample of user accounts according to the audit testing approach.

**Step 4: Request Evidence**

Obtain:

- User access listing.
- Access review report.
- Manager approval.
- Removal records for inappropriate permissions.

**Step 5: Verify the Evidence**

Check whether:

- The review was completed.
- The correct manager approved it.
- Unnecessary permissions were identified.
- Required changes were completed.

**Step 6: Record the Result**

Document whether the control passed, failed or needs improvement.

### Example Testing Result

| Field | Result |
|---|---|
| Control ID | C-002 |
| Control | Quarterly User Access Review |
| Evidence | Access review report |
| Sample Selected | 10 user accounts |
| Exceptions Identified | 2 accounts had unnecessary permissions |
| Result | Needs Improvement |
| Recommendation | Remove unnecessary permissions and investigate the review failure |

The sample figures are illustrative.

---

# 12. What Is Control Evidence?

Control evidence is information that demonstrates whether a control has been implemented and operated.

A GRC analyst must understand the difference between a control description and evidence.

### Example

Control: Backup is performed every day.

Description: The organization performs daily backups.

Evidence:

- Backup job logs.
- Backup completion reports.
- Backup configuration.
- Restoration test report.
- Exception records.

The description tells us what should happen.

The evidence helps us determine what actually happened.

### More Examples

| Control | Evidence |
|---|---|
| MFA | MFA configuration report |
| Access review | Approved access review report |
| Backup | Backup job logs |
| Security training | Attendance and completion records |
| Firewall | Firewall configuration and change records |
| Vulnerability management | Vulnerability scan and remediation reports |
| Incident response | Incident tickets and response records |
| CCTV | Maintenance and inspection records |

**Important:** Evidence should be relevant, reliable, traceable and sufficiently complete for the testing objective.

---

# 13. What Happens When a Control Fails?

Suppose SecureShop has a control requiring quarterly access reviews.

During an audit, the GRC analyst discovers that the reviews were not performed.

This is a control failure.

The organization should:

1. Document the finding.
2. Identify the affected systems and users.
3. Assess the related risk.
4. Identify the root cause.
5. Assign a responsible owner.
6. Create a corrective action.
7. Set a target date.
8. Collect implementation evidence.
9. Retest the control.

### Example

Finding: Quarterly user access reviews were not performed.

Root Cause: No clear responsibility was assigned to the application owner.

Corrective Action: Assign an application owner and introduce a documented quarterly review process.

Evidence Required:

- Updated responsibility matrix.
- Approved access review procedure.
- Completed access review report.
- Evidence of removal of inappropriate access.

We will study findings, root cause analysis and corrective action in greater detail on Day 16 and Day 17.

---

# 14. Mapping Security Controls to ISO 27001:2022 Annex A

ISO/IEC 27001:2022 Annex A contains 93 reference controls.

They are grouped into four categories:

1. Organizational Controls – 37.
2. People Controls – 8.
3. Physical Controls – 14.
4. Technological Controls – 34.

### Examples

| ISO Annex A Reference | Control | Example |
|---|---|---|
| A.5.15 | Access control | Define access rules |
| A.5.18 | Access rights | Review and manage access rights |
| A.6.3 | Information security awareness, education and training | Employee security training |
| A.7.4 | Physical security monitoring | Monitor physical premises |
| A.7.8 | Equipment siting and protection | Protect equipment locations |
| A.8.7 | Protection against malware | Malware protection |
| A.8.8 | Management of technical vulnerabilities | Vulnerability management |
| A.8.13 | Information backup | Maintain backups |
| A.8.15 | Logging | Record relevant activities |
| A.8.16 | Monitoring activities | Monitor systems and networks |
| A.8.20 | Networks security | Protect network infrastructure |
| A.8.24 | Use of cryptography | Apply cryptographic protection |

**Important:** These are reference controls. The organization must determine which controls are necessary based on its risk assessment and other applicable requirements.

A control does not automatically become compliant just because its Annex A reference appears in a register.

---

# 15. Advanced Practical Scenario – One Risk, Multiple Controls

Consider this SecureShop risk:

**Risk ID:** R-001

**Risk:** Unauthorized access to customer information.

**Asset:** Customer Database.

**Threat:** Malicious insider or compromised employee account.

**Vulnerability:** Excessive permissions and insufficient monitoring.

The GRC analyst identifies several controls.

| Control ID | Security Control | Category | Purpose |
|---|---|---|---|
| C-001 | MFA | Preventive | Strengthen authentication |
| C-002 | Least-privilege access | Preventive | Restrict unnecessary access |
| C-003 | Database activity logging | Detective | Record database activities |
| C-004 | Access review | Detective | Identify inappropriate permissions |
| C-005 | Incident response procedure | Corrective | Coordinate response to incidents |
| C-006 | Account disabling procedure | Corrective | Remove inappropriate access |

### Important Observation

One risk may require several controls.

Similarly, one security control may help address multiple risks.

This is why GRC teams maintain relationships between:

- Assets.
- Risks.
- Controls.
- Control owners.
- Evidence.
- Audit findings.

This relationship is called control mapping.

---

# 16. Practical Assignment – Create Your Control Register

Create a new GitHub file.

**File Name:** `Control-Register.md`

Use this structure:

| Control ID | Control Name | Description | Category | Type | Related Risk ID | Owner | Frequency | Evidence |
|---|---|---|---|---|---|---|---|---|
| C-001 | MFA | Strengthens user authentication | Preventive | Technical | R-001 | IT Security | Continuous | MFA report |
| C-002 | Access Review | Reviews user permissions | Detective | Administrative | R-001 | Database Manager | Quarterly | Access review report |
| C-003 | Backup | Protects information against data loss | Corrective | Technical | R-002 | IT Operations | Daily | Backup logs |
| C-004 | CCTV | Monitors physical areas | Detective | Physical | R-004 | Facilities Manager | Continuous | Monitoring records |
| C-005 | Security Training | Educates employees about security threats | Preventive | Administrative | R-003 | HR | Annual | Training records |

These are sample records. Confirm actual frequency and ownership when developing a real organizational register.

### Add These Additional Fields

- Implementation Status.
- Design Effectiveness.
- Operating Effectiveness.
- Testing Method.
- Test Result.
- Last Review Date.
- Next Review Date.
- Improvement Action.
- ISO Annex A Reference.

### Your Assignment

Create at least **15 security controls** for SecureShop.

Requirements:

1. Include preventive controls.
2. Include detective controls.
3. Include corrective controls.
4. Include administrative controls.
5. Include technical controls.
6. Include physical controls.
7. Map each control to a relevant risk.
8. Assign a control owner.
9. Define evidence requirements.
10. Identify how the control will be tested.

Do not simply list security tools. Explain the purpose of every control.

---

# 17. Day 09 Knowledge Check

Answer these questions without referring to the notes.

1. What is a security control?
2. What is the purpose of a preventive control?
3. Give five examples of detective controls.
4. What is the purpose of a corrective control?
5. What is the difference between administrative and technical controls?
6. Is CCTV a physical or technical control?
7. What is a Control Register?
8. Who is a Control Owner?
9. What is design effectiveness?
10. What is operating effectiveness?
11. Why is evidence important in control testing?
12. Can one risk have multiple controls?
13. Can one control address multiple risks?
14. What is a control failure?
15. What is the difference between control implementation and control effectiveness?
16. How many Annex A controls are included in ISO/IEC 27001:2022?
17. Name the four Annex A control categories.
18. What is the difference between a control owner and a risk owner?

---

# 18. Day 09 – Practical Submission Checklist

Before completing today's lesson, verify that you have:

- [ ] Created `Day-09-Security-Controls-and-Control-Register.md`.
- [ ] Created `Control-Register.md`.
- [ ] Documented at least 15 security controls.
- [ ] Classified controls as preventive, detective or corrective.
- [ ] Classified controls as administrative, technical or physical.
- [ ] Mapped controls to risk IDs.
- [ ] Assigned control owners.
- [ ] Defined evidence requirements.
- [ ] Added testing methods.
- [ ] Recorded control effectiveness fields.
- [ ] Completed the knowledge check.

---

# DAY 09 – COMPLETION

**Today's Topic:** Security Controls.

**Main Practical Document:** Control Register.

**Main Skills Developed:**

- Security control classification.
- Control ownership.
- Risk-to-control mapping.
- Evidence identification.
- Design effectiveness.
- Operating effectiveness.
- Control testing.
- ISO 27001 Annex A mapping.

### NEXT: DAY 10 – ISO/IEC 27001:2022 & ISMS FUNDAMENTALS

You will learn:

1. What ISO is.
2. What ISO/IEC 27001 means.
3. What an ISMS is.
4. Why organizations implement an ISMS.
5. The difference between ISO 27001 and ISO 27002.
6. How GRC teams use ISO standards.
7. How to create an ISO Control Mapping document.

**Professional Reminder:** A GRC analyst should never conclude that a control is effective simply because it exists in a policy or spreadsheet. Always understand the control, examine evidence and verify its operation.
