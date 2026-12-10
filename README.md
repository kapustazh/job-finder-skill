<p align="center"><img src="skills/job-finder-skill/assets/job-finder-mark.png" width="144" alt="Job Finder Skill logo"></p>

# Job Finder Skill

**Find a job. Tailor your CV. Apply when you’re ready.**

[English](README.md) · [Русский](README.ru.md) · [Deutsch](README.de.md) · [Українська](README.uk.md)

Give your AI assistant a position and your CV. Job Finder Skill shows where your
experience fits, flags what’s still unclear, and helps you tailor the application.
You decide what gets sent.

<p align="center"><img src="docs/job-search-loop-figma.png" width="520" alt="Job search loop. Find job, adjust CV, apply, then repeat."></p>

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

## Try it on one position

Say a remote role lists a 24–30 hour week and asks for vendor scheduling and
spreadsheet reporting. The skill can match those requirements to your CV and
flag the open question of whether the employer can hire in your country.

[Try the fictional position and CV](docs/workflow.md#try-it-with-sample-data). It works in chat without connected accounts.

For a longer example, [download a full sample CV and try a junior developer position](docs/workflow.md#try-it-with-a-full-cv).

## What else it can do

- Find current listings that meet your criteria and show the source for each match.
- Tailor a CV or cover letter, explain important edits, and prepare email drafts or forms.
- Track confirmed submissions and employer replies, and save your progress privately.

Start at any step. Live search needs web access. Email drafts, tracking, and file
exports use the tools available in your client. Choose the languages for your
conversation and application materials separately.

[More examples](docs/workflow.md) · [Full workflow](docs/pipeline.md) · [Workflow SVG](docs/pipeline.svg)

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

## Support the project

If this skill helped with your job search and you’d like to support my work, you
can [sponsor me on GitHub](https://github.com/sponsors/kapustazh).

[MIT](LICENSE). Commercial distribution is permitted under the license.
