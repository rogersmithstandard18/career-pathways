# Cyber Information Assurance Analyst I (APS): Career Lesson Plan

**Job posting:** [cyber-information-assurance-analyst-i-aps.md](../jobs/cyber-information-assurance-analyst-i-aps.md)

*Prepared December 10, 2026 · Arizona Public Service (Pinnacle West) · Phoenix, AZ 85004 · Home-based*

---

## How to use this plan

This is a 12-week course for an **early-career security candidate** targeting APS's **Cyber Information Assurance Analyst I** role. APS is Arizona's largest electric utility, and this is an entry-level job (bachelor's + 1 year, under close supervision) focused on **data security, privacy and compliance**, not a SOC alert queue.

Good candidates include: recent graduates in IT, CS, business, finance or accounting; help desk or IT staff moving into security; SOC or cybersecurity bootcamp graduates; audit, compliance or risk staff with technical interest; and career changers with a security course and lab portfolio.

| The role at a glance | |
| --- | --- |
| Employer | Arizona Public Service (subsidiary of Pinnacle West Capital) |
| Title | Cyber Information Assurance Analyst I |
| Location | Phoenix, AZ 85004; **home-based** (come to an APS facility as needed). **Must live in Arizona** (or New Mexico for Four Corners employees) |
| Pay | **Not listed** in the text provided. Ask the recruiter for the range |
| Level | Entry level: smaller, less complex work under close supervision, using methods designed by senior colleagues |
| Minimum | Bachelor's in CS, business administration, finance, accounting or related + **1 year** of relevant experience, **or** an equivalent combination; basic technical knowledge in a job area or system |
| Preferred | Risk management and security frameworks: **NIST**, **CIP** (NERC Critical Infrastructure Protection) or **GAPP** (privacy principles); knowledge of information assurance, malware prevention, compliance, software, protocols, security design, vulnerability management programs; ability to educate others on security policies |
| Export control | Some positions may require **U.S. person** status (citizen, green card holder, asylee or refugee) because of export-control laws. You'll be asked to confirm your status |

**By the end you will be able to:**

1. Explain what information assurance and data security work looks like at an electric utility.
2. Speak the language of NIST, NERC CIP and privacy frameworks at an entry level.
3. Show hands-on skills in data inventory, data loss prevention (DLP), monitoring, vendor risk and compliance evidence.
4. Turn your training and capstone work into strong entry-level stories.
5. Prepare for a utility security interview.
6. Ask the right questions about pay and the home-based setup.

> **Recruiter truth #1:** This is a **compliance-and-data-protection** security job. Candidates who only talk about hacking tools miss the point. Candidates who talk about protecting sensitive data, producing clean audit evidence and following controls carefully sound like they already work there.

---

## Module 1: Decode the posting

The job is to **help protect APS's sensitive information** across applications, databases and files. That means keeping the inventory of where sensitive data lives, building privacy into projects, reviewing DLP alerts, watching for unusual activity, assessing vendor risk, helping produce compliance evidence, and supporting security awareness, all under senior analysts' guidance.

| Accountability | What it really means | Entry-level evidence |
| --- | --- | --- |
| Follow security and privacy framework controls | Know the controls and apply them consistently | Coursework or lab mapping controls to frameworks |
| **Maintain and reconcile the inventory of sensitive applications and databases**; privacy by design | Keep a data inventory current; flag new projects that handle sensitive data | A data inventory you built (even in a lab) |
| Risk management tasks | Identify risks, rate them, track mitigation | A risk register you built |
| **Vendor risk management** | Review vendor security questionnaires and evidence for vendors holding APS data | A vendor assessment you completed |
| **Monitor applications and databases for unusual activity** | Review logs and alerts; escalate suspicious activity | Log analysis or incident triage (your capstone fits here) |
| **Basic DLP reviews** | Review alerts on sensitive data being sent or shared, on-premises or in the cloud | DLP lab or experience |
| Implement standards and procedures under oversight | Follow and help write procedures | Procedures you've written |
| **Compliance evidence** | Gather screenshots, reports and records that prove controls work | Evidence packages from labs, audits or coursework |
| Security and privacy awareness | Help train employees on handling data safely | Training you've delivered |
| Use systems that prevent breaches and over-sharing | DLP, data classification, access controls | Tools you've used |
| Report concerns to advanced analysts | Know when and how to escalate | Escalation in past roles |
| Research and analysis | Investigate security risks and problems | Research write-ups |

**Utility context to know:**

- **NERC CIP:** mandatory cybersecurity standards for the North American bulk electric system. Unlike a water utility, **an electric utility like APS is directly subject to NERC CIP.** At an entry level, know what CIP covers: identifying critical cyber systems, access control, personnel and training, security management, incident reporting, recovery, and **protecting sensitive system information (CIP-011)**.
- **NIST frameworks:** the NIST Cybersecurity Framework (CSF 2.0) and NIST SP 800-53 controls are common foundations.
- **Privacy frameworks:** GAPP (Generally Accepted Privacy Principles) is named in the posting. The AICPA has since published an updated privacy management framework, so knowing both shows you've done your homework.
- **Nuclear:** APS operates the Palo Verde nuclear plant, which brings additional regulation and export-control rules. This role isn't at Palo Verde, but you may hear about it.
- **Customer data:** a utility holds customer names, addresses, account and payment information, and usage data, so privacy matters.

**Activity (30 minutes):** For each accountability, write your best example from school, work, a course or a lab. Mark gaps for Module 3.

---

## Module 2: Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done at work independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Security fundamentals (CIA triad, controls, threats) | Critical | | |
| NIST CSF / 800-53 basics | High | | |
| NERC CIP awareness | High | | |
| Privacy principles (GAPP or similar) | High | | |
| Data classification and data inventory | Critical | | |
| Data loss prevention (DLP) concepts and tools | Critical | | |
| Log review and unusual activity detection | High | | |
| Incident triage and escalation | High | | |
| Risk assessment and risk registers | High | | |
| Vendor risk questionnaires | High | | |
| Compliance evidence collection | Critical | | |
| Databases and SQL basics | Medium | | |
| Cloud basics (Microsoft 365 / Azure / AWS) | Medium | | |
| Writing procedures and reports | High | | |
| Security awareness training delivery | Medium | | |
| Attention to detail and following procedures | Critical | | |
| U.S. person status (if required) | May be required | Yes / No | |

> **Recruiter truth #2:** "One year of relevant experience **or equivalent combination**" gives you room. An internship, a help desk year, a security course with a capstone, or audit and compliance work can all count. Describe each honestly and specifically.

---

## Module 3: Information assurance lab (weeks 1–6)

Build a small portfolio that shows the exact skills this job uses. Plan on 6 weeks at 5–6 hours a week. Use **made-up data only**.

| Week | Build | Matches accountability | Keep as evidence |
| --- | --- | --- | --- |
| 1 | **Data inventory:** a spreadsheet of 15 made-up utility applications and databases (customer billing, outage map, HR, vendor portal, meter data) with owner, data types, classification, location (on-prem/cloud), access method and retention | #2 inventory, privacy by design | Inventory spreadsheet |
| 2 | **DLP:** in a Microsoft 365 trial (or similar), create a DLP policy that detects credit card and Social Security numbers in email and OneDrive; send test messages with fake numbers; review the alerts and write up what you'd escalate | #6 DLP, #10 prevention tools | Policy screenshots + review notes |
| 3 | **Unusual activity monitoring:** load sample logs (made-up database access or sign-in logs) into a SIEM or spreadsheet; find anomalies (after-hours access, bulk downloads, access from unusual locations); write an escalation note | #5 monitoring, #11 reporting | Analysis + escalation note |
| 4 | **Risk and vendor risk:** build a small risk register (risk, likelihood, impact, owner, mitigation); complete a vendor security questionnaire review for a made-up cloud vendor holding customer data, with a risk rating and follow-up questions | #3 risk, #4 vendor risk | Risk register + vendor assessment |
| 5 | **Compliance evidence:** pick 5 controls (e.g., access reviews, MFA, encryption, logging, information protection) and map them to NIST CSF and a NERC CIP topic; build an evidence package (screenshots, configuration exports, a short narrative) as if for an auditor | #8 compliance evidence, #1 framework controls | Control map + evidence package |
| 6 | **Awareness and procedure:** write a one-page "safe data handling" guide for employees and a step-by-step procedure for a DLP alert review | #9 awareness, #7 procedures | Guide + procedure |

**If you've completed a SOC or incident response course:** your **capstone incident triage** maps directly to accountability #5 (monitoring for unusual activity) and #11 (reporting concerns). Rewrite it as a one-page summary: what you saw, how you analyzed it, what you concluded, and what you escalated.

> **Recruiter truth #3:** A neat, organized evidence package impresses compliance teams more than a flashy hacking demo. Precision, labeling and clear writing are the job.

---

## Module 4: Certifications and learning

| Credential | Why | Priority |
| --- | --- | --- |
| CompTIA Security+ | The standard entry-level security certification. CompTIA launched Security+ V8 (SY0-801) in November 2026, and the V7 English exam retires June 2027 | High |
| ISC2 Certified in Cybersecurity (CC) | Low-cost entry certification | Medium |
| Privacy certification (e.g., IAPP CIPT or CIPP/US) | Privacy-focused data protection | Medium (stands out) |
| Microsoft data security or compliance fundamentals | DLP and Purview familiarity | Medium |
| ISACA CISA (longer-term) | Audit and controls career path | Later |

**Free learning:** NIST CSF 2.0 and its quick-start guides; NERC's public CIP standards pages; AICPA privacy framework materials; Microsoft Learn modules on data loss prevention and information protection.

---

## Module 5: Resume and application

Entry-level security resumes should show **evidence**, not adjectives. Label lab work as lab work.

| Weak bullet | Strong bullet |
| --- | --- |
| Interested in cybersecurity | Completed a security operations and incident response program; triaged a simulated incident end to end and wrote the escalation report |
| Know NIST | Mapped 25 security controls to NIST CSF 2.0 and built an auditor-ready evidence package (lab) |
| Did DLP | Configured Microsoft 365 DLP policies for card and Social Security numbers; reviewed 40 test alerts and documented escalation criteria (lab) |
| Worked help desk | Resolved 30+ access and account tickets a week, following access-control procedures and documenting each change |
| Did vendor review | Assessed a cloud vendor's security questionnaire; rated risk and listed 8 follow-up questions on encryption and access |
| Organized data | Built a sensitive-data inventory for 15 applications with classification, owners and retention (lab) |
| Did training | Delivered a 30-minute security awareness session on phishing and safe data handling to 25 coworkers |

**Before applying:**

- [ ] Bachelor's + 1 year, or equivalent combination, clearly shown
- [ ] Arizona residency (required for home-based work)
- [ ] U.S. person status ready to confirm if asked
- [ ] Lab and capstone work labeled and described with specifics
- [ ] Resume uses the posting's words: information assurance, data security, privacy by design, data inventory, DLP, vendor risk, compliance evidence, NIST, CIP

---

## Module 6: Interview prep

Expect a recruiter screen and a panel or series of interviews with the security and compliance team. Questions will likely mix fundamentals, scenarios and behavior.

**Technical and knowledge questions:**

1. What's the difference between information assurance and cybersecurity?
2. What is NERC CIP, and why does it matter to an electric utility?
3. What are the functions of the NIST Cybersecurity Framework?
4. What does "privacy by design" mean in a new project?
5. How would you build and maintain an inventory of applications holding sensitive data?
6. How does DLP work? What makes a DLP alert a false positive?
7. What would you look for in database logs to spot unusual activity?
8. What questions would you ask a vendor that will store customer data?
9. What makes good compliance evidence?
10. How would you explain safe data handling to non-technical employees?

**Scenarios:**

1. A DLP alert shows an employee emailing a spreadsheet of customer account numbers to a personal address.
2. You find a database with customer data that isn't in the sensitive-data inventory.
3. A vendor refuses to share its security audit report.
4. An auditor asks for evidence of quarterly access reviews, and one quarter is missing.
5. A teammate asks you to skip a step in a procedure to save time.

**Behavioral stories (STAR, 2 minutes each):** paying close attention to detail; following a procedure carefully; learning something technical quickly; explaining something complex simply; escalating a concern; handling confidential information; your capstone or a lab project.

**Questions to ask:**

- What does a typical week look like for an Analyst I?
- Which tools does the team use for DLP, data inventory and vendor risk?
- How does this team work with NERC CIP compliance and audit teams?
- How often are home-based employees expected on site?
- What does the path to Analyst II look like?

---

## Module 7: Offer stage

1. **Pay:** not listed. Ask the recruiter for the range early. Utility entry-level analyst pay in Arizona varies, so compare with similar postings.
2. **Home-based setup:** ask what equipment and stipends are provided and how often you'll be on site.
3. **Background and status checks:** expect a background check, and possibly U.S. person verification for export-control reasons.
4. **Training:** ask about certification support (Security+, privacy, CISA) and mentoring.
5. **Growth:** ask about the path to Analyst II and III, and into NERC CIP compliance, privacy or security engineering.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; NERC CIP and NIST CSF overviews | Gap table; notes |
| 2 | Lab week 1 (data inventory); resume rewrite | Inventory; resume v1 |
| 3 | Lab week 2 (DLP); **apply** | Application submitted |
| 4 | Lab week 3 (monitoring); capstone one-pager | Analysis; capstone summary |
| 5 | Lab week 4 (risk and vendor risk) | Register; vendor assessment |
| 6 | Lab week 5 (compliance evidence) | Evidence package |
| 7 | Lab week 6 (awareness guide, procedure) | Guide; procedure |
| 8 | Security+ study | Practice exam scores |
| 9 | Knowledge questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Offer research | Interview-ready |

**Final readiness check:**

- [ ] Data inventory, DLP, monitoring, vendor risk and evidence package samples ready
- [ ] Capstone summarized as a one-page incident write-up
- [ ] Can explain NERC CIP, NIST CSF and privacy by design in plain words
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories practiced
- [ ] Pay range and home-based questions ready

---

## Sources

- APS job posting: Cyber Information Assurance Analyst I (provided)
