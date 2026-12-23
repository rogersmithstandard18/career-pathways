# Security Analyst I (Hospital / Healthcare): Career Lesson Plan

**Job posting:** [security-analyst-i-hospital.md](../jobs/security-analyst-i-hospital.md)

*Prepared December 22, 2026*

> **About this posting:** this plan is based on a real December 2026 Indeed posting for a Security Analyst I at Richmond University Medical Center in Staten Island, NY. **The posting may now be closed.** This plan isn't affiliated with or endorsed by the hospital. Any practice cases mentioned are **fictional** and didn't happen at this or any real hospital. Use this plan to prepare for similar entry-level **hospital security analyst** roles anywhere.

---

## How to use this plan

This is a 12-week course for an **entry-level security candidate** targeting a hospital Security Analyst I role. It's a classic "first security job": monitoring alerts, investigating incidents (including suspected **HIPAA** violations), handling security tickets, helping with patching and scans, and supporting audits and staff training.

It's a strong fit for graduates of a SOC and incident response program, help desk staff moving into security, and healthcare IT workers.

| The role at a glance | |
| --- | --- |
| Employer (example posting) | Richmond University Medical Center, Staten Island, NY 10310 |
| Title | Security Analyst I (Cyber Security Analyst, Level 1) |
| Level | Entry-level |
| Pay | **$65,000 – $80,000 a year** |
| Schedule | Full-time, 7.5-hour day shift; on-call or after-hours work possible |
| Setting | On-site or hybrid (Staten Island). **Relocation would be needed for non-local candidates** |
| Required | Related bachelor's degree **or equivalent experience**; HIPAA, HITECH and healthcare IT basics; some exposure to SIEM, antivirus, firewalls and endpoint tools; analysis, communication and teamwork |
| Nice to have | Internship or work in healthcare IT or security; **Security+** or **HCISPP**; **Epic or Cerner** knowledge; medical device security |
| Not listed | Benefits; exact posting date |

**By the end you will be able to:**

1. Explain what a hospital security analyst does, and why healthcare is different.
2. Triage alerts from networks, EHR (electronic health record) platforms and hospital systems.
3. Investigate and document a suspected HIPAA privacy incident.
4. Support patching, vulnerability scanning, audits and awareness training.
5. Speak the basics of HIPAA, HITECH and healthcare threats.
6. Interview confidently for an entry-level healthcare security role.

> **Recruiter truth #1:** In a hospital, security protects **patients**, not just data. Downtime can delay care, and a privacy breach can harm real people. Frame your answers around patient safety and patient trust.

---

## Module 1: Decode the posting

| Duty | What it really means | Entry-level evidence |
| --- | --- | --- |
| **Alerts:** monitor and triage warnings from the network, patient-record platforms and hospital systems | Watch the SIEM and security tools; decide what's real and urgent | SOC lab triage; course capstone |
| **Incidents:** investigate and document security events, **including suspected HIPAA violations** | Security incidents (malware, phishing) **and** privacy incidents (e.g., someone viewing a patient record without a job reason) | An incident write-up |
| **Reporting:** share findings, fixes and lessons learned | Clear incident reports and recommendations | A sample incident report |
| **Help desk:** first point of contact for security tickets and questions | Phishing reports, access questions, "is this safe?" questions | Help desk or customer service experience |
| **Upkeep:** patching, vulnerability scans, policies, response plans | Support the security team's ongoing work | Vulnerability scan lab |
| **Compliance and training:** HIPAA/HITECH audits, risk assessments, awareness sessions | Gather evidence, help with risk assessments, teach staff | Evidence package; a training session you delivered |
| **Threat news:** keep up with attacks aimed at healthcare | Ransomware, phishing and medical device threats to hospitals | Your threat-intel sources |

**Healthcare security context:**

| Topic | What to know |
| --- | --- |
| **HIPAA Privacy Rule** | Protects patients' health information (PHI); access should follow the "minimum necessary" principle |
| **HIPAA Security Rule** | Requires administrative, physical and technical safeguards for electronic PHI, including access controls and **audit controls** |
| **Breach Notification Rule** | When unsecured PHI may have been improperly used or disclosed, the organization assesses the risk using four factors: (1) the nature and extent of the PHI, (2) who received or saw it, (3) whether it was actually acquired or viewed, and (4) how much the risk was mitigated |
| **HITECH** | Strengthened HIPAA enforcement and breach notification requirements |
| **EHR platforms** | Epic and Oracle Health (Cerner) are common. They keep **audit logs** of who opened which patient record, which is how privacy investigations work |
| **Inappropriate access ("snooping")** | Staff viewing records without a work reason, e.g., a coworker's, a family member's, a neighbor's or a celebrity patient's record. A common type of hospital privacy incident |
| **Medical devices (IoMT)** | Infusion pumps, imaging systems and monitors often run old software and can't be patched easily, so segmentation and monitoring matter |
| **Healthcare threats** | Ransomware, phishing, business email compromise and third-party vendor breaches are major risks for hospitals |
| **Free healthcare resources** | HHS 405(d) "Health Industry Cybersecurity Practices" (HICP); Health-ISAC; HHS and CISA healthcare advisories |

**Activity (30 minutes):** For each duty, write one example from school, work, a course or a lab.

---

## Module 2: Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Alert triage in a SIEM | Critical | | |
| Antivirus / EDR investigation | High | | |
| Firewall log basics | High | | |
| Incident investigation and documentation | Critical | | |
| Privacy incident investigation (EHR access review) | High | | |
| HIPAA Privacy, Security and Breach Notification basics | Critical | | |
| HITECH basics | Medium | | |
| Phishing analysis | High | | |
| Vulnerability scanning and patching support | Medium | | |
| Risk assessment and audit evidence | Medium | | |
| Security awareness training delivery | Medium | | |
| Help desk / ticketing | High | | |
| Epic or Cerner familiarity | Nice to have | | |
| Medical device security awareness | Nice to have | | |
| Security+ or HCISPP | Nice to have | | |

---

## Module 3: Healthcare SOC lab (weeks 1–8)

Use **made-up data only**. Never use real patient information. Plan on 8 weeks at 5–7 hours a week.

**Tools:** a free SIEM (Wazuh, Elastic, Security Onion or Splunk Free); a Windows VM with Sysmon; Atomic Red Team; Nessus Essentials or OpenVAS; a spreadsheet; a free phishing analysis approach (email headers, URL and attachment analysis in a safe environment).

| Week | Practice | Skills it proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build a small SIEM lab; forward Windows and firewall logs | SIEM basics | Diagram |
| 2 | **Alert triage:** run safe attack simulations; triage each alert; decide true/false positive; map to MITRE ATT&CK | Triage | Triage log |
| 3 | **Phishing:** analyze 3 sample phishing emails (headers, links, sender); write a ticket response to the employee who reported each | Phishing, help desk | Ticket responses |
| 4 | **EHR privacy investigation (fictional):** create a made-up EHR audit log (user, patient ID, timestamp, action, department). Hide suspicious patterns in it: an employee opening a coworker's record, records of patients who share the employee's last name, a "VIP" record opened by staff with no care relationship, and after-hours bulk viewing. Find them | Privacy incident detection | Analysis spreadsheet |
| 5 | **HIPAA incident write-up (fictional):** for one finding from week 4, write an incident report: what happened, evidence, policy violated, the **four-factor breach risk assessment**, recommended next steps (HR/privacy officer referral, retraining, access changes), and lessons learned | HIPAA documentation | Incident report |
| 6 | **Vulnerability scan:** scan your lab; prioritize findings; write a patch recommendation memo; add a note on why medical devices often can't be patched and what compensating controls (segmentation, monitoring) help | Upkeep, medical devices | Scan report + memo |
| 7 | **Compliance and risk:** a mini risk assessment (5 risks: ransomware, phishing, snooping, unpatched devices, vendor breach) with likelihood, impact and controls; map 5 controls to HIPAA Security Rule safeguards | Risk, audit support | Risk register + control map |
| 8 | **Awareness training:** a 10-minute training for clinical staff on phishing and patient privacy (no snooping, lock screens, report suspicious emails); practice delivering it | Training | Slides or one-pager |
| Stretch | **Threat brief:** a one-page summary of current healthcare threats from HHS, CISA or Health-ISAC sources | Threat news | Brief |

**If you've completed a course case on a fictional patient-record snooping investigation** (for example, a privacy-incident case in your SOC course): it maps directly to this posting's duty to investigate and document suspected HIPAA violations. Present it as **fictional coursework**, not tied to any real hospital, and use it as an interview STAR story.

> **Recruiter truth #2:** Privacy investigations are a big part of hospital security work and many applicants don't know they exist. Explaining how EHR audit logs reveal inappropriate access, and how a breach risk assessment works, sets you apart.

---

## Module 4: Certifications and learning

| Credential | Why | Priority |
| --- | --- | --- |
| **CompTIA Security+** | Named in the posting; the standard entry cert. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| **HCISPP** (ISC2) | Named; healthcare security and privacy. Check ISC2's current experience requirements | High (stands out) |
| CompTIA CySA+ | SOC analysis, after Security+ | Medium |
| ISC2 Certified in Cybersecurity (CC) | Low-cost starter | Optional |
| HIPAA training certificate | Shows HIPAA basics | Optional |

**Free learning:** HHS's HIPAA Privacy, Security and Breach Notification Rule summaries; HHS 405(d) HICP; Health-ISAC public resources; CISA healthcare guidance.

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Know HIPAA | Completed HIPAA Privacy, Security and Breach Notification training; applied the four-factor risk assessment in a fictional privacy-incident case |
| Did a SOC course | Completed a SOC and incident response program; investigated a simulated incident and wrote the full report (capstone) |
| Used a SIEM | Built a home SIEM lab; triaged 20 simulated alerts and mapped them to MITRE ATT&CK (lab) |
| Investigated access | Analyzed a fictional EHR audit log to identify inappropriate record access by job role, last name and time patterns (coursework) |
| Did help desk | Answered 30+ user tickets a day, including phishing reports and account issues |
| Trained users | Delivered a phishing and privacy awareness session to 20 staff |

**Before applying (to this or similar roles):**

- [ ] Check whether the posting is still open; if it's closed, search for similar hospital Security Analyst I roles
- [ ] Location: on-site or hybrid; plan for relocation if not local
- [ ] Resume shows SIEM, endpoint, firewall exposure, HIPAA basics and communication
- [ ] Course and lab work labeled clearly as coursework or lab
- [ ] Security+ earned or scheduled

---

## Module 6: Interview prep

**Technical and healthcare questions:**

1. Walk us through how you triage a security alert.
2. How would you investigate a report that an employee looked at a coworker's medical record?
3. What do EHR audit logs show, and how do you use them?
4. What are the four factors in a HIPAA breach risk assessment?
5. What's the difference between a security incident and a privacy incident?
6. How would you respond to an employee who reports clicking a phishing link?
7. Why are hospitals frequent ransomware targets?
8. Why are medical devices hard to secure, and what helps?
9. How would you explain safe data handling to a busy nurse in five minutes?
10. How do you stay current on healthcare cyber threats?

**Scenarios:**

1. An alert shows ransomware-like activity on a workstation in the emergency department.
2. A physician complains that a security control is slowing down patient care.
3. An employee repeatedly opens records of patients who share their last name.
4. A vendor managing imaging equipment requests remote access today.
5. You're asked to gather evidence for a HIPAA audit and some records are incomplete.

**Behavioral stories (STAR, 2 minutes each):** a course or capstone investigation; handling confidential information; explaining something technical simply; a stressful situation handled calmly; teamwork; learning a tool quickly; a mistake you owned.

**Questions to ask:**

- What does a typical day look like for a Security Analyst I here?
- Which SIEM, EDR and EHR platforms does the team use?
- How does security work with the privacy officer on HIPAA investigations?
- How is on-call handled?
- What training or certification support is offered?

---

## Module 7: Offer stage

1. **Pay:** $65,000 – $80,000 a year. In the New York City area, compare that with local living costs.
2. **Benefits:** not listed. Ask about health, retirement, PTO and education support.
3. **Schedule:** confirm the 7.5-hour day shift, hybrid options and on-call frequency.
4. **Background checks:** expect healthcare-standard background checks and possibly health screenings required for hospital staff.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; HIPAA rule summaries | Gap table; notes |
| 2 | Lab week 1 (SIEM); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (triage); **apply** (this or similar roles) | Triage log; applications |
| 4 | Lab week 3 (phishing) | Ticket responses |
| 5 | Lab week 4 (fictional EHR audit log) | Analysis |
| 6 | Lab week 5 (HIPAA incident write-up) | Incident report |
| 7 | Lab week 6 (vulnerability scan, medical devices) | Scan memo |
| 8 | Lab weeks 7–8 (risk, awareness training) | Risk register; training |
| 9 | Security+ study; questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Threat brief; offer research | Interview-ready |

**Final readiness check:**

- [ ] Posting status checked; similar roles identified
- [ ] SIEM triage, phishing, EHR access analysis, HIPAA incident report, scan memo, risk register and training ready
- [ ] Can explain HIPAA basics and the four-factor breach risk assessment
- [ ] Security+ earned or scheduled; HCISPP considered
- [ ] Seven STAR stories practiced
- [ ] Benefits and on-call questions ready

---

## Sources

- Summary of the Indeed posting for Security Analyst I, Richmond University Medical Center (provided by the user; original listing on Indeed and TealHQ)
