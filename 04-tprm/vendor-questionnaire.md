# Vendor security questionnaire: Northbridge Health Ltd

**Based on:** the 17 domains of the Cloud Security Alliance Cloud Controls Matrix (CCM) v4, which the CSA's CAIQ turns into yes/no questions. The full CAIQ v4 has 261 questions (v4.0.x) and later versions have more. A shorter CAIQ-Lite also exists. This file is a 24-question short version written for this lab, not the CAIQ itself. For a real Tier 1 vendor you would ask for their published CAIQ or STAR entry as well.

**How to use:** Tier 1 vendors answer all 24. Tier 2 answer the starred (★) questions. Tier 3 answer the four marked (S).

**Scores:** 2 = Met (evidence seen), 1 = Partly, 0 = Not met or unknown, N/A with a reason. See `tprm-method.md` section 4.

| # | Domain (CCM) | Question | Tier 2 | Tier 3 | Evidence to ask for |
|---|---|---|---|---|---|
| 1 | Governance, Risk and Compliance | Do you hold an independent security certification or audit report (ISO/IEC 27001, SOC 2 Type II)? | ★ | S | Certificate with scope and expiry date, or report period |
| 2 | Governance, Risk and Compliance | Does the certificate or report scope cover the exact service we use? | ★ |  | Scope statement |
| 3 | Governance, Risk and Compliance | Do you have a named person responsible for information security? |  |  | Name or role |
| 4 | Data Security and Privacy Lifecycle | Where is our data stored and processed (country and region)? | ★ | S | Written statement or documentation |
| 5 | Data Security and Privacy Lifecycle | Do you sign a data processing agreement that meets UK GDPR Article 28? | ★ |  | Signed agreement or standard terms |
| 6 | Data Security and Privacy Lifecycle | Which sub-processors do you use, and do you tell us before adding one? | ★ |  | Sub-processor list and notice process |
| 7 | Data Security and Privacy Lifecycle | If data leaves the UK, what legal mechanism covers the transfer? | ★ |  | UK adequacy basis, UK IDTA or UK Addendum |
| 8 | Data Security and Privacy Lifecycle | How long do you keep our data, and how is it deleted when we leave? | ★ | S | Retention and deletion terms |
| 9 | Cryptography and Key Management | Is our data encrypted in transit and at rest? | ★ |  | Documentation |
| 10 | Identity and Access Management | Is MFA required for your staff who can reach our data? |  |  | Policy or audit statement |
| 11 | Identity and Access Management | Can we require MFA and single sign-on for our own users? | ★ |  | Product documentation |
| 12 | Security Incident Management | Will you tell us about a breach affecting our data, and within what time? | ★ |  | Contract clause with a number of hours |
| 13 | Security Incident Management | Do you test your incident response plan? |  |  | Summary of last test |
| 14 | Logging and Monitoring | Do we get audit logs of our own users' activity? | ★ |  | Product documentation |
| 15 | Business Continuity and Resilience | Do you publish uptime commitments, and what happens if you fail them? | ★ |  | Service level agreement |
| 16 | Business Continuity and Resilience | Do you back up our data and test restores? |  |  | Statement and last test date |
| 17 | Supply Chain Management | Do you assess your own critical suppliers? |  |  | Statement |
| 18 | Threat and Vulnerability Management | Do you patch known flaws on a set timescale and test your systems for weaknesses? |  |  | Policy and last test summary |
| 19 | Audit and Assurance | Will you answer our security questions and allow us to audit you or review your audit reports? | ★ |  | Contract clause |
| 20 | Human Resources | Are your staff background checked and trained in security? |  |  | Statement |
| 21 | Application and Interface Security | Do you have a way for researchers to report security flaws? |  |  | Disclosure policy |
| 22 | Interoperability and Portability | Can we export all our data in a usable format? | ★ | S | Documentation |
| 23 | Interoperability and Portability | What notice and help do you give if you end the service? | ★ |  | Contract clause |
| 24 | Governance, Risk and Compliance | Has the vendor had a public breach in the last 3 years, and what did it do about it? | ★ |  | News search and vendor response |

The four Tier 3 questions (S) are 1, 4, 8 and 22. A vendor that holds personal data is never Tier 3 (see `tprm-method.md` section 3), so breach notification is not needed at that tier.

## Maximum scores
- Tier 1: 24 questions x 2 = 48 points
- Tier 2: 16 starred questions x 2 = 32 points
- Tier 3: 4 questions x 2 = 8 points
