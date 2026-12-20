# Day 4 – Lab 4: Assessment Questions & Extension Summary

## Part D: Lab Assessment Questions

### 35. What is the purpose of `actions/checkout`?
It clones (downloads) your GitHub repository's files onto the temporary GitHub Actions runner so subsequent workflow steps can read and execute your code and tests.

### 36. What happens when the runner label is incorrect?
GitHub Actions cannot find a matching runner environment to execute the job, leaving the workflow stuck in a **Queued** state until it times out or is manually canceled.

### 37. Why is YAML indentation important?
YAML uses spaces to define hierarchy and parent-child relationships; incorrect indentation breaks the file structure and causes GitHub Actions to reject the workflow with a syntax error before running.

### 38. What is the difference between `terraform plan` and `terraform apply`?
`terraform plan` creates an execution preview showing what resources will be added, changed, or destroyed without modifying anything, while `terraform apply` actually executes those changes.

### 39. Why should we use GitHub Secrets?
GitHub Secrets encrypt sensitive values (such as API keys, tokens, and passwords) outside of source control so credentials are never exposed in Git history or to unauthorized users.

### 40. How do we access a GitHub Secret inside a workflow?
Using the `${{ secrets.SECRET_NAME }}` expression (for example, `${{ secrets.DEMO_API_KEY }}`), typically mapped into a step's `env:` block.

### 41. What does `terraform init` do?
It initializes the Terraform working directory, configures the backend, and downloads the required provider plugins (such as `hashicorp/local`).

### 42. What is Terraform State?
Terraform State (`terraform.tfstate`) is a record mapping your Terraform configuration blocks to the real-world resources that Terraform has created and manages.

### 43. Why is remote state important in production?
GitHub-hosted runners are temporary and destroyed after every job. Storing state in a persistent remote backend (like AWS S3, Azure Storage, or Google Cloud Storage) with state locking ensures future runs know what infrastructure already exists and prevents concurrent runs from corrupting state.

### 44. Why should we not print secrets in GitHub Actions logs?
Workflow logs are visible to repository collaborators and stored in run history; printing a secret exposes sensitive credentials even if log masking is attempted.

---

## Practical Extension Challenge 4: End-to-End Pipeline Explanation

1. **Code Commit & Push**: A developer modifies `infra/main.tf` or `.github/workflows/iac.yml` and pushes the commit to the `main` branch on GitHub.
2. **Workflow Trigger**: GitHub Actions detects the file path change matching `on.push.paths` (`infra/**` or `.github/workflows/iac.yml`) and provisions a fresh `ubuntu-latest` virtual runner.
3. **Repository & Tool Setup**: `actions/checkout@v5` downloads the repository files onto the runner, and `hashicorp/setup-terraform@v3` installs the Terraform CLI.
4. **Validation & Provisioning**: Working inside the `infra/` directory, Terraform verifies code style (`fmt -check`), downloads the Local Provider (`init`), checks syntax (`validate`), previews resource creation (`plan`), and writes `config-staging.txt` (`apply -auto-approve`).
5. **Verification & Secret Injection**: The runner prints the generated configuration file (`cat config-staging.txt`) to verify the output and securely injects `secrets.DEMO_API_KEY` into an environment variable to check its character length without exposing the secret value in the logs.
