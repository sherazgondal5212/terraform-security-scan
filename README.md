# Terraform Security Scanning with Checkov

Demo: scan insecure Terraform, fix the findings, and enforce the scan in CI.

| Scan | Passed | Failed | Skipped |
|---|---|---|---|
| Baseline | 10 | 12 | 0 |
| After fixes | 27 | 0 | 4 |

Skip reasons are recorded in `main.tf`. Scan output is in `evidence/`.

**Scope:** static analysis only. This code has not been applied to AWS.
