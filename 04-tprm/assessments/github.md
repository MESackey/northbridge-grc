# Vendor assessment: GitHub (V-002)

| Item | Detail |
|---|---|
| Date | 28 November 2026 |
| Assessor | Head of Security and Compliance |
| Type | Desk review of GitHub public documents. GitHub has answered nothing for us |
| Tier | 2 (Important): holds source code and the deployment pipeline. No patient data |
| Why not Tier 1 | No patient data, and the live platform keeps running if GitHub is down |
| Why not lower | A compromised GitHub could push malicious infrastructure code that reaches production |
| Service | Source code, CI/CD, four security scanners, branch protection (AS-014) |
| Linked risk | R-008 |

## What we checked and found
| Area | Status | Finding |
|---|---|---|
| Independent assurance | Partly | GitHub's documentation lists SOC 2 Type 2, ISO/IEC 27001:2022 certification, CSA STAR Level 2 certification and a CSA CAIQ Level 1 self-assessment among its compliance reports. We have not read them. The documentation says enterprise owners access the reports in enterprise settings, so a lower plan may not get them |
| Currency of reports | Not checked | A GitHub post from December 2024 covers a SOC 2 Type II period of April to September 2024. We must check the current report period |
| Data processing terms | Partly | GitHub states a Data Protection Agreement governs its relationship with the data controller and publishes a standard one. DPO has not reviewed it |
| Data location and transfers | Not checked | Northbridge has not confirmed where GitHub stores its data or which UK transfer mechanism applies |
| Incident notification, exit | Not checked | Not reviewed |

## Findings that matter
1. Supply chain risk is real. In March 2026 the Trivy GitHub Action was compromised and tags were rewritten for about 12 hours. Northbridge's pipeline now pins actions to full commit SHAs and uses a seven-day Dependabot cooldown (Days 19 and 20). That is a Northbridge control, not a GitHub one.
2. GitHub's certificates do not cover how Northbridge configures GitHub. Rulesets, required checks and secret scanning are our settings.
3. Plan level matters. Without an Enterprise plan the compliance reports may not be available to us.

## Actions
| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Confirm Northbridge's GitHub plan and whether compliance reports are available | CTO | 2026-12-15 |
| 2 | Read the current SOC 2 Type II report and note exceptions | Head of Security and Compliance | 2027-01-31 |
| 3 | DPO reviews the Data Protection Agreement and confirms data location and transfer mechanism | DPO | 2027-01-31 |
| 4 | Keep pinned action SHAs, required checks and the Dependabot cooldown in place | CTO | Ongoing |

## Exit
Git is distributed, so every clone holds the full history. The workflows (`.github/workflows`), rulesets and CODEOWNERS are GitHub-specific and would need rebuilding on another platform. Rebuild effort is not yet estimated.

## Decision
**Approve with conditions.** Continue use. Conditions are actions 1 to 3, due by 31 January 2027.

## Limits
- Public documents show commitments, not performance.
- The data location answer is an assumption (see inventory) until action 3 is done.

## Sources
- GitHub compliance reports for enterprises: https://docs.github.com/fr/enterprise-cloud@latest/admin/overview/accessing-compliance-reports-for-your-enterprise
- GitHub SOC reports announcement (December 2024): https://github.blog/changelog/2024-12-06-the-latest-github-and-github-copilot-soc-reports-are-now-available/
- GitHub general privacy statement (Data Protection Agreement): https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement
- Trivy compromise and the pinning response: Day 19 pipeline hardening (`.github/workflows/security.yml`)
