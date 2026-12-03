## Data engine run `2026-12-01-564b4c8b`

Crawled **20** pages · **15** model calls · ~**$0.00** · **0** auto-applied · **7** need review · **0** to archive

### Dates in this PR

No date in this diff was written by the pipeline. Every date change is in the review queue below,
with the sentence from the source page that supports it. That is by design — see `docs/DATA-PIPELINE.md`.

### Needs review

Open `/admin/review` locally, or read them here:

<details><summary><strong>Shad</strong> — Shad Canada (57/100)</summary>

Source: https://shad.ca/

- New listing (confidence 57/100, medium).
- Found via catalogue re-crawl.

Extractor notes:
- Only the year 2027 is mentioned; no specific application or program dates are provided.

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
| cost_type | cost_type: `Small school-set registration fee` → `Free` |
| location_type | location_type: `Written at your school` → `In-Person` |
| location_note | location_note: `Ontario-wide` → `Written in school` |
| application_link | application_link: `https://www.cemc.uwaterloo.ca/contests/computing.html` → `https://cemc.uwaterloo.ca/contests/computing.html` |
| summary | summary: `National programming contest and the entry point to Canada's IOI team.` → `Students take a three‑hour, five‑question programming contest at their school, w` |
| eligibility | eligibility: `Any secondary school student. Your school must register you as a contest centre.` → `Any secondary‑school student (including those outside Canada) may register; part` |

Evidence:
- **app_deadline** = `2027-02-11` (labelled) — “Ordering deadline: Thursday, February 11, 2027”
  ⚠️ **School ordering deadline, not an individual student application**

Extractor notes:
- Start date varies by region (Feb 17 or Feb 18, 2027); not captured as a single date.
- Ordering deadline is for schools to order contest materials, not a personal application deadline.

</details>

<details><summary><strong>Euclid Contest</strong> — CEMC (77/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/euclid

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Euclid Mathematics Contest" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Euclid Mathematics Contest` → `Euclid Contest` |
| organization | organization: `CEMC, University of Waterloo` → `CEMC` |
| category | category: `STEM` → `Mathematics contest` |
| app_deadline | app_deadline: `2027-03-25` → `2027-03-11` |
| program_start_date | program_start_date: _(none)_ → `2027-04-06` |
| cost_type | cost_type: `Registration fee set by your school` → `$18.00 per participant (plus processing and shipping fees)` |
| location_type | location_type: `Written at your school` → `In-Person` |
| location_note | location_note: `Ontario-wide` → `Administered in schools; participants write individually on paper` |
| summary | summary: `Senior math contest used in Waterloo admission and scholarship decisions.` → `The Euclid Contest is a timed, written mathematics competition for senior second` |
| eligibility | eligibility: `Primarily Grade 12, open to any student who has covered the material.` → `Open to senior secondary (grade 12) or CÉGEP students; motivated younger student` |

Evidence:
- **app_deadline** = `2027-03-11` (labelled) — “Ordering deadline: Thursday, March 11, 2027”
  ⚠️ **School ordering deadline, not an individual student application**
- **program_start_date** = `2027-04-06` (labelled) — “North and South America: Tuesday, April 6, 2027”

Extractor notes:
- Grade eligibility not strictly limited; page mentions final‑year students but also welcomes lower grades.
- Two contest dates are listed; start date uses the North and South America date.

</details>

<details><summary><strong>Canada-Wide Science Fair</strong> — Youth Science Canada (72/100)</summary>

Source: https://youthscience.ca/science-fairs/cwsf

- Date change detected — program_start_date: null → 2025-06-01; program_end_date: null → 2025-06-06. Dates never auto-publish.
- Changes needing review: category, cost_type, location_type, location_note, summary, eligibility.
- Confidence 72/100.
- Found via catalogue re-crawl.

| field | change |
| --- | --- |
| category | category: `STEM` → `Science fair` |
| program_start_date | program_start_date: _(none)_ → `2025-06-01` |
| program_end_date | program_end_date: _(none)_ → `2025-06-06` |
| cost_type | cost_type: `Free for finalists; regional fair entry may have a small fee` → `Unknown` |
| location_type | location_type: `In person` → `In-Person` |
| location_note | location_note: `Rotating host city` → `University of New Brunswick, Fredericton` |
| summary | summary: `National science fair reached by winning your regional fair first.` → `The Canada-Wide Science Fair brings together student finalists from regional STE` |
| eligibility | eligibility: `Students aged 12–20 who place at an affiliated regional fair.` → `Students from grades 7 through 12 who are winners of their respective regional S` |

Evidence:
- **program_start_date** = `2025-06-01` (prose) — “June 1 to 6, 2025”
- **program_end_date** = `2025-06-06` (prose) — “June 1 to 6, 2025”

Extractor notes:
- Program dates refer to the 2025 fair (June 1-6, 2025), which is past; current fair dates not provided.
- All four grades listed — confirm the page really says 9-12 rather than being silent.

</details>

<details><summary><strong>Quantum School for Young Students</strong> — Institute for Quantum Computing, University of Waterloo (69/100)</summary>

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
| cost_type | cost_type: `Tuition plus residence, with financial assistance available` → `Unknown` |
| location_type | location_type: `In person, residential` → `Hybrid` |
| location_note | location_note: `Waterloo` → `Online virtual sessions; optional in‑person lab day in Waterloo on August 16, 20` |
| summary | summary: `Intensive introduction to quantum information science.` → `Students attend online lectures, group discussions and problem‑solving sessions ` |
| eligibility | eligibility: `Students entering their final year of high school, selected by application.` → `Virtual sessions are open to high‑school students enrolled in a Canadian high sc` |

Evidence:
- **app_deadline** = `2027-05-02` (prose) — “Applications are open now and close Sunday, May 2, 2027.”
- **program_start_date** = `2027-08-03` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”
- **program_end_date** = `2027-08-12` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”

Extractor notes:
- Application open date not specified; left as null.
- Cost not mentioned on the page, marked as Unknown.
- Optional in‑person lab day on August 16, 2027 is outside the main program date range.

</details>

<details><summary><strong>Technovation Challenge</strong> — Technovation (39/100)</summary>

Source: https://technovation.org/

- New listing (confidence 39/100, low).
- Found via catalogue re-crawl.

Extractor notes:
- No application deadline or dates provided on page.
- No grade level restrictions stated; grade_levels left empty.
- Location not specified; set to Unknown.
- No explicit application link URL found.

</details>

<details><summary><strong>Go ENG Girl</strong> — Ontario Network of Women in Engineering (45/100)</summary>

Source: https://onwie.ca/programs/go-eng-girl

- Changes needing review: category, grade_levels, location_type, location_note, summary, eligibility.
- Confidence 45/100.
- Found via catalogue re-crawl.

| field | change |
| --- | --- |
| category | category: `STEM` → `Engineering outreach event` |
| grade_levels | grade_levels: `9,10,11,12` → `9,10` |
| location_type | location_type: `In person, one day` → `In-Person` |
| location_note | location_note: `Ontario universities` → `Various host universities across Canada` |
| summary | summary: `One-day campus engineering event hosted across Ontario universities.` → `Go ENG Girl is a free, one‑day event where girls and non‑binary youth in grades ` |
| eligibility | eligibility: `Girls and gender-diverse students in Grades 7–12, with a parent or guardian.` → `Girls and non-binary youth in grades 7-10` |

Extractor notes:
- Multiple event dates at different universities; no single program start/end date.
- No application deadline or registration link provided on the page.
- Grade eligibility includes grades 7‑10; only grades 9‑10 apply to high school students.

</details>

<details><summary>Discovery log</summary>

```
Needs verification: "DEEP Summer Academy" — check failed (400 {"error":{"message":"Tool choice is required, but model did not call a tool","type":"invalid_request_error","code":"tool_use_failed","failed_generation":""}}).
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