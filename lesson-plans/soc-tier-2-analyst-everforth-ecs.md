# SOC Tier 2 Analyst (Everforth ECS): Career Lesson Plan

**Job posting:** [soc-tier-2-analyst-everforth-ecs.md](../jobs/soc-tier-2-analyst-everforth-ecs.md)

*Prepared December 22, 2026 · 905 NE 11th Avenue, Portland, OR 97232*

---

## How to use this plan

This is a 12-week course for an **experienced Tier 1 SOC analyst (or similar)** targeting Everforth ECS's **SOC Tier 2 Analyst** role in Portland, Oregon. It's the "middle rung" of the SOC ladder: deeper investigation of escalated alerts, correlation across tools, incident response support, detection tuning input, reporting, and mentoring Tier 1 analysts.

**Career ladder note:** with **3–5 years required**, this isn't a first SOC job. It's where a Tier 1 analyst typically lands after a few years. If you're new, use this plan to see what to build toward, and target Tier 1 roles first.

| The role at a glance | |
| --- | --- |
| Employer | Everforth ECS (government contractor) |
| Title | SOC Tier 2 Analyst (SOC Analyst 2) |
| Location | **Portland, OR office**, 905 NE 11th Avenue. The posting doesn't name the customer; that address is the headquarters of the Bonneville Power Administration, a federal power agency under the Department of Energy. **Confirm the customer with the recruiter** |
| Pay | **$77,000 – $100,000 a year** |
| ⚠️ Contingent | **"This position is contingent upon contract award."** The job only exists if the company wins the contract |
| Schedule | **24/7 shift work**, including weekends and holidays; shifts are assigned by operational need and **preferences aren't guaranteed** |
| Citizenship and clearance | **U.S. citizen**, able to obtain and maintain a **DOE "L" clearance** after starting |
| Experience | **3–5 years** in SOC operations, incident response, security or threat monitoring, or related technical cybersecurity roles |
| Skills | Triaging escalated alerts and investigating events with SIEM, EDR, ticketing, case management and log analysis; intermediate Windows, Linux, networking, cloud, identity, endpoint and application security; attack techniques, IR lifecycle, escalation, playbooks and evidence handling; correlation and timelines; strong writing and the ability to guide Tier 1 |
| Tools hinted at | The posting mentions a Senior Splunk Engineer and Splunk Architect, so **Splunk is likely the main SIEM** |

**By the end you will be able to:**

1. Explain how Tier 2 differs from Tier 1 and Tier 3.
2. Investigate escalated alerts and build an incident timeline across many data sources.
3. Support containment, eradication and recovery using playbooks.
4. Recommend detection and playbook improvements backed by evidence.
5. Write incident summaries for technical and business audiences, and mentor Tier 1.
6. Understand the contract-contingent hiring and DOE clearance process.

> **Recruiter truth #1:** Tier 1 asks "is this real?" Tier 2 asks "**how far did it go, what's affected, and what do we do now?**" Every story you tell should show scope, timeline and impact, not just detection.

---

## Module 1: Decode the posting

| Area | What it really means | Evidence the panel wants |
| --- | --- | --- |
| **Escalated alert investigation and correlation** | Take what Tier 1 or automation escalates; confirm severity, scope and impact; correlate logs, endpoint, network, identity and cloud data; map to MITRE ATT&CK | Investigations where you found the full scope |
| **Incident response and coordination** | Support containment and recovery for standard and moderate incidents with playbooks; coordinate with system owners and engineers; escalate complex or high-impact cases to Tier 3, forensics or leadership; track status | Incidents you helped contain |
| **Detection, tuning and process improvement** | Study recurring alerts and false positives; recommend changes to correlation rules, dashboards, use cases and playbooks; apply threat intelligence in triage | Tuning recommendations with data |
| **Reporting and documentation** | Timelines, incident summaries, ticket updates, shift handoffs, evidence summaries for forensics; explain findings in business and risk terms | Sample incident summaries |
| **Mentorship and improvement** | Give Tier 1 escalation guidance and feedback; join lessons learned, tabletops and detection reviews | People you've coached |

**Tier comparison:**

| | Tier 1 | **Tier 2 (this role)** | Tier 3 |
| --- | --- | --- | --- |
| Main question | Is this real? | How big is it, and what do we do? | What's the root cause, and how do we stop it everywhere? |
| Work | Monitor, triage, escalate | Investigate, correlate, scope, support response | Lead complex incidents, hunt, forensics, advanced detection |
| Output | Tickets | Timelines, incident summaries, response actions, tuning input | Deep analysis, new detections, strategy |

**Federal energy context:** if the customer is a DOE agency, the SOC protects systems tied to power delivery. Expect strong emphasis on evidence handling, documentation, playbooks and clearance requirements.

**Activity (30 minutes):** For each area, write one example from your work with numbers (alerts handled, incidents, tuning results).

---

## Module 2: Eligibility and self-assessment

**Eligibility:**

- [ ] **U.S. citizen**, able to obtain a **DOE "L" clearance** after starting (the investigation reviews things like criminal history, finances, drug use, foreign contacts and honesty)
- [ ] **3–5 years** of relevant experience
- [ ] **24/7 shift work**, weekends and holidays, with no guaranteed shift preference
- [ ] **Portland, OR** office (plan relocation if needed)
- [ ] Comfortable with **contract-contingent** timing: ask how likely the award is and when it's expected

**Scale:** 0 = none · 1 = studied · 2 = practiced in labs · 3 = done at work · 4 = done independently or taught others

| Skill area | Weight | My score (0–4) | Proof |
| --- | --- | --- | --- |
| Escalated alert investigation | Critical | | |
| Cross-source correlation (logs, endpoint, network, identity, cloud) | Critical | | |
| Building incident timelines | Critical | | |
| Splunk searching (SPL) | High | | |
| EDR investigation | Critical | | |
| Identity investigation (AD, Entra ID, sign-in logs) | High | | |
| Cloud event investigation | High | | |
| IR lifecycle: containment, eradication, recovery | Critical | | |
| Playbooks and escalation procedures | High | | |
| Evidence handling | High | | |
| MITRE ATT&CK mapping | High | | |
| Detection tuning recommendations | High | | |
| Applying threat intelligence | Medium | | |
| Incident summaries for business audiences | Critical | | |
| Mentoring Tier 1 | High | | |

---

## Module 3: Tier 2 skills lab (weeks 1–8)

If you're already a Tier 1 analyst, use real (sanitized) work examples where you can. The lab fills gaps and builds interview material. Plan on 8 weeks at 6–8 hours a week.

**Tools (free):** **Splunk Free** with Splunk's free **"Boss of the SOC" (BOTS)** practice datasets, which contain realistic multi-stage attack data for investigation practice; a Windows/Linux lab with Sysmon and Atomic Red Team; Wireshark/Zeek; a free cloud account (with budget alerts) for identity and cloud logs.

| Week | Practice | Tier 2 skill | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Set up Splunk Free and load a BOTS dataset; learn the data sources available | Splunk, data sources | Data source map |
| 2 | **Full investigation:** work through one BOTS scenario end to end; identify initial access, affected hosts and accounts, attacker actions and data at risk | Correlation, scoping | Investigation notes |
| 3 | **Timeline:** build a minute-by-minute incident timeline from the BOTS investigation, citing evidence for each entry | Timelines | Timeline document |
| 4 | **ATT&CK mapping and threat intel:** map every attacker action to ATT&CK; compare with a public threat report and note which indicators and behaviors overlap | ATT&CK, threat intel | Mapping table |
| 5 | **Response support:** write the containment, eradication and recovery steps for the scenario using a playbook format, with owners and evidence-handling notes (what to preserve before containment) | IR lifecycle, evidence | Response plan |
| 6 | **Detection improvement:** find one attacker action your SIEM didn't alert on; write a new detection idea (Sigma or SPL) and a tuning recommendation for a noisy rule, with numbers | Tuning | Detection memo |
| 7 | **Reporting:** write two summaries of the same incident: a technical one for Tier 3/forensics and a one-page business summary for leadership (impact, risk, actions, next steps) | Reporting | Two summaries |
| 8 | **Mentorship:** write a Tier 1 "escalation quality" checklist and give written feedback on a sample weak Tier 1 ticket | Mentoring | Checklist + feedback |
| Stretch | **Tabletop:** design a 60-minute tabletop exercise for a ransomware or insider scenario at a utility | Continuous improvement | Tabletop pack |

> **Recruiter truth #2:** A clean incident timeline with cited evidence is the signature Tier 2 work product. If you can show one in an interview and explain how you built it, you'll stand out.

---

## Module 4: Certifications

The posting doesn't list certifications, but these support a Tier 2 application:

| Credential | Why | Priority |
| --- | --- | --- |
| CompTIA CySA+ | SOC analysis and incident response | High |
| GIAC GCIH | Incident handling (respected, expensive) | High (if affordable) |
| Splunk certifications (e.g., Core Certified Power User) | Likely main SIEM | Medium–High |
| GIAC GCIA | Intrusion analysis, network depth | Optional |
| CompTIA Security+ | Baseline; may matter for federal contract requirements | Baseline |

**Ask the recruiter** whether the contract requires specific certifications.

---

## Module 5: Resume and application

Tier 2 resumes should show **scope, correlation, response and mentoring**, with numbers.

| Weak bullet | Strong bullet |
| --- | --- |
| Monitored alerts | Investigated 15–20 escalated alerts a shift across Splunk, EDR and identity logs; confirmed scope and impact for each |
| Did incident response | Supported containment and recovery for 30+ incidents (phishing, malware, account compromise) using approved playbooks |
| Built timelines | Built evidence-backed incident timelines used in after-action reports and by forensics |
| Tuned alerts | Recommended tuning for 8 noisy correlation rules, cutting false positives 45% without losing coverage |
| Used threat intel | Applied threat intelligence indicators and behaviors in triage, identifying 3 related intrusions |
| Mentored | Coached 5 Tier 1 analysts on escalation quality; reduced returned tickets by 30% |
| Wrote reports | Wrote business-level incident summaries for leadership and affected system owners |

**Before applying:**

- [ ] U.S. citizen; prepared for a DOE "L" clearance investigation
- [ ] 3–5 years of experience clearly shown
- [ ] Available for 24/7 shift work
- [ ] Understand the contract-contingent status
- [ ] Splunk and EDR experience prominent

---

## Module 6: Interview prep

**Technical questions:**

1. Walk us through how you take an escalated alert and determine scope and impact.
2. How do you build an incident timeline across multiple tools?
3. A user's account shows impossible travel and a new mailbox forwarding rule. What do you investigate, and what do you contain?
4. What evidence should be preserved before containment?
5. When do you escalate to Tier 3 or forensics instead of handling it yourself?
6. How do you decide whether an alert needs tuning or a new detection?
7. Write an SPL search to find a process that made network connections shortly after being launched by an Office application.
8. How do you apply threat intelligence during an investigation?
9. How do you explain a technical incident to non-technical leadership?
10. How do you give feedback to a Tier 1 analyst whose escalations are incomplete?

**Scenarios:**

1. Tier 1 escalates suspected malware on one workstation; you find the same indicator on 12 machines.
2. A system owner refuses to isolate a server because it supports operations.
3. A recurring alert fires 500 times a day and Tier 1 has started ignoring it.
4. You discover evidence that may need legal or forensic handling.
5. Shift change happens in the middle of an active incident.

**Behavioral stories (STAR, 2–3 minutes each):** a major investigation you scoped; coordinating with system owners under pressure; a tuning or process improvement you led; mentoring a junior analyst; explaining risk to leadership; handling an ambiguous incident; a mistake and what you changed.

**Questions to ask:**

- Who is the customer, and what's the timeline for the contract award?
- What's the shift rotation, and how often does it change?
- What's the SIEM and EDR stack?
- How do Tier 1, 2 and 3 split responsibilities here?
- How does the DOE "L" clearance process work, and what can I do while it's pending?

---

## Module 7: Offer stage

1. **Pay:** $77,000 – $100,000. With strong Tier 2 experience, Splunk depth and certifications, ask for the upper part and give reasons. Ask about **shift differential** for nights, weekends and holidays.
2. **Contract contingency:** understand what happens if the award is delayed or not won. Don't resign from a current job until the offer is final and the start date is confirmed.
3. **Clearance:** confirm sponsorship and what happens if the clearance takes a long time.
4. **Benefits:** not listed in the text provided; ask.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Module 2 eligibility; Modules 1 and 2 self-assessment | Go/no-go; gap table |
| 2 | Lab week 1 (Splunk + BOTS); resume rewrite | Data map; resume v1 |
| 3 | Lab week 2 (full investigation); **apply** | Notes; application |
| 4 | Lab week 3 (timeline) | Timeline |
| 5 | Lab week 4 (ATT&CK, threat intel) | Mapping table |
| 6 | Lab week 5 (response plan) | Response plan |
| 7 | Lab week 6 (detection improvement) | Detection memo |
| 8 | Lab weeks 7–8 (reporting, mentorship) | Summaries; checklist |
| 9 | Certification study; technical questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview | Feedback |
| 12 | Tabletop stretch; offer research | Interview-ready |

**Final readiness check:**

- [ ] Eligible: U.S. citizen, DOE "L" clearance-ready, 24/7 shifts, Portland, 3–5 years
- [ ] Contract award status and timeline understood
- [ ] BOTS investigation, timeline, ATT&CK map, response plan, detection memo, two summaries, Tier 1 checklist
- [ ] Seven STAR stories showing scope, response and mentoring
- [ ] Shift differential and clearance questions ready

---

## Sources

- Everforth ECS job posting: SOC Tier 2 Analyst, Portland, OR (provided, via Indeed)
