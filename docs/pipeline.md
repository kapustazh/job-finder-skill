# Job-search pipeline and module map

`job-finder-skill` is one installable skill covering the complete search and each
individual stage. Candidate preferences determine the target roles and criteria;
the pipeline does not prescribe a profession, country, schedule or contract.

[Download the workflow as SVG](pipeline.svg). Mermaid diagrams below are the
editable source; regenerate the export after changing the workflow.

## Complete workflow

```mermaid
flowchart LR
    A[CV, preferences and saved context] --> B[Find and verify vacancies]
    B --> C[Compare role and candidate evidence]
    C --> D[Shortlist and explain conditions]
    D --> E[Check company contact history]
    E --> F[Tailor documents and prepare drafts]
    F --> G[User review and controlled submission]
    G --> H[Reconcile tracker and employer replies]
    H --> I[Save progress and next actions]
    I --> A
```

A user can enter with a vacancy, an existing CV/letter, a draft, a request to audit
replies or a saved checkpoint. Start at that stage. Independent editing and
evaluation do not require new outreach; preparing new company contact does.

## Contact and review decisions

```mermaid
flowchart TD
    A[New outreach requested] --> B{Ledger and relevant mail history complete?}
    B -->|No or uncertain| X[Stop outreach; continue independent work]
    B -->|Yes| C{Prior company contact?}
    C -->|No| D[Prepare requested documents and unsent draft or form]
    C -->|Yes| E{New explicit request to contact this company again?}
    E -->|No| X
    E -->|Yes| D
    D --> F[Verify actual files, attachments and draft or form]
    F --> G[User review]
    G -->|Changes requested| D
    G -->|Draft or prepare only| H[Keep Preparing; no sent date]
    G -->|Send explicitly authorized| I[Recheck contact history immediately before action]
    I -->|Blocked or uncertain| X
    I -->|Allowed| J[Send or submit; inspect external evidence]
    J --> K[Immediately log contact and verify ledger write]
    K --> L[Reconcile status and save checkpoint]
```

Any timeout, uncertain result or ledger-write failure stops further outreach until
external evidence is reconciled. A bounced message remains prior contact. When a
user sends the draft themselves, find and log the actual sent item before changing
status or preparing further outreach. Employer requests do not override contact rules.

## Module responsibilities

| Module | Input → result | Required capabilities |
| --- | --- | --- |
| [Setup and continuity](../skills/job-finder-skill/references/setup.md) | Candidate material, preferences and prior progress → private profile/checkpoint | Chat/files; selected storage when saving |
| [Search and evaluation](../skills/job-finder-skill/references/search.md) | Candidate criteria or supplied vacancy → sourced opportunities and fit/gap explanations | Web access for live verification |
| [Document editing](../skills/job-finder-skill/references/editing.md) | Source documents and role → tailored/revised text, reasons and factual questions | Chat/files; export tools for requested formats |
| [Application preparation](../skills/job-finder-skill/references/applications.md) | Reviewed content → actual files, unsent draft or prepared form | Document/email/browser tools as requested; contact-history gate |
| [Tracking and replies](../skills/job-finder-skill/references/tracker.md) | Sent evidence, replies, ledger and existing records → reconciled status, counts and next actions | Mail/history access and chosen tracker as needed |

Candidate facts come from their material and explicit corrections. The vacancy
provides requirements. Published terms, candidate proposals and employer agreements
remain distinct. The contact ledger records prior outreach; the application tracker
records status and statistics. A private checkpoint connects sessions and devices.

See [practical interaction examples](workflow.md) for the day-to-day experience.
