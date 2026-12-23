# Terraform Security Scanning

**Gondal Digital Agency** · Cloud & DevOps Engineering · [gondaldigitalagency.com](https://gondaldigitalagency.com)

## 1. Overview
Catching risky infrastructure code with Checkov and GitHub Actions.

**Failed checks: 12 → 0** · **Pipeline tested: pass → fail → pass**

## 2. Architecture
```mermaid
flowchart LR
  A[Developer] --> B[GitHub repo] --> C[GitHub Actions] --> D[fmt, init, validate] --> E[Checkov]
  E --> F[Pass]
  E --> G[Fail]
```

## 3. Terminal Output and Screenshots
```text
$ checkov -f main.tf --compact   # baseline
Passed checks: 10, Failed checks: 12, Skipped checks: 0

$ checkov -f main.tf --compact   # after fixes
Passed checks: 27, Failed checks: 0, Skipped checks: 4
```
![Failed security step](images/failed-scan.jpg)

## 4. Technical Workflow
1. Write Terraform, including an insecure baseline
2. Scan locally with Checkov in AWS CloudShell
3. Fix real risks and document accepted ones
4. Push to GitHub
5. GitHub Actions runs fmt, init, validate and Checkov
6. Run passes or fails

## 5. Testing and Evidence
| Test | Result |
|---|---|
| Local baseline | 10 passed, 12 failed |
| Local after fixes | 27 passed, 0 failed, 4 skipped |
| CI run #1: fixed code | Passed |
| CI run #2: public SSH added | Failed at the Checkov step |
| CI run #3: SSH removed | Passed |

![Pipeline runs](images/pipeline-runs.jpg)

Scan outputs are in [`evidence/`](evidence/).

## 6. Automation Breakdown
Workflow: [`.github/workflows/security.yml`](.github/workflows/security.yml)

| Command | Purpose |
|---|---|
| `terraform fmt -check -diff` | Checks formatting |
| `terraform init -backend=false` | Downloads providers without a state backend |
| `terraform validate` | Checks that the configuration is valid |
| `pip install checkov==3.4.15` | Installs a pinned scanner version |
| `checkov -f main.tf --compact` | Scans; a failed check returns a non-zero exit code |

## 7. Outcomes and Metrics
- Failed checks in the demo configuration: 12 to 0
- 4 risk exceptions, each with a written reason
- Every push and pull request is scanned
- Limit: static analysis only; nothing was applied to AWS
- Limit: a failed run flags a change but does not block it without branch protection

## 8. Links
- [Source code](https://github.com/sherazgondal5212/terraform-security-scan)
- [Pipeline runs](https://github.com/sherazgondal5212/terraform-security-scan/actions)
- There is no live application: this project is a CI security check.

## 9. About
Built by **Muhammad Sheraz Gondal**, Founder & CEO, Gondal Digital Agency.
