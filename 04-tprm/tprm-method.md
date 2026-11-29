# Third-party risk management (TPRM) method: Northbridge Health Ltd (fictional)

**Version:** 0.1 (draft)
**Owner:** Head of Security and Compliance (second line)
**Relationship owner for most vendors:** Head of Operations (first line)
**Supports:** ISO/IEC 27001:2022 Annex A 5.19, 5.20, 5.21, 5.22, 5.23; UK GDPR Article 28; `01-governance/policies/ai-tools-policy.md` rule 5
**Review cycle:** Annually

## 1. Why this exists
Northbridge runs on other companies' systems (AWS, GitHub, an SMS provider and more). A breach at a vendor is still a breach of Northbridge's customers' data. R-006 (SMS provider breach) and R-013 (survey provider ends service) already show this.

## 2. The lifecycle (six stages)
| # | Stage | What happens | Output in this repo |
|---|---|---|---|
| 1 | Identify | List every vendor and what it does for us | `vendor-inventory.csv` |
| 2 | Tier | Decide how much checking each vendor needs | Tier column in the inventory |
| 3 | Assess (due diligence) | Ask questions, read the evidence, score the answers | `vendor-questionnaire.md`, `assessments/` |
| 4 | Contract | Put security and data protection terms in the contract | Contract status column; actions in each assessment |
| 5 | Monitor | Re-assess on a schedule and after any incident or change | Next review column |
| 6 | Exit | Know how to get data back and move away | Exit section in each assessment |

## 3. Tiering rules
Tier by what could go wrong, not by how big or famous the vendor is. Use the highest tier that any question matches.

| Tier | Test | Due diligence | Review |
|---|---|---|---|
| 1 Critical | Holds or processes patient data, OR Northbridge cannot run for more than a day without it | Full questionnaire, certificates and reports read, contract terms checked, exit plan written | Every 12 months, and after any incident |
| 2 Important | Holds confidential company data or source code, OR staff would be badly disrupted for days | Questionnaire (starred questions only), certificate check | Every 24 months |
| 3 Low | No personal data and no confidential data, and we can switch within a week | Short check (4 questions), contract read once | Every 36 months, or when scope changes |

## 4. Scoring an assessment
Each question gets one score:
- **2 = Met**: evidence seen (a certificate, a report, a contract clause)
- **1 = Partly met**: the vendor says yes but no evidence, or only some of it is covered
- **0 = Not met, or unknown**: no answer, no evidence, or the answer is no
- **N/A = not relevant**, with a reason

Total the scores, then decide. Scoring needs the vendor's answers. A desk review from public documents (used for AWS and GitHub) records Met, Partly or Not checked per area instead, because public pages cannot answer every question. The decision is a judgement. The score informs it and does not replace it.

| Result | Decision | Who decides |
|---|---|---|
| Any Tier 1 question on personal data or breach notification scored 0 | Approve with conditions at best. Conditions need a date | Head of Security and Compliance, informed to DPO |
| 75% or more, no critical gaps | Approve | Head of Operations |
| 50-74% | Approve with conditions (named actions, owners, dates) | Head of Security and Compliance |
| Below 50% | Do not approve until fixed. Residual risk goes in the register | CEO if the vendor is already in use |

## 5. Rules that always apply
1. A vendor that touches personal data needs a written data processing agreement (UK GDPR Article 28) before go-live. No agreement means no patient data goes to that vendor.
2. Assess before buying, not after. AI vendors must be assessed before procurement (AI tools policy, rule 5).
3. Findings that matter go into the risk register with an ID, owner and due date. A finding that only lives in an assessment file gets forgotten.
4. Confidential vendor reports (SOC 2 reports are usually under NDA) are NEVER committed to this public repo. Record only that they were reviewed, the date and the reviewer.
5. Public information is a start, not proof. Mark which answers come from public documents and which from vendor-supplied evidence.

## 6. Roles
| Role | Responsibility |
|---|---|
| Head of Operations | Owns the relationship and the contract. Runs renewals |
| Head of Security and Compliance | Owns this method. Runs and challenges assessments |
| DPO | Checks data processing agreements and international transfers |
| CTO | Confirms technical answers for technology vendors |
| CEO | Accepts High or Critical vendor risk |

## 7. Assumption to confirm
Northbridge sells to about 140 clinics. This file assumes the clinics decide why patient data is used (controllers) and Northbridge handles it for them (processor). If so, vendors that touch patient data are sub-processors, and clinic contracts must allow them. The DPO must confirm this. It is a lab assumption, not a stated fact.

## 8. Limits
- Questionnaires and certificates show what a vendor says and what an auditor saw at a point in time. They do not prove the vendor is secure today.
- The questionnaire here is a short version written for this lab. It is not the full Cloud Security Alliance CAIQ (see `vendor-questionnaire.md`).
