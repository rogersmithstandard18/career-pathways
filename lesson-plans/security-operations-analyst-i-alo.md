# Security Operations Analyst I (ALO): Career Lesson Plan

**Job posting:** [security-operations-analyst-i-alo.md](../jobs/security-operations-analyst-i-alo.md)

*Prepared December 22, 2026*

---

## How to use this plan

This is a 12-week course for an **early-career security candidate** targeting ALO's **Security Operations Analyst I** role. ALO is a fast-growing yoga and activewear brand with retail stores and a large e-commerce business, so this security team protects a **cloud-first retail and e-commerce company**.

This is one of the most genuinely entry-level security jobs in this series: **0–2 years of experience**, and a bachelor's degree **or equivalent practical experience**. The role mixes SOC monitoring, incident response support, vulnerability management, access reviews, playbooks and awareness work, so it's a broad first job that builds many skills at once.

| The role at a glance | |
| --- | --- |
| Employer | ALO (Alo Yoga) |
| Title | Security Operations Analyst I |
| Location / work model | **Not stated in the text provided.** ALO's corporate offices are in the Los Angeles area. **Confirm location and remote/hybrid options** |
| Pay | **$80,000 – $90,000** base (exempt), possibly above the top in some cases; total rewards may include performance bonuses, long-term incentives and PTO |
| Experience | **0–2 years** in cybersecurity, IT operations or a related technical role |
| Education | Bachelor's in information security, CS, IT or related, **or equivalent practical experience** |
| Required knowledge | Networking (TCP/IP, DNS, HTTP/S); common attacks (phishing, malware, credential abuse); monitoring and IR principles; familiarity with **at least one** of SIEM, EDR/XDR, or a cloud platform (AWS, GCP, Azure); analysis, writing, discretion |
| Preferred | SOC internship or hands-on SOC experience; Python or Bash; ticketing and incident tracking; **Security+, CCNA** or equivalent; retail, e-commerce or cloud-first experience |

**By the end you will be able to:**

1. Explain security operations at a cloud-first retail and e-commerce company.
2. Monitor and triage alerts from a SIEM and EDR, and escalate well.
3. Support incident response, including documentation and post-incident reviews.
4. Run routine tasks: log review, alert tuning, access reviews and vulnerability tracking.
5. Improve playbooks and runbooks, and support awareness and basic risk assessments.
6. Interview as a strong entry-level candidate with lab and capstone evidence.

> **Recruiter truth #1:** The posting says the role is "ideal for someone early in their cybersecurity career who is eager to learn." That's an invitation. Show curiosity, a habit of documenting your work, and a portfolio that proves you've practiced the basics.

---

## Module 1: Decode the posting

| Responsibility | What it really means | Entry-level evidence |
| --- | --- | --- |
| Monitor alerts from SIEM, EDR and other tools | Watch the queue across corporate and cloud environments | SOC lab; capstone |
| Triage and escalate | Decide what's real and urgent; hand off with clear notes | Triage log; sample tickets |
| Assist incident response: investigation, documentation, **post-incident reviews** | Support investigations and help write lessons learned | Incident report; capstone |
| **Log review, alert tuning, access reviews** | Routine hygiene: check logs, reduce noisy alerts, confirm people have only the access they need | Tuning memo; access review spreadsheet |
| **Vulnerability management:** scanning, validation, remediation tracking | Run or review scans, confirm findings are real, follow up until fixed | Scan + tracker |
| Maintain playbooks, runbooks, documentation | Write and improve step-by-step guides | A playbook you wrote |
| Collaborate with IT and engineering | Work with cloud and app teams on security issues | Teamwork examples |
| Awareness initiatives and basic risk assessments | Help with phishing training and simple risk ratings | Awareness content; risk register |
| Stay current | Follow threats and vulnerabilities | Your news sources |

**Retail and e-commerce context:**

| Topic | What to know |
| --- | --- |
| **Cloud-first** | Systems run mainly in cloud platforms and SaaS apps, so identity, cloud logs and SaaS security matter as much as on-premises networks |
| **E-commerce threats** | Account takeover and credential stuffing against customer accounts, payment fraud, bots, phishing of employees, and attacks on third-party web scripts |
| **Payment cards** | Retailers that accept cards must follow **PCI DSS** (version 4.0.1 is current), which requires things like MFA for access to cardholder data environments, logging and regular vulnerability scanning |
| **Retail stores** | Point-of-sale systems and store networks add physical and network security considerations |
| **Customer data** | Names, addresses, order history and loyalty data need protection under privacy laws (California's privacy law applies to many California businesses) |
| **Seasonal peaks** | Holiday and promotional sales bring traffic spikes and more fraud and attack attempts |

**Activity (30 minutes):** For each responsibility, write one example from school, work, a course, your capstone or a lab.

---

## Module 2: Self-assessment

**Scale:** 0 = none · 1 = studied · 2 = practiced in a lab or course · 3 = done at work · 4 = done independently or taught

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Networking basics (TCP/IP, DNS, HTTP/S) | Critical | | |
| Common attacks (phishing, malware, credential abuse) | Critical | | |
| Monitoring and IR principles | Critical | | |
| SIEM familiarity | High (one of three) | | |
| EDR/XDR familiarity | High (one of three) | | |
| Cloud platform familiarity (AWS, GCP, Azure) | High (one of three) | | |
| Alert triage and escalation | Critical | | |
| Incident documentation and post-incident reviews | High | | |
| Alert tuning | Medium | | |
| Access reviews | Medium | | |
| Vulnerability scanning and tracking | High | | |
| Playbooks and runbooks | Medium | | |
| Python or Bash | Preferred | | |
| Ticketing workflows | Preferred | | |
| Security+ or CCNA | Preferred | | |
| SOC internship or hands-on SOC work | Preferred | | |

> **Recruiter truth #2:** You only need familiarity with **one** of SIEM, EDR or cloud. But showing all three, even at a lab level, makes you a much stronger candidate for a cloud-first company.

---

## Module 3: Cloud-first SOC lab (weeks 1–8)

Use **made-up data and safe simulations only**. Plan on 6–8 hours a week.

**Tools (free or trial):** a SIEM (Wazuh, Elastic, Security Onion or Splunk Free); a Windows VM with Sysmon; Atomic Red Team; an **AWS, GCP or Azure free account** with **budget alerts**; Nessus Essentials or OpenVAS; a ticket tracker (free Jira tier or a spreadsheet); Python.

| Week | Practice | Matches responsibility | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Build a small SIEM lab; forward Windows and Linux logs | Monitoring | Diagram |
| 2 | **Triage:** run safe attack simulations; triage alerts; map to MITRE ATT&CK; write 3 escalation tickets | Triage, escalation | Triage log + tickets |
| 3 | **Cloud logs:** in a free cloud account, enable audit logging (e.g., AWS CloudTrail or the equivalent); create test activity (new user, permission change, public storage bucket); find and explain each in the logs | Cloud monitoring | Cloud log analysis |
| 4 | **Credential abuse:** simulate repeated failed logins followed by a success; investigate; write the incident report with a short post-incident review (what went well, what to improve) | IR, post-incident review | Incident report |
| 5 | **Vulnerability management:** scan your lab; validate 3 findings (confirm they're real); track remediation to closure in a spreadsheet; rescan | Vulnerability management | Scan + tracker |
| 6 | **Access review:** build a made-up list of 40 users, roles and app access; flag former employees, excessive admin rights and role mismatches; write recommendations | Access reviews | Access review sheet |
| 7 | **Tuning and playbook:** find a noisy alert and write a tuning recommendation with numbers; write a playbook for "suspected phishing with credential entry" | Tuning, playbooks | Memo + playbook |
| 8 | **Awareness and risk:** a short phishing awareness piece for store and corporate staff; a 5-item risk register for an e-commerce company (account takeover, payment fraud, phishing, misconfigured cloud storage, vendor breach) | Awareness, risk | Content + risk register |
| Stretch | **Automation:** a Python script that pulls cloud audit events and flags risky actions (e.g., public storage, new admin roles) | Scripting | Script on GitHub |

**If you've completed a SOC course with an incident triage capstone,** it maps directly to "triage, analyze, escalate, and assist with incident response, documentation and post-incident reviews." Rewrite it as an incident report with a post-incident review section, and turn it into a STAR story.

> **Recruiter truth #3:** The access review and vulnerability tracker are easy to skip because they aren't exciting, but they're explicitly in this job. Bringing samples shows you'll do the unglamorous work well.

---

## Module 4: Certifications

| Credential | Why | Priority |
| --- | --- | --- |
| **CompTIA Security+** | Named. Security+ V8 (SY0-801) launched November 2026; the V7 English exam retires June 2027 | High |
| **Cisco CCNA** | Named. The current CCNA (200-301 v1.1) can be taken until early February 2027, when v2.0 begins; check Cisco's site | Medium |
| A cloud fundamentals certification (AWS, Google Cloud or Azure) | Supports the cloud-first environment | Medium–High |
| CompTIA CySA+ | Next step for SOC work | Later |

---

## Module 5: Resume and application

| Weak bullet | Strong bullet |
| --- | --- |
| Interested in security | Completed a SOC and incident response program; triaged and documented a simulated intrusion with a post-incident review (capstone) |
| Used a SIEM | Built a home SIEM lab and triaged 20 simulated alerts mapped to MITRE ATT&CK (lab) |
| Know cloud | Enabled and analyzed AWS CloudTrail logs to detect a new admin user and a public storage bucket (lab) |
| Did vulnerability work | Ran scans, validated findings and tracked remediation to closure with rescans (lab) |
| Did access reviews | Reviewed access for 40 users and flagged 6 issues, including orphaned and over-privileged accounts (lab) |
| Wrote playbooks | Wrote a phishing response playbook and a tuning recommendation for a noisy alert (lab) |
| IT experience | Resolved 30+ IT tickets a week, including account lockouts and suspected phishing |

**Before applying:**

- [ ] Confirm location and remote/hybrid options
- [ ] Resume shows networking, attacks, IR principles and at least one of SIEM, EDR or cloud
- [ ] Lab and capstone work labeled clearly
- [ ] Security+ earned or scheduled

---

## Module 6: Interview prep

**Technical questions:**

1. Walk us through how you'd triage a new SIEM alert.
2. How does DNS work, and how can attackers abuse it?
3. What's the difference between phishing, malware and credential abuse? How would you spot each?
4. An EDR alert shows a suspicious process on a laptop. What do you check?
5. What cloud logs would you review after a suspicious login to an admin account?
6. How do you validate a vulnerability scan finding?
7. What's an access review, and what are you looking for?
8. How do you decide whether to tune an alert?
9. What goes into a post-incident review?
10. What security risks are specific to an e-commerce company?

**Scenarios:**

1. A store manager reports a suspicious email asking for gift card purchases.
2. A cloud storage bucket with product files is found open to the public.
3. Customer accounts show a spike in failed logins during a sale event.
4. A scan finds a critical vulnerability on a web server the engineering team says can't change this week.
5. An employee who left last month still has access to a SaaS app.

**Behavioral stories (STAR, 2 minutes each):** your capstone; learning something technical quickly; documenting carefully; handling sensitive information; working with another team; a mistake you owned; why ALO and why security.

**Questions to ask:**

- Where is the role based, and what's the work model?
- Which SIEM, EDR and cloud platforms does the team use?
- How is time split between monitoring, incident response, vulnerability management and projects?
- What does training and mentoring look like for a new analyst?
- What does growth look like from Analyst I?

---

## Module 7: Offer stage

1. **Pay:** $80,000 – $90,000 base, sometimes higher. Ask about performance bonuses and long-term incentives, and compare the total package.
2. **Location:** if the role is in Los Angeles, factor in cost of living and commute.
3. **On-call:** not mentioned. Ask whether there's an on-call rotation.
4. **Training:** ask about certification and training support.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Confirm location; Modules 1–2 | Gap table |
| 2 | Lab week 1 (SIEM); resume rewrite | Diagram; resume v1 |
| 3 | Lab week 2 (triage); **apply** | Triage log; application |
| 4 | Lab week 3 (cloud logs) | Cloud analysis |
| 5 | Lab week 4 (credential abuse IR) | Incident report |
| 6 | Lab week 5 (vulnerability management) | Tracker |
| 7 | Lab week 6 (access review) | Access sheet |
| 8 | Lab weeks 7–8 (tuning, playbook, awareness, risk) | Memo; playbook; register |
| 9 | Security+ study; questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; Security+ exam | Feedback; cert |
| 12 | Automation stretch; offer research | Interview-ready |

**Final readiness check:**

- [ ] Location and work model confirmed
- [ ] Lab: triage log, cloud log analysis, incident report with post-incident review, vulnerability tracker, access review, tuning memo, playbook, awareness content, risk register
- [ ] Capstone rewritten with a post-incident review
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories practiced

---

## Sources

- ALO job posting: Security Operations Analyst I (provided)
