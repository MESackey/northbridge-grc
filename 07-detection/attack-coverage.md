# ATT&CK coverage: five techniques for Northbridge Health

Version used: MITRE ATT&CK Enterprise v20.1 (current in November 2026). Checked 28 Nov 2026 against attack.mitre.org.

## 1. What a SIEM is (plain language)

A SIEM (Security Information and Event Management) system does three jobs:

1. Collect: pulls logs from many places (AWS CloudTrail, sign-ins, firewalls, laptops) into one store.
2. Detect: runs rules over those logs, for example "a CloudTrail trail was stopped".
3. Alert: tells a named person when a rule fires, so someone acts.

Northbridge has none of this deployed. R-018 records the gap: CloudTrail logs exist but nobody is alerted. This file is the design input for the detection rules R-018 plans to build.

## 2. ATT&CK change you must know (v19, April 2026)

- Defense Evasion was split into two tactics: Stealth (TA0005) and Defense Impairment (TA0112).
- T1562 Impair Defenses was revoked and merged into T1685 Disable or Modify Tools. Old sub-technique T1562.008 (Disable or Modify Cloud Logs) is now T1685.002 Disable or Modify Cloud Log.
- Older blogs, scanners and rule packs still say T1562. Always check the ID against attack.mitre.org before using it.

## 3. Coverage table

| # | Technique (v20.1) | Tactic | Risk ID | Preventive control (exists today) | Detective rule (to build) | Gap |
|---|---|---|---|---|---|---|
| 1 | T1078.004 Valid Accounts: Cloud Accounts | Initial Access (also other tactics) | R-016, R-002 | MFA on every console user and root (Day 18 evidence, 4 of 4 pass). Not enforced by policy. | CloudTrail `eventName = ConsoleLogin`, `responseElements.ConsoleLogin = Success` and (`additionalEventData.MFAUsed = No` or `userIdentity.type = Root`). Alert at once. | Nothing alerts today (R-018). No policy denies actions until MFA is used (R-016 planned). Field names vary: check `MFAUsed` and `MfaType` in real events. |
| 2 | T1530 Data from Cloud Storage | Collection | R-001, R-014 | Block Public Access and encryption in the s3-secure module; four-scanner pipeline blocks insecure Terraform. | CloudTrail management events `PutBucketPublicAccessBlock`, `DeleteBucketPublicAccessBlock`, `PutAccountPublicAccessBlock`, `DeleteAccountPublicAccessBlock`, `PutBucketPolicy`, `PutBucketAcl`. | Nobody can see who reads files: no S3 data events or access logging (R-014). Modules are not deployed to production. |
| 3 | T1566 Phishing | Initial Access | R-002, R-005 | MFA using authenticator app; annual awareness training. | No cloud rule catches the email itself. Detect the result: sign-in from a new country or IP after a phish (ConsoleLogin `sourceIPAddress`), plus staff reports to a mailbox. | No email gateway logs in any SIEM. No phishing simulations yet (R-002 planned). Authenticator-app MFA can still be phished. |
| 4 | T1190 Exploit Public-Facing Application | Initial Access | R-008 | Dependabot for GitHub Actions; Trivy, Semgrep, Checkov in the pipeline. | Web application firewall and load balancer logs for exploit patterns (for example repeated 4xx/5xx from one source). | No WAF or load balancer logs collected. No scanning of application libraries (SCA) yet (R-008 planned). Pipeline scans infrastructure code, not running systems. |
| 5 | T1685.002 Disable or Modify Cloud Log (was T1562.008) | Defense Impairment (TA0112) | R-018, R-014 | None that stops it: no policy restricts who can stop CloudTrail. | CloudTrail `StopLogging`, `DeleteTrail` (both listed on the ATT&CK page) plus `UpdateTrail` and `PutEventSelectors` (added by me, not on the ATT&CK page). Alert at once. | The CloudTrail trail was tested, not deployed. If the attacker stops logging, the rule above goes blind: send logs to a second account or log bucket with restricted deletion. |

## 4. Reading the gaps

- Rows 1, 2 and 5 depend on the same fix: deploy CloudTrail, send it to CloudWatch Logs and add alarms (R-018). One build closes three gaps.
- Row 5 matters most: an attacker who stops logging blinds every other rule.
- Row 3 cannot be fixed with cloud logs alone. It needs email security tooling and training (R-002).
- Row 4 needs two things the pipeline does not yet do: dependency scanning (SCA) and web traffic logs.

## 5. Limits of this work

- These are designs, not deployed rules. Nothing has been tested against real attack traffic.
- Five techniques is a sample, not full coverage. The ATT&CK Enterprise matrix has hundreds.
- The Navigator layer shades techniques by my own judgement of coverage (see below), not by measured results.

Navigator layer score key: 0 = no detection, 1 = detection designed only, 2 = detection deployed (none yet).
