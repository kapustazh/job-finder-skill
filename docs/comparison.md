# Comparison and product direction

Reviewed 21 October 2026. This is a documentation comparison, not a hands-on product
benchmark. External capabilities below are what their primary pages describe;
integrations and output quality were not independently tested. Research used
TinyFish search/fetch plus direct GitHub reads: 30 unique URLs appeared in the
research pass, and three primary product pages were read for the table.

| Product | Documented focus | Implication for Job Finder Skill |
| --- | --- | --- |
| [Career-Ops](https://github.com/career-ops-hq/career-ops) | A local AI CLI application system: vacancy evaluation, tailored CVs and letters, PDF generation, email drafts, tracking, research and interview preparation. Its README says the user submits applications and the system does not send mail. | A broad workflow is the relevant comparison. Job Finder Skill coordinates the candidate's available tools across search, preparation and tracking without claiming the same bundled executable platform. |
| [Jezweb résumé/cover-letter skill](https://github.com/jezweb/claude-skills/blob/main/plugins/writing/skills/resume-cover-letter/SKILL.md) | An instruction-based workflow for resumes and letters, with audience/market intake, career-stage adaptation and Markdown output. Its instructions do not directly generate PDF/DOCX. | A useful comparison for the document stage. Our package also connects discovery, fit evaluation, drafts, replies and saved progress. |
| [Reactive Resume](https://rxresu.me/) | A browser resume editor describing templates, live preview, version history, AI assistance, tailored resumes, letters, application tracking and multiple export formats. | Visual editing is a different product experience. Job Finder Skill stays conversational inside an existing assistant and should not claim equivalent editor or export functionality. |

The local package has one `job-finder-skill` entrypoint with setup, search,
[editing](../skills/job-finder-skill/references/editing.md), application and tracker
references. These connect profile/preferences, role evaluation, document and draft
preparation, reply reconciliation and private checkpoints. Approved writing/layout
preferences and dated corrections carry across stages without imposing a default
profession or working arrangement on the candidate.

## Product direction

**A job-search assistant that connects candidate preferences, opportunities,
application preparation and progress.** This is product positioning, not a claim
of uniqueness or parity with every competitor feature.

The first useful result depends on the request: a shortlist, vacancy evaluation,
revised document, unsent draft or reconciled status view. The complete workflow
connects these stages; each can also be used independently. Candidate preferences
define profession, country, seniority, hours, contract and working arrangement.
None is inherited from the author's search. Connections and exports depend on the
current environment. Trilingual documentation improves accessibility; it is not
evidence of certified translation or comprehensive local-market expertise.

Avoid claims of guaranteed interviews, universal ATS success, automatic Google
setup or proven conversion gains. Do not reuse another project's founder story,
outcome statistics, artwork or brand. Career-Ops publishes a separate
[trademark policy](https://github.com/career-ops-hq/career-ops/blob/main/TRADEMARK.md);
Job Finder Skill uses its own name, narrative and collar symbol.

See [product copy and the demo outline](product.md) for a concrete presentation of
this direction, and [acceptance scenarios](acceptance.md) for what remains to test.
