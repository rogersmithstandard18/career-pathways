# SOC Analyst (Williams International): Career Lesson Plan

**Job posting:** [soc-analyst-williams-international.md](../jobs/soc-analyst-williams-international.md)

*Prepared December 22, 2026 · Pontiac, MI 48341*

---

## How to use this plan

This is a 12-week course for an **early-career SOC candidate** targeting Williams International's **SOC Analyst** role. Williams International is a privately owned company that develops and manufactures **jet engines for military and commercial aircraft**, so this SOC protects a defense manufacturer.

This is a **Tier 1** job: monitor the SIEM, EDR and dashboards; triage alerts; investigate phishing; review logs (including AWS and Azure cloud logs); document everything; and escalate real threats. Unusually, the posting says **home labs and capture-the-flag (CTF) platforms** "highly differentiate candidates," which makes it a strong match for graduates of a hands-on SOC program.

| The role at a glance | |
| --- | --- |
| Employer | Williams International (aerospace / jet engines, military and commercial) |
| Title | SOC Analyst |
| Location | Pontiac, MI 48341; on-site or hybrid isn't stated. **Ask** |
| Pay | **Not listed** in the text provided. **Ask the recruiter for the range** |
| Education | Bachelor's in cybersecurity, CS, IT, **or equivalent hands-on experience** |
| Key requirement | **Minimum 1 year of hands-on experience navigating and querying SIEM platforms** (e.g., Splunk, Elastic, Wazuh) and **EDR/XDR agents** (e.g., Defender for Endpoint) |
| Other requirements | OSI model, TCP/IP, DNS, HTTP, SMTP, SSH, basic routing/switching; Windows Active Directory and Linux log review; MITRE ATT&CK or Cyber Kill Chain basics |
| Citizenship and clearance | **U.S. citizenship required**; must be able to obtain a **U.S. government security clearance** if needed |
| Preferred | **Security+, CySA+, GSEC or Cisco CyberOps Associate**; reading or modifying Python, PowerShell or Bash scripts; **home labs / CTF** (TryHackMe, Hack The Box, Blue Team Labs Online) |
| Pre-employment | Drug-free workplace; pre-employment drug testing, **including marijuana**, even though recreational marijuana is legal in Michigan |

**By the end you will be able to:**

1. Explain Tier 1 SOC work at a defense manufacturer.
2. Triage high-volume alerts and separate false positives from real events.
3. Investigate phishing reports safely with header, URL and attachment analysis.
4. Review logs from firewalls, IDS/IPS, Active Directory, endpoints and AWS/Azure.
5. Write clear escalation tickets.
6. Show your home lab and CTF work as real evidence in your application and interview.

> **Recruiter truth #1:** This posting literally names TryHackMe, Hack The Box and Blue Team Labs Online. That's a hiring manager telling you that **hands-on practice counts**. Bring proof: completed paths, rooms, badges, write-ups and a lab you can describe.

---

## Module 1: Decode the posting

| Responsibility | What it really means | Evidence the panel wants |
| --- | --- | --- |
| **Alert monitoring:** SIEM, EDR and network dashboards | Watch the consoles and work the queue | SIEM/EDR experience (work or lab) |
| **Triage and classification:** filter false positives from high-volume alerts | Quickly decide what's real and categorize it | A triage log with your reasoning |
| **Incident escalation** with clear technical documentation | Hand off to Tier 2/3 with everything they need | Sample escalation tickets |
| **Log analysis:** firewalls, IDS/IPS, Active Directory, endpoints, **cloud (AWS/Azure)** | Read many log types and connect the dots | Log analysis examples, including cloud |
| **Phishing investigations:** headers, attachments, URLs **in a secure sandbox** | Analyze reported emails safely | Phishing write-ups |
| **Ticketing and documentation** (Jira, ServiceNow) | Record every step and finding | Ticket samples |

**Defense manufacturer context:**

| Topic | What to know |
| --- | --- |
| **Sensitive technical data** | Engine designs and defense-related data can be subject to export controls (such as ITAR), which is one reason U.S. citizenship is required |
| **DoD contractor security rules** | Defense contractors must protect Controlled Unclassified Information (CUI) under NIST SP 800-171, and the DoD's **CMMC** program is being phased into contracts to verify those protections |
| **Likely threats** | Phishing, credential theft, nation-state espionage targeting intellectual property, and ransomware |
| **Clearance** | You don't need one to start, but you must be eligible if the job requires it. The posting links the federal adjudicative guidelines (SEAD-4), which cover topics such as criminal conduct, drug involvement, finances, foreign influence and honesty |

**Activity (30 minutes):** For each responsibility, write one example from work, a course, your capstone, a lab or a CTF platform.

---

## Module 2: Eligibility and self-assessment

**Eligibility:**

- [ ] **U.S. citizen**, and comfortable going through a security clearance investigation if required.
- [ ] **Drug test**, including marijuana.
- [ ] **Location:** Pontiac, MI. Confirm on-site vs. hybrid, and plan for relocation if needed.
- [ ] **Degree or equivalent hands-on experience.**
- [ ] **1 year of hands-on SIEM/EDR experience.** Be honest about what counts: a SOC or IT security job clearly counts. Extensive, documented lab and CTF work may help, but say clearly that it's lab experience. Some employers will accept it as equivalent and some won't.

**Scale:** 0 = none · 1 = studied · 2 = practiced in labs/CTFs · 3 = used at work · 4 = used at work independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| SIEM querying (Splunk SPL, Elastic/KQL, Wazuh) | Critical | | |
| EDR/XDR investigation (e.g., Defender for Endpoint) | Critical | | |
| Alert triage and false-positive filtering | Critical | | |
| Phishing analysis (headers, URLs, attachments, sandbox) | Critical | | |
| Windows AD logs | High | | |
| Linux logs | High | | |
| Firewall and IDS/IPS logs | High | | |
| AWS and Azure logs (CloudTrail, Entra ID sign-ins, etc.) | High | | |
| Networking: OSI, TCP/IP, DNS, HTTP, SMTP, SSH, routing basics | Critical | | |
| MITRE ATT&CK / Cyber Kill Chain | High | | |
| Ticket documentation (Jira, ServiceNow) | High | | |
| Script reading (Python, PowerShell, Bash) | Preferred | | |
| Security+, CySA+, GSEC or CyberOps Associate | Preferred | | |
| Home lab / CTF activity | Preferred (highly valued) | | |

---

## Module 3: SOC lab and practice platform plan (weeks 1–8)

Combine a **home lab** (to show you can build and query) with **practice platforms** (to show volume and consistency). Plan on 8 weeks at 6–8 hours a week. Use only safe simulations, practice data and your own systems.

**Home lab tools (free):** Splunk Free or Elastic or Wazuh; Windows Server domain controller + Windows 11 client with Sysmon; Ubuntu server; pfSense with Suricata; Atomic Red Team; a free Microsoft Defender or Azure/AWS trial account (with budget alerts) for cloud logs; a safe, isolated environment for email and file analysis.

**Practice platforms:** TryHackMe, Hack The Box and Blue Team Labs Online are named in the posting; each has SOC and blue-team content (check current paths and pricing).

| Week | Home lab | Practice platform | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build the lab; forward Windows, Linux and firewall logs to the SIEM | Start a SOC Level 1 / blue team path | Diagram; platform progress |
| 2 | **SIEM queries:** write 10 saved searches in your SIEM's query language (failed logins, new admin accounts, PowerShell activity, unusual outbound connections) | SIEM-focused rooms or labs | Query library |
| 3 | **Triage practice:** run safe Atomic Red Team tests; triage each alert; mark true/false positive; map to ATT&CK | Alert triage challenges | Triage log |
| 4 | **Phishing:** analyze sample phishing emails (headers, SPF/DKIM/DMARC results, URL reputation, attachments in a safe sandbox); write ticket responses | Phishing analysis labs | 3 phishing write-ups |
| 5 | **Active Directory:** simulate password spraying and a new privileged group member; investigate in Windows logs | AD-focused investigations | Investigation notes |
| 6 | **Cloud logs:** in a free cloud account, generate sign-in and API activity; review logs (e.g., CloudTrail or Entra ID sign-in logs); spot a risky action | Cloud security rooms | Cloud log analysis |
| 7 | **Escalation tickets:** write 5 tickets in a Jira-style format: summary, timeline, IOCs, evidence, ATT&CK technique, severity, recommended action | Investigation write-ups | 5 tickets |
| 8 | **Scripting:** read and explain 3 suspicious scripts safely; write a short Python or PowerShell script that automates a repetitive task (e.g., parsing a log or extracting IOCs) | Scripting rooms | Script on GitHub |
| Stretch | A one-page "my SOC lab" portfolio page with diagram, tools, sample queries and lessons learned | Platform certificates or badges | Portfolio page |

**If you've completed a SOC course with an incident triage capstone,** turn it into an escalation ticket (week 7 format) and a STAR story. It maps directly to "triage, classify and escalate with clear documentation."

> **Recruiter truth #2:** Write short public or private write-ups of your best practice investigations (without sharing answers for active challenges where that's against the platform's rules). Write-ups show your reasoning, which is what interviewers really evaluate.

---

## Module 4: Certifications

| Credential | Why | Priority |
| --- | --- | --- |
| **CompTIA Security+** | Named. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| **CompTIA CySA+** | Named; built for SOC analysts | High (next) |
| **GIAC GSEC** | Named; respected but expensive | Optional |
| **Cisco CyberOps Associate** | Named; SOC-focused | Medium |
| Splunk or Microsoft security credentials | Tool-specific proof | Optional |

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Used Splunk | Wrote 10+ Splunk SPL searches for failed logins, privilege changes and suspicious PowerShell in a home SOC lab |
| Know EDR | Investigated simulated attacks with Microsoft Defender for Endpoint, using process trees and device timelines (trial lab) |
| Did phishing analysis | Analyzed 25+ phishing samples: headers, SPF/DKIM/DMARC, URLs and sandboxed attachments; documented verdicts |
| Did CTFs | Completed a Blue Team Labs Online / TryHackMe SOC path with 40+ investigations; published 5 write-ups |
| Analyzed cloud logs | Reviewed AWS CloudTrail and Entra ID sign-in logs to detect risky actions (lab) |
| Escalated incidents | Wrote structured escalation tickets with timelines, IOCs and ATT&CK mapping (course capstone) |
| Scripting | Wrote a Python script that extracts IOCs from logs and outputs a CSV for investigation |

**Put on your resume:** a link to your GitHub or portfolio page, your platform profile (if public), and your certifications. State "U.S. citizen" near the top.

**Before applying:**

- [ ] U.S. citizen; comfortable with a possible clearance investigation and drug test
- [ ] Location and work model confirmed
- [ ] SIEM/EDR experience described honestly (work vs. lab)
- [ ] Home lab and CTF evidence linked
- [ ] Security+ earned or scheduled

---

## Module 6: Interview prep

**Technical questions:**

1. Walk us through how you triage a SIEM alert from start to finish.
2. How do you decide an alert is a false positive?
3. Write a query to find failed logins followed by a success for the same account.
4. How do you analyze a reported phishing email? What do SPF, DKIM and DMARC tell you?
5. An EDR alert shows `rundll32.exe` making a network connection. What do you check?
6. Which Windows event IDs matter for logins, account creation and group changes?
7. What would you look for in AWS or Azure logs after a suspicious sign-in?
8. Explain the OSI model and where DNS, HTTP and SMTP sit.
9. How does MITRE ATT&CK help in triage?
10. What goes into a good escalation ticket?

**Scenarios:**

1. Twenty employees report the same phishing email within 10 minutes.
2. An engineer's account signs in from two countries an hour apart.
3. A server starts making DNS requests to a long random-looking domain.
4. Your queue has 200 alerts at the start of a shift.
5. A Tier 2 analyst says your escalation lacked key details.

**Behavioral stories (STAR, 2 minutes each):** your capstone or best lab investigation; learning a new tool fast; documenting carefully; working through high volume; handling confidential information; teamwork with senior analysts; a mistake you owned.

**Questions to ask:**

- What's the pay range for this role?
- Is the role on site or hybrid, and what are the shift hours?
- Which SIEM and EDR platforms does the team use?
- How large is the SOC, and how are Tier 1, 2 and 3 organized?
- Does the team support CMMC or NIST 800-171 compliance work?
- What does growth look like from Tier 1?

---

## Module 7: Offer stage

1. **Pay:** not listed. Ask early, and compare with other Tier 1 SOC offers in the Detroit area.
2. **Schedule:** confirm hours, any shift work and on-call expectations.
3. **Clearance:** ask whether a clearance is expected for this role and who sponsors it.
4. **Drug test:** includes marijuana.
5. **Training:** ask about certification support (CySA+, GSEC) and training budgets.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Module 2 eligibility; Modules 1 and 2 self-assessment; start a practice platform path | Go/no-go; gap table |
| 2 | Lab week 1 (build); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (SIEM queries); **apply** | Query library; application |
| 4 | Lab week 3 (triage) | Triage log |
| 5 | Lab week 4 (phishing) | Write-ups |
| 6 | Lab week 5 (Active Directory) | Notes |
| 7 | Lab week 6 (cloud logs) | Cloud analysis |
| 8 | Lab weeks 7–8 (tickets, scripting) | Tickets; script |
| 9 | Security+ study; technical questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Portfolio page; offer research | Interview-ready |

**Final readiness check:**

- [ ] Eligible: U.S. citizen, clearance-ready, drug test, location
- [ ] Lab: query library, triage log, phishing write-ups, AD and cloud analysis, 5 tickets, script
- [ ] Practice platform progress and write-ups
- [ ] Capstone rewritten as an escalation ticket
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories practiced
- [ ] Pay range requested

---

## Sources

- Williams International job posting: SOC Analyst, Pontiac, MI (provided, via Indeed)
