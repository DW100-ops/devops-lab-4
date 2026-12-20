# Troubleshoot, Secure, and Automate Infrastructure as Code (IaC)

![Broken CI](https://github.com)
![IaC Check](https://github.com)

This repository contains the practical deliverables for **Day 4 – Lab 4 (Cloud DevOps & Platform Engineering)**. It demonstrates systematic CI/CD pipeline debugging, secure secret management with GitHub Actions, and automated Infrastructure as Code (IaC) provisioning using Terraform.

## Repository Structure

```text
devops-lab-4/
├── .github/workflows/
│   ├── broken.yml           # Debugged Python unit-test CI workflow
│   └── iac.yml              # Automated Terraform formatting, validation, plan & apply workflow
├── infra/
│   └── main.tf              # Terraform Local Provider configuration generating app config
├── app.py                   # Python application module
├── test_app.py              # Unit test suite for app.py
├── troubleshooting-log.md   # Six-step root-cause analysis and fix log for Broken CI
└── lab4-assessment.md       # Lab 4 assessment answers and pipeline explanation
```

## Key Components

### 1. CI Pipeline Troubleshooting (`broken.yml`)
Applied a structured six-step troubleshooting method (Identify, Reproduce, Read Logs, Isolate, Fix, Verify & Document) to resolve four intentional CI errors:
- **YAML Indentation:** Aligned step blocks properly under `steps`.
- **Runner Label:** Corrected `ubuntu-lastest` to `ubuntu-latest`.
- **Repository Checkout:** Added `actions/checkout@v5` so runner jobs can access repository files.
- **Test Target:** Updated the test command from `test_ap.py` to `test_app.py`.

### 2. Secure Secrets Management
- Configured `DEMO_API_KEY` as an encrypted **GitHub Repository Secret** rather than hard-coding credentials in source control.
- Passed the secret into workflow steps via `${{ secrets.DEMO_API_KEY }}` and verified injection without exposing the raw value in logs.

### 3. Automated Infrastructure as Code (`infra/main.tf` & `iac.yml`)
- Uses the **Terraform Local Provider** (`hashicorp/local`) to declaratively generate environment configuration files (`config-dev.txt`) with configurable `environment` and `replicas` variables.
- Automatically executes `terraform fmt -check`, `terraform init`, `terraform validate`, `terraform plan`, and `terraform apply -auto-approve` on changes to `infra/**`.

## Running Locally

**Run Python Unit Tests:**
```bash
python -m unittest test_app.py
```

**Run Terraform Configuration:**
```bash
cd infra
terraform init
terraform plan
terraform apply
```
