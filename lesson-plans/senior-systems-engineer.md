# Senior Systems Engineer: Career Lesson Plan

**Job posting:** [senior-systems-engineer.md](../jobs/senior-systems-engineer.md)
_Dec 3, 2026 · @Cyber-blues_

## How to use this plan

This is a 12-week course that takes a mid-level admin from "I read the posting" to "I got the interview and can talk like the senior engineer they need." Think of me as your recruiter and coach: I'll tell you what the hiring manager is really screening for, then give you lessons, labs and scripts to prove it.

**Who it's for:** systems administrators, help desk leads moving up, and engineers from adjacent roles (network, cloud, security) targeting a public-sector Senior Systems Engineer job like this City posting.

**By the end you will be able to:**

1. Explain every line of the posting in plain words and give a real example of doing it.
2. Score yourself honestly against the minimum and preferred qualifications.
3. Show a working home lab that covers Windows Server, Linux, VMware, storage, PKI, Entra ID and backup.
4. Answer the four screening questions so you pass the automated filter.
5. Submit a resume that mirrors the posting's language with numbers.
6. Handle technical, scenario and behavioral interview rounds with prepared stories.

**Recruiter truth #1:** Government postings are screened in two passes. HR checks the minimum qualifications and screening answers first, often by score. The hiring manager only sees you if you pass that gate. Modules 5 and 6 exist to get you through it.

## Module 1: Decode the posting

The job is to keep the City's servers, storage, identity and Microsoft 365 running, secure and documented, and to lead the projects that modernize them. "Senior" means you own outcomes and teach others, not just close tickets.

**Lesson objective:** translate each duty into what you would actually do on a Tuesday.

| Posting area | What it really means day to day | Evidence a hiring manager wants |
| --- | --- | --- |
| Strategy & Planning | Forecast CPU, RAM and storage growth; write SOPs, diagrams, inventories and DR plans; mentor juniors | A capacity report you wrote; an SOP or runbook; someone you trained |
| Acquisition & Deployment | Spec and stand up hosts, arrays, backup and UPS; run OS and app migrations; retire 2012/2016-era servers; deal with vendors and quotes | A migration you led start to finish, with dates and number of servers |
| Operational Management: servers | Build and harden Windows Server and RHEL/Ubuntu; run vSphere/VCF clusters and NetApp ONTAP | Cluster size you managed (hosts, VMs, TB) |
| Operational Management: identity | AD, Entra ID, Group Policy, DNS, DHCP; an internal CA (AD CS) plus ACME auto-renewal for certificates | A cert outage you prevented or fixed; hybrid identity you set up |
| Operational Management: M365 | Exchange Online, SharePoint, Teams administration | Mailbox migration, retention or license work |
| Monitoring & automation | Dashboards, alerts, PowerShell scripts, performance reports | A script that saved hours, with the number |
| Security & patching | Monthly patch cycles, vulnerability fixes, access reviews, audit support with the security team | Patch compliance % you raised; an audit finding you closed |
| Backup & DR | Run backups, test restores, take part in DR exercises | Your restore-test schedule; RTO/RPO you met |
| On-call | 24x7 rotation | A calm story about a 2 a.m. outage |

**Words to notice:** "ACME-based automation," "VMware Cloud Foundation," "legacy and unsupported servers," and "ITIL" are specific. They tell you the team's current projects: certificate lifetimes are shrinking, VMware licensing has moved to VCF bundles, and old servers need to go. Bring these up in your interview.

**Activity (30 min):** Print the posting. Highlight every verb (configure, migrate, document, negotiate). Next to each, write one sentence from your own work. Blank lines are your study list for Module 2.

**Tip:** The posting links to a full Class Specification. Read it before applying. It often lists the knowledge, skills and abilities the interview panel scores against.

## Module 2: Self-assessment and gap analysis

You don't need a perfect score to apply; you need no zeros on the core rows and a plan for the rest. Rate yourself honestly, then let the gaps drive your lab work in Module 3.

**Scale:** 0 = never touched it · 1 = followed a guide in a lab · 2 = did it at work with help · 3 = did it at work alone · 4 = designed it or taught it

| Skill area | Core or preferred | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- |
| Windows Server build, harden, patch | Core |  |  |  |
| Linux (RHEL or Ubuntu) admin | Core |  |  |  |
| Server migrations and decommissioning | Core |  |  |  |
| VMware vSphere | Core |  |  |  |
| VMware Cloud Foundation (VCF) | Core |  |  |  |
| Hyper-V | Preferred |  |  |  |
| NetApp ONTAP or enterprise storage | Core |  |  |  |
| Active Directory, Group Policy | Core |  |  |  |
| DNS and DHCP | Core |  |  |  |
| Microsoft Entra ID (hybrid identity) | Core |  |  |  |
| PKI: AD CS and ACME certificate automation | Core |  |  |  |
| Microsoft 365: Exchange Online, SharePoint, Teams | Core |  |  |  |
| Azure basics | Preferred |  |  |  |
| PowerShell scripting | Core |  |  |  |
| Backup, restore testing, DR planning | Core |  |  |  |
| Capacity planning and monitoring | Core |  |  |  |
| Patch and vulnerability management | Core |  |  |  |
| ITIL change, incident, problem | Core |  |  |  |
| Networking: TCP/IP, VLANs, firewalls | Core |  |  |  |
| Containers and Kubernetes | Preferred |  |  |  |
| Documentation and mentoring | Core |  |  |  |
| Vendor negotiation | Core |  |  |  |

**How to read your results:**

- **Any core row at 0 or 1:** top priority in your lab plan. Get it to 2 before you interview.
- **Core rows at 2:** prepare one story per row and be honest that you did it with support.
- **Rows at 3–4:** these become resume bullets and STAR stories (Module 7).
- **Preferred rows:** nice to have. One lab each is enough to talk about them.

**Recruiter truth #2:** Interview panels forgive gaps you name and are working on. They don't forgive gaps you hide and get caught on.

## Module 3: Home lab build

A small home lab that mirrors the City's stack is the fastest way to turn 0s and 1s into 2s and to have screenshots and stories to show. Plan on 8 weeks at 6–8 hours a week.

**Hardware:** one mini PC or used server with 64 GB RAM (128 GB is better for VCF), 1 TB SSD, and a second NIC if you can. A single laptop with 32 GB RAM can run the Windows and Linux labs in a desktop hypervisor.

**Software (free or trial):** Windows Server evaluation (180 days), RHEL with a free Red Hat Developer subscription or Ubuntu Server, VMware ESXi and vCenter (check Broadcom's current free and VMUG lab-license terms before you buy anything), Hyper-V, the NetApp ONTAP Simulator (needs a NetApp support account), an Azure free account, and a Microsoft 365 business trial tenant.

| Lab week | Build | Skills it proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Hypervisor host, 2 VLANs, pfSense or OPNsense firewall | Networking basics, virtualization | Network diagram |
| 2 | 2 domain controllers, DNS, DHCP, 5 GPOs, OU design | AD, Group Policy, DNS, DHCP | GPO report export, OU diagram |
| 3 | Two-tier PKI: offline root CA + enterprise issuing CA (AD CS); auto-enroll a web server cert; ACME renewal on a Linux box with certbot or win-acme | PKI, certificate lifecycle, ACME | Runbook: "Renew and replace a certificate" |
| 4 | RHEL or Ubuntu servers joined to AD (SSSD/realmd), patched with dnf/apt, hardened with a CIS benchmark | Linux admin, patching, hardening | Before/after compliance score |
| 5 | vCenter + 2 nested ESXi hosts, a cluster with HA and DRS, ONTAP Simulator serving NFS/iSCSI datastores, snapshots | vSphere, storage | Screenshot of cluster, datastore and a vMotion |
| 6 | Entra Connect (or Cloud Sync) to your M365 trial; migrate a mailbox; set a retention policy; a Teams/SharePoint site | Hybrid identity, M365 | Admin-center screenshots, migration steps |
| 7 | Backup with Veeam Community Edition; restore a VM and a single file; write RTO/RPO results | Backup, restore testing, DR | Restore-test log |
| 8 | PowerShell: health report (disk, services, cert expiry) emailed daily; a script to find stale AD accounts | Automation, monitoring | Scripts in a public GitHub repo |
| Stretch | Migrate a Windows Server 2016 VM to 2025; decommission the old one with a change record. Run a tiny Kubernetes cluster (k3s) | Migrations, legacy retirement, containers | Change record + decommission checklist |

**Rules for the lab:**

1. Document everything as if a coworker will take over tomorrow. That's a listed duty, and your docs become interview proof.
2. Break things on purpose: expire a cert, kill a DC, fill a datastore. Then fix them and write the incident notes.
3. Push scripts and sanitized runbooks to GitHub and link it on your resume.

**Recruiter truth #3:** "I built a two-tier PKI and automated renewals with ACME in my lab, here's the runbook" beats "I'm familiar with PKI" every time.

## Module 4: Certifications strategy

Certifications are listed as preferred, not required, so earn one that closes your biggest gap and list the rest as "in progress" with a target date. One cert plus a strong lab beats three certs with no stories.

| Certification | Covers in this posting | Best for you if | Notes |
| --- | --- | --- | --- |
| [VCP-VCF Administrator](https://www.broadcom.com/support/education/vmware/certification/vcf-specialist) | vSphere, VCF, vSAN, NSX basics | Virtualization is your strongest area or the City's biggest platform | Exam 2V0-17.25, 60 questions, 135 minutes, based on VCF 9.0 |
| Microsoft Azure Administrator Associate | Entra ID, Azure compute, storage, networking | You come from on-prem Windows and need cloud proof | Check Microsoft Learn for the current exam code and free renewal |
| Microsoft 365 Administrator Expert | Exchange Online, SharePoint, Teams, identity, security | You already run M365 day to day | Has a prerequisite associate or older cert; check Microsoft Learn |
| [NetApp NCDA (ONTAP)](https://www.netapp.com/support-and-training/netapp-learning-services/certifications/ontap-data-administration/) | ONTAP storage, SAN/NAS, data protection | Storage is your gap | NetApp recommends 6–12 months of hands-on ONTAP; use the simulator |
| Red Hat RHCSA (not listed, but valued) | RHEL admin | Linux is your gap | Hands-on exam; strong proof for the Linux requirement |

**Pick your path:**

1. Mostly Windows and on-prem? Start with Azure Administrator. It covers Entra ID, which appears twice in the posting.
2. Already strong in VMware? Take VCP-VCF Admin. The posting names VCF explicitly, and fewer applicants will have it.
3. Already strong in both? Add NCDA or RHCSA to close the storage or Linux gap.

**How to list certs on the application:** Name, issuer, date earned, credential ID or verify link. For one in progress: "VCP-VCF Administrator, exam scheduled March 2027." Never list a cert you haven't earned without the word "in progress."

**Budget tip:** VMware exams run about $250 per attempt. Ask about tuition or training reimbursement during the interview; many cities have it.

## Module 5: Answering the four screening questions

These questions are a scored gate: answer them accurately, make sure your resume backs up every answer, and you move to the hiring manager. A mismatch between an answer and your resume is the most common reason a qualified person gets screened out.

**Question 1: Highest completed education**

- Choose the level you have **completed**, not the one in progress.
- The minimum is a bachelor's in IT or Computer Science, but the posting accepts experience year for year. If you have an associate's or no degree, still apply. Make up the difference with extra years of experience and spell out the math in your resume summary or cover letter: "Associate's degree + 7 years of server infrastructure experience (equivalent to a bachelor's + 5 years)."
- Have your transcript or diploma ready; government employers verify.

**Question 2: Years of progressive server infrastructure experience**

- The minimum is 5 years. Count only time where you configured, installed and managed servers (Windows, Linux, storage) and did migrations, upgrades or decommissions.
- "Progressive" means your responsibility grew. Your resume should show it: help desk → desktop/server support → sysadmin → senior.
- Count months honestly, part-time as a fraction. Help desk years usually don't count unless you did server work, so list the server tasks you did in that role.
- If you're at 4 years, you may still apply if your education is above the minimum; say so in the cover letter. Don't round up.

**Question 3: Arizona driver's license**

- "Yes" if you have one or can get one by your start date. Out-of-state drivers can usually transfer a license; check the Arizona MVD rules for new residents before you answer.
- It's required because the job involves driving between City sites, especially on call.

**Question 4: Technical certifications**

- List each cert with its exact name, issuer, date and credential ID, then upload the certificate or a PDF of the verification page.
- Put the posting's named certs first if you have them (Azure Administrator, M365 Administrator Expert, VCP, NCDA). Then add related ones (RHCSA, CompTIA Server+, Security+, ITIL 4 Foundation).
- No certs? Write "None currently. Preparing for VCP-VCF Administrator, exam scheduled \[month year\]." A planned date shows intent.

**Checklist before you submit:**

- [ ] Every screening answer is backed up by a dated line on my resume
- [ ] Experience years add up from my job dates
- [ ] Certificates are uploaded as clear PDFs
- [ ] Degree equivalency is explained if needed

## Module 6: Resume and application package

Write your resume so a non-technical HR screener can check off every minimum qualification in 30 seconds and a technical manager sees numbers that prove you're senior. Use the posting's exact terms; screeners and applicant tracking systems match words.

**Structure (2 pages is fine for senior roles):**

1. **Summary (3 lines):** years of experience, core platforms, one big result. Example: "Systems engineer with 7 years managing Windows, RHEL and VMware vSphere infrastructure for 1,200 users. Led migration of 60 legacy servers to Windows Server 2022 and automated certificate renewal with ACME. VCP-VCF Administrator."
2. **Technical skills grid:** grouped the way the posting groups them: Servers & OS · Virtualization · Storage · Identity & PKI · Microsoft 365 & Azure · Backup & DR · Automation · Networking · Process (ITIL).
3. **Experience:** month/year dates for every job (screeners use these to verify Question 2). 4–6 bullets each.
4. **Certifications:** name, issuer, date, ID.
5. **Education.**
6. **Projects / Home lab:** one or two lines with a GitHub link, especially if you're short on a core skill at work.

**Bullet formula:** Action verb + what + scale + result.

| Weak bullet | Strong bullet |
| --- | --- |
| Responsible for servers | Administered 140 Windows and RHEL VMs across a 6-host vSphere cluster with 99.9% uptime |
| Did patching | Ran monthly patch cycles for 200 servers; raised compliance from 78% to 97% in 6 months |
| Worked on certificates | Built a two-tier AD CS PKI and automated renewal of 85 certificates with ACME, eliminating expiry outages |
| Helped with backups | Ran quarterly restore tests for 30 critical systems; met a 4-hour RTO in the annual DR exercise |
| Wrote scripts | Wrote PowerShell reports that cut weekly health-check time from 5 hours to 15 minutes |
| Did migrations | Led decommission of 22 Windows Server 2012 R2 hosts with change records and zero unplanned downtime |

**Cover letter (one page, three paragraphs):**

1. Why this City and this role. Mention a real local reason, like serving residents or a specific City service.
2. Two proof stories matched to their biggest needs (for example a VCF or VMware project and a PKI or M365 project).
3. How you meet the minimums, including any degree-equivalency math, and your on-call readiness.

**Before you click submit:**

- [ ] Resume uses the posting's words: Entra ID, PKI, ACME, VMware Cloud Foundation, NetApp ONTAP, ITIL
- [ ] Every bullet has a number
- [ ] Dates are month/year
- [ ] Saved as PDF unless the portal asks for Word
- [ ] LinkedIn headline and skills match the resume

## Module 7: Interview prep

City interviews are usually a structured panel: every candidate gets the same questions, and each answer is scored against a rubric. So prepare complete, organized answers. Rambling loses points even when you know the material.

**Expect three kinds of question:**

| Type | What they're scoring | How to answer |
| --- | --- | --- |
| Technical | Depth and accuracy | Define it, say how you've done it, name a pitfall |
| Scenario ("What would you do if…") | Troubleshooting order, calm, communication | Assess impact → contain → diagnose → fix → communicate → document and prevent |
| Behavioral ("Tell me about a time…") | Leadership, teamwork, ownership | STAR: Situation, Task, Action, Result (with a number) |

**Technical practice questions:**

1. Walk us through how a Windows client finds a domain controller and logs on.
2. How would you design a two-tier PKI? Why keep the root CA offline?
3. What is ACME, and how would you automate certificate renewal for internal and public services?
4. Explain vSphere HA versus DRS versus vMotion.
5. What does VCF add on top of vSphere, and what's different about lifecycle management?
6. How do you size a new VM host cluster? What headroom do you plan for N+1?
7. NFS versus iSCSI datastores on NetApp: when would you pick each?
8. How does Entra Connect or Cloud Sync work, and what happens if sync stops?
9. Your monthly patch process from release to verification, including rollback.
10. How do you prove backups work? What are RTO and RPO for your most critical system?
11. Show us a PowerShell approach to find computers that haven't logged on in 90 days.
12. A server can't reach a database on another VLAN. What do you check, in order?

**Scenario practice:**

1. At 2 a.m. on call, users report the City website shows a certificate error.
2. A datastore is at 95% and VMs are pausing.
3. A department head wants a new server by Friday with no change request.
4. The security team finds a critical vulnerability on 40 servers that can't be rebooted during business hours.
5. You find a Windows Server 2012 box running an unknown app nobody owns.

**Behavioral stories to prepare (one STAR each, 2 minutes max):**

- A migration or decommission you led start to finish
- An outage you resolved and the fix you put in to stop it happening again
- A time you mentored or trained someone
- A time you explained a technical risk to a non-technical leader
- A disagreement with another team (network, security, vendor) and how you resolved it
- A time you documented something so well someone else could take it over
- A mistake you made and what you changed afterward

**Questions to ask them:**

- What are the top two infrastructure projects for the next 12 months?
- Where is the City in its VMware/VCF and cloud strategy?
- How many servers and users does the team support, and how big is the team?
- What does on-call look like: rotation length, typical call volume?
- How does the team handle documentation and change management today?

**Day-of checklist:**

- [ ] Printed resume copies, one per panelist
- [ ] One-page "brag sheet" with your 7 STAR stories as keywords
- [ ] Lab diagram or runbook sample, if they allow handouts
- [ ] Thank-you email to the panel within 24 hours

## 12-week schedule

Apply by week 4 at the latest. Postings close, and you can keep building the lab while HR screens. Weeks 5–12 turn the lab into interview-ready proof.

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2: decode posting, self-assess | Highlighted posting, completed gap table |
| 2 | Module 6 draft + lab weeks 1–2 | Resume v1, AD lab running |
| 3 | Module 5 + lab week 3 (PKI) | Screening answers drafted and checked against resume |
| 4 | **Apply** + lab week 4 (Linux) | Application submitted, certs uploaded |
| 5 | Lab week 5 (vSphere + ONTAP); pick cert path (Module 4) | Cluster screenshots, exam booked |
| 6 | Lab week 6 (Entra + M365) | Migration runbook |
| 7 | Lab week 7 (backup/DR) | Restore-test log |
| 8 | Lab week 8 (PowerShell); write 7 STAR stories | GitHub repo, brag sheet |
| 9 | Technical question drills, out loud | Recorded practice answers |
| 10 | Scenario drills; mock panel with a peer | Feedback notes |
| 11 | Cert exam; stretch lab (migration, k3s) | Cert earned or retake date set |
| 12 | Final polish; update application if allowed | Interview-ready |

**Final readiness check:**

- [ ] No core skill below 2 on my gap table
- [ ] Every screening answer matches my resume
- [ ] At least one cert earned or scheduled
- [ ] Lab runbooks and scripts on GitHub
- [ ] Seven STAR stories practiced aloud, each under 2 minutes
- [ ] Answers ready for all 12 technical and 5 scenario questions
- [ ] Five questions ready to ask the panel
