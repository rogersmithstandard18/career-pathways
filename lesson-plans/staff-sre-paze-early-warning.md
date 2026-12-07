# Staff Site Reliability Engineer, Paze (Early Warning): Career Lesson Plan

**Job posting:** [staff-sre-paze-early-warning.md](../jobs/staff-sre-paze-early-warning.md)
*Prepared December 7, 2026 · Phoenix, AZ / Chicago, IL / New York, NY / San Francisco, CA · Hybrid*

---

## How to use this plan

This is a 12-week course for an experienced engineer (SRE, DevOps, platform, cloud, systems or software) targeting a **Staff**-level SRE role on Early Warning's Paze team. At this level, you're not proving that you can do SRE work. You're proving that you can **raise the reliability of many services and teams at once**, through technical judgment, influence and systems that outlast you.

| The role at a glance | |
| --- | --- |
| Employer | Early Warning Services, LLC (Zelle®, Paze®) |
| Team | Paze, Early Warning's online checkout wallet for bank-issued cards |
| Title | Staff Site Reliability Engineer |
| Work model | Hybrid |
| Base pay | Phoenix / Chicago: **$124,000 – $190,000**; New York / San Francisco: **$149,000 – $223,000**; plus a discretionary incentive plan |
| Benefits highlights | 401(k) with 100% match on the first 6%; flexible time off; 11 holidays; 12 weeks of paid parental leave |
| Minimum | Typically **8+ years** in software, SRE, systems, cloud/platform, DevOps, infrastructure or architecture; coding or scripting; distributed systems, production troubleshooting, automation, observability; public cloud (preferably AWS), networking, Linux/Unix |
| Preferred | Hands-on AWS (or Azure/GCP/OCI); highly available production systems; CI/CD, IaC, containers/orchestration, observability; SLIs/SLOs/error budgets, incident management, capacity, resilience testing, DR; reusable automation and platforms |
| Education | Bachelor's in a technical field **or equivalent practical experience** |
| Work authorization | Must be authorized to work in the U.S. for any employer at hire. **No visa sponsorship** |

**By the end you will be able to:**

1. Explain what "Staff" means here and show evidence of cross-team impact.
2. Define SLIs, SLOs and error budgets for a payment flow and use them to drive decisions.
3. Show a working AWS reliability project: IaC, CI/CD, observability, SLOs, progressive delivery and resilience tests.
4. Lead a system design interview for a highly available payments service.
5. Run an incident and a blameless postmortem, and talk about both at the Staff level.
6. Negotiate in a wide, location-based pay band.

> **Recruiter truth #1:** Senior engineers say "I fixed it." Staff engineers say "I noticed the same failure across five teams, built a shared fix, got it adopted, and the incident class went away." Every story you tell should have that shape.

---

## Module 1: Decode the posting

The job is to make reliability an engineering discipline across the Paze platform. That means SLOs that drive decisions, observability that finds problems before customers do, safe delivery pipelines, tested recovery, lower toil, sustainable on-call, and partnership with software teams so reliability is built in from design onward.

**Why reliability is high-stakes here:** Paze sits in the online checkout path. When it's slow or down, a shopper can't pay, a merchant loses a sale and a bank's customer has a bad experience. Payment systems also carry financial-services expectations for security, change control, auditability and resilience. Expect interviewers to care about correctness and recoverability as much as uptime.

**Lesson objective:** translate each responsibility into Staff-level behaviors and evidence.

| Posting responsibility | What it looks like at Staff level | Evidence the panel wants |
| --- | --- | --- |
| Software engineering, automation, DevOps across the lifecycle | Build paved roads (shared pipelines, templates, libraries) that many teams adopt | A reusable tool or platform, and how many teams used it |
| Data, evidence, experimentation | Use metrics, load tests and chaos experiments to test assumptions before betting on them | A decision you changed because the data disagreed with intuition |
| SLIs, SLOs, error budgets | Define user-centric SLIs; negotiate SLOs with product; use burn-rate alerts and budget policies to balance features and reliability | An SLO program you started or improved, and a decision it drove |
| Observability | Metrics, logs and traces with consistent conventions (e.g., OpenTelemetry); dashboards tied to SLOs; alerts that are actionable | Alert noise you cut; MTTD (mean time to detect) improvement |
| CI/CD, IaC, deployment, testing, capacity, resilience | Progressive delivery (canary, blue/green), automated rollback, Terraform/CloudFormation modules, capacity models, DR | Change failure rate, deploy frequency, recovery time before and after |
| Systemic production issues | Spot patterns across incidents; fix the class of problem, not just the instance | An incident class you eliminated |
| Partner with software engineering | Production readiness reviews, design reviews, reliability requirements early | A design you influenced before it shipped |
| Incident response and blameless learning | Incident commander or technical lead; postmortems that change systems, not blame people | A major incident you led, and the follow-ups that landed |
| Escalation leadership; sustainable on-call | Improve on-call health across teams: runbooks, alert hygiene, load balancing, handoffs | Pages per shift reduced; on-call survey results |
| Reduce toil | Measure toil, automate the biggest sources, hand back time | Hours of toil removed per week or month |

**Key terms to own:**

| Term | Plain meaning |
| --- | --- |
| SLI | A measurement of user experience, e.g., % of checkout requests that succeed in under 500 ms |
| SLO | The target for an SLI over a window, e.g., 99.95% over 28 days |
| Error budget | What the SLO allows to fail (100% minus the SLO), spent on releases, experiments and incidents |
| Burn rate | How fast you're spending the budget; multi-window burn-rate alerts page only when it matters |
| Toil | Manual, repetitive, automatable operational work that grows with scale |
| MTTD / MTTR | Mean time to detect / to restore |
| DORA metrics | Deployment frequency, lead time for changes, change failure rate, time to restore service |
| Progressive delivery | Releasing to a small slice first (canary), watching SLIs, then widening or rolling back automatically |
| Resilience testing | Deliberately injecting failure (chaos engineering, game days, DR drills) to prove recovery works |
| Production readiness review (PRR) | A checklist review before a service takes real traffic: SLOs, alerts, runbooks, capacity, rollback, dependencies |

**Activity (60 minutes):** For each row in the table above, write one story from your career, with numbers. Mark which ones crossed team boundaries. If fewer than half do, Module 3 should focus on cross-team evidence.

---

## Module 2: Self-assessment and gap analysis

**Scale:** 0 = never · 1 = studied or side project · 2 = did it on my team · 3 = led it for my team · 4 = led it across multiple teams or the org (**Staff-level evidence**)

| Competency | Weight | My score (0–4) | Proof I can cite | Gap action |
| --- | --- | --- | --- | --- |
| Coding in a modern language (Go, Python, Java, etc.) | Critical | | | |
| Distributed systems design and failure modes | Critical | | | |
| AWS architecture (VPC, EKS/ECS, RDS/Aurora, DynamoDB, multi-AZ/multi-region) | Critical | | | |
| Linux/Unix and networking (TCP, DNS, TLS, load balancing) | Critical | | | |
| Production troubleshooting under pressure | Critical | | | |
| SLIs, SLOs, error budgets, burn-rate alerting | Critical | | | |
| Observability (metrics, logs, traces; OpenTelemetry; Prometheus/Grafana or vendor tools) | Critical | | | |
| CI/CD and progressive delivery | High | | | |
| Infrastructure as Code (Terraform, CloudFormation/CDK) | High | | | |
| Containers and Kubernetes | High | | | |
| Incident command and blameless postmortems | Critical | | | |
| Capacity planning and performance analysis | High | | | |
| Resilience testing and DR | High | | | |
| Toil measurement and automation | High | | | |
| Building reusable platforms/tooling adopted by others | Critical (Staff) | | | |
| Influencing without authority across teams | Critical (Staff) | | | |
| Technical writing: design docs, RFCs, postmortems | Critical (Staff) | | | |
| Mentoring engineers | High (Staff) | | | |
| Security and compliance awareness in regulated environments (e.g., PCI DSS, SOC 2) | Medium | | | |

**How to read your results:**

- **Few or no 4s:** you may be a strong Senior SRE who isn't yet Staff. That's useful to know. Apply anyway if you're close, but build cross-team stories now, or target Senior roles in parallel.
- **Critical technical rows at 0–1:** fill them with the Module 3 project before you interview.
- **Rows at 4:** your headline stories.

> **Recruiter truth #2:** Staff interviews often include a "scope" conversation. Be ready to say how many services, teams, engineers and requests per second your work touched.

---

## Module 3: Staff-level reliability project

Interviews at this level lean on real-world experience, but a well-built project helps fill gaps (especially AWS or SLO work) and gives you a concrete artifact to walk through. Build a small **"checkout API"** on AWS and run it like a production service. Plan on 8 weeks at 8–10 hours a week, and **watch your AWS bill**: set a budget alarm on day one and tear down resources when you're not using them.

| Week | Build | Proves | Keep as evidence |
| --- | --- | --- | --- |
| 1 | Two small services (e.g., `checkout` and `payment-token`) in Go or Python with a database; a load generator | Coding, service design | Repo with README |
| 2 | **IaC:** Terraform modules for VPC (multi-AZ), EKS or ECS, a managed database, load balancer and IAM; remote state with locking | IaC, AWS architecture | Terraform modules |
| 3 | **CI/CD:** GitHub Actions to test, build, scan, and deploy; policy checks; signed images | Delivery pipeline | Pipeline diagram |
| 4 | **Observability:** OpenTelemetry tracing across both services; Prometheus/Grafana (or CloudWatch) metrics; structured logs with trace IDs; RED (rate, errors, duration) dashboards | Observability | Dashboard screenshots |
| 5 | **SLOs:** define availability and latency SLIs for checkout; set SLOs; multi-window burn-rate alerts; an error-budget policy doc (what happens when the budget runs out) | SLO program | SLO doc + alert rules |
| 6 | **Progressive delivery:** canary releases with automated analysis and rollback (e.g., Argo Rollouts or ECS/CodeDeploy canaries) gated on SLIs | Safe change | Recording of an auto-rollback |
| 7 | **Resilience:** chaos tests (AWS Fault Injection Service or open-source tools): kill pods, add latency, fail an AZ, throttle the database; document the results and fixes | Resilience testing | Experiment log |
| 8 | **Incident and DR:** simulate a bad deploy and a dependency outage; run as incident commander; write a blameless postmortem; run a restore and failover drill with measured RTO/RPO | Incident leadership, DR | Postmortem + DR results |
| Stretch | A reusable "golden path" template (service template + Terraform module + dashboards + SLO starter + runbook) that another team could adopt in a day | Staff-level platform thinking | Template repo + adoption guide |

**Write a one-page design doc** for the project covering goals, non-goals, architecture, failure modes, SLOs, alternatives considered and risks. Staff candidates are often judged on writing as much as code.

> **Recruiter truth #3:** The stretch item is the one that sounds most like Staff. Present it as "here's how I'd make reliability the default for many teams," not "here's my side project."

---

## Module 4: Certifications

At Staff level, certifications are supporting evidence, not proof. They're most useful if you're light on AWS specifically, since AWS is the preferred cloud.

| Certification | Signals | Notes |
| --- | --- | --- |
| AWS Certified DevOps Engineer – Professional | AWS automation, CI/CD, IaC, monitoring, incident response | Closest match to the SRE duties. [Covers provisioning, operating and managing distributed systems on AWS](https://builder.aws.com/content/3GIGG8XpyUJxCcu5d2bmRzQTL3W/aws-certifications-explained-a-complete-guide-to-all-certifications) |
| AWS Certified Solutions Architect – Professional | Large-scale AWS architecture, including resilience | [The updated SAP-C03 exam began November 17, 2026](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/), and it [expands coverage of resilience, DevSecOps and AI architectures](https://au.linkedin.com/in/maazbaig). Study from C03-era materials |
| Certified Kubernetes Administrator (CKA) | Hands-on Kubernetes operations | Valuable if you run EKS; practical, hands-on exam |
| Terraform Associate | IaC basics | Low priority at this level unless you lack IaC experience |

**More persuasive than certs at Staff level:**

- A public talk, blog post or internal write-up on SLOs, incident learning or platform work.
- Open-source contributions to observability or infrastructure tools.
- Your design docs and postmortems (sanitized), described in interviews.

**Reading list (free):** Google's *Site Reliability Engineering* and *The Site Reliability Workbook* (free online at sre.google), especially the chapters on SLOs, alerting on SLOs, toil and postmortem culture; the AWS Well-Architected Framework **Reliability Pillar**.

---

## Module 5: Application and recruiter screen

**Common application questions:**

| Question | How to answer well |
| --- | --- |
| Authorized to work in the U.S. for any employer? Need sponsorship? | Answer factually. The posting is clear that the role **can't sponsor a visa** |
| Location | Pick the office you'll work hybrid from. Pay bands differ by location |
| Years of experience | "Typically 8+" is a guideline. With 6–7 years and strong cross-team impact, apply and lead with impact. Never inflate numbers |
| Desired salary | Use a range near the upper-middle of your location's band, backed by scope (see Module 8) |

**Recruiter screen (20–30 minutes) — prepare:**

- A 90-second story: who you are, the scale you've worked at, your biggest cross-team reliability win (with numbers), and why Paze.
- Your tech stack in one breath: languages, AWS services, Kubernetes, IaC, observability tools.
- Your location, hybrid availability, salary range and notice period.
- Questions: How many services and teams does SRE support? Is SRE embedded or central? What's the interview loop?

**Typical Staff SRE interview loop** (confirm with the recruiter; it varies):

1. Hiring manager conversation.
2. Coding or scripting round (practical, often automation or parsing).
3. System design (reliability-focused).
4. Troubleshooting / incident scenario.
5. Behavioral and leadership (Staff-level influence).
6. Sometimes a presentation or deep-dive on a past project.

**Background screen:** financial-services employers usually run thorough background checks. Answer all history questions truthfully.

---

## Module 6: Resume

Staff resumes show **scope, influence and outcomes**. Lead each role with your largest cross-team impact.

| Weak bullet | Strong bullet |
| --- | --- |
| Set up monitoring | Defined SLOs for 14 payment services and replaced 300 threshold alerts with burn-rate alerts; cut pages 65% while catching incidents 8 minutes sooner |
| Worked on CI/CD | Built a shared canary pipeline with automated rollback adopted by 9 teams; change failure rate fell from 18% to 6% |
| Did incident response | Led as incident commander for 20+ SEV1/SEV2 incidents; introduced blameless postmortems with tracked action items (92% completed on time) |
| Wrote Terraform | Created versioned Terraform modules for EKS, Aurora and networking used across 40 services; new-service setup went from 2 weeks to 1 day |
| Reduced toil | Measured toil across 4 on-call rotations; automated the top 5 sources, returning ~120 engineer-hours a month |
| Improved DR | Designed and ran quarterly multi-AZ and regional failover drills; proved a 15-minute RTO for checkout |
| Mentored engineers | Mentored 6 engineers; 3 promoted; ran an internal SRE guild with 40 members |

**Structure (2 pages is fine):** summary (years, scale, signature impact) → skills (Languages · AWS · Kubernetes · IaC · Observability · Delivery · Reliability practices) → experience (scope + impact first) → talks/writing/open source → certifications → education.

---

## Module 7: Interview prep

### System design (reliability-focused)

Practice out loud on a whiteboard, 45 minutes each. For every design, cover: requirements and SLOs → architecture → data and consistency → failure modes → observability → deployment safety → capacity → DR → security and compliance.

1. Design a highly available checkout/authorization API for an online wallet across multiple AZs, and decide whether to go multi-region. What are the trade-offs?
2. Design an observability platform for 100 services: what's standard, what's optional, how do you control cost and cardinality?
3. Design a deployment system with progressive delivery and automatic rollback gated on SLOs.
4. Design idempotent payment request handling so retries don't double-charge. (Idempotency keys, exactly-once illusions, outbox pattern.)
5. A downstream bank API is slow and flaky. How do you protect your service? (Timeouts, retries with backoff and jitter, circuit breakers, bulkheads, load shedding, graceful degradation.)

### Technical and troubleshooting questions

1. Define SLI, SLO and error budget, and write one of each for a checkout flow.
2. How do multi-window, multi-burn-rate alerts work, and why are they better than static thresholds?
3. p99 latency doubled after a deploy, but error rate is normal. Walk through your investigation.
4. A Kubernetes service has intermittent 502s from the load balancer. What could cause it?
5. Database connections are being exhausted at peak. Short-term fix and long-term fix?
6. How do you capacity-plan for a holiday shopping peak?
7. What makes a good runbook? What makes a good alert?
8. How would you measure toil, and how do you decide what to automate first?
9. What's your approach to chaos engineering in a regulated financial environment?
10. What should a production readiness review include?

### Coding / scripting

Expect practical problems: parse logs and compute error rates or percentiles, write a retry wrapper with backoff, call an API and handle pagination and failures, or write a small automation. Practice in your strongest language with clean error handling, tests and clear naming.

### Incident leadership scenario

"It's Black Friday. Paze checkout error rate jumps to 8%. You're the escalation lead." Walk through: declare the incident → assign roles (commander, communications, operations) → stabilize first (roll back, fail over, shed load) → communicate to stakeholders on a fixed cadence → find root cause after mitigation → blameless postmortem → follow-ups that change the system.

### Staff-level behavioral stories (STAR, 2–3 minutes each)

- Influencing teams you didn't manage to adopt a reliability practice
- Disagreeing with a senior engineer or product leader about risk, and how it resolved
- A cross-service problem you found that nobody owned
- Leading a major incident
- Saying no to (or delaying) a launch because of reliability risk, using data
- Growing other engineers
- A technical decision you got wrong, and what you changed

### Questions to ask

- How are SLOs defined and used today? Do error budgets actually change priorities?
- What's the current on-call load and pages per shift?
- How does SRE partner with product engineering: embedded, consulting or platform?
- What are the biggest reliability risks in Paze right now?
- What would make this person successful in the first 6 and 12 months?
- How is Staff-level scope defined and evaluated here?

---

## Module 8: Offer stage

1. **Base pay depends on location:**
   - Phoenix/Chicago: $124,000 – $190,000.
   - New York/San Francisco: $149,000 – $223,000.
2. **Where to aim:** the bands are wide (about $66K and $74K). With 8+ years and documented cross-team impact, ask for the upper-middle of your location's band, supported by specific scope (number of services, teams, traffic, measurable reliability gains). With fewer years, aim near the midpoint and emphasize growth.
3. **Total compensation:** discretionary incentive plan target, 401(k) match (100% of the first 6%), HSA contributions, flexible time off, parental leave, on-call compensation if any, and training or conference budget.
4. **Clarify:** hybrid in-office expectations, on-call rotation and escalation load, and the Staff promotion and leveling framework.
5. **Background screen** before start.

---

## 12-week schedule

| Week | Focus | Deliverable |
| --- | --- | --- |
| 1 | Modules 1–2; story inventory with numbers | Gap table, 10 draft stories |
| 2 | Project weeks 1–2 (services, Terraform); AWS budget alarm on | Repo + modules |
| 3 | Project week 3 (CI/CD); resume rewrite | Pipeline, resume v1 |
| 4 | Project week 4 (observability); **apply**; recruiter screen prep | Dashboards; application submitted |
| 5 | Project week 5 (SLOs, burn-rate alerts); read SRE Workbook SLO chapters | SLO doc |
| 6 | Project week 6 (progressive delivery) | Auto-rollback demo |
| 7 | Project week 7 (chaos/resilience); system design practice ×2 | Experiment log |
| 8 | Project week 8 (incident + DR); write postmortem; design doc | Postmortem, design doc |
| 9 | System design practice ×3; coding practice | Recorded designs |
| 10 | Troubleshooting and incident drills; Staff behavioral stories | Story sheet |
| 11 | Mock full loop with a peer; stretch golden-path template | Feedback notes |
| 12 | Final polish; offer research; tear down AWS resources | Interview-ready; $0 bill |

**Final readiness check:**

- [ ] Five or more stories with cross-team scope and numbers
- [ ] Can write SLIs, SLOs and burn-rate alerts for a checkout flow from memory
- [ ] Project repo with IaC, CI/CD, observability, SLOs, canary, chaos and a postmortem
- [ ] Five system designs practiced, including payments idempotency and dependency failure
- [ ] Incident commander walkthrough rehearsed
- [ ] Coding practice in my main language
- [ ] Salary target for my location, with supporting scope
- [ ] Questions ready for each interviewer

---

## Sources

- [AWS Training and Certification: September 2026 updates (SAP-C03)](https://aws.amazon.com/blogs/training-and-certification/september-2026-new-offerings/)
- [AWS Builder Center: AWS certifications explained](https://builder.aws.com/content/3GIGG8XpyUJxCcu5d2bmRzQTL3W/aws-certifications-explained-a-complete-guide-to-all-certifications)
- [AWS Training & Certification updates 2026 (summary)](https://au.linkedin.com/in/maazbaig)
- Google, *Site Reliability Engineering* and *The Site Reliability Workbook* (sre.google)
- AWS Well-Architected Framework, Reliability Pillar
