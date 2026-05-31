# AWS Auto-Troubleshooter

> Serverless AWS diagnostic tool that automatically detects common infrastructure issues across EC2, S3, and IAM — triggered by CloudWatch alarms, executed by Lambda, and reported to Slack or S3.

![Python](https://img.shields.io/badge/Python-3.11-blue?style=flat-square&logo=python)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-orange?style=flat-square&logo=awslambda)
![EventBridge](https://img.shields.io/badge/AWS-EventBridge-orange?style=flat-square&logo=amazonaws)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

---

## Overview

AWS Auto-Troubleshooter is a serverless diagnostic framework that eliminates repetitive manual investigation from cloud support and operations workflows. When a CloudWatch alarm fires, an EventBridge rule invokes a Lambda function that runs targeted health checks against the affected AWS services — and delivers a structured diagnostic report to Slack and/or S3 within seconds.

**Inspired by real-world tooling built during an AWS Cloud Support Engineer internship**, where a similar internal tool reduced average case resolution time by 30% by automating first-response diagnostics for common incident patterns.

---

## Architecture

```
CloudWatch Alarm
       │
       ▼
  EventBridge Rule
       │
       ▼
  Lambda Function
  ┌────────────────────────────────┐
  │  checks/ec2.py                 │
  │  checks/s3.py      → results  │
  │  checks/iam.py                 │
  └────────────┬───────────────────┘
               │
       ┌───────┴────────┐
       ▼                ▼
  Slack / SNS      S3 JSON Report
  (alert output)   (audit history)
```

**Services used:** Lambda · EventBridge · CloudWatch · EC2 · S3 · IAM · SNS · S3

---

## What it checks

### EC2
| Check | Description |
|---|---|
| Instance state | Detects stopped, terminated, or impaired instances |
| CPU alarm status | Flags instances with active CloudWatch CPU alarms |
| Security group scan | Identifies inbound rules exposing ports to `0.0.0.0/0` |

### S3
| Check | Description |
|---|---|
| Public access | Detects buckets with public ACLs or policies |
| Versioning status | Flags buckets with versioning disabled |
| Encryption status | Identifies buckets missing default encryption |

### IAM
| Check | Description |
|---|---|
| Root access keys | Flags active access keys on the root account |
| MFA enforcement | Identifies IAM users without MFA enabled |
| Stale credentials | Detects access keys unused for 90+ days |

---

## Project structure

```
aws-auto-troubleshooter/
├── lambda/
│   ├── handler.py              # Lambda entry point
│   ├── checks/
│   │   ├── ec2.py              # EC2 diagnostic checks
│   │   ├── s3.py               # S3 diagnostic checks
│   │   └── iam.py              # IAM diagnostic checks
│   └── notifiers/
│       ├── slack.py            # Slack webhook output
│       └── s3_report.py        # S3 JSON audit log
├── scripts/
│   └── run_checks.sh           # Bash wrapper for local testing
├── infra/
│   ├── template.yaml           # SAM / CloudFormation template
│   └── eventbridge.json        # EventBridge rule definition
├── .github/
│   └── workflows/
│       └── ci.yml              # Lint + test on push
├── tests/
│   └── test_checks.py          # Unit tests (moto for AWS mocking)
└── README.md
```

---

## Getting started

### Prerequisites

- AWS account with appropriate IAM permissions
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2.html) configured (`aws configure`)
- [AWS SAM CLI](https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html)
- Python 3.11+
- A Slack webhook URL (optional — for Slack notifications)

### 1. Clone the repo

```bash
git clone https://github.com/beckhamjossy/aws-auto-troubleshooter.git
cd aws-auto-troubleshooter
```

### 2. Set environment variables

```bash
export SLACK_WEBHOOK_URL="https://hooks.slack.com/services/your/webhook/url"
export REPORT_BUCKET="your-s3-bucket-name"
export AWS_REGION="us-east-1"
```

### 3. Deploy with SAM

```bash
sam build
sam deploy --guided
```

Follow the prompts. SAM will create the Lambda function, EventBridge rule, and required IAM roles automatically.

### 4. Test locally

```bash
# Run all checks against your configured AWS account
bash scripts/run_checks.sh

# Or invoke Lambda locally with a test event
sam local invoke TroubleshooterFunction --event events/test_alarm.json
```

---

## Example output

**Slack notification:**

```
🔴 AWS Auto-Troubleshooter — Diagnostic Report
━━━━━━━━━━━━━━━━━━━━━━━━━━━
Triggered by: EC2 CPU alarm (i-0abc123def456)
Region: us-east-1 | 2025-04-12 14:32:07 UTC

EC2 Checks
  ✅ Instance state: running
  🔴 CPU alarm: ALARM — threshold exceeded (87% avg over 5min)
  ✅ Security groups: no open ports to 0.0.0.0/0

S3 Checks
  ✅ Public access: blocked on all buckets
  ⚠️  Versioning: disabled on 2 buckets (logs-backup, staging-assets)

IAM Checks
  ✅ Root access keys: none active
  ⚠️  MFA: 1 user without MFA enabled (svc-deploy)

Full report → s3://your-bucket/reports/2025-04-12T14-32-07.json
```

---

## Configuration

Edit `infra/template.yaml` to customise which checks run and how results are routed:

```yaml
Environment:
  Variables:
    ENABLED_CHECKS: "ec2,s3,iam"          # comma-separated list
    SLACK_ENABLED: "true"
    S3_REPORT_ENABLED: "true"
    STALE_KEY_DAYS: "90"                   # threshold for stale credential check
```

---

## Running tests

```bash
pip install -r requirements-dev.txt
pytest tests/ -v
```

Tests use [moto](https://github.com/getmoto/moto) to mock AWS services locally — no real AWS calls required for the test suite.

---

## CI/CD

A GitHub Actions workflow runs on every push to `main`:

- Lints with `flake8`
- Runs the full test suite with `pytest`
- Validates the SAM template with `sam validate`

See `.github/workflows/ci.yml` for the full pipeline definition.

---

## AWS free tier

This project is designed to run within AWS free tier limits for personal or demo use:

| Service | Free tier |
|---|---|
| Lambda | 1M requests/month, 400,000 GB-seconds |
| CloudWatch | Basic monitoring, 10 custom metrics |
| EventBridge | Free for AWS service events |
| S3 | 5 GB storage, 20,000 GET requests |

Clean up after testing with `sam delete` to avoid unexpected charges.

---

## Roadmap

- [ ] Add RDS connectivity and storage checks
- [ ] Add VPC flow log anomaly detection
- [ ] Web dashboard (S3-hosted) for historical report browsing
- [ ] Support for AWS Organizations (multi-account scanning)
- [ ] Terraform alternative to SAM/CloudFormation template

---

## Background

This project is a public reimplementation of diagnostic tooling I built during my AWS Cloud Support Engineer internship. The original internal tool automated first-response checks for recurring incident patterns across EC2, networking, and IAM — reducing average case resolution time by 30% across the support team.

This open-source version recreates the core concept using publicly available AWS services and APIs, and extends it with additional checks, IaC deployment, and Slack integration.

---

## Contributing

Contributions are welcome. To add a new check:

1. Create a new file in `lambda/checks/` following the pattern in `ec2.py`
2. Register it in `handler.py`
3. Add tests in `tests/`
4. Open a PR with a description of what the check detects and why it matters

---

## License

MIT — see [LICENSE](LICENSE) for details.

---

## Author

**Beckham Jossy Onyango**
Cloud & DevOps Engineer · AWS Certified Solutions Architect · Oracle OCI Multicloud Architect

[LinkedIn](https://www.linkedin.com/in/beckham-jossy) · [Medium](https://medium.com/@beckhamjossyo)
