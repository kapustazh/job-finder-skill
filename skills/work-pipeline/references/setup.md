# Onboarding and persistence

The user supplies a full CV and preferences in chat or files. Extract the profile;
do not make them manually complete a configuration file. Group only consequential
missing questions: target roles, hours, remote/countries, contract restrictions,
salary basis, start date, and where to save. Distinguish certified language levels
from self-assessment and practical training from university enrollment.

For an editing-only request, use [editing.md](editing.md) and skip search onboarding.
Extract document language, target audience, edit depth and template preferences
from the request; no full profile is required. Store reusable editing preferences
only when the user wants persistence. Before new outreach, locate the authoritative
contact ledger from workspace instructions or the private profile and identify
all relevant mailbox identities. Unavailable history blocks outreach, not editing.

Offer Google Drive as the default storage for this package, with local or chat-only
alternatives. Use the user's existing folder/table when provided. Otherwise obtain
authorization to create a private workspace and tracker. Save a filled copy of
[WORK_PROFILE.template.md](../assets/WORK_PROFILE.template.md) as a private document
or file, not inside the public skill. Confirm extracted facts and unresolved fields
before using them in outward-facing applications. No password/token belongs in a
profile, skill, Git repository or chat message.

## Capability preflight

Check only the capabilities needed for the requested action. A single CV adaptation
does not require a tracker, Drive or Gmail. Let the candidate choose modules without
requiring a complete setup. Check connected capabilities separately:
- Drive search/read plus create/upload/export as needed.
- Native Sheets metadata, bounded cell reads and precise writes for the tracker.
- Gmail search/read for reconciliation, create-draft and attachment support.
- Web search/open for employer verification; browser/form and uploads if requested.
- File/document generation and visual verification for requested PDF/DOCX outputs.

Connected Drive does not imply Gmail access. Authentication belongs to the client's
connection flow, completed by the user. Do not invent MCP URLs, tool names, service
accounts or registered app IDs. If a capability is missing, give one precise setup
step and continue independent work (e.g. local draft writing). Never silently fall
back to a different person's account or unsupported browser automation.

## Private workspace

Suggested Drive folder: Job Search; profile, original CV, templates, applications
and research log inside it, plus the tracker from [tracker.md](tracker.md). Names
are defaults, not mandatory. Keep native Google Sheets for tracking. CV/cover-letter
artifacts can be PDF/DOCX stored as files; a generated local file must be uploaded
if Drive is selected. Read back file metadata and verify the intended folder.

Record resource IDs/URLs and account identity in the private profile. In local
mode use absolute paths and a local tracker. In chat-only mode provide outputs but
explain that automatic cross-session discovery/persistence is not guaranteed.

At a later session resolve the profile by saved reference or a narrowly scoped
search in the user's folder. If multiple candidate profiles/accounts exist, ask
which one. Read current preferences; timestamps and user corrections determine
which value is current, not previous generated letters.
