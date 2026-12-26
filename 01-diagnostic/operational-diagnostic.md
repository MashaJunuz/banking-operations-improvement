# Operational diagnostic

## Problem statement

Six fictional branches prepare one closing pack per business day. The four-week baseline represents 120 branch-days (six branches × 20 business days). Manual preparation and inconsistent supporting evidence cause avoidable rework, and some packs reach independent review late.

| Baseline measure | Sample numerator / denominator | Result |
|---|---|---:|
| Same-day verified close | 108 / 120 eligible branch-days | 90.0% |
| Packs returned for rework | 36 / 120 packs | 30.0% |
| Evidence completeness | 115 / 120 final packs | 95.8% |
| Median preparation time | Assumed median across 120 observed packs | 52 min |

## Root-cause analysis

For illustration, assign each of the 36 returned packs one primary cause, avoiding double counting.

| Primary cause | Returned packs | Share | Cumulative share |
|---|---:|---:|---:|
| Missing authorisation evidence | 14 | 38.9% | 38.9% |
| Inconsistent transaction references | 10 | 27.8% | 66.7% |
| Missing supporting attachments | 8 | 22.2% | 88.9% |
| Posting cut-off timing discrepancy | 4 | 11.1% | 100.0% |
| **Total** | **36** | **100.0%** | |

## Interpretation and priority

The top two categories account for 24 of 36 returned packs (66.7%). Prioritise a mandatory evidence checklist and consistent transaction references; include attachment checks and clear timing rules in the same standard.

| Hypothesis to validate | Validation method |
|---|---|
| Checklist varies between branches | Compare existing blank checklists and observe preparation |
| References are copied manually and inconsistently | Review anonymised or synthetic error examples |
| Review happens too late | Compare preparation and checker timestamps |
| Staff have unclear escalation ownership | Interview branch preparers, checkers and central operations |

## Scope and safeguards

In scope: daily branch closing pack, exception tracking, evidence and independent review. Out of scope: changes to accounting policy, core banking systems or reconciliation tolerances. Investigate differences rather than forcing balancing adjustments. The process owner and risk/control owner approve any operational changes before pilot.

All numbers and findings are fictional hypotheses and sample inputs, not evidence from a real bank.
