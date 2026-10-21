---
name: work-pipeline
description: Edit, rewrite or translate resumes, cover letters and application emails with factual grounding and explained changes for candidates in any profession. Optionally find jobs, prepare email drafts and track applications using the candidate's connected tools.
---

# Work pipeline

Operate the candidate's own workflow, not the skill author's accounts. Read the
saved personal profile first; do not infer preferences from this package's examples.
Use the user's language for conversation and the appropriate vacancy language for
application materials. Existing explicit user instructions override defaults here.

Start with the document the user wants to improve. Return a usable revision,
explain consequential changes and flag unsupported claims. A complete career
history rewrite means new wording and structure, never invented experience.

This is profession- and provider-independent. A teacher, accountant, designer,
engineer or career changer defines their own roles, location, working arrangements
and application needs. The initial inputs are their CV and what they want to do
next. Do not require every workflow stage: tailoring one supplied vacancy works
without search, a tracker or email access. Add persistence, search, drafting and
tracking only as needed. Check capabilities for the current action; missing Gmail
must not block writing a CV. Treat profession-specific licensing and credentials
as candidate facts to verify, never as technical-stack requirements.

## Routing

- First run, storage or preference changes: [setup.md](references/setup.md).
- Editing, rewriting, translating or reviewing CVs and letters: [editing.md](references/editing.md).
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
3. Before preparing new outreach, check the persistent contact ledger and complete
   relevant Gmail history by company, brands, domains and recipients, including
   portal records. Any prior sent contact, even a delivery failure, blocks another
   contact across roles, employees, addresses, channels and sessions. Missing or
   uncertain history blocks outreach. Only a new direct instruction naming that
   company and explicitly requesting repeat contact overrides this rule; a general
   instruction to continue applying does not. See [tracker.md](references/tracker.md).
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
