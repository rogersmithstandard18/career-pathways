# Cyber Security Analyst I (Electric Cooperative): Career Lesson Plan

**Job posting:** [cyber-security-analyst-i-electric-cooperative.md](../jobs/cyber-security-analyst-i-electric-cooperative.md)

*Prepared December 22, 2026*

> **About this posting:** this plan is based on a **paraphrased summary** of a 2026 posting for Cyber Security Analyst I at Seminole Electric Cooperative in Tampa, FL. It isn't the employer's original text. This plan isn't affiliated with or endorsed by Seminole Electric. Any practice cases mentioned are **fictional**. **Don't confuse this Level I job with the employer's separate Cyber Security Analyst II/III posting**, which is a higher-level role with a different pay range. Use this plan to prepare for similar entry-level security analyst roles at electric utilities and cooperatives.

---

## How to use this plan

This is a 12-week course for an **entry-level security candidate** targeting a Cyber Security Analyst I job at an electric cooperative. Electric cooperatives generate or deliver power to member utilities, so they fall under the **NERC CIP** standards that protect the power grid.

The role mixes SOC-style monitoring, incident support, reporting, security awareness, user support and **NERC CIP compliance**, all **under direct supervision**. It's a good fit for graduates of a SOC and incident response program who have a degree, or for IT professionals with substantial experience.

| The role at a glance | |
| --- | --- |
| Employer (example posting) | Seminole Electric Cooperative, Tampa, FL 33618 |
| Title | Cyber Security Analyst I |
| Level | Entry level; works under direct supervision |
| Pay | **Not published by the employer.** Third-party **estimates**: Glassdoor $69K–$92K; Vaia $60K–$80K. Treat these as estimates only and ask the recruiter for the actual range |
| Schedule | Full-time, **on site**; some travel; after-hours work; **24/7 on-call support** |
| Education | Related bachelor's degree. **Two years of similar experience can replace each year of school**, so roughly **8 years of experience would substitute for a four-year degree** |
| Skills | Basics of cybersecurity, networking, SIEM and Windows administration; Microsoft Office; communication; problem solving |
| Driving | Valid driver's license and acceptable driving record |
| Not listed | Certifications, minimum years of experience, benefits |

**By the end you will be able to:**

1. Explain security work at an electric cooperative and why NERC CIP shapes it.
2. Monitor firewalls, switches and a SIEM for signs of incidents.
3. Support incident containment, response and recovery.
4. Run parts of a security awareness program, including phishing education.
5. Support NERC CIP compliance and audit evidence.
6. Write clear weekly progress reports and interview confidently.

> **Recruiter truth #1:** At a power utility, security protects the grid that keeps lights, hospitals and water systems running. Show that you take reliability and following procedures seriously, especially around compliance and on-call duties.

---

## Module 1: Decode the posting

| Duty | What it really means | Entry-level evidence |
| --- | --- | --- |
| **Monitoring:** firewalls, switches and the SIEM for signs of incidents or breaches | Review alerts and logs from network devices and the SIEM | SOC lab triage; course capstone |
| **Incidents:** help with containment, response and recovery | Support senior staff during incidents: isolate, collect evidence, restore | An incident exercise |
| **Reporting:** alerts, data and reports on request, plus a **weekly progress update** | Pull data, summarize findings, report your own work regularly | Sample reports |
| **Awareness:** run the security awareness program and support training | Phishing education, training content, campaigns | Training you created |
| **Reviews and support:** security reviews, fixes, projects, user requests | General security support across IT | Help desk or IT support experience |
| **Compliance:** support **NERC CIP** work, including audits | Gather evidence, follow CIP procedures, help prepare for audits | Evidence package |
| **Threat news:** follow threats, technology and trends | Especially threats to energy and utilities | Threat brief |

**NERC CIP basics:**

NERC CIP is a set of mandatory cybersecurity standards for the North American bulk electric system. Entry-level analysts should know what the main topics cover:

| Area | Plain meaning |
| --- | --- |
| Asset identification and categorization | Which cyber systems matter most to the grid |
| Security management controls | Policies and leadership responsibilities |
| Personnel and training | Background checks and required security training for people with access |
| Electronic security perimeters | Network boundaries and controlled access points around critical systems |
| Physical security | Protecting the rooms and sites that hold critical cyber systems |
| System security management | Ports and services, patching, malware prevention, logging, account management |
| Incident reporting and response | Planning, reporting and testing incident response |
| Recovery plans | Backups and restoring critical systems |
| Configuration change management | Tracking baselines and changes |
| Information protection | Protecting sensitive grid system information |
| Supply chain risk | Managing security risk from vendors |

> **Recruiter truth #2:** In NERC CIP work, **"if it isn't documented, it didn't happen."** Auditors check evidence, and penalties can be significant. Careful records, timestamps and following procedures exactly are core job skills.

**Activity (30 minutes):** For each duty, write one example from work, school, a course or a lab.

---

## Module 2: Eligibility and self-assessment

**Eligibility:**

- [ ] Related bachelor's degree, **or** about two years of similar experience per year of school (about 8 years total without a degree)
- [ ] On site in Tampa (plan relocation if needed); some travel
- [ ] Available for after-hours work and 24/7 on-call
- [ ] Valid driver's license and acceptable driving record
- [ ] Ready for background checks (utilities with NERC CIP access typically require personnel risk assessments)

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Cybersecurity fundamentals | Critical | | |
| Networking (firewalls, switches, VLANs, TCP/IP) | Critical | | |
| SIEM monitoring | Critical | | |
| Windows administration (AD, Group Policy, event logs) | High | | |
| Incident response support | High | | |
| Phishing analysis and awareness training | High | | |
| Reporting and weekly status updates | High | | |
| NERC CIP awareness | High | | |
| Compliance evidence collection | High | | |
| User support | Medium | | |
| Microsoft Office (Excel, PowerPoint, Word) | Medium | | |
| Security+ (not required, but helpful) | Nice to have | | |

---

## Module 3: Utility SOC and compliance lab (weeks 1–8)

Use **made-up data and safe simulations only**. Plan on 8 weeks at 5–7 hours a week.

**Tools (free):** a SIEM (Wazuh, Elastic, Security Onion or Splunk Free); pfSense firewall; a managed switch or virtual switches; Windows Server domain controller and Windows 11 client with Sysmon; Atomic Red Team; GoPhish **in your own lab only**; Excel or a free BI tool.

| Week | Practice | Matches duty | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build the lab; send firewall, switch and Windows logs to the SIEM | Monitoring | Diagram |
| 2 | **Network monitoring:** trigger firewall blocks, port scans and switch events; investigate them in the SIEM | Firewalls, switches, SIEM | Triage log |
| 3 | **Windows security:** investigate failed logins, new admin accounts and Group Policy changes in event logs | Windows admin | Investigation notes |
| 4 | **Incident exercise:** a phishing email leads to a stolen password and suspicious login. Support containment (reset, revoke sessions, block sender), response and recovery; write the incident report | Incident support | Incident report |
| 5 | **Awareness program:** build a quarterly plan with a lab phishing simulation, a fake-login-page lesson, a short training and a newsletter item on utility-targeted threats | Awareness | Program plan + training |
| 6 | **NERC CIP evidence (practice):** pick 5 controls (account management, patching, malware prevention, logging, training records); build an evidence package with timestamps, screenshots and a short narrative for each | Compliance | Evidence package |
| 7 | **Reporting:** a weekly progress update (work completed, open items, risks, next week); a monthly metrics dashboard (alerts, incidents, phishing click rate, patch status) | Reporting | Weekly update + dashboard |
| 8 | **Threat brief:** one page on current threats to electric utilities from public sources (e.g., CISA, E-ISAC public materials, DOE) | Threat news | Brief |
| Stretch | **Change management:** document a configuration baseline for a server and a change record for a proposed firewall rule | CIP change management | Baseline + change record |

**If you've completed a course case on a fictional phishing or fake login page incident:** it maps to two duties in this posting: **helping respond to incidents** and **running the security awareness program**. Present it as **fictional coursework**, not connected to this employer or its staff.

> **Recruiter truth #3:** The weekly progress update is easy to overlook, but it's in the posting. A clean, one-page sample update shows a supervisor you'll make their job easier.

---

## Module 4: Certifications

The posting doesn't list certifications, but these help an entry-level candidate stand out:

| Credential | Why | Priority |
| --- | --- | --- |
| CompTIA Security+ | Standard entry security cert. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| CompTIA Network+ | Networking fundamentals (firewalls, switches) | Medium–High |
| CompTIA CySA+ | SOC analysis, later | Later |
| ISA/IEC 62443 or other OT security training | Grid and industrial control systems awareness | Optional |
| NERC CIP training courses | Compliance knowledge | Optional |

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Monitored networks | Monitored firewall, switch and Windows logs in a SIEM lab; triaged 25 simulated events (lab) |
| Did incident response | Supported containment and recovery for a simulated phishing-led account compromise; wrote the incident report (course capstone) |
| Ran training | Built a quarterly security awareness plan with phishing simulations and a fake-login-page lesson (lab) |
| Did compliance | Built a practice compliance evidence package for 5 controls with timestamps and narratives (lab) |
| Wrote reports | Produced weekly progress updates and a monthly security metrics dashboard |
| Supported users | Resolved 30+ IT and security tickets a week, including phishing reports |

**Before applying:**

- [ ] Degree or experience substitution clearly shown
- [ ] On-site, on-call and driving requirements workable
- [ ] Applying to the **Level I** posting, not the II/III posting
- [ ] Course and lab work labeled clearly
- [ ] Security+ earned or scheduled

---

## Module 6: Interview prep

**Technical and utility questions:**

1. Walk us through how you'd investigate a firewall alert in the SIEM.
2. Which Windows event IDs would you check for suspicious logins or new admin accounts?
3. How would you support containment of a compromised account?
4. What is NERC CIP, and why does it matter to an electric cooperative?
5. What makes good compliance evidence?
6. How would you design a phishing awareness campaign for field and office staff?
7. What goes into a good weekly progress update?
8. What threats are aimed at electric utilities today?
9. How do you handle being on call?
10. How do you prioritize user requests vs. security alerts?

**Scenarios:**

1. Several employees report a convincing fake login page for the company portal.
2. The SIEM shows repeated blocked connections from an internal host to an unusual external address.
3. An auditor asks for proof that a training requirement was met, and a record is missing.
4. You're paged at 2 a.m. about a possible incident.
5. A manager asks you to skip a documented change process to fix something quickly.

**Behavioral stories (STAR, 2 minutes each):** a course or capstone investigation; following procedures carefully; documenting work accurately; teaching or training others; handling a stressful situation; learning quickly; a mistake you owned.

**Questions to ask:**

- What's the actual pay range for Level I?
- How does on-call rotate, and what are typical after-hours issues?
- How much of the role is NERC CIP compliance vs. monitoring and incidents?
- What tools does the team use for SIEM and awareness training?
- What does the path to Analyst II look like?

---

## Module 7: Offer stage

1. **Pay:** not published. The third-party estimates ($60K–$92K across two sources) are rough. Get the real range from the recruiter.
2. **On-call:** ask about frequency and any on-call pay or time off.
3. **Benefits:** not listed. Cooperatives often have strong benefits; ask about retirement, health and training support.
4. **Background checks:** expect personnel checks tied to NERC CIP access.
5. **Growth:** ask how Level I analysts advance to II and III.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Module 2 eligibility; Modules 1 and 2 self-assessment; NERC CIP overview | Go/no-go; gap table |
| 2 | Lab week 1 (build); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (network monitoring); **apply** | Triage log; application |
| 4 | Lab week 3 (Windows security) | Notes |
| 5 | Lab week 4 (incident exercise) | Incident report |
| 6 | Lab week 5 (awareness program) | Program plan |
| 7 | Lab week 6 (compliance evidence) | Evidence package |
| 8 | Lab weeks 7–8 (reporting, threat brief) | Weekly update; brief |
| 9 | Security+ study; questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Change management stretch; offer research | Interview-ready |

**Final readiness check:**

- [ ] Eligible: degree or substitution, on site, on-call, driving
- [ ] Lab: triage log, Windows investigation, incident report, awareness plan, evidence package, weekly update, threat brief
- [ ] Can explain NERC CIP basics
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories practiced
- [ ] Real pay range requested

---

## Sources

- Paraphrased summary of the 2026 Cyber Security Analyst I posting at Seminole Electric Cooperative (provided by the user), citing listings on Vaia (talents.vaia.com) and Glassdoor
- Pay estimates from Glassdoor and Vaia, as provided (not employer-published)
