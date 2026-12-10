# Search Queries for Job Scraper

<!-- SETUP: Customize these queries based on your skills, target roles, and location -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`; Danish demos and any skill you add with `/add-portal` are included the same way. You do **not** need a matching `site:` line below for those CLIs to run.

The `site:` query templates in this file are the **WebSearch fallback** — for portals without a CLI, company career pages, or when a CLI fails.

## Search Sites

Primary (Markus is fully remote/international - LinkedIn is the main lever; no local job board configured yet):
- **linkedin.com/jobs** - primary search surface, covered by the `linkedin-search` CLI; no city filter needed since scope is fully remote/international
- No German/European board (StepStone, Xing, etc.) configured yet - run `/add-portal` if Markus wants one added later

Secondary (company career pages via Google):
- Direct Google searches with `site:` filters for known target companies (past applications include CrowdStrike, ServiceNow, Cohesity, Check Point, Coupa)

## Query Categories

Queries are grouped by priority. Location is intentionally omitted from most queries since the search scope is fully remote/international, not commute-bound.

### Priority 1: Global Head of Solution Consulting / VP-level Presales Leadership

These match Markus's strongest and most desired career direction.

```
site:linkedin.com/jobs "Global Head of Solution Consulting"
site:linkedin.com/jobs "VP Solutions Engineering"
site:linkedin.com/jobs "VP Sales Engineering"
```

### Priority 2: Senior Director / Presales Leadership

Adjacent seniority levels in the same functional lane.

```
site:linkedin.com/jobs "Senior Director Sales Engineering"
site:linkedin.com/jobs "Presales Leader"
site:linkedin.com/jobs "Presales Leadership" remote
```

### Priority 3: Security & Identity Domain Presales

Roles where the security/identity domain expertise is the primary draw.

```
site:linkedin.com/jobs "Solutions Engineering" "identity and access management" director OR VP
site:linkedin.com/jobs "Sales Engineering" "Zero Trust" leader
```

### Priority 4: Interim / Advisory Engagements

Broader net for interim executive and advisory work, matching current self-employed positioning.

```
site:linkedin.com/jobs "Interim" "Solutions Engineering" leadership
site:linkedin.com/jobs "Presales" advisor OR consultant remote
```

## Location Filter

Scope is fully remote/international - no commute-distance filtering applies. Verify instead that:
- The role is explicitly remote-friendly, or does not require relocation abroad (deal-breaker - see CLAUDE.md)
- Frequent international travel requirements are flagged for discussion, not auto-rejected

### LinkedIn CLI location sweep (required - do not search Germany only)

The `linkedin-search` CLI's `--location` flag is required by the underlying LinkedIn
search API, so "no city filter" from the paragraph above cannot mean passing nothing -
it means not narrowing to a single city/country when the actual scope is EMEA-wide.
Missing this caused a real gap: a VP-level Snowflake role based in London never
surfaced because only `--location "Germany"` was ever queried (caught 2026-12-08).

For each priority-category query, run the CLI search once per location in this list,
not just once with `"Germany"`:
- `"Germany"` (home base)
- `"United Kingdom"` (major EMEA tech-hub market)
- `"Netherlands"` (major EMEA tech-hub market)
- `"Remote"` (catches roles LinkedIn tags remote with no single country)

Add other EMEA hubs (e.g. `"France"`, `"Ireland"`, `"United Arab Emirates"`) if a run
keeps turning up relevant companies headquartered there. Do **not** add locations
outside EMEA (deal-breaker - see CLAUDE.md) - this list exists to widen inside EMEA,
not to go global. Dedup against `job_scraper/seen_jobs.json` as usual; the same role
reposted per-location is common and should collapse to one entry per unique URL.

## Seniority Exclusion Filter

Markus targets VP / Director / Head-of level presales leadership roles (second-line leadership and above - see CLAUDE.md Candidate Profile). **Exclude Team Lead-level roles entirely** - do not present them, even as "low match": titles containing "Team Lead", "Teamlead", "Teamleitung", "Teamleiter", or "Team Leader" (in English or German, with or without "(m/w/d)" suffixes) sit below his target seniority band and should be dropped at Step 3, not just scored low. Still record them in `seen_jobs.json` (status "skipped") so they are not re-fetched, but never list them in the Step 5 report.

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape [focus_area]" -> relevant category queries + custom focus-specific queries
