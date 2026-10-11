# Tracker and mail reconciliation

Use the user's existing spreadsheet and schema when supplied; never rebuild or
overwrite it merely to match these defaults. Read metadata, exact tab names,
headers, bounded cell values/formulas/validation/chips before editing. Preserve
native formulas, formatting, dropdowns and links. Apply precise changes and read
them back; use installed Google Sheets guidance for visual verification.

## Default new workbook

When authorized to create a new tracker use these logical tabs (names can be localized):
- Vacancies: actual advertised jobs and applications.
- Initiatives: unsolicited part-time proposals to companies.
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
on the same application. Different roles can be separate applications, but flag
prior company contact. Keep one canonical record; cross-tab movement must not leave
another counted row. Do not count mail messages as applications.

Statuses:
- Found: unprepared lead; verification stored independently.
- Preparing: documents/draft/form prepared, no verified submission.
- Waiting: verified submission; no final decision.
- Action needed: employer asks for portal upload, information or scheduling.
- Interview: invitation or meeting confirmed; note date/type.
- Rejected: explicit employer refusal for the current application.
- Talent pool: no current role, profile retained for future opportunities.
- Delivery failed: undelivered application with no successful alternative yet.
- Withdrawn: candidate explicitly stopped this application.
- No response: candidate's follow-up policy elapsed; not an employer rejection.

Represent `Closed` listings and `Not suitable` exclusions separately from employer
rejections. Acknowledgement of receipt stays Waiting. A profile retained for a
future role is Talent pool, not an indefinitely active current vacancy. If existing
dropdowns lack a status, preserve constraints and record the nuance in notes until
the user authorizes schema changes.

## Audit

Use bounded Gmail queries anchored in the tracker companies/roles and dates; page
results to completion for a claimed full audit. Read relevant message bodies to
interpret decisions, not only snippets. Record sender, message/thread reference
and timestamp in the user's timezone. Exclude unrelated school/retail applications
when the audit scope is development jobs. Respect multiple mailbox identities.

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
unknown, not zero age. Silence is not rejection. Suggest a follow-up according to
the user's policy and employer's stated timeline; do not send follow-ups or close
applications without the applicable authorization.
