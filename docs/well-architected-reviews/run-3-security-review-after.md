> **Run 3: Security pillar, after the fix and the secure defaults.** Output of the Agent Toolkit `aws-well-architected-review` skill, published unedited except that local file paths were replaced with `<local>/`. The "CONFIDENTIAL" label below is the skill's own default.

# Well-Architected Review: Liability Lens

> **Classification: CONFIDENTIAL** — This report contains sensitive infrastructure details and unremediated security findings. Restrict distribution to authorized personnel. Do not post to broadly visible channels or ticketing systems without explicit approval.

## Coverage Audit
- Review status: COMPLETE — 52 of 52 in-scope BPs read in full, self-checked and spot-checked
- Run: 20261130T024435Z-q7m2, started 2026-11-30T02:44:35Z — every count in this audit covers this run id only
- Review Integrity: no embedded instructions found
- Review mode: pillar-scoped (units: security; 52 of 261 framework BPs)
- Cloud Foundations: not in scope (pillar-scoped review that did not name Cloud Foundations)
- BP pages read: 52 / 52 in scope
- Unreadable BP pages (page_unreadable): none (cap 3; user-accepted degraded run: no)
- Read proof (agent-checked, not machine-verified): 52 rows with end_index == total_length and truncated false copied from the tool response, and two verbatim quotes (opening and tail) · retrieval_method: mcp_read 52, web_fetch 0
- Read proof unverified (a check still failed after one re-read; the status was judged from the page as read): none
- Spot-check: 10 pages re-read (fixed sample: the first BP of 10 shards, `S01` and 9 evenly spaced ones; no web_fetch or page_unreadable rows existed), 10 passed, 0 shards redone; it confirms the sampled quotes are on the page, not every row (agent-checked by the reviewing agent; the sample is fixed by the shard plan and known in advance). Three out-of-sample opening quotes shorter than 80 characters (SEC08-BP02, SEC06-BP05, SEC07-BP04) were replaced with other verbatim desired-outcome items before the report; statuses unchanged
- Framework version source: live AWS Well-Architected Framework index `https://docs.aws.amazon.com/wellarchitected/latest/framework/toc-contents.json`, retrieved 2026-11-30T02:44:35Z, retrieval_method mcp_toc_index; manifest self-check valid
- Units, Capabilities, Best practices: framework 7 units / 57 capabilities / 261 BPs; in scope: Security, 11 capabilities, 52 BPs
- Status distribution (Security): Implemented 9 · Partially Implemented 24 · Not Implemented 3 · Not Applicable 4 · Cannot Determine 12
- Evidence ledger: `<local>/liability-lens-review-export-after2/aws-well-architected-review-ledger/` — 13 shard files, 52 rows (one per in-scope BP: URL, retrieval_method, read proof, verbatim opening and tail quotes, status, evidence), spot-check.md

## Executive Summary
- **Date**: 2026-11-30
- **Workload**: Liability Lens — AI case assistant for Indian bank-fraud victims (RBI liability rules); public demo behind a shared access code in us-east-1. It handles sensitive personal and financial data: screenshots of bank SMS and UPI messages, transaction facts, and email addresses for reminders.
- **Business Criticality**: standard (public demo; it handles victims' personal financial data, so data-protection gaps still matter)
- **Lens Applied**: General
- **Packages Analyzed**: `infra/web/` (CloudFormation, proxy Lambda), `infra/extract/` (CloudFormation, Tesseract image, Lambdas), `agentcore/` (AgentCore runtime, memory, gateway config, CDK), `app/` (Strands agent, tools), `src/liability_lens/`, `web/`, `scripts/`, `tests/`, `README.md`
- **Capabilities Assessed**: 11/11 (Security)
- **Findings**: 0 Critical, 0 High, 10 Medium, 11 Low
- **Overall Maturity**: 3 — strong preventive data controls (least-privilege roles, encryption, short retention, redaction, WAF, origin lock), but weak detective controls, supply-chain controls and release process, and no visible incident response (scored on Security only; Cloud Foundations is not included)

The data path is well built. Every store is encrypted and deliberately short-lived: S3 objects expire after 1 day, DynamoDB items use TTL, and agent memory expires after 7 days. Secrets the user types are redacted before they reach the model. Each component runs under its own prefix-scoped IAM role, and the public edge is CloudFront with WAF and security headers. The gaps are around that core:

- Nobody would see an attack: there is no CloudTrail trail, no WAF or edge logging, and no alarms.
- End users share one long-lived, single-factor access code. That code and the origin secret sit in plain Lambda environment variables and are never rotated.
- Releases are run by hand from a laptop, with no automated security testing, dependency pinning or signing on the image that parses untrusted uploads.

Incident response, threat modelling and team practices are not visible in the repository (12 Cannot Determine rows). They need a short maintainer interview.

## Architecture Overview
```plantuml
@startuml
title Liability Lens (us-east-1) - security view
actor "Fraud victim / helper\n(browser)" as user
rectangle "Internet trust boundary" {
  node "CloudFront\n(default cert, HSTS/CSP headers)" as cf
  node "AWS WAF\n(rate limit /api/*, IP reputation)" as waf
}
rectangle "AWS account (single, no VPC)" {
  storage "S3 site bucket\n(SSE-S3, BPA, OAC)" as site
  node "Lambda Function URL\nAuthType NONE + X-Origin-Verify" as url
  component "Proxy Lambda (Node 22)\naccess code, session tokens, caps\nACCESS_CODE/ORIGIN_SECRET in env" as proxy
  database "DynamoDB Sessions\n(sessions, caps, reminder emails; TTL)" as ddb
  storage "S3 case bucket\n(SSE-S3, BPA, TLS-only,\n1-day expiry; screenshots, PDFs)" as case
  component "AgentCore Runtime\n(Strands agent, redaction)" as rt
  component "AgentCore Memory\n(7-day short-term)" as mem
  cloud "Amazon Bedrock\nClaude Sonnet 4.6" as br
  component "AgentCore Gateway\n(AWS_IAM authorizer)" as gw
  component "Case tools Lambda" as tools
  component "Extract Lambda\n(Tesseract image)" as ext
  component "Drafts Lambda\n(same image)" as drafts
  component "EventBridge Scheduler" as sch
  component "Reminder Lambda" as rem
  cloud "Amazon SES (sandbox)" as ses
}
actor "Developer laptop\n(manual deploy scripts, .env.local)" as dev
user --> cf : HTTPS
cf --> waf
cf --> site : OAC SigV4
cf --> url : HTTPS + origin secret header (/api/*)
url --> proxy
proxy --> ddb
proxy --> case : presigned POST URL (5 min)
user --> case : direct upload (presigned POST), presigned GET (1 h)
proxy --> rt : InvokeAgentRuntime (IAM)
rt --> br : IAM
rt --> mem
rt --> gw : SigV4
gw --> tools
gw --> ext
gw --> drafts
ext --> case : GetObject uploads/*
drafts --> case : Put/Get drafts/*
proxy --> sch : CreateSchedule
sch --> rem : invoke (SchedulerRole)
rem --> ses
proxy --> ses
dev --> proxy : CloudFormation / AgentCore CLI deploy
@enduml
```

The workload is fully serverless and runs in a single account without a VPC.

- **Static site.** CloudFront serves it from S3 through Origin Access Control.
- **API path.** CloudFront, protected by WAF, forwards `/api/*` to a Lambda Function URL with `AuthType NONE`. The proxy Lambda behind it accepts only requests that carry a secret origin header.
- **Proxy duties.** It checks the shared access code, issues random 6-hour session tokens stored in DynamoDB, enforces per-session caps, and hands out 5-minute presigned POST URLs scoped to each session's prefix.
- **Agent.** The proxy invokes the AgentCore Runtime agent with IAM. The agent redacts secrets, calls Bedrock, and reaches three tool Lambdas through an AgentCore Gateway with the AWS_IAM authorizer: case tools, Tesseract extract and drafts.
- **Case data.** Screenshots and PDF drafts live in a TLS-only, encrypted case bucket that expires objects after 1 day.
- **Reminders.** EventBridge Scheduler triggers a Lambda that sends reminder emails through SES (sandbox).
- **Deployment.** Everything is deployed by hand from a developer laptop.

## Pillar Scorecard
| Pillar | Score (1-5) | Capabilities Assessed | Key Strength | Key Gap |
| -------- | ------------- | ------------------- | -------------- | --------- |
| Security | 3 | 11/11 | Least-privilege per-component IAM roles, encryption plus 1-day/7-day retention, redaction before the model, WAF and origin lock on a managed edge | No security logging, alarms or threat detection; shared static access code and unrotated secrets in env vars; manual, unsigned, untested releases |

## Per-Question Assessment
| ID | Capability | Status | Risk | Key Evidence |
| ---- | ------------ | -------- | ------ | -------------- |
| SEC01 | Securely operate your workload | Partially Implemented | Low | I 1 · PI 2 · CD 4; worst SEC01-BP03 |
| SEC02 | Identity management | Partially Implemented | Medium | I 1 · PI 4; worst SEC02-BP01 |
| SEC03 | Permissions management | Partially Implemented | Medium | PI 2 · NA 3; worst SEC03-BP03 |
| SEC04 | Detection | Partially Implemented | Medium | PI 1 · NI 1; worst SEC04-BP02 |
| SEC05 | Protecting networks | Partially Implemented | Medium | I 1 · PI 3; worst SEC05-BP04 |
| SEC06 | Protecting compute | Partially Implemented | Medium | I 1 · PI 3 · NI 1; worst SEC06-BP04 |
| SEC07 | Data classification | Partially Implemented | Medium | I 1 · PI 3; worst SEC07-BP01 |
| SEC08 | Protecting data at rest | Partially Implemented | Medium | I 3 · PI 1; worst SEC08-BP03 |
| SEC09 | Protecting data in transit | Partially Implemented | Medium | I 1 · PI 2; worst SEC09-BP02 |
| SEC10 | Incident response | Cannot Determine | – | CD 5; no IR artefacts in repo |
| SEC11 | Application security | Partially Implemented | Medium | PI 3 · NI 1 · NA 1 · CD 3; worst SEC11-BP07 |

## BP Ledger (compact: every in-scope BP)
| BP ID | Status | Risk |
| ------- | -------- | ------ |
| SEC01-BP01 | Cannot Determine | – |
| SEC01-BP02 | Cannot Determine | – |
| SEC01-BP03 | Partially Implemented | Low |
| SEC01-BP04 | Implemented | – |
| SEC01-BP05 | Partially Implemented | Low |
| SEC01-BP06 | Cannot Determine | – |
| SEC01-BP07 | Cannot Determine | – |
| SEC02-BP01 | Partially Implemented | Medium |
| SEC02-BP02 | Implemented | – |
| SEC02-BP03 | Partially Implemented | Medium |
| SEC02-BP04 | Partially Implemented | Medium |
| SEC02-BP05 | Partially Implemented | Medium |
| SEC03-BP01 | Partially Implemented | Low |
| SEC03-BP02 | Not Applicable | – |
| SEC03-BP03 | Partially Implemented | Medium |
| SEC03-BP04 | Not Applicable | – |
| SEC03-BP05 | Not Applicable | – |
| SEC04-BP01 | Partially Implemented | Medium |
| SEC04-BP02 | Not Implemented | Medium |
| SEC05-BP01 | Implemented | – |
| SEC05-BP02 | Partially Implemented | Low |
| SEC05-BP03 | Partially Implemented | Low |
| SEC05-BP04 | Partially Implemented | Medium |
| SEC06-BP01 | Partially Implemented | Medium |
| SEC06-BP02 | Partially Implemented | Low |
| SEC06-BP03 | Implemented | – |
| SEC06-BP04 | Not Implemented | Medium |
| SEC06-BP05 | Partially Implemented | Low |
| SEC07-BP01 | Partially Implemented | Medium |
| SEC07-BP02 | Partially Implemented | Low |
| SEC07-BP03 | Partially Implemented | Low |
| SEC07-BP04 | Implemented | – |
| SEC08-BP01 | Implemented | – |
| SEC08-BP02 | Implemented | – |
| SEC08-BP03 | Partially Implemented | Medium |
| SEC08-BP04 | Implemented | – |
| SEC09-BP01 | Implemented | – |
| SEC09-BP02 | Partially Implemented | Medium |
| SEC09-BP03 | Partially Implemented | Low |
| SEC10-BP01 | Cannot Determine | – |
| SEC10-BP02 | Cannot Determine | – |
| SEC10-BP03 | Cannot Determine | – |
| SEC10-BP04 | Cannot Determine | – |
| SEC10-BP05 | Cannot Determine | – |
| SEC11-BP01 | Cannot Determine | – |
| SEC11-BP02 | Partially Implemented | Low |
| SEC11-BP03 | Partially Implemented | Medium |
| SEC11-BP04 | Cannot Determine | – |
| SEC11-BP05 | Cannot Determine | – |
| SEC11-BP06 | Partially Implemented | Medium |
| SEC11-BP07 | Not Implemented | Medium |
| SEC11-BP08 | Not Applicable | – |

Evidence ledger: `<local>/liability-lens-review-export-after2/aws-well-architected-review-ledger/` (13 shard files, `spot-check.md`)

## Critical and High Risk Findings
None. No ledger row rated Critical or High. Every gap is Moderate impact: the workload is a standard-criticality demo with short-lived, encrypted, least-privilege data paths. That makes the Medium findings below the ones to close before it holds real victims' data at scale.

## Medium Risk Findings

**F01 — Security · One shared, single-factor access code for every user; no identity provider** (SEC02-BP01, SEC02-BP04)
- **What the BP says:** anti-pattern "Teams rely on single-factor authentication for sensitive operations instead of matching authentication strength to risk."
- **Evidence:** one access code for all users, handed to judges with a `#code=` link (`infra/web/proxy/index.mjs:66-72`, `README.md:34`, `web/app.js:623-626`); custom DynamoDB session-token scheme.
- **Impact Moderate, Likelihood Medium.** A leaked code opens every session-creating path.
- **Fix:** document principals; put Amazon Cognito (per-user or guest identities) in front of `/api/*`.
- **Effort:** Medium.

**F02 — Security · Access code and origin secret in plain Lambda env vars, never rotated** (SEC02-BP03, SEC02-BP05)
- **What the BP says:** anti-pattern "Teams never rotate credentials, so a single instance of unauthorized access remains there indefinitely."
- **Evidence:** `ACCESS_CODE` and `ORIGIN_SECRET` are NoEcho parameters but end up as plain environment variables (`infra/web/template.yaml:16-28,159-160`). They are generated once into `.env.local` and reused on every deploy (`scripts/deploy_web.sh:26-37`).
- **Impact Moderate, Likelihood Medium.**
- **Fix:** move both secrets to Secrets Manager with scheduled rotation, and rotate the access code per event.
- **Effort:** Low.

**F03 — Security · No security logging beyond Lambda app logs; 7-day retention** (SEC04-BP01)
- **What the BP says:** anti-pattern "Teams enable logging on some components but leave others silent, which creates blind spots during investigations."
- **Evidence:** neither template defines a CloudTrail trail, WAF logging, CloudFront logs or S3 access logs. Log groups keep 7 days (`infra/web/template.yaml:137-141`).
- **Impact Moderate, Likelihood Medium.** Misuse of the case bucket or the proxy could not be reconstructed.
- **Fix:** add a CloudTrail trail with S3 data events on the case bucket, WAF logging, and CloudFront logs, all to a locked-down log bucket.
- **Effort:** Low.

**F04 — Security · No security alarms, dashboards or notification path** (SEC04-BP02)
- **What the BP says:** anti-pattern "Organizations skip baseline measurement, so they cannot tell normal activity from an attack."
- **Evidence:** WAF metrics are enabled (`infra/web/template.yaml:300,323,329`), but there is no `AWS::CloudWatch::Alarm`, SNS topic or dashboard in either template or any script.
- **Impact Moderate, Likelihood Medium.**
- **Fix:** add alarms on WAF BlockedRequests, proxy 401/403/5xx metric filters and Lambda errors, sent to an SNS topic.
- **Effort:** Low.

**F05 — Security · Public exposure and case-bucket drift are not monitored** (SEC03-BP03, SEC08-BP03)
- **What the BP says:** anti-pattern "Broad access is discovered only during an incident or audit, not through continuous monitoring."
- **Evidence:** the Function URL is `AuthType NONE`, Principal `*` (`infra/web/template.yaml:242-263`), and the case bucket allows CORS from `*` (`infra/extract/template.yaml:140-145`). There is no Access Analyzer, Config rule or GuardDuty S3 Protection.
- **Impact Moderate, Likelihood Low.**
- **Fix:** enable IAM Access Analyzer (external access), GuardDuty S3 Protection, and Config rules for S3 public access and TLS.
- **Effort:** Low.

**F06 — Security · Manual laptop deploys with no automated security tests or policy gate** (SEC11-BP07, SEC11-BP03, SEC05-BP04)
- **What the BP says:** anti-pattern "Teams deploy software to production manually."
- **Evidence:** "There is no pipeline" (`README.md:75`). The 77 pytest and 15 proxy tests run only by hand, and there is no SAST, SCA or DAST. Environment variables can switch WAF to Count or disable the origin check at deploy time (`scripts/deploy_web.sh:38-41`).
- **Impact Moderate, Likelihood Medium.**
- **Fix:** add a CI workflow with OIDC role credentials that runs the tests, cfn-guard and an SCA/SAST scan, and refuses WafMode=Count or OriginEnforce=false in production.
- **Effort:** Medium.

**F07 — Security · The image that parses untrusted uploads has unpinned dependencies and is scanned only on push** (SEC06-BP01, SEC11-BP06)
- **What the BP says:** anti-pattern "Developers pull dependencies straight from public repositories, tying their ability to build to the availability and integrity of those repositories."
- **Evidence:** `pip install awslambdaric boto3 pillow` is unpinned and the base image is referenced by tag (`infra/extract/Dockerfile:4,9`). The only scanning is ECR basic scan-on-push (`scripts/deploy_extract.sh:15`).
- **Impact Moderate, Likelihood Medium.**
- **Fix:** pin the packages with hashes and the base image by digest; enable Amazon Inspector for ECR and Lambda.
- **Effort:** Low.

**F08 — Security · No code signing** (SEC06-BP04)
- **What the BP says:** anti-pattern "Internally built software, code, and libraries go unsigned, even when used only in the team's own deployments."
- **Evidence:** no `CodeSigningConfig` on any function (`infra/web/template.yaml:143-220`, `infra/extract/template.yaml:199-253`), and the proxy zip is uploaded unsigned (`scripts/deploy_web.sh:56-60`).
- **Impact Moderate, Likelihood Low.**
- **Fix:** sign the proxy zip and the extract image with AWS Signer, and enforce a Lambda CodeSigningConfig.
- **Effort:** Medium (needs F06).

**F09 — Security · The viewer edge still accepts TLS 1.0 and 1.1** (SEC09-BP02)
- **What the BP says:** anti-pattern "Teams use deprecated versions of SSL, TLS, or cipher suite components."
- **Evidence:** the distribution uses the default `*.cloudfront.net` certificate, which fixes the viewer minimum at TLSv1 (`infra/web/template.yaml:331-367`). The artifact bucket has no TLS-only policy (`scripts/deploy_web.sh:41-45`).
- **Impact Moderate, Likelihood Low.**
- **Fix:** move to a custom domain with an ACM certificate and `TLSv1.2_2021`; add a TLS-only policy to the artifact bucket.
- **Effort:** Medium.

**F10 — Security · No written data classification for victims' financial data** (SEC07-BP01)
- **What the BP says:** anti-pattern "Teams operate without a formal data classification policy that defines sensitivity levels and their handling requirements."
- **Evidence:** sensitive data is named only informally (`README.md:48`, `infra/extract/handler.py:334`). There is no classification document and no classification tags on resources.
- **Impact Moderate, Likelihood Low.**
- **Fix:** write a one-page data inventory (data type, sensitivity, store, retention) and tag the buckets and table.
- **Effort:** Low.

## Low Risk Findings
| ID | Pillar | Title | Recommendation |
| ---- | -------- | ------- | ---------------- |
| F11 | Security | SES `identity/*` wildcard in two roles; no unused-access analysis (SEC03-BP01) | Scope SES to the sender identity ARN with a `ses:FromAddress` condition; enable Access Analyzer unused-access findings |
| F12 | Security | Extract Lambda parses untrusted uploads with unrestricted internet egress (SEC05-BP02) | If it needs only S3, attach it to a VPC with an S3 gateway endpoint and no NAT |
| F13 | Security | WAF has no Common or KnownBadInputs managed rule groups (SEC05-BP03) | Add both, scoped to `/api/*`: Count first, then Block |
| F14 | Security | CloudFront-to-proxy authentication is a custom shared header, not SigV4 (SEC09-BP03) | Move the Function URL to `AWS_IAM` with CloudFront OAC for Lambda; keep the header as defense in depth |
| F15 | Security | No written secure-coding standard; good patterns are applied ad hoc (SEC11-BP02) | Add a short SECURITY.md mapping OWASP Top 10 and LLM Top 10 to this stack; check it in CI |
| F16 | Security | Base image pinned by tag only, with no scheduled rebuild (SEC06-BP02) | Pin by digest; rebuild weekly and on base-image CVEs |
| F17 | Security | No GuardDuty Lambda Protection, Security Hub or Config (SEC06-BP05) | Enable GuardDuty (Lambda Protection) and the Security Hub CSPM FSBP standard |
| F18 | Security | No per-type control mapping; no log data-protection policy (SEC07-BP02) | Record the control mapping; add CloudWatch Logs data protection policies |
| F19 | Security | Stores and logs are not scanned for misplaced sensitive data (SEC07-BP03) | Enable CloudWatch Logs masking; consider Macie sampling on the case bucket |
| F20 | Security | No threat-intelligence or advisory subscription for the three dependency manifests (SEC01-BP03) | Subscribe to AWS Security Bulletins and GitHub/OSV advisories; enable Inspector |
| F21 | Security | Templates are deployed without cfn-lint or cfn-guard (SEC01-BP05) | Run cfn-lint and cfn-guard on both templates in the CI workflow from F06 |

## Cross-Pillar Trade-offs
This review covered Security only. Other pillars are referenced, not assessed.

- **T1. Detective controls vs. demo cost (Security vs. Cost Optimization).** The fixes for F03, F04, F05 and F17 add recurring cost: a CloudTrail trail, WAF logs and GuardDuty. SEC04-BP01's outcome asks that "Your workload emits logs from every component that supports them, across the infrastructure and application layers."
  - **Resolution:** enable them with short S3 lifecycles and alarm-only dashboards. For a low-traffic demo the cost is small next to the exposure of financial data.
- **T2. Standard edge authentication vs. client complexity (Security vs. Operational Excellence).** F14 (SEC09-BP03) would replace the custom origin header with `AWS_IAM` plus OAC. POST bodies then need an `x-amz-content-sha256` header from the browser.
  - **Resolution:** keep the constant-time header check for now and plan the OAC switch with the F06 pipeline, so the client change is tested.
- **T3. Privacy-first retention vs. forensics (Security data protection vs. Security detection).** The 1-day object expiry and 7-day log retention match SEC07-BP04, which is Implemented: "You delete data in line with your policy once its classification no longer justifies keeping it." They also limit investigations (F03).
  - **Resolution:** keep case data short-lived. Retain only metadata logs (CloudTrail, WAF), which hold no victim content, for 90 days or more.

## Prioritize Improvements — Eisenhower Matrix

Not all findings should be addressed at once. Focus on a selected number of issues that make the most business impact and are easiest to implement. Then iterate.

Classify each finding by **importance** (business value) and **effort** (time, complexity, headcount):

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

| Quadrant | Action | Findings |
| ---------- | -------- | ---------- |
| **Do First** (High Importance, Low Effort) | Implement immediately | F02, F03, F04, F05, F07, F10 |
| **Plan** (High Importance, High Effort) | Schedule in roadmap, break into phases | F01, F06, F08, F09 |
| **Delegate** (Low Importance, Low Effort) | Batch together, assign to available team member | F11, F13, F15, F16, F17, F18, F19, F20, F21 |
| **Defer** (Low Importance, High Effort) | Revisit in next iteration | F12, F14 |

### Solution Characteristics

For each solution in "Do First" and "Plan":
- **SMART goal**: Specific, Measurable, Achievable, Relevant, Time-bound
- **Owner**: Identify who is responsible
- **Simple over complex**: Choose the simplest solution unless complexity is a non-negotiable requirement
- **Two-way door decisions**: Solutions should be extensible and evolve over time — avoid static solutions that cannot adapt
- **Pattern-based**: Target solutions that can be codified, reused, and re-shared (reference AWS Architecture Center)

## Prioritized Remediation Plan

### Quick Wins (< 1 week) — "Do First" quadrant
| Finding | Action | SMART Goal | Owner Suggestion | Effort |
| --------- | -------- | ----------- | ----------------- | -------- |
| F02 | Store ACCESS_CODE and ORIGIN_SECRET in Secrets Manager; read them with the Lambda extension; add a rotation schedule | Within 5 days, no secret appears in the Lambda env config; the access code rotates at least every 30 days | Workload maintainer | Low |
| F03 | Add a CloudTrail trail (with S3 data events on the case bucket), WAF logging and CloudFront standard logs to a BPA/TLS-only log bucket | Within 3 days, every API and data access to the case bucket is recorded and kept for 90 days | Workload maintainer | Low |
| F04 | Add CloudWatch alarms (WAF BlockedRequests, proxy 401/403/5xx metric filters, Lambda errors) to an SNS topic | Within 3 days, a test spike of 401s triggers an alert in under 10 minutes | Workload maintainer | Low |
| F05 | Enable IAM Access Analyzer (external access), GuardDuty with S3 Protection, and Config rules for S3 public access and TLS | Within 2 days, all three are on in us-east-1 with zero unreviewed findings | Workload maintainer | Low |
| F07 | Pin the Dockerfile packages with hashes and the base image by digest; enable Inspector for ECR and Lambda | The next image build uses only pinned inputs, with zero unreviewed critical CVEs | Workload maintainer | Low |
| F10 | Write a one-page data inventory and tag the buckets and table with DataClassification | Within 1 week, every data store is tagged and documented | Workload maintainer | Low |

### Foundation (1-4 weeks) — "Plan" quadrant
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| F06 | CI workflow (GitHub Actions with OIDC, or CodePipeline) that runs pytest, node --test, cfn-lint/cfn-guard, SCA/SAST, then deploys | 1) tests and scans on PR; 2) deploy from CI with the role; 3) remove laptop deploy credentials | Medium | None |
| F08 | AWS Signer profile; sign the proxy zip and extract image in CI; Lambda CodeSigningConfig set to Enforce | 1) sign; 2) Warn; 3) Enforce | Medium | F06 |
| F09 | Custom domain with an ACM certificate, ViewerCertificate MinimumProtocolVersion TLSv1.2_2021; TLS-only policy on the artifact bucket | 1) artifact bucket policy; 2) domain and certificate; 3) switch the distribution | Medium | A domain name |

### Strategic (1-3 months) — "Plan" quadrant (complex)
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| F01 | Replace the shared access code with Amazon Cognito (managed login or guest identities) for `/api/*`; record the principal inventory | 1) principal and use-case document; 2) Cognito user pool behind CloudFront; 3) retire the shared code | Medium | F02, F06 |

### Delegate (batch & assign) — "Delegate" quadrant
| Finding | Action | Owner Suggestion | Effort |
| --------- | -------- | ----------------- | -------- |
| F11 | Scope SES statements to the sender identity ARN | Any contributor | Low |
| F13 | Add WAF Common and KnownBadInputs rule groups (Count, then Block) | Any contributor | Low |
| F15 | Add a SECURITY.md coding standard | Any contributor | Low |
| F16 | Pin the base image by digest; schedule a weekly rebuild | Any contributor | Low |
| F17 | Enable GuardDuty Lambda Protection and the Security Hub FSBP standard | Any contributor | Low |
| F18, F19 | CloudWatch Logs data protection policies; per-type control mapping | Any contributor | Low |
| F20 | Subscribe to AWS Security Bulletins and dependency advisories | Any contributor | Low |
| F21 | Add cfn-lint and cfn-guard to CI (with F06) | Any contributor | Low |

### Deferred — Revisit Next Iteration
- **F12 (extract Lambda egress).** VPC attachment adds networking to manage. The function runs with a role that can only read `uploads/*`, so revisit if the extract code grows riskier.
- **F14 (SigV4 OAC for the Function URL).** It needs browser-side payload hashing. The constant-time origin header plus WAF is acceptable for the demo; revisit together with F06.
- **Cannot Determine rows.** 12 practices: incident response SEC10-BP01..05, threat model SEC01-BP06, account separation SEC01-BP01, control objectives SEC01-BP02, SEC01-BP07, and team practices SEC11-BP01, BP04, BP05. They need a 30-minute maintainer interview, not code changes.

## Next Steps
1. **F03 + F05:** turn on a CloudTrail trail (with S3 data events), WAF logging, GuardDuty with S3 Protection, and IAM Access Analyzer this week.
2. **F04:** add WAF, 4xx/5xx and Lambda-error alarms to an SNS topic, and test one alert end to end.
3. **F02:** move the access code and origin secret to Secrets Manager and rotate both now, since the current code was shared with judges.
4. **F07:** pin the extract image's packages and base image, and enable Amazon Inspector for ECR and Lambda.
5. **F10 + Cannot Determine rows:** write the one-page data inventory and a minimal incident contact and response note (SEC10), then re-run this review to resolve the 12 Cannot Determine rows.
