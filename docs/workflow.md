# How people use the skill

The workflow reflects observed job-search tasks: discovering opportunities,
understanding a role, revising documents, preparing drafts, reviewing replies and
keeping records consistent. The examples below are generalized requests, not
transcripts or a built-in candidate profile. Every role, location, work arrangement,
schedule, language and exclusion comes from the current candidate.

## Try it with sample data

Paste this into Codex after installing the skill. The vacancy and CV are fictional.

```text
Use $job-finder-skill. Evaluate this fictional vacancy using only the text below.
Show the match, gaps and open questions, then rewrite my CV summary in two sentences.

My hard requirements: remote from Spain and at most 30 hours per week.
Vacancy: Operations Coordinator, 24–30 hours per week, remote. Requires vendor
scheduling and spreadsheet reporting. The posting does not specify eligible countries.
CV: Two years coordinating vendor appointments and maintaining a weekly spreadsheet
report for a community arts centre.
```

The answer should cite the experience that matches, flag eligibility to work from
Spain as unknown, and keep the rewrite grounded in the two CV facts. This exercise
uses only chat and the supplied text.

## Try it with a full CV

Download and attach the [fictional junior developer CV](examples/sample-junior-developer-cv.pdf).
It includes independent work, a team hackathon project, a coding bootcamp and
previous retail experience. Paste this prompt into your chat.

```text
Use $job-finder-skill with the attached sample CV. Assess my fit for the fictional
position below, revise my CV summary, and draft a short cover letter in English.
Use only the supplied facts. Keep the candidate's contribution to team projects
clear. Return the drafts here in chat.

Position: Junior Python Developer at Example Studio, hybrid in Berlin.
The team wants someone who has built Python web endpoints, worked with a
relational database, used Git in a team, and written basic automated tests.
PostgreSQL and Docker are nice to have. Bootcamp and personal projects count.
```

Look for Flask, SQLite, Git and pytest evidence in the result. PostgreSQL and
Docker should stay gaps. The cover letter should credit the candidate for the
hackathon endpoints and leave the interface and presentation with the teammates.

## Start from the task at hand

| What the user says | What the skill does | What the user receives |
| --- | --- | --- |
| "Here is my CV and what I want. Help me find work." | Extracts facts/preferences, reads existing progress and searches within the requested scope | An evidenced shortlist, fit explanations and unresolved conditions |
| "A friend sent this vacancy. Is it relevant?" | Reads the role/company and compares important requirements with candidate evidence | A clear explanation of the position, fit, gaps and next decision |
| "Adapt this CV, but keep the layout I approved." | Changes relevant title, summary, skills and evidence emphasis while preserving facts and layout | A role-specific revision with important changes explained |
| "This letter is too long. Make one example first." | Revises the requested sample and uses the feedback for the authorized batch | A reviewable sample followed by consistently styled drafts |
| "Prepare the email with my CV attached." | Checks contact history, prepares the actual file and native unsent draft, and reads back attachments | A draft ready for review, never a false sent record |
| "This employer uses a portal." | Inspects required fields and upload sections after history checks; respects personal-data choices | A prepared form or an exact explanation of the remaining requirement |
| "What has happened with my applications?" | Reconciles actual sent evidence, receipts and replies with existing records | Confirmed statuses, review items and useful next actions |
| "The table is confusing. Clean up duplicates." | Reconciles canonical applications while retaining source history and valid statistics | A compact view of leads, prepared items, submissions and outcomes |
| "Continue on another device." | Saves a private profile/checkpoint in the selected storage and verifies it | A reference to current context, pending decisions and next steps |

## Preferences that travel with the candidate

Search preferences control role selection: profession, responsibilities, level,
location, hours, work arrangement, contract, compensation and eligibility.
Distinguish hard requirements, preferences and exceptions the candidate permits.
An unspecified value stays unknown. Do not fill it from another person's search.

Application preferences control presentation: approved CV layout, tone and length,
which examples to emphasize, language, letter in the email body or a separate file,
attachments, link labels and conditions to mention. They do not establish employer
agreement or change screening criteria.

Record the source, date and scope of corrections. A change for one application does
not silently replace global preferences. Old sent messages can illustrate style;
they do not override current availability or authorize another contact.

## A useful session result

Show what changed and what needs the candidate's decision. Depending on the task,
that can be suitable vacancies, conditional leads, edited files, verified unsent
drafts, reconciled submissions or employer replies. Link the artifacts and retain
evidence in private records. Do not substitute a long research log for useful progress.

Separate researched leads, documents, drafts, submissions and companies when
counting. A new draft is not a sent application; silence is not a rejection. A
company already contacted remains blocked for new outreach unless the candidate
directly requests another contact with that named company.

Missing tools block only the dependent stage. Editing supplied text and evaluating
supplied material can continue while email, storage or history access is unavailable.
Do not claim live verification or persistence without the tools and evidence.
