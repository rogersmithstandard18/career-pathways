# Identity and Access Management (IAM) Engineer I (Early Warning): Career Lesson Plan

**Job posting:** [iam-engineer-i-early-warning.md](../jobs/iam-engineer-i-early-warning.md)
*Prepared December 7, 2026 · Phoenix, AZ or Chicago, IL · Hybrid*

---

## How to use this plan

This is a 12-week course that prepares an early-career IT or security professional to win an entry-level IAM engineering job at Early Warning Services, the payments company behind Zelle and Paze. This is the first private-sector, entry-level posting in this series, so the plan changes in three ways:

- **There's no long screening questionnaire.** The gates are a recruiter screen, a technical interview and a hiring-manager conversation.
- **The bar is "knowledge and basic understanding,"** not years of ownership. A strong home lab can carry a lot of weight.
- **The industry is payments**, so PCI DSS and the "identity is the new perimeter" mindset matter more than in a city job.

| The role at a glance | |
| --- | --- |
| Employer | Early Warning Services, LLC (Zelle®, Paze®) |
| Title | Identity and Access Management Engineer 1 |
| Location | Phoenix, AZ or Chicago, IL; hybrid |
| Base pay | $81,000 – $95,000 a year, plus a discretionary incentive plan |
| Benefits highlights | 401(k) with 100% match on the first 6%; flexible time off; 11 holidays; 12 weeks of paid parental leave |
| Minimum | Bachelor's in CS, computer engineering, information systems or related, **or equivalent professional experience** |
| Preferred | Cybersecurity / information security experience; **Security+** |
| Work authorization | Must be authorized to work in the U.S. for any employer at hire. **No visa sponsorship** |
| Other | Background and drug screen; 24x7 on-call rotation; escalation point for the Service Desk |

**By the end you will be able to:**

1. Explain the core IAM disciplines: directories, SSO, MFA, identity governance (IGA) and privileged access management (PAM).
2. Build a home lab with a directory, an identity provider, SSO apps, MFA, access reviews and a secrets vault.
3. Write PowerShell that creates, changes and disables accounts and reports on them.
4. Read and edit SAML (XML) and config files without breaking them.
5. Explain how IAM supports PCI DSS at a payments company.
6. Pass the recruiter screen, technical interview and behavioral rounds.

> **Recruiter truth #1:** For an "Engineer 1" role, hiring managers aren't looking for experts. They're looking for someone who understands the concepts, can script, documents well, is calm on call, and is clearly going to keep learning. Show all five.

---

## Module 1: Decode the posting

This is an operations-heavy IAM role. You'll work tickets (incidents and access requests), keep identity systems healthy, administer human and non-human accounts, automate with PowerShell, document, produce audit evidence, and take on-call shifts. Design work comes later in the career path.

**Lesson objective:** translate each duty into real tasks and the evidence you can show.

| Posting duty | What it really means day to day | Evidence a hiring manager wants |
| --- | --- | --- |
| DevOps support: incident and request management | Work a queue: login failures, MFA resets, SSO errors, access requests; meet SLAs | Ticket volume you've handled; a tricky login issue you solved |
| Administer human and non-human identities with tools and PowerShell | Create, change and disable user accounts; manage service accounts, app registrations, API keys and certificates | A script you wrote to automate account work |
| Documentation | Work instructions, runbooks, knowledge-base articles | A runbook you wrote that others used |
| Process improvement and automation | Find manual steps and script them | Hours saved by an automation |
| Monitor system health | Watch IdP, directory, sync and PAM health; respond to alerts | Monitoring you've set up or responded to |
| Vulnerability management, installs, config, DR exercises | Patch IAM servers and agents, upgrade connectors, take part in failover tests | A patch or upgrade you completed |
| Reporting, analytics and audit evidence | Pull reports on who has access to what, MFA coverage, dormant accounts, privileged users | An access report or audit request you fulfilled |
| Track work in ticketing / agile tools | ServiceNow or Jira, sprints, stand-ups | Agile or ticketing experience |
| Vendors, partners and internal customers | Open vendor tickets; help app owners onboard to SSO | An app you helped integrate |
| 24x7 on-call; escalation for the Service Desk | You're the next tier when the help desk can't fix a login or access problem | Experience on call or as an escalation point |

**The five IAM disciplines, in plain language:**

| Discipline | What it is | Common products (examples) |
| --- | --- | --- |
| User directories | The source of truth for accounts and groups | Active Directory, Microsoft Entra ID, LDAP directories |
| Single sign-on (SSO) | One login, many apps, using SAML 2.0 or OpenID Connect (OIDC) | Entra ID, Okta, Ping Identity |
| Multi-factor authentication (MFA) | A second proof beyond the password; the strongest are phishing-resistant (FIDO2 security keys, passkeys) | Entra MFA, Okta Verify, Duo, YubiKeys |
| Identity governance (IGA) | Joiner-mover-leaver lifecycle, access requests, role-based access, access reviews (certifications), separation of duties | SailPoint, Saviynt, Entra ID Governance |
| Privileged access management (PAM) | Vaulting admin and service credentials, just-in-time elevation, session recording | CyberArk, BeyondTrust, Delinea, Entra PIM |

**Words to notice:**

- **"Non-human identity accounts":** service accounts, app registrations, API keys, certificates and bots. They're a fast-growing IAM risk area. Show you know why: they often have broad access, no MFA and no owner.
- **"Identity is the new perimeter":** firewalls matter less when apps and users are everywhere, so who you are and what you're allowed to do become the main control. Be ready to explain this in your own words.
- **"XML/AML":** XML is almost certainly about SAML, whose assertions and metadata are XML. "AML" is probably a typo, most likely for YAML (common in config and automation) or SAML. Ask the recruiter which they mean. It's a smart question, not a weak one.

**Why PCI DSS matters here:** a payments company handles cardholder data, and PCI DSS Requirement 8 is the identity core of the standard. [PCI DSS v4.0.1 is the only active version](https://www.logintc.com/mfa-compliance/pci-dss/), and since March 31, 2025 [MFA has been required for all access into the cardholder data environment, along with unique IDs and passwords](https://maintenance.securitymetrics.com/blog/pci-requirement-8). Version 4.0.1 also [raised the minimum password length to 12 characters](https://www.securitymetrics.com/blog/a-guide-to-new-requirements-in-pci-dss-4-0-1) and tightened rules for system and service accounts (Requirement 8.6), which connects directly to the "non-human identity" duty.

**Activity (30 minutes):** Next to each duty, write your closest real example in one line. Next to each of the five disciplines, write whether you've used it at work, in a lab, or never.

---

## Module 2: Self-assessment and gap analysis

**Scale:** 0 = never · 1 = studied or lab only · 2 = did it at work with help · 3 = did it alone · 4 = built it or taught it

| Skill area | Weight | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- |
| Active Directory: users, groups, OUs, Group Policy | Critical | | | |
| Microsoft Entra ID (or Okta) administration | Critical | | | |
| SSO concepts: SAML 2.0, OIDC/OAuth 2.0 | Critical | | | |
| MFA methods, including phishing-resistant MFA | Critical | | | |
| Joiner-mover-leaver lifecycle and provisioning (SCIM, HR-driven) | High | | | |
| Access reviews, RBAC, least privilege, separation of duties | High | | | |
| PAM concepts: vaulting, JIT access, session recording | High | | | |
| Non-human identities: service accounts, app registrations, secrets, certificates | High | | | |
| PowerShell scripting | Critical | | | |
| Python or Bash (bonus) | Medium | | | |
| Reading and editing XML (SAML metadata) and YAML/JSON | High | | | |
| Basic network troubleshooting (DNS, TLS/certificates, ports, proxies) | High | | | |
| Server maintenance and patching | Medium | | | |
| PCI DSS basics, especially Requirement 8 | High | | | |
| Ticketing / agile (ServiceNow, Jira) | Medium | | | |
| Documentation and runbooks | Critical | | | |
| Customer service and clear instructions | Critical | | | |
| On-call / escalation experience | Medium | | | |

**How to read your results:**

- **Critical rows at 0–1:** Module 3, starting this week.
- **High rows at 1:** one lab and a short write-up each.
- **Rows at 2–4:** resume bullets and interview stories.

> **Recruiter truth #2:** A help desk background is a real advantage here. You've already handled password resets, lockouts, MFA problems and angry users. Frame it as "IAM front-line experience."

---

## Module 3: IAM home lab

Build an identity environment for a fake company, then run it like an IAM operations team. Plan on 8 weeks at 6–8 hours a week. Everything below is free or has a free trial; check each vendor's current terms before you sign up.

**Setup:** a PC with 16–32 GB RAM; Hyper-V or VirtualBox; Windows Server evaluation (domain controller); a Windows 11 VM; a Linux VM with Docker; a Microsoft Entra ID tenant (free tier plus a P2 trial for governance and PIM features); optionally a free Okta developer/integrator account; a browser SAML tracer extension.

| Lab week | Build | Skills it proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | AD domain: OUs by department, security groups, 30 test users from a CSV, a password policy and lockout policy | Directories | OU diagram, CSV import script |
| 2 | **PowerShell for identity:** scripts to create users from CSV, disable leavers, move movers between groups, find inactive accounts (90+ days), and export a "who has access to what" report | Automation, reporting | Scripts in GitHub with comments |
| 3 | Sync AD to Entra ID (Entra Connect or Cloud Sync); turn on MFA with Conditional Access; add a FIDO2/passkey method; block legacy authentication | Directories, MFA | Policy screenshots + write-up |
| 4 | **SSO:** connect 2–3 SAML and OIDC apps (gallery apps or a test app). Capture a SAML response with the tracer, decode it, read the XML assertion (issuer, audience, NameID, attributes), then deliberately break the certificate or an attribute and fix it | SAML, OIDC, XML, troubleshooting | "Anatomy of a SAML login" one-pager |
| 5 | **Lifecycle and governance:** set up access packages or group-based access by role; run an access review; build a joiner-mover-leaver process document with steps and approvals | IGA concepts, RBAC | JML runbook + access review results |
| 6 | **PAM and non-human identities:** use Entra PIM for just-in-time admin roles; run HashiCorp Vault (or Infisical) in Docker to store a service account secret and rotate it; inventory your lab's service accounts and app registrations with owner, purpose and expiry | PAM, NHI | NHI inventory spreadsheet + PIM screenshots |
| 7 | **Monitoring and audit evidence:** send sign-in and audit logs to Log Analytics or a free SIEM (e.g., Wazuh); build queries for failed logins, MFA fatigue patterns and new admin assignments; map 5 lab controls to PCI DSS Requirement 8 | Monitoring, compliance | Query list + PCI mapping table |
| 8 | **Operations simulation:** write 10 mock tickets (lockout, MFA lost, SAML error, access request, service account expired), work each with notes, and write 3 knowledge-base articles | Incident and request handling, documentation | Ticket log + KB articles |
| Stretch | Stand up Keycloak or an open-source IGA tool (e.g., midPoint) and federate it with Entra ID; or write a Python script that calls Microsoft Graph to report MFA registration | Breadth, APIs | Write-up |

**Rules for the lab:**

1. Put scripts and sanitized write-ups in a public GitHub repo and link it on your resume.
2. Write each week's notes as if they were a real runbook. Documentation is a listed duty.
3. Label lab work as lab work in every interview answer.

> **Recruiter truth #3:** Being able to decode a SAML assertion on a whiteboard, and explain why an SSO login failed, can win an entry-level IAM interview on its own.

---

## Module 4: Certifications strategy

**Security+ is the one certification the posting names**, so it's priority one if you don't have it.

**Security+ timing:** CompTIA launched [Security+ V8 (SY0-801) on November 17, 2026](https://www.comptia.org/en-us/certifications/security/v8/). The [V7 (SY0-701) English exam retires June 11, 2027](https://www.comptia.org/pt/certificacoes/security). Both earn the same certification. If you're far into V7 study, sit V7 before it retires; if you're starting now, pick based on available study materials.

| Certification | Proves | Priority | Notes |
| --- | --- | --- | --- |
| CompTIA Security+ | Security fundamentals, including IAM basics | **1 — named as preferred** | See timing above |
| Microsoft identity certification (Identity and Access Administrator) | Entra ID, Conditional Access, governance, PIM | 2 | Check Microsoft Learn for the current exam code and name |
| Okta Certified Professional | Okta administration | 2 (alternative) | Useful if the target employer uses Okta; ask the recruiter what stack they run |
| SailPoint or CyberArk entry-level certs | IGA or PAM products | 3 | Only if the recruiter confirms they use that product |
| PCI awareness training | PCI DSS basics | Optional | Free PCI SSC resources and blogs are enough for an interview at this level |

**Interview tip:** ask the recruiter which identity products the team runs. Then spend a week in that vendor's free training before the technical interview.

---

## Module 5: Applying to a private-sector company

Unlike the city jobs, the main gates are people, not a scored questionnaire. Expect these stages, though order and number vary:

1. **Online application** (resume, plus common questions: work authorization, sponsorship, location, sometimes desired salary).
2. **Recruiter phone screen** (20–30 minutes).
3. **Hiring manager interview.**
4. **Technical interview** (concepts, troubleshooting, maybe a PowerShell or SAML exercise).
5. **Team or behavioral interview.**
6. **Offer, then background and drug screen.**

**Common application questions and how to answer them:**

| Question | How to answer well |
| --- | --- |
| Authorized to work in the U.S. for any employer? | Answer factually. The posting says the job **cannot sponsor a visa**, so if you'd need sponsorship now or later, this role isn't eligible |
| Location: Phoenix or Chicago, hybrid? | Confirm you can work hybrid from one of those offices. Ask how many in-office days are expected |
| Desired salary | Give a range inside the posted band, e.g., "$88K–$95K depending on the full package," and back it with your skills (Security+, scripting, IAM lab) |
| Education | Bachelor's or "equivalent professional experience." Without a degree, make the experience obvious in your resume summary |
| On-call 24x7 rotation? | Yes, if you can. Ask later how often the rotation comes around |

**Recruiter phone screen prep:**

- A 60-second "tell me about yourself" ending with why IAM and why payments.
- Two quick proof points (e.g., "I automated leaver processing with PowerShell; I hold Security+").
- Your salary range and availability.
- One question back: "Which identity platforms does the team run today?"

**About the background and drug screen:** financial-services employers often run thorough background checks. Answer every application question about history truthfully. If something in your background worries you, ask the recruiter how the process works before an offer.

---

## Module 6: Resume and LinkedIn

Use IAM vocabulary and numbers. A one-page resume is fine at this level.

| Weak bullet | Strong bullet |
| --- | --- |
| Reset passwords | Resolved 40+ weekly account lockout and MFA tickets for 2,000 users; average resolution under 15 minutes |
| Made user accounts | Wrote a PowerShell script that provisions AD and Entra accounts from HR CSV files; cut onboarding time from 30 to 5 minutes per user |
| Helped with SSO | Integrated 6 SaaS apps with Entra ID SSO (SAML and OIDC) and troubleshot attribute-mapping errors |
| Worked on MFA | Rolled out Conditional Access MFA to 500 users; raised MFA registration from 62% to 99% |
| Handled service accounts | Inventoried 85 service accounts, assigned owners, removed 20 unused accounts and moved secrets into a vault |
| Did audit stuff | Produced quarterly access reports and evidence for SOX/PCI audits; closed 2 findings |
| Built a home lab | Built an IAM lab with AD, Entra ID, SAML/OIDC SSO, PIM and HashiCorp Vault; published scripts and runbooks on GitHub |

**Structure:** summary (2–3 lines with IAM focus and Security+) → skills (Directories · SSO/MFA · IGA · PAM · Scripting · Compliance: PCI DSS · Tools: ServiceNow/Jira) → experience → projects/home lab (GitHub link) → certifications → education.

**LinkedIn:** set your headline to something like "IAM Engineer | Entra ID · SSO · MFA · PowerShell | Security+", and list the same skills. Recruiters search LinkedIn by these exact terms.

---

## Module 7: Interview prep

| Question type | What they score | How to answer |
| --- | --- | --- |
| Technical concept | Understanding | Define simply → give an example → note a pitfall |
| Troubleshooting | Method | Gather facts → reproduce → check logs → isolate → fix → document |
| Scripting | Practical ability | Talk through your logic before the code; handle errors |
| Behavioral | Customer focus, teamwork, ownership | STAR with a result |

**Technical practice questions:**

1. What's the difference between authentication and authorization?
2. Walk through a SAML SSO login, step by step. Where does the XML come in?
3. SAML versus OIDC: when would you use each?
4. What's SCIM, and why does it matter for provisioning?
5. Explain the joiner-mover-leaver lifecycle. Where do access problems usually come from? (Hint: movers who keep old access.)
6. What makes MFA "phishing-resistant"? Why is push-notification MFA vulnerable to MFA fatigue attacks?
7. What is least privilege, and how do access reviews enforce it?
8. What's PAM, and why vault and rotate privileged and service account credentials?
9. Why are non-human identities a growing risk, and how would you start managing them?
10. What does PCI DSS Requirement 8 require for MFA and passwords?
11. A user says SSO to one app fails with "invalid audience." What does that suggest, and how would you fix it?
12. In PowerShell, how would you find all enabled AD users who haven't logged on in 90 days and export them to CSV?
13. A login fails only from one office. What network things would you check (DNS, time sync, proxy, TLS certificates)?

**Scenario practice:**

1. At 2 a.m. on call, the Service Desk escalates: nobody can log in to a key app through SSO.
2. A manager urgently wants admin access for a contractor "just for today."
3. An auditor asks for evidence of every privileged account and when it was last reviewed.
4. A service account's password is found in a script on a shared drive.
5. An executive lost their phone and can't complete MFA before a big meeting.

**Behavioral stories (STAR, under 2 minutes each):**

- Great customer service during a frustrating access problem
- Something you automated, and the time it saved
- A time you made a mistake with access and fixed it
- Learning a new technology quickly
- Writing documentation others relied on
- Handling pressure during an outage or on call
- Disagreeing with a request for security reasons and explaining it kindly

**Questions to ask:**

- Which directories, IdP, IGA and PAM tools does the team run?
- What does a typical week look like: tickets versus project work?
- How often does the on-call rotation come around, and what are typical escalations?
- How does the team handle non-human identities today?
- What does growth look like from Engineer 1 to Engineer 2?

---

## Module 8: Offer stage

1. **Background and drug screen** before your start date.
2. **Base pay:** $81,000 – $95,000, plus a discretionary incentive plan. If you have Security+, solid PowerShell and real IAM experience (even from help desk), ask for the upper half of the range and give specific reasons.
3. **Look at total compensation**, not just base: incentive target, the 401(k) match (100% on the first 6%), HSA contributions, flexible time off, on-call pay if any, and training or certification reimbursement.
4. **Clarify hybrid expectations:** office location, number of in-office days and on-call rules.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; book Security+ if needed | Gap table, exam date |
| 2 | Lab week 1 (AD) + Security+ study | OU diagram, user import |
| 3 | Lab week 2 (PowerShell) | Scripts on GitHub |
| 4 | Lab week 3 (Entra sync, MFA); resume and LinkedIn update | Resume v1, LinkedIn updated |
| 5 | Lab week 4 (SAML/OIDC SSO); **apply** | SAML one-pager; application submitted |
| 6 | Lab week 5 (lifecycle, access reviews); recruiter-screen prep | JML runbook; 60-second pitch |
| 7 | Lab week 6 (PIM, Vault, NHI inventory) | NHI inventory |
| 8 | Lab week 7 (monitoring, PCI mapping) | Query list, PCI table |
| 9 | Lab week 8 (ticket simulation, KB articles); write 7 STAR stories | Ticket log, story sheet |
| 10 | Technical question drills out loud; PowerShell practice | Recorded answers |
| 11 | Security+ exam; mock interview | Cert earned |
| 12 | Final polish; offer-stage prep | Interview-ready |

**Final readiness check:**

- [ ] Can explain the five IAM disciplines in plain words
- [ ] Can decode a SAML assertion and troubleshoot a failed SSO login
- [ ] PowerShell scripts for create, disable, report and inactive accounts on GitHub
- [ ] Can explain PCI DSS Requirement 8 basics
- [ ] Security+ earned or scheduled
- [ ] Seven STAR stories practiced
- [ ] Answers for all 13 technical and 5 scenario questions
- [ ] Salary range and questions for the team ready

---

## Sources

- [LoginTC: PCI DSS MFA requirements at a glance](https://www.logintc.com/mfa-compliance/pci-dss/)
- [SecurityMetrics: PCI Requirement 8](https://maintenance.securitymetrics.com/blog/pci-requirement-8)
- [SecurityMetrics: New requirements in PCI DSS 4.0.1](https://www.securitymetrics.com/blog/a-guide-to-new-requirements-in-pci-dss-4-0-1)
- [CompTIA Security+ V8 (SY0-801) exam details](https://www.comptia.org/en-us/certifications/security/v8/)
- [CompTIA Security+ V7 exam details and retirement dates](https://www.comptia.org/pt/certificacoes/security)
