# Exception log and escalation framework

Example records only; no customer, account or transaction identifiers.

| Exception ID | Branch | Category | Age (business days) | Priority | Status | Owner | Next action |
|---|---|---|---:|---|---|---|---|
| EX-001 | B01 | Missing evidence | 0 | Routine | Open | Branch lead | Retrieve approved evidence |
| EX-002 | B03 | Unexplained difference | 1 | Urgent review | Investigating | Central operations | Validate source and escalate under approved policy |
| EX-003 | B04 | Timing discrepancy | 2 | Routine | Pending review | Operations analyst | Confirm posting timing and request checker review |

## Workflow

```mermaid
flowchart LR
 A[Open and classify] --> B[Assign owner and due date]
 B --> C[Investigate and attach evidence]
 C --> D[Independent review]
 D -->|Reject| C
 D -->|Accept| E[Close with reason and evidence]
 B --> F[Escalate if overdue or critical]
 F --> C
```

## Practical rules

- Start ageing from the date identified; record both original due date and approved revision.
- Critical exceptions trigger immediate escalation under approved procedures, irrespective of age.
- Never close an exception simply to improve a KPI. Closure requires supported resolution and independent review where required.
- Daily review: open count, age buckets, cases past approved due date, ownership gaps and critical issues.
- Weekly review: recurring cause categories, follow-up actions and training needs.

## Reusable log

| ID | Open date | Branch | Category | Description | Priority | Due date | Owner | Status | Escalation date | Evidence / closure approval | Close date |
|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | Open | | | |
