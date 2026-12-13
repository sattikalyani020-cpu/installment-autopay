# Installment autopay with charge safety locks

**Status:** Running  
**Stack:** Zapier code workflows, payment processor, Google Sheets, Slack

## Purpose
Collects due installments on signed payment plans and reports the rest to the team.

## What makes it different
Locks each installment before charging, charges once, and leaves unknown results for a person to review.

## Why it was built
Due installments had to be tracked and collected manually.

## Flow
```mermaid
flowchart TD
 A[Read payment schedule] --> B{Next unpaid installment}
 B -- Past due or locked --> F[Flag for attention]
 B -- Due soon --> R[Reminder list]
 B -- Due today and checks pass --> L[Lock installment]
 L --> C[Charge once]
 C -- Paid --> P[Mark paid]
 C -- Failed --> X[Mark failed]
 C -- Unknown --> M[Manual review]
 F & R & P & X & M --> D[Daily team digest]
```

## Edge cases handled
- Requires a signed agreement, contact details and an amount within limits
- Locked installments are not charged again
- Every run is reported

_Generalized case study. No client data, credentials or configuration._
