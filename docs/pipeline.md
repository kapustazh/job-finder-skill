# Pipeline and module map

The package contains one installable skill, `work-pipeline`. Its references are
task-specific instructions, not separate services or autonomous agents. Mermaid
renders these diagrams directly on GitHub; no diagram server is required.

[Download the complete diagram as SVG](pipeline.svg). The Markdown diagrams below
are the editable source. Regenerate the SVG after changing the current workflow.

## Starting point

Before this revision, the project already supported a broad application workflow:

```mermaid
flowchart LR
    A[CV and preferences] --> B[Reusable private profile]
    B --> C[Find and verify jobs]
    C --> D[Tailor CV and cover letter]
    D --> E[Email draft or prepared form]
    E --> F[Track applications and replies]
```

Single-vacancy adaptation was already possible without every stage. The revision
makes document editing an explicit first-class entry, adds explained changes and
translation guidance, and strengthens company-wide contact protection.

## Current workflow

```mermaid
flowchart TD
    A[User request and source material] --> B{Requested task}
    B -->|Edit an existing document| C[Read source facts and editing brief]
    B -->|Find work| S[Read profile and verify live vacancies]
    B -->|Prepare new outreach| G{Ledger and Gmail history complete?}
    S --> V[Relevant verified or conditional leads]
    V -->|CV revision only| C
    V -->|New outreach requested| G
    G -->|No or uncertain| X[Stop outreach; independent editing remains available]
    G -->|Yes| H{Prior contact with this company?}
    H -->|No| C
    H -->|Yes| R{User directly requested repeat contact with this company?}
    R -->|No| X
    R -->|Yes| C
    C --> D[Edit, tailor or translate without inventing facts]
    D --> E[Revised text, important changes and open questions]
    E --> U[User review]
    U -->|Revise| D
    U -->|Text only| T[Return usable document]
    U -->|File requested| F[Export, render and inspect PDF or DOCX]
    F --> P[Save to selected private storage and verify]
    U -->|Native draft requested| J[Recheck history gate; create or update unsent draft]
    J --> K[Verify recipient, body and actual attachments]
    K --> L[Preparing status; no sent date]
    K -->|Send explicitly authorized| Q[Recheck company history immediately before action]
    Q -->|Blocked or unclear| X
    Q -->|Allowed| M[Send or submit and inspect external evidence]
    M --> N[Immediately update contact ledger and verify readback]
    N --> O[Reconcile application tracker and report actual outcome]
```

Any timeout, uncertain result or ledger-write failure stops further outreach until
sent mail or portal evidence is reconciled. Draft creation is never proof of sending.
If a user sends a draft themselves, later reconciliation records the actual sent
item and updates the ledger before any further outreach is prepared.

## What runs each stage

| Module | Input → result | Required capabilities |
| --- | --- | --- |
| [Setup](../skills/work-pipeline/references/setup.md) | CV/preferences → private profile, when wanted | Chat/files; chosen storage only if saving |
| [Editing](../skills/work-pipeline/references/editing.md) | Existing document → revision, reasons and factual questions | Chat/files; no search or Google required |
| [Search](../skills/work-pipeline/references/search.md) | Candidate criteria → evidenced leads | Current web access |
| [Applications](../skills/work-pipeline/references/applications.md) | Reviewed content → requested files, unsent draft or prepared form | Document tools, email or browser only for requested actions |
| [Contact gate and tracker](../skills/work-pipeline/references/tracker.md) | Ledger, Gmail history and portal records → contact eligibility and reconciled outcomes | Authoritative ledger and Gmail for outreach; chosen tracker for tracking |

The source of candidate facts is the supplied CV, supporting material and explicit
corrections. The vacancy supplies requirements, never proof of candidate experience.
The contact ledger determines previous contact; the tracker determines application
status and statistics. One application can have several events, while any prior
contact still blocks another outreach without a company-specific instruction.
