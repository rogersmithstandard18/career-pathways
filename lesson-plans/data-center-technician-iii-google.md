# Data Center Technician III (Google): Career Lesson Plan

**Job posting:** [data-center-technician-iii-google.md](../jobs/data-center-technician-iii-google.md)

*Prepared December 8, 2026 · Hardware Operations · AI and Infrastructure organization*

---

## How to use this plan

This is a 12-week course for a hands-on IT professional targeting Google's **Data Center Technician III** (Operations Technician) role. Good backgrounds include help desk, desktop or field support, systems administration, network deployment, NOC (network operations center) or data center work, and military electronics or IT. The job is physical, technical and shift-based. You'll install, repair and maintain servers, racks and network gear that run Google's services and AI infrastructure.

| The role at a glance | |
| --- | --- |
| Employer | Google, Hardware Operations (AI and Infrastructure) |
| Title | Data Center Technician III (Operations Technician) |
| Base pay (US) | **$105,000 – $145,000** + **15% bonus target** + equity + benefits |
| Location | Not stated in the text provided. **Check the posting for the specific campus.** The job is fully on site |
| Minimum | Component-level repair and troubleshooting on technical equipment; diagnosing OS, computer and server hardware; networking protocols; **lift/move 50 lb** and sustained physical work (bending, kneeling, climbing, pushing/pulling); **non-standard hours** (weekends, nights, holidays, shift schedules) |
| Preferred | Bachelor's or equivalent practical experience; **4 years** maintaining and monitoring server systems; component-level repair on IT equipment (sysadmin, network deployment, help desk, etc.); data center or NOC experience; **Linux**; project management, leadership and teamwork |

**By the end you will be able to:**

1. Explain what a Google data center technician does on a normal shift.
2. Diagnose and repair server hardware at the component level, with a home lab to prove it.
3. Work confidently in Linux at the command line.
4. Explain and troubleshoot core networking and cabling.
5. Describe secure media handling and data destruction.
6. Prepare for Google's technical and behavioral interviews and evaluate an offer.

> **Recruiter truth #1:** This is one of the most accessible jobs in this series. The minimums are skills, not degrees or years. But the physical and shift requirements are non-negotiable. Be honest with yourself about both before you apply.

---

## Module 1: Decode the posting

The job is keeping Google's physical computing infrastructure healthy: deploying new racks and servers, finding and fixing failing hardware, handling and destroying data-bearing media securely, retiring old equipment, and doing preventive maintenance. As a Level III technician, you're expected to solve moderately complex problems **independently** and sometimes lead small project teams.

**Lesson objective:** translate each responsibility into daily tasks and evidence.

| Posting responsibility | What it really means | Evidence the panel wants |
| --- | --- | --- |
| Deploy and operate new data center infrastructure | Move and install racks, rack and stack servers, run and label cabling, power on and validate | Number of servers/racks you've deployed |
| Troubleshoot somewhat complex equipment issues following procedures | Work repair tickets: read diagnostics and logs, isolate the failed part, replace it, verify the fix | A tough hardware problem you solved |
| Maintain data security; track media; flag non-standard data security issues | Chain of custody for drives; make sure media is properly wiped or destroyed; report anything that wasn't | Secure media handling or asset tracking experience |
| Disassemble end-of-life equipment | Decommission servers, harvest parts, follow disposal and security procedures | Decommissioning work you've done |
| Repair and preventive maintenance, independently | Replace components (drives, memory, power supplies, motherboards, NICs, optics, cables); routine checks | Independent repair examples |
| Configure networks, routers, switches, protocols | Cabling, optics, link troubleshooting, basic switch configuration | Network work you've done |
| Participate in or lead small project teams; contingency plans | Coordinate a few techs on a large installation; plan for parts shortages or failures | A project you led |

**Terms to know:**

| Term | Plain meaning |
| --- | --- |
| Component-level repair | Finding and replacing the specific failed part (a DIMM, drive, PSU, fan, NIC, optic), not the whole server |
| Rack and stack | Physically installing servers in racks, cabling and labeling them |
| Structured cabling | Organized copper and fiber cabling; patch panels; cable management |
| Optics / transceivers | Modules that convert electrical signals to light for fiber links |
| RMA | Return merchandise authorization: sending failed parts back to a vendor |
| Burn-in | Running new hardware under load to catch early failures |
| Media sanitization | Securely erasing or destroying storage so data can't be recovered |
| ESD | Electrostatic discharge: static electricity that can damage components; you use wrist straps and mats |
| TPU | Google's custom AI accelerator chips, installed in specialized systems |

**Activity (30 minutes):** For each responsibility, write one example with numbers. Mark gaps for Module 3.

---

## Module 2: Self-assessment and gap analysis

**Scale:** 0 = never · 1 = studied or lab only · 2 = did it with help · 3 = did it independently · 4 = led it or trained others

| Skill area | Weight | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- |
| Server hardware: CPUs, memory, drives, PSUs, fans, motherboards | Critical | | | |
| Component-level diagnosis and repair | Critical | | | |
| Hardware diagnostics (BIOS/UEFI, BMC/IPMI, POST codes, vendor tools) | Critical | | | |
| OS troubleshooting (Linux especially) | Critical | | | |
| Linux command line (files, processes, logs, disks, networking commands) | High | | | |
| Networking protocols (TCP/IP, DNS, DHCP, VLANs, routing basics) | Critical | | | |
| Copper and fiber cabling; optics; link troubleshooting | High | | | |
| Switch and router basic configuration | Medium–High | | | |
| Rack and stack; cable management; labeling | High | | | |
| Secure media handling and data destruction | High | | | |
| Ticketing and following written procedures | High | | | |
| Electrical and physical safety (ESD, lifting, ladders) | High | | | |
| Leading small teams / contingency planning | Medium | | | |
| Physical capacity: 50 lb, sustained work | Required | Yes / No | | |
| Shift availability: nights, weekends, holidays | Required | Yes / No | | |

**Common candidate profiles:**

- **Help desk / desktop support:** strong troubleshooting and customer skills; build server hardware and Linux depth.
- **Sysadmin:** strong OS and Linux; build hands-on hardware repair and cabling evidence.
- **Network technician:** strong cabling and networking; build server hardware and Linux.
- **Military electronics / IT:** often excellent fit (component repair, procedures, shifts); translate military terms into civilian ones.

> **Recruiter truth #2:** The preferred "4 years maintaining and monitoring server systems" is a preference, not a requirement. If you have 2 years plus a strong home lab and clear repair stories, you can be competitive. But be honest about your level in interviews.

---

## Module 3: Server hardware and Linux home lab

You can't practice in a Google data center, but used enterprise servers are inexpensive and teach almost everything this job uses. Plan on 8 weeks at 5–7 hours a week.

**Setup (budget-friendly):** one or two used rack servers (e.g., older Dell PowerEdge or HPE ProLiant models) from a reseller or local surplus sale; spare drives, memory and a power supply; a managed switch; a few copper and fiber patch cables with SFP optics; an ESD wrist strap and mat; a basic tool kit; a label maker. Watch power use, noise and heat at home.

| Lab week | Build / practice | Skills it proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Unbox, inspect and rack (or bench-mount) a server; document every component; set up the BMC (iDRAC/iLO) | Hardware identification, out-of-band management | Component inventory with photos |
| 2 | **Diagnostics:** run vendor diagnostics; read POST codes, BMC event logs and LEDs; deliberately reseat or pull a DIMM and a fan to see the errors | Diagnosis | "Symptom → cause → fix" log |
| 3 | **Component replacement:** swap memory, drives, PSU and a NIC with correct ESD practice; update firmware; verify | Component-level repair | Repair procedure write-ups |
| 4 | **Storage:** configure RAID; simulate a drive failure and rebuild; read SMART data to predict failures | Storage troubleshooting | Rebuild log |
| 5 | **Linux:** install a server distro; practice `dmesg`, `journalctl`, `lsblk`, `smartctl`, `lspci`, `ip`, `ethtool`, `ping`, `traceroute`; write a short shell script that collects hardware health | Linux OS troubleshooting | Script + command cheat sheet |
| 6 | **Networking:** configure VLANs on the switch; connect with copper and fiber; troubleshoot a bad cable, a wrong VLAN and a dirty or mismatched optic | Networking, cabling | Troubleshooting notes |
| 7 | **Secure media handling:** run a verified drive wipe; write a chain-of-custody form for drives (serial, location, who handled it, wipe/destroy status, verification); read NIST SP 800-88 (media sanitization) in its current revision | Data security | Chain-of-custody form + summary |
| 8 | **Decommission and document:** fully decommission a server: wipe, remove parts, inventory, label for disposal or RMA; write a step-by-step procedure someone else could follow | End-of-life work, documentation | Decommission SOP |
| Stretch | Build a mini "row": rack 2 servers + switch with clean cable management and labeling; time yourself; write a contingency plan for a missing part on install day | Deployment speed, planning | Before/after photos |

**Safety rules:** unplug before opening equipment, use ESD protection, lift with good technique (or get help), and never work on live electrical systems beyond your training.

> **Recruiter truth #3:** A clear "symptom → diagnosis → fix → verification" log from your lab, with photos, gives you concrete answers for technical interviews. Interviewers want to hear your method, not just the fix.

---

## Module 4: Certifications

Google doesn't require certifications for this role, but they help candidates without a degree or data center experience show verified knowledge.

| Certification | Proves | Priority |
| --- | --- | --- |
| CompTIA A+ | Hardware and OS troubleshooting fundamentals | High if you're early in your career |
| CompTIA Server+ | Server hardware, storage, troubleshooting | **High; closest match to this role** |
| CompTIA Network+ | Networking protocols and troubleshooting | High |
| CompTIA Linux+ or Linux Foundation LFCS | Linux administration | High if Linux is your gap |
| Fiber or structured cabling training (e.g., BICSI or vendor courses) | Cabling and fiber handling | Medium |
| OSHA safety training | Workplace safety | Nice to have |

**Tip:** check the current exam versions on CompTIA's site before you buy study materials, since exams are updated every few years.

---

## Module 5: Applying to Google

**Before applying:**

- **Confirm the campus location** and that you can work there on site.
- **Be honest about the requirements:** 50 lb lifting, sustained physical work, nights, weekends and holidays. These come up in interviews and on the job.
- **Referrals help.** If you know a Googler, ask whether they're comfortable referring you.
- **Apply to similar levels too.** Google often has multiple technician levels and campuses open. If you're newer, a lower level may be a better fit.

**Resume: use the "Accomplished X, measured by Y, by doing Z" style:**

| Weak bullet | Strong bullet |
| --- | --- |
| Fixed servers | Diagnosed and repaired 30+ server hardware failures a month (DIMMs, drives, PSUs, NICs) with a 97% first-time fix rate |
| Installed equipment | Racked, cabled and validated 120 servers and 8 switches for a data center expansion, finishing 3 days early |
| Worked with Linux | Used Linux tools (dmesg, smartctl, journalctl) to find failing drives before they failed; cut unplanned outages 40% |
| Handled drives | Maintained chain of custody for 2,000+ drives; ran verified wipes and destruction with zero audit findings |
| Did cabling | Installed and certified 400 copper and fiber runs; reduced link errors through proper cleaning and labeling |
| Led a project | Led a 4-person team on a 200-server refresh; wrote the contingency plan for parts delays; delivered on schedule |
| Did help desk | Resolved 50+ hardware and OS tickets a week as Tier 2 support for 1,500 users |

---

## Module 6: Interview prep

Expect a recruiter screen, then technical interviews (hardware, Linux, networking, troubleshooting) and a behavioral interview. Your recruiter usually shares prep material. Formats change, so confirm with them.

**Technical practice questions:**

1. A server won't power on. Walk us through your troubleshooting, step by step.
2. A server boots but reports memory errors. How do you find the bad DIMM?
3. How do you tell whether a drive is failing before it fails?
4. What's the difference between RAID 1, 5, 6 and 10? What happens when a drive fails in each?
5. Explain what a BMC (like IPMI, iDRAC or iLO) is and why it's useful.
6. A server has no network connectivity. Walk through it from the cable up.
7. Explain the OSI model and where common problems happen.
8. What's the difference between single-mode and multimode fiber? How do you troubleshoot a fiber link?
9. What do these Linux commands tell you: `dmesg`, `lsblk`, `smartctl`, `ip addr`, `journalctl`?
10. What's a VLAN, and how would you confirm a port is on the right one?
11. How do you make sure a drive is properly sanitized before it leaves the data center?
12. How do you prevent ESD damage?

**Scenarios:**

1. Halfway through an overnight rack installation, you realize a shipment of power cables is the wrong type.
2. You find a drive that's marked "wiped" but doesn't appear in the wipe log.
3. Several servers in one rack fail at once. What do you check?
4. A procedure tells you to do something that seems unsafe.
5. Your team is behind on a deployment and a teammate is skipping labeling to save time.

**Behavioral stories (STAR, 2 minutes each):**

- A hard hardware problem you solved alone
- Following procedures carefully under pressure
- A time you spotted a security or safety issue
- Leading or helping a small team on an installation
- A mistake you made and fixed
- Working a difficult shift or schedule
- Learning a new system quickly

**Questions to ask:**

- What does a typical shift look like, and what's the shift schedule?
- What's the split between deployment, repair and decommissioning work?
- How do technicians grow from Level III to the next level?
- What training do new technicians get, especially on AI hardware?
- How are safety and security procedures taught and audited?

---

## Module 7: Offer stage

1. **Compensation:** base $105,000 – $145,000 (US), plus a **15% bonus target**, equity and benefits. Compare total compensation, including equity vesting. Ask about **shift differentials** for nights and weekends.
2. **Schedule:** get the specific shift pattern in writing (e.g., 4×10s, rotating, nights).
3. **Location and commute:** data center campuses are often outside cities. Factor in commute time for overnight shifts.
4. **Growth:** ask about the path to senior technician, lead, or roles like site reliability, network deployment or program management.
5. **Background checks:** expect standard background checks for a role handling secure data and facilities.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; confirm location, physical and shift fit; buy lab hardware | Gap table; decision to apply |
| 2 | Lab week 1 (inventory, BMC); start Server+ or A+ study | Component inventory |
| 3 | Lab week 2 (diagnostics); resume rewrite | Symptom log; resume v1 |
| 4 | Lab week 3 (component replacement); **apply** (with referral if possible) | Application submitted |
| 5 | Lab week 4 (RAID, SMART) | Rebuild log |
| 6 | Lab week 5 (Linux) | Script + cheat sheet |
| 7 | Lab week 6 (networking, fiber) | Troubleshooting notes |
| 8 | Lab weeks 7–8 (media sanitization, decommissioning) | Chain-of-custody form; SOP |
| 9 | Technical questions out loud | Recorded answers |
| 10 | Scenarios; 7 STAR stories | Story sheet |
| 11 | Mock interview; certification exam | Feedback; cert |
| 12 | Stretch lab; offer research | Interview-ready |

**Final readiness check:**

- [ ] Physically able and willing to work the required shifts
- [ ] Location confirmed
- [ ] Lab log with photos: diagnosis, repair, RAID, Linux, networking, sanitization, decommissioning
- [ ] Can walk through "server won't power on" and "no network" from memory
- [ ] At least one certification earned or scheduled (Server+, Network+ or A+)
- [ ] Seven STAR stories practiced
- [ ] Shift differential and schedule questions ready

---

## Sources

- Google job posting: Data Center Technician III (provided)
