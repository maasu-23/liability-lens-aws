> **Run 1: full review (all 261 best practices), before the fix.** Output of the Agent Toolkit `aws-well-architected-review` skill, published unedited except that local file paths were replaced with `<local>/`. The "CONFIDENTIAL" label below is the skill's own default.

# Well-Architected Review: Liability Lens

> **Classification: CONFIDENTIAL** — This report contains sensitive infrastructure details and unremediated security findings. Restrict distribution to authorized personnel. Do not post to broadly visible channels or ticketing systems without explicit approval.

## Coverage Audit
- Review status: COMPLETE — 261 of 261 in-scope BPs read, self-checked and spot-checked. The AWS MCP documentation reader did not connect in this session (aws-mcp CONNECT_TIMEOUT), so every page was read with the web-fetch tool, which reports no page length and may return processed text; completeness of each read is therefore agent-checked, not machine-verified.
- Run: 20261129T113548Z-q7m2, started 2026-11-29T11:35:48Z — every count in this audit covers this run id only
- Review Integrity: no embedded instructions found
- Review mode: full (261 BPs; 57 capabilities in 7 units)
- Cloud Foundations: in scope (45 BPs; reported as its own scorecard row, excluded from the overall maturity score)
- BP pages read: 261 / 261 in scope
- Unreadable BP pages (page_unreadable): none (cap 14; user-accepted degraded run: no)
- Read proof (agent-checked, not machine-verified): 261 rows, each with two verbatim quotes (opening and tail); the web-fetch tool gives no `total_length`/`end_index`, so every row records `length not reported · truncated false` · retrieval_method: mcp_read 0, web_fetch 261 (every row: aws___read_documentation not available in this session)
- Read proof unverified (a check still failed after one re-read): none recorded
- Spot-check: 15 pages re-read by separate verifier agents (the first BP of S01 and of 9 evenly spaced shards, plus the first 5 web_fetch rows in manifest order), 15 passed, 0 shards redone; it confirms the sampled quotes are on the page, not every row (agent-checked; the sample is fixed by the shard plan and known in advance)
- Judging: each of the 69 shards was read and judged by one reader/judge worker agent; the orchestrator checked that every shard file holds one block per BP and ends with its self-check line, and that each file's BP IDs, statuses and risks match the worker's report. Shard S13 was redone once because its first file lacked the closing self-check line.
- Framework source / provenance: https://docs.aws.amazon.com/wellarchitected/latest/framework/toc-contents.json, retrieved 2026-11-29T11:40:00Z via the web-fetch tool (retrieval_method https_toc_index; index length 34791 as reported by that tool). Units 7, Capabilities 57, Best practices 261.
- Status distribution: Implemented 28 · Partially Implemented 101 · Not Implemented 48 · Not Applicable 21 · Cannot Determine 63 (total 261)
- Evidence ledger: <local>/liability-lens-review-export/aws-well-architected-review-ledger/ — 69 shard files, 261 rows (one per in-scope BP: URL, retrieval_method, read line, verbatim opening and tail quotes, status, evidence), index.md and spot-check.md

## Executive Summary
- **Date**: 2026-11-29
- **Workload**: Liability Lens (AI case assistant for people in India who lost money to banking fraud; deterministic RBI-rules engine, Strands agent on Amazon Bedrock AgentCore, OCR and PDF Lambdas, CloudFront web page, email reminders)
- **Business Criticality**: Standard (inferred: public demo behind a shared access code, sensitive personal case data that expires within about a day, no stated RTO/RPO or SLA)
- **Lens Applied**: General
- **Packages Analyzed**: infra/web, infra/extract, agentcore (agentcore.json and CDK), app/agent, app/tools, src/liability_lens, scripts, tests, web, docs, README
- **Capabilities Assessed**: 57/57
- **Findings**: 0 Critical, 1 High, 12 Medium, 14 Low
- **Overall Maturity**: 3 — fully serverless design with strong cost and abuse guards, short data retention and scoped IAM roles, but demo-grade operations (no alarms, tracing or pipeline) and one shared access code at a public edge (scored from the six workload pillars only; Cloud Foundations is not included)

**What is working well.** All liability, money and date logic is deterministic code, and the model only interviews and phrases. OTPs, PINs and Aadhaar numbers are redacted before the model sees text. Uploads expire after one day, sessions have TTLs and every function has its own narrowly scoped IAM role. The site sits behind CloudFront with OAC, a Content-Security-Policy and HSTS, and the case bucket blocks public access and denies plain HTTP. Turn, session, upload and reminder caps are enforced atomically in DynamoDB, and compute and storage are pay-per-use, so cost exposure is small. The cost, sustainability and performance pillars are largely sound.

**What needs attention first.** The single High finding is identity: one shared code protects a public Function URL that fronts Bedrock-backed chat (F01). The Medium findings cluster into four themes: the public edge has no WAF or per-client limit and can be reached around CloudFront (F03); nothing alarms, traces or logs at the edge, so failures and abuse would go unnoticed (F04, F05, F06); deployments are laptop scripts with an unpinned OCR container image that parses untrusted uploads (F07, F08); and there is no incident plan or threat model for sensitive financial data (F11, F12). Most fixes are small changes to the two existing CloudFormation templates.

## Architecture Overview
```plantuml
@startuml
title Liability Lens - discovered architecture (us-east-1, single account)
actor "Fraud victim / family member" as User
rectangle "Trust boundary: Internet" {
  [Browser (static page, sessionStorage token)] as Browser
}
rectangle "AWS account (us-east-1)" {
  [CloudFront\n(default cert, security headers,\nno WAF, no access logs)] as CF
  database "S3 site bucket\n(OAC, private)" as Site
  [Proxy Lambda (Node 22)\nFunction URL AuthType NONE\naccess code + turn caps] as Proxy
  database "DynamoDB Sessions\n(counters, sessions, reminders, TTL)" as DDB
  database "S3 case bucket\n(uploads/ drafts/ 1-day expiry, SSE-S3)" as Case
  [AgentCore Runtime\n(Strands agent, Python 3.14)] as Agent
  [AgentCore Memory\n(short-term, 7 days)] as Mem
  [AgentCore Gateway\n(AWS_IAM authorizer)] as GW
  [Case tools Lambda\n(rules engine)] as Tools
  [Extract Lambda (container)\nTesseract OCR] as Extract
  [Drafts Lambda (container)\nPDF drafts + presigned links] as Drafts
  [Amazon Bedrock\nClaude Sonnet 4.6 (cross-Region profile)] as Bedrock
  [EventBridge Scheduler\n(reminder group)] as Sched
  [Reminder Lambda (Node 22)] as Rem
  [Amazon SES (sandbox)] as SES
  [ECR (extract image)] as ECR
}
cloud "Operator laptop\n(no CI/CD pipeline)" as Laptop
User --> Browser
Browser --> CF : HTTPS
CF --> Site : static assets (OAC)
CF --> Proxy : /api/* (https-only)
Browser --> Case : presigned POST (screenshots)
Proxy --> DDB : counters, sessions, reminders
Proxy --> Agent : InvokeAgentRuntime (SSE)
Proxy --> Case : presign uploads
Proxy --> Sched : create/delete schedules
Proxy --> SES : identity check
Agent --> Bedrock
Agent --> Mem
Agent --> GW : SigV4 MCP
GW --> Tools
GW --> Extract
GW --> Drafts
Extract --> Case : read uploads/
Drafts --> Case : write drafts/
Sched --> Rem
Rem --> DDB
Rem --> SES
Laptop ..> ECR : docker push
Laptop ..> CF : aws s3 sync / CloudFormation / agentcore deploy
@enduml
```
The browser talks only to CloudFront: static files come from a private S3 bucket through an origin access control, and `/api/*` goes to a streaming Node.js Lambda behind a Function URL that checks the access code, counts usage in DynamoDB and invokes the AgentCore runtime. The agent calls three tool Lambdas through an IAM-authorized AgentCore Gateway and uses Claude Sonnet 4.6 on Bedrock; screenshots go straight from the browser to S3 by presigned POST and are read by a Tesseract container Lambda. Reminder emails are created as one-time EventBridge Scheduler entries that invoke a small Lambda, which sends through SES. No VPC, instance or database server exists. Deployments run from an operator laptop with three shell scripts.

## Pillar Scorecard
| Pillar | Score (1-5) | Capabilities Assessed | Key Strength | Key Gap |
| -------- | ------------- | ------------------- | -------------- | --------- |
| Operational excellence | 2 | 7/7 | Infrastructure is code, deploy order is documented, unit tests exist for rules, tools and proxy | No alarms, dashboards, tracing, pipeline, runbooks or playbooks (OPS01-BP03, OPS03-BP01, OPS06-BP01) |
| Security | 3 | 11/11 | Secrets redacted before the model, OAC plus CSP and HSTS, TLS-only private buckets, per-function IAM roles, IAM-authorized Gateway | Shared access code at a public Function URL, no WAF or edge logging, unpinned container image (SEC02-BP04, SEC05-BP03, SEC06-BP02) |
| Reliability | 3 | 13/13 | Serverless and stateless across AZs, atomic usage limits, bounded Scheduler retries | No monitoring or alerting, no backups or restore tests, no RTO/RPO, no load or resilience tests (REL06-BP03, REL11-BP01, REL12-BP01) |
| Performance efficiency | 3 | 5/5 | Right-fit managed compute, CloudFront caching split, key-only DynamoDB access | No performance targets, KPIs, alarms or load tests (PERF01-BP04, PERF03-BP03, PERF05-BP01) |
| Cost optimization | 4 | 10/10 | Per-session, daily and upload caps, pay-per-use services, expiry on every store | No budgets or cost alarms, tagging, or recorded cost review (COST02-BP01, COST09-BP01) |
| Sustainability | 4 | 4/4 | Scale-to-zero serverless design and short data lifetimes | No usage-efficiency measurement or sustainability metrics (SUS01-BP02, SUS01-BP03) |
| Cloud Foundations (not in overall maturity) | not scored (org-level evidence not in scope) | 7/7 | Workload uses roles and IaC, no IAM users or static AWS keys in the repo | 38 of 45 BPs are Cannot Determine: no AWS Organizations, SCP or account-level evidence was in scope |

## Per-Question Assessment
Status is the deterministic roll-up of a capability's BP rows; Risk is the highest gap risk among its BPs; Key Evidence is the BP status counts (Implemented / Partially Implemented / Not Implemented / Not Applicable / Cannot Determine) and the worst BP ID. The BP rows in the ledger stay authoritative.

| ID | Capability | Status | Risk | Key Evidence |
| --- | --- | --- | --- | --- |
| FND01 | Multi-account environment | Cannot Determine | - | 0/0/0/0/4; org-level evidence not in scope |
| FND02 | Identity and access management | Partially Implemented | Medium | 0/2/0/0/8; worst FND02-BP08 |
| FND03 | Central observability management | Cannot Determine | - | 0/0/0/0/3; org-level evidence not in scope |
| FND04 | Resource and inventory management | Partially Implemented | Medium | 0/1/1/0/6; worst FND04-BP04 |
| FND05 | Security and compliance | Partially Implemented | Medium | 0/3/0/0/8; worst FND05-BP08 |
| FND06 | Cloud financial management | Cannot Determine | - | 0/0/0/0/6; org-level evidence not in scope |
| FND07 | Networking and connectivity | Cannot Determine | - | 0/0/0/0/3; org-level evidence not in scope |
| OPS01 | Observe from multiple perspectives | Partially Implemented | Medium | 0/2/2/0/0; worst OPS01-BP03 |
| OPS02 | Derive essential insights | Partially Implemented | Medium | 0/1/3/0/2; worst OPS02-BP01 |
| OPS03 | Adopt change flow processes with quality gates | Partially Implemented | Medium | 0/5/0/0/0; worst OPS03-BP01 |
| OPS04 | Mitigate deployment risks | Partially Implemented | Medium | 0/2/1/0/0; worst OPS04-BP01 |
| OPS05 | Establish workload supportability for production | Partially Implemented | Medium | 0/1/2/0/1; worst OPS05-BP04 |
| OPS06 | Create an effective event response | Not Implemented | Medium | 0/0/2/0/1; worst OPS06-BP01 |
| OPS07 | Learn and evolve from events | Partially Implemented | Low | 0/2/0/0/1; worst OPS07-BP02 |
| SEC01 | Securely operate your workload | Partially Implemented | Medium | 1/3/1/0/2; worst SEC01-BP06 |
| SEC02 | Identity management | Partially Implemented | High | 1/4/0/0/0; worst SEC02-BP04 |
| SEC03 | Permissions management | Partially Implemented | Low | 0/2/0/3/0; worst SEC03-BP01 |
| SEC04 | Detection | Partially Implemented | Medium | 0/1/1/0/0; worst SEC04-BP02 |
| SEC05 | Protecting networks | Partially Implemented | Medium | 0/3/1/0/0; worst SEC05-BP03 |
| SEC06 | Protecting compute | Partially Implemented | Medium | 0/3/1/1/0; worst SEC06-BP04 |
| SEC07 | Data classification | Partially Implemented | Medium | 0/3/1/0/0; worst SEC07-BP01 |
| SEC08 | Protecting data at rest | Partially Implemented | Medium | 0/4/0/0/0; worst SEC08-BP03 |
| SEC09 | Protecting data in transit | Partially Implemented | Medium | 1/2/0/0/0; worst SEC09-BP02 |
| SEC10 | Incident response | Not Implemented | Medium | 0/0/2/0/3; worst SEC10-BP02 |
| SEC11 | Application security | Partially Implemented | Medium | 0/4/0/1/3; worst SEC11-BP03 |
| REL01 | Manage service quotas and constraints | Partially Implemented | Low | 0/2/2/2/0; worst REL01-BP04 |
| REL02 | Plan your network topology | Partially Implemented | Medium | 0/1/0/1/0; worst REL02-BP01 |
| REL03 | Design your workload service architecture | Partially Implemented | Low | 2/1/0/0/0; worst REL03-BP03 |
| REL04 | Design interactions in a distributed system to prevent failures | Partially Implemented | Low | 1/2/0/1/0; worst REL04-BP01 |
| REL05 | Design interactions in a distributed system to mitigate or withstand failures | Partially Implemented | Medium | 1/6/0/0/0; worst REL05-BP02 |
| REL06 | Monitor workload resources | Partially Implemented | Medium | 0/4/2/0/1; worst REL06-BP03 |
| REL07 | Design your workload to adapt to changes in demand | Partially Implemented | Medium | 1/2/1/0/0; worst REL07-BP01 |
| REL08 | Implement change | Partially Implemented | Medium | 0/4/1/0/0; worst REL08-BP02 |
| REL09 | Back up data | Partially Implemented | Low | 0/1/1/2/1; worst REL09-BP01 |
| REL10 | Use fault isolation to protect your workload | Partially Implemented | Medium | 1/1/0/1/0; worst REL10-BP03 |
| REL11 | Design your workload to withstand component failures | Partially Implemented | Medium | 2/1/3/1/0; worst REL11-BP01 |
| REL12 | Test reliability | Not Implemented | Medium | 0/0/3/0/2; worst REL12-BP01 |
| REL13 | Plan for Disaster Recovery (DR) | Partially Implemented | Low | 0/1/3/1/0; worst REL13-BP01 |
| PERF01 | Validate workload performance requirements | Partially Implemented | Medium | 0/1/3/0/0; worst PERF01-BP04 |
| PERF02 | Compute and hardware | Partially Implemented | Medium | 2/2/0/1/0; worst PERF02-BP02 |
| PERF03 | Data management | Partially Implemented | Medium | 3/2/0/0/0; worst PERF03-BP03 |
| PERF04 | Networking and content delivery | Partially Implemented | Low | 1/3/1/2/0; worst PERF04-BP01 |
| PERF05 | Monitor, test, and improve workload performance | Partially Implemented | Medium | 0/2/2/0/1; worst PERF05-BP01 |
| COST01 | Practice cloud financial management | Partially Implemented | Low | 0/2/0/0/2; worst COST01-BP01 |
| COST02 | Monitor cost and usage | Partially Implemented | Low | 0/1/1/0/1; worst COST02-BP01 |
| COST03 | Manage the lifecycle of resources | Partially Implemented | Low | 1/2/0/0/0; worst COST03-BP01 |
| COST04 | Plan for data transfer | Partially Implemented | Low | 0/2/1/0/0; worst COST04-BP02 |
| COST05 | Evaluate cost when selecting services | Partially Implemented | Low | 2/3/1/0/0; worst COST05-BP06 |
| COST06 | Select the correct resource type, size, and number | Partially Implemented | Low | 1/1/1/1/0; worst COST06-BP01 |
| COST07 | Select the best pricing model | Partially Implemented | Low | 1/1/0/1/0; worst COST07-BP02 |
| COST08 | Manage demand and supply resources | Partially Implemented | Low | 1/1/0/0/1; worst COST08-BP02 |
| COST09 | Optimize over time | Not Implemented | Low | 0/0/1/0/1; worst COST09-BP01 |
| COST10 | Automate operations | Partially Implemented | Low | 0/1/0/0/1; worst COST10-BP01 |
| SUS01 | Measure and monitor sustainability | Not Implemented | Low | 0/0/2/0/1; worst SUS01-BP02 |
| SUS02 | Optimize resource provisioning | Implemented | - | 2/0/0/2/0 |
| SUS03 | Enhance workload efficiency | Partially Implemented | Low | 1/2/1/0/0; worst SUS03-BP04 |
| SUS04 | Optimize data and processing | Partially Implemented | Low | 2/1/0/0/0; worst SUS04-BP02 |

## BP Ledger (compact: every in-scope BP)
Copied from the run's progress file, in manifest order; all 261 BP IDs appear once.

**Cloud Foundations (45)**
| BP ID | Status | Risk |
| --- | --- | --- |
| FND01-BP01 | Cannot Determine | - |
| FND01-BP02 | Cannot Determine | - |
| FND01-BP03 | Cannot Determine | - |
| FND01-BP04 | Cannot Determine | - |
| FND02-BP01 | Cannot Determine | - |
| FND02-BP02 | Cannot Determine | - |
| FND02-BP03 | Cannot Determine | - |
| FND02-BP04 | Cannot Determine | - |
| FND02-BP05 | Partially Implemented | Low |
| FND02-BP06 | Cannot Determine | - |
| FND02-BP07 | Cannot Determine | - |
| FND02-BP08 | Partially Implemented | Medium |
| FND02-BP09 | Cannot Determine | - |
| FND02-BP10 | Cannot Determine | - |
| FND03-BP01 | Cannot Determine | - |
| FND03-BP02 | Cannot Determine | - |
| FND03-BP03 | Cannot Determine | - |
| FND04-BP01 | Not Implemented | Low |
| FND04-BP02 | Cannot Determine | - |
| FND04-BP03 | Cannot Determine | - |
| FND04-BP04 | Partially Implemented | Medium |
| FND04-BP05 | Cannot Determine | - |
| FND04-BP06 | Cannot Determine | - |
| FND04-BP07 | Cannot Determine | - |
| FND04-BP08 | Cannot Determine | - |
| FND05-BP01 | Partially Implemented | Low |
| FND05-BP02 | Cannot Determine | - |
| FND05-BP03 | Cannot Determine | - |
| FND05-BP04 | Cannot Determine | - |
| FND05-BP05 | Cannot Determine | - |
| FND05-BP06 | Cannot Determine | - |
| FND05-BP07 | Cannot Determine | - |
| FND05-BP08 | Partially Implemented | Medium |
| FND05-BP09 | Cannot Determine | - |
| FND05-BP10 | Cannot Determine | - |
| FND05-BP11 | Partially Implemented | Medium |
| FND06-BP01 | Cannot Determine | - |
| FND06-BP02 | Cannot Determine | - |
| FND06-BP03 | Cannot Determine | - |
| FND06-BP04 | Cannot Determine | - |
| FND06-BP05 | Cannot Determine | - |
| FND06-BP06 | Cannot Determine | - |
| FND07-BP01 | Cannot Determine | - |
| FND07-BP02 | Cannot Determine | - |
| FND07-BP03 | Cannot Determine | - |

**Operational excellence (28)**
| BP ID | Status | Risk |
| --- | --- | --- |
| OPS01-BP01 | Partially Implemented | Medium |
| OPS01-BP02 | Not Implemented | Low |
| OPS01-BP03 | Not Implemented | Medium |
| OPS01-BP04 | Partially Implemented | Medium |
| OPS02-BP01 | Not Implemented | Medium |
| OPS02-BP02 | Not Implemented | Low |
| OPS02-BP03 | Cannot Determine | - |
| OPS02-BP04 | Partially Implemented | Low |
| OPS02-BP05 | Not Implemented | Low |
| OPS02-BP06 | Cannot Determine | - |
| OPS03-BP01 | Partially Implemented | Medium |
| OPS03-BP02 | Partially Implemented | Medium |
| OPS03-BP03 | Partially Implemented | Low |
| OPS03-BP04 | Partially Implemented | Low |
| OPS03-BP05 | Partially Implemented | Medium |
| OPS04-BP01 | Not Implemented | Medium |
| OPS04-BP02 | Partially Implemented | Low |
| OPS04-BP03 | Partially Implemented | Medium |
| OPS05-BP01 | Partially Implemented | Low |
| OPS05-BP02 | Not Implemented | Low |
| OPS05-BP03 | Cannot Determine | - |
| OPS05-BP04 | Not Implemented | Medium |
| OPS06-BP01 | Not Implemented | Medium |
| OPS06-BP02 | Not Implemented | Low |
| OPS06-BP03 | Cannot Determine | - |
| OPS07-BP01 | Cannot Determine | - |
| OPS07-BP02 | Partially Implemented | Low |
| OPS07-BP03 | Partially Implemented | Low |

**Security (52)**
| BP ID | Status | Risk |
| --- | --- | --- |
| SEC01-BP01 | Cannot Determine | - |
| SEC01-BP02 | Partially Implemented | Medium |
| SEC01-BP03 | Partially Implemented | Medium |
| SEC01-BP04 | Implemented | - |
| SEC01-BP05 | Partially Implemented | Medium |
| SEC01-BP06 | Not Implemented | Medium |
| SEC01-BP07 | Cannot Determine | - |
| SEC02-BP01 | Partially Implemented | Medium |
| SEC02-BP02 | Implemented | - |
| SEC02-BP03 | Partially Implemented | Medium |
| SEC02-BP04 | Partially Implemented | High |
| SEC02-BP05 | Partially Implemented | Medium |
| SEC03-BP01 | Partially Implemented | Low |
| SEC03-BP02 | Not Applicable | - |
| SEC03-BP03 | Partially Implemented | Low |
| SEC03-BP04 | Not Applicable | - |
| SEC03-BP05 | Not Applicable | - |
| SEC04-BP01 | Partially Implemented | Medium |
| SEC04-BP02 | Not Implemented | Medium |
| SEC05-BP01 | Partially Implemented | Medium |
| SEC05-BP02 | Partially Implemented | Medium |
| SEC05-BP03 | Not Implemented | Medium |
| SEC05-BP04 | Partially Implemented | Medium |
| SEC06-BP01 | Partially Implemented | Medium |
| SEC06-BP02 | Partially Implemented | Medium |
| SEC06-BP03 | Not Applicable | - |
| SEC06-BP04 | Not Implemented | Medium |
| SEC06-BP05 | Partially Implemented | Medium |
| SEC07-BP01 | Not Implemented | Medium |
| SEC07-BP02 | Partially Implemented | Medium |
| SEC07-BP03 | Partially Implemented | Low |
| SEC07-BP04 | Partially Implemented | Low |
| SEC08-BP01 | Partially Implemented | Low |
| SEC08-BP02 | Partially Implemented | Low |
| SEC08-BP03 | Partially Implemented | Medium |
| SEC08-BP04 | Partially Implemented | Medium |
| SEC09-BP01 | Implemented | - |
| SEC09-BP02 | Partially Implemented | Medium |
| SEC09-BP03 | Partially Implemented | Medium |
| SEC10-BP01 | Cannot Determine | - |
| SEC10-BP02 | Not Implemented | Medium |
| SEC10-BP03 | Not Implemented | Medium |
| SEC10-BP04 | Cannot Determine | - |
| SEC10-BP05 | Cannot Determine | - |
| SEC11-BP01 | Cannot Determine | - |
| SEC11-BP02 | Partially Implemented | Medium |
| SEC11-BP03 | Partially Implemented | Medium |
| SEC11-BP04 | Cannot Determine | - |
| SEC11-BP05 | Cannot Determine | - |
| SEC11-BP06 | Partially Implemented | Medium |
| SEC11-BP07 | Partially Implemented | Medium |
| SEC11-BP08 | Not Applicable | - |

**Reliability (63)**
| BP ID | Status | Risk |
| --- | --- | --- |
| REL01-BP01 | Partially Implemented | Low |
| REL01-BP02 | Not Applicable | - |
| REL01-BP03 | Partially Implemented | Low |
| REL01-BP04 | Not Implemented | Low |
| REL01-BP05 | Not Implemented | Low |
| REL01-BP06 | Not Applicable | - |
| REL02-BP01 | Partially Implemented | Medium |
| REL02-BP02 | Not Applicable | - |
| REL03-BP01 | Implemented | - |
| REL03-BP02 | Implemented | - |
| REL03-BP03 | Partially Implemented | Low |
| REL04-BP01 | Partially Implemented | Low |
| REL04-BP02 | Implemented | - |
| REL04-BP03 | Not Applicable | - |
| REL04-BP04 | Partially Implemented | Low |
| REL05-BP01 | Partially Implemented | Low |
| REL05-BP02 | Partially Implemented | Medium |
| REL05-BP03 | Partially Implemented | Low |
| REL05-BP04 | Partially Implemented | Low |
| REL05-BP05 | Partially Implemented | Medium |
| REL05-BP06 | Implemented | - |
| REL05-BP07 | Partially Implemented | Low |
| REL06-BP01 | Partially Implemented | Medium |
| REL06-BP02 | Partially Implemented | Low |
| REL06-BP03 | Not Implemented | Medium |
| REL06-BP04 | Not Implemented | Low |
| REL06-BP05 | Partially Implemented | Low |
| REL06-BP06 | Cannot Determine | - |
| REL06-BP07 | Partially Implemented | Medium |
| REL07-BP01 | Partially Implemented | Medium |
| REL07-BP02 | Partially Implemented | Medium |
| REL07-BP03 | Implemented | - |
| REL07-BP04 | Not Implemented | Low |
| REL08-BP01 | Partially Implemented | Low |
| REL08-BP02 | Partially Implemented | Medium |
| REL08-BP03 | Not Implemented | Low |
| REL08-BP04 | Partially Implemented | Low |
| REL08-BP05 | Partially Implemented | Medium |
| REL09-BP01 | Partially Implemented | Low |
| REL09-BP02 | Not Applicable | - |
| REL09-BP03 | Not Implemented | Low |
| REL09-BP04 | Not Applicable | - |
| REL09-BP05 | Cannot Determine | - |
| REL10-BP01 | Implemented | - |
| REL10-BP02 | Not Applicable | - |
| REL10-BP03 | Partially Implemented | Medium |
| REL11-BP01 | Not Implemented | Medium |
| REL11-BP02 | Partially Implemented | Low |
| REL11-BP03 | Implemented | - |
| REL11-BP04 | Not Applicable | - |
| REL11-BP05 | Implemented | - |
| REL11-BP06 | Not Implemented | Medium |
| REL11-BP07 | Not Implemented | Low |
| REL12-BP01 | Not Implemented | Medium |
| REL12-BP02 | Cannot Determine | - |
| REL12-BP03 | Not Implemented | Low |
| REL12-BP04 | Not Implemented | Low |
| REL12-BP05 | Cannot Determine | - |
| REL13-BP01 | Not Implemented | Low |
| REL13-BP02 | Not Implemented | Low |
| REL13-BP03 | Not Implemented | Low |
| REL13-BP04 | Not Applicable | - |
| REL13-BP05 | Partially Implemented | Low |

**Performance efficiency (26)**
| BP ID | Status | Risk |
| --- | --- | --- |
| PERF01-BP01 | Not Implemented | Low |
| PERF01-BP02 | Partially Implemented | Low |
| PERF01-BP03 | Not Implemented | Low |
| PERF01-BP04 | Not Implemented | Medium |
| PERF02-BP01 | Implemented | - |
| PERF02-BP02 | Partially Implemented | Medium |
| PERF02-BP03 | Partially Implemented | Low |
| PERF02-BP04 | Implemented | - |
| PERF02-BP05 | Not Applicable | - |
| PERF03-BP01 | Implemented | - |
| PERF03-BP02 | Partially Implemented | Low |
| PERF03-BP03 | Partially Implemented | Medium |
| PERF03-BP04 | Implemented | - |
| PERF03-BP05 | Implemented | - |
| PERF04-BP01 | Partially Implemented | Low |
| PERF04-BP02 | Partially Implemented | Low |
| PERF04-BP03 | Not Applicable | - |
| PERF04-BP04 | Not Applicable | - |
| PERF04-BP05 | Implemented | - |
| PERF04-BP06 | Partially Implemented | Low |
| PERF04-BP07 | Not Implemented | Low |
| PERF05-BP01 | Partially Implemented | Medium |
| PERF05-BP02 | Not Implemented | Low |
| PERF05-BP03 | Not Implemented | Low |
| PERF05-BP04 | Partially Implemented | Low |
| PERF05-BP05 | Cannot Determine | - |

**Cost optimization (33)**
| BP ID | Status | Risk |
| --- | --- | --- |
| COST01-BP01 | Partially Implemented | Low |
| COST01-BP02 | Cannot Determine | - |
| COST01-BP03 | Partially Implemented | Low |
| COST01-BP04 | Cannot Determine | - |
| COST02-BP01 | Not Implemented | Low |
| COST02-BP02 | Cannot Determine | - |
| COST02-BP03 | Partially Implemented | Low |
| COST03-BP01 | Partially Implemented | Low |
| COST03-BP02 | Implemented | - |
| COST03-BP03 | Partially Implemented | Low |
| COST04-BP01 | Partially Implemented | Low |
| COST04-BP02 | Not Implemented | Low |
| COST04-BP03 | Partially Implemented | Low |
| COST05-BP01 | Partially Implemented | Low |
| COST05-BP02 | Partially Implemented | Low |
| COST05-BP03 | Partially Implemented | Low |
| COST05-BP04 | Implemented | - |
| COST05-BP05 | Implemented | - |
| COST05-BP06 | Not Implemented | Low |
| COST06-BP01 | Not Implemented | Low |
| COST06-BP02 | Partially Implemented | Low |
| COST06-BP03 | Implemented | - |
| COST06-BP04 | Not Applicable | - |
| COST07-BP01 | Implemented | - |
| COST07-BP02 | Partially Implemented | Low |
| COST07-BP03 | Not Applicable | - |
| COST08-BP01 | Cannot Determine | - |
| COST08-BP02 | Partially Implemented | Low |
| COST08-BP03 | Implemented | - |
| COST09-BP01 | Not Implemented | Low |
| COST09-BP02 | Cannot Determine | - |
| COST10-BP01 | Partially Implemented | Low |
| COST10-BP02 | Cannot Determine | - |

**Sustainability (14)**
| BP ID | Status | Risk |
| --- | --- | --- |
| SUS01-BP01 | Cannot Determine | - |
| SUS01-BP02 | Not Implemented | Low |
| SUS01-BP03 | Not Implemented | Low |
| SUS02-BP01 | Implemented | - |
| SUS02-BP02 | Not Applicable | - |
| SUS02-BP03 | Implemented | - |
| SUS02-BP04 | Not Applicable | - |
| SUS03-BP01 | Partially Implemented | Low |
| SUS03-BP02 | Partially Implemented | Low |
| SUS03-BP03 | Implemented | - |
| SUS03-BP04 | Not Implemented | Low |
| SUS04-BP01 | Implemented | - |
| SUS04-BP02 | Partially Implemented | Low |
| SUS04-BP03 | Implemented | - |

Evidence ledger: `<local>/liability-lens-review-export/aws-well-architected-review-ledger/` (69 shard files, `spot-check.md`)

## Critical and High Risk Findings
No Critical findings. One High finding:

### F01 — High — Security: No per-user identity; one shared access code protects a public Function URL
- **Description**: Every end user signs in with the same access code, compared in the proxy (`infra/web/proxy/index.mjs:65-68`). The Function URL that serves `/api/*` has `AuthType NONE` and an open invoke permission (`infra/web/template.yaml:217-238`), so the code is the only gate to Bedrock-backed chat, presigned upload links and reminder scheduling. One leaked code admits everyone and cannot be revoked for one person. The generated code is 8 random bytes (`scripts/deploy_web.sh:15`).
- **Quoted BP text**: SEC02-BP04 — "Your workloads authenticate users against one identity provider that serves as the source of truth." SEC09-BP03 anti-pattern — "Teams reuse the same authentication credentials across multiple users or entities."
- **Evidence**: `infra/web/proxy/index.mjs:66`; `infra/web/template.yaml:217-238`; machine paths are sound (`agentcore/agentcore.json:424` AWS_IAM Gateway, per-function roles at `infra/web/template.yaml:71,152`).
- **Impact assessment**: Impact Moderate, Likelihood High → High. Per-session, daily, session and upload caps (30 / 150 / 80 / 20, `infra/web/template.yaml:137-140`) limit the cost and blast radius, which is why this is not Critical.
- **Recommendation**: Now: issue a separate revocable code per tester and rotate the shared one. Target: a Cognito user pool (passwordless or social sign-in) with token validation in the proxy, and the Function URL restricted to CloudFront (see F03).
- **Effort**: Interim, 1 day; target, 2-3 weeks.
- **AWS services**: Amazon Cognito, Amazon CloudFront (origin access control for Lambda URLs), AWS Secrets Manager.
- **Cites**: SEC02-BP04 (High gap row), SEC02-BP01, SEC09-BP03.

## Medium Risk Findings
**F02 — Security — Access code kept as a plaintext Lambda environment variable and never rotated.** Quote, SEC02-BP03: "Your remaining long-term secrets are stored encrypted and rotated automatically." Evidence: `infra/web/template.yaml:136`; `scripts/deploy_web.sh:14-18` (generated once, never rotated). Impact Moderate, Likelihood Medium. Move it to Secrets Manager read at runtime and rotate per deploy. Cites SEC02-BP03, SEC02-BP05, FND02-BP08, FND05-BP11.

**F03 — Security/Reliability — The public edge can be bypassed and has no inspection or per-client limit.** Quote, SEC05-BP03: "You inspect and authorize traffic that crosses between your network layers." Evidence: Function URL open to any caller (`infra/web/template.yaml:217-238`), no WAF resource, no reserved concurrency (`:130`), no per-IP limit (`infra/web/proxy/index.mjs:19-25`). Impact Moderate, Likelihood Medium. Add an origin-verify header or Lambda OAC, a WAF rate-based rule on `/api/*` and reserved concurrency on the proxy, extract and drafts Lambdas. Cites SEC05-BP01, SEC05-BP02, SEC05-BP03, REL02-BP01, REL05-BP02, REL10-BP03.

**F04 — Operations/Reliability/Performance — No alarms, dashboards or notifications.** Quote, REL11-BP01 anti-pattern: "Teams run workloads without alarms, so problems surface only when customers complain." Evidence: no `AWS::CloudWatch::Alarm`, dashboard or SNS topic in `infra/web/template.yaml`, `infra/extract/template.yaml` or `agentcore/`; reminder failures notify no one (`infra/web/template.yaml:175-179`). Impact Moderate, Likelihood Medium. Alarm on Lambda Errors, Throttles and Duration, CloudFront 5xx, DynamoDB throttles and Bedrock throttles, send to an SNS email topic, add one dashboard and a few EMF KPIs. Cites OPS01-BP01, OPS01-BP03, OPS02-BP01, OPS06-BP01, SEC04-BP02, REL06-BP01, REL06-BP03, REL07-BP02, REL11-BP01, REL11-BP06, PERF01-BP04, PERF02-BP02, PERF03-BP03, PERF05-BP01.

**F05 — Operations/Reliability — No end-to-end distributed tracing.** Quote, OPS01-BP04: "You can follow any request end to end across every service that handles it." Evidence: only an OTEL content-capture flag in `agentcore/agentcore.json:14-19`; no tracing on the proxy, tool or container Lambdas. Impact Moderate, Likelihood Medium. Turn on active tracing for the four Lambdas and use AgentCore observability. Cites OPS01-BP04, REL06-BP07.

**F06 — Security — No access logging on CloudFront or S3.** Quote, SEC04-BP01: "Your workload emits logs from every component that supports them, across the infrastructure and application layers." Evidence: only Lambda log groups exist (`infra/web/template.yaml:115-118`, `infra/extract/template.yaml:77-80`). Impact Moderate, Likelihood Medium. Enable CloudFront standard logging and S3 data events or access logs to a locked-down bucket with short expiry, plus CloudTrail. Cites SEC04-BP01.

**F07 — Operations/Security/Reliability — No CI/CD pipeline; tests do not gate deploys.** Quote, OPS03-BP01: "Your code, infrastructure definitions, and configuration all live in version control, and every change traces to an author and a review." Evidence: `README.md:75` "There is no pipeline"; `scripts/deploy_web.sh:41-47` never runs the tests. Impact Moderate, Likelihood Medium. Add CI (GitHub Actions with OIDC or CodePipeline) running pytest, `node --test`, cfn-lint and CloudFormation Guard, then the deploy scripts, with Lambda aliases and a canary shift. Cites OPS03-BP01, OPS03-BP02, OPS04-BP01, SEC01-BP05, SEC05-BP04, SEC11-BP03, SEC11-BP07, REL07-BP01, REL08-BP02, REL08-BP05.

**F08 — Security/Operations — The OCR container image and its dependencies float and are patched by hand.** Quote, OPS04-BP03: "You pin third-party library versions explicitly in your code and build configuration, and you manage updates to them as tracked work in your backlog rather than accepting them implicitly." Evidence: `infra/extract/Dockerfile:4-11` (base by tag, unpinned `pip install`); only `scanOnPush` (`scripts/deploy_extract.sh:16`); no signing. The image parses untrusted uploads. Impact Moderate, Likelihood Medium. Pin the base digest and versions with hashes, enable Amazon Inspector for ECR and Lambda, rebuild on a schedule, and consider ECR image signing. Cites OPS03-BP05, OPS04-BP03, SEC01-BP03, SEC06-BP01, SEC06-BP02, SEC06-BP04, SEC06-BP05, SEC11-BP06, FND04-BP04, FND05-BP08.

**F09 — Security — Data is not classified, upload CORS allows any origin, and data-protection controls are not automated.** Quote, SEC07-BP01: "You have documented the types of data in your workload and the sensitivity level of each." Evidence: CORS `AllowedOrigins: ["*"]` (`infra/extract/template.yaml:23-28`); SSE-S3 only, no versioning, Config rules or Guard checks; redaction before the model is a strength (`app/agent/main.py:97-111`). Impact Moderate, Likelihood Low. Write a short data inventory, tag resources, limit CORS to the CloudFront domain, add Config rules. Cites SEC07-BP01, SEC07-BP02, SEC08-BP03, SEC08-BP04.

**F10 — Security — The default CloudFront certificate leaves a legacy TLS floor.** Quote, SEC09-BP02 anti-pattern: "Teams use deprecated versions of SSL, TLS, or cipher suite components." Evidence: no `ViewerCertificate` or `MinimumProtocolVersion` (`infra/web/template.yaml:265-297`); HTTPS redirect is in place (`:286,293`). Impact Moderate, Likelihood Low. Attach an ACM certificate on a custom domain and set `TLSv1.2_2021`. Cites SEC09-BP02.

**F11 — Security/Operations/Reliability — No incident response plan, playbooks or operational readiness review.** Quote, SEC10-BP02: "You have a documented plan that defines roles, responsibilities, and a RACI model for security events." Evidence: no incident, playbook or security-contact document in the repo; `docs/` holds only the architecture diagram and RBI notes. Impact Moderate, Likelihood Medium. Add an incident-response page (owner, severity, how to rotate the code and disable the Function URL, applicable breach-notification duties), three short playbooks and an operational readiness checklist. Cites SEC10-BP02, SEC10-BP03, REL12-BP01, OPS05-BP04.

**F12 — Security — No threat model, control objectives or secure-coding standard.** Quote, SEC01-BP06: "You maintain a current register of potential threats to your workload and their mitigations." Evidence: none in `docs/`; the safety rules in `app/agent/main.py:16-84` are product rules, not a threat model. Impact Moderate, Likelihood Medium. Build a short threat model (access code, public `/api`, uploads, prompt injection, personal data), list control objectives, and add ruff, bandit and an eslint security plugin to the pre-commit hook. Cites SEC01-BP06, SEC01-BP02, SEC11-BP02.

**F13 — Reliability — SDK clients use default timeouts and retries.** Quote, REL05-BP05: "Your service dependency calls have explicit connection and request timeouts based on measured, normal completion times." Evidence: default clients at `infra/web/proxy/index.mjs:28-30` and `infra/web/proxy/reminders.mjs:125-127`; Lambda timeouts are explicit. Impact Moderate, Likelihood Medium. Set explicit request timeouts and `maxAttempts` and add a timeout test to `proxy.test.mjs`. Cites REL05-BP05.

## Low Risk Findings
Each row also references ledger rows (the BPs listed).

| ID | Pillar | Title | Recommendation |
| --- | --- | --- | --- |
| F14 | Operations/Reliability | Runbooks, playbooks, event automation and improvement loop are missing (OPS05-BP01, OPS05-BP02, OPS06-BP02, OPS07-BP02, OPS07-BP03, REL08-BP01, REL05-BP07) | Add a `docs/runbooks/` folder (deploy, rollback, code rotation, teardown) and a documented kill switch for the usage caps |
| F15 | Reliability/Performance | No load, resilience or degraded-path tests (OPS04-BP02, REL05-BP01, REL05-BP03, REL07-BP04, REL08-BP03, REL12-BP03, REL12-BP04, PERF03-BP02, PERF05-BP02) | Run one burst test at the capped limits and a few Bedrock/DynamoDB failure tests; defer chaos tooling |
| F16 | Reliability | Reminder schedules have no dead-letter queue, so failed sends are dropped after two retries (REL05-BP04) | Add an SQS dead-letter target to the Scheduler schedules and alarm on its depth |
| F17 | Performance/Sustainability | No documented performance requirements, KPIs, ADRs or update cadence (PERF01-BP01, PERF01-BP02, PERF01-BP03, PERF02-BP03, PERF04-BP01, PERF04-BP02, PERF04-BP06, PERF04-BP07, PERF05-BP03, PERF05-BP04) | Record latency targets and key design decisions; measure from India; right-size the 2048 MB OCR function |
| F18 | Reliability | No RTO/RPO, backup or recovery plan (REL09-BP01, REL09-BP03, REL11-BP02, REL11-BP07, REL13-BP01, REL13-BP02, REL13-BP03, REL13-BP05) | Write one-line RTO/RPO and an availability target; enable DynamoDB PITR on the table that holds reminder records |
| F19 | Reliability | Service quotas are not tracked (REL01-BP01, REL01-BP03, REL01-BP04, REL01-BP05) | List Bedrock, Lambda and SES quotas against the caps and alarm on usage |
| F20 | Operations/Reliability | Observability follow-through is missing: canaries, log metrics, saved queries, KPI review (OPS01-BP02, OPS02-BP02, OPS02-BP04, OPS02-BP05, REL06-BP02, REL06-BP04, REL06-BP05) | Add one Synthetics canary, a few metric filters and saved Logs Insights queries |
| F21 | Cost/Cloud Foundations | No resource tags; script-created ECR repo and artifacts bucket sit outside IaC and have no lifecycle rule (COST02-BP01, COST02-BP03, COST03-BP01, COST03-BP03, FND04-BP01) | Add stack tags, bring the two resources into a template with an expiry rule |
| F22 | Cost | Cost governance is informal: no budget alert, data-transfer or pricing analysis (COST01-BP01, COST01-BP03, COST04-BP01, COST04-BP02, COST04-BP03, COST05-BP01, COST05-BP02, COST05-BP03, COST05-BP06, COST06-BP01, COST06-BP02, COST07-BP02, COST08-BP02, COST09-BP01, COST10-BP01) | Add an AWS Budgets alert and note the monthly cost drivers |
| F23 | Sustainability | Usage efficiency is not measured (SUS01-BP02, SUS01-BP03, SUS03-BP01, SUS03-BP02, SUS03-BP04, SUS04-BP02) | Track Lambda duration and memory per request; downscale screenshots before upload |
| F24 | Security | Data-handling follow-ups: log data protection, unified retention policy, key-use monitoring (SEC07-BP03, SEC07-BP04, SEC08-BP01, SEC08-BP02) | Align the 1-day, 7-day and 3-day windows in one policy; add a Logs data protection policy |
| F25 | Security/Cloud Foundations | Least-privilege review and Access Analyzer are not set up (SEC03-BP01, SEC03-BP03, FND02-BP05, FND05-BP01) | Enable IAM Access Analyzer and review the five Lambda roles each quarter |
| F26 | Reliability | No machine-readable contract or versioning for the `/api/*` proxy; idempotency not documented (REL03-BP03, REL04-BP01, REL04-BP04) | Publish a JSON Schema for the request shapes and test against it |
| F27 | Operations/Reliability | Deploy hygiene: no traffic-shifting, no drift detection, no code-quality gate (OPS03-BP03, OPS03-BP04, REL08-BP04) | Add ruff to pre-commit and run CloudFormation drift detection monthly |

## Cross-Pillar Trade-offs
1. **Security vs cost and operations.** A WAF rate rule (SEC05-BP03), CloudFront and S3 logging (SEC04-BP01) and a canary (OPS01-BP02) add recurring cost and stored client data to a demo whose strong point is a tight bill. COST08-BP02 states the aim: "Your workload runs on capacity sized closer to average demand than to peak demand." Resolution: start with one rate-based rule, short-expiry logs and an AWS Budgets alert, and add the rest when real users arrive.
2. **Privacy and retention vs investigation.** Short expiry on every store (SUS04-BP01: "You maintain a lean data environment that stores only valuable, actively used data and uses storage resources efficiently.") conflicts with REL12-BP01's anti-pattern, "Data is retained for too short a period, which prevents historical analysis." Resolution: keep case data at one day, keep the personal-data-free proxy and tool logs longer (30 days), and never log case content.
3. **Fault isolation vs availability for real users.** Reserved concurrency (REL10-BP03: "Your workload runs as multiple independent cells, each serving a subset of requests.") stops a flood on the proxy from starving OCR and drafts, but a limit set too low throttles legitimate sessions. Resolution: set limits just above the peak the caps allow and alarm on throttles (F04).
4. **Single-Region simplicity vs resilience and latency.** One Region (us-east-1) is cheapest and simplest and fits a standard-criticality demo, but users are in India (PERF04-BP02) and no recovery objective is written (REL11-BP02: "When one resource fails, healthy resources keep serving requests."). Resolution: record RTO/RPO and the decision, measure latency from India, and revisit multi-Region only if availability targets justify it.

## Prioritize Improvements — Eisenhower Matrix

Not all findings should be addressed at once. Focus on the few that carry the most business impact and are easiest to implement, then iterate. Importance reflects the sensitivity of the case data and the public edge; effort is time, complexity and headcount for one developer.

```
        HIGH IMPORTANCE
             │
   ┌─────────┼─────────┐
   │  DO     │  PLAN   │
   │  FIRST  │         │
   │         │         │
───┼─────────┼─────────┼───
   │         │         │
   │DELEGATE │  DEFER  │
   │         │         │
   └─────────┼─────────┘
             │
        LOW IMPORTANCE
   LOW EFFORT    HIGH EFFORT
```

| Quadrant | Action | Findings |
| ---------- | -------- | ---------- |
| **Do First** (High Importance, Low Effort) | Implement immediately | F02, F03, F04, F06, F08 |
| **Plan** (High Importance, High Effort) | Schedule in roadmap, break into phases | F01, F07, F09, F10, F11, F12 |
| **Delegate** (Low Importance, Low Effort) | Batch together, assign to available team member | F05, F13, F14, F16, F17, F18, F19, F20, F21, F24, F25, F26, F27 |
| **Defer** (Low Importance, High Effort) | Revisit in next iteration | F15, F22, F23 |

### Solution Characteristics
- **Simple over complex**: every Do First item is a change to the two existing CloudFormation templates or deploy scripts, with no new service to operate.
- **Two-way door decisions**: Cognito (F01) and a custom domain (F10) can be added behind the same CloudFront distribution without changing the agent or tool Lambdas.
- **Pattern-based**: alarms, WAF rules, tags and Config rules are written once in the templates and reused for a second stack or the "reuse this pattern" use cases the README describes.
- **Owner**: the workload owner (the repository maintainer) unless a delegate is named below.

## Prioritized Remediation Plan

### Quick Wins (< 1 week) — "Do First" quadrant
| Finding | Action | SMART Goal | Owner Suggestion | Effort |
| --------- | -------- | ----------- | ----------------- | -------- |
| F02 | Move the access code out of the Lambda environment into Secrets Manager read at runtime; generate a new value per deploy | Within 3 working days: no `ACCESS_CODE` in `infra/web/template.yaml`; code rotated on each `deploy_web.sh` run | Workload owner | 0.5-1 day |
| F03 | Add an origin-verify header (or Lambda OAC) so only CloudFront can invoke the Function URL; add a WAF rate-based rule on `/api/*`; set reserved concurrency on proxy, extract and drafts | Within 1 week: direct Function URL calls without the header return 403; one WAF rule in count then block mode; three Lambdas have reserved concurrency | Workload owner | 2-3 days |
| F04 | Add CloudWatch alarms (Lambda Errors, Throttles, Duration near timeout; CloudFront 5xx; DynamoDB throttles; Bedrock throttles) to an SNS email topic, plus one dashboard | Within 1 week: at least 8 alarms and 1 dashboard defined in `infra/web/template.yaml`; a test alarm reaches the owner's inbox | Workload owner | 1-2 days |
| F06 | Enable CloudFront standard logging and S3 data events or access logs to a locked-down, short-expiry log bucket | Within 1 week: both log sources enabled with a 30-day expiry; no case content in the logs | Workload owner | 1 day |
| F08 | Pin the base image digest and pip versions with hashes; enable Amazon Inspector for ECR and Lambda | Within 1 week: Dockerfile pins every input; Inspector findings visible for the extract image | Workload owner | 1 day |

### Foundation (1-4 weeks) — "Plan" quadrant
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| F07 | Add CI/CD with tests, cfn-lint, CloudFormation Guard, deploy and Lambda canary | 1) Put the repo in hosted version control; 2) run tests and linters on every push; 3) deploy from the pipeline with OIDC role; 4) add aliases and canary | 1-2 weeks | Hosted repository; deploy role |
| F09 | Write a data inventory, tag resources, limit upload CORS to the CloudFront domain, add Config rules | 1) Inventory and tags; 2) CORS fix; 3) Config rules and optional customer-managed key | 1 week | F07 for Guard checks |
| F11 | Add incident-response plan, three playbooks and an operational readiness checklist | 1) One-page plan; 2) playbooks for code leak, endpoint abuse, data exposure; 3) tabletop walkthrough | 1 week | F02, F04 (so playbooks name real alarms) |
| F12 | Build a short threat model, list control objectives, add secure-coding checks to pre-commit | 1) Data flow diagram and threats; 2) control list; 3) ruff, bandit and eslint security plugin | 1 week | None |

### Strategic (1-3 months) — "Plan" quadrant (complex)
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| F01 | Replace the shared access code with per-user sign-in | 1) Interim: per-tester revocable codes; 2) Cognito user pool and token check in the proxy; 3) Function URL restricted to CloudFront with IAM auth; 4) retire the shared code | 2-3 weeks of work, scheduled within 1-2 months | F02, F03 |
| F10 | Attach an ACM certificate on a custom domain and set `TLSv1.2_2021` | 1) Register or reuse a domain; 2) ACM certificate; 3) update the distribution | 3-5 days plus domain lead time | A domain name |

### Delegate (batch & assign) — "Delegate" quadrant
| Finding | Action | Owner Suggestion | Effort |
| --------- | -------- | ----------------- | -------- |
| F05 | Turn on active tracing for the four Lambdas | Any developer | 0.5 day |
| F13 | Set explicit SDK timeouts and `maxAttempts`; add a timeout test | Any developer | 0.5 day |
| F14, F16, F26, F27 | Runbooks and kill switch, reminder dead-letter queue, JSON Schema for `/api/*`, ruff and drift check | Any developer | 2-3 days in total |
| F17, F18, F19, F20 | Performance targets and ADRs, RTO/RPO and DynamoDB PITR, quota list, canary and saved queries | Workload owner | 3-4 days in total |
| F21, F24, F25 | Stack tags and script-created resources into IaC, retention policy, Access Analyzer | Any developer | 2 days in total |

### Deferred — Revisit Next Iteration
- **F15 (load, resilience and degraded-path tests)**: worth one burst test, but a full test programme is high effort for a capped, short-lived demo; revisit before any public launch.
- **F22 (formal cost governance)**: usage caps already bound spend; an AWS Budgets alert is enough until usage grows.
- **F23 (sustainability measurement)**: the design is already scale-to-zero with short data lifetimes; add measurement when cost reporting exists.

## Next Steps
1. Move the access code into Secrets Manager and rotate it (F02) — this week.
2. Add an origin-verify header, a WAF rate rule and reserved concurrency on the Function URL path (F03).
3. Define alarms, an SNS email topic and one dashboard in `infra/web/template.yaml` (F04), and enable CloudFront and S3 access logging (F06).
4. Pin the OCR image inputs and enable Amazon Inspector (F08).
5. Issue per-tester revocable access codes now, and schedule the Cognito move (F01).

