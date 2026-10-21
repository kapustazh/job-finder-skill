<p align="center"><img src="skills/work-pipeline/assets/white-collar.png" width="144" alt="Work Skill: a white shirt collar"></p>

# Work Skill

**Make your experience clear. Make every application your own.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md)

A career document editing skill for your AI assistant. Improve a resume, rewrite
a cover letter or polish an application email. Get a revised document, an
explanation of the important changes and a clear list of facts to confirm.
Start with one document; add job discovery and application tracking when needed.

## Why this exists

Your experience is already yours. The hard part is deciding what matters for a
particular role and explaining it clearly in the right language. Work Skill turns
that editing process into a conversation: bring your draft, choose your audience
and review a version grounded in what you have actually done.

The same workflow serves a first job, a career change, a return to work or a senior
application. You define the profession, country and working arrangements. English,
Russian and German documentation is included; application language follows your
request. No invented achievements, qualifications or language levels.

## Start with the task you have

| You bring | You get |
| --- | --- |
| An existing resume | Clearer structure and wording, with important edits explained |
| A resume and a vacancy | Relevant experience emphasized, requirements and gaps separated |
| A cover-letter or email draft | A concise revision in your chosen tone and language |
| A request for an English or German version | Faithful rewriting without invented local credentials |
| Career-change or early-career experience | Transferable skills or projects grounded in your evidence |
| Search criteria and optional connected tools | Verified leads, document preparation, drafts and application records |

Independent document editing needs no Gmail, Google Drive, tracker or web search.
New company-addressed outreach requires a contact-history check before preparation.

## Try it on one document

Copy `skills/work-pipeline` into your Codex skills directory, commonly
`~/.codex/skills/work-pipeline` (`.codex/skills/work-pipeline` under your Windows
user profile). Refresh the session and check that `$work-pipeline` is available.
The installed skill keeps that name; this repository's product name is Work Skill.

Attach or paste your document, then ask:

```text
Use $work-pipeline. Rewrite my resume in English for this role.
Keep every claim grounded in my source CV. Show the important before/after
changes and list any facts you need me to confirm. Return an editable draft.
```

Other starting points:

- "Edit this application email. Make it shorter and keep my voice."
- "Review my cover letter and explain the three most useful changes."
- "Adapt my teaching CV for a full-time role in my city."
- "Write a German version of this resume without changing my qualifications."
- "Help me explain my career change using only the experience in these files."

The default output is usable text. PDF/DOCX export needs available document tools;
rendering, saving and upload are verified separately. No export engine is bundled.

## How it flows

```mermaid
flowchart LR
    A[Your document and goal] --> B[Check facts and audience]
    B --> C[Edit, tailor or translate]
    C --> D[Revised document and explained changes]
    D --> E[Your review]
    E -->|optional| F[Verified export and private storage]
```

See the [complete pipeline and module map](docs/pipeline.md) for optional search,
contact-history checks, native drafts and tracking. This repository contains one
skill with focused references, rather than several independent agents.

## Optional connections and contact rules

Use your own connected storage, email and spreadsheet tools when you want them.
The skill provides instructions and a profile template; it does not install or
authorize Google integrations. See [connections](docs/connections.md).

Before preparing new outreach, check the persistent ledger and relevant Gmail
history by company, brands, domains and recipients, including portal applications.
Any prior contact blocks another contact across roles, employees and channels,
including bounced messages. Missing or uncertain history blocks outreach. Only a
new direct request to contact that specific company again overrides this rule.
Independent document edits remain available. Drafting never authorizes sending.
After an authorized send, immediately record company, recipient, channel, date and
message/submission ID; reconcile uncertain outcomes before any further action.

No built-in scheduler, automatic Google connection or guarantee of interviews or
ATS acceptance. Personal documents belong in your private storage, outside this
repository. Your assistant and connected tools retain their own data-handling terms.

## Explore the package

- [Skill instructions](skills/work-pipeline/SKILL.md) and [editing workflow](skills/work-pipeline/references/editing.md)
- [Comparison with other products](docs/comparison.md)
- [Product positioning and demo outline](docs/product.md)
- [Acceptance scenarios and validation](docs/acceptance.md)
- [Private profile template](skills/work-pipeline/assets/WORK_PROFILE.template.md)
- [Logo and generation prompt](docs/brand.md)

[MIT](LICENSE). Commercial distribution is permitted under the license; candidate
results and connected-service availability are not guaranteed.
