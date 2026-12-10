# Cybersecurity Engineer II, Identity and Access Management (Banner Health): Career Lesson Plan

**Job posting:** [cybersecurity-engineer-ii-iam-banner-health.md](../jobs/cybersecurity-engineer-ii-iam-banner-health.md)

*Prepared December 10, 2026 · Requisition R4460804 · IT Identity Access Mgmt – Corporate · Remote (approved states)*

---

## How to use this plan

This is a 12-week course for an experienced security or IAM engineer targeting Banner Health's **Cybersecurity Engineer II** role on the enterprise **Identity and Access Management (IAM)** team. It's a **senior technical** role: you'll own architecture, implementation and maturity of an enterprise **identity governance (IGA)** platform, preferably SailPoint, in a large multi-state health system.

**Career ladder note:** this role is a good "next rung" after an entry-level IAM job such as an IAM Engineer I. The entry role operates identity tools; this role **designs, builds, automates and leads** them.

| The role at a glance | |
| --- | --- |
| Employer | Banner Health (Phoenix-based, multi-state nonprofit health system) |
| Title | Cybersecurity Engineer II (IAM) |
| Work model | **Remote**, Monday–Friday business hours, **only if you live in one of the approved states** listed in the posting (Arizona is included); variable hours and after-hours notifications may be required |
| Pay | **$41.73 – $69.55 an hour** base (about **$86,800 – $144,700 a year** at 40 hours), plus total rewards |
| Minimum | Strong business, security or CS knowledge (typically a bachelor's); **4–6 years of enterprise-scale security engineering** (preferably healthcare); **1–3 years in a healthcare environment** or equivalent combination; automation, coding and scripting; vendor selection; full solution lifecycle; HIPAA, HITECH, PCI, SOX; NIST, MITRE ATT&CK; mentoring |
| IAM specifics | Feature development and deployment, **access certifications, provisioning, role modeling, workflows and automation**; **Git, Java, JavaScript, PowerShell, SQL**, Agile; **SailPoint IdentityIQ or IdentityNow** (or similar) |
| Preferred | **Two or more** of: SSCP, HCISPP, Security+, CISSP-ISSEP, CEH, SANS GIAC, CISA; 3+ years as sysadmin, security operations or IT ops, or 3+ years in healthcare risk/GRC; 3+ years in healthcare |

**By the end you will be able to:**

1. Explain enterprise identity governance in a health system: joiners, movers, leavers, certifications, roles and integrations.
2. Show hands-on IGA engineering: connectors, provisioning workflows, role models and certification campaigns.
3. Write code and automation in the languages the posting names.
4. Speak to HIPAA and healthcare-specific identity challenges.
5. Prepare for senior engineering interviews, including design and leadership.
6. Evaluate the offer and remote eligibility.

> **Recruiter truth #1:** The posting asks for both **healthcare experience** and **senior IAM engineering**. If you have IAM depth but no healthcare background, the "equivalent combination" clause is your opening. Show you understand clinical workflows and HIPAA. If you have healthcare IT but little IAM, this role is probably one step too far for now.

---

## Module 1: Decode the posting

The job is to **lead the enterprise IAM/IGA platform**: architect it, deploy features, integrate business systems, automate provisioning, run access certifications, build role models, upgrade the platform, mentor junior engineers, and raise its maturity across a large health system.

| Posting area | What it really means | Evidence the panel wants |
| --- | --- | --- |
| Plan, architect, implement and advance the Enterprise IAM Platform | You shape the platform's roadmap and design, not just run tickets | A platform design or roadmap you led |
| Feature development and deployment | Build new capabilities (connectors, workflows, forms, rules) and release them safely | Features you've built in an IGA product |
| **Access certifications** | Design and run access review campaigns; improve their quality and reduce reviewer fatigue | Certification programs you've run, with completion rates |
| **Provisioning** | Automate account creation, changes and removal across many systems | Number of connected applications; automation rate |
| **Role modeling** | Design roles (e.g., by job code and department) so new staff get the right access automatically | A role model you designed or cleaned up |
| **Workflows and automation** | Approval workflows, lifecycle events, self-service requests | Workflows you built; manual effort removed |
| Integrations with business systems | Connect the IGA platform to HR, directories, EHR, ERP, cloud apps | Integrations you've led |
| Platform upgrades | Plan and run version upgrades with testing and rollback | Upgrades you've led |
| Git, Java, JavaScript, PowerShell, SQL, Agile | Real development work: rules, connectors, scripts, queries, version control, sprints | Code you've written |
| Mentor junior engineers; go-to technical resource | Senior leadership without managing people | People you've mentored |
| Broader cybersecurity engineering duties | Secure configurations, assessments, policies, technical project leadership, change management, root-cause analysis | Security engineering beyond IAM |

**Healthcare identity context:**

- **Clinical access is urgent.** A nurse or physician who can't log in on their first shift affects patient care, so provisioning speed matters.
- **Movers are common.** Staff move between departments, facilities and roles. Old access that isn't removed creates HIPAA risk.
- **Many identity types:** employees, contracted clinicians, students, residents, vendors, and non-human accounts for medical devices and integrations.
- **The electronic health record (EHR)** is usually the most sensitive and complex application to provision. **Ask which EHR and how it's integrated.**
- **Shared workstations and fast sign-in** (badge tap, single sign-on) are common in clinical areas.
- **HIPAA** requires access controls, audit controls and minimum-necessary access, which is what IGA certifications and role models help prove.

**About SailPoint names:** SailPoint's two main products are **IdentityIQ** (typically self-hosted) and its SaaS platform, originally called **IdentityNow** and since rebranded under SailPoint's Identity Security Cloud name. Knowing both names shows you're current.

**Activity (45 minutes):** For each row, write one example with numbers. Mark gaps for Module 3.

---

## Module 2: Self-assessment

**Scale:** 0 = none · 1 = studied or lab · 2 = done with support · 3 = done independently · 4 = led it or taught others

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Enterprise security engineering (4–6 years) | Required | | |
| Healthcare environment (1–3 years or equivalent) | Required | | |
| IGA platform administration and engineering | Critical | | |
| SailPoint IdentityIQ / IdentityNow (or Saviynt, Entra ID Governance, etc.) | Critical | | |
| Connectors and integrations (AD, LDAP, JDBC, REST/SCIM, HR) | Critical | | |
| Provisioning and lifecycle automation | Critical | | |
| Access certifications | Critical | | |
| Role modeling / role mining | High | | |
| Workflows | High | | |
| Java (and IGA rule languages) | High | | |
| JavaScript | Medium | | |
| PowerShell | High | | |
| SQL | High | | |
| Git and Agile | High | | |
| Platform upgrades and release management | High | | |
| HIPAA, HITECH, PCI, SOX | High | | |
| NIST, MITRE ATT&CK, broader security tools | Medium | | |
| Vendor selection and requirements | Medium | | |
| Mentoring | High | | |
| Remote state eligibility | Required | Yes / No | |

---

## Module 3: IGA engineering lab (weeks 1–8)

SailPoint isn't freely available for home labs, but you can learn and demonstrate the same engineering patterns with open-source and trial tools. If you already work with SailPoint, use this time to document your real (sanitized) accomplishments instead.

**Tools:** an open-source IGA platform such as **midPoint** (Evolveum), or **Microsoft Entra ID Governance** in a trial tenant; Active Directory in a VM; a PostgreSQL or SQL Server database acting as an "HR system" and a "clinical app"; Git; Java; PowerShell; a SCIM test app.

**Scenario:** *"Desert Valley Health" (fictional) has 5 hospitals, 8 job families (RN, physician, pharmacist, registration, IT, finance, HR, contractor) and 6 applications (AD, email, EHR-like app, pharmacy app, finance app, HR self-service).*

| Week | Build | Proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | **Authoritative source:** an HR database table with 200 made-up workers (job code, department, facility, status, start/end dates); connect it to the IGA tool | HR integration | Connector configuration |
| 2 | **Target connectors:** AD (LDAP), a database app (JDBC) and a SCIM app; aggregate accounts and correlate them to identities | Connectors, correlation | Correlation report |
| 3 | **Joiner-mover-leaver automation:** provisioning on hire, access changes on department transfer, disable on termination; test with HR changes | Lifecycle automation | Test results |
| 4 | **Role model:** birthright roles per facility; business roles per job family (e.g., "ED Nurse – Hospital A"); map to application entitlements; document a role naming standard | Role modeling | Role catalog |
| 5 | **Access requests and workflows:** self-service request with manager and app-owner approval; a separation-of-duties rule (e.g., can't both create and approve vendor payments) | Workflows, SoD | Workflow diagram |
| 6 | **Certification campaign:** manager certification for one department; track completion; revoke access on reject; measure reviewer decisions | Access certifications | Campaign report |
| 7 | **Code and automation:** a Java or rule-language customization (e.g., a custom attribute calculation); a PowerShell script that reconciles AD against HR; SQL reports for orphan and dormant accounts; everything in Git with a README | Coding, Git, SQL | GitHub repo |
| 8 | **Upgrade and operations plan:** a mock platform upgrade plan (test environments, regression tests, rollback, communication) and a one-page IAM maturity roadmap | Upgrades, strategy | Upgrade plan + roadmap |
| Stretch | Non-human identity governance: inventory service accounts, assign owners, certify them | NHI governance | Inventory + policy |

> **Recruiter truth #2:** For senior IAM roles, interviewers often ask, "How did you reduce reviewer fatigue in certifications?" or "How did you design roles without creating role explosion?" Your lab's role catalog and campaign report give you concrete answers.

---

## Module 4: Certifications

The posting prefers **two or more** from a list. Choose based on your gaps:

| Certification | Fits | Notes |
| --- | --- | --- |
| CompTIA Security+ | Easiest from the list | Security+ V8 launched November 2026; V7 English retires June 2027 |
| ISC2 SSCP | Security operations and administration | Requires 1 year of experience |
| **HCISPP** (ISC2) | **Healthcare security and privacy** | Strong signal for the healthcare requirement |
| CISA (ISACA) | Audit and controls, which pairs well with access certifications | Requires experience |
| CISSP / CISSP-ISSEP | Senior security leadership and engineering | Requires 5 years of experience |
| SANS GIAC | Technical depth | Expensive; choose a relevant track |
| CEH | Offensive security knowledge | Less relevant to IAM, but on the list |
| **SailPoint certifications** (not on the list, but valuable) | Product expertise | Check SailPoint's current certification paths for IdentityIQ and its cloud platform |

**Recommended combination for most IAM candidates:** **HCISPP + Security+ or CISSP**, plus a SailPoint certification.

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Worked with SailPoint | Led SailPoint IdentityIQ engineering for 45,000 identities across 120 connected applications |
| Did provisioning | Automated joiner-mover-leaver for 30 applications, cutting new-hire access time from 3 days to 2 hours |
| Ran certifications | Ran quarterly certifications for 8,000 reviewers; raised completion to 98% and reduced line items 40% with risk-based scoping |
| Built roles | Designed 300 business roles by job code and facility; covered 85% of birthright access automatically |
| Wrote code | Built custom Java rules and a REST connector; maintained all IAM code in Git with peer review |
| Did upgrades | Led an IdentityIQ major version upgrade with full regression testing and zero production downtime |
| Healthcare work | Integrated EHR provisioning with HR job codes, reducing clinician access tickets by 50% |
| Mentored | Mentored 4 junior IAM engineers; created onboarding docs and coding standards |

**Before applying:**

- [ ] You live in one of the approved remote states
- [ ] Years of security engineering and healthcare experience clearly shown (or the equivalent combination explained)
- [ ] IAM specifics prominent: certifications, provisioning, roles, workflows, connectors, upgrades
- [ ] Languages and tools listed: Git, Java, JavaScript, PowerShell, SQL, Agile
- [ ] Two certifications from the preferred list earned or in progress

---

## Module 6: Interview prep

Expect a recruiter screen, a hiring manager interview, a technical interview (possibly with a design or coding exercise) and a team or behavioral interview. Confirm the format with the recruiter.

**IAM engineering questions:**

1. Walk us through how you'd design joiner-mover-leaver automation for a health system with many facilities.
2. How do you approach role modeling without causing role explosion?
3. How do you reduce reviewer fatigue in access certifications?
4. How do you build or troubleshoot a connector to an application with no standard API?
5. Describe a platform upgrade you led. How did you test it?
6. How do you handle identity correlation when HR data is messy?
7. How do you govern contractors, students and residents differently from employees?
8. How would you bring service accounts and other non-human identities under governance?
9. How do you use Git and Agile in IAM engineering?
10. What SQL would you write to find orphaned or dormant accounts?

**Healthcare and compliance questions:**

1. How does IAM support HIPAA's access control and audit requirements?
2. How do you balance speed of clinical access with security?
3. How do you handle emergency ("break-glass") access to patient records?
4. What makes EHR provisioning difficult?

**Leadership and behavioral (STAR, 2 minutes each):** leading a platform initiative; influencing app owners to integrate; mentoring an engineer; handling an outage or failed release; simplifying a complex process; delivering on an aggressive goal; disagreeing with an architect or manager.

**Questions to ask:**

- Which IGA platform and version is in place today, and what's next on the roadmap?
- How many identities and connected applications does the platform manage?
- Which EHR is used, and how is it provisioned today?
- What's the biggest pain point: provisioning speed, certifications, roles or something else?
- How is the team structured, and who would I mentor?

---

## Module 7: Offer stage

1. **Pay:** $41.73 – $69.55 an hour base (about $86.8K – $144.7K a year). With deep SailPoint experience, healthcare background and senior leadership, ask for the upper part of the range and give specific reasons.
2. **Remote eligibility:** confirm your state is approved and ask what happens if you move.
3. **On-call:** ask about after-hours expectations and any on-call pay.
4. **Total rewards:** retirement, health, PTO and education support for certifications.
5. **Background check:** expect standard healthcare background checks.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; confirm state eligibility | Gap table |
| 2 | Lab weeks 1–2 (HR source, connectors); resume rewrite | Connectors; resume v1 |
| 3 | Lab week 3 (JML automation); **apply** | Application submitted |
| 4 | Lab week 4 (role model) | Role catalog |
| 5 | Lab week 5 (workflows, SoD) | Workflow diagram |
| 6 | Lab week 6 (certification campaign) | Campaign report |
| 7 | Lab week 7 (code, Git, SQL) | GitHub repo |
| 8 | Lab week 8 (upgrade plan, roadmap); HCISPP study | Upgrade plan; roadmap |
| 9 | IAM engineering questions out loud | Recorded answers |
| 10 | Healthcare questions; 7 STAR stories | Story sheet |
| 11 | Mock technical interview; certification exam | Feedback; cert |
| 12 | Offer research | Interview-ready |

**Final readiness check:**

- [ ] State eligibility confirmed
- [ ] IGA lab or real-world portfolio: connectors, JML, roles, workflows, certifications, code, upgrade plan
- [ ] Can explain healthcare identity challenges and HIPAA access requirements
- [ ] Two preferred certifications earned or in progress
- [ ] Seven STAR stories, including leadership and mentoring
- [ ] Pay and on-call questions ready

---

## Sources

- Banner Health job posting R4460804: Cybersecurity Engineer II (provided)
