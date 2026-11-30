> **Run 2: Security pillar, after the first fix commit.** Output of the Agent Toolkit `aws-well-architected-review` skill, published unedited except that local file paths were replaced with `<local>/`. The "CONFIDENTIAL" label below is the skill's own default.

# Well-Architected Review: Liability Lens

> **Classification: CONFIDENTIAL** — This report contains sensitive infrastructure details and unremediated security findings. Restrict distribution to authorized personnel. Do not post to broadly visible channels or ticketing systems without explicit approval.

## Coverage Audit
- Review status: COMPLETE — 52 of 52 in-scope BPs read in full, self-checked and spot-checked; 1 row with read proof unverified, listed below
- Run: 20261130T020148Z-q7m2, started 2026-11-30T02:01:48Z — every count in this audit covers this run id only
- Review Integrity: no embedded instructions found
- Review mode: pillar-scoped (units: Security; 52 of 261 framework BPs)
- Cloud Foundations: not in scope (pillar-scoped review that did not name Cloud Foundations)
- BP pages read: 52 / 52 in scope
- Unreadable BP pages (page_unreadable): none (cap 3; user-accepted degraded run: no)
- Read proof (agent-checked, not machine-verified): 52 rows with end_index == total_length and truncated false copied from the tool response, and two verbatim quotes (opening and tail) · retrieval_method: mcp_read 52, web_fetch 0
- Read proof unverified (a check still failed after one re-read; the status was judged from the page as read): SEC03-BP04 · S03 · the tail quote equals SEC03-BP03's because both pages' last Resources section holds only the same single item ("Data perimeter policy examples")
- Spot-check: 10 pages re-read (fixed sample: the first BP of 10 shards, `S01` and 9 evenly spaced ones, up to 5 web_fetch rows and every page_unreadable row), 10 passed, 0 shards redone; it confirms the sampled quotes are on the page, not every row (agent-checked by the reviewing agent; the sample is fixed by the shard plan and known in advance)
- Framework version source: live AWS Well-Architected Framework documentation · Corpus provenance: https://docs.aws.amazon.com/wellarchitected/latest/framework/toc-contents.json, retrieved 2026-11-30T02:03:00Z, retrieval_method mcp_toc_index · Units 7, Capabilities 57, Best practices 261 (Security: 11 capabilities, 52 BPs) · Status distribution (Security): Implemented 7, Partially Implemented 27, Not Implemented 4, Not Applicable 4, Cannot Determine 10
- Evidence ledger: <local>/liability-lens-review-export-after/aws-well-architected-review-ledger/ — 13 shard files, 52 rows (one per in-scope BP: URL, retrieval_method, read proof, verbatim opening and tail quotes, status, evidence), spot-check.md

## Executive Summary
- **Date**: 2026-11-30
- **Workload**: Liability Lens — AI case assistant for Indian bank-fraud victims (static site, streaming proxy Lambda, Bedrock AgentCore agent with tool Lambdas, S3 case bucket, DynamoDB sessions, SES reminders; us-east-1, one account)
- **Business Criticality**: standard (inferred: public demo behind an access code), handling sensitive personal data of fraud victims (screenshots, case facts, email addresses)
- **Lens Applied**: General
- **Packages Analyzed**: infra/web (template.yaml, proxy/index.mjs, proxy/reminders.mjs), infra/extract (template.yaml, handlers, Dockerfile), agentcore/ (agentcore.json, CDK app), app/agent, src/liability_lens, web/app.js, scripts/ (deploy_web.sh, deploy.sh, deploy_extract.sh, check_no_ids.sh), tests/, README.md
- **Capabilities Assessed**: 11/11 (Security)
- **Findings**: 0 Critical, 1 High, 12 Medium, 9 Low
- **Overall Maturity**: 3 — strong preventive design at the application and data layers (scoped IAM roles, SigV4 between components, encryption by default, 1-day data retention, PII redaction before the model), but secrets handling, edge enforcement, detection and incident response are still at demo level

The workload's data-handling design is careful. Personal data expires within a day, OCR text never reaches the model, logs carry no PII, and each component runs under its own narrowly scoped role. The main risk is one shared access code and one origin secret. Both sit in plaintext Lambda environment variables and a local `.env.local`, are never rotated, and have no containment playbook. They gate both Bedrock spend and victims' data. Two more gaps leave the edge controls advisory. The proxy's Function URL is publicly reachable with the origin check in report-only mode, and WAF runs in Count mode. Nothing would alert anyone to abuse: there are no WAF/CloudTrail logs, no alarms and no GuardDuty. Ten BPs are Cannot Determine. They are process practices (training, code review, pen testing, IR contacts, plans, simulations, compliance objectives, account layout) that need an owner interview.

## Architecture Overview
```plantuml
@startuml
title Liability Lens (us-east-1)
actor "Fraud victim\n(browser)" as user
rectangle "Edge (public)" {
  node "AWS WAF\n(rate limit + IP reputation;\nCount by default)" as waf
  node "CloudFront\n(HTTPS, security headers)" as cf
}
rectangle "Web stack (liability-lens-web)" {
  storage "S3 site bucket\n(OAC, SSE-S3)" as site
  node "Lambda Function URL\nAuthType NONE" as furl
  component "Proxy Lambda\n(access code, caps,\norigin-secret check)" as proxy
  database "DynamoDB Sessions\n(sessions, caps, reminders)" as ddb
  component "EventBridge Scheduler" as sched
  component "Reminder Lambda" as rem
  cloud "Amazon SES (sandbox)" as ses
}
rectangle "AgentCore (CDK)" {
  component "AgentCore Runtime\n(Strands agent)" as rt
  database "AgentCore Memory\n(STM, 7 days)" as mem
  component "AgentCore Gateway\n(AWS_IAM auth)" as gw
  cloud "Bedrock\n(Claude Sonnet 4.6)" as br
}
rectangle "Extract stack (liability-lens-extract)" {
  component "Case tools Lambda" as tools
  component "Extract Lambda\n(Tesseract, container)" as ext
  component "Drafts Lambda\n(PDF, container)" as drf
  storage "S3 case bucket\nuploads/ drafts/ (1-day expiry, SSE-S3)" as case
}
user --> waf : HTTPS
waf --> cf
cf --> site : OAC SigV4
cf --> furl : /api/* + X-Origin-Verify
furl --> proxy
user ..> case : presigned POST (upload)\npresigned GET (drafts)
proxy --> ddb
proxy --> rt : InvokeAgentRuntime (SigV4)
proxy --> sched
proxy --> ses
sched --> rem
rem --> ddb
rem --> ses
rt --> br
rt --> mem
rt --> gw : SigV4 (MCP)
gw --> tools
gw --> ext
gw --> drf
ext --> case
drf --> case
@enduml
```

Requests flow browser → WAF/CloudFront → (static site from S3 via OAC | `/api/*` to the proxy Function URL with an `X-Origin-Verify` header). The proxy checks a shared access code and issues a 6-hour session token stored in DynamoDB. It enforces per-session and per-day caps, validates inputs and streams calls to the AgentCore Runtime over SigV4. The agent calls Bedrock and reaches the tool Lambdas through the AgentCore Gateway (AWS_IAM). Users upload screenshots and download PDF drafts directly from the S3 case bucket with short-lived presigned URLs, and objects expire after one day. Reminders are scheduled with EventBridge Scheduler and sent through SES from fixed templates. Everything is serverless: there is no VPC and no EC2. Deploys are manual from a laptop.

## Pillar Scorecard
| Pillar | Score (1-5) | Capabilities Assessed | Key Strength | Key Gap |
| -------- | ------------- | ------------------- | -------------- | --------- |
| Security | 3 | 11/11 | Per-component least-privilege roles, SigV4 east-west, encryption at rest by default, 1-day lifecycle and PII redaction (SEC03-BP01, SEC08-BP02, SEC07-BP04) | Shared never-rotated secrets in env vars, edge controls not enforced, no detection or IR (SEC02-BP03, SEC05-BP01, SEC04-BP02, SEC10-BP03) |

## Per-Question Assessment
| ID | Capability | Status | Risk | Key Evidence |
| ---- | ------------ | -------- | ------ | -------------- |
| SEC01 | Securely operate your workload | Partially Implemented | Medium | Implemented 1, Partially Implemented 3, Cannot Determine 3; worst SEC01-BP06 |
| SEC02 | Identity management | Partially Implemented | High | Implemented 1, Partially Implemented 3, Not Implemented 1; worst SEC02-BP03 |
| SEC03 | Permissions management | Partially Implemented | Low | Partially Implemented 2, Not Applicable 3; worst SEC03-BP01 |
| SEC04 | Detection | Partially Implemented | Medium | Partially Implemented 1, Not Implemented 1; worst SEC04-BP02 |
| SEC05 | Protecting networks | Partially Implemented | Medium | Partially Implemented 4; worst SEC05-BP01 |
| SEC06 | Protecting compute | Partially Implemented | Medium | Implemented 1, Partially Implemented 3, Not Implemented 1; worst SEC06-BP04 |
| SEC07 | Data classification | Partially Implemented | Medium | Implemented 1, Partially Implemented 3; worst SEC07-BP01 |
| SEC08 | Protecting data at rest | Partially Implemented | Medium | Implemented 2, Partially Implemented 2; worst SEC08-BP04 |
| SEC09 | Protecting data in transit | Partially Implemented | Medium | Implemented 1, Partially Implemented 2; worst SEC09-BP03 |
| SEC10 | Incident response | Not Implemented | Medium | Not Implemented 1, Cannot Determine 4; worst SEC10-BP03 |
| SEC11 | Application security | Partially Implemented | Medium | Partially Implemented 4, Not Applicable 1, Cannot Determine 3; worst SEC11-BP07 |

## BP Ledger (compact: every in-scope BP)
**Security** (52 BPs)

| BP ID | Status | Risk |
| ------- | -------- | ------ |
| SEC01-BP01 | Cannot Determine | – |
| SEC01-BP02 | Cannot Determine | – |
| SEC01-BP03 | Partially Implemented | Low |
| SEC01-BP04 | Implemented | – |
| SEC01-BP05 | Partially Implemented | Low |
| SEC01-BP06 | Partially Implemented | Medium |
| SEC01-BP07 | Cannot Determine | – |
| SEC02-BP01 | Partially Implemented | Medium |
| SEC02-BP02 | Implemented | – |
| SEC02-BP03 | Partially Implemented | High |
| SEC02-BP04 | Partially Implemented | Medium |
| SEC02-BP05 | Not Implemented | Medium |
| SEC03-BP01 | Partially Implemented | Low |
| SEC03-BP02 | Not Applicable | – |
| SEC03-BP03 | Partially Implemented | Low |
| SEC03-BP04 | Not Applicable (read proof unverified) | – |
| SEC03-BP05 | Not Applicable | – |
| SEC04-BP01 | Partially Implemented | Medium |
| SEC04-BP02 | Not Implemented | Medium |
| SEC05-BP01 | Partially Implemented | Medium |
| SEC05-BP02 | Partially Implemented | Medium |
| SEC05-BP03 | Partially Implemented | Medium |
| SEC05-BP04 | Partially Implemented | Low |
| SEC06-BP01 | Partially Implemented | Medium |
| SEC06-BP02 | Partially Implemented | Low |
| SEC06-BP03 | Implemented | – |
| SEC06-BP04 | Not Implemented | Medium |
| SEC06-BP05 | Partially Implemented | Medium |
| SEC07-BP01 | Partially Implemented | Medium |
| SEC07-BP02 | Partially Implemented | Low |
| SEC07-BP03 | Partially Implemented | Low |
| SEC07-BP04 | Implemented | – |
| SEC08-BP01 | Implemented | – |
| SEC08-BP02 | Implemented | – |
| SEC08-BP03 | Partially Implemented | Low |
| SEC08-BP04 | Partially Implemented | Medium |
| SEC09-BP01 | Implemented | – |
| SEC09-BP02 | Partially Implemented | Low |
| SEC09-BP03 | Partially Implemented | Medium |
| SEC10-BP01 | Cannot Determine | – |
| SEC10-BP02 | Cannot Determine | – |
| SEC10-BP03 | Not Implemented | Medium |
| SEC10-BP04 | Cannot Determine | – |
| SEC10-BP05 | Cannot Determine | – |
| SEC11-BP01 | Cannot Determine | – |
| SEC11-BP02 | Partially Implemented | Low |
| SEC11-BP03 | Partially Implemented | Medium |
| SEC11-BP04 | Cannot Determine | – |
| SEC11-BP05 | Cannot Determine | – |
| SEC11-BP06 | Partially Implemented | Medium |
| SEC11-BP07 | Partially Implemented | Medium |
| SEC11-BP08 | Not Applicable | – |

Evidence ledger: `<local>/liability-lens-review-export-after/aws-well-architected-review-ledger/` (13 shard files, `spot-check.md`)

## Critical and High Risk Findings

### SEC-H1 — Security — Shared access code and origin secret: plaintext env vars, never rotated, no leak playbook
- **Description**: The single access code gates the whole service: Bedrock spend and victims' uploads. The origin secret is meant to prove that traffic came through CloudFront. Both are generated once into `.env.local` and passed as plaintext Lambda environment variables. Nothing rotates them, and no playbook says what to do if either leaks.
- **BP text**: SEC02-BP03 anti-pattern: "Teams store long-term credentials in source code or configuration files." SEC02-BP05 anti-pattern: "Teams hold long-term credentials without rotating them on any schedule." SEC10-BP03 outcome: "You have playbooks for the incident types you can anticipate, such as denial of service, ransomware, and credential exposure."
- **Evidence**: scripts/deploy_web.sh:26-37 (generated only when absent, no rotate path); infra/web/template.yaml:159-160 (env vars), L16-28 (NoEcho parameters); infra/web/proxy/index.mjs:66-72 (shared-code check). Values redacted.
- **Impact**: Impact Moderate, Likelihood High. Anyone shown the code (demo audiences) keeps access indefinitely. Anyone who can read Lambda configuration sees both secrets, and with the origin secret can reach the proxy directly, bypassing WAF.
- **Recommendation**: Move both values to AWS Secrets Manager and read them with the Parameters and Secrets Lambda extension (cached). Grant GetSecretValue to the proxy role only. Add a `--rotate` path to deploy_web.sh (or a rotation Lambda), rotate after every demo cohort, and write a one-page "secret leaked" playbook: rotate, invalidate sessions, review logs.
- **Effort**: Low (1-2 days) · **AWS services**: AWS Secrets Manager, AWS Lambda, AWS KMS

## Medium Risk Findings

- **SEC-M1 — Proxy Function URL reachable directly, bypassing WAF** (SEC05-BP01, SEC09-BP03; Impact Moderate, Likelihood Medium). Anti-pattern: "Teams expose internal components directly to the internet because no boundary separates public and private resources." The Function URL uses AuthType NONE with Principal "*", and the X-Origin-Verify check is report-only by default (infra/web/template.yaml:29-33,242-263; proxy/index.mjs:210-225). Deploy with OriginEnforce=true now. Later, move to CloudFront OAC for Lambda with AuthType AWS_IAM.
- **SEC-M2 — WAF observes but does not block** (SEC05-BP03; Moderate/Medium). Outcome: "Your allow and deny decisions rest on explicit rules, current threat intelligence, and deviation from baseline behavior." WafMode defaults to Count (template.yaml:34-38), and the Common and KnownBadInputs rule sets are absent (L294-329). After the observation window, switch to Block, then add the managed rule groups in Count before blocking with them.
- **SEC-M3 — Case bucket CORS open to any origin; egress unrestricted** (SEC05-BP02; Moderate/Low). Anti-pattern: "Teams apply controls to ingress traffic or egress traffic, but not both." CORS allows POST from AllowedOrigins "*" (infra/extract/template.yaml:398-403). Restrict it to the CloudFront domain and document the Lambdas' required outbound flows.
- **SEC-M4 — Users are one anonymous class behind a home-grown code check** (SEC02-BP01, SEC02-BP04; Moderate/Medium). Anti-pattern: "Teams build a separate authentication system for each application." The proxy has a custom code check and DynamoDB sessions (index.mjs:66-91), with no IdP, MFA or principal inventory. Document principals now. If the service goes beyond a demo, front it with an Amazon Cognito user pool.
- **SEC-M5 — Bearer tokens stored raw beside emails** (SEC08-BP04; Moderate/Low). Anti-pattern: "Teams store data of different sensitivity or classification together." The Sessions table keys raw tokens as `s#<token>` (index.mjs:78-81) and also holds reminder emails (reminders.mjs:178-182). Key on SHA-256(token) and move reminders to their own table with their own grants.
- **SEC-M6 — No documented data classification** (SEC07-BP01; Moderate/Medium). Anti-pattern: "Teams operate without a formal data classification policy that defines sensitivity levels and their handling requirements." PII handling is sound but undocumented (app/tools/handler.py:462, reminders.mjs:3-6). Write a one-page inventory of screenshots, case facts, drafts, emails and tokens with level, location, retention and controls, then tag resources.
- **SEC-M7 — Silent components in logging** (SEC04-BP01; Moderate/Medium). Anti-pattern: "Teams enable logging on some components but leave others silent, which creates blind spots during investigations." There is no WebACL logging, no CloudFront logs and no CloudTrail trail, and retention is 7 days (template.yaml:137-141,294-367). Enable WAF logging (with redacted fields), CloudFront standard logs and a validated CloudTrail trail, and set retention to 90+ days.
- **SEC-M8 — No alarms or dashboards** (SEC04-BP02; Moderate/Medium). Outcome: "You track security metrics that produce actionable signals rather than vanity counts." No Alarm, MetricFilter or SNS resources exist in any template, although WAF emits metrics. Add alarms on WAF rule hits, 401 bursts, "origin check" warnings and Lambda errors, sent to an encrypted SNS topic.
- **SEC-M9 — Manual deploys without automated security tests** (SEC11-BP03, SEC11-BP07; Moderate/Medium). Anti-pattern: "Teams deploy software to production manually." The README says "There is no pipeline" (README.md:73), and tests run only locally. Add CI (pytest, node --test, cfn-lint/cfn-guard, Semgrep/Bandit, pip-audit/npm audit) and deploy through GitHub Actions with OIDC, ideally into a separate dev account first.
- **SEC-M10 — Supply chain: unpinned image, no continuous scanning, unsigned code** (SEC11-BP06, SEC06-BP01, SEC06-BP04; Moderate/Medium). Anti-pattern: "Developers pull dependencies straight from public repositories, tying their ability to build to the availability and integrity of those repositories." The Dockerfile pins only fpdf2 and uses a tag-only base image (infra/extract/Dockerfile:540-547). Coverage is ECR scanOnPush only, with no Signer. Pin dependencies with hashes and the image by digest, enable Inspector (Lambda + ECR enhanced), and add Lambda code signing.
- **SEC-M11 — No threat detection on the account** (SEC06-BP05; Moderate/Medium). Outcome: "Your automation performs the scanning and patching of your compute resources." No GuardDuty, Security Hub CSPM or Config is in scope. Enable GuardDuty with Lambda Protection and the Security Hub CSPM FSBP standard.
- **SEC-M12 — No written threat model** (SEC01-BP06; Moderate/Medium). Anti-pattern: "Teams rely on unstructured, one-off reviews to find threats in complex systems." The code contains threat-driven mitigations (extract_tool.py:3-6, web/app.js:95-104), but there is no register. Capture a Threat Composer model (STRIDE + OWASP LLM Top 10) and revisit it on each feature change.

## Low Risk Findings
| ID | Pillar | Title | Recommendation |
| ---- | -------- | ------- | ---------------- |
| SEC-L1 | Security | No policy-as-code checks before deploy (SEC05-BP04, SEC01-BP05) | Run cfn-lint + cfn-guard and cdk-nag in CI; enable drift detection |
| SEC-L2 | Security | ses:SendEmail on identity/* (SEC03-BP01) | Scope to the sender identity ARN with an ses:FromAddress condition |
| SEC-L3 | Security | No continuous public/cross-account access analysis (SEC03-BP03) | Enable an IAM Access Analyzer external-access analyzer |
| SEC-L4 | Security | Default CloudFront certificate keeps the viewer TLS minimum at TLSv1 (SEC09-BP02) | Custom domain + ACM certificate, MinimumProtocolVersion TLSv1.2_2021 |
| SEC-L5 | Security | No drift or runtime checks on storage controls (SEC08-BP03) | AWS Config S3 rules + GuardDuty S3 Protection |
| SEC-L6 | Security | No data-to-control mapping or log scanning for misplaced PII (SEC07-BP02, SEC07-BP03) | CloudWatch Logs data protection policy on all log groups |
| SEC-L7 | Security | Secure coding practices not written down or linted (SEC11-BP02) | Short OWASP/OWASP-LLM checklist enforced by Semgrep/eslint-plugin-security |
| SEC-L8 | Security | No auto-updating CVE rescans or bulletin subscription (SEC01-BP03) | Enable Inspector; subscribe to AWS Security Bulletins |
| SEC-L9 | Security | OCR base image tag-pinned, not rebuilt on schedule (SEC06-BP02) | Pin by digest; scheduled rebuild |

## Cross-Pillar Trade-offs
- **Security vs Cost Optimization**: Enabling WAF managed rule groups, WAF/CloudFront logging at 90+ day retention, GuardDuty and Inspector (SEC-M2, SEC-M7, SEC-M10, SEC-M11) adds recurring cost to a low-traffic demo. SEC04-BP01 asks to "Set retention deliberately for each log type". Resolution: long retention for WAF/CloudTrail only, short for application logs. GuardDuty and Inspector cost is usage-based and small at this scale.
- **Security vs Operational Excellence**: Moving to a CI/CD pipeline and a second account (SEC-M9; SEC11-BP07 outcome "You deploy the exact version you tested, and deployment runs the same way every time.") adds setup work for a solo maintainer. Start with one GitHub Actions workflow and an OIDC deploy role in the existing account, then add a dev account.
- **Security vs Performance Efficiency**: Replacing the origin header with OAC + AuthType AWS_IAM (SEC-M1; SEC09-BP03 anti-pattern "Teams build a custom authentication mechanism instead of using industry-standard protocols.") requires the client to send `x-amz-content-sha256` for POST bodies on the streaming path. Enforcing the existing header first gives most of the protection at no latency cost.

## Prioritize Improvements — Eisenhower Matrix

Not all findings should be addressed at once. Focus on a selected number of issues that make the most business impact and are easiest to implement. Then iterate.

| Quadrant | Action | Findings |
| ---------- | -------- | ---------- |
| **Do First** (High Importance, Low Effort) | Implement immediately | SEC-H1, SEC-M1, SEC-M2, SEC-M3, SEC-M5, SEC-M6, SEC-M7, SEC-M8, SEC-M11 |
| **Plan** (High Importance, High Effort) | Schedule in roadmap, break into phases | SEC-M4, SEC-M9, SEC-M10, SEC-M12 |
| **Delegate** (Low Importance, Low Effort) | Batch together, assign to available team member | SEC-L1, SEC-L2, SEC-L3, SEC-L5, SEC-L6, SEC-L7, SEC-L8, SEC-L9 |
| **Defer** (Low Importance, High Effort) | Revisit in next iteration | SEC-L4 |

### Solution Characteristics
- **SMART goals and owners** are given per item below; the suggested owner is the workload maintainer unless stated.
- **Simple over complex**: enforce the controls already built (OriginEnforce, WafMode=Block) before re-architecting.
- **Two-way doors**: Secrets Manager, WAF Block mode and GuardDuty can each be reverted by a parameter or a toggle.
- **Pattern-based**: codify each change in the existing CloudFormation templates so it is reviewed and repeatable.

## Prioritized Remediation Plan

### Quick Wins (< 1 week) — "Do First" quadrant
| Finding | Action | SMART Goal | Owner Suggestion | Effort |
| --------- | -------- | ----------- | ----------------- | -------- |
| SEC-H1 | Secrets Manager for access code + origin secret; rotate path; leak playbook | By 2026-12-07, no secret in Lambda env vars, both rotated once, playbook in docs/ | Maintainer | 1-2 days |
| SEC-M1 | Deploy OriginEnforce=true | By 2026-12-03, direct Function URL calls without the header return 403 (verified by test) | Maintainer | 1 hour |
| SEC-M2 | WafMode=Block; add Common + KnownBadInputs in Count | By 2026-12-07, WebACL blocks; managed groups observed 7 days before Block | Maintainer | 2 hours |
| SEC-M3 | Restrict case-bucket CORS to the CloudFront domain | By 2026-12-03, CORS AllowedOrigins lists only the distribution domain | Maintainer | 30 min |
| SEC-M5 | Hash session tokens; separate reminders table | By 2026-12-07, no raw token stored; emails in their own table | Maintainer | 1 day |
| SEC-M6 | One-page data inventory + Classification tags | By 2026-12-07, docs/data-classification.md covers 5 data types; all stores tagged | Maintainer | 0.5 day |
| SEC-M7 | WAF + CloudFront logs, CloudTrail trail, 90-day security log retention | By 2026-12-07, all three log sources deliver and are queryable | Maintainer | 0.5 day |
| SEC-M8 | Alarms on WAF hits, 401 bursts, origin warnings, Lambda errors → SNS | By 2026-12-07, 4 alarms fire to email in a test | Maintainer | 0.5 day |
| SEC-M11 | Enable GuardDuty (Lambda Protection) + Security Hub CSPM FSBP | By 2026-12-04, both enabled; findings routed to the SNS topic | Maintainer | 1 hour |

### Foundation (1-4 weeks) — "Plan" quadrant
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| SEC-M9 | CI with tests + SAST/SCA + cfn-guard; deploy via GitHub Actions OIDC | 1) CI checks on PR 2) pipeline deploy to current account 3) dev account | 1-2 weeks | SEC-L1 |
| SEC-M10 | Pin deps by hash and image by digest; Inspector; Lambda code signing | 1) pin + Inspector 2) Signer in Warn 3) Enforce | 1 week | SEC-M9 (signing in pipeline) |
| SEC-M12 | Threat Composer model (STRIDE + OWASP LLM Top 10) | 1) data-flow diagram 2) threat list 3) map to findings | 2-3 days | SEC-M6 |

### Strategic (1-3 months) — "Plan" quadrant (complex)
| Finding | Action | Phases | Effort | Dependencies |
| --------- | -------- | -------- | -------- | -------------- |
| SEC-M4 | Per-user identity with Amazon Cognito if the service leaves demo status | 1) principal inventory 2) Cognito pool + managed login 3) retire shared code | 2-4 weeks | SEC-H1, product decision |
| SEC-M1 (phase 2) | CloudFront OAC for Lambda Function URL with AuthType AWS_IAM | 1) client body hashing 2) OAC in Count-like trial 3) switch | 1 week | SEC-M9 |

### Delegate (batch & assign) — "Delegate" quadrant
| Finding | Action | Owner Suggestion | Effort |
| --------- | -------- | ----------------- | -------- |
| SEC-L1, SEC-L5 | cfn-guard/cdk-nag in CI; Config S3 rules; drift detection | Any contributor | 0.5 day |
| SEC-L2 | Scope SES permission to the sender identity | Any contributor | 30 min |
| SEC-L3, SEC-L8 | Access Analyzer external-access analyzer; Inspector; bulletin subscription | Any contributor | 1 hour |
| SEC-L6 | CloudWatch Logs data protection policy | Any contributor | 1 hour |
| SEC-L7 | Secure-coding checklist + linters | Any contributor | 0.5 day |
| SEC-L9 | Digest-pinned base image, scheduled rebuild | Any contributor | 1 hour |

### Deferred — Revisit Next Iteration
- SEC-L4: raising the viewer TLS minimum needs a custom domain and certificate. Revisit when the service gets its own domain.

## Next Steps
1. Deploy with OriginEnforce=true and restrict the case-bucket CORS origin (SEC-M1, SEC-M3).
2. Move the access code and origin secret to Secrets Manager, rotate both, and write the leak playbook (SEC-H1).
3. Switch WAF to Block and enable GuardDuty plus Security Hub CSPM (SEC-M2, SEC-M11).
4. Turn on WAF/CloudFront logs and a CloudTrail trail, and add the four security alarms (SEC-M7, SEC-M8).
5. Hash session tokens, split reminders into their own table, and write the one-page data inventory (SEC-M5, SEC-M6). Then answer the 10 Cannot Determine BPs (training, code review, pen testing, IR contacts and plan, simulations, compliance objectives such as the DPDP Act, account layout) with the owner.
