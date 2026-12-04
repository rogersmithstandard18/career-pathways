# Information Technology Security Analyst (City of Surprise): Career Lesson Plan

**Job posting:** [it-security-analyst-surprise.md](../jobs/it-security-analyst-surprise.md)
*Prepared December 4, 2026 · Job #27-00127 · Information Technology Department*

---

## How to use this plan

This is a 12-week course that prepares an IT professional to win the City of Surprise's IT Security Analyst position. I'll coach you like a recruiter: what the City is really hiring for, how to answer its 18 application questions (the real gate for this job), and how to prove in the interview that you can scan, patch, audit and respond.

| The role at a glance | |
| --- | --- |
| Employer | City of Surprise, AZ — Information Technology Department |
| Job number | 27-00127 |
| Type | Full-time regular; safety sensitive (pre-employment drug screen) |
| Salary range | $87,427.60 – $131,141.40 a year |
| Reports to | Works closely with, and advises, the Chief Information Security Officer (CISO) |
| Minimum | Associate's in IT, GIS or Computer Science + 5 years of related IT experience, or an equivalent mix. Additional education **cannot** substitute for experience |
| Preferred | Physical security systems (access control, video surveillance); compliance, audit or remediation work for HIPAA, PCI DSS, CJIS or similar |
| License | Valid Arizona driver license at hire, with **no major driving citations in the last 39 months** |

**By the end you will be able to:**

1. Explain what a city security analyst actually does each week, and why CJIS, PCI DSS and HIPAA all apply to one city.
2. Score yourself against the job and close the gaps with a hands-on security lab.
3. Write strong, specific answers to all 11 written supplemental questions.
4. Answer the screening questions accurately, including the conviction and driving-record items.
5. Handle technical, scenario and behavioral interview questions.
6. Get through the drug screen and background stage and negotiate within the range.

> **Recruiter truth #1:** For this posting, your supplemental answers are your application. Most applicants write two vague sentences per question. Write five specific ones, each with a tool name, a number and an outcome, and you'll be in the top group the hiring manager actually reads.

---

## Module 1: Decode the posting

The job is hands-on security operations for a mid-size city: scan for vulnerabilities, get them fixed, run security tools, support audits and incident response, and manage physical security systems (badges and cameras) alongside cyber. You advise the CISO, handle security-related public records requests, and may lead small projects or other staff.

**Lesson objective:** turn every duty into concrete weekly tasks and the evidence that proves you've done them.

| Posting duty | What it really means day to day | Evidence a hiring manager wants |
| --- | --- | --- |
| Confidentiality, integrity, availability of systems | Run and tune security controls: EDR/antivirus, firewalls, MFA, encryption, logging | Which tools you've administered and for how many endpoints |
| Vulnerability scans and remediation | Weekly/monthly scans (e.g., Tenable/Nessus, Qualys, Rapid7, Defender Vulnerability Management); rank findings; push fixes through server, network and app teams | Your scan-to-remediation workflow and a number, e.g., critical vulns cut by 80% |
| Incident response, investigation, reporting | Triage alerts, contain, collect evidence, write the report, follow the incident response plan | An incident you worked, start to finish |
| Security program and requirements | Help write and maintain policies, standards and requirements for new systems | A policy you wrote or a vendor security review you ran |
| Advise the CISO on technical, legal and regulatory changes | Track new threats, CVEs, CJIS/PCI/HIPAA updates, Arizona law; brief the CISO | How you stay current, and a change you flagged |
| Lead or supervise staff; manage projects | Assign and check work for techs or interns; run small projects like an MFA rollout or camera upgrade | A project with scope, timeline and result |
| Plan, develop, program and test applications | Scripting and automation (PowerShell, Python), report building, maybe database queries | Scripts that saved time |
| Disaster recovery plan | Contribute the security pieces: backups, immutable copies, ransomware recovery steps | DR or tabletop exercise you took part in |
| Data standards and documentation | Document security systems, configurations and changes to City standards | Runbooks, diagrams, standard operating procedures |
| Public records, legal requests, audits, investigations | Pull logs, camera footage or access records; redact or protect sensitive security details before release | Experience with e-discovery, legal holds or records requests |
| Evaluate hardware, software, vendors and SLAs | Run security reviews of new products, manage vendor contracts and service levels | A tool evaluation or vendor you managed |
| Physical security systems | Administer electronic access control (badges, door controllers), video surveillance (cameras, VMS), and their integration with cyber controls | Systems you ran and how many doors or cameras |
| Compliance: HIPAA, PCI DSS, CJIS | Collect evidence for audits, close findings, keep controls in place | Your role in an audit and what you fixed |

**Why a city has all three compliance frameworks:**

- **CJIS:** the police department accesses criminal justice information (CJI). The FBI CJIS Security Policy governs the networks, devices and people that touch it. In Arizona, the Department of Public Safety (DPS) is the state CJIS Systems Agency that audits local agencies.
- **PCI DSS:** the City takes card payments for utility bills, permits, court fines and recreation programs.
- **HIPAA:** fire/EMS patient records and the City's employee health plan can involve protected health information.

**Something to clarify:** the duties say the analyst "supervises or serves as a lead to staff," but the Supervisory Responsibilities section says "None." Ask in the interview whether the role leads people today or may later.

**Activity (30 minutes):** Go through the duties and the 11 written questions (Q8–Q18). For each one, write down your best real example in one line. Any blank line is a lab priority for Module 3.

---

## Module 2: Self-assessment and gap analysis

**Scale:** 0 = never · 1 = studied or lab only · 2 = did it at work with help · 3 = did it alone · 4 = led it or taught it

| Skill area | Weight | Matching question | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- | --- |
| Installing and managing security software (EDR, AV, SIEM, email security, MFA) | Critical | Q8 | | | |
| Encryption: BitLocker, TLS/PKI, VPN, encrypted backups and email | Critical | Q9 | | | |
| Vulnerability scanning and patch management | Critical | Q10 | | | |
| OS, network and Wi-Fi security (hardening, segmentation, WPA3/802.1X) | Critical | Q11 | | | |
| Microsoft 365 security (Defender, Entra ID, Conditional Access, Purview) | Critical | Q12 | | | |
| Hardware and software troubleshooting | High | Q13 | | | |
| Frameworks: NIST CSF, NIST 800-53, CIS Controls, ISO 27001 | Critical | Q14 | | | |
| Staying current on threats and regulations | High | Q15 | | | |
| Writing and enforcing policies and procedures | High | Q16 | | | |
| Audits and compliance: CJIS, PCI DSS, HIPAA | High (preferred) | Q17 | | | |
| Physical security: cameras, access control | High (preferred) | Q18 | | | |
| Incident response and investigation | Critical | Interview | | | |
| Log analysis and SIEM | High | Interview | | | |
| Scripting: PowerShell or Python | Medium | Interview | | | |
| Databases and SQL | Medium | Knowledge list | | | |
| Disaster recovery planning | Medium | Interview | | | |
| Public records and legal requests | Medium | Interview | | | |
| Project management and leading staff | Medium | Interview | | | |
| Explaining security to non-technical people | Critical | Interview | | | |

**How to read your results:**

- **Any Critical row at 0–1:** fix it in Module 3 before you write the supplemental answers. You can't write a strong answer about something you've never done.
- **Preferred rows (physical security, compliance):** even one lab or small real example turns "N/A" into a real answer.
- **Rows at 3–4:** these become your lead examples in the written answers.

> **Recruiter truth #2:** Answering "N/A" is allowed, but each one likely costs points. A truthful answer that names lab work ("In my home lab I configured…") usually scores better than N/A, as long as you clearly label it as lab experience.

---

## Module 3: Security home lab

Build a mini "city network" and secure it. Plan on 8 weeks at 6–8 hours a week. Every week produces something you can mention in a supplemental answer.

**Setup:** a PC with 32 GB+ RAM running Hyper-V, Proxmox or VMware Workstation; Windows Server evaluation; a Windows 11 VM; a Linux VM; a Microsoft 365 Business Premium trial tenant; pfSense or OPNsense; a cheap Wi-Fi access point that supports WPA3 or WPA2-Enterprise.

| Lab week | Build | Covers questions | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Domain controller, file server, Windows 11 client, firewall with 3 VLANs (staff, police/CJI, guest) | Q11 | Network diagram |
| 2 | Hardening: apply CIS Benchmarks to Windows and Linux; turn on audit logging; LAPS; remove local admin rights | Q11, Q14 | Before/after CIS score |
| 3 | Vulnerability management: Nessus Essentials or OpenVAS scan → prioritize by CVSS and the CISA Known Exploited Vulnerabilities (KEV) catalog → patch → rescan | Q10 | Scan report + remediation log |
| 4 | Encryption: BitLocker with keys stored in AD/Entra; internal certificate authority issuing TLS certs; site-to-site or remote VPN; encrypted backup | Q9 | Encryption standard doc (1 page) |
| 5 | Microsoft 365 security: MFA via Conditional Access, Defender for Office 365 anti-phishing, Intune compliance, Purview data loss prevention (DLP) for card numbers | Q8, Q12 | Admin screenshots + settings summary |
| 6 | SIEM and incident response: forward logs to Microsoft Sentinel (trial) or Wazuh; simulate a brute-force login and malware with Atomic Red Team; write the incident report | Q8, interview | Incident report |
| 7 | Policy and compliance: write an Acceptable Use Policy and a Password/MFA Standard; map 10 of your lab controls to NIST CSF 2.0 and to CJIS policy areas | Q14, Q16, Q17 | Policy docs + control map spreadsheet |
| 8 | Physical security: install an IP camera on its own VLAN, change default credentials, update firmware, set up recording in an open-source VMS (e.g., Frigate or Shinobi); write how badge-access logs would feed the SIEM | Q18 | Camera network design note |
| Stretch | Run a ransomware tabletop exercise for your lab "city" with friends or students playing department heads; write after-action notes | Interview | Tabletop after-action report |

**Rules for the lab:**

1. Label all lab work as lab work in applications and interviews. Honesty is literally in the job requirements: "Model high standards of honesty, integrity, trust, and confidentiality."
2. Write a one-page summary for each week. Those summaries become your supplemental answers.
3. Never scan or test networks you don't own or have written permission to test.

> **Recruiter truth #3:** A specific lab story such as "I scanned 6 hosts, found 3 critical KEV-listed vulnerabilities, patched them and verified with a rescan" beats a list of tools you've "used."

---

## Module 4: Certifications strategy

No certification is required, but security certs are the quickest way to show competence on paper, and several map to the supplemental questions.

**Security+ timing (important right now):** CompTIA launched the new [Security+ V8 (SY0-801)](https://www.comptia.org/en-us/certifications/security/v8/) on November 17, 2026. The current [V7 (SY0-701)](https://www.comptia.org/pt/certificacoes/security) English exam retires **June 11, 2027**. Both earn the same Security+ certification. If you're well into V7 study, book V7 before it retires. If you're starting now, choose based on which study materials you can get.

| Certification | Proves | Fit for this job | Notes |
| --- | --- | --- | --- |
| CompTIA Security+ | Security fundamentals, controls, IR, compliance basics | **Start here** if you have no security cert | See timing above |
| CompTIA CySA+ | Vulnerability management, threat analysis, IR | Excellent match for scanning and IR duties | Natural next step after Security+ |
| Microsoft Security Operations Analyst or Identity and Access Administrator | Defender, Sentinel, Entra ID | Strong match for Q8 and Q12 | Check Microsoft Learn for current exam codes |
| ISC2 SSCP or CC | Security operations and administration | Good alternative to CySA+ | SSCP requires 1 year of experience |
| ISACA CISA or ISC2 CISSP | Audit or management level | Longer-term goal | CISSP requires 5 years of experience |
| Physical security training (e.g., vendor training from Genetec, Milestone, LenelS2, Verkada) | Camera and access control administration | Directly addresses the preferred physical security experience | Ask vendors about free online courses |
| CJIS Security Awareness Training | CJIS basics | Shows CJIS familiarity | Usually provided by the employing agency once hired. Mention you're ready to complete it |

**How to list certs:** name, issuer, date, credential ID. For a cert in progress: "CompTIA CySA+ — in progress, exam scheduled March 2027."

---

## Module 5: The screening questions (Q1–Q7)

These are pass/fail or scored filters. Answer accurately and make sure your work history backs up every answer.

**Q1 — Criminal conviction disclosure acknowledgment.** The City requires every adult conviction (felony or misdemeanor, **including DUIs**) to be disclosed in the agency-wide questions, and says failing to disclose can eliminate you or get an offer rescinded.

- Disclose fully and accurately. An honest disclosure is usually treated very differently from one discovered later in the background check.
- If you're unsure whether something counts (a set-aside, a juvenile matter, an expunged record), get your court records and ask Human Resources or an attorney *before* you submit. This plan isn't legal advice.
- This is a security role with access to sensitive systems and possibly CJI, so the background check will be thorough.

**Q2 — Legally authorized to work in the U.S.** Answer factually.

**Q3 — Current City of Surprise employee.** Answer factually. Internal candidates may have different steps.

**Q4 — Highest education completed.** Pick only a degree you have **finished**, and note the wording: the degree options are in *IT, GIS or Computer Science*. A degree in an unrelated field may not count as listed. In that case, choose the option that's literally true and use your work history and supplemental answers to show equivalency.

**Q5 — Years of related IT experience.** The buckets are 9+, 7–9, 5–7, under 5. Count real IT work: help desk, systems, network, security. Your job history dates must add up to the bucket you choose. Higher buckets likely score higher, so count carefully, but never round up.

**Q6 — Arizona driver license at hire.** Yes only if you have one or will have one by your start date.

**Q7 — No major driving citations in the last 39 months.** Pull your Arizona Motor Vehicle Record (MVR) from ADOT MVD before you apply so you know exactly what's on it.

---

## Module 6: Writing the 11 supplemental answers (Q8–Q18)

Every written answer should use the same pattern, and each should be 120–250 words:

> **Years + environment → what you did (tools and actions) → scale (numbers) → result → link to the City's needs.**

Avoid "I am familiar with…". Use "I administered…", "I configured…", "I reduced…". Name real products. If something is lab experience only, say so in one honest clause.

Below, each question has what the screener is looking for, a sample answer to adapt, and the trap to avoid. **Replace every bracketed item with your real facts.** Never copy the sample numbers.

### Q8 — Installing, configuring or managing IT security software

- **They want:** specific tools, years and scale.
- **Sample:** "For [6] years at [Agency], I have installed and managed security software for [900] endpoints and [80] servers. I deployed [Microsoft Defender for Endpoint] through Intune, tuned its attack surface reduction rules, and cut false positives by [40%]. I administer [Proofpoint/Defender for Office 365] email filtering, [Duo/Entra MFA] for all staff, and a [Sentinel/Splunk] SIEM with [25] alert rules I wrote. I also manage [Tenable] scanning and [Palo Alto] firewall threat profiles. Each deployment followed change control with a pilot group first."
- **Trap:** listing tools without saying what you did with them.

### Q9 — Encryption

- **They want:** data at rest, data in transit, and key management.
- **Sample:** "I enforced BitLocker on [650] laptops through Intune, with recovery keys escrowed to Entra ID, and reported compliance monthly. For data in transit, I manage TLS certificates for [40] internal and public sites using our internal certificate authority and automated renewals, and I disabled TLS 1.0/1.1. I configured [IPsec site-to-site VPNs] and [Microsoft Purview message encryption] for sensitive email, and our backups are encrypted with AES-256."
- **Tip:** the modernized CJIS policy raises encryption expectations. One summary of version 6.1 notes that [minimum encryption strength for certain controls increased from 128-bit to 256-bit](https://specopssoft.com/blog/cjis-security-policy-guide/). Mentioning that you watch CJIS encryption requirements shows exactly the regulatory awareness they want.

### Q10 — Vulnerability patching and antivirus updates

- **They want:** a repeatable process with service-level targets and verification.
- **Sample:** "I run weekly authenticated [Tenable] scans across [300] assets. I rank findings by CVSS, active exploitation in the CISA KEV catalog, and asset importance, then assign them to owners with timelines: [critical in 14 days, high in 30]. Monthly Windows patching goes through [WSUS/Intune/SCCM] in rings (IT pilot, then broader pilot, then everyone) with rollback plans. Third-party apps are patched with [PDQ/Intune]. Antivirus definitions update automatically, and I alert on any endpoint more than [3] days out of date. Over [12] months, we cut open critical vulnerabilities from [210 to 18]."

### Q11 — Security concepts: operating systems, networks and Wi-Fi

- **They want:** breadth across hardening, segmentation and wireless.
- **Sample:** "On operating systems, I apply CIS Benchmark–based Group Policy and Intune baselines, remove local admin rights, and deploy LAPS. On networks, I segment [cameras, VoIP, guest and police] traffic onto separate VLANs with firewall rules that deny by default, and I review rules quarterly. For Wi-Fi, staff use WPA2/WPA3-Enterprise with 802.1X certificate authentication, guests are isolated on their own network, and I scan for rogue access points [monthly]."

### Q12 — Microsoft 365

- **They want:** administration and security together.
- **Sample:** "I've administered Microsoft 365 for [5] years for [850] users: Exchange Online, Teams, SharePoint and OneDrive. On the security side, I built Conditional Access policies requiring MFA and compliant devices, blocked legacy authentication, configured Defender for Office 365 Safe Links and anti-phishing, and set up Purview DLP to catch card numbers and Social Security numbers. I also run audit log searches for investigations and records requests."

### Q13 — Troubleshooting hardware and software

- **They want:** method, range and results.
- **Sample:** "I've spent [8] years troubleshooting from help desk to Tier 3. My method: reproduce the problem, check logs (Event Viewer, Defender, firewall), isolate variables, fix, then document it in the knowledge base. Example: [an EDR update blocked a public safety records app on 40 machines]. I traced it to a new rule, created a narrow exclusion approved by [security lead], restored service within [2] hours, and opened a vendor ticket for a permanent fix."

### Q14 — Security frameworks (NIST, ISO 27001, CIS)

- **They want:** that you've *applied* a framework, not just heard of it.
- **Sample:** "I've used NIST CSF 2.0 to organize our program: we scored ourselves across Govern, Identify, Protect, Detect, Respond and Recover and built a [two-year] roadmap from the gaps. I use the CIS Controls v8 Implementation Group 1 safeguards as our practical baseline and CIS Benchmarks for hardening. For CJIS, I mapped our controls to the policy, which is now structured around NIST SP 800-53 control families."
- **Background:** CJIS v6.0, released December 2024, [moved the policy to a control-based structure closely aligned with NIST SP 800-53](https://www.bleepingcomputer.com/news/security/fbis-cjis-v61-what-security-teams-need-to-know/amp/). Connecting the two shows real understanding.

### Q15 — How you stay current

- **They want:** specific sources, and evidence that you act on what you learn.
- **Sample:** "Every day I check CISA alerts and the KEV catalog, Microsoft Security Response Center updates, and [vendor advisories]. I'm a member of the MS-ISAC, which is free for state and local governments, and I read [SANS NewsBites/Krebs]. For regulations, I follow FBI CJIS Security Policy releases (version 6.1 was published in June 2026), PCI Security Standards Council updates, and HHS HIPAA guidance. I attend [ISSA/InfraGard Phoenix] meetings and keep my [Security+] current with continuing education. Last [quarter], a CISA KEV alert led me to patch [X] within [24] hours."
- **Background:** CJIS Security Policy [version 6.1 was published June 25, 2026](https://www.bleepingcomputer.com/news/security/fbis-cjis-v61-what-security-teams-need-to-know/amp/). Citing the current version shows you really do keep up.

### Q16 — Developing or enforcing security policies

- **They want:** writing, approval, rollout and enforcement.
- **Sample:** "I drafted our [Acceptable Use, Password/MFA and Incident Response] policies, aligned them to NIST CSF, and took them through review with [HR, Legal and the CIO] before adoption. I turn policies into technical enforcement, such as Conditional Access for MFA and Intune compliance rules, and track exceptions in a register with expiration dates. I also built [annual security awareness training and phishing simulations] that cut click rates from [18% to 4%]."

### Q17 — Audits and compliance assessments

- **They want:** your role in the audit, what evidence you provided, and what you fixed.
- **Sample:** "I supported our [2025] CJIS audit by [Arizona DPS]. I gathered evidence on MFA, encryption, audit logging and personnel screening, walked the auditor through our network segmentation, and remediated [3] findings within [60] days. I also completed our annual PCI DSS Self-Assessment Questionnaire [SAQ type] for card payments and worked with our payment provider to reduce scope. [For HIPAA, I supported a risk assessment for EMS systems.]"
- **No audit experience?** Describe a self-assessment you ran in your lab or at work against CIS or NIST controls, and say plainly that it wasn't a formal audit.

### Q18 — Physical security (cameras, access control)

- **They want:** administration, and how physical security connects to cyber.
- **Sample:** "I administered [Genetec/Milestone] video for [120] cameras and [LenelS2/Verkada] access control for [45] doors across [6] facilities. I added and removed badges tied to HR onboarding and offboarding, pulled footage and access logs for investigations and records requests, and handled firmware updates. On the cyber side, I moved cameras to an isolated VLAN, replaced default passwords, and sent controller logs to our SIEM."
- **No work experience?** Use the Module 3 week-8 lab and any related work, such as running cabling or helping a facilities team, and be honest that it's limited. A short honest answer beats N/A here, because this is a stated preference.

**Final review for all 11 answers:**

- [ ] Every answer has a number of years, a tool name, a scale and a result
- [ ] Lab-only experience is clearly labeled
- [ ] No sensitive details from a current or past employer (no IPs, hostnames or unpatched findings)
- [ ] Spell-checked and readable aloud in under 2 minutes each
- [ ] Answers are consistent with job history dates and the Q5 bucket

---

## Module 7: Resume and application history

Use the same evidence as your supplemental answers, written as bullets. Lead each job with security work.

| Weak bullet | Strong bullet |
| --- | --- |
| Ran vulnerability scans | Ran weekly Tenable scans on 300 assets; cut open critical vulnerabilities 91% in 12 months |
| Managed antivirus | Migrated 900 endpoints to Defender for Endpoint with zero downtime; tuned rules to cut false positives 40% |
| Helped with audits | Supplied evidence for a CJIS audit and closed 3 findings in 60 days |
| Wrote policies | Wrote 4 security policies adopted by the City Manager's office; enforced MFA for 100% of staff |
| Handled incidents | Contained a business email compromise within 45 minutes; wrote the incident report and led lessons-learned |
| Managed cameras | Administered 120 cameras and 45 badge-access doors; isolated devices on a secured VLAN |

**Structure:** summary (years, security tools, compliance frameworks, cert) → skills grid (Security operations · Vulnerability management · Microsoft 365 & Entra · Network & Wi-Fi security · Compliance: CJIS, PCI DSS, HIPAA · Physical security · Scripting) → experience → certifications → education.

---

## Module 8: Interview prep

Expect a structured panel, likely including the CISO, an IT manager and HR, with possibly a technical exercise such as reading a scan report or a phishing email.

| Question type | What they score | How to answer |
| --- | --- | --- |
| Technical | Accuracy, depth | Define → how you've done it → a pitfall |
| Incident scenario | Method, calm, communication | Identify → contain → eradicate → recover → report → lessons learned |
| Compliance / policy | Judgment | Cite the requirement → explain the control → explain how you'd prove it |
| Behavioral | Integrity, teamwork, service | STAR with a number |

**Technical practice questions:**

1. Walk us through your vulnerability management cycle from scan to verified fix.
2. How do you prioritize 500 findings with limited staff?
3. Explain encryption at rest versus in transit, and where key management fits.
4. What Conditional Access policies would you put in place first for a city's Microsoft 365?
5. How would you secure the camera and access control network?
6. What does CJIS require for remote access to criminal justice information?
7. What is PCI DSS scope, and how would you shrink it for a city's payment systems?
8. What are the six functions of NIST CSF 2.0?
9. What logs would you collect first in a SIEM, and why?
10. How do you securely handle a public records request for security camera footage or firewall logs?

**Scenario practice:**

1. A police department laptop is reported stolen from a vehicle.
2. Finance reports a vendor email asking to change bank account details for a large payment.
3. A critical vulnerability is announced in your firewall, with active exploitation, at 4 p.m. Friday.
4. A department head wants a new cloud app that will store resident data, and wants it next week.
5. A records request asks for "all security incident reports from 2025."

**Behavioral stories (STAR, under 2 minutes each):**

- An incident you handled
- A vulnerability you pushed another team to fix
- A policy that people resisted, and how you won them over
- An audit finding you closed
- Explaining a risk to a non-technical leader
- Leading a project or mentoring someone
- A time you protected confidential information or made an ethical call

**Questions to ask the panel:**

- What are the CISO's top three priorities for the next year?
- Which security tools are in place today (EDR, SIEM, scanner)?
- When was the last CJIS audit, and what were the themes?
- Does this role lead staff now, or is that planned?
- Who owns physical security systems day to day: IT, facilities or police?

---

## Module 9: Offer stage

1. **Drug screen:** required before the start date because the position is safety sensitive.
2. **Background check:** expect a thorough one. CJIS access usually requires fingerprint-based checks, and your Q1 disclosures will be compared with the results.
3. **Driving record:** checked against the 39-month standard.
4. **Salary:** the range is $87,427.60 – $131,141.40. Ask HR what the typical hiring range or step is. If you exceed the minimums (9+ years, Security+/CySA+, CJIS audit experience, physical security), ask for placement above the bottom and cite those specific qualifications.
5. **Also ask about:** the Arizona State Retirement System (ASRS) plan, certification and training reimbursement, conference budget, on-call or after-hours expectations for incidents, and remote or hybrid options.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; pull your MVR and court records if needed | Gap table, records in hand |
| 2 | Lab weeks 1–2 (network, hardening) | Diagram, CIS scores |
| 3 | Lab week 3 (vulnerability management); draft Q8, Q10, Q11, Q13 | 4 answers drafted |
| 4 | Lab week 4 (encryption); draft Q9, Q12, Q15 | 7 answers drafted |
| 5 | Lab week 5 (M365); draft Q14, Q16, Q17, Q18 | All 11 drafted |
| 6 | Peer review of answers; resume (Module 7); **submit application** | Application submitted |
| 7 | Lab week 6 (SIEM, incident response); book Security+ or CySA+ | Incident report, exam date |
| 8 | Lab weeks 7–8 (policy, physical security); write 7 STAR stories | Policies, story sheet |
| 9 | Technical question drills, out loud | Recorded answers |
| 10 | Scenario drills; mock panel | Feedback notes |
| 11 | Certification exam; tabletop exercise | Cert earned or rescheduled |
| 12 | Offer-stage prep; final polish | Interview-ready |

**Final readiness check:**

- [ ] All screening answers are truthful and match my records
- [ ] All 11 written answers follow the pattern and have numbers
- [ ] No Critical skill below 2
- [ ] Lab summaries ready to reference
- [ ] Seven STAR stories practiced
- [ ] Answers ready for all 10 technical and 5 scenario questions
- [ ] Current on CJIS v6.1, PCI DSS v4.x and NIST CSF 2.0 basics

---

## Sources

- [CompTIA Security+ V8 (SY0-801) exam details](https://www.comptia.org/en-us/certifications/security/v8/)
- [CompTIA Security+ V7 exam details and retirement dates](https://www.comptia.org/pt/certificacoes/security)
- [BleepingComputer: FBI's CJIS v6.1 — what security teams need to know](https://www.bleepingcomputer.com/news/security/fbis-cjis-v61-what-security-teams-need-to-know/amp/)
- [Specops: CJIS Security Policy guide (v6.1 changes)](https://specopssoft.com/blog/cjis-security-policy-guide/)
