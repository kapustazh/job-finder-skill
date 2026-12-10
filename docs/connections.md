# Connections and private storage

The full workflow uses capabilities for search, documents, application preparation,
tracking and saved context. Check what is needed for the current request. An
individual stage can run independently: editing supplied material does not require
email or a tracker, and reviewing replies does not require starting a new search.
Add a connection only for the requested actions that need it.

## Optional capabilities

| Requested action | Capability needed |
| --- | --- |
| Edit an existing CV or letter in chat | Read the candidate's supplied material |
| Generate PDF/DOCX | Document generation plus rendering/inspection tools |
| Find current vacancies or verify company facts | Current web search and page reads |
| Save documents in Google Drive | The user's own connected Drive read/write/upload tools |
| Track applications in Google Sheets | The user's own connected Sheets range reads/writes |
| Review employer replies | Read the relevant messages and current tracker; do not infer permission to reply |
| Resume on another session/device | Read/write the selected private profile and checkpoint, then verify the save |
| Prepare new outreach | Authoritative contact ledger, complete relevant Gmail history and known portal records |
| Create a native unsent email draft | Contact-history gate plus draft/attachment tools |
| Prepare an application form | Contact-history gate plus browser/form/upload tools |
| Send or submit | Explicit user authorization, history gate, supported action and verifiable receipt |

Google Drive access does not imply Gmail access. A missing capability should block
only the dependent action. Do not claim a file was saved or an email draft created
when only chat text exists.

## Each candidate uses their own account

Connect supported services through the client's normal account connection flow.
The user signs in and grants access themselves. Tool names and availability vary
by client/provider. Discover actual read/write/draft capabilities; do not invent
MCP server addresses, OAuth clients or a connection that is not available.

For an integration check, use the user's private test material: read the selected
folder, read/write a test table range or create a clearly marked unsent test draft
to the user's own address. Do not test by contacting a real employer. Never store
passwords or tokens in the profile, repository, generated documents or chat.

## Storage choice

Use the candidate's selected private Drive folder, local directory or chat-only
mode. Record exact private resource URLs/IDs or absolute local paths in their
`WORK_PROFILE.md`, based on the [profile template](../skills/job-finder-skill/assets/WORK_PROFILE.template.md).
Use existing folders/tables when supplied; creating a new workspace must be within
the user's authorized scope. Do not mix candidate profiles.

When saving, verify metadata and readback in the intended location. A locally
generated file is not stored in Drive until upload is verified. Chat-only mode
cannot guarantee profile discovery in a later session. Keep personal material
outside this public repository; ignored directories do not replace access controls.

## Persistent contact history

Use the exact ledger location mandated by the user's workspace instructions;
otherwise record their authoritative location in the private profile. Follow
[first-time ledger setup](../skills/job-finder-skill/references/tracker.md#company-wide-contact-gate)
if none exists. Company aliases, brands, domains, recipients, portal applications
and all relevant mailbox identities must be reconciled before new outreach.
Existing contact and delivery failures block
repeat contact unless the user directly requests it for the named company.
Unavailable or uncertain history blocks outreach; independent editing can continue.

Immediately log each authorized send with company, recipient, channel, timestamp
and message/submission ID, then verify the write. After a timeout inspect sent mail
or portal evidence before taking further action. See the complete
[contact and reconciliation rules](../skills/job-finder-skill/references/tracker.md).

## What the package provides

This is an instruction skill with a profile template and brand asset. It contains
no Google MCP server, OAuth implementation, mail transport, bundled document export
engine or background daemon. Installing it does not connect Google or start a
scheduler. Recurring work requires separately configured automation requested by
the user. The assistant and connected services retain their own permissions and
data-handling terms; the skill cannot override them.
