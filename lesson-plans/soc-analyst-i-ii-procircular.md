# SOC Analyst I / II (ProCircular): Career Lesson Plan

**Job posting:** [soc-analyst-i-ii-procircular.md](../jobs/soc-analyst-i-ii-procircular.md)

*Prepared December 22, 2026 · Remote (U.S.) · Company office: North Liberty, IA*

---

## How to use this plan

This is a 12-week course for someone targeting ProCircular's **SOC Analyst I or II** role. ProCircular is a cybersecurity services firm, a managed security services provider (**MSSP**), that monitors and responds to threats for clients in healthcare, finance, manufacturing, education, transportation and government.

This posting is unusually friendly to newer candidates: **ProCircular hires at either Level I or Level II and sets the level based on your skills**, and it encourages you to apply even if you don't meet every Level II qualification. The "1+ years of SOC experience" for Level I is listed as **desired**, not required.

**This plan is the closest match in this series to a SOC and incident response training path.** If you've completed a SOC course and an incident triage capstone, you're the audience for this one.

| The role at a glance | |
| --- | --- |
| Employer | ProCircular (cybersecurity services / MSSP) |
| Title | SOC Analyst I or SOC Analyst II (level set by experience and skills) |
| Location | **Remote**, anywhere in the U.S.; candidates near the North Liberty, Iowa office also run local errands (no driver's license required) |
| Pay | **$65,000 – $80,000 a year** (from the Indeed listing); exempt |
| Hours | Monday–Friday, **8 a.m.–5 p.m. Central Time**, plus flexible on-call for 24/7/365 operations; occasional overtime. In Arizona, that's 7 a.m.–4 p.m. in winter and 6 a.m.–3 p.m. in summer, because Arizona doesn't observe daylight saving time |
| Required skills | SOC tools (EDR, SOAR, SIEM); firewalls, network and host IDS, web apps, AV, WAF, proxy, OS logs; **interpreting IOCs**; content and reporting; Windows and Linux; network technologies and monitoring; **at least one programming/scripting language (e.g., Python)**; firewall rule basics; communication; **phone experience with customers**. Level II adds network/packet analysis, malware detection and custom intrusion signatures |
| Desired | SIEM/SOAR/EDR/XDR; firewalls, IDS, AV, authentication, log management; Jira/Confluence; **writing suppression and detection rules**; Active Directory; Wireshark/tcpdump; IDS/IPS; network protocols; server applications; Docker/Kubernetes; consulting |
| Desired education/experience | Degree in CS, cybersecurity or related, **or equivalent experience**; SOC I: 1+ years SOC; SOC II: 2+ years SOC; certifications such as Security+, CySA+, GCIH, ECIH |
| Work authorization | Must be in the U.S. and authorized to work **without sponsorship now or in the future** |
| Background | Offers depend on a background check; ProCircular says it considers applicants with records consistent with fair chance hiring laws |
| Benefits highlights | 20 days PTO to start, 12 holidays + 3 floating (including your birthday), sabbatical option after 3 years, 401(k) match, HSA/FSA, educational assistance |

**By the end you will be able to:**

1. Explain how an MSSP SOC works and what Level I vs. Level II analysts do.
2. Triage alerts, interpret IOCs and write clear tickets and escalations.
3. Show hands-on skills with a SIEM, EDR, Windows/Linux logs and network traffic.
4. Write a basic detection rule and a suppression rule, and automate a task in Python.
5. Handle client phone calls calmly and professionally.
6. Interview for the Level I role with a strong portfolio, and know what it takes to get Level II.

> **Recruiter truth #1:** At an MSSP, you aren't just analyzing alerts. You're **talking to clients** about them. The posting asks for phone experience and positive client communication. A candidate who can explain an incident clearly to a nervous client stands out from one who only knows tools.

---

## Module 1: Decode the posting

The job is to **watch clients' security alerts, decide what's real, escalate or respond, and communicate clearly**. Level I does more first-line monitoring and ticket creation; Level II handles escalated tickets, deeper analysis and helps Level I.

| Function | Level I | Level II | What it means day to day |
| --- | --- | --- | --- |
| Alerts | **Review** the latest alerts for relevance and urgency | **Respond** to alerts | Look at each alert: is it real, how bad, what's affected? |
| Tickets | **Create** tickets for alerts needing Tier 2 / IR review | **Triage** escalated tickets for Tier 3 / IR | Write tickets someone else can act on |
| Monitoring | "Eyes on glass" monitoring within client SLAs | Monitor advanced alerts within SLAs | Meet response-time promises to clients |
| Remediation | Assist on critical incidents | Assist Level I on critical incidents | Containment and cleanup support |
| Both | Review teammates' tickets; collect asset data (configs, running processes); first responder by email, phone and ticket; client communication; manage security platforms per procedure; projects; documentation and KB articles; triage client requests; on-call | | The daily rhythm of an MSSP |

**Vocabulary to own:**

| Term | Plain meaning |
| --- | --- |
| SIEM | Collects and correlates logs and generates alerts (e.g., Splunk, Microsoft Sentinel, Elastic) |
| EDR / XDR | Endpoint detection and response; XDR extends it across email, identity, network and cloud |
| SOAR | Automates response steps and enrichment through playbooks |
| IOC | Indicator of compromise: a bad IP, domain, file hash, URL or registry key |
| IDS/IPS | Intrusion detection/prevention systems (e.g., Snort, Suricata, Zeek for network analysis) |
| WAF | Web application firewall |
| Detection rule | Logic that creates an alert when suspicious activity happens |
| Suppression rule | Logic that stops a known-harmless alert from firing again (tuning) |
| SLA | Service level agreement: how fast you must respond for each client |
| Triage | Deciding what matters most and what happens next |
| Escalation | Handing to a higher tier or incident response with enough detail to act |
| MITRE ATT&CK | A catalog of attacker techniques used to classify and understand activity |
| True/false positive | A real threat vs. a harmless alert |

**Activity (30 minutes):** For each function, write one example from work, a course, a lab or your capstone.

---

## Module 2: Level I or Level II? Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in labs or a course · 3 = did it at work · 4 = did it at work independently or taught others

| Skill area | Level | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Alert triage and IOC interpretation | I (critical) | | |
| SIEM searching and investigation | I (critical) | | |
| EDR investigation (process trees, isolation) | I (critical) | | |
| Windows logs (Security, Sysmon, PowerShell) | I | | |
| Linux logs and commands | I | | |
| Firewall, proxy, IDS, WAF log reading | I | | |
| Network fundamentals (TCP/IP, DNS, DHCP) | I | | |
| Firewall rule basics | I | | |
| Python (or another scripting language) | I (required) | | |
| Ticket writing and documentation | I (critical) | | |
| Client phone communication | I (required) | | |
| Active Directory basics | Desired | | |
| Writing detection and suppression rules | Desired | | |
| Jira/Confluence or other ticketing | Desired | | |
| Packet capture analysis (Wireshark, tcpdump) | **II** | | |
| Malware detection concepts | **II** | | |
| Custom IDS signatures (Snort/Suricata/Zeek) | **II** | | |
| Incident handling lifecycle (containment, eradication, recovery, lessons learned) | **II** | | |
| Attack techniques (recon, password attacks, web attacks, lateral movement) | **II** | | |
| SOC experience | I: 1+ yr desired; II: 2+ yrs desired | Years: | |

**How to read your results:**

- **New to the field with a SOC course and capstone:** target Level I. Your capstone, labs and a certification are your evidence.
- **1–2 years in a SOC or similar (help desk with security duties, NOC, sysadmin):** you can compete for Level I strongly, and possibly Level II if you have packet analysis and IR depth.
- **2+ years of SOC experience:** target Level II.

> **Recruiter truth #2:** "Desired" isn't "required." The posting explicitly says to apply even if you don't meet every Level II qualification. Show what you *can* do with specific evidence, and let them choose the level.

---

## Module 3: SOC home lab (weeks 1–8)

Build a small monitored environment and practice the exact workflow an MSSP analyst uses. Plan on 8 weeks at 6–8 hours a week.

**Setup (free tools):** a PC with 16–32 GB RAM; VirtualBox or Hyper-V; a Windows Server domain controller and a Windows 11 client (evaluation licenses) with **Sysmon**; an Ubuntu server; **Wazuh**, **Security Onion**, **Elastic** or **Splunk Free** as your SIEM; pfSense with **Suricata**; **Atomic Red Team** to simulate attacker techniques safely; Wireshark; Python.

| Lab week | Build / practice | Skills it proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build the lab; forward Windows (Security + Sysmon), Linux and firewall logs to the SIEM | SIEM, log sources | Architecture diagram |
| 2 | **Triage practice:** run Atomic Red Team tests (e.g., suspicious PowerShell, new local admin, scheduled task persistence); find each in the SIEM; decide true/false positive; map to MITRE ATT&CK | Alert triage, ATT&CK | Triage log |
| 3 | **Ticket writing:** for 5 alerts, write tickets a Tier 2 analyst could act on: summary, timeline, affected host/user, IOCs, evidence, ATT&CK technique, severity, recommended next steps | Tickets, escalation | 5 sample tickets |
| 4 | **IOC work:** collect IOCs from a public threat report; search your SIEM for them; write a Python script that checks a list of hashes, IPs or domains against a free reputation source (respect rate limits and terms of use) and outputs a summary | IOC interpretation, Python | Script on GitHub |
| 5 | **Detection and suppression rules:** write a Sigma rule (vendor-neutral) for one technique and convert it for your SIEM; write a suppression rule for a noisy, harmless alert and document why it's safe | Detection engineering basics | Rules + rationale |
| 6 | **Network analysis (Level II prep):** capture traffic in Wireshark; find DNS, HTTP and TLS details; analyze a public practice packet capture of malware traffic; write a simple Suricata rule and trigger it | Packet analysis, IDS signatures | Annotated capture + rule |
| 7 | **Incident response exercise:** simulate a phishing-to-malware scenario end to end: detect, scope, contain (isolate host, disable account), eradicate, recover, lessons learned; write the incident report | IR lifecycle | Incident report |
| 8 | **Client communication:** write a client-facing incident summary in plain language; role-play a phone call with a friend acting as a worried client ("Are we breached? What do we do now?") | Client communication | Summary + call notes |
| Stretch | A SOAR-style automation: a Python script or free SOAR tool that enriches an alert with IOC reputation and posts a summary | Automation | Script |

**If you've completed a SOC course with an incident triage capstone,** use it as your centerpiece:

- Rewrite it as a **one-page incident report** (summary, timeline, IOCs, ATT&CK techniques, actions, recommendations).
- Write a **STAR story** from it for interviews.
- Add a **client-facing version** in plain language.

**Practice platforms:** guided SOC practice sites (several offer free tiers with simulated alerts, investigations and capture-the-flag challenges) are good for building volume and confidence. Label everything as practice or lab work.

> **Recruiter truth #3:** The ticket is the product at an MSSP. Five clear, well-structured sample tickets can impress a hiring manager more than a long list of tools.

---

## Module 4: Certifications

| Certification | Level | Notes |
| --- | --- | --- |
| **CompTIA Security+** | I | Named in the posting. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 |
| **CompTIA CySA+** | I → II | Named; built around SOC analysis and vulnerability management |
| GIAC GCIH | II | Named; incident handling (expensive) |
| EC-Council ECIH | II | Named; incident handling |
| Blue team practical certs (e.g., from SOC training providers) | I | Hands-on proof; check provider reputation |
| ISC2 Certified in Cybersecurity (CC) | Entry | Low-cost starter if you're very new |
| Splunk or Microsoft Sentinel credentials | I | Tool-specific credibility |

**Recommended path for a new analyst:** Security+ → CySA+, plus your lab and capstone portfolio.

The posting also expects **40 hours of continuous learning a year**. Mention your learning habits.

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Interested in SOC work | Completed a SOC and incident response program; triaged a multi-stage simulated intrusion end to end and wrote the incident report (capstone) |
| Used a SIEM | Built a home SOC with Wazuh and Sysmon; investigated 20 simulated attacks and mapped each to MITRE ATT&CK (lab) |
| Know Python | Wrote a Python script that enriches IOCs with reputation data and outputs an analyst summary (GitHub) |
| Wrote rules | Wrote 3 Sigma detection rules and 2 suppression rules with documented rationale (lab) |
| Did help desk | Handled 40+ calls a week as Tier 1 support; escalated suspected phishing and account compromise per procedure |
| Packet analysis | Analyzed malware traffic captures in Wireshark; wrote a Suricata rule that detected the C2 pattern (lab) |
| Customer service | Explained technical issues to non-technical users by phone daily; 4.8/5 satisfaction rating |

**Before applying:**

- [ ] U.S.-based and authorized to work without sponsorship
- [ ] Comfortable with Central Time business hours plus on-call
- [ ] Resume shows SIEM, EDR, IOCs, Windows/Linux, Python and client phone experience
- [ ] Capstone and lab work labeled clearly, with a GitHub or portfolio link
- [ ] Security+ earned or scheduled

---

## Module 6: Interview prep

MSSP SOC interviews often include a recruiter screen, a technical interview (sometimes with a log or alert walkthrough), and a culture interview. ProCircular publishes strong core values; read them and have examples.

**Technical questions:**

1. Walk us through how you triage a new alert.
2. What makes an alert a false positive? How do you prove it?
3. An EDR alert shows `powershell.exe` launched by `winword.exe`. What do you think is happening, and what do you check?
4. What's an IOC? Give examples of host-based and network-based IOCs.
5. Which Windows event IDs do you look for with suspicious logins or new accounts?
6. How do you investigate a user who reports a suspicious email they clicked?
7. What's the difference between a detection rule and a suppression rule? When is suppression dangerous?
8. How would you use Python to speed up an investigation?
9. Explain DNS and how attackers abuse it.
10. Walk through the incident response lifecycle.
11. *(Level II)* What would you look for in a packet capture of suspected command-and-control traffic?
12. *(Level II)* How would you write an IDS signature for a known malicious pattern?

**Client communication scenarios:**

1. A client calls in a panic: "Your alert says we have ransomware. What do we do?"
2. A client wants to know why you didn't catch something sooner.
3. A client asks you to suppress an alert because "it's annoying."
4. You need to tell a client their admin account appears compromised.

**Values-based questions:** ProCircular's values include "Fear is the mind killer," "Strong opinions lightly held," "Quality over speed, speed over cost," and "Cool heads, warm hearts." Prepare a story for:

- Staying calm in a crisis
- Changing your mind when presented with better evidence
- Choosing quality over speed
- Owning a mistake honestly

**Behavioral stories (STAR, 2 minutes each):** your capstone investigation; a stressful situation handled calmly; explaining something technical simply; learning a tool quickly; working independently; working on a team; a mistake you owned.

**Questions to ask:**

- How does the team decide Level I vs. Level II for a new hire?
- Which SIEM, EDR and SOAR platforms do you use most?
- What does a typical day look like: alert volume, tickets, client calls?
- How does on-call work, and how often?
- What training and certification support is available for the 40 hours of continuous learning?
- What does growth look like from Level I to Level II and beyond?

---

## Module 7: Offer stage

1. **Pay:** $65,000 – $80,000 a year. Level I offers likely sit lower in the range and Level II higher. If you're offered Level I, ask what would earn promotion to Level II and when it's reviewed.
2. **On-call:** ask how often it happens and whether there's additional pay or time off for it.
3. **Hours:** confirm Central Time expectations and flexibility.
4. **Training:** ask about educational assistance amounts and certification support.
5. **Background check:** required before the offer is final.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; decide target level; capstone one-pager | Gap table; capstone report |
| 2 | Lab week 1 (build and log forwarding); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (triage); **apply** | Triage log; application submitted |
| 4 | Lab week 3 (tickets) | 5 sample tickets |
| 5 | Lab week 4 (IOCs, Python) | Script |
| 6 | Lab week 5 (detection and suppression rules) | Rules |
| 7 | Lab week 6 (network analysis) | Capture + rule |
| 8 | Lab weeks 7–8 (IR exercise, client communication) | Incident report; call notes |
| 9 | Technical questions out loud | Recorded answers |
| 10 | Client scenarios and values stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Stretch automation; offer research | Interview-ready |

**Final readiness check:**

- [ ] Target level chosen, with honest evidence for it
- [ ] Capstone rewritten as an incident report and STAR story
- [ ] SOC lab with triage log, 5 tickets, IOC script, rules, packet analysis and incident report
- [ ] Client phone role-play practiced
- [ ] Security+ earned or scheduled; CySA+ planned
- [ ] Stories for ProCircular's core values
- [ ] On-call and promotion questions ready

---

## Sources

- ProCircular job posting: SOC Analyst I / II (provided, via Indeed)
