---
name: work-pipeline
description: Set up and run a personal job-application workflow from a full CV and search preferences using connected Google Drive, Google Sheets and Gmail. Find and verify jobs, tailor application documents, prepare drafts or forms, and reconcile submissions and replies without duplicates.
---

# Work pipeline

Operate the candidate's own workflow, not the skill author's accounts. Read the
saved personal profile first; do not infer preferences from this package's examples.
Use the user's language for conversation and the appropriate vacancy language for
application materials. Existing explicit user instructions override defaults here.

## Routing

- First run, storage or preference changes: [setup.md](references/setup.md).
- Finding/verifying roles or revisiting exclusions: [search.md](references/search.md).
- CV, cover letters, email drafts or application forms: [applications.md](references/applications.md).
- Tracking, responses, duplicate prevention or statistics: [tracker.md](references/tracker.md).

Load only the references relevant to the request. Discover current tools by
capability; names vary between MCP providers. Use the connected native Drive/Sheets
and Gmail tools when available. Use installed document/PDF/Sheets skills for their
formats, preserving existing templates and verifying output. Do not build a local
parser or replacement application unless the user requests it.

## Invariants

1. Candidate facts come from the CV, supporting documents or explicit corrections.
   Record uncertainty; never invent degrees, enrollment, certificates, tools or ownership.
2. Read current external state before claiming an application was sent or a reply
   received. Never treat a previous assistant statement as proof of external action.
3. Check company, role, aliases, sent mail, drafts and tracker before preparing or
   submitting. Resubmission through a requested portal is normally the same application.
4. Keep advertised terms, proposed terms and employer-agreed terms separate.
   A student lead can support an ordinary part-time proposal, not a false student application.
5. Use explicit evidence for active hiring, hours, pay, contract, country eligibility
   and remote/travel conditions. Unknown conditions remain conditional.
6. Creating drafts and preparing forms does not authorize sending them. Default to
   draft-only; respect explicit user authorization and the client's action permissions.
7. Save progress in the configured private storage with source links and dates.
   Verify writes/readback. Report failure instead of claiming persistence.
8. Respect pauses. A skill is not a scheduler and cannot promise work after a session
   stops. Do not create recurring tasks or goals unless requested.

## End of each work batch

Report meaningful changes: newly verified jobs versus conditional leads, prepared
documents/drafts versus actual submissions, replies needing action, and remaining
gaps. Link the user's tracker or artifacts. Quote counts with their scope and as-of
date; never fill a requested quota with duplicates or weak matches.
