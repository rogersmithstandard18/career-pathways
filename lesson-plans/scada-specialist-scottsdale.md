# SCADA Specialist (City of Scottsdale): Career Lesson Plan

**Job posting:** [scada-specialist-scottsdale.md](../jobs/scada-specialist-scottsdale.md)
*Prepared December 7, 2026 · Class Code 0804 · Water Resources Department*

---

## How to use this plan

This is a 12-week course for someone targeting the City of Scottsdale's SCADA Specialist role in Water Resources. The job is a **consolidated** role: SCADA administration, PLC and SCADA programming, OT cybersecurity, and IT infrastructure (VMware, Linux, backups) for water and wastewater operations, plus field work in plants and remote sites.

This posting rewards preparation more than most, for one big reason: **both required certifications can be earned before you apply**, and the application asks whether you already hold them. Each "Yes" likely strengthens your score.

| The role at a glance | |
| --- | --- |
| Employer | City of Scottsdale, Water Resources Department |
| Class / code | SCADA Specialist, 0804; non-supervisory |
| Reports to | SCADA Manager |
| Salary | $85,259.20 – $115,148.80 a year |
| Minimum | Associate's in CS, IT, process control systems, cybersecurity or related + **5 years** in ICS, SCADA programming, OT cybersecurity, or IT focused on OT; or an equivalent combination. Completing the **Scottsdale SCADA Apprentice Program** meets the experience requirement |
| Required after hire | **ADEQ Grade 1** certification (water treatment, water distribution, wastewater treatment or wastewater collections) within **6 months**; **ISA/IEC 62443 Cybersecurity Fundamentals Specialist** within **12 months** |
| Driver license | Valid, **unrestricted** license; **no major citations in the 39 months** before the start date. Graduated licenses count as restricted. Out-of-state licenses must be surrendered within 10 days of moving to Arizona |
| Residency | Must live in Arizona while employed, even if approved for remote work |
| Other | Safety-sensitive (post-offer drug screen); on-call, rotating weekends and holidays; field work in plants, cabinets, crawl spaces and at heights; lift up to 50 lb with assistance; full color vision for wiring |

**By the end you will be able to:**

1. Explain the role's four pillars: SCADA administration, control programming, OT cybersecurity, and SCADA infrastructure.
2. Program basic logic in IEC 61131-3 languages and build an Ignition HMI screen with a SQL connection.
3. Apply ISA/IEC 62443 zones and conduits to a water utility network.
4. Earn (or be scheduled for) the ADEQ Grade 1 and ISA/IEC 62443 Fundamentals certificates.
5. Write strong answers to all 17 application questions.
6. Handle technical, safety and scenario questions in the interview.

> **Recruiter truth #1:** This job sits where IT, OT and the field meet. Most applicants are strong in one of those and weak in another. Show you can cross all three, even if one is newer for you, and you'll stand out.

---

## Module 1: Decode the posting

The job is keeping Scottsdale's water and wastewater automation running, secure and modernizing. You'll administer the Ignition SCADA platform and legacy Emerson systems, program Allen-Bradley PLCs, monitor OT security with Dragos, maintain the radio and Ethernet networks linking facilities across the city, run the VMware/Linux/Commvault infrastructure under SCADA, and answer emergency calls.

**Lesson objective:** translate each duty into real tasks and evidence.

| Pillar | What it really means | Evidence the panel wants |
| --- | --- | --- |
| **SCADA administration** | Run Ignition (Perspective and Vision clients, gateways, tags, alarms, historian, SQL); support legacy Emerson ControlWave RTUs and OpenEnterprise; help users and vendors; train operators | Platforms you've administered; screens or alarm systems you built |
| **Control programming** | Write, test and deploy code for Allen-Bradley CompactLogix/ControlLogix in Studio 5000 (ladder, structured text, function blocks, SFCs); Ignition scripting | Programs you wrote, e.g., a lift station or pump control sequence |
| **OT cybersecurity** | Apply ISA/IEC 62443 zones and conduits; harden PLCs, HMIs and network gear; watch Dragos alerts; manage vulnerabilities; maintain the OT asset inventory; run security impact assessments for changes; coordinate with IT security | Segmentation you implemented; an alert you investigated; inventory you built |
| **Infrastructure and communications** | VMware ESXi hosts for SCADA servers; Commvault backups and restores; Linux patching and shell scripts; Windows/AD; fiber, Ethernet/IP, licensed radio; protocols (Modbus, DNP3, OPC UA, MQTT) | VM/backup work; a radio or network problem you fixed |
| **Field and operations** | Install, troubleshoot and repair RTUs, instruments and comms gear at plants, wells, reservoirs and lift stations; use multimeters, oscilloscopes, spectrum analyzers; follow NFPA 70E and utility safety practices | Field troubleshooting stories; safety training |
| **Modernization** | Help migrate from legacy platforms to next-generation automation | A migration you took part in |

**Words to notice:**

- **"Multi-vendor" and "legacy Emerson":** they need someone who can support old systems while helping move to new ones. Show patience with legacy gear.
- **"Coordinate with IT security teams":** IT/OT convergence. Be ready to explain how IT and OT priorities differ (OT puts safety and availability first, and you can't just reboot a PLC to patch it).
- **NERC CIP:** it's listed in the knowledge section, but it's an electric-utility standard. Knowing its ideas (asset categorization, electronic security perimeters, change management) is useful, but water utilities aren't regulated by it. Mentioning that you know the difference shows real understanding.
- **Water-sector context:** water utilities face growing OT cyber attention from federal agencies (EPA, CISA). Reading CISA's water-sector advisories before the interview is worthwhile.

**Activity (45 minutes):** For each pillar, write your strongest example. Mark each pillar strong, partial or none. That shapes your Module 3 lab.

---

## Module 2: Self-assessment and gap analysis

**Scale:** 0 = never · 1 = studied or lab · 2 = did it at work with help · 3 = did it alone · 4 = led it or taught it

| Skill area | Weight | Application question | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- | --- |
| Allen-Bradley PLCs (CompactLogix/ControlLogix, Studio 5000) | Critical | Q11, Q13 | | | |
| IEC 61131-3 languages (ladder, ST, FBD, SFC) | Critical | Q13 | | | |
| Ignition SCADA (Perspective, Vision, SQL) | Critical | Q12 | | | |
| Emerson ControlWave / OpenEnterprise | Medium (legacy) | Q8 | | | |
| ISA/IEC 62443 zones and conduits | Critical | Q10, Q14 | | | |
| OT monitoring (Dragos or similar) | High | Q8, Q14 | | | |
| Network segmentation and industrial firewalls | Critical | Q14, Q15 | | | |
| Industrial protocols (Modbus, DNP3, OPC UA, MQTT, Ethernet/IP) | High | Q15 | | | |
| Radio, fiber and Ethernet communications | High | Q15 | | | |
| VMware ESXi | High | — | | | |
| Linux administration and shell scripting | High | — | | | |
| Commvault or similar backup/DR | Medium | — | | | |
| Windows Server and Active Directory | Medium | — | | | |
| SQL databases | High | — | | | |
| Instrumentation, motors, pumps, electrical theory | High | Q8 | | | |
| Test equipment (meters, scopes, spectrum analyzers) | Medium | — | | | |
| Water/wastewater safety and NFPA 70E | High | — | | | |
| Technical documentation and asset inventory | High | — | | | |
| ADEQ Grade 1 certification | Required (6 months) | Q9 | | | |
| ISA/IEC 62443 Fundamentals Specialist | Required (12 months) | Q10 | | | |

**How to read your results:**

- **IT-strong, OT-light candidates:** focus Module 3 on PLCs, Ignition and protocols.
- **OT/controls-strong, IT-light candidates:** focus on VMware, Linux, segmentation and 62443.
- **Both certifications:** start now (Module 4).

> **Recruiter truth #2:** Q11 and Q12 are plain yes/no questions about Allen-Bradley and Ignition. If you have no real work experience, you must answer "No," but a lab and the Ignition training credentials still give you something honest to write in Q13 and the work history.

---

## Module 3: SCADA and OT security home lab

Build a small "water utility" in software: a lift station or reservoir controlled by a PLC, an Ignition HMI, a segmented network, and OT security monitoring. Plan on 8 weeks at 6–8 hours a week. Check each vendor's current license terms; several offer free trials, free training editions or open-source alternatives.

**Tools:**

- **PLC programming:** OpenPLC (free, IEC 61131-3) or CODESYS (free development environment with a soft PLC). For real Allen-Bradley experience, look for used training hardware, community college lab access, or Rockwell's emulation software. Studio 5000 licenses are expensive.
- **SCADA:** Ignition (Inductive Automation offers a free trial mode and a free non-commercial edition; check current terms). Inductive University offers free Ignition training and credentials.
- **Network:** pfSense/OPNsense, a managed switch or virtual switches for VLANs.
- **Monitoring:** open-source OT network analysis tools such as Malcolm (from CISA and Idaho National Laboratory) or Security Onion with Zeek, which parse Modbus and DNP3.
- **Infrastructure:** VMware ESXi (check current free licensing) or another hypervisor; Ubuntu/RHEL server; a SQL database (MySQL, PostgreSQL or SQL Server Express).

| Lab week | Build | Covers | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Hypervisor host, Linux server, SQL database; hardened with SSH keys, firewall, patching; a backup job and test restore | Infrastructure, Linux, backup | Build notes, restore log |
| 2 | **PLC: lift station logic.** Two pumps with lead/lag alternation, high/low wet-well level alarms, run-time totals, fault handling. Write it in ladder, then rewrite one routine in structured text and one in function block | IEC 61131-3 | Program files + logic description |
| 3 | Add a **sequential function chart** (e.g., filter backwash or startup sequence) and simulate inputs | SFC, sequencing | Screenshots |
| 4 | **Ignition:** connect to the PLC over Modbus TCP (or a supported driver); build a Perspective overview screen, pump faceplates, alarms, and a SQL-backed trend/history | Ignition, SQL | Screen recordings |
| 5 | **Protocols:** capture Modbus traffic in Wireshark; explain function codes; read about DNP3 (outstations, unsolicited reporting) and OPC UA (security modes, certificates); publish a tag to MQTT | Data communications | Annotated captures |
| 6 | **62443 zones and conduits:** split the lab into zones (enterprise, DMZ, SCADA servers, control, field) with firewall conduits allowing only required traffic; document a zone/conduit diagram and a target security level for each zone | ISA/IEC 62443, segmentation | Diagram + firewall rule table |
| 7 | **Hardening and monitoring:** remove default credentials, disable unused services, lock down HMI access, set up OT monitoring (Malcolm/Zeek) and trigger alerts (an unauthorized Modbus write, a new device appearing) | Hardening, OT monitoring | Alert screenshots + incident note |
| 8 | **Asset inventory and security impact assessment:** build an OT asset inventory (device, firmware, IP, zone, owner, criticality); write a security impact assessment for a proposed change ("add a remote vendor access path") | Documentation, change risk | Inventory + assessment |
| Stretch | Radio basics: learn licensed radio concepts (frequency, path, fade margin, antennas); if possible, shadow a radio or SCADA tech at a utility or community college | Field comms | Notes |

**Safety rule:** don't connect lab tools to any real utility or industrial network. Never scan or probe a control system you don't own.

> **Recruiter truth #3:** A short screen recording of your lift-station HMI (pumps alternating, alarms firing, trends updating) is a powerful thing to describe in an interview, especially if you don't yet have work experience on Ignition.

---

## Module 4: Get the two required certifications now

Both certifications are required after hire, but the application asks whether you already hold them (Q9 and Q10). Earning them first strengthens your application and removes a probation-period risk.

### ADEQ Grade 1 (water or wastewater)

- In Arizona, [no water or wastewater facility work experience is needed to take the Grade 1 exam](https://azdeq.gov/opCert).
- To sit for it, you need [a high school diploma or GED, and you must score 70 or higher, then certify your results with ADEQ through its Operator Certification Portal](https://azdeq.gov/opcert).
- [Arizona uses Water Professionals International (WPI) exams](https://air.azdeq.gov/node/643) in four disciplines: water distribution, water treatment, wastewater treatment and wastewater collections.
- **Which one to take?** Any of the four meets the requirement. Water distribution or wastewater collections often suit SCADA staff because they cover the pumps, lift stations, wells and reservoirs that SCADA monitors. Ask the SCADA Manager's team which they prefer.
- **Prep:** Arizona community colleges and workforce programs offer short Grade 1 & 2 prep courses. Study the WPI "need-to-know" criteria and operator math.

### ISA/IEC 62443 Cybersecurity Fundamentals Specialist (CFS)

- This is a course-plus-exam certificate, not a standalone exam. [Complete ISA's IC32 course ("Using the ISA/IEC 62443 Standards to Secure Your Industrial Control Systems") and pass the exam](https://programs.isa.org/isa/iec-62443-cybersecurity-certificate-program-australia).
- [The IC32 course registration includes the exam fee](https://www.isa.org/training-and-certification/isa-training/instructor-led/course-descriptions/ic32e). Formats include classroom, virtual classroom, instructor-guided online and self-paced modular.
- It's the prerequisite for ISA's advanced 62443 certificates (Risk Assessment, Design, Maintenance) if you want to grow later.

### Other helpful credentials

| Credential | Why it helps |
| --- | --- |
| Inductive University Ignition credentials | Free; directly supports Q12 and Q13 |
| Rockwell or community college PLC courses | Hands-on Allen-Bradley experience for Q11 |
| CISA free ICS cybersecurity training (online and in-person courses) | OT security foundations; good for Q14 |
| GIAC GICSP (Global Industrial Cyber Security Professional) | Respected IT/OT/engineering bridge cert; longer-term goal |
| CompTIA Network+ / Security+ | IT fundamentals if that's your weaker side |
| NFPA 70E / OSHA training | Field safety; OSHA training is required on the job anyway |

**Ask about the apprentice program:** Scottsdale's SCADA Apprentice Program counts toward the experience requirement. If you're early in your career, ask the City's HR or the Water Resources team when it next recruits.

---

## Module 5: The 17 application questions

**Yes/no and multiple-choice questions:**

| Q | Question | How to answer well |
| --- | --- | --- |
| 1 | Current City of Scottsdale employee? | Factual |
| 2 | Valid, non-expired, not suspended/revoked license? | Factual. Pull your ADOT MVD record to confirm |
| 3 | License restrictions (interlock, court-mandated hours, graduated license, other non-medical) | Factual. Note: a **graduated license counts as restricted** and doesn't meet the requirement. Vision correction isn't a restriction |
| 4 | Education level | Pick only what you've completed, and **list the degree with its major in the Education section** |
| 5 | Name of your major | Just the major (e.g., "Computer Science"), not the degree type, and never "See resume." Write "None" if you have no degree |
| 6 | Completed the Scottsdale SCADA Apprentice Program? | Factual |
| 7 | Years in ICS, SCADA programming, OT cybersecurity or OT-focused IT | Buckets: <1, 1–3, 3–5, 5–7, 7+. Count only OT-related time. Your work history must support it |
| 9 | Current ADEQ Grade 1+ certification? | Yes only if current, and **list it in the Certifications section** |
| 10 | Current ISA/IEC 62443 CFS or higher? | Same: yes only if earned, and list it |
| 11 | Experience programming and maintaining Allen-Bradley PLCs? | Yes only with real work experience, and **show it in Work Experience** |
| 12 | Experience programming and maintaining Ignition SCADA? | Same rule |
| 16 | How you heard about the job | Factual |
| 17 | Email acknowledgment | Yes, and check spam folders, since interview invitations may come by self-schedule email |

**Written answers (Q8, Q13, Q14, Q15).** The City says not to write "See resume," and that anything you mention must also appear in your Work Experience section. Use this pattern, 120–250 words each:

> **Employer + years → systems and tools → what you did → scale (sites, devices, tags, users) → result.**

### Q8 — Summarize your ICS/SCADA/OT experience (with employer names)

- **Sample:** "At [Utility/Company] ([2019–present], 6 years) I support SCADA for [32] water and wastewater sites. I administer [Ignition 8.1] with [12,000] tags across two redundant gateways, program [Allen-Bradley CompactLogix] PLCs in Studio 5000, and maintain [Emerson ControlWave] RTUs at remote wells. I also manage [VMware] hosts for SCADA servers, [Commvault] backups, and the [licensed radio and fiber] network. Before that, at [Company] ([2016–2019]), I was [an IT technician supporting plant-floor networks]…"

### Q13 — Programming industrial control systems

- **Sample:** "I've written and maintained PLC programs for [lift stations, booster pumps and chemical feed] in [ladder and structured text] using [Studio 5000]. Examples: [lead/lag/standby pump alternation with fault fallback; wet-well level control with high-level alarms; a chlorine residual PID loop]. I test changes offline, document them, and deploy during scheduled windows with operations sign-off. In Ignition I've built [Perspective] screens, alarm pipelines, and [Python/Jython] scripts that write to [SQL] for reporting."
- **No work experience?** Describe your lab and training honestly: "In a self-built lab using [OpenPLC/CODESYS], I programmed…; I completed [Inductive University] Ignition training…" Label it as lab work.

### Q14 — ISA/IEC 62443 experience

- **Sample:** "I helped segment our SCADA network using the 62443 zone and conduit model: we defined [enterprise, DMZ, SCADA server, control and field] zones, set target security levels, and restricted conduits to required protocols through [industrial firewalls]. I maintained the OT asset inventory that fed the risk assessment, hardened [HMIs and PLCs] (default credentials removed, unused services disabled, [controller key switches] in RUN), and reviewed [Dragos] alerts with our IT security team. [I hold / am completing] the ISA/IEC 62443 Cybersecurity Fundamentals Specialist certificate."

### Q15 — Data communications (radio or Ethernet)

- **Sample:** "I maintain [licensed 900 MHz radio] links to [20] remote sites, including path checks, antenna alignment and [spectrum analyzer] troubleshooting, and a [fiber Ethernet ring] between plants using [managed industrial switches] and VLANs. I've configured [Modbus TCP, DNP3 and Ethernet/IP] communications and diagnosed polling failures with [Wireshark and protocol diagnostics]. One example: [a site dropping out at dawn, traced to a degraded antenna connector; replaced it and restored a 20 dB fade margin]."

**Final checks before submitting:**

- [ ] Every "Yes" is backed by Work Experience or Certifications entries, as the City requires
- [ ] Q7 bucket matches dated OT experience
- [ ] No "See resume" anywhere
- [ ] Degree and major listed in Education
- [ ] Driving record checked against the 39-month rule

---

## Module 6: Resume and work history

| Weak bullet | Strong bullet |
| --- | --- |
| Worked on SCADA | Administered Ignition SCADA for 32 water/wastewater sites (12,000 tags; redundant gateways) |
| Programmed PLCs | Programmed 18 Allen-Bradley CompactLogix PLCs for lift stations and boosters; cut pump short-cycling 40% with improved alternation logic |
| Did OT security | Implemented 62443 zones and conduits across 5 zones; reduced allowed OT firewall rules from 140 to 38 |
| Monitored the network | Tuned Dragos alerting and investigated 25 alerts in 6 months with IT security; documented each finding |
| Fixed radios | Maintained licensed radio links to 20 remote sites; raised telemetry uptime from 96% to 99.6% |
| Handled servers | Ran VMware ESXi hosts for 14 SCADA VMs; completed quarterly Commvault restore tests |
| Wrote documentation | Built an OT asset inventory of 600 devices and SOPs for SCADA changes and emergency response |

---

## Module 7: Interview prep

Expect a panel with the SCADA Manager, a senior SCADA or controls person, possibly someone from operations or IT security, and HR. There may be a practical element, such as reading a ladder program, explaining a P&ID or a network diagram, or a troubleshooting walkthrough.

**Technical questions:**

1. Explain how a lead/lag pump alternation routine works and how you'd handle a failed lead pump.
2. When would you use structured text instead of ladder logic?
3. What's the difference between Ignition Perspective and Vision?
4. How do you connect Ignition to a SQL database, and what would you store there?
5. Modbus vs. DNP3: what's the difference, and why do utilities like DNP3 for remote sites?
6. What are OPC UA's security features?
7. Explain zones and conduits in ISA/IEC 62443 and how you'd apply them to our water system.
8. How do you patch an OT system that can't be taken down at will?
9. What does an OT monitoring platform like Dragos detect that IT tools miss?
10. A remote site stops reporting. Walk through your troubleshooting from the HMI to the radio to the RTU.
11. How do you do a security impact assessment for a firmware upgrade?
12. How do you back up and restore SCADA servers and PLC programs?
13. What safety precautions apply when working in an energized control cabinet (NFPA 70E)?
14. What hazards would you prepare for at a wastewater lift station?

**Scenario practice:**

1. At 2 a.m. on call, the HMI shows a reservoir level dropping fast and a booster station offline.
2. Dragos alerts on an unexpected Modbus write to a PLC from an engineering workstation.
3. A vendor needs remote access to update their equipment this week.
4. Operations asks for a logic change "right now" to fix a nuisance alarm.
5. You find an undocumented device on the control network.

**Behavioral stories (STAR, 2 minutes each):**

- A field problem you solved under time pressure
- A legacy system you kept running or helped migrate
- Working with IT security on an OT issue
- Training an operator or coworker
- A change that went wrong and what you learned
- Following safety procedures when others wanted to rush
- Learning a new platform quickly

**Questions to ask:**

- Where is the utility in its migration from Emerson to newer platforms?
- How is the SCADA network segmented today, and what's next?
- How do SCADA and IT security split responsibilities for Dragos alerts?
- How often does the on-call rotation come around, and what are typical callouts?
- Which ADEQ discipline does the team prefer for the Grade 1 requirement?

---

## Module 8: Offer stage

1. **Post-offer drug screen** (safety-sensitive position).
2. **Driving record check:** unrestricted license, no major citations in 39 months.
3. **Residency:** you must live in Arizona while employed. Out-of-state licenses must be surrendered within 10 days of moving.
4. **Certification deadlines:** Grade 1 within 6 months and ISA CFS within 12 months, unless you already hold them. Ask whether the City pays for training and exams.
5. **Salary:** $85,259.20 – $115,148.80. Ask HR about typical starting placement. If you bring both certifications, Allen-Bradley and Ignition experience, and OT security skills, ask for placement above the minimum and explain why.
6. **Ask about:** on-call and standby pay, weekend shift rotation, Arizona State Retirement System (ASRS), tuition and certification reimbursement, and take-home vehicle rules for on-call.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; check driving record; register for the ADEQ Grade 1 exam and ISA IC32 | Gap table; exam/course dates |
| 2 | Lab week 1 (infrastructure); start Grade 1 study | Server + backup |
| 3 | Lab week 2 (PLC lift station); start Inductive University | PLC program |
| 4 | Lab week 3 (SFC); ISA IC32 course | SFC demo |
| 5 | Lab week 4 (Ignition HMI) | HMI recording |
| 6 | **Take Grade 1 exam**; lab week 5 (protocols) | Grade 1 result |
| 7 | **Take ISA CFS exam**; lab week 6 (zones and conduits) | CFS result; zone diagram |
| 8 | Lab week 7 (hardening, monitoring); draft Q8, Q13, Q14, Q15 | Alert notes; drafts |
| 9 | Lab week 8 (inventory, impact assessment); **apply** | Application submitted |
| 10 | Technical questions out loud; 7 STAR stories | Story sheet |
| 11 | Scenario drills; mock panel | Feedback notes |
| 12 | Offer-stage prep; final polish | Interview-ready |

**Final readiness check:**

- [ ] ADEQ Grade 1 earned (or scheduled) and listed in Certifications
- [ ] ISA/IEC 62443 CFS earned (or in progress) and listed
- [ ] Lift-station PLC program and Ignition HMI demo complete
- [ ] Zone/conduit diagram and OT asset inventory complete
- [ ] All 17 questions answered consistently with work history
- [ ] Driving record meets the 39-month rule; license unrestricted
- [ ] Seven STAR stories and 14 technical answers practiced

---

## Sources

- [ADEQ: Operator Certification Program](https://azdeq.gov/opCert)
- [ADEQ: Operator Certification requirements](https://azdeq.gov/opcert)
- [ADEQ: Operator Certification Examination](https://air.azdeq.gov/node/643)
- [ISA: IC32 course description](https://www.isa.org/training-and-certification/isa-training/instructor-led/course-descriptions/ic32e)
- [ISA: ISA/IEC 62443 Cybersecurity Certificate Program](https://programs.isa.org/isa/iec-62443-cybersecurity-certificate-program-australia)
