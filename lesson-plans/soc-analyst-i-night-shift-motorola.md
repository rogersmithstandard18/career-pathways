# SOC Analyst I, Night Shift (Motorola Solutions): Career Lesson Plan

**Job posting:** [soc-analyst-i-night-shift-motorola.md](../jobs/soc-analyst-i-night-shift-motorola.md)

*Prepared December 22, 2026 · San Antonio, TX · Global Security Operations Center (GSOC)*

---

## How to use this plan

This is a 12-week course for an **early-career SOC analyst** targeting Motorola Solutions' **SOC Analyst I (Night Shift)** role in its Global Security Operations Center. Motorola Solutions provides communications, video and security technology to **public safety agencies** and enterprises, so this SOC protects systems that police, fire, 911 centers and businesses depend on.

Skills-wise, this is a classic SOC Analyst I job and a strong fit for SOC and incident response graduates with some security or IT operations experience. But **check the eligibility requirements first** (Module 2). They rule out more candidates than the skills do.

| The role at a glance | |
| --- | --- |
| Employer | Motorola Solutions, Global Security Operations Center |
| Title | Security Operations Center (SOC) Analyst I (Night Shift) |
| Location | **San Antonio, TX**. **No relocation provided**; travel under 10% |
| Shift | **Night shift, rotating, Sunday–Saturday, 8 p.m.–8 a.m. Central** (12-hour shifts) |
| Pay | **$80,000 – $85,000** target base, plus incentive bonus plans |
| Benefits highlights | Medical/dental/vision, 401(k) with match, 10 paid holidays, generous PTO, employee stock purchase plan, paid parental and family leave |
| Must-haves | Bachelor's in CS, IT, cybersecurity or related; **1+ years in security operations or IT security operations**; **U.S. citizen able to obtain a security clearance** if required by government contract; authorized to work in the U.S. indefinitely (**no sponsorship**) |
| Background | Work in areas governed by the **FBI CJIS Security Policy**, requiring a **more stringent fingerprint background check** administered by Motorola Solutions' customers |
| Nice-to-haves | **Security+ or Network+**; **bilingual Spanish** (written and spoken); customer-facing threat reports; network traffic and packet analysis; security and networking fundamentals; SIEM, EDR, firewall, IDS/IPS; Windows and Linux process and command-line analysis; **reading scripts to spot malicious code** |
| Posted | About a month ago at the time of the listing. **Check that it's still open** |

**By the end you will be able to:**

1. Explain how a vendor's GSOC protects public safety and enterprise customers.
2. Triage alerts using SIEM, EDR, firewall, IDS/IPS and packet data.
3. Read suspicious scripts and command lines and explain what they do.
4. Write clear, customer-facing incident cases with risk levels and remediation steps.
5. Suggest alert tuning and playbook improvements.
6. Prepare for the background process, the night schedule and the interview.

> **Recruiter truth #1:** The posting stresses "Author detailed incident cases that clearly communicate threat vectors, risk levels, and actionable remediation steps to customers." Your writing is part of the product. Practice writing incident cases until they're clear enough for a customer to act on immediately.

---

## Module 1: Decode the posting

| Responsibility | What it really means | Evidence the panel wants |
| --- | --- | --- |
| Oversee and analyze real-time alerts; triage to isolate malicious activity | Work the alert queue across global customers | Triage experience (work, lab or capstone) |
| Investigate using **network traffic, system logs and packet captures** | Go beyond the alert: pull logs and PCAPs to confirm what happened | Packet analysis examples |
| **Author detailed incident cases for customers** | Write up threat vector, risk level and remediation steps in plain language | Sample incident cases |
| Work with senior analysts on **detection tuning, playbooks and orchestration** | Suggest fixes for noisy alerts and gaps in playbooks, with data | A tuning recommendation you made |
| Analyze telemetry from **SIEM, EDR, firewalls, IDS/IPS** on Windows and Linux | Correlate across tools to find anomalies | Tools you've used |
| **Interpret scripts and command-line output** | Read PowerShell, Bash, Python or batch commands and decide whether they're malicious | Script analysis examples |

**Context to know:**

| Topic | What to know |
| --- | --- |
| **Who the customers are** | Public safety agencies (police, fire, 911/emergency communications) and enterprises using Motorola Solutions' radio, video, command center and security products |
| **Why CJIS matters** | Police data falls under the FBI CJIS Security Policy, which requires strict background checks for anyone with access |
| **Motorola's tools** | The posting mentions detection technologies including "Priority Intelligence™" and "Assist," which are Motorola Solutions' own products. Read the company's public pages on them before interviewing |
| **Clearance** | You must be a U.S. citizen who *can obtain* a clearance if a government contract requires it. You don't need one already |
| **Global SOC, night shift** | Night analysts keep watch while most customers sleep and hand off cleanly to the day shift |

**Activity (30 minutes):** For each responsibility, write one example from work, a course, a lab or your capstone.

---

## Module 2: Eligibility check (do this first)

- [ ] **U.S. citizen**, able to obtain a security clearance if required.
- [ ] **Work authorization without sponsorship.**
- [ ] **CJIS fingerprint check:** a stricter background check run by Motorola's customers. If you have any criminal history and aren't sure, ask the recruiter how the process works before investing time.
- [ ] **Night shift:** rotating 8 p.m.–8 a.m. Central, any day of the week. Be honest with yourself about sleep, family and health.
- [ ] **Location:** San Antonio, with **no relocation help**. Budget for moving yourself if you're not local.
- [ ] **Bachelor's degree:** listed as a must-have, though the team also says it considers "equivalent practical experience alongside formal credentials." Without a degree, apply only if your experience is strong, and say so clearly.
- [ ] **1+ years of security operations or IT security operations:** this can include a SOC, NOC with security duties, help desk with security responsibilities, or security internships. Describe it accurately.

> **Recruiter truth #2:** Night shift SOC roles have high turnover, so managers look for candidates who've *chosen* nights for a reason (past night work, family schedule, preference). Say why the schedule works for you.

---

## Module 3: Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Alert triage | Critical | | |
| SIEM investigation | Critical | | |
| EDR process analysis | Critical | | |
| Firewall and IDS/IPS logs | High | | |
| Packet capture analysis (Wireshark, tcpdump, Zeek) | High | | |
| Windows and Linux command line | High | | |
| Reading and interpreting scripts | High | | |
| Customer-facing incident writing | Critical | | |
| Detection tuning recommendations | Medium | | |
| Playbooks and SOAR basics | Medium | | |
| Networking and security fundamentals | High | | |
| Spanish (written and spoken) | Nice to have | | |
| Security+ or Network+ | Nice to have | | |

---

## Module 4: GSOC lab (weeks 1–8)

Use **made-up data and safe simulations only**. Plan on 8 weeks at 6–8 hours a week.

**Tools (free):** a SIEM (Wazuh, Elastic, Security Onion or Splunk Free); Windows VM with Sysmon; Ubuntu server; pfSense with Suricata; Atomic Red Team; Wireshark; Zeek (included in Security Onion); public practice packet captures from reputable malware-traffic training sites.

| Week | Practice | Matches duty | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build the lab; forward Windows, Linux, firewall and IDS logs to the SIEM | Telemetry | Diagram |
| 2 | **Triage:** run safe attack simulations; triage each alert across SIEM, EDR-style process data and IDS; map to MITRE ATT&CK | Real-time triage | Triage log |
| 3 | **Packet analysis:** analyze 3 public practice PCAPs; identify the infected host, C2 traffic, malicious domains and file downloads; correlate with Zeek logs | PCAP investigation | Annotated findings |
| 4 | **Script reading:** collect safe examples of suspicious commands (encoded PowerShell, `certutil` downloads, `curl | bash`, scheduled task creation, base64 blobs); decode them in a safe environment (e.g., CyberChef offline) and explain what each would do | Script interpretation | Script analysis notes |
| 5 | **Customer incident cases:** write 3 cases (phishing with credential theft, malware beaconing, brute-force against a VPN) with threat vector, risk level, evidence, timeline and **actionable remediation steps** a customer can follow | Incident cases | 3 sample cases |
| 6 | **Tuning:** find a noisy rule in your lab; measure how often it fires and how many are false positives; write a tuning recommendation with data; draft one playbook (e.g., "suspected phishing credential theft") | Detection tuning, playbooks | Tuning memo + playbook |
| 7 | **Linux focus:** investigate a simulated suspicious cron job, a new SSH key and an unusual process on Linux; document commands used (`ps`, `ss`, `journalctl`, `last`, `crontab -l`) | Windows/Linux analysis | Investigation write-up |
| 8 | **Shift handoff:** write an end-of-shift handoff report: open cases, status, pending customer responses, items to watch | Night shift operations | Handoff template |
| Stretch | If you speak Spanish, translate one customer incident case into Spanish, keeping technical terms accurate | Bilingual support | Spanish case |

**If you've completed a SOC course with an incident triage capstone,** rewrite it as a **customer-facing incident case** using the week 5 format. That shows exactly the writing skill this job emphasizes.

> **Recruiter truth #3:** Script reading is listed twice in this posting. Being able to look at an encoded PowerShell command, decode it safely, and explain "this downloads and runs a file from this domain" is a strong interview moment.

---

## Module 5: Certifications

| Credential | Why | Priority |
| --- | --- | --- |
| **CompTIA Security+** | Named. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| **CompTIA Network+** | Named; supports packet and network analysis | High |
| CompTIA CySA+ | Strong next step for SOC analysts | Medium |
| Blue team practical certifications | Hands-on triage and packet analysis proof | Optional |

---

## Module 6: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Monitored alerts | Triaged 30+ security alerts a shift across SIEM, EDR and IDS; escalated 12 confirmed incidents with full documentation |
| Did packet analysis | Analyzed malware traffic captures in Wireshark and Zeek to identify infected hosts and C2 domains (lab) |
| Read scripts | Decoded obfuscated PowerShell and Bash commands to identify download-and-execute behavior (lab) |
| Wrote reports | Wrote customer-facing incident cases with risk ratings and step-by-step remediation (course capstone + lab) |
| Tuned alerts | Recommended tuning for a noisy brute-force rule, cutting false positives an estimated 60% (lab) |
| Bilingual | Fluent in Spanish; translated security guidance for Spanish-speaking users |

**Before applying:**

- [ ] All eligibility items in Module 2 checked
- [ ] Posting still open
- [ ] 1+ years of security or IT security operations clearly described
- [ ] Sample incident cases ready to discuss
- [ ] Security+ or Network+ earned or scheduled

---

## Module 7: Interview prep

**Technical questions:**

1. Walk us through how you triage a new alert.
2. An EDR alert shows an encoded PowerShell command. How do you investigate it?
3. What would you look for in a packet capture of suspected command-and-control traffic?
4. How do you tell a false positive from a real threat?
5. What Windows event IDs and Linux logs do you check for suspicious logins?
6. How do you write an incident case a customer can act on?
7. How would you recommend tuning a noisy alert without missing real attacks?
8. What's a playbook, and how does orchestration (SOAR) help?
9. What's CJIS, and why does it matter for a public safety SOC?
10. How do IDS/IPS alerts differ from firewall logs?

**Scenarios:**

1. At 3 a.m., a public safety customer's server begins beaconing to a known malicious domain.
2. You see a burst of failed VPN logins from many countries against one customer.
3. A customer disputes your incident case, saying the activity was authorized.
4. Your queue fills up and two critical alerts arrive at once.
5. Day shift asks why a case wasn't escalated overnight.

**Behavioral stories (STAR, 2 minutes each):** your capstone or a real investigation; writing something technical for a non-technical reader; staying sharp and calm on a long or overnight shift; learning a tool quickly; collaborating with senior teammates; a mistake you owned; working with customers.

**Questions to ask:**

- What's the rotation pattern for the 12-hour night shifts?
- Which SIEM, EDR and IDS/IPS platforms does the GSOC use?
- How are Priority Intelligence and Assist used in daily triage?
- How does the team handle shift handoffs?
- How long does the CJIS fingerprint and clearance process usually take?
- What's the growth path from SOC Analyst I, and is there a path to day shift?

---

## Module 8: Offer stage

1. **Pay:** $80,000 – $85,000 target base plus incentive bonus. Ask about **shift differential** for nights and whether the bonus target is set.
2. **Schedule:** confirm the rotation pattern (e.g., how many 12-hour nights per two-week period).
3. **Relocation:** none provided. Factor moving costs into your decision.
4. **Background and clearance:** CJIS fingerprint checks by customers, and possibly a clearance process later.
5. **Growth:** ask about training, certification support and promotion to Analyst II.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Module 2 eligibility check; confirm posting is open; Modules 1 and 3 | Go/no-go; gap table |
| 2 | Lab week 1 (build); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (triage); **apply** | Triage log; application |
| 4 | Lab week 3 (packet analysis) | Annotated PCAPs |
| 5 | Lab week 4 (script reading) | Script notes |
| 6 | Lab week 5 (incident cases); rewrite capstone as a case | 3 cases + capstone case |
| 7 | Lab week 6 (tuning, playbook) | Memo; playbook |
| 8 | Lab weeks 7–8 (Linux, shift handoff) | Write-up; template |
| 9 | Security+ or Network+ study; technical questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; certification exam | Feedback; cert |
| 12 | Spanish stretch (if applicable); offer research | Interview-ready |

**Final readiness check:**

- [ ] Eligible: U.S. citizen, clearance-eligible, CJIS background, night shift, San Antonio
- [ ] Lab: triage log, PCAP analysis, script analysis, 3 incident cases, tuning memo, playbook, handoff template
- [ ] Capstone rewritten as a customer incident case
- [ ] Security+ or Network+ earned or scheduled
- [ ] Seven STAR stories, including why nights work for you
- [ ] Shift differential and rotation questions ready

---

## Sources

- Motorola Solutions job posting: SOC Analyst I (Night Shift), San Antonio, TX (provided)
