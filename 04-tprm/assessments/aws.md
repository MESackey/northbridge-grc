# Vendor assessment: AWS (V-001)

| Item | Detail |
|---|---|
| Date | 28 November 2026 |
| Assessor | Head of Security and Compliance |
| Type | Desk review of AWS public documents. Not a questionnaire. AWS has not answered anything for us |
| Tier | 1 (Critical): holds patient data and the platform cannot run without it |
| Service | Hosting for the scheduling platform, patient database and ML feature (AS-001, AS-004, AS-005, AS-008, AS-009) |
| Linked risks | R-001, R-003, R-014, R-015, R-018 |

## What we checked and found
Status key: Met = an official AWS document says so. Partly = said, but detail or evidence still missing. Not checked = not looked at in this review.

| Area | Status | Finding |
|---|---|---|
| Independent assurance | Partly | AWS says its SOC reports, PCI attestation and certifications from accreditation bodies are available to customers in AWS Artifact. We have not downloaded them, so scope and dates are unverified |
| Data location | Met | Customers choose the AWS Region where content is stored. A UK region exists. AWS states it will not move or replicate content outside the chosen Region without the customer's agreement. Northbridge uses London (eu-west-2) |
| Data processing agreement | Met (public terms) | AWS states its GDPR Data Processing Addendum, including Standard Contractual Clauses, applies automatically to customers subject to GDPR, and its UK GDPR Addendum applies to UK customer data. The DPO has not reviewed the wording |
| Sub-processors | Partly | AWS publishes a sub-processors page. We have not checked how and when AWS tells customers about changes |
| Shared responsibility | Met | AWS states security OF the cloud is AWS's job and security IN the cloud (configuration, access, encryption choices) is the customer's. This is why R-001, R-014, R-015 and R-016 sit with Northbridge, not AWS |
| Encryption, incident notification, audit rights, exit | Not checked | Needs the contract terms and AWS Artifact reports |

## Findings that matter
1. AWS is the biggest single dependency. Everything runs there. If AWS has a long outage or Northbridge loses account access, there is no second provider. (Concentration risk. R-003 covers outage only partly.)
2. Most Northbridge cloud risks in the register are our own configuration, not AWS's. AWS's certificates do not fix an open bucket.
3. The assurance evidence is unread. Until someone reads the SOC 2 report and its complementary user entity controls, this is "AWS says so", not "we checked".

## Actions
| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Log in to AWS Artifact, list the available reports and certificates, record names and dates. Do NOT copy reports into this repo (they are under NDA) | Head of Security and Compliance | 2026-12-15 |
| 2 | Read the SOC 2 report: auditor opinion, exceptions, and the customer controls Northbridge must have | Head of Security and Compliance | 2027-01-31 |
| 3 | DPO reviews the AWS GDPR DPA and UK GDPR Addendum and confirms transfer position and sub-processor notice | DPO | 2027-01-31 |
| 4 | Write a short exit and resilience note: what must be rebuilt elsewhere, and how long it would take | CTO | 2027-03-31 |

## Exit
Data can be exported from storage and databases, but moving the platform to another provider means rebuilding the infrastructure (the Terraform modules are AWS-specific). Estimated effort is not yet recorded. Action 4 covers this.

## Decision
**Approve with conditions.** Continue use. Conditions are actions 1 to 3 above, due by 31 January 2027.

## Limits
- Public documents show what AWS commits to. They do not show what AWS actually does.
- AWS terms change. Check the version date when the DPO reviews.

## Sources
- AWS Compliance FAQs: https://aws.amazon.com/compliance/faq/
- AWS EU Data Protection: https://aws.amazon.com/compliance/eu-data-protection/
- AWS Data Privacy FAQ: https://aws.amazon.com/compliance/data-privacy-faq/
- AWS Data Protection and Privacy: https://aws.amazon.com/compliance/data-protection/
- AWS financial services UK compliance centre (UK GDPR Addendum is part of the Service Terms): https://aws.amazon.com/financial-services/security-compliance/compliance-center/gb
