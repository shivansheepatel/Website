## Data engine run `2026-12-28-808bca40`

Crawled **20** pages · **12** model calls · ~**$0.00** · **0** auto-applied · **5** need review · **0** to archive

### Dates in this PR

No date in this diff was written by the pipeline. Every date change is in the review queue below,
with the sentence from the source page that supports it. That is by design — see `docs/DATA-PIPELINE.md`.

### Needs review

Open `/admin/review` locally, or read them here:

<details><summary><strong>Shad Canada</strong> — Shad Canada (45/100)</summary>

Source: https://shad.ca/

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "SHAD Canada Summer Program" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `SHAD Canada Summer Program` → `Shad Canada` |
| organization | organization: `SHAD` → `Shad Canada` |
| category | category: `STEM` → `Summer program` |
| cost_type | cost_type: `$6,500 — need-based financial aid available for most applicants` → `Unknown` |
| location_type | location_type: `In person, residential` → `Unknown` |
| summary | summary: `Month-long STEAM and entrepreneurship residency on a Canadian university campus.` → `Shad Canada offers a pre‑university STEAM and entrepreneurship summer experience` |
| eligibility | eligibility: `Students in Grades 10–12 the year before the program. Strong academics and a wri` → `High school students` |

Extractor notes:
- Page provides no specific application deadline, open date, program start or end dates, grade eligibility, cost details, or location specifics.

</details>

<details><summary><strong>Canadian Computing Competition</strong> — CEMC, University of Waterloo (75/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/ccc

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Canadian Computing Competition (CCC)" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Canadian Computing Competition (CCC)` → `Canadian Computing Competition` |
| category | category: `STEM` → `Computer programming competition` |
| program_start_date | program_start_date: _(none)_ → `2027-02-17` |
| cost_type | cost_type: `Small school-set registration fee` → `Free` |
| location_type | location_type: `Written at your school` → `Hybrid` |
| location_note | location_note: `Ontario-wide` → `Students complete the contest online at their school` |
| summary | summary: `National programming contest and the entry point to Canada's IOI team.` → `Students take a three‑hour online programming contest at their school, solving f` |
| eligibility | eligibility: `Any secondary school student. Your school must register you as a contest centre.` → `Open to any secondary school student (Junior or Senior level) regardless of grad` |

Evidence:
- **program_start_date** = `2027-02-17` (labelled) — “North and South America: Wednesday, February 17, 2027”

Extractor notes:
- Ordering deadline (Feb 11, 2027) is for schools to order contest materials, not an individual application deadline.

</details>

<details><summary><strong>Euclid Contest</strong> — University of Waterloo - CEMC (85/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/euclid

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Euclid Mathematics Contest" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Euclid Mathematics Contest` → `Euclid Contest` |
| organization | organization: `CEMC, University of Waterloo` → `University of Waterloo - CEMC` |
| category | category: `STEM` → `Mathematics contest` |
| app_deadline | app_deadline: `2027-03-25` → `2027-03-11` |
| program_start_date | program_start_date: _(none)_ → `2027-04-06` |
| program_end_date | program_end_date: _(none)_ → `2027-04-07` |
| cost_type | cost_type: `Registration fee set by your school` → `$18.00 contest fee per participant, plus $5.00 processing fee and shipping fees` |
| location_type | location_type: `Written at your school` → `In-Person` |
| location_note | location_note: `Ontario-wide` → `Administered in schools; participants write at school` |
| application_link | application_link: `https://www.cemc.uwaterloo.ca/contests/euclid.html` → `https://cemc.uwaterloo.ca/contests/euclid.html` |
| summary | summary: `Senior math contest used in Waterloo admission and scholarship decisions.` → `The Euclid Contest is a one‑day mathematics competition for senior secondary stu` |
| eligibility | eligibility: `Primarily Grade 12, open to any student who has covered the material.` → `Students in their final year of secondary school or CÉGEP students; motivated st` |

Evidence:
- **app_deadline** = `2027-03-11` (prose) — “Ordering deadline: Thursday, March 11, 2027”
  ⚠️ **School ordering deadline, not an individual student application**
- **program_start_date** = `2027-04-06` (prose) — “North and South America: Tuesday, April 6, 2027”
- **program_end_date** = `2027-04-07` (prose) — “Outside North and South America: Wednesday, April 7, 2027”

Extractor notes:
- Ordering deadline is a school ordering date, not an individual student application deadline.
- Contest dates differ by region: April 6, 2027 for North and South America and April 7, 2027 elsewhere.

</details>

<details><summary><strong>Quantum School for Young Students</strong> — Institute for Quantum Computing, University of Waterloo (77/100)</summary>

Source: https://uwaterloo.ca/institute-for-quantum-computing/outreach/qsys

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Quantum School for Young Students (QSYS)" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Quantum School for Young Students (QSYS)` → `Quantum School for Young Students` |
| category | category: `STEM` → `Quantum enrichment program` |
| grade_levels | grade_levels: `11,12` → `10,11,12` |
| app_deadline | app_deadline: `2027-03-15` → `2027-05-02` |
| program_start_date | program_start_date: _(none)_ → `2027-08-03` |
| program_end_date | program_end_date: _(none)_ → `2027-08-12` |
| cost_type | cost_type: `Tuition plus residence, with financial assistance available` → `Free` |
| location_type | location_type: `In person, residential` → `Hybrid` |
| location_note | location_note: `Waterloo` → `Online with optional in-person lab day in Waterloo region` |
| summary | summary: `Intensive introduction to quantum information science.` → `Students attend a two-week online quantum science program with expert lectures, ` |
| eligibility | eligibility: `Students entering their final year of high school, selected by application.` → `The virtual sessions at QSYS are open to high-school students enrolled in a Cana` |

Evidence:
- **app_deadline** = `2027-05-02` (prose) — “Applications are open now and close Sunday, May 2, 2027.”
- **program_start_date** = `2027-08-03` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”
- **program_end_date** = `2027-08-12` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”

Extractor notes:
- Application open date not specified; program is free.
- Optional in-person lab day on August 16, 2027 is separate from main online session.

</details>

<details><summary><strong>Go ENG Girl</strong> — Ontario Network of Women in Engineering (84/100)</summary>

Source: https://onwie.ca/programs/go-eng-girl

- Date change detected — program_start_date: null → 2026-10-03; program_end_date: null → 2026-11-28. Dates never auto-publish.
- Found via catalogue re-crawl.

| field | change |
| --- | --- |
| category | category: `STEM` → `Engineering outreach` |
| grade_levels | grade_levels: `9,10,11,12` → `9,10` |
| program_start_date | program_start_date: _(none)_ → `2026-10-03` |
| program_end_date | program_end_date: _(none)_ → `2026-11-28` |
| location_type | location_type: `In person, one day` → `In-Person` |
| location_note | location_note: `Ontario universities` → `Various university campuses across Canada` |
| application_link | application_link: `https://onwie.ca/programs/go-eng-girl/` → `https://onwie.ca/programs/go-eng-girl` |
| summary | summary: `One-day campus engineering event hosted across Ontario universities.` → `Participants attend a day of hands‑on engineering activities and talks from wome` |
| eligibility | eligibility: `Girls and gender-diverse students in Grades 7–12, with a parent or guardian.` → `Girls and non‑binary youth in grades 7‑10` |

Evidence:
- **program_start_date** = `2026-10-03` (prose) — “Guelph University: Saturday, October 3, 2026”
- **program_end_date** = `2026-11-28` (prose) — “Laurentian University: Saturday, November 28, 2026”

Extractor notes:
- Multiple event dates; earliest date used as program start, latest as program end.
- Grades 7‑10 include only grades 9‑10 within the 9‑12 range.

</details>

<details><summary>Discovery log</summary>

```
Needs verification: "DEEP Summer Academy" — check failed (400 {"error":{"message":"Failed to parse tool call arguments as JSON","type":"invalid_request_error","code":"tool_use_failed","failed_generation":"{\"name\": \"triage\", \"arguments\": {\"kind\":\"program\",\"reason\":\"The page is dedicated to a single opportunity – the DEEP Summer Academy 2023 – rather than listing multiple opportunities. It is aimed\"}"}}).
Needs verification: "Canada-Wide Science Fair" — check failed (400 {"error":{"message":"Failed to parse tool call arguments as JSON","type":"invalid_request_error","code":"tool_use_failed","failed_generation":"{\"name\": \"triage\", \"arguments\": {\"kind\":\"program\",\"reason\":\"The page describes the Canada-Wide Science Fair, a specific national competition where students (grades 7-12) can apply as participants, as well as roles like volunteer, exhibitor, judge. It is a single opportunity for high school\"}"}}).
Needs verification: "VEX Robotics Ontario Provincials" — check failed (400 {"error":{"message":"Tool choice is required, but model did not call a tool","type":"invalid_request_error","code":"tool_use_failed","failed_generation":""}}).
hub uoft-outreach: FAILED — HTTP 403
hub uwaterloo-outreach: 4 candidate links
hub mcmaster-youth: 1 candidate links
hub queens-enrichment: FAILED — disallowed by robots.txt
hub western-youth: 1 candidate links
hub youth-science-canada: 5 candidate links
hub cemc: 11 candidate links
hub skills-ontario: 2 candidate links
hub shad: 6 candidate links
hub ontario-jobs-youth: 9 candidate links
hub canada-summer-jobs: 13 candidate links
hub ted-rogers-volunteer: FAILED — HTTP 403
hub duke-of-ed: FAILED — HTTP 403
search: No search API key configured — hub crawl only.
discovery: 52 unique, 52 not already in the catalogue
```

</details>