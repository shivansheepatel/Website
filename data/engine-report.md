## Data engine run `2026-12-08-4fffcb81`

Crawled **20** pages · **13** model calls · ~**$0.00** · **0** auto-applied · **5** need review · **0** to archive

### Dates in this PR

No date in this diff was written by the pipeline. Every date change is in the review queue below,
with the sentence from the source page that supports it. That is by design — see `docs/DATA-PIPELINE.md`.

### Needs review

Open `/admin/review` locally, or read them here:

<details><summary><strong>Shad</strong> — Shad Canada (41/100)</summary>

Source: https://shad.ca/

- New listing (confidence 41/100, low).
- Found via catalogue re-crawl.

Extractor notes:
- No specific application deadline, open/close dates, or program start/end dates are provided on the page.
- Eligibility is only broadly stated as "high school students"; no grade or age restrictions are listed.
- Cost information is not specified; the page mentions fee assistance but does not state a program fee.

</details>

<details><summary><strong>Canadian Computing Competition</strong> — CEMC, University of Waterloo (85/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/ccc

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Canadian Computing Competition (CCC)" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Canadian Computing Competition (CCC)` → `Canadian Computing Competition` |
| category | category: `STEM` → `Programming competition` |
| app_deadline | app_deadline: `2027-01-20` → `2027-02-11` |
| program_start_date | program_start_date: _(none)_ → `2027-02-17` |
| cost_type | cost_type: `Small school-set registration fee` → `Unknown` |
| location_type | location_type: `Written at your school` → `In-Person` |
| location_note | location_note: `Ontario-wide` → `At participant's school using the CCC Online Grader` |
| application_link | application_link: `https://www.cemc.uwaterloo.ca/contests/computing.html` → `https://cemc.uwaterloo.ca/contests/computing.html` |
| summary | summary: `National programming contest and the entry point to Canada's IOI team.` → `The Canadian Computing Competition is a timed, online programming contest that h` |
| eligibility | eligibility: `Any secondary school student. Your school must register you as a contest centre.` → `Open to any secondary school student; participants may choose Junior or Senior l` |

Evidence:
- **app_deadline** = `2027-02-11` (labelled) — “Ordering deadline: Thursday, February 11, 2027”
  ⚠️ **School ordering deadline, not an individual student application**
- **program_start_date** = `2027-02-17` (labelled) — “North and South America: Wednesday, February 17, 2027”

Extractor notes:
- Multiple contest dates (Feb 17 for NA, Feb 18 for other regions).
- Cost not specified for participants.

</details>

<details><summary><strong>Canada-Wide Science Fair</strong> — Youth Science Canada (66/100)</summary>

Source: https://youthscience.ca/science-fairs/cwsf

- Date change detected — program_start_date: null → 2025-06-01; program_end_date: null → 2025-06-06. Dates never auto-publish.
- Changes needing review: category, cost_type, location_type, location_note, summary, eligibility.
- Confidence 66/100.
- Found via catalogue re-crawl.

| field | change |
| --- | --- |
| category | category: `STEM` → `Science fair` |
| program_start_date | program_start_date: _(none)_ → `2025-06-01` |
| program_end_date | program_end_date: _(none)_ → `2025-06-06` |
| cost_type | cost_type: `Free for finalists; regional fair entry may have a small fee` → `Unknown` |
| location_type | location_type: `In person` → `In-Person` |
| location_note | location_note: `Rotating host city` → `University of New Brunswick, Fredericton, New Brunswick` |
| summary | summary: `National science fair reached by winning your regional fair first.` → `Students present their STEM projects at the Canada‑Wide Science Fair, competing ` |
| eligibility | eligibility: `Students aged 12–20 who place at an affiliated regional fair.` → `students from grades 7 through 12, winners of their respective regional STEM fai` |

Evidence:
- **program_start_date** = `2025-06-01` (prose) — “June 1 to 6, 2025”
- **program_end_date** = `2025-06-06` (prose) — “June 1 to 6, 2025”

Extractor notes:
- Program dates are for the 2025 fair; no current application dates are provided.
- Grade levels 7‑8 are mentioned on the page but are outside the allowed range for this field.
- All four grades listed — confirm the page really says 9-12 rather than being silent.

</details>

<details><summary><strong>Quantum School for Young Students</strong> — Institute for Quantum Computing, University of Waterloo (71/100)</summary>

Source: https://uwaterloo.ca/institute-for-quantum-computing/outreach/qsys

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Quantum School for Young Students (QSYS)" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Quantum School for Young Students (QSYS)` → `Quantum School for Young Students` |
| category | category: `STEM` → `Quantum education program` |
| grade_levels | grade_levels: `11,12` → `10,11,12` |
| app_deadline | app_deadline: `2027-03-15` → `2027-05-02` |
| program_start_date | program_start_date: _(none)_ → `2027-08-03` |
| program_end_date | program_end_date: _(none)_ → `2027-08-16` |
| cost_type | cost_type: `Tuition plus residence, with financial assistance available` → `Free` |
| location_type | location_type: `In person, residential` → `Hybrid` |
| location_note | location_note: `Waterloo` → `Online sessions; optional in-person lab day in Waterloo` |
| summary | summary: `Intensive introduction to quantum information science.` → `Students attend a week‑long online program of expert lectures, discussions and p` |
| eligibility | eligibility: `Students entering their final year of high school, selected by application.` → `The virtual sessions at QSYS are open to high-school students enrolled in a Cana` |

Evidence:
- **app_deadline** = `2027-05-02` (prose) — “Applications are open now and close Sunday, May 2, 2027.”
- **program_start_date** = `2027-08-03` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027, with an optional in-person lab day for students from the Waterloo region on Monday, August 16, 2027.”
- **program_end_date** = `2027-08-16` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027, with an optional in-person lab day for students from the Waterloo region on Monday, August 16, 2027.”

Extractor notes:
- No specific application open date provided; page says applications are open now.
- Application link not provided in page text.
- Optional in-person lab day on Aug 16, 2027; core online program runs Aug 3-12, 2027.
- Cost not mentioned; assumed free but not confirmed.

</details>

<details><summary><strong>Go ENG Girl</strong> — Ontario Network of Women in Engineering (51/100)</summary>

Source: https://onwie.ca/programs/go-eng-girl

- Changes needing review: category, grade_levels, cost_type, location_type, location_note, summary, eligibility.
- Confidence 51/100.
- Found via catalogue re-crawl.

| field | change |
| --- | --- |
| category | category: `STEM` → `Engineering outreach` |
| grade_levels | grade_levels: `9,10,11,12` → `9,10` |
| cost_type | cost_type: `Free` → `Free annual event` |
| location_type | location_type: `In person, one day` → `In-Person` |
| location_note | location_note: `Ontario universities` → `Various university campuses across Canada` |
| summary | summary: `One-day campus engineering event hosted across Ontario universities.` → `A free annual event where girls and non‑binary youth can attend hands‑on enginee` |
| eligibility | eligibility: `Girls and gender-diverse students in Grades 7–12, with a parent or guardian.` → `Girls and non‑binary youth in grades 7‑10 are eligible to attend.` |

Extractor notes:
- Multiple event dates per host university; no single program start or end date provided.
- No application deadline or opening date is listed on the page.

</details>

<details><summary>Discovery log</summary>

```
Needs verification: "DEEP Summer Academy" — check failed (400 {"error":{"message":"Failed to parse tool call arguments as JSON","type":"invalid_request_error","code":"tool_use_failed","failed_generation":"{\"name\": \"triage\", \"arguments\": {\"kind\":\"program\",\"reason\":\"The page is dedicated to the DEEP Summer Academy 2023, a specific opportunity (a summer program) for high‑school students. It does not list multiple opportunities but\"}"}}).
Needs verification: "Euclid Mathematics Contest" — check failed (400 {"error":{"message":"Tool call validation failed: tool call validation failed: parameters for tool record_program did not match schema: errors: [`/program_start_date`: missing properties: 'caveat', `/app_deadline`: missing properties: 'caveat']","type":"invalid_request_error","code":"tool_use_failed","failed_generation":"{\"name\": \"record_program\", \"arguments\": {\n  \"title\": \"Euclid Contest\",\n  \"organization\": \"University of Waterloo, CEMC\",\n  \"category\": \"Mathematics contest\",\n  \"grade_levels\": [12],\n  \"cost_type\": \"Paid\",\n  \"cost_note\": \"$18.00 contest fee per participant, plus $5.00 processing fee and applicable shipping fees\",\n  \"location_type\": \"In-Person\",\n  \"location_note\": \"Administered in schools; participants write individually on paper\",\n  \"required_documents\": [\"Student Information Form\"],\n  \"essay_prompts\": [],\n  \"application_link\": null,\n  \"summary\": \"Students take the Euclid Contest, a 10‑question mathematics test written on paper in school, and submit their solutions for marking.\",\n  \"eligibility\": \"Any full‑time secondary school or CÉGEP student may write the contest; to be an official participant you must be born on or after Jan 1 2008 and, for those in Canada, live in Canada and complete the Student Information Form.\",\n  \"app_deadline\": {\n    \"value\": \"2027-03-11\",\n    \"quote\": \"Ordering deadline: Thursday, March 11, 2027\",\n    \"evidence\": \"labelled\"\n  },\n  \"app_open_date\": null,\n  \"program_start_date\": {\n    \"value\": \"2027-04-06\",\n    \"quote\": \"North and South America: Tuesday, April 6, 2027\",\n    \"evidence\": \"labelled\"\n  },\n  \"program_end_date\": null,\n  \"rolling\": false,\n  \"not_a_program\": false,\n  \"notes\": [\n    \"Ordering deadline is for schools to place contest orders, not an individual student application deadline.\",\n    \"Program start date is the contest day; no separate end date is provided.\",\n    \"Grade level explicitly mentioned only for final year secondary school (Grade 12).\"\n  ]\n}}"}}).
hub uoft-outreach: FAILED — HTTP 403
hub uwaterloo-outreach: 4 candidate links
hub mcmaster-youth: 0 candidate links
hub queens-enrichment: FAILED — disallowed by robots.txt
hub western-youth: 1 candidate links
hub youth-science-canada: 5 candidate links
hub cemc: 11 candidate links
hub skills-ontario: 2 candidate links
hub shad: 5 candidate links
hub ontario-jobs-youth: 9 candidate links
hub canada-summer-jobs: 13 candidate links
hub ted-rogers-volunteer: FAILED — HTTP 403
hub duke-of-ed: FAILED — HTTP 403
search: No search API key configured — hub crawl only.
discovery: 50 unique, 50 not already in the catalogue
```

</details>