# Mini Database Monitor

This is my solution to the "Mini Database Monitor" home assignment. It answers one question:
**which queries are making the database slow, and since when?**

It has two parts:

- **A Java collector.** Every 15 seconds it polls PostgreSQL's `pg_stat_statements`, works out
  what each query did since the previous poll, and stores that in a `monitoring` schema. Set
  `POLL_INTERVAL_SECONDS` to change the interval.
- **A one-page React UI.** It lists the top queries, and you can sort them by total time, mean
  time or calls. Click a query to see its latency and call rate over time.

For the bonus I picked the **time-window selector (5, 15 or 60 minutes) with auto-refresh**.

![Top queries with one query expanded, after an index was dropped](docs/img/2-regress.png)

There is more detail in the repo if you want it:

- [docs/DESIGN.md](docs/DESIGN.md) describes the whole design.
- [docs/adr/](docs/adr/) has one short note per decision.
- [docs/AI-LOG.md](docs/AI-LOG.md) lists where the AI got things wrong.

## Running it

I used **Supabase** (free tier, PostgreSQL 17). The UI reads the `monitoring` schema directly
through Supabase's built-in API with the public key, so I didn't write a backend.

You'll need Java 21, Node 20.19 or newer, and Docker if you want to run the integration tests.

1. **Set up the database.** In the Supabase SQL editor, logged in as `postgres`:
   - Open [`db/collector-role.sql`](db/collector-role.sql), replace `CHANGE-ME` with a password,
     and run it. It creates a separate login for the collector.
   - Run [`db/monitoring.sql`](db/monitoring.sql). It creates the tables and the one function
     the UI calls.
   - Run `db/supabase-expose-monitoring.sql` from the
     [brief's repository](https://github.com/maayanosh/mini-database-monitor-assignment). Then
     add `monitoring` to "Exposed schemas" in the Data API settings, and reopen the settings to
     check that it saved.
2. **Configure.** Run `cp .env.example .env` and fill in the values. `DATABASE_URL` is the
   session-pooler connection string for the collector's login (the user is
   `mdm_collector.<project-ref>`). Only the values that start with `VITE_` reach the browser.
3. **Start the demo traffic.** Go to `load/` in the brief's repository. Use the admin connection
   string here, not the collector's:
   ```bash
   npm install
   set -a && . /path/to/this/repo/.env && set +a
   DATABASE_URL="$ADMIN_DATABASE_URL" node load.js seed
   DATABASE_URL="$ADMIN_DATABASE_URL" node load.js run
   ```
4. **Start the collector.**
   ```bash
   cd collector && set -a && . ../.env && set +a && ./mvnw -q compile exec:java
   ```
5. **Start the UI.**
   ```bash
   cd ui && npm install && npm run dev
   ```

To run the tests:

- `cd collector && ./mvnw verify` runs the collector's unit tests and its integration tests.
  The integration tests start a real PostgreSQL 17 in Docker.
- `cd ui && npm test` runs the UI tests.

## Use cases, and how I checked each one

I did the manual checks on 2026-12-04 against Supabase, while `load.js run` generated traffic.
The screenshots are in [docs/img/](docs/img/).

**1. As an on-call engineer, I can see which queries used the most database time in the last 15
minutes, and how often they ran.**

- By hand: the three slow queries built into the demo shop came out on top by total time. They
  are the order-total query (a missing index), the weekly report (it scans a whole table) and an
  `UPDATE` that waits on locks. The customer lookup came out on top by number of calls
  ([screenshot](docs/img/1-baseline.png)).
- Test: each interval gets exactly the number of calls that were made in it
  (`CollectorIT.firstPollStoresNoDeltas_thenEachIntervalHasTheExactCalls`).
- Test: the monitor never records its own queries
  (`CollectorIT.ownQueries_ignoredRoles_andPasswords_neverReachMonitoring`).
- Test: the table's totals, means and shares are calculated correctly (`derive.test.ts`).

**2. As a developer, I can see after a deploy that one query got slower, and why.**

- By hand: `load.js regress` drops an index. The "orders by customer" query went from 13 ms to
  24 ms on average, and some intervals reached 186 ms. The page also showed why. The query went
  from reading **13 blocks per call to 1,121**, and reading that much data to return a few rows
  usually means an index is missing. After `load.js heal`, both numbers went back to normal
  ([regress](docs/img/2-regress.png), [heal](docs/img/3-heal.png)).

**3. As an on-call engineer, I don't see a spike, a negative number or double-counted calls
when PostgreSQL's statistics are reset.**

- By hand: I ran `load.js reset` in the middle of a run. The chart showed one short interval and
  no spike ([screenshot](docs/img/4-reset.png)).
- Test: each rule for handling a reset, one named case per rule (`DeltaCalculatorTest`).
- Test: a real reset on a real PostgreSQL, after which the query runs more often than before
  (`CollectorIT.realReset_thenMoreCallsThanBefore_storesTheTrueCountFlagged`).
- Test: 2,000 random histories of calls, resets and gaps, each compared with the true count
  (`DeltaRuleSimulationTest`).

**4. As a developer, I see a new query counted from its first call.**

- Test: a query the collector has not seen before (`DeltaCalculatorTest`).
- Test: a new query whose first run is still going when the collector polls. PostgreSQL doesn't
  list a query until its first run has finished, so this case is easy to get wrong
  (`CollectorIT.newStatementWhoseFirstRunSpansAPoll_isCounted`).

**5. As an on-call engineer, I can tell when the numbers aren't current.**

- By hand: I stopped the collector for two minutes, and the page warned that the numbers were
  out of date. After I restarted it, the two minutes were stored as one longer interval. The
  chart showed a normal call rate for it, not a burst
  ([stopped](docs/img/5-collector-stopped.png), [restarted](docs/img/6-collector-restarted.png)).
- Test: a restarted collector carries on from where the last one stopped and counts each call
  once (`CollectorIT.restartedCollector_continuesFromTheStoredSnapshot_countingEachCallOnce`).
- Test: a dropped connection fails one poll, and then nothing is lost or counted twice
  (`CollectorIT.droppedConnection_failsOnePoll_thenReconnects_withNothingLostOrCountedTwice`).

## Key decisions and trade-offs

### Working out what happened in each interval

`pg_stat_statements` only gives running totals. For each query, it says how many times the query
has run and how long that took in total, since PostgreSQL started counting it. To find out what
happened in the last 15 seconds, the collector keeps the previous reading and subtracts it from
the new one. I call that previous reading the "last snapshot".

Most of the time, that subtraction is the whole job. The difficulty is that PostgreSQL sometimes
starts a query's counters again from zero. This happens when someone resets the statistics,
when the server crashes, or when PostgreSQL drops a rarely used query to make room for others.
Subtracting across a reset would give a negative or meaningless number, so the collector handles
four situations differently:

| Situation | What gets stored |
|---|---|
| It's the first poll, or the previous poll was more than 10 intervals ago | Nothing, only a fresh snapshot. A whole hour stored as one interval would look like a spike, so the chart shows a gap |
| The query wasn't in the last snapshot | Its full totals, because it must have started during this interval |
| The query's counters were reset | Its full totals, marked `counters_restarted` |
| Anything else | The new totals minus the last snapshot |

Three details matter here:

- **How the collector detects a reset.** PostgreSQL 17 records when it started counting each
  query, in a column called `stats_since`. If that time has changed, the counters were reset.
  The obvious alternative is to check whether the count went down, but that check misses a
  reset when the query has since run more often than before. Older PostgreSQL versions don't
  have `stats_since`, so on those the collector falls back to the count check.
- **Why a reset is marked instead of hidden.** Calls made between the previous poll and the
  reset are gone, so the number stored for that interval is a minimum, not the exact count. The
  `counters_restarted` mark keeps those intervals identifiable
  ([ADR 0003](docs/adr/0003-intervals-with-a-counter-restart.md)).
- **Why total time is never used to detect a reset.** Through Supabase's connection pooler, a
  time value can come back slightly lower than the one read before. An early version took that
  for a reset and counted idle queries again in full on every poll (DESIGN.md §8).

### Each poll is all or nothing

Each poll saves its results and the new snapshot in a single transaction. If anything fails,
nothing is saved, and the next poll covers a longer interval. That way no calls are lost and none
are counted twice. The collector keeps nothing in memory between polls, so after a restart it
carries on from what is in the database.

A poll also writes only what changed. Under the demo traffic, that takes about 32 SQL statements
per poll. My first version rewrote everything each time and took about 190
([ADR 0007](docs/adr/0007-collector-writes-only-what-changed.md)).

### Leaving out the tool's own queries

The collector recognises the tool's own queries by who ran them, not by their text. It logs in
with its own role and skips that role's queries. The UI's requests run under Supabase's API
roles, and those are listed in `IGNORED_ROLES`.

The collector also never stores the text of statements like `CREATE ROLE`. That text can contain
a password, and anyone with the public key can read `monitoring`.

### Tables

There are four tables ([ADR 0002](docs/adr/0002-monitoring-tables.md)):

| Table | What it holds |
|---|---|
| `poll` | When the collector polled |
| `statement` | Each query's SQL text, stored once |
| `statement_delta` | What one query did in one interval |
| `last_snapshot` | The totals that the next poll subtracts |

I don't store the mean time. The UI calculates it as total time divided by calls. That keeps the
mean correct for any time window, which averaging the stored means of each interval would not.

### The UI

- **The chart shows calls per minute, not calls per interval.** Intervals aren't all the same
  length. After a gap, one interval can cover several minutes, and its raw call count would look
  like a sudden burst.
- **The page loads the last hour once.** It calls a single database function, `monitoring.feed`.
  The first call returns the last hour, about 15 kB. Each refresh after that fetches only the
  newest poll. The browser calculates everything else, so changing the window, sorting or
  opening a query needs no request ([ADR 0006](docs/adr/0006-read-side-local-first.md)).
- **The chart is my own SVG, not a chart library.** That cut the JavaScript from 262 kB to
  87 kB.
- **The page says what state it is in.** It shows when it is loading, when there is nothing to
  show, when a request failed, and when the collector has stopped reporting.

### Small on purpose

The collector is plain Java with no framework. It is a loop that polls and then sleeps. At
different points it also had a scheduler, a shutdown hook, a lock against running two
collectors, and an in-memory cache. None of them earned its place, so I removed all four
([ADR 0004](docs/adr/0004-collector-extras-earn-their-place.md)).

## Limits

- Run only one collector per database. Two running at once would count the same calls twice.
- The chart doesn't yet mark the intervals affected by a reset.
- The browser does all the calculating. That works up to a few hundred active queries per
  interval. Beyond that, the database should do the summing.
- A query shows up only after it has finished. Queries that are running right now are in
  `pg_stat_activity`, which this tool doesn't read.
- `BEGIN`, `COMMIT` and `SET` appear in the list too, because PostgreSQL is set up to record
  them.
- If you change `IGNORED_ROLES`, clear the monitoring tables first. Otherwise old queries will
  look new.

## How I used AI

I used **Claude Code** throughout, with Claude Opus 5.5, and Fable 5.2 for parts of the design.
I used it for four things:

- **Design.** I talked through the reset handling, the tables and the UI with it. I made the
  decisions, and the ADRs record them together with the options I turned down.
- **Code and tests.** We wrote them together, and I reviewed every commit.
- **Review.** Every pull request went to a separate AI reviewer, whose setup is in `.claude/`.
  I checked its findings against the code and a real PostgreSQL before changing anything.
- **Checking facts.** This covered testing how PostgreSQL and Supabase really behave, measuring
  the collector's load on the database, and taking the screenshots.

### An example where the AI was wrong

The AI reviewer found a real bug. If a query was missing from the last snapshot, the collector
could store its entire history as if it had all happened in one 15-second interval.

The reviewer also suggested a fix: skip such a query if PostgreSQL had started counting it
before the previous poll. The AI doing the coding accepted the fix and said it had checked the
edge cases. It had not.

The fix would have thrown away real data. PostgreSQL doesn't list a query until its first run
finishes, and it then reports the counting as having started when that run began. So a new
query whose first run was still going during a poll would have been skipped, with nothing to
show for it.

Two things showed that the fix was wrong. The claim that it had been checked contradicted an
earlier fact-check, which had warned against exactly this fix. And a test on a local
PostgreSQL 17 during implementation confirmed the problem.

The fix was reverted. The real cause of the bug was that queries with unreadable text were being
dropped from the snapshot, and that was fixed instead. The case is now a test.

The [AI log](docs/AI-LOG.md) has six more cases like this one, each written down when it
happened.

## What I'd do next

- Mark the intervals affected by a reset on the chart.
- Show percentiles. PostgreSQL only gives the mean and the standard deviation, and a mean hides
  the slowest calls.
- Add a view of the queries that are running right now, from `pg_stat_activity`.
- Add a lock so that two collectors can't poll at the same time.
- For much bigger databases, three changes: fetch the query text only for new queries, do the
  summing in the database, and publish the raw readings to a log so that a separate service
  does the subtraction.
