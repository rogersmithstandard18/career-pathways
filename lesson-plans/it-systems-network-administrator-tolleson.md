# IT Systems Network Administrator — Career Lesson Plan

**Job posting:** [it-systems-network-administrator-tolleson.md](../jobs/it-systems-network-administrator-tolleson.md)
_Dec 3, 2026 · @Cyber-blues_

## How to use this plan

This 12-week course prepares a network-leaning IT generalist to win the City of Tolleson's IT Systems Network Administrator job. It coaches you like a recruiter would: what the City is really hiring for, how to get past the application screen, and how to prove you can run the network and the servers on your own.

### The role at a glance

| | |
|---|---|
| **Employer** | City of Tolleson, 9055 W. Van Buren St., Tolleson, AZ 85353 |
| **Type** | Full-time, exempt, on-call and after-hours as needed |
| **Hiring range** | $95,322.91 – $100,000.00 a year, depending on experience |
| **Full salary range** | $95,322.91 – $142,984.36 a year |
| **Minimum** | Associate degree in a related field + 5 years of progressively responsible experience (experience can substitute for the degree) |
| **Preferred** | CCNA, other Cisco/Microsoft/cloud/firewall/security certs, multiple firewall platforms, local government IT |
| **Also required** | Arizona driver's license; background check, fingerprinting, drug and alcohol test, physical; lift 50 lb |
| **Contact** | Employee Resources, 623-474-4989, careers@tolleson.az.gov |

### By the end you will be able to:

- Explain why this is a network-first job and what that changes about your prep.
- Configure, secure and troubleshoot Cisco switches, routers and an enterprise firewall in a lab.
- Support the Windows, Hyper-V/VMware and Microsoft 365/Intune side well enough to work alone.
- Fill out the City's application completely so you aren't rejected at the screen.
- Handle a panel interview with prepared technical answers and stories.
- Get through the offer stage and negotiate within the range.

> **Recruiter truth #1:** Tolleson is a small city with a small IT team. They need someone who can fix a switch, a firewall rule, a server and a user's Intune enrollment on the same afternoon without help. Every module is built around proving that independence.

---

## Module 1: Decode the posting

This job is a **Cisco network and firewall administrator first** and a systems generalist second. The posting says it outright: the role "emphasizes Cisco networking and enterprise firewall administration." Prep in that order.

**Lesson objective:** turn each part of the posting into concrete tasks and the proof that shows you can do them.

| Posting area | What it really means day to day | Evidence a hiring manager wants |
|---|---|---|
| Cisco networking | Configure IOS switches and routers; VLANs, trunks, inter-VLAN routing, OSPF or static routes; wireless controllers and APs; segment cameras, VoIP and public Wi-Fi from City systems | Number of switches/sites you managed; a segmentation project |
| Enterprise firewalls | Write and clean up rules, NAT/PAT, site-to-site and remote-access VPNs, IPS policy; read logs and packet captures to find a blocked or bad flow | A rule-cleanup or VPN project; a security issue you caught in logs |
| Servers and storage | Windows and Linux servers, Active Directory, DNS/DHCP, storage, backups and restores | Server count; a restore you did under pressure |
| Virtualization | Hyper-V and/or VMware hosts and VMs | Host/VM count; a migration between hosts |
| Microsoft cloud | Microsoft 365, Exchange Online, Entra ID, Azure, Intune device management | Intune enrollment or compliance policies you built |
| "INTRA" technologies | Not a standard industry term. It may be a specific vendor platform the City uses | Ask HR or the panel what it refers to (see tip below) |
| Security and continuity | Hardening, patching, vulnerability fixes, incident response, DR and business continuity | Patch compliance numbers; an incident you handled |
| Tier 2/3 support | You're the escalation point: the hard tickets land on you | A tough problem you solved that others couldn't |
| Documentation and training | Network diagrams, procedures, reports, training for staff | A diagram or SOP you can describe |

**Words to notice:** "independently" appears three times. "Multiple enterprise firewall platforms" and "local government IT" are preferred. If you have city, county, school district or utility experience, put it up front.

**Tip on "INTRA":** Call Employee Resources (623-474-4989) or email careers@tolleson.az.gov before you apply. Ask what "INTRA platforms" refers to. It's a fair question, shows initiative, and tells you what to study. Don't guess on your application.

**Physical side:** The job includes lifting equipment up to 50 lb, working in server rooms, and driving City vehicles between facilities. Be ready to talk about hands-on rack, cabling and hardware work, not just console work.

**Activity (30 min):** Highlight every technology in the posting. Mark each one **green** (did it alone at work), **yellow** (did it with help or in a lab) or **red** (never). Bring the result to Module 2.

---

## Module 2: Self-assessment and gap analysis

The network and firewall rows carry the most weight, so get those to at least **2** before you interview. A weaker score on servers or cloud is easier to forgive at a small city if you can show you learn fast.

**Scale:** 0 = never touched it · 1 = followed a guide in a lab · 2 = did it at work with help · 3 = did it at work alone · 4 = designed it or taught it

| Skill area | Weight | My score (0–4) | Proof I can cite | Gap action |
|---|---|---|---|---|
| Cisco IOS CLI: switches, VLANs, trunks, port security | Critical | | | |
| Routing: static, OSPF, inter-VLAN, WAN links | Critical | | | |
| Cisco wireless (controllers, APs, SSIDs) | High | | | |
| TCP/IP, subnetting, DNS, DHCP | Critical | | | |
| Firewall rules, objects, NAT/PAT | Critical | | | |
| VPN: site-to-site and remote access | Critical | | | |
| IPS, logging, traffic and packet analysis (Wireshark) | Critical | | | |
| A second firewall platform (Palo Alto, Fortinet, Cisco Secure Firewall, SonicWall) | Preferred | | | |
| Windows Server, Active Directory, Group Policy | High | | | |
| Linux servers | Medium | | | |
| Storage and backup/restore | High | | | |
| Hyper-V and VMware | High | | | |
| Microsoft 365, Exchange Online | High | | | |
| Entra ID and Azure basics | High | | | |
| Intune device management | High | | | |
| Hardening, patching, vulnerability management | High | | | |
| Incident response, DR, business continuity | High | | | |
| Documentation, diagrams, training others | High | | | |
| Project planning: upgrades and migrations | Medium | | | |
| Local government IT | Preferred | | | |

**How to read your results:**

- Any **Critical** row at 0 or 1: that's your Module 3 priority, starting this week.
- **High** rows at 1: one focused lab each. Aim for a screenshot and a short write-up.
- Rows at 3–4: these become application entries and interview stories.

> **Recruiter truth #2:** For this role, one solid story about tracing a broken flow through a switch, a firewall and a server is worth more than a long list of technologies.

---

## Module 3: Network and firewall home lab

Build a lab that looks like a small city: a City Hall site, a police or public-works branch site, a firewall at the edge, and servers and cloud behind it. Plan on **8 weeks at 6–8 hours a week**, with networking first.

**Tools (free or low cost):** Cisco Packet Tracer (free with a Cisco Networking Academy account) for weeks 1–2; GNS3, EVE-NG or Cisco Modeling Labs for real IOS images; used Cisco switches (a Catalyst 2960 or 3560 is cheap) for hands-on cabling and console work; pfSense or OPNsense plus a vendor firewall VM on trial (check Fortinet's and Palo Alto's current lab or evaluation options); Wireshark; Windows Server evaluation; Hyper-V; a Microsoft 365 Business Premium trial tenant for Entra ID and Intune.

| Lab week | Build | Skills it proves | Keep as evidence |
|---|---|---|---|
| 1 | Two-site network in Packet Tracer: VLANs for staff, VoIP, cameras, guest Wi-Fi; trunks; port security | Cisco switching, segmentation | Network diagram + VLAN table |
| 2 | Inter-VLAN routing, OSPF between sites, DHCP relay, ACLs that keep guest off City VLANs | Routing, ACLs | Config files, ping/traceroute tests |
| 3 | Real IOS in GNS3/EVE-NG or physical switches: SSH only, AAA, SNMPv3, syslog, NTP, config backups | Device hardening, management | Hardening checklist |
| 4 | Edge firewall: zones, objects, rules, NAT/PAT for a public web server; clean up a messy rule set on purpose | Firewall admin, NAT | Before/after rule list with reasons |
| 5 | Site-to-site VPN between sites; remote-access VPN with MFA; enable IPS; capture traffic with Wireshark and find a blocked flow in the logs | VPN, IPS, packet and log analysis | Troubleshooting write-up with screenshots |
| 6 | Second firewall platform: rebuild the week 4–5 policy on a different vendor | Multiple firewall platforms | Side-by-side comparison notes |
| 7 | Windows Server DC with DNS/DHCP, file server, Hyper-V host with 3 VMs; backup and a test restore | Servers, AD, virtualization, backup | Restore-test log |
| 8 | Entra ID sync, Exchange Online mailbox, Intune: enroll a Windows device, push a compliance policy and BitLocker | Microsoft cloud, Intune | Admin-center screenshots |
| Stretch | Cisco wireless lab (Packet Tracer WLC); an Azure VNet joined to your lab by site-to-site VPN | Wireless, hybrid cloud | Diagram of hybrid design |

**Rules for the lab:**

- **Draw the diagram first, then build.** Network diagrams are listed duties, and the panel may ask you to sketch one.
- **Break it on purpose:** wrong VLAN on a port, a missing NAT rule, a VPN phase-2 mismatch. Fix it and write down the steps.
- **Save every config to Git** (scrub passwords). It's your portfolio.

> **Recruiter truth #3:** If you can explain, start to finish, how a packet gets from a police laptop to an Azure server through VLANs, a firewall and a VPN, you're ahead of most applicants.

---

## Module 4: Certifications strategy

CCNA is the one certification this posting names, so it comes first. Everything else is a bonus. But watch the calendar: the CCNA exam changes version in early February 2027, and that affects when you should test.

**CCNA timing decision:**

- The current 200-301 CCNA v1.1 exam can be taken through **February 2, 2027**. The new v2.0 exam starts **February 3, 2027**, with the same exam code (Cisco Learning blog).
- **Already well into CCNA study?** Book v1.1 before February 2. It gets the cert on your application sooner.
- **Starting from scratch?** Don't rush v1.1. Study the v2.0 exam topics, list CCNA as "in progress" on your application, and test in spring 2027.
- Either way it's a 120-minute exam, about $300 in the U.S.

| Certification | Covers in this posting | Priority | Notes |
|---|---|---|---|
| Cisco CCNA | Switching, routing, wireless, IP services, security basics | 1 — named as preferred | See timing above |
| A firewall vendor cert (Palo Alto, Fortinet NSE, or Cisco security track) | Firewall admin, VPN, IPS | 2 | Pick the platform you're most likely to run; check the vendor site for current entry-level certs |
| Microsoft 365 / Endpoint Administrator (Intune) | M365, Entra ID, Intune | 3 | Strong match for the Microsoft cloud duties; check Microsoft Learn for current exam codes |
| Azure Administrator Associate | Azure, Entra ID | 4 | Good if you already know M365 |
| CompTIA Security+ or CySA+ | Hardening, incident response, vulnerability management | Optional | Useful proof for the security duties |

**How to list certs on the application:** name, issuer, date earned, credential ID. For a cert in progress: "Cisco CCNA (200-301) — in progress, exam planned April 2027."

> **Recruiter truth #4:** The posting says "CCNA certification or equivalent experience." If you've run Cisco gear for years without the cert, say so plainly with numbers: "Administered 45 Catalyst switches and 2 ISR routers across 6 sites."

---

## Module 5: The application form and minimum qualifications

Tolleson screens on the **application form**, not your resume. The posting says a resume can't replace the application and incomplete applications may be rejected. Treat every job-history box like a resume bullet.

**Minimum qualifications: how to show you meet them**

| Requirement | How to prove it on the form |
|---|---|
| Associate degree in CS, IT, network administration, cybersecurity or related | Enter school, degree, major and graduation date. A bachelor's or higher counts too |
| No degree? | The posting accepts directly related experience in place of education. Add a note in the application (or cover letter field) with the math: "7 years of network and systems experience; 2 years substituting for the associate degree, 5 years meeting the experience minimum." Confirm with Employee Resources how they count it |
| 5 years of progressively responsible experience | Every job entry needs start and end month/year and hours per week. Duties must name networks, firewalls, servers, storage, virtualization and Microsoft cloud |
| "Progressively responsible" | Show growth in titles or scope: help desk → network/systems tech → administrator |
| Arizona driver's license | Answer yes only if you have one or can get one by your start date. Out-of-state? Check Arizona MVD rules for new residents first |

**Screening questions to expect.** The posting doesn't list them, but city applications usually ask:

- Highest education completed. Pick what you have finished.
- Years of related experience. Count honestly, and make sure your job entries add up to the same number.
- Driver's license, yes or no.
- Certifications held, with uploads.
- Willingness to work on-call and after hours.
- Willingness to complete a background check, fingerprinting and drug testing.
- Ability to lift 50 lb and perform the physical duties.
- Free-text questions such as "Describe your experience with Cisco networking and enterprise firewalls." Answer these with the bullet formula in Module 6, three to five sentences each, with numbers.

**Writing duties into each job entry:**

- Start with networking and firewall work, since that's the emphasis.
- Use the posting's exact words: Cisco IOS, VLAN, ACL, NAT/PAT, VPN, intrusion prevention, packet capture, Hyper-V, VMware, Entra ID, Intune, Microsoft 365, backup, disaster recovery, Tier 2/Tier 3.
- Note local-government, school, utility or public-safety work clearly. It's a stated preference.

**Before you submit:**

- [ ] Every job entry has month/year dates, hours per week, supervisor and complete duties
- [ ] Experience years in the screening answer match the job entries
- [ ] Education or experience substitution is explained
- [ ] Certifications uploaded as clear PDFs
- [ ] Asked Employee Resources what "INTRA" refers to
- [ ] Resume and cover letter attached as extras, if the portal allows

---

## Module 6: Resume, application history and supporting materials

Write one master list of accomplishment bullets, then copy the best ones into the application's job entries and your resume. Lead with network and firewall work in every role where you did it.

**Bullet formula:** Action verb + what + scale + result.

| Weak bullet | Strong bullet |
|---|---|
| Managed switches | Administered 40 Cisco Catalyst switches and 60 access points across 8 City sites using Cisco IOS |
| Worked on the firewall | Cleaned up 300 firewall rules to 140, removing 25 any-any rules and closing 3 audit findings |
| Set up VPNs | Built site-to-site VPNs to 4 remote facilities and MFA remote-access VPN for 120 staff |
| Did troubleshooting | Traced intermittent VoIP drops to a duplex mismatch using packet captures; cut tickets by 70% |
| Segmented the network | Moved cameras, VoIP and guest Wi-Fi onto separate VLANs with ACLs, isolating 300 IoT devices |
| Supported Intune | Enrolled 250 laptops in Intune with compliance and BitLocker policies |
| Ran backups | Ran nightly backups for 35 VMs on Hyper-V; restored a file server in 2 hours after ransomware was blocked |

**Resume structure (1–2 pages):**

- **Summary:** "Network and systems administrator with 6 years supporting Cisco networks, Fortinet and Cisco firewalls, Hyper-V/VMware and Microsoft 365 for a 400-user public agency. CCNA."
- **Skills grid:** Cisco networking · Firewalls & security · Servers & storage · Virtualization · Microsoft cloud (M365, Entra ID, Intune, Azure) · Backup & DR · Documentation.
- **Experience:** month/year dates, 4–6 bullets per job, network work first.
- **Certifications, Education, Lab portfolio** (GitHub link to sanitized configs and diagrams).

**Cover letter (one page):**

- **Why Tolleson:** a small city where one administrator has a big impact, and your interest in serving the community.
- **Two proof stories:** one network/firewall, one server or Microsoft cloud.
- **How you meet the minimums,** any degree substitution, and your readiness for on-call and the physical duties.

**Portfolio piece to bring:** a one-page network diagram from your lab (two sites, VLANs, firewall, VPN, Azure). Panels remember candidates who hand them something concrete.

---

## Module 7: Interview prep

Expect a structured panel, possibly including the IT manager, someone from another department and HR, and possibly a hands-on or whiteboard exercise. Every answer is scored, so be organized and concrete.

| Question type | What they score | How to answer |
|---|---|---|
| Technical | Accuracy and depth | Define it → how you've configured it → a pitfall you've seen |
| Troubleshooting scenario | Method, calm, independence | Scope impact → work through the layers from physical up → check logs and captures → fix → tell users → document |
| Behavioral | Judgment, service, teamwork | STAR with a number in the Result |

**Technical practice questions (networking and firewall first):**

1. Walk us through what happens when a user on VLAN 20 pings a server on VLAN 30.
2. Access port versus trunk port. What is the native VLAN, and why does it matter for security?
3. How would you segment cameras, VoIP and guest Wi-Fi from City staff?
4. Static routes versus OSPF: when would you use each in a multi-site city?
5. Explain NAT versus PAT. How would you publish an internal web server safely?
6. A site-to-site VPN is up but traffic doesn't pass. What do you check?
7. How do you organize and clean up a firewall rule base? How do you know a rule is unused?
8. What does an IPS do differently from an ACL? How do you handle false positives?
9. You have a packet capture of a slow application. What do you look for in Wireshark?
10. How do you harden a Cisco switch? (SSH, AAA, unused ports shut, port security, BPDU guard, logging)
11. Hyper-V versus VMware: what have you run, and how do you move a VM between hosts?
12. How does Intune enrollment work, and what's a compliance policy versus a configuration profile?
13. What happens to sign-ins if Entra ID sync from on-prem AD stops?
14. How do you prove a backup works?

**Scenario practice:**

- Monday 7 a.m.: the police substation can't reach City Hall systems, but the internet works there.
- The firewall logs show repeated outbound connections from a finance PC to an unknown overseas IP.
- A department wants a new public Wi-Fi network at the library by Friday.
- Your only core switch needs an IOS upgrade. Plan it so City services aren't disrupted.
- Microsoft 365 is fine, but users at one site can't print or reach file shares.

**Behavioral stories to prepare (one STAR each, under 2 minutes):**

- A network or firewall problem you solved alone
- An upgrade or migration you planned and carried out
- A security incident you spotted or contained
- Explaining a technical issue to a non-technical department head
- Great customer service under pressure (an angry user, an outage)
- A time you documented or trained so others could follow
- A mistake you made and what you changed afterward

**Questions to ask the panel:**

- What does "INTRA" refer to in your environment? (If you didn't get an answer before applying.)
- How large is the IT team, and how do Tier 1 and Tier 2/3 split?
- What firewall and switching platforms run today? Any refresh coming?
- What are the top projects for the next 12 months?
- What does on-call look like in practice?

**Day-of checklist:**

- [ ] Printed copies of resume and lab network diagram
- [ ] One-page sheet with your 7 STAR story keywords
- [ ] Comfortable clothes you can still look professional in, in case of a server-room tour
- [ ] Thank-you email to the panel within 24 hours

---

## Module 8: Offer stage

A conditional offer isn't final until you pass the City's checks, so prepare for them early, and negotiate within the **hiring range**, not the full range.

**Pre-employment steps (safety-sensitive position):**

- **Background investigation and fingerprinting.** Have 7–10 years of addresses, employers and references ready. Be upfront about anything that may come up; surprises cost more than disclosures.
- **Drug and alcohol test.** This is a safety-sensitive role, so ask Employee Resources about the City's testing policy if you have questions about prescriptions.
- **Post-offer physical assessment.** Expect lifting (up to 50 lb to waist height), bending, kneeling and climbing, matching the posting's physical requirements.
- **Driver's license and record check.** You'll drive City vehicles between facilities.

**Salary:**

- The hiring range is **$95,322.91 – $100,000.00**, based on experience. The full range goes to $142,984.36, but that upper part is for growth after hire.
- If you exceed the minimums (more years, CCNA, firewall certs, local government experience), it's reasonable to ask for the top of the hiring range. Point to specific qualifications, not personal needs.
- Ask about the full package too: retirement (Arizona public employers usually participate in the state retirement system; confirm which plan), health, paid leave, on-call or call-back pay, training and certification reimbursement, and how step or merit increases work.
- Internal candidates are handled under Section 603 of the City's Employee Handbook.

**What to say if asked your salary expectation:** "Based on my experience with Cisco networking, firewalls and Microsoft cloud, I'd be looking at the top of the posted hiring range, around $100,000. I'm also interested in how growth through the full range works."

---

## 12-week schedule

Apply in week 3 if the posting is still open. Small cities can fill roles quickly, and you can keep building the lab while they screen.

| Week | Focus | Deliverable |
|---|---|---|
| 1 | Modules 1–2; call HR about "INTRA"; lab week 1 (VLANs) | Gap table, network diagram |
| 2 | Module 5–6 drafts; lab week 2 (routing, ACLs) | Master bullet list, application drafted |
| 3 | Submit application; lab week 3 (device hardening) | Application submitted, certs uploaded |
| 4 | Lab week 4 (firewall, NAT); decide CCNA timing (Module 4) | Firewall rule write-up; exam date chosen |
| 5 | Lab week 5 (VPN, IPS, Wireshark) | Troubleshooting write-up |
| 6 | Lab week 6 (second firewall platform) | Platform comparison notes |
| 7 | Lab week 7 (Windows, Hyper-V, backup) | Restore-test log |
| 8 | Lab week 8 (Entra, Intune); write 7 STAR stories | Intune screenshots, story sheet |
| 9 | Technical question drills, out loud | Recorded answers |
| 10 | Scenario drills; mock panel with a peer | Feedback notes |
| 11 | CCNA exam or continued study; stretch labs | Cert earned or date booked |
| 12 | Offer-stage prep (Module 8); final polish | Documents ready for background check |

**Final readiness check:**

- [ ] No Critical row below 2 on my gap table
- [ ] Application complete: every job entry has dates, hours and full duties
- [ ] Know what "INTRA" means for this City
- [ ] CCNA earned or scheduled, with a plan for the v1.1/v2.0 cutover
- [ ] Lab diagram and configs ready to show
- [ ] Seven STAR stories practiced, each under 2 minutes
- [ ] Answers ready for all 14 technical and 5 scenario questions
- [ ] Salary answer and benefit questions prepared
