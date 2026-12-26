# Current-state vs future-state process maps

## Current state (illustrative)

```mermaid
flowchart TD
 A[Collect daily totals and evidence] --> B[Prepare local spreadsheet and pack]
 B --> C[Send to independent checker]
 C --> D{Complete and consistent?}
 D -->|No| E[Return by email for rework]
 E --> B
 D -->|Yes| F[Record review]
 F --> G[Store pack and separately log remaining differences]
```

Pain points: different branch templates; missing evidence discovered late; multiple email handoffs; no consistent visibility of open exceptions.

## Proposed future state

```mermaid
flowchart TD
 A[Retrieve authorised source records] --> B[Prepare standard close pack]
 B --> C[Check totals references and evidence]
 C --> D{Difference identified?}
 D -->|Yes| E[Open exception assign owner and escalation]
 D -->|No| F[Submit pack for independent review]
 E --> F
 F --> G{Reviewer accepts pack and disposition?}
 G -->|No| H[Return with coded reason and action]
 H --> B
 G -->|Yes| I[Record verified close and retain evidence]
 I --> J[Track open exceptions and report KPIs]
```

An accepted pack may contain an explicitly documented, independently reviewed and escalated open exception, if permitted by the institution's approved process. It does not imply the difference has been resolved. Critical control failures cannot be accepted as completed.

## Process changes and controls

| Change | Operational benefit | Control preserved |
|---|---|---|
| Standard pack with required fields | Less variation and rework | Approved evidence and references |
| First-pass completeness check | Earlier defect detection | Source-record verification |
| Structured reason codes | Actionable defect patterns | Traceable correction history |
| Shared exception register | Visible ownership and ageing | Independent closure approval |
| Scheduled checker coverage | Timely review | Segregation of preparer and checker |

Track first-pass quality and same-day close together. A faster close is not acceptable if evidence completeness or independent review deteriorates.
