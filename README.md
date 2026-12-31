# Liability Lens

> 🏆 **Second place in the AWS Builder Center "No Pipeline, No Problem" weekend challenge.** Prize: $100 in AWS promotional credits and an AWS Builder Backpack. [Official winners announcement](https://builder.aws.com/build/hackathons/65918542-15dd-3a71-95ac-76af95da8774/weekend-challenge-no-pipeline-no-problem?tab=winners).

![Liability Lens on the AWS Builder Center winners list, listed under 2) $100 in AWS Promotional Credits and an AWS Builder Backpack](docs/hackathon-result.jpg)

**What does your bank owe you after a fraud, under which RBI rule, and by when?**

Liability Lens is an AI case assistant for people in India who have lost money to electronic banking fraud, and for the family member helping them. It reads SMS and UPI screenshots into a transaction timeline, works out which RBI customer-liability rules apply, calculates what the bank may owe, lists every deadline, and drafts the paperwork. It drafts only. The person files everything themselves.

RBI's new customer-protection framework applies to transactions from 1 January 2027, while frauds before that date still run on the 2017 rules. Most guides online cite only the old ones, and Liability Lens applies the right regime to each transaction.

> **Call 1930 and your bank's 24x7 fraud line first.** Speed decides whether frozen money can be held. Liability Lens is for the days after.

## Live demo and video

- **Video** (1:55, synthetic case, start to finish): https://youtu.be/o8LUcNINKeA
- **Live demo:** https://d35py7g09fyinx.cloudfront.net. It sits behind an access code to keep the AWS bill under control. To try it, [open an issue](https://github.com/maasu-23/liability-lens-aws/issues/new) and ask for a code.

## Design principle: the model talks, the code decides

All liability, money and date logic is deterministic Python in [`src/liability_lens/rules.py`](src/liability_lens/rules.py). A language model only interviews the user and writes drafts. It never decides liability, and no amount or deadline comes from it. Output is always a *candidate* classification: the bank classifies, and under RBI's rules the bank carries the burden of proof.

Where RBI's text is ambiguous, the code picks the reading that favours the victim and says so. The open items are listed in [`docs/rbi-rules-verification.md`](docs/rbi-rules-verification.md).

## Architecture

![Liability Lens serverless architecture: a browser reaches CloudFront, protected by AWS WAF, and a streaming web proxy Lambda that only accepts CloudFront traffic, which calls an AgentCore Runtime agent on Bedrock. The agent reaches the case-tools, extract and drafts Lambdas through an AgentCore Gateway. DynamoDB, S3, EventBridge Scheduler and SES handle sessions, uploads, drafts and reminders.](docs/architecture.png)

Everything runs serverless in us-east-1, with no servers to run and no pipeline. The agent on AgentCore Runtime only interviews the user and phrases replies. Every rupee, paragraph and date comes from the case-tools Lambda behind the Gateway, which wraps `rules.py`. The agent never sees raw OCR text, because the extract tool returns parsed fields only. Editable source (draw.io): [`docs/architecture.drawio`](docs/architecture.drawio).

## Status

What's built, implemented and tested:

- **Rules engine** (`rules.py`): regime selection per transaction date; classification under the 2017 circular and the 2026 directions (paras 76K to 76O and equivalents for each bank category); the 76T compensation (85% of net loss, up to ₹25,000) with the RBI, customer's-bank and beneficiary-bank split and recalculation after recoveries; deadline calendars for both regimes. The tests reproduce RBI's three worked illustrations to the rupee.
- **Case tools** (`tools.py`): `classify_case`, `compute_entitlement` and `deadline_calendar` turn case facts (JSON) into cited outcomes, rupee amounts and dated deadlines, with every number coming from the rules engine.
- **Screenshot extraction** (`extract.py`): Tesseract OCR in English and Hindi, redaction of OTPs, PINs, CVVs, Aadhaar and card numbers before anything else sees the text (including secrets typed into chat), and field parsing (amount, UTR, date, UPI ID, account last four). Nothing is guessed; missing fields stay empty. On the 15 synthetic test images it reads every field correctly, but those images are clean and the code was tuned on them, so expect lower accuracy on real screenshots.
- **Agent on AWS** (`agentcore/`, `app/`): a Strands agent on Amazon Bedrock AgentCore Runtime using Claude Sonnet 4.6. It interviews the user, calls the case tools through an AgentCore Gateway backed by a Lambda, and explains the results. It runs deployed in us-east-1.
- **Screenshot reading on AWS** (`infra/extract/`): a container-image Lambda running Tesseract reads screenshots uploaded to an encrypted S3 bucket (objects expire after one day) and returns the confirmed-by-the-user fields; the agent reaches it through the same Gateway.

- **Document drafting** (`drafts.py`, `pdf.py`): a complaint letter to the bank, an incident description for the cybercrime portal and an RBI Ombudsman complaint, from fixed templates with no model involved. Every amount, paragraph and date comes from the case tools; the letters assert only the outcomes that favour the customer (the bank must prove the rest, 76K). Phone, email and signature stay as blanks the user fills in by hand. On AWS a second Lambda from the same image writes the PDFs to the bucket (deleted after one day) and returns one-hour download links.

- **Web page** (`web/`, `infra/web/`): a static page on S3 behind CloudFront. Chat on the left; on the right a case file (transactions, likely outcome, entitlement with the funding split, a deadline timeline, draft downloads) drawn only from the tool inputs and results the agent streams (`ui_events.py`), never from the model's own words. A Node.js Lambda streams the agent to the page, hands out presigned upload links, and guards cost with an access code, per-session and daily turn caps (30 and 150), a daily cap on new sessions and a per-session cap on upload links, all counted in DynamoDB. A link ending in `#code=<access code>` signs a judge in with one click. A "Try the sample case" button runs the hero case on two synthetic screenshots.

- **Email reminders** (`infra/web/proxy/reminders.mjs`, `reminder.mjs`): once the Case file has deadlines, the page offers to email the user at 9 AM IST the day before and on the day of each hard deadline. The proxy validates the address and the dates, stores only the address, the deadline dates and a sent flag in DynamoDB (deleted automatically two days after the last reminder), and creates one-time EventBridge Scheduler entries (Asia/Kolkata, deleted after they run). Each one invokes a small Lambda that sends the email through SES. The wording comes from a fixed table, never from the request, and a "Cancel reminders" button removes the schedules and the record. SES is in sandbox, so real email goes only to addresses verified in the account; everyone else sees a preview of exactly what would be sent. A demo button sends a reminder immediately, since the real deadlines are in 2027.

## Reuse this pattern

The part worth reusing is not the RBI content. It is the shape: deterministic tools behind an AgentCore Gateway, a model that only interviews and phrases, and a page drawn from tool results rather than model text. The same skeleton fits any domain where a wrong number does real harm, such as insurance claims, tenancy deposits or benefit eligibility.

To adapt it, replace `src/liability_lens/rules.py` and `tools.py` with your own rules and tool functions, change the templates in `drafts.py`, and update the tool schemas. Then rewrite the domain wording in the agent's system prompt (`app/agent/main.py`) and in the page (`web/`). The structure stays: the Lambda tools behind the Gateway, the streaming proxy with its caps, the page that renders tool results, and the deploy scripts.

## Safety and legal limits

- Independent, free tool. It is **not** RBI, the Government of India, the police, the National Cybercrime Reporting Portal (NCRP) or any bank.
- Legal information, not legal advice. Every liability statement cites the paragraph it rests on, with the date the rules were last verified.
- It never accepts or stores OTPs, PINs, CVVs, passwords or full card numbers, and it never logs in to any portal or sends anything on the user's behalf.
- It makes no promise or estimate of recovering money. "Saved" figures published by authorities mean frozen funds, not returned ones.
- Anyone who charges a fee to get your money back is a scammer.
- The test data is synthetic. The sample images use a fictional bank and are watermarked.

## Setup

Requires Python 3.12 or newer and Tesseract with English and Hindi data.

```bash
sudo apt install tesseract-ocr tesseract-ocr-eng tesseract-ocr-hin tesseract-ocr-osd
python -m venv .venv
.venv/bin/pip install pytest pillow fpdf2
.venv/bin/python -m pytest -q
```

Language order matters for OCR: `eng+hin` is correct, and `hin+eng` silently drops the digit "1".

Regenerate the synthetic sample images and score the extraction against their ground truth:

```bash
.venv/bin/python scripts/make_samples.py
.venv/bin/python scripts/score_ocr.py -v
```

`make_samples.py` also needs the DejaVu Sans and Noto Sans Devanagari fonts. `--demo` writes the two screenshots behind the web page's sample case.

Deploy to AWS (us-east-1) from a laptop, in this order. There is no pipeline. You need Docker, Node.js 22, the AWS CLI and the AgentCore CLI (`@aws/agentcore`):

```bash
scripts/deploy_extract.sh   # container image for OCR and drafting, case bucket
scripts/deploy.sh           # AgentCore runtime, memory and gateway
scripts/deploy_web.sh       # page, proxy and sessions table; prints the URL
```

`deploy_web.sh` generates the access code into `.env.local` (git-ignored) on first run. Add `LL_SENDER_EMAIL=<an address verified in SES>` to the same file first; it is the address reminders are sent from.

Proxy tests need the proxy's dependencies first (`npm ci` in `infra/web/proxy`), then run from the repository root:

```bash
(cd infra/web/proxy && npm ci --omit=dev)
node --test infra/web/proxy/proxy.test.mjs
```

## Layout

| Path | Contents |
|---|---|
| `src/liability_lens/rules.py` | RBI rules as code |
| `src/liability_lens/tools.py` | JSON tools over the rules engine |
| `src/liability_lens/extract.py` | OCR, redaction and field parsing |
| `src/liability_lens/drafts.py`, `pdf.py` | Document templates and PDF rendering |
| `app/agent/` | Strands agent (AgentCore Runtime) |
| `app/tools/` | Gateway Lambda that dispatches the case tools |
| `agentcore/` | AgentCore project config and CDK app |
| `src/liability_lens/ui_events.py` | Agent stream to page events (text, tool inputs, tool results) |
| `web/` | The page: HTML, CSS, JS and the sample screenshots |
| `infra/web/` | Web stack (S3, CloudFront, DynamoDB, EventBridge Scheduler, SES) with the streaming proxy and reminder Lambdas |
| `infra/extract/` | Container image and stack for the extraction and drafting Lambdas, the case bucket and tool schemas |
| `tests/` | Unit tests and synthetic fixtures |
| `scripts/` | Sample generator, OCR scoring, deploy and commit-check scripts |
| `docs/rbi-rules-verification.md` | Sources, paragraph citations and open items |

## Related work

Several 2026 prototypes already turn screenshots into complaint drafts, including SAFAR, CasePilot and First Hour. As far as research found, none applies the 2027 framework or calculates a rupee entitlement. Liability Lens focuses on that part and treats extraction and drafting as supporting steps.

## Licence

[MIT](LICENSE). The software comes with no warranty. Liability Lens gives legal information, not legal advice, and is not affiliated with RBI, the Government of India or any bank.
