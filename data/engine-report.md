## Data engine run `2026-12-21-1c3035d4`

Crawled **20** pages · **17** model calls · ~**$0.00** · **0** auto-applied · **7** need review · **0** to archive

### Dates in this PR

No date in this diff was written by the pipeline. Every date change is in the review queue below,
with the sentence from the source page that supports it. That is by design — see `docs/DATA-PIPELINE.md`.

### Needs review

Open `/admin/review` locally, or read them here:

<details><summary><strong>Shad</strong> — Shad Canada (39/100)</summary>

Source: https://shad.ca/

- New listing (confidence 39/100, low).
- Found via catalogue re-crawl.

Extractor notes:
- Page provides no specific application deadline, open date, or program dates.
- Grade level eligibility not specified; assume open to high school students generally.
- Cost information not provided; financial support mentioned but no fee details.

</details>

<details><summary><strong>Canadian Computing Competition</strong> — Centre for Education in Mathematics and Computing (CEMC), University of Waterloo (49/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/ccc

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Canadian Computing Competition (CCC)" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Canadian Computing Competition (CCC)` → `Canadian Computing Competition` |
| organization | organization: `CEMC, University of Waterloo` → `Centre for Education in Mathematics and Computing (CEMC), University of Waterloo` |
| category | category: `STEM` → `Programming competition` |
| cost_type | cost_type: `Small school-set registration fee` → `Free for participants; schools may be invoiced for extra contests` |
| location_type | location_type: `Written at your school` → `In-Person` |
| summary | summary: `National programming contest and the entry point to Canada's IOI team.` → `Students take an online, timed programming contest at their school, solving five` |
| eligibility | eligibility: `Any secondary school student. Your school must register you as a contest centre.` → `Any secondary school student may enter, choosing Junior or Senior level based on` |

Extractor notes:
- Ordering deadline (Feb 11, 2027) is for schools to order contest materials, not a student application deadline.
- Contest dates are region-specific: Feb 17, 2027 for North and South America, Feb 18, 2027 for elsewhere; not represented as a single start date.

</details>

<details><summary><strong>Euclid Contest</strong> — University of Waterloo, CEMC (73/100)</summary>

Source: https://cemc.uwaterloo.ca/contests/euclid

- Looks like an existing listing under a different name.
- Found via catalogue re-crawl.
- Possible duplicate of "Euclid Mathematics Contest" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Euclid Mathematics Contest` → `Euclid Contest` |
| organization | organization: `CEMC, University of Waterloo` → `University of Waterloo, CEMC` |
| category | category: `STEM` → `Mathematics contest` |
| grade_levels | grade_levels: `11,12` → `9,10,11,12` |
| program_start_date | program_start_date: _(none)_ → `2027-04-06` |
| program_end_date | program_end_date: _(none)_ → `2027-04-06` |
| cost_type | cost_type: `Registration fee set by your school` → `$18.00 entry fee per participant, plus processing and shipping fees` |
| location_type | location_type: `Written at your school` → `In-Person` |
| location_note | location_note: `Ontario-wide` → `Written in school under supervision (any location)` |
| summary | summary: `Senior math contest used in Waterloo admission and scholarship decisions.` → `Students take a 2.5‑hour, 10‑question written mathematics contest at their schoo` |
| eligibility | eligibility: `Primarily Grade 12, open to any student who has covered the material.` → `Any full-time secondary school or CÉGEP student may write the Euclid Contest. Of` |

Evidence:
- **program_start_date** = `2027-04-06` (labelled) — “North and South America: Tuesday, April 6, 2027”
- **program_end_date** = `2027-04-06` (labelled) — “North and South America: Tuesday, April 6, 2027”

Extractor notes:
- Ordering deadline (March 11, 2027) is a school ordering date, not a student application deadline.
- Contest date varies by region; April 6, 2027 applies to North and South America (including Ontario).
- All four grades listed — confirm the page really says 9-12 rather than being silent.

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
| location_note | location_note: `Rotating host city` → `University of New Brunswick, Fredericton` |
| summary | summary: `National science fair reached by winning your regional fair first.` → `The Canada-Wide Science Fair brings together student finalists from regional fai` |
| eligibility | eligibility: `Students aged 12–20 who place at an affiliated regional fair.` → `Students from grades 7 through 12, winners of their respective regional STEM fai` |

Evidence:
- **program_start_date** = `2025-06-01` (prose) — “from June 1 to 6, 2025”
- **program_end_date** = `2025-06-06` (prose) — “from June 1 to 6, 2025”

Extractor notes:
- Program dates refer to the 2025 fair (June 1‑6, 2025) and may be outdated.
- No application deadline or link is provided on this page.
- All four grades listed — confirm the page really says 9-12 rather than being silent.

</details>

<details><summary><strong>Quantum School for Young Students</strong> — Institute for Quantum Computing, University of Waterloo (70/100)</summary>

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
| location_note | location_note: `Waterloo` → `Online sessions; optional in-person lab day in Waterloo region` |
| summary | summary: `Intensive introduction to quantum information science.` → `Students join a two‑week online program of lectures, discussions, problem‑solvin` |
| eligibility | eligibility: `Students entering their final year of high school, selected by application.` → `Virtual sessions are open to high‑school students enrolled in a Canadian high sc` |

Evidence:
- **app_deadline** = `2027-05-02` (labelled) — “APPLICATIONS DEADLINE MAY 2, 2027”
- **program_start_date** = `2027-08-03` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”
- **program_end_date** = `2027-08-12` (prose) — “QSYS 2027 is scheduled to take place online from August 3 to 12, 2027”

Extractor notes:
- Cost not mentioned on the page; cost type set to Unknown.
- Application link not provided in the page text.
- Optional in‑person lab day occurs on August 16, 2027, after the online program end date.

</details>

<details><summary><strong>Unknown</strong> — Unknown (28/100)</summary>

Source: https://onwie.ca/programs/go-eng-girl

- New listing (confidence 28/100, low).
- Found via catalogue re-crawl.

Extractor notes:
- Page contained only a verification message; no program details could be extracted.

</details>

<details><summary><strong>Chemistry Olympiad</strong> — Unknown (0/100)</summary>

Source: https://cheminst.ca/programs/chemistry-olympiad

- Extractor does not think this page is a single program.
- Found via catalogue re-crawl.
- Possible duplicate of "Canadian Chemistry Olympiad — National Exam" — title 100% similar, same domain.

| field | change |
| --- | --- |
| title | title: `Canadian Chemistry Olympiad — National Exam` → `Chemistry Olympiad` |
| organization | organization: `Chemical Institute of Canada` → `Unknown` |
| category | category: `STEM` → `Unknown` |
| cost_type | cost_type: `Free or small school fee` → `Unknown` |
| location_type | location_type: `Written at your school` → `Unknown` |
| summary | summary: `Written exam selecting Canada's International Chemistry Olympiad team.` → `No program details available on the page.` |

Extractor notes:
- Page only contains verification placeholder; no program information found.

</details>

<details><summary>Discovery log</summary>

```
Needs verification: "DEEP Summer Academy" — check failed (400 {"error":{"message":"Tool choice is required, but model did not call a tool","type":"invalid_request_error","code":"tool_use_failed","failed_generation":""}}).
Needs verification: "Canadian Physics Olympiad (CPhO)" — check failed (400 {"error":{"message":"Tool choice is required, but model did not call a tool","type":"invalid_request_error","code":"tool_use_failed","failed_generation":""}}).
hub uoft-outreach: FAILED — HTTP 403
hub uwaterloo-outreach: 4 candidate links
hub mcmaster-youth: 0 candidate links
hub queens-enrichment: FAILED — disallowed by robots.txt
hub western-youth: 1 candidate links
hub youth-science-canada: FAILED — This operation was aborted
hub cemc: 11 candidate links
hub skills-ontario: 0 candidate links
hub shad: 6 candidate links
hub ontario-jobs-youth: 9 candidate links
hub canada-summer-jobs: FAILED — disallowed by robots.txt
hub ted-rogers-volunteer: FAILED — HTTP 403
hub duke-of-ed: FAILED — HTTP 403
search: No search API key configured — hub crawl only.
discovery: 31 unique, 31 not already in the catalogue
```

</details>