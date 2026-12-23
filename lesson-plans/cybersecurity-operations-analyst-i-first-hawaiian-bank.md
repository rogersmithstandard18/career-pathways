# Cybersecurity Operations Analyst I (First Hawaiian Bank): Career Lesson Plan

**Job posting:** [cybersecurity-operations-analyst-i-first-hawaiian-bank.md](../jobs/cybersecurity-operations-analyst-i-first-hawaiian-bank.md)

*Prepared December 22, 2026*

---

## How to use this plan

This is a 12-week course for an **entry-level security candidate** targeting First Hawaiian Bank's **Cybersecurity Operations Analyst I** role. It asks for just **one year of IT experience** and an associate's degree (or equivalent experience), so it's within reach for help desk staff, IT generalists and graduates of a SOC or security program with some work history.

It's a **generalist** security operations job at a bank: first response to incidents, running security tools, log monitoring and vulnerability assessments, vendor management, policy updates, audit evidence and awareness training.

| The role at a glance | |
| --- | --- |
| Employer | First Hawaiian Bank |
| Title | Cybersecurity Operations Analyst I |
| Location | **Not stated in the text provided.** First Hawaiian Bank is based in Hawaii, so expect an on-site or hybrid role there unless the posting says otherwise. **Confirm location and remote options** |
| Hours | Monday–Friday, 8 a.m.–5 p.m. (may vary). If the role is in Hawaii, that's Hawaii time |
| Pay | **$54,000 – $70,000 a year**, depending on experience |
| Minimum | Associate's in IT or related, **or equivalent work experience**; **1 year of IT experience** including security, auditing or distributed systems |
| Preferred | Bachelor's in IT or similar; **Security+, CEH or CCNA** ("highly advantageous") |
| Key traits | Organization across multiple security reviews; communication and documentation; discretion with sensitive information; prioritization; data collection; **accurate incident tracking** |

**By the end you will be able to:**

1. Explain what a bank security operations analyst does and why banking adds extra rules.
2. Lead first response to an incident: document, contain, escalate.
3. Show hands-on skills in log monitoring, vulnerability assessment and tool administration.
4. Produce audit evidence and update a security policy.
5. Run a vendor issue and a security awareness campaign.
6. Interview confidently and weigh the offer, especially pay against cost of living.

> **Recruiter truth #1:** Count the words in the qualifications: organization, documentation, tracking, discretion. This bank wants a careful, organized analyst more than a tool wizard. Show both, but lead with reliability.

---

## Module 1: Decode the posting

| Duty | What it really means | Entry-level evidence |
| --- | --- | --- |
| **Lead initial response to incidents; document and escalate** | First responder: confirm the problem, contain what you can, record everything, hand off with a clear summary | Capstone or lab incident; help desk escalations |
| **Manage daily operations of security tools; keep them updated** | Check that EDR, SIEM, email filtering and scanners are healthy, updated and working | Tools you've administered (lab counts) |
| **Oversee vendor relationships; resolve issues; maintain service standards** | Open vendor tickets, follow up, track whether vendors meet their commitments | Vendor tickets you've managed |
| **Update security policies; guide business units** | Keep policies current and answer "can we do this?" questions from departments | A policy you wrote or updated |
| **Evidence collection for audits** | Gather screenshots, reports and logs that prove controls work for auditors and examiners | An evidence package |
| **Investigate incidents with cross-functional teams** | Work with IT, fraud, legal, compliance and business units | Teamwork examples |
| **Monitor security logs; identify threats; regular vulnerability assessments** | SIEM review plus scanning and tracking remediation | SIEM lab; vulnerability scan |
| **Security awareness programs** | Phishing simulations, training content, newsletters | A training you delivered |
| **Stay current on trends** | Threat intel, especially threats to banks | Your news sources |
| **Meet enterprise SLAs** | Respond and resolve within agreed times | SLA-driven support experience |

**Banking context to know:**

| Topic | What to know |
| --- | --- |
| **Regulators and exams** | Banks are examined by federal and state regulators. The FFIEC (Federal Financial Institutions Examination Council) publishes IT examination guidance examiners use |
| **GLBA** | The Gramm-Leach-Bliley Act requires banks to protect customer financial information |
| **Third-party (vendor) risk** | Regulators expect banks to oversee vendors closely, which is why vendor management is in this job |
| **Fraud and social engineering** | Phishing, business email compromise, account takeover and wire fraud are top threats to banks and their customers |
| **Audit culture** | Internal audit, external audit and regulators all ask for evidence. Organized documentation is a core skill |
| **Card data** | If the bank processes cards, PCI DSS applies |

**Activity (30 minutes):** For each duty, write one example from work, school, a course or a lab.

---

## Module 2: How this job compares with the junior security market

Market data from a job-board analysis (freehire.me, updated December 22, 2026) looked at **2,854 open junior security postings that listed skills**. The most-mentioned skills were cybersecurity (63%), cloud (37%), incident response (24%), Linux (22%), Python (22%), automation (21%), AI (20%), SIEM (20%), networking (18%) and firewalls (17%). The source notes that "mentioned in" counts include nice-to-haves, so treat these numbers as a ceiling, not the bar.

What that means for this role:

| Skill | In this posting? | Market signal (junior postings mentioning it) | Takeaway |
| --- | --- | --- | --- |
| Incident response | ✅ Core duty | 24% | Your strongest overlap; build stories around it |
| SIEM / log monitoring | ✅ Core duty | 20% | Practice in a lab |
| Vulnerability management | ✅ Core duty | 16% | A scan-and-remediate lab is worth doing |
| Networking / firewalls | ✅ (CCNA preferred) | 18% / 17% | Network fundamentals pay off broadly |
| NIST / risk / audit | ✅ (audit evidence, policies) | NIST 15%; risk assessment 12% | Compliance skills are in demand beyond banks |
| Cloud | Not mentioned | 37% | Not needed here, but valuable for your next job |
| Python / automation | Not mentioned | 22% / 21% | A small script still sets you apart |

> **Recruiter truth #2:** This posting doesn't ask for cloud or Python, but many junior roles do. Build what *this* job needs first, then add one cloud and one scripting project so you're competitive for the next posting too.

---

## Module 3: Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| 1 year of IT experience | Required | | |
| Incident first response and escalation | Critical | | |
| Incident tracking and documentation | Critical | | |
| SIEM / log monitoring | High | | |
| Security tool administration (EDR, email security, scanners) | High | | |
| Vulnerability assessment | High | | |
| Vendor management | Medium | | |
| Policy writing and updates | Medium | | |
| Audit evidence collection | High | | |
| Security awareness training | Medium | | |
| Networking fundamentals | Medium | | |
| Organization and prioritization | Critical | | |
| Discretion with sensitive information | Critical | | |
| Security+, CEH or CCNA | Preferred | | |

---

## Module 4: Bank SOC lab (weeks 1–8)

Use **made-up data only**. Plan on 8 weeks at 5–7 hours a week.

**Tools (free):** a SIEM (Wazuh, Elastic, Security Onion or Splunk Free); Windows VM with Sysmon; Atomic Red Team; Nessus Essentials or OpenVAS; a ticket tracker (free Jira tier or a spreadsheet); a phishing simulation tool such as GoPhish **in your own lab only**.

| Week | Practice | Matches duty | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build a SIEM lab; forward Windows and firewall logs; write a daily tool health checklist (agents reporting, updates current, alerts flowing) | Tool operations | Diagram + checklist |
| 2 | **Log monitoring:** run safe attack simulations; triage alerts; map to MITRE ATT&CK | Log monitoring | Triage log |
| 3 | **Incident first response:** run a phishing-to-compromised-account scenario; document every step in a ticket; contain (reset password, revoke sessions); escalate with a clear summary | Incident response, tracking | Incident ticket + escalation note |
| 4 | **Vulnerability assessment:** scan your lab; prioritize by severity and exposure; track remediation in a spreadsheet; rescan to verify | Vulnerability assessments | Scan report + tracker |
| 5 | **Audit evidence:** pick 5 controls (MFA, patching, access reviews, logging, backups); build an evidence package with screenshots, exports and a short narrative per control | Audit evidence | Evidence package |
| 6 | **Policy and vendor:** update a sample "acceptable use" or "password and MFA" policy; write a vendor issue log for a made-up security tool vendor missing its SLA, with follow-up emails and escalation | Policies, vendors | Policy + vendor log |
| 7 | **Awareness program:** design a quarterly awareness plan (phishing simulation in your lab, short trainings, a newsletter on wire fraud and impersonation scams) | Awareness | Program plan + sample content |
| 8 | **Banking threat brief:** a one-page summary of current threats to banks from public sources (FBI, CISA, financial-sector advisories) | Stay current | Brief |
| Stretch | **Next-job skills:** a small Python script that parses logs or checks IOCs, and a cloud basics project (e.g., enabling logging in a free cloud account) | Market skills | Script + notes |

**If you've completed a SOC course with an incident triage capstone,** it maps directly to "lead initial response to cybersecurity incidents, documenting and escalating." Rewrite it as a one-page incident report and a STAR story.

---

## Module 5: Certifications

| Credential | Why | Priority |
| --- | --- | --- |
| **CompTIA Security+** | Named in the posting. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| **Cisco CCNA** | Named. The current CCNA (200-301 v1.1) can be taken until early February 2027, when v2.0 begins; check Cisco's site | Medium–High |
| **CEH** | Named; offensive security knowledge | Medium |
| CompTIA CySA+ | Strong next step for SOC work | Later |
| ISC2 Certified in Cybersecurity (CC) | Low-cost starter | Optional |

---

## Module 6: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Helped with security | Led first response for 15+ suspected phishing incidents as IT support; documented and escalated each within SLA |
| Used a SIEM | Built a home SIEM; triaged 20 simulated attacks and mapped them to MITRE ATT&CK (lab) |
| Did scans | Ran vulnerability scans and tracked remediation to closure, verifying fixes with rescans (lab) |
| Did audits | Built an audit evidence package for 5 security controls with screenshots and narratives (lab) |
| Worked with vendors | Managed vendor tickets for a ticketing platform; escalated an SLA miss and documented resolution |
| Organized | Tracked 300+ tickets a quarter with 99% accurate documentation |
| Did training | Created a phishing awareness newsletter and a 10-minute training for 40 employees |

**Before applying:**

- [ ] Confirm the location and remote options
- [ ] 1 year of IT experience clearly shown
- [ ] Security+, CCNA or CEH earned or scheduled
- [ ] Resume emphasizes documentation, tracking, organization and discretion
- [ ] Lab and course work labeled clearly

---

## Module 7: Interview prep

**Technical and role questions:**

1. Walk us through your first 15 minutes responding to a suspected incident.
2. How do you document an incident so someone else can pick it up?
3. How do you check that security tools are healthy and up to date?
4. How do you prioritize vulnerability scan findings?
5. What makes good audit evidence?
6. How would you handle a vendor that keeps missing its SLA?
7. A business unit asks for an exception to a security policy. What do you do?
8. How would you design a security awareness program for bank employees?
9. What threats worry you most for a bank?
10. How do you stay current on cybersecurity?

**Scenarios:**

1. A branch employee reports a suspicious email asking to change a customer's wire instructions.
2. The EDR console shows 20 machines haven't checked in for three days.
3. An auditor asks for evidence of quarterly access reviews, due tomorrow.
4. A scan finds a critical vulnerability on a server the owner says can't be rebooted this week.
5. You find sensitive customer data on a shared drive anyone can open.

**Behavioral stories (STAR, 2 minutes each):** an incident or urgent issue you handled; staying organized under a heavy workload; handling confidential information; working with a difficult vendor or customer; explaining something technical simply; learning something quickly; a mistake you owned.

**Questions to ask:**

- Which security tools does the team run day to day?
- What's the split between incident response, tool operations and compliance work?
- How large is the cybersecurity operations team?
- How often do audits and regulatory exams happen, and what's this role's part?
- What does growth look like from Analyst I?

---

## Module 8: Offer stage

1. **Pay:** $54,000 – $70,000 a year. If the role is based in Hawaii, compare it carefully with Hawaii's high cost of living, especially housing.
2. **Location and relocation:** confirm whether relocation support is offered if you're not local.
3. **Benefits:** not listed in the text provided; ask about health, retirement, PTO and certification support.
4. **Background check:** expect a thorough check, as is standard at banks.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Confirm location; Modules 1–3 | Gap table |
| 2 | Lab week 1 (SIEM, tool health); resume rewrite | Checklist; resume v1 |
| 3 | Lab week 2 (log monitoring); **apply** | Triage log; application |
| 4 | Lab week 3 (incident first response) | Incident ticket |
| 5 | Lab week 4 (vulnerability assessment) | Scan tracker |
| 6 | Lab week 5 (audit evidence) | Evidence package |
| 7 | Lab week 6 (policy, vendor) | Policy; vendor log |
| 8 | Lab weeks 7–8 (awareness, threat brief) | Program plan; brief |
| 9 | Security+ study; questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Stretch (Python, cloud); offer research | Interview-ready |

**Final readiness check:**

- [ ] Location confirmed and workable
- [ ] Incident ticket, scan tracker, evidence package, policy, vendor log and awareness plan ready
- [ ] Capstone rewritten as an incident report
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories emphasizing organization and discretion
- [ ] Pay compared against cost of living

---

## Sources

- First Hawaiian Bank job posting: Cybersecurity Operations Analyst I (provided)
- freehire.me junior security skills analysis, updated December 22, 2026 (provided)
