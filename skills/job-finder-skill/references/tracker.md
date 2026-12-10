# Tracker and mail reconciliation

## Company-wide contact gate

The persistent contact ledger records outgoing contact events separately from
application statistics. Use the authoritative ledger named in workspace
instructions or the private profile.

For a first-time setup, confirm with the user whether a ledger already exists.
Reuse or recover an existing ledger. If there is none, get authorization to
create one in the chosen private storage, record its location in the profile,
and seed it from any existing tracker, sent mail and portal records. Verify that
the ledger is readable and writable before using it. Missing or inaccessible
history still blocks outreach after setup.

Reconcile the ledger with all relevant Gmail history and known portal applications
before preparing new outreach and again before any authorized send. Search company/legal names,
brands, domains, recipients and aliases across the user's relevant mailbox
identities, without role/date limits that could hide an earlier contact. Paginate
to completion; incomplete history, unavailable Gmail/ledger or ambiguous company
identity blocks outreach. Independent document editing remains available.

Any prior sent message or portal submission blocks repeat contact with the company
across sessions, roles, employees, addresses and channels. Delivery failures also
block it. Do not send follow-ups, corrections, apologies or another CV, or use an
employer-requested portal continuation, without a new direct user instruction
explicitly asking to contact this named company again. General permission to
continue applying does not override the gate. Record the scope of any exception.

Immediately after a send, persist company identity/brands/domains, recipient,
channel, timestamp with timezone, message/submission ID, outcome and evidence
reference. Preserve the existing ledger schema and entries; verify readback. For
timeouts or uncertain results, first inspect sent mail/portal receipts, record
uncertainty and block another attempt; never retry blindly. A bounced message
remains a contact. If the ledger cannot be updated, stop further outreach and
reconcile the external evidence before continuing.

## Tracker storage

Use the user's existing spreadsheet and schema when supplied; never rebuild or
overwrite it merely to match these defaults. Read metadata, exact tab names,
headers, bounded cell values/formulas/validation/chips before editing. Preserve
native formulas, formatting, dropdowns and links. Apply precise changes and read
them back; use installed Google Sheets guidance for visual verification.

## Default new workbook

When authorized to create a new tracker use these logical tabs (names can be localized):
- Vacancies: actual advertised jobs and applications.
- Initiatives: candidate-authorized unsolicited approaches to companies.
- Check conditions: missing remote/country/hours/contract evidence.
- Excluded: reason, source and date, including closed listings and user decisions.
- Statistics: unique submissions, outcomes, prepared drafts and verified leads.

Record columns: Application key, Company, Role, Job ID, Type, Source URL,
Application route/contact, Country eligibility, Remote/travel, Hours,
Employment model, Salary and basis, Fit/requirements, Evidence/checked date,
Verification, Status, Sent date, Last reply date, Next action/date,
Draft/sent thread reference, Document links, Notes.
Use stable keys as text. IDs and URLs are private account references, not public
skill defaults. No need to expose all columns in a narrow summary view.

## Identity and outcomes

An application key combines normalized company/entity and employer role/job ID;
an initiative has its own company+scope key. Email aliases, redirected ATS links,
forwarding to another address and employer-requested portal submission are events
on the same application when expressly authorized by the user's repeat-contact
instruction. Different roles can have separate records, but prior company contact
still blocks new outreach. Keep one canonical record; cross-tab movement must not leave
another counted row. Do not count mail messages as applications.

Statuses:
- Found: unprepared lead; verification stored independently.
- Preparing: documents/draft/form prepared, no verified submission.
- Waiting: verified submission; no final decision.
- Action needed: employer asks for portal upload, information or scheduling.
- Interview: invitation or meeting confirmed; note date/type.
- Rejected: explicit employer refusal for the current application.
- Talent pool: no current role, profile retained for future opportunities.
- Delivery failed: undelivered application; repeat contact remains blocked.
- Withdrawn: candidate explicitly stopped this application.
- No response: candidate's waiting threshold elapsed; not an employer rejection.

Represent `Closed` listings and `Not suitable` exclusions separately from employer
rejections. Acknowledgement of receipt stays Waiting. A profile retained for a
future role is Talent pool, not an indefinitely active current vacancy. If existing
dropdowns lack a status, preserve constraints and record the nuance in notes until
the user authorizes schema changes.

## Audit

For a scoped status audit, use bounded Gmail queries anchored in the requested
companies/roles and dates; page results to completion for a claimed full audit.
These limits must not restrict the company-wide pre-contact gate above. Read bodies to
interpret decisions, not only snippets. Record sender, message/thread reference
and timestamp in the user's timezone. Follow the user's requested scope for a
status audit without narrowing the company-wide contact check. Respect multiple
mailbox identities.

Reconcile sent mail, draft-only mail, receipts, bounced mail, requests for action,
explicit rejections, interviews and user-confirmed website submissions. If evidence
conflicts, retain both and mark unresolved. Prior assistant narration is not proof.
Update source record and evidence notes; verify readback. Do not change original
sent date to last reply date or create another submission for a follow-up.

Statistics count unique application keys with evidence of submission, grouped into
mutually exclusive current outcomes. Include sent-but-withdrawn records in lifetime
submissions while separating them from active waiting. Preparing/Found never count
as sent. State whether counts are rows, unique applications or companies. Track
verified new vacancies separately from proposals and applications.

Waiting-age summaries use the current local date and verified sent dates. Handle
Sheets serial dates and locale strings deliberately. Missing/ambiguous dates are
unknown, not zero age. Silence is not rejection. Report waiting age and employer
timelines; do not prepare or send a follow-up unless the user directly requests
repeat contact with that specific company. Do not close applications without
applicable authorization.

## Review queue and next actions

Give the candidate a compact view of suitable unsent leads, documents/drafts needing
review, verified submissions, replies needing action and conditional/excluded roles.
Keep detailed evidence in the source records rather than expanding every summary
row. If old tabs duplicate the same companies, preserve source history and reconcile
canonical records before calculating statistics; do not clear history to simplify
the view. Separate submission counts, company counts and researched leads.

For each actionable reply, show the employer request, evidence reference, relevant
date and next decision. Reading/classifying a reply or preparing private notes does
not authorize another outgoing message. Flag the repeat-contact restriction when
a response or portal continuation would require a company-specific user instruction.
If asked to organize rejection mail, verify explicit refusals before applying the
requested labels; do not turn receipts, talent-pool notices or silence into rejection.
