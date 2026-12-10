<p align="center"><img src="skills/job-finder-skill/assets/job-finder-mark.png" width="144" alt="Job Finder Skill logo"></p>

# Job Finder Skill

**Find jobs. Prepare applications. Keep track.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Українська](README.uk.md)

A job-search skill that brings your profile, vacancies, application documents,
email drafts and progress into one workflow inside your AI assistant. Bring your
CV and preferences, or start with a vacancy, an existing draft or replies to review.
Continue from your current stage with your context intact.

You choose the profession, role level, location, hours, contract type, work
arrangement and language. The skill has no default candidate or target job.
Your latest preferences determine what it searches for and prepares.

## Install for your AI client

With Node.js 22.20 or newer, run this in a terminal and select your clients.

```sh
npx skills add kapustazh/job-finder-skill --skill job-finder-skill
```

Choose Codex, Claude Code, Cursor, Gemini CLI or another supported client.
Add `-g` to install for your user account across projects. For a private repository,
use GitHub access configured through Git, GitHub CLI or SSH.
[Installation for other skills and manual setup](docs/installation.md)

For installation from a local Codex chat, paste this line.

```text
$skill-installer Install https://github.com/kapustazh/job-finder-skill/tree/main/skills/job-finder-skill in my user .agents/skills directory.
```

When installation finishes, open `job-finder-skill` in your client. In Codex,
select `$job-finder-skill`.

## What it does

| Stage | Result |
| --- | --- |
| Understand your profile | Reusable facts, preferences, exclusions and current goals |
| Find vacancies | Current opportunities checked against your criteria, with sources |
| Evaluate a role | Requirements compared with your evidence, gaps and conditions explained |
| Prepare documents | Tailored CV, cover letter and application email; important changes explained |
| Prepare an application | Requested files, a native unsent email draft or a prepared form |
| Track progress | Confirmed submissions, review items, replies, outcomes and next actions |
| Resume later | A private profile and checkpoint for another session or device |

Use the full process or any stage on its own. Editing supplied documents needs no
email or tracker. Live search needs web access; saving, native drafts and tracking
use your selected connections. New outreach requires a contact-history check.

## Getting started

Try the [sample vacancy and CV](docs/workflow.md#try-it-with-sample-data)
before adding your own data or connecting accounts.

For your own search, attach your CV, state your preferences and use this prompt.

```text
Use $job-finder-skill. Organize my job search using this CV and my preferences.
Find suitable current vacancies and explain the fit. For roles I choose,
check company contact history and prepare the documents and drafts I need.
Track what is prepared, actually submitted and waiting for my review.
Do not send messages or submit forms.
```

You can also ask:

- "Explain this role and company, compare it with my experience and flag gaps."
- "Keep this CV layout; adapt the title, summary and relevant experience to this role."
- "Shorten this letter and show me one sample draft before preparing the rest."
- "Use my approved email style and attach the actual CV file."
- "Reconcile my sent applications and employer replies with the tracker."
- "Clean up duplicate records and give me a compact review queue."
- "Save my current context so I can continue on another device."

Your request determines working hours, profession and country. You can choose
different languages for the conversation and application materials.

## The workflow

```mermaid
flowchart LR
    A[Your profile and preferences] --> B[Find and verify vacancies]
    B --> C[Explain fit and conditions]
    C --> D[Check contact history]
    D --> E[Tailor CV, letters and drafts]
    E --> F[Your review and controlled submission]
    F --> G[Track replies and next actions]
    G --> A
```

See the [module map and detailed diagrams](docs/pipeline.md),
[downloadable SVG](docs/pipeline.svg) and [practical interaction examples](docs/workflow.md).
This package contains one skill with focused references. It uses available tools
for each requested action; it does not bundle a search engine or account connections.

## Your preferences and control

The private profile can preserve approved CV layout, letter tone and length,
attachment format, link labels and conditions to mention in applications. Your
latest dated corrections take precedence over old PDFs and sent-email examples.
See [connections and storage](docs/connections.md) and the
[profile template](skills/job-finder-skill/assets/WORK_PROFILE.template.md).

Before new outreach, check the persistent ledger and relevant Gmail history by
company, brands, domains and recipients, including portal applications. Prior
contact, including bounced messages, blocks another contact across roles, employees
and channels. Missing or uncertain history blocks outreach. Only a new direct
request to contact that specific company again overrides this rule. Drafting does
not authorize sending. Authorized sends are immediately logged with their evidence.

PDF/DOCX needs available document tools; export, rendering, attachments and saving
are verified separately. Background scheduling requires separate setup. Keep
personal data in your private storage. The skill does not guarantee hiring outcomes.

## Package documentation

- [Skill instructions](skills/job-finder-skill/SKILL.md)
- [Product comparison](docs/comparison.md) and [product story and demo](docs/product.md)
- [Acceptance scenarios and check records](docs/acceptance.md)
- [Logo files](docs/brand.md)

[MIT](LICENSE). Commercial distribution is permitted under the license.
