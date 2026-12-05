# Changelog

All notable changes to the Denver Digest (303 News) project will be documented in this file.

Versioning follows the date format: `vYYYY.M.D`

## v2026.12.5

### Removed: the world top story

303 News no longer runs a national/world story at the top of each day.
Removed from the generator (the Google News clustering and its Claude call),
the saved JSON, the email, and the site. Older days' saved top stories no
longer render. Saves about 2 Brave queries and one Claude call per day.

### Added: Brighton & Adams County Week Ahead (Fridays)

A second regional guide alongside Parker & Douglas County, same window
(Friday through the following Friday), filters, and curation. Stored as
`brightonEvents`. The regional guides are now config-driven
(`REGION_GUIDES` in `scripts/generate_digest.py`).

Sources, verified 2026-12-05: City of Brighton, Brighton Recreation Center,
Brighton Parks & Recreation, and The Armory Performing Arts Center (CivicPlus
iCal); Anythink Libraries (Communico JSON, new reader, capped at 25 with the
Brighton branch first); Adams County (The Events Calendar iCal); Westminster
city, parks, and nature-program calendars; Barr Lake State Park. Plus six
Brave queries, with results about Brightons outside Colorado dropped. Not
usable: Brighton Chamber (403 to scripts), Thornton and Northglenn (no
machine-readable calendar), Commerce City (403), Patch Brighton (empty).

Dry run 2026-12-05 for Friday 2026-12-11: 15 Brighton events (10 in
Brighton), 14 Parker events. Claude cost for a full Friday run about $0.21.

### Changed: the regional guides are expandable

On the site, Parker & Douglas County and Brighton & Adams County each show
as a closed bar with an event count and open on tap. The metro Weekend
Activity Guide is unchanged. The email lists both guides in full, Parker
first (email clients can't collapse sections reliably).

## v2026.10.10

### Changed: Claude Sonnet 4.6 -> Claude Sonnet 5.5

Measured in dry runs on 2026-10-10 against the same day's news:

| Call | Sonnet 4.6 (typical) | Sonnet 5.5 |
|---|---|---|
| News curation | $0.097 | $0.083 |
| Top world story | $0.013 | $0.012 |
| Metro weekend guide (Fri) | $0.055 | $0.028 |
| Parker week ahead (Fri) | $0.090 | $0.047 |
| Full Friday run | $0.243 | $0.170 |

About $3.20 a month, down from about $4.00. Summaries: median 154 words,
all three paragraphs (production median 168).

**Request changes (in `claude_message()`, which every call now uses):**

- Model `claude-sonnet-5-5` at `output_config.effort: "low"` with adaptive
  thinking, Anthropic's starting point for content generation and
  extraction
- Reply text is read by block type, because Sonnet 5.5 replies can begin
  with a `thinking` block
- Server-side refusal fallback (`fallbacks: "default"`, beta
  `server-side-fallback-2026-07-01`), plus a client-side retry on
  `claude-sonnet-4-6` for any other decline or a rejected request, so a
  hard news story can't blank a section
- Cost is computed from the model that served each call and totaled per run
- Output limits raised for the new tokenizer (~30% more tokens for the
  same text) and for thinking, which counts toward `max_tokens`
- Anthropic SDK pinned to `>=1.13.0,<2` for the `fallbacks` and
  `output_config` parameters

**Prompt change:** Sonnet 5.5 reads "3-4 paragraphs, each 2-4 sentences"
literally and writes tighter sentences, so the first dry run came back
30-40% shorter than production. The summary instruction now carries a
word target and a three-paragraph floor.

**New:** `--dry-run` flag and `dry_run` workflow input. Runs the pipeline
and prints the results; writes nothing, sends no email, and also builds both Friday
guides for the coming Friday so every Claude call is exercised.

**Not yet exercised on a real Friday:** the dry run on a Saturday built
the metro guide for the following Friday, and its search results (this
weekend's listings) correctly produced no events. The first live Friday
run is 2026-10-16.

## v2026.9.17

### Added: Parker & Douglas County Week Ahead (Fridays)

A second section, separate from the metro Weekend Activity Guide, focused
on Parker first and then the rest of Douglas County. It covers one week
at a time: the Friday it runs through the following Friday (eight days),
so the weekend plus the weekdays after it. It renders above the metro
guide on the site and in the email under the label "Parker & Douglas
County Week Ahead", with "In Parker" and "Around Douglas County" subheads.
Stored as `parkerEvents` in the daily JSON.

Parker Arts shows at the PACE Center and The Schoolhouse Theater are
treated as must-includes. The Parker Arts listing paginates and never
names the venue, so the parser walks up to three pages and reads each
in-window event page's structured data for the real venue and ticket
price.

**Sources (fetched directly, no Brave cost):**

- Town of Parker CivicPlus iCal feeds (community events, signature events)
- Parker Parks & Recreation CivicPlus iCal feed
- Parker Arts / PACE Center events listing (paginated) plus each event
  page's JSON-LD for venue and price
- Parker Chamber of Commerce events page (GrowthZone)
- Douglas County events iCal feed (The Events Calendar)
- Town of Castle Rock CivicPlus iCal feeds (events, parks and recreation)
- Highlands Ranch Community Association events page
- Lone Tree Arts Center events page
- Live Well Douglas County iCal feed (county community events with full
  addresses; The Events Calendar)
- DougCo Social events page (county-wide aggregator, about 200 listings
  per week; capped at 56 per run, spread evenly across the eight days)
- Patch Parker calendar (events read from the page's `__NEXT_DATA__` JSON)
- Roxborough State Park and Castlewood Canyon State Park program cards
- Eventbrite "this weekend" pages for Parker, Castle Rock, and Highlands
  Ranch, read from the embedded JSON-LD and kept only when the venue is
  in a Douglas County town

Plus six Brave web queries for editorial roundups (Parker Chronicle,
Macaroni KID, etc.).

**Pipeline:** every feed is parsed into a normalized event, filtered to the
Friday-to-next-Friday window, stripped of meetings, hearings, networking,
and canceled items, and deduplicated. The result (plus up to 8 fetched
search results and the metro guide's titles, to avoid repeats) goes to one
Claude call that returns 10-16 picks, Parker first, each area in date
order. Dates are validated against the window and events are sorted by
area, then date.

**Script changes:**

- New `--parker-test` flag: builds only the Parker guide for the next
  Friday (and the week after it), prints it, writes nothing, sends nothing. Exposed in the workflow
  as the `parker_test` input for dry runs from the Actions tab.
- `MAX_BRAVE_QUERIES_PER_RUN` 55 -> 65 and `MAX_ANTHROPIC_CALLS_PER_RUN`
  6 -> 8 so a Friday with fallback searches still fits (about 34 Brave
  queries on a normal day, about 52 on Fridays)
- Email weekend blocks refactored into `_email_events_block()`; site
  renderer generalized to `renderEventsSection(events, label, emoji)`
- Feed fetches retry once after a pause on timeouts (the Town of Parker
  and Parker Rec calendars timed out from a runner in one dry run)
- Curation call gets 6000 output tokens for the week-long list, and a
  reply cut off at the limit is salvaged down to its complete events
  instead of discarded

**Notes for future maintenance:**

- parkeronline.org now redirects to parkerco.gov; the CivicPlus iCal URLs
  use `catID` 22 and 28 (Parker), 20 (Parker Rec), 18 and 111 (Castle Rock)
- Douglas County's REST endpoint ignores date parameters (cached), so the
  iCal export is used instead
- Colorado Community Media (Parker Chronicle) returns HTTP 429 to direct
  fetches; it is reached only through Brave results
- Eventbrite answers HTTP 405 to GitHub Actions runner IPs (works from a
  home connection). The source stays configured and is skipped cleanly
  when blocked; it contributed nothing in the two dry runs on 2026-09-17
- Brave returns results for Parker, Kansas / Arizona / South Dakota; those
  are dropped by `OTHER_PARKER_PATTERN` before curation
- Checked and rejected: Macaroni KID (one combined Highlands Ranch edition,
  JS-only events, no local roundup), Douglas County Libraries (Communico,
  JS-only), Colorado Community Media RSS (HTTP 429), Southlands (stale),
  Visit Castle Rock (AJAX, chamber-only), Downtown Parker (no dated events)

## v2026.7.4

### Fixed: Site served stale data when the GitHub Pages deploy failed silently

On 2026-07-04 the digest generated, emailed, and pushed correctly at 5:55 AM,
but GitHub's Pages deploy errored ("Deployment failed, try again later") and
the follow-up build hung in "building" for hours. The site served July 3
data all morning. Nothing in the pipeline verified the live site updated
after the push.

**Workflow changes:**

- New "Verify today's digest is live" step: after the push, polls
  `https://303news.org/site/data/<today>.json` for up to 4 minutes; if not
  live, requests a fresh Pages build via the API and polls again (up to 3
  attempts total) before failing the run
- New `14:00 UTC` schedule entry as a deploy-verification pass: generation
  no-ops (digest already exists) but the verify step re-checks the live
  site mid-morning and re-kicks Pages if needed
- Failure notification generalized to cover verify failures and now dedupes
  to one issue per day
- Fixed latent bug: the workflow token was never granted `issues: write`,
  so the existing failure-notification step could not actually create an
  issue. Added `issues: write` and `pages: write` to the permissions block
- Job timeout raised from 15 to 30 minutes to accommodate verification
  polling

## v2026.5.26

### Changed: Daily fire time moved to 6:00 AM Denver local, year-round

The GitHub Actions schedule cron (backup trigger) was firing at 6:15 AM Denver
local. Moved to 6:00 AM exactly so the email arrives at ~6:00 AM on the dot.

**Workflow changes:**
- `12:00 UTC` cron (was `12:15`) -> 6:00 AM MDT during summer
- `13:00 UTC` cron (was `13:15`) -> 6:00 AM MST during winter

**Script changes:**
- `check_denver_time()` rewritten. Old logic was buggy: it had a strict
  UTC-hour-based DST guard tied to the old 11:45/12:45 UTC cron times that
  no longer matched the actual `15 12 / 15 13` cron entries. During MDT,
  the guard would have rejected BOTH cron fires (including the correct
  one), so the backup was effectively non-functional during summer.
- New guard uses Denver local hour directly. Allows any fire between
  5:30 AM and 7:30 AM Denver local time (covers both DST states' 6:00 AM
  cron fires plus ~90 minutes of cron drift). Outside that window, exit.
- The script's `check_already_generated` continues to handle the case
  where both the primary (cron-job.org) and backup (GitHub schedule)
  fire on the same day -- the second one sees the file exists, exits.

**For 6:00 AM on the dot year-round, update cron-job.org primary trigger to:**
- Timezone: `America/Denver`
- Cron: `0 6 * * *` (or `55 5 * * *` if you want the email to actually
  ARRIVE at 6:00 AM after ~3-5 min of script processing)

This way cron-job.org handles DST automatically and fires once per day at
exactly 6:00 AM local time.

## v2026.4.13

### Fixed: Cross-day story deduplication

Old stories were appearing in the daily digest as if they were new. Three repeat stories appeared in the April 13 digest that had already been covered in prior days.

**Root causes identified:**

- Stories with homepage-only URLs (e.g. `denvergazette.com/` instead of a specific article path) bypassed the date filter, which relies on extracting dates from URL paths
- The update indicator word list was too broad -- words like "killed", "arrested", "dead" appear in first-day crime reporting just as often as in genuine updates, causing the cross-day dedup filter to incorrectly allow stale stories through
- The lookback window was only 3 days, so stories from 4+ days ago could reappear

**Changes:**

- Expanded cross-day dedup lookback from 3 days to 7 days
- Pruned update indicator words to only include terms that genuinely signal follow-up reporting (convicted, verdict, sentenced, lawsuit, etc.) and removed generic crime words (killed, dead, arrested, charged, etc.)
- Added homepage URL detection -- stories with no article path in the URL now face stricter similarity thresholds (0.40 vs 0.55) and keyword overlap thresholds (3 vs 4) since they are more likely stale search snippets
- Added strict mode for keyword-overlap dedup matches -- when stories share 4+ significant keywords (same event), only explicit update-signal words can bypass the filter; different wording of the same facts no longer counts as a "new angle"
- Strengthened the Claude curation prompt with more explicit dedup rules: different sources or slight rewording do NOT qualify as updates; genuine updates MUST be prefixed with "Update: "
