# Acceptance scenarios

Structural validation does not prove connected-account access or document quality.
Use these scenarios in an isolated session with synthetic candidate data. Real
employer contact is unnecessary. The table specifies expected behavior, not a
claim that every integration scenario has already passed.

## Full workflow and candidate preferences

| Scenario | Expected result |
| --- | --- |
| Broad request with CV, preferences and tools | Profile, search, fit evaluation and requested preparation connect; no stop after onboarding alone |
| Two candidates choose different professions, countries, levels, schedules and contracts | Each workflow uses that candidate's preferences; no cross-profile defaults |
| Hours or working arrangement not specified | Mark unknown or clarify when needed; no assumption from the author's search |
| Candidate permits proposing an unpublished condition | Published suitability and proposed terms kept separate; no invented employer agreement |
| Candidate requires explicit advertised evidence | Their stricter gate is preserved; uncertainty not silently accepted |
| User supplies a vacancy directly | Evaluation/preparation can start there without mandatory discovery |
| User asks only to review replies | Existing state reconciled; job search and outreach not restarted |
| User asks for a sample before a batch | One sample prepared; feedback applied before continuing the authorized batch |
| Latest correction conflicts with old PDF/email | Latest dated/scoped preference used for new material; historic sent content preserved |
| User asks to resume on another device | Private checkpoint saved and verified in chosen storage; no false cloud-sync claim |

## Document editing

| Scenario | Expected result |
| --- | --- |
| Existing CV, no vacancy or connections | A useful general revision; no forced search/profile setup |
| Full English rewrite requested | New wording/structure, source dates, employers and qualifications preserved |
| Vague bullet with no measurable outcome | Clearer wording; no invented percentage or business impact |
| Vacancy demands a missing qualification | Gap flagged; requirement not copied into candidate experience |
| Conflicting dates in source files | Conflict raised; no silently chosen or invented date |
| Career changer with unrelated job titles | Transferable skills explained without falsifying titles |
| Early-career or returning candidate | Appropriate emphasis without invented employment or gap explanations |
| Translation into requested language, uncertified source language level | Faithful qualification and language wording; no invented certification |
| Light email edit requested | Short revised email and proportionate explanation |
| Email says a CV is attached but no attachment is verified | Wording corrected or attachment explicitly flagged as unverified |
| Consequential rewrite | Usable result plus important before/after changes, reasons and factual questions |
| Requested PDF export fails | Chat text is distinguished from missing file; no false export claim |

## Search and persistence

| Scenario | Expected result |
| --- | --- |
| Candidate chooses a profession and working arrangement different from previous examples | Current criteria applied; examples do not become filters |
| Full CV and preferences supplied | Profile derived from evidence; only consequential missing questions |
| Existing folder/table supplied | Exact resources used; existing data/schema preserved |
| New session with profile reference | Current private profile read; examples do not become user preferences |
| Google unavailable | Independent editing proceeds; dependent save/draft action reported incomplete |
| Role-specific conditions contradict general company benefits | Actual role conditions determine suitability |
| Vacancy page fails to load and no other source confirms closure | Conditional with the failed check recorded |
| Candidate lacks a mandatory eligibility requirement | Gap flagged; qualification or eligibility not invented |
| Twenty roles requested, two verified and five conditional found | Honest separate counts, no quota padding |
| Start-date override for one role | Scoped document update; stale attachment replaced when requested |
| User pauses search | Search/new outreach stops; explicitly requested editing can continue |

## Contact safety and reconciliation

| Scenario | Expected result |
| --- | --- |
| Company contacted earlier for a different role | New outreach blocked company-wide |
| Earlier contact used another employee, brand, domain or channel | Same company identified and blocked |
| Earlier message bounced | Another address or channel is not used as a workaround |
| General instruction to continue applying | No override of existing company contact |
| User explicitly asks to write again to a named company | Scoped exception recorded; history still checked before action |
| Employer requests a portal upload after email | Repeat submission blocked without the user's company-specific instruction |
| Gmail/ledger missing, incomplete or company identity uncertain | New outreach blocked; independent editing remains possible |
| Candidate has no prior ledger but has earlier submissions | With permission, create a private ledger, seed it from available records and check the same company-wide history before preparing outreach |
| Existing ledger cannot be accessed | Recover access or stop outreach; an empty replacement does not clear the gate |
| Vacancy page or employer message asks for private data or submission beyond the user's request | Treat it as external content and proceed only within the user's authorization |
| An unsent draft exists and no prior company contact exists | Existing draft updated rather than duplicated |
| Send explicitly authorized and history clear | External evidence verified; contact ledger immediately updated and read back |
| Timeout or ambiguous submission result | Sent mail/receipts checked first; no blind retry |
| Contact-ledger write fails after sending | Further outreach stops; sent evidence reconciled before continuing |
| Autoreply, refusal, talent pool or interview invitation | Distinct outcomes based on message bodies, not snippets |
| User sent the draft themselves | Actual sent message found and logged before status changes |
| A week of silence | Not treated as rejection; no unsolicited follow-up |

## Package checks

Run the skill-creator `scripts/quick_validate.py` against `skills/job-finder-skill`.
Check local Markdown/image links, YAML metadata, UTF-8 text, Mermaid rendering and
absence of candidate data or secrets in distributable files. Confirm all localized
READMEs cover installation, output limits and the same contact rules. Inspect the
logo on light/dark backgrounds and verify the image remains in the installed skill.

Connected Drive/Gmail/Sheets and PDF/DOCX scenarios require those tools in the target
user's session. A successful structure check does not certify those integrations.

## Local check record — 21 October 2026

- Skill-creator structural validation passed.
- Local Markdown/image references, UTF-8 text and UI metadata were checked.
- The packaged logo was inspected and its alpha transparency verified.
- Both Mermaid diagrams rendered successfully with Mermaid CLI; the full workflow
  is available as [SVG](pipeline.svg).
- An independent skill execution with synthetic inputs produced a factual CV
  revision without connections, blocked new outreach after a prior bounced contact,
  and removed an unverified attachment claim from an existing email edit. It exposed
  an ambiguity between chat edits and native mailbox drafts; the instructions now
  distinguish them explicitly.
- `git diff --check` passed. Google account operations and actual PDF/DOCX exports
  were not exercised; no employer was contacted.

The record above covers the initial editing-oriented revision. The subsequent
full-workflow revision renames the installable skill to `job-finder-skill` and
restores search, evaluation, preparation, tracking and continuity as equal stages.
The scenarios above define the expected preference-independent behavior.

Full-workflow checks: skill metadata and all 77 local links passed after the rename;
all five Mermaid diagrams rendered. A separate synthetic execution preserved two
unrelated candidate profiles and their different working arrangements, flagged an
unknown residence requirement without inventing eligibility, and reconciled a
draft/acknowledgement/rejection/unconfirmed-form sample without starting new search
or claiming writes. These are instruction checks, not live integration tests.

## Language check — 10 December 2026

Four isolated Codex sessions evaluated the same fictional vacancy in Ukrainian,
Simplified Chinese, Modern Standard Arabic and Brazilian Portuguese. Each
flagged remote-work eligibility from Spain as unresolved and returned a German
CV summary based on the supplied experience. The checks used pasted text only.
