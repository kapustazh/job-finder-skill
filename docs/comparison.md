# Comparison and product direction

Reviewed 21 October 2026. This is a documentation comparison, not a hands-on product
benchmark. External capabilities below are what their primary pages describe;
integrations and output quality were not independently tested. Research used
TinyFish search/fetch plus direct GitHub reads: 30 unique URLs appeared in the
research pass, and three primary product pages were read for the table.

| Product | Documented focus | Implication for Work Skill |
| --- | --- | --- |
| [Career-Ops](https://github.com/career-ops-hq/career-ops) | A local AI CLI application system: vacancy evaluation, tailored CVs and letters, PDF generation, email drafts, tracking, research and interview preparation. Its README says the user submits applications and the system does not send mail. | Document tailoring and draft control are already established features. Our smaller instruction package should compete on a clear editing experience, rather than promise its full executable platform. |
| [Jezweb résumé/cover-letter skill](https://github.com/jezweb/claude-skills/blob/main/plugins/writing/skills/resume-cover-letter/SKILL.md) | An instruction-based workflow for resumes and letters, with audience/market intake, career-stage adaptation and Markdown output. Its instructions do not directly generate PDF/DOCX. | This is the closest packaging comparison. Explained revisions, reusable candidate context and optional verified document exports are a useful focus for our implementation. |
| [Reactive Resume](https://rxresu.me/) | A browser resume editor describing templates, live preview, version history, AI assistance, tailored resumes, letters, application tracking and multiple export formats. | Visual editing is a different product experience. Work Skill stays conversational inside an existing assistant and should not claim equivalent editor or export functionality. |

The local baseline had one `work-pipeline` skill with setup, search, application and
tracker references. It already supported multiple professions, optional connected
storage/email and individual CV adaptation. This revision adds an explicit
[editing workflow](../skills/work-pipeline/references/editing.md), edit-depth and
language preferences, explained changes and stronger contact-history rules.

## Proposed positioning

**A career document editor that explains its changes and stays grounded in your
actual experience.** This is our product direction, not a claim of uniqueness.

The first useful result is one improved resume or letter. Search, exports, cloud
storage and native drafts are optional, capability-dependent stages. Beginner,
experienced, career-change and returning candidates share the same factual rules
but can need different emphasis. Trilingual documentation improves accessibility;
it is not evidence of certified translation or comprehensive local-market expertise.

Avoid claims of guaranteed interviews, universal ATS success, automatic Google
setup or proven conversion gains. Do not reuse another project's founder story,
outcome statistics, artwork or brand. Career-Ops publishes a separate
[trademark policy](https://github.com/career-ops-hq/career-ops/blob/main/TRADEMARK.md);
Work Skill uses its own name, narrative and collar symbol.

See [product copy and the demo outline](product.md) for a concrete presentation of
this direction, and [acceptance scenarios](acceptance.md) for what remains to test.
