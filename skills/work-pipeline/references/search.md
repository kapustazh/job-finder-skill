# Find and verify jobs

Translate the current user's profile into hard gates and preferences. Hard gates
must be explicit user requirements. Use only that user's chosen profession,
skills, locations, working arrangements and salary expectations. The number of
vacancies comes from their request (for example, ten), not a fixed package quota.

Search in bounded batches across employer career sites and discovery sources.
Check the existing tracker/research log first and avoid revisiting unchanged
excluded companies. Prefer employer pages and employer-controlled ATS listings
for final evidence. Aggregators are discovery leads; fresh crawl dates do not
prove freshness or open applications. Read the actual job, not a whole-company
benefits summary. General part-time benefits do not override a full-time role.

For each potential match record:
- company, legal identity where available, role and employer job identifier;
- primary vacancy link and application route; publication/closing date when shown;
- weekly hours or range and whether published, proposed or agreed;
- employee/contractor/student/internship model and compensation with exact basis;
- eligible residence/work countries, work authorization and language requirements;
- remote policy, onboarding/customer visits and other obligatory presence;
- required experience/qualifications and evidence of candidate fit;
- checked date and unresolved questions.

Classify `Verified` only when a live application route and every user hard gate
are supported, including that the role is paid. A published salary is unnecessary
if paid employment is established, but do not invent a salary. Use `Conditional`
for missing evidence or a proposed exception, `Excluded` for a contradicted gate,
and `Closed` for established closure. Page fetch failure is `unverified`, not
automatically closed. Record changed evidence rather than adding repeated rows.

## Student leads and initiatives

When the user permits it, use a relevant Werkstudent role as a company lead for an
ordinary paid part-time proposal. Do not claim enrollment or assume the company
accepts that contract. Clearly present proposed hours/remote/contract terms.
Prepare a tailored draft when the company and application route are credible;
keep it in initiatives or conditional review. It does not count as a verified
vacancy until the required exception is agreed. Skip internship-only opportunities
when internships are excluded. Follow senior-role exclusions rather than using
generic "all applicants welcome" wording as a waiver.

## Stop conditions

After a batch, persist evidence and report verified/conditional counts separately.
If repeated searches return mostly known results, change discovery source or work
through concrete pending leads. Do not run unlimited loops or burn through account
limits to pad a quota. Follow the user's requested target/budget; do not create a
persistent goal or scheduled search without explicit request. Honour a pause.
