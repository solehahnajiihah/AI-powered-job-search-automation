# AI-powered-job-search-automation 

An n8n workflow that turns recent JobStreet Malaysia listings into a resume-based shortlist in Google Sheets.

The workflow collects job listings, skips jobs already recorded, reads each job description, and uses OpenAI to assess how well it matches a candidate's résumé. It saves strong matches with concise reasons and skill gaps, while recording lower-scoring jobs separately to avoid evaluating them again.

**Built with:** n8n · Firecrawl · OpenAI · Google Docs · Google Sheets · JavaScript

## Why I built this

Searching across several job categories can produce repeated listings and many roles that do not fit a candidate's experience. On top of that, the whole process took a long time and sometimes it can reach 3 hours to find suitable jobs based on my resume and background. So, I decided to built this project to bring those searches into one workflow, make the results easier to review and improve the time efficiency. The goal is a useful daily shortlist with an explanation of each match and the skills that need further development.

## What it does

- Searches five configurable JobStreet Malaysia result pages covering entry-level data and AI roles.
- Uses search URLs configured for the last three days of listings.
- Extracts job IDs, titles, companies, locations, salaries, and links from scraped Markdown.
- Removes repeated job IDs within the current run and checks both existing spreadsheet tabs.
- Compares each new job description with a résumé stored in Google Docs.
- Assigns a suitability rating from 1 to 5 and identifies skill and software gaps.
- Saves ratings **4–5** to `MatchedJobs`; ratings **1–3** and insufficient-information results go to `RejectedJobs`.
- Runs daily at **08:00 Asia/Kuala_Lumpur** after configuration and activation.

This is a personal job-search assistant. It does not submit applications or make hiring decisions.

## Workflow

```mermaid
flowchart TD
    A[Daily schedule] --> B[Read résumé from Google Docs]
    B --> C[Read matched and rejected job IDs]
    C --> D[Load JobStreet search URLs]
    D --> E[Firecrawl: scrape search pages]
    E --> F[OpenAI: extract job records]
    F --> G[Remove duplicates and incomplete records]
    G --> H{Already in either sheet?}
    H -->|Yes| I[Skip]
    H -->|No| J[Process one job at a time]
    J --> K[Wait 2 seconds]
    K --> L[Firecrawl: scrape job description]
    L --> M[OpenAI: compare job with résumé]
    M --> N[Validate JSON and format result]
    N --> O{Rating greater than 3?}
    O -->|Yes| P[Append to MatchedJobs]
    O -->|No or null| Q[Append to RejectedJobs]
    P --> J
    Q --> J
```

## Get started

1. Use an n8n instance that supports the exported node versions and install the official Firecrawl community package, `@mendable/n8n-nodes-firecrawl`. See the [Firecrawl node documentation](https://github.com/firecrawl/n8n-nodes-firecrawl).
2. Create a Google Doc containing your résumé. Create one spreadsheet with tabs named `MatchedJobs` and `RejectedJobs`. Copy the header row from each [CSV template](examples/).
3. Download [jobstreet-ai-job-tracker.json](workflows/jobstreet-ai-job-tracker.json) and import it into a **new** n8n workflow using the workflow menu's JSON/file import option. See [n8n's import documentation](https://docs.n8n.io/build/manage-workflows/export-and-import.md).
4. Select your Google Docs, Google Sheets, Firecrawl, and OpenAI credentials in the relevant nodes.
5. Replace `YOUR_RESUME_DOCUMENT_ID` in `Get Resume`, and `YOUR_SPREADSHEET_ID` in all four Google Sheets nodes. Refresh the sheet columns if n8n requests it.
6. Review the search URLs, model selections, and schedule. Both AI nodes use `gpt-5-mini` in this template; select an accessible model in your own account if needed.
7. Test manually with one search URL and a small set of jobs. Check both spreadsheet branches before activating the schedule.

The export is inactive and contains no saved credentials or pinned execution data. It requires configuration before it can run. 
## How the scoring works

The relevance prompt asks the model to compare evidence from the résumé with job requirements, including projects, internships, and transferable skills.

| Criterion | Weight |
| --- | ---: |
| Technical skills | 30% |
| Software, tools, and technologies | 20% |
| Work and project experience | 20% |
| Education | 20% |
| Seniority and experience level | 10% |
| Industry knowledge and transferable skills | 10% |

Within each criterion, mandatory requirements receive three times the weight of preferred requirements; unspecified requirements receive twice the weight. A match receives 1, a partial match 0.5, and an unevidenced requirement 0. Unspecified criteria have their weights redistributed.

| Rating | Prompt-defined match range | Destination |
| --- | --- | --- |
| 5 | At least 85% | MatchedJobs |
| 4 | 70% to below 85% | MatchedJobs |
| 3 | 50% to below 70% | RejectedJobs |
| 2 | 25% to below 50% | RejectedJobs |
| 1 | Below 25% | RejectedJobs |
| null | Insufficient information | RejectedJobs; review manually |

An explicit failure of a non-negotiable eligibility requirement caps the rating at 2; an unverifiable requirement caps it at 4. These are **prompt instructions**, not a separately calculated or calibrated scoring model. The workflow stores the rating, reasons, and gaps; it does not store a calculated percentage.

The [system prompt](prompts/relevance-system.md) and [user prompt](prompts/relevance-user.md) are included for review. 

## Output

Both tabs use the same columns:

`job_id`, `title`, `companyName`, `location`, `salary`, `rating_score`, `reason_score`, `skill_gaps`, `software_gaps`, `link`, `posted_at`.

Reasons and gap arrays are written as newline-separated text. All the outputs are stored inside Google Sheets.

## Design choices and limits

- **Deduplicate before scoring:** spreadsheet history prevents repeat processing of recorded IDs, including rejected jobs. It is not a database uniqueness constraint; overlapping runs can still append duplicates.
- **Separate extraction and matching:** one model structures listing data; another call evaluates each job against the résumé.
- **Process one job at a time:** each iteration follows one spreadsheet branch before returning to the loop. The two-second pause adds spacing but does not guarantee compliance with provider rate limits.
- **Keep review possible:** reasons and gaps accompany each result. AI output can be inaccurate, so review the actual listing before applying.
- **Keep personal data out of Git:** the repository uses document placeholders and synthetic examples. At runtime, the résumé and job description are sent to OpenAI, scraped pages pass through Firecrawl, and results are written to Google Sheets. n8n execution history may also contain this data.
- **Expect maintenance:** page-layout changes, blocked scraping, model availability, and API limits can interrupt the workflow. Only listings present on the configured search pages are collected; pagination is not implemented.
- **Revisit rejected jobs when your résumé changes:** recorded IDs are skipped on later runs. Remove selected rows from your own tracker if you want those jobs evaluated again.

## Validation status

This repository was prepared from an inspected 22-node n8n export. The public template includes documented configuration and reliability changes; it is not a byte-for-byte backup. 

Structural checks and local JavaScript fixture checks were performed while preparing the files. A fresh import and an end-to-end run with configured services have **not** been verified. No benchmark, accuracy, cost, or time-saving metrics are claimed.

## Possible next improvements

- Add configurable search inputs.
- Add retries, error notifications, and a separate review queue for insufficient-information results.
- Add structured model output enforcement and a labelled evaluation dataset.
- Add application status and follow-up tracking.
