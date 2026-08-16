# Debate Catalog

Opponent scouting for LD: pulls disclosed rounds/arguments from OpenCaselist,
pulls win/loss from Tabroom, joins them, and helps you pick which of your own
files to read against a given opponent.

## Status of this build

This is **phase 1: the data pipeline**, per your priority. It's real, working
code against a verified live API (OpenCaselist) plus a scraper skeleton for
Tabroom that needs a few minutes of live tuning (see below - Tabroom has no
public API, so this part can't be pre-verified from a sandboxed environment).
The dashboard UI is intentionally minimal right now - phase 2.

## Before you touch code: two things worth knowing

1. **OpenCaselist requires your real, Tabroom-linked login.** There's no
   anonymous or API-key access - `POST /login` validates against Tabroom's
   own auth. Use your own account, don't share the session, and keep
   `SCRAPER_DELAY_MS` reasonable (default 1.5s). This is free infrastructure
   volunteers run for the debate community - don't hammer it.
2. **Check OpenCaselist's and Tabroom's terms before scraping at scale**,
   especially if you plan to run this against schools/teams other than your
   own or share the output publicly. Both sites exist because coaches and
   students voluntarily disclose - this tool is meant for personal prep, not
   redistribution. I haven't reviewed their current ToS for you; do that
   yourself before running this beyond your own scouting.

## Setup

```bash
npm install
npx prisma generate
npx prisma db push      # creates dev.db (SQLite) from prisma/schema.prisma
```

Edit `.env` (already created, just fill in the blanks):
- `TABROOM_USERNAME` / `TABROOM_PASSWORD` - your real account, linked on opencaselist.com
- `SCRAPER_USER_AGENT` - put actual contact info in it, don't pretend to be a browser
- `SCRAPER_DELAY_MS` - leave at 1500+ unless you have a reason not to

## Running the pipeline

**1. Sync OpenCaselist** (arguments, no win/loss):

```bash
npm run sync:opencaselist -- --caselist hsld25
# or scope to one school while you're testing:
npm run sync:opencaselist -- --caselist hsld25 --school "SomeSchool"
```

Caselist slugs look like `hsld25` (event + 2-digit year). If you're not sure
of the slug, the script will print all available ones when you pass a slug
that doesn't match.

**2. Scrape Tabroom results** (win/loss, no arguments):

```bash
# find the right tourn_id/entry_id for a competitor:
npm run scrape:tabroom -- --search "Jane Smith"

# then pull their round-by-round results:
npm run scrape:tabroom -- --tourn 12345 --entry 67890 --name "Some Tournament"
```

**Read `lib/scrapers/tabroom-scraper.ts` first.** Tabroom has no public API.
`staging.tabroom.com` is the pre-release test build of their in-progress
rewrite and its markup isn't something I can verify from here - I built the
selectors from Tabroom's known long-standing URL/page conventions, but you
should open a real results page, inspect the HTML, and adjust the
`SELECTORS` object if rows don't come back. This is a 5-10 minute fix, not a
rewrite - the scraping/parsing logic around it is solid.

**3. Join the two datasets** for a team, so win-rates show up:

```ts
import { linkRoundsToTabroomResults } from './lib/analysis/opponent-report';
await linkRoundsToTabroomResults(teamId);
```

(Wire this into a script or an API route once you know your workflow - it's
exposed as a plain function on purpose.)

**4. View it**: `npm run dev` then open `http://localhost:3000`

## Why win-rate can show "—"

OpenCaselist's `Round` data has no outcome field - only tournament, side,
round, opponent, judge. Only Tabroom has win/loss. The two get joined by
matching tournament + opponent name + round label, which is inherently fuzzy
(OpenCaselist opponent names are free text; Tabroom's are canonical). Expect
some rounds to stay unlinked - that's the join failing to find a confident
match, not a bug eating your data.

## File organizer (your 1ACs/1NCs)

`lib/matching/file-matcher.ts` has the pieces:
- `extractTextFromDocx()` - pulls text out of uploaded .docx files (mammoth)
- `tagFile()` - runs the same argument-extraction heuristics used on cites
- `suggestFiles()` - ranks your files against a built `OpponentReport`,
  weighted by how often they run something and (when known) how well it's
  worked for them

There's no upload UI wired up yet (no page/API route) - the logic is ready,
plugging in a `<input type="file">` -> `/api/upload` route that calls these
is the natural phase-2 task. Say the word and I'll build that next.

**Known limitation, stated honestly:** matching right now is keyword/tag
based (shared argument labels), not semantic. It won't notice that your
"Set Col Bad" 1NC page answers their "Set Col K" 1AC unless the tags happen
to line up. A real v2 would embed file text and opponent argument text and
rank by cosine similarity - straightforward to add once you have enough real
files/cites to test against.

## Roadmap (not built yet - tell me which is next)

- Upload UI + `/api/upload` route for your files
- Embedding-based semantic file matching (v2 of the matcher above)
- Dashboard polish - search/filter across teams, trend charts over a season
- Scheduled re-sync (cron) instead of manual CLI runs
- Postgres instead of SQLite once this needs to run somewhere persistent

## Project layout

```
prisma/schema.prisma                  - data model (Caselist -> School -> Team -> Round -> Cite, TabroomResult, UserFile)
lib/scrapers/opencaselist-client.ts   - real OpenCaselist API client
lib/scrapers/tabroom-scraper.ts       - Tabroom HTML scraper (needs live tuning)
lib/analysis/argument-extraction.ts   - cite text -> normalized argument tags
lib/analysis/opponent-report.ts       - joins the two sources into per-argument stats
lib/matching/file-matcher.ts          - your files -> ranked suggestions vs an opponent
scripts/sync-opencaselist.ts          - CLI: pull one caselist into the DB
scripts/scrape-tabroom.ts             - CLI: pull one competitor's Tabroom results
app/                                   - minimal Next.js dashboard
```
