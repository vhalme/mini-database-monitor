# Mini Database Monitor

This is my solution to the "Mini Database Monitor" home assignment. It answers one question:
**which queries are making the database slow, and since when?**

- **A Java collector** polls PostgreSQL's `pg_stat_statements` every 15 seconds and stores what
  each query did since the previous poll. Set `POLL_INTERVAL_SECONDS` to change the interval.
- **A one-page React UI** lists the top queries, sortable by total time, mean time or calls.
  Click a query to see its latency and call rate over time.

For the bonus I picked the **time-window selector (5, 15 or 60 minutes) with auto-refresh**.

![Top queries with one query expanded, after an index was dropped](docs/img/2-regress.png)

For more detail, see the [design](docs/DESIGN.md), the [decision notes](docs/adr/) and the
[AI log](docs/AI-LOG.md).

## Running it

I used **Supabase** (free tier, PostgreSQL 17). The UI reads the `monitoring` schema through
Supabase's built-in API with the public key, so I didn't write a backend.

You'll need Java 21, Node 20.19 or newer, and Docker for the integration tests.

1. **Set up the database.** In the Supabase SQL editor, logged in as `postgres`:
   - Run [`db/collector-role.sql`](db/collector-role.sql), after replacing `CHANGE-ME` with a
     password. It creates a separate login for the collector.
   - Run [`db/monitoring.sql`](db/monitoring.sql). It creates the tables.
   - Run `db/supabase-expose-monitoring.sql` from the
     [brief's repository](https://github.com/maayanosh/mini-database-monitor-assignment), then
     add `monitoring` to "Exposed schemas" in the Data API settings.
2. **Configure.** Run `cp .env.example .env` and fill in the values. `DATABASE_URL` is the
   session-pooler connection string for the collector's login.
3. **Start the demo traffic.** In `load/` in the brief's repository, with the admin connection
   string:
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

**Tests:** `cd collector && ./mvnw verify` (the integration tests start a real PostgreSQL 17 in
Docker) and `cd ui && npm test`.

## Use cases, and how I checked each one

I did the manual checks on 2026-12-04 against Supabase, while `load.js run` generated traffic.

**1. As an on-call engineer, I can see which queries used the most database time in the last 15
minutes, and how often they ran.**

- By hand: the demo shop's three slow queries came out on top by total time, and the customer
  lookup by number of calls ([screenshot](docs/img/1-baseline.png)).
- Test: each interval gets exactly the calls that were made in it
  (`CollectorIT.firstPollStoresNoDeltas_thenEachIntervalHasTheExactCalls`).
- Test: the monitor never records its own queries
  (`CollectorIT.ownQueries_ignoredRoles_andPasswords_neverReachMonitoring`).

**2. As a developer, I can see after a deploy that one query got slower, and why.**

- By hand: `load.js regress` drops an index. One query went from 13 ms to 24 ms on average, and
  from reading **13 blocks per call to 1,121**. Reading that much data for a few rows usually
  means an index is missing. After `load.js heal`, both went back to normal
  ([regress](docs/img/2-regress.png), [heal](docs/img/3-heal.png)).

**3. As an on-call engineer, I don't see a spike, a negative number or double-counted calls
when PostgreSQL's statistics are reset.**

- By hand: I ran `load.js reset` during a run. The chart showed one short interval and no spike
  ([screenshot](docs/img/4-reset.png)).
- Test: one named case per rule (`DeltaCalculatorTest`).
- Test: a real reset on a real PostgreSQL
  (`CollectorIT.realReset_thenMoreCallsThanBefore_storesTheTrueCountFlagged`).
- Test: 2,000 random histories of calls, resets and gaps, each compared with the true count
  (`DeltaRuleSimulationTest`).

**4. As a developer, I see a new query counted from its first call.**

- Test: a query the collector has not seen before (`DeltaCalculatorTest`).
- Test: a new query whose first run is still going when the collector polls
  (`CollectorIT.newStatementWhoseFirstRunSpansAPoll_isCounted`).

**5. As an on-call engineer, I can tell when the numbers aren't current.**

- By hand: I stopped the collector for two minutes, and the page warned that the numbers were
  out of date. After a restart, the chart showed a normal call rate for the gap, not a burst
  ([stopped](docs/img/5-collector-stopped.png), [restarted](docs/img/6-collector-restarted.png)).
- Test: a restarted collector counts each call once
  (`CollectorIT.restartedCollector_continuesFromTheStoredSnapshot_countingEachCallOnce`).

## Key decisions and trade-offs

### Working out what happened in each interval

`pg_stat_statements` only gives running totals: how often each query has run, and for how long,
since PostgreSQL started counting it. So the collector keeps the previous reading, which I call
the "last snapshot", and subtracts it from the new one.

The difficulty is that PostgreSQL sometimes starts a query's counters again from zero, for
example after a manual reset or a crash. So for each query, the collector picks one of four
cases:

- **The normal case.** It stores the new totals minus the last snapshot.
- **The query is new.** It wasn't in the last snapshot, so the collector stores its full totals.
- **The query's counters were reset.** The collector stores the full totals and marks the
  interval as `counters_restarted`.
- **There is no recent poll to compare with.** This is the first poll, or the previous one was
  more than 10 intervals ago. The collector stores nothing and only saves a fresh snapshot, so
  the chart shows a gap instead of a spike.

To detect a reset, the collector uses `stats_since`, the time PostgreSQL 17 started counting a
query. Checking whether the count went down is not enough: it misses a reset when the query has
since run more often than before. On older versions, that check is the fallback.

Calls made just before a reset are gone, so the number for that interval is a minimum. That is
why the interval is marked rather than hidden
([ADR 0003](docs/adr/0003-intervals-with-a-counter-restart.md)).

### Each poll is all or nothing

Each poll saves its results and the new snapshot in one transaction. If anything fails, nothing
is saved, and the next poll covers a longer interval. No calls are lost and none are counted
twice. The collector keeps nothing in memory between polls, so a restart carries on from the
database.

### Leaving out the tool's own queries

The collector recognises the tool's own queries by who ran them, not by their text. It logs in
with its own role and skips that role's queries, along with the roles the UI reads through
(`IGNORED_ROLES`).

### Tables

| Table | What it holds |
|---|---|
| `poll` | When the collector polled |
| `statement` | Each query's SQL text, stored once |
| `statement_delta` | What one query did in one interval |
| `last_snapshot` | The totals that the next poll subtracts |

I don't store the mean time. The UI calculates it as total time divided by calls, which keeps it
correct for any time window ([ADR 0002](docs/adr/0002-monitoring-tables.md)).

### The UI

- **The chart shows calls per minute, not calls per interval.** After a gap, one interval can
  cover several minutes, and its raw call count would look like a burst.
- **The page loads the last hour once,** then fetches only the newest poll on each refresh. The
  browser calculates the rest, so changing the window, sorting or opening a query needs no
  request ([ADR 0006](docs/adr/0006-read-side-local-first.md)).

## Limits

- Run only one collector per database. Two at once would count the same calls twice.
- The chart doesn't yet mark the intervals affected by a reset.
- A query shows up only after it has finished.
- The browser does the calculating, which works up to a few hundred active queries per interval.

## How I used AI

I used **Claude Code** throughout, with Claude Opus 5.5, and Fable 5.2 for parts of the design:

- **Design.** I talked through the reset handling, the tables and the UI with it. I made the
  decisions, and the decision notes record them.
- **Code and tests.** We wrote them together, and I reviewed every commit.
- **Review.** Every pull request went to a separate AI reviewer. I checked its findings against
  the code and a real PostgreSQL before changing anything.

**An example where the AI was misleading.** The AI's first collector came with defensive extras
that nothing needed: a scheduler, a shutdown hook, a connection check on every poll, tuning
flags, and a lock against running two collectors. It justified the lock with a scenario it
called likely, a second collector started from the IDE while one was already running. I noticed
when I asked what each extra added, how likely that scenario really was, and whether any of it
helped an engineer at 3 AM. The answers were weak: one collector runs on one laptop, and the
on-call engineer gains nothing from the lock.

I removed the extras and kept a plain poll-and-sleep loop. Since then, anything beyond the brief
needs a one-sentence reason to exist
([ADR 0004](docs/adr/0004-collector-extras-earn-their-place.md)).

The [AI log](docs/AI-LOG.md) has six more cases, including one where the AI said it had checked
a fix and had not.

## What I'd do next

- Mark the intervals affected by a reset on the chart.
- Show percentiles, because a mean hides the slowest calls.
- Add a view of the queries that are running right now, from `pg_stat_activity`.
- Add a lock so that two collectors can't poll at the same time.
