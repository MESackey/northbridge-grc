# Vendor assessment: SMS provider (V-006)

| Item | Detail |
|---|---|
| Date | 28 November 2026 |
| Assessor | Head of Security and Compliance |
| Type | Pre-assessment from Northbridge's own records. The provider is fictional and has answered nothing |
| Tier | 1 (Critical): holds patient phone numbers (AS-006, AS-016) |
| Linked risk | R-006 (High, residual score 12) |
| Source of facts | `02-risk/register.csv` R-006, `05-asset-cmdb/asset-register.csv`, `03-compliance/soa.csv` A.5.19 and A.5.20 |

## What we know from our own records
| Question (from `vendor-questionnaire.md`) | Score | Basis |
|---|---|---|
| 5. Article 28 data processing agreement? | 0 | R-006 lists only a standard contract with a basic confidentiality clause. No data processing agreement is on file |
| 12. Breach notification and time? | 0 | No notification timescale in the contract. R-006 plans one |
| 19. Audit and questions allowed? | 1 | R-006 mentions enforcing a vendor audit clause, so a clause may exist. Wording not checked |
| 6. Sub-processors? | 0 | Not recorded |
| 4. Data location? | 0 | Not recorded |
| All other questions | Not asked | Questionnaire not yet sent |

Provisional score: 1 of 10 on the five questions we can answer from our own records. This is a record of what is missing, not a measure of how secure the provider is.

## Why this is serious
- Under UK GDPR Article 28(3), a processor must be bound by a contract that covers set terms, including security, confidentiality, sub-processors, assistance with breaches and deletion or return of data. A basic confidentiality clause alone is unlikely to meet this. The DPO must confirm.
- If Northbridge is a processor for the clinics (assumption, see `tprm-method.md` section 7), this provider is a sub-processor. Clinic contracts then need to allow it, and Northbridge must pass the same data protection duties down to it.
- A processor must tell the controller about a personal data breach without undue delay (Article 33(2)). Without a stated number of hours in the contract, Northbridge could learn of a breach too late to meet its own duties and the clinics' 72-hour ICO deadline. This links to R-010.

## Actions
| # | Action | Owner | Due |
|---|---|---|---|
| 1 | Send the questionnaire to the provider. Ask for certificates, sub-processor list and data location | Head of Operations | 2026-12-15 |
| 2 | DPO checks the current contract against Article 28(3) and lists the gaps | DPO | 2026-12-15 |
| 3 | Sign a data processing agreement with a breach notification time. Proposal: 24 hours (a recommendation, not a legal rule) | Head of Operations | 2027-01-31 |
| 4 | Check clinic contracts allow this sub-processor | DPO | 2027-01-31 |
| 5 | Re-assess when the provider has answered. Update R-006 | Head of Security and Compliance | 2027-01-31 |

## Exit
Not recorded. Ask: how quickly can patient numbers be deleted, how do we get them back, and who else can send reminders if this provider stops? Without a second provider, reminders stop and no-shows rise.

## Decision
**Approve with conditions, short fuse.** Keep sending reminders while the conditions are met by 31 January 2027. No new patient data flows to this provider until the data processing agreement is signed. If the DPO finds Article 28 breached and the agreement is not signed by the due date, escalate to the CEO.

## Limits
- The provider is fictional. This file records gaps in Northbridge's own paperwork. No vendor answers are invented.
- The scores cover only what Northbridge's records show.
