# DAY 19 – BUSINESS CONTINUITY, BIA, RTO & RPO

**Domain:** Governance, Risk Management & Compliance  
**Organization:** SecureShop – Fictional E-commerce Company  
**Role:** GRC Analyst / Business Continuity Analyst

**Today's Goal:** Understand Business Continuity Management (BCM), conduct a Business Impact Analysis (BIA), identify critical business functions and define RTO, RPO and recovery requirements.

---

# 1. WHAT IS BUSINESS CONTINUITY?

Business Continuity is an organization's ability to continue delivering important products and services during and after a disruption.

A disruption is an unexpected event that affects normal business operations.

### Examples of Disruptions

- Cyberattacks.
- Ransomware incidents.
- Cloud service outages.
- Power failures.
- Natural disasters.
- Hardware failures.
- Internet connectivity problems.
- Supplier service failures.
- Human errors.
- Data corruption.

### Example – SecureShop

SecureShop operates an online shopping platform.

Customers use its website to:

1. Browse products.
2. Add products to their carts.
3. Place orders.
4. Make payments.
5. Track deliveries.

Now imagine that the cloud infrastructure hosting the website becomes unavailable.

Customers cannot access the website.

Orders stop.

Revenue may be lost.

Customer complaints may increase.

The organization needs a plan to restore its critical operations.

This is where Business Continuity Management becomes important.

**Remember:** Business continuity focuses on keeping important business activities running or restoring them within acceptable time limits.

---

# 2. WHAT IS BUSINESS CONTINUITY MANAGEMENT (BCM)?

Business Continuity Management is a management process used to prepare for, respond to and recover from disruptions.

It involves:

- Identifying critical business activities.
- Understanding disruption impacts.
- Assessing continuity risks.
- Establishing recovery strategies.
- Preparing continuity plans.
- Assigning responsibilities.
- Testing recovery arrangements.
- Improving plans after exercises and incidents.

### BCM Lifecycle

```text
UNDERSTAND THE ORGANIZATION
           |
           v
   IDENTIFY CRITICAL ACTIVITIES
           |
           v
   BUSINESS IMPACT ANALYSIS
           |
           v
   IDENTIFY CONTINUITY RISKS
           |
           v
   SELECT RECOVERY STRATEGIES
           |
           v
   PREPARE CONTINUITY PLANS
           |
           v
    TEST AND EXERCISE PLANS
           |
           v
      REVIEW AND IMPROVE
           |
           +----------> REPEAT
```

### Why Does a GRC Analyst Need BCM Knowledge?

A GRC analyst helps the organization:

- Identify business continuity risks.
- Understand business impact.
- Review recovery requirements.
- Maintain risk and continuity registers.
- Check whether recovery plans exist.
- Review test evidence.
- Monitor improvement actions.

---

# 3. WHAT IS A BUSINESS IMPACT ANALYSIS (BIA)?

Business Impact Analysis (BIA) is a process used to identify critical business activities and understand how disruptions affect the organization over time.

It helps management determine:

- Which activities are most important?
- What happens if an activity stops?
- How quickly must it recover?
- How much data loss is acceptable?
- What resources are needed for recovery?

### Simple Example

SecureShop has five business functions:

1. Online order processing.
2. Payment processing.
3. Warehouse operations.
4. Customer support.
5. Human resources.

Suppose the online order processing system becomes unavailable.

Possible impacts:

- Customers cannot place orders.
- Revenue is interrupted.
- Customer satisfaction decreases.
- Employees cannot process orders.
- Delivery schedules may be affected.

The BIA helps determine how serious these impacts become as the disruption continues.

---

# 4. WHAT IS A BUSINESS FUNCTION?

A business function is an activity or process that an organization performs to achieve its business objectives.

### SecureShop Business Functions

| Business Function | Purpose |
|---|---|
| Online Order Processing | Accept and manage customer orders |
| Payment Processing | Complete customer transactions |
| Warehouse Operations | Manage inventory and packing |
| Delivery Coordination | Arrange product delivery |
| Customer Support | Handle customer queries |
| Human Resources | Manage employees |
| Finance | Manage financial records |
| IT Operations | Maintain technology services |

Not every business function has the same recovery priority.

For example, online order processing may need to recover sooner than an internal office reporting application.

---

# 5. WHAT IS A CRITICAL BUSINESS FUNCTION?

A critical business function is an activity whose disruption could seriously affect the organization's operations or objectives.

### Example

For SecureShop:

**Critical:**

- Online order processing.
- Payment integration.
- Cloud infrastructure.
- Inventory management.

**Important but potentially less time-critical:**

- Internal employee training portal.
- Non-essential reporting application.
- General administrative document storage.

The classification must be based on business impact and management decisions.

### Factors Used to Identify Criticality

1. Revenue impact.
2. Customer impact.
3. Legal or contractual obligations.
4. Operational dependency.
5. Safety considerations where relevant.
6. Reputational impact.
7. Recovery complexity.
8. Availability of alternatives.

---

# 6. WHAT IS MTPD?

MTPD stands for Maximum Tolerable Period of Disruption.

It is the maximum period for which an activity can be disrupted before the resulting impact becomes unacceptable to the organization.

### Example

SecureShop's payment processing function becomes unavailable.

Management determines that disruption beyond two hours would create unacceptable business consequences.

Therefore:

**MTPD = 2 hours**

This is an illustrative management decision.

### Understand It Simply

MTPD answers:

"How long can the business tolerate this activity being unavailable before the consequences become unacceptable?"

MTPD is not the same as RTO.

---

# 7. WHAT IS RTO?

RTO stands for Recovery Time Objective.

It is the target time within which a business activity or system must be restored after a disruption.

### Example

SecureShop's payment processing system has:

- MTPD = 2 hours.
- RTO = 30 minutes.

This means the organization wants to restore the payment processing function within 30 minutes.

Why?

Because management wants the activity restored well before disruption reaches the maximum tolerable limit.

### RTO Example

| Business Function | RTO |
|---|---|
| Payment Processing | 30 minutes |
| Online Order Processing | 1 hour |
| Inventory Management | 4 hours |
| Customer Support | 8 hours |
| HR Reporting | 24 hours |

These are illustrative targets, not universal requirements.

**Remember:** RTO is a recovery target, not a guarantee that recovery will always be achieved.

---

# 8. WHAT IS RPO?

RPO stands for Recovery Point Objective.

It defines the maximum targeted amount of data loss measured in time that the organization can tolerate following a disruption.

### Example

SecureShop's order database has:

**RPO = 15 minutes**

This means the organization aims to recover data to a point no more than 15 minutes before the disruption.

Suppose the system fails at 10:00 AM.

The recovery target is to restore data from a point at or after 9:45 AM.

This limits the targeted data loss to 15 minutes.

### More Examples

| System | RPO |
|---|---|
| Payment Transaction Records | Near-zero or real-time target |
| Customer Order Database | 15 minutes |
| Inventory Database | 1 hour |
| Employee Training Records | 24 hours |

The appropriate RPO depends on business requirements and technical feasibility.

**Important:** An RPO does not automatically mean backups run at exactly that interval. The organization must design and test backup or replication arrangements capable of meeting the recovery requirement.

---

# 9. DIFFERENCE BETWEEN MTPD, RTO AND RPO

These three terms are extremely important in GRC and business continuity.

| Term | Meaning | Main Question |
|---|---|---|
| MTPD | Maximum tolerable disruption period | How long can we tolerate the disruption? |
| RTO | Recovery time objective | How quickly must we restore the activity? |
| RPO | Recovery point objective | How much data loss can we tolerate, measured in time? |

### SecureShop Example

Payment Processing:

- MTPD = 2 hours.
- RTO = 30 minutes.
- RPO = Near-real-time recovery target.

Interpretation:

The organization cannot tolerate the payment service being unavailable for too long.

It aims to restore the service within 30 minutes.

It also wants to limit the loss of recent transaction data.

### Important Relationship

The RTO should be set within the MTPD.

The RPO is a separate data recovery requirement.

An organization must confirm that its technical and operational recovery capabilities can meet these targets.

---

# 10. WHAT IS A BUSINESS IMPACT ANALYSIS REGISTER?

A BIA Register records the organization's business functions, disruption impacts and recovery requirements.

Create this GitHub file:

`Business-Impact-Analysis-Register.md`

### SECURESHOP – BUSINESS IMPACT ANALYSIS

| BIA ID | Business Function | Impact of Disruption | Criticality | MTPD | RTO | RPO |
|---|---|---|---|---|---|---|
| BIA-001 | Payment Processing | Transaction interruption | Critical | 2 hours | 30 min | Near-real-time target |
| BIA-002 | Order Processing | Orders cannot be placed | Critical | 4 hours | 1 hour | 15 min |
| BIA-003 | Inventory Management | Stock records unavailable | High | 12 hours | 4 hours | 1 hour |
| BIA-004 | Customer Support | Customer queries delayed | High | 24 hours | 8 hours | 4 hours |
| BIA-005 | HR Reporting | Internal reporting delayed | Medium | 72 hours | 24 hours | 24 hours |

These values are fictional training examples.

### Additional Professional Fields

Include:

- Business function owner.
- Supporting applications.
- Critical information assets.
- Internal dependencies.
- External dependencies.
- People required.
- Facilities required.
- Financial impact.
- Customer impact.
- Regulatory or contractual impact.
- Manual workaround.
- Recovery resources.
- Recovery strategy.
- Review date.
- Management approval.

---

# 11. WHAT ARE BUSINESS IMPACT CATEGORIES?

During a BIA, the analyst should evaluate several types of impact.

## 11.1 Financial Impact

Financial losses caused by disruption.

Example:

SecureShop cannot process customer orders, resulting in lost sales.

## 11.2 Operational Impact

Business activities cannot be performed normally.

Example:

Warehouse employees cannot retrieve updated inventory information.

## 11.3 Customer Impact

Customers experience service interruptions.

Example:

Customers cannot track their orders.

## 11.4 Reputational Impact

The organization may lose customer trust.

Example:

Repeated service outages may damage SecureShop's reputation.

## 11.5 Legal and Contractual Impact

The organization may fail to meet relevant legal or contractual obligations.

Example:

A critical service disruption prevents the organization from meeting an applicable contractual service commitment.

### BIA Assessment Example

Suppose SecureShop's payment processing service is unavailable.

| Impact Category | Possible Consequence |
|---|---|
| Financial | Lost transaction revenue |
| Operational | Payment processing stops |
| Customer | Customers cannot complete purchases |
| Reputation | Customer confidence decreases |
| Contractual | Service commitments may be affected |

A BIA should record the relevant consequences over time, not simply assign one generic impact label.

---

# 12. WHAT IS BUSINESS CONTINUITY STRATEGY?

A Business Continuity Strategy explains how an organization will maintain or restore critical business functions during disruption.

### Examples

## 1. Alternate Infrastructure

Maintain an alternate environment for important services.

Example:

SecureShop has an approved recovery environment that can host critical applications if the primary environment fails.

## 2. Data Replication

Maintain copies of important data in another suitable environment.

Example:

Critical order information is replicated to a recovery environment.

## 3. Manual Workaround

Perform an essential business activity manually for a limited period.

Example:

If the inventory application is unavailable, authorized warehouse staff use a controlled temporary recordkeeping process.

## 4. Alternate Communication

Use another communication method if the primary platform fails.

Example:

The organization uses an approved backup communication channel during an email outage.

## 5. Alternate Workplace

Allow critical employees to work from another suitable location.

Example:

Customer support staff work from an alternate approved location if the main office is unavailable.

### Important

A continuity strategy should be selected according to business requirements, cost, risk and feasibility.

---

# 13. WHAT IS DISASTER RECOVERY?

Disaster Recovery (DR) focuses on restoring IT systems, infrastructure, applications and data after a disruptive event.

### Example

SecureShop's cloud infrastructure becomes unavailable.

The disaster recovery team may:

1. Activate the recovery procedure.
2. Assess the infrastructure failure.
3. Restore systems in an alternate environment.
4. Recover required data.
5. Validate application functionality.
6. Confirm business owner acceptance.
7. Return to normal operations when appropriate.

### BCM vs DR

| Business Continuity | Disaster Recovery |
|---|---|
| Focuses on continuing critical business activities | Focuses on restoring technology and systems |
| Includes people, processes, facilities and technology | Primarily focuses on IT recovery |
| May include manual workarounds | Includes system and data restoration |
| Covers wider business operations | Supports business continuity |

**Remember:** Disaster recovery is an important part of business continuity, but business continuity is broader.

---

# 14. WHAT IS A BUSINESS CONTINUITY PLAN (BCP)?

A Business Continuity Plan documents how an organization will respond to and continue critical business activities during disruption.

A BCP may contain:

1. Purpose and scope.
2. Activation criteria.
3. Emergency contacts.
4. Roles and responsibilities.
5. Critical business functions.
6. Communication arrangements.
7. Recovery priorities.
8. Alternative working arrangements.
9. Manual workarounds.
10. Recovery procedures.
11. Escalation arrangements.
12. Plan testing and review.

### Example – SecureShop

If the main cloud environment fails:

- IT Operations assesses the disruption.
- The incident management team coordinates the response.
- Management determines whether continuity arrangements must be activated.
- The recovery team restores critical services.
- Business owners verify that the services are usable.
- Customer communication is coordinated through approved channels.

---

# 15. WHAT IS A BUSINESS CONTINUITY TEST?

A continuity plan should not remain only a document.

It should be tested to determine whether it works.

### Types of Tests

## 1. Document Review

Review the continuity plan for accuracy and completeness.

## 2. Tabletop Exercise

Participants discuss a simulated disruption and explain their responsibilities.

Example:

"What would SecureShop do if its cloud provider became unavailable?"

## 3. Walkthrough Exercise

Relevant employees walk through the recovery procedure step by step.

## 4. Technical Recovery Test

The technical team tests whether systems and data can actually be recovered.

## 5. Full Exercise

A more comprehensive exercise simulates a disruption and tests multiple parts of the continuity arrangement.

### Evidence an Auditor May Request

- Approved BCP.
- DR plan.
- Exercise schedule.
- Test scenario.
- Attendance records.
- Test results.
- Identified gaps.
- Corrective actions.
- Retest evidence.

**Important:** A plan existing does not prove that recovery will succeed. Testing provides evidence about recovery capability.

---

# 16. PRACTICAL CASE STUDY – SECURESHOP CLOUD OUTAGE

You are a GRC Analyst at SecureShop.

The organization depends on cloud infrastructure for:

- Website hosting.
- Customer database.
- Order management.
- Inventory application.

A cloud service disruption affects several business functions.

### Your Assessment

**Business Function:** Online Order Processing

**MTPD:** 4 hours

**RTO:** 1 hour

**RPO:** 15 minutes

### Questions

1. Which business functions are affected?
2. Which applications are unavailable?
3. What is the customer impact?
4. What is the financial impact?
5. Which employees are needed for recovery?
6. Which vendors must be contacted?
7. What alternate arrangements exist?
8. Can the system recover within the RTO?
9. Can the organization recover data within the RPO?
10. What evidence demonstrates that recovery is possible?

### Example Recovery Strategy

- Activate the approved cloud recovery arrangement.
- Restore critical application services.
- Recover data from an appropriate recovery point.
- Validate order records.
- Obtain business owner confirmation.
- Resume normal order processing.

This is a proposed training strategy, not a claim that SecureShop has implemented it.

---

# 17. BIA VS RISK ASSESSMENT

These two activities are related but have different purposes.

### Risk Assessment

Identifies and evaluates risks that may affect information security and business objectives.

Example:

A cloud misconfiguration may expose customer information.

### Business Impact Analysis

Evaluates the consequences of disruption to business activities over time and identifies recovery requirements.

Example:

If the cloud platform becomes unavailable, order processing must be restored within one hour.

### Comparison

| Area | Risk Assessment | BIA |
|---|---|---|
| Main purpose | Understand risks | Understand disruption impacts |
| Focus | Threats, vulnerabilities and risks | Business functions and recovery |
| Output | Risk Register | BIA Register |
| Main question | What could go wrong? | What happens if this activity stops? |
| Example | Unauthorized cloud access | Cloud outage affecting order processing |

An organization may use both activities to develop effective continuity and recovery strategies.

---

# 18. ISO AND BUSINESS CONTINUITY CONNECTION

Important references include:

| Standard / Reference | Relevance |
|---|---|
| ISO/IEC 27001:2022 Clause 6.1 | Risks and opportunities |
| ISO/IEC 27001:2022 Clause 8.1 | Operational planning and control |
| ISO/IEC 27001 Annex A 5.29 | Information security during disruption |
| ISO/IEC 27001 Annex A 5.30 | ICT readiness for business continuity |
| ISO/IEC 27001 Annex A 8.13 | Information backup |
| ISO 22301 | Business continuity management systems |
| ISO 22317 | Guidance for business impact analysis |

### Important Difference

ISO/IEC 27001 is an information security management system standard.

ISO 22301 specifies requirements for a business continuity management system.

ISO 22317 provides guidance for conducting a BIA.

---

# 19. DAY 19 – GITHUB PRACTICAL DELIVERABLES

Create these files in your GRC repository.

**01. Business Impact Analysis Register**

`Business-Impact-Analysis-Register.md`

**02. Critical Business Functions Register**

`Critical-Business-Functions.md`

**03. RTO and RPO Register**

`RTO-RPO-Register.md`

**04. Business Continuity Plan**

`Business-Continuity-Plan.md`

**05. Disaster Recovery Plan**

`Disaster-Recovery-Plan.md`

**06. Business Continuity Testing Register**

`BCP-Testing-Register.md`

**07. Recovery Strategy Register**

`Recovery-Strategy-Register.md`

**08. Business Continuity Risk Register**

`Business-Continuity-Risk-Register.md`

### Recommended Practical Order

First complete:

1. `Business-Impact-Analysis-Register.md`
2. `RTO-RPO-Register.md`
3. `Business-Continuity-Plan.md`
4. `BCP-Testing-Register.md`

---

# 20. DAY 19 – KNOWLEDGE CHECK

Answer independently.

1. What is Business Continuity?
2. What is Business Continuity Management?
3. What is a business disruption?
4. What is a critical business function?
5. What is a Business Impact Analysis?
6. What is MTPD?
7. What is RTO?
8. What is RPO?
9. Differentiate MTPD and RTO.
10. Differentiate RTO and RPO.
11. What is a BIA Register?
12. What are business impact categories?
13. What is a Business Continuity Strategy?
14. What is Disaster Recovery?
15. Differentiate BCM and DR.
16. What is a Business Continuity Plan?
17. What is a tabletop exercise?
18. Why should recovery procedures be tested?
19. Differentiate BIA and Risk Assessment.
20. Which ISO 27001 Annex A controls address disruption and ICT readiness?

---

# 21. DAY 19 – PRACTICAL ASSIGNMENT

### Your Role

You are a GRC Analyst at SecureShop.

The company depends on its online shopping platform for daily business operations.

Prepare a Business Impact Analysis.

### Your Tasks

**Task 1 – Identify Business Functions**

List at least 10 business functions.

**Task 2 – Identify Dependencies**

For each function, identify:

- Applications.
- Information assets.
- Employees.
- Vendors.
- Facilities.

**Task 3 – Assess Business Impact**

Evaluate:

- Financial impact.
- Operational impact.
- Customer impact.
- Reputational impact.
- Legal or contractual impact.

**Task 4 – Define Recovery Requirements**

Assign illustrative MTPD, RTO and RPO targets with clear business justifications.

**Task 5 – Define Recovery Strategies**

Explain how each critical business function could continue or recover.

**Task 6 – Create a BCP Testing Register**

Include:

- Test ID.
- Business function.
- Test scenario.
- Test type.
- Planned date.
- Responsible owner.
- Expected result.
- Actual result.
- Evidence reference.
- Gaps identified.
- Corrective action.

**Task 7 – Identify Improvement Actions**

Record weaknesses that require attention.

### Expected Professional Output

Your final BIA should contain:

- Business function inventory.
- Process owner.
- Criticality assessment.
- Impact analysis.
- Dependencies.
- MTPD.
- RTO.
- RPO.
- Recovery strategy.
- Required resources.
- Approval status.
- Review date.

---

# 22. DAY 19 – COMPLETION CHECKLIST

- [ ] Understand Business Continuity.
- [ ] Understand BCM.
- [ ] Learn Business Impact Analysis.
- [ ] Identify critical business functions.
- [ ] Understand MTPD.
- [ ] Understand RTO.
- [ ] Understand RPO.
- [ ] Create a BIA Register.
- [ ] Understand business impact categories.
- [ ] Learn recovery strategies.
- [ ] Understand Disaster Recovery.
- [ ] Prepare a Business Continuity Plan.
- [ ] Learn continuity testing.
- [ ] Complete the SecureShop assignment.

---

# DAY 19 – COMPLETED

**Topic:** Business Continuity, BIA, RTO & RPO.

**Practical Skills Developed:**

- Business Impact Analysis.
- Critical Business Function Identification.
- Business Dependency Mapping.
- MTPD Assessment.
- RTO and RPO Definition.
- Business Continuity Planning.
- Disaster Recovery Planning.
- Recovery Strategy Development.
- Continuity Testing.
- Recovery Evidence Review.

### NEXT: DAY 20 – GRC REPORTING, KRI, KPI & MANAGEMENT REVIEW

You will learn:

- What is GRC reporting?
- Difference between KPI and KRI.
- Risk dashboard development.
- Risk treatment monitoring.
- Audit finding metrics.
- CAPA monitoring.
- Compliance reporting.
- Management review.
- Executive reporting.
- GRC performance measurement.

**Professional Reminder:** A business continuity plan is not successful merely because it exists. The organization must establish realistic recovery targets, allocate resources and test whether its recovery arrangements can meet business requirements.
