# Mini Database Monitor

This is my solution to the "Mini Database Monitor" home assignment. A small Java collector reads
PostgreSQL's `pg_stat_statements` every 15 seconds (set `POLL_INTERVAL_SECONDS` to change it) and
stores what each statement did in that interval.

The one-page React UI shows the top queries, sortable by total time, mean time and calls. Click a
query to see its mean latency and call rate over time. There's a refresh button, and the page has
proper loading, empty and error states. It also warns you when the collector has stopped
reporting. For the bonus I picked the **time-window selector (5 / 15 / 60 min) with
auto-refresh**.

![Top queries with one query expanded, after an index was dropped](docs/img/2-regress.png)

More detail: the [brief](docs/BRIEF.md), the [design](docs/DESIGN.md), the
[decision records](docs/adr/) and the [AI log](docs/AI-LOG.md).

## Running it

I used **Supabase** (free tier, PostgreSQL 17, session pooler). The UI reads the `monitoring`
schema through Supabase's Data API with the public key, so there's no backend of my own.

You'll need Java 21, Node 20.19+ (18+ is enough for `load.js`) and Docker for the integration
tests.

1. **Database.** In the Supabase SQL editor, as `postgres`, run
   [`db/collector-role.sql`](db/collector-role.sql) (set a password in place of `CHANGE-ME`
   first), then [`db/monitoring.sql`](db/monitoring.sql). Then run
   `db/supabase-expose-monitoring.sql` from the
   [brief's repository](https://github.com/maayanosh/mini-database-monitor-assignment) and add
   `monitoring` to "Exposed schemas" in the Data API settings. Reopen the settings afterwards to
   check that the change was saved.
2. **Config.** `cp .env.example .env` and fill it in. `DATABASE_URL` is the collector role's
   session-pooler URL (user `mdm_collector.<project-ref>`). Only the `VITE_` values reach the
   browser.
3. **Workload.** From `load/` in the brief's repository, using the admin connection string:
   ```bash
   npm install
   set -a && . /path/to/this/repo/.env && set +a
   DATABASE_URL="$ADMIN_DATABASE_URL" node load.js seed
   DATABASE_URL="$ADMIN_DATABASE_URL" node load.js run
   ```
4. **Collector.**
   ```bash
   cd collector && set -a && . ../.env && set +a && ./mvnw -q compile exec:java
   ```
5. **UI.**
   ```bash
   cd ui && npm install && npm run dev
   ```

**Tests.** `cd collector && ./mvnw verify` runs the unit tests, plus integration tests against a
real PostgreSQL 17 with `pg_stat_statements` in Docker (Testcontainers). `cd ui && npm test`
tests the page's pure functions.

## Use cases and how I verified them

I ran the manual scenarios on 2026-12-04 against Supabase, with `load.js run` in the background.
The screenshots are in [docs/img/](docs/img/).

1. **As an on-call engineer, I can see which queries used the most database time in the last 15
   minutes, and how often they ran.**
   - *Manually:* the order-total query (a missing foreign-key index), the weekly report (a
     sequential scan) and an `UPDATE products` waiting on locks lead by total time. The customer
     lookup leads by calls ([screenshot](docs/img/1-baseline.png)).
   - *Automated:* `CollectorIT.firstPollStoresNoDeltas_thenEachIntervalHasTheExactCalls` checks
     the exact calls per interval, and `derive.test.ts` the window, mean and share.
     `CollectorIT.ownQueries_ignoredRoles_andPasswords_neverReachMonitoring` checks that the
     monitor doesn't record itself.

2. **As a developer, I can see after a deploy that one query got slower, and why.**
   - *Manually:* `load.js regress` drops an index. "Orders by customer" went from 13 to 24 ms
     mean (up to 186 ms in single intervals), and from **13 to 1,121 blocks per call**. Lots of
     blocks for few rows is the classic sign of a missing index. After `heal` it went back to
     normal ([regress](docs/img/2-regress.png), [heal](docs/img/3-heal.png)).

3. **As an on-call engineer, a statistics reset doesn't show up as a spike, a negative value or
   calls counted twice.**
   - *Automated:* `DeltaCalculatorTest` has one named case per rule.
     `CollectorIT.realReset_thenMoreCallsThanBefore_storesTheTrueCountFlagged` does a real reset.
     `DeltaRuleSimulationTest` checks 2,000 random histories of calls, resets, evictions and
     gaps against the true count.
   - *Manually:* I ran `load.js reset` mid-run. The page showed one short interval and no spike
     ([screenshot](docs/img/4-reset.png)).

4. **As a developer, a query that appears for the first time is counted from its first call.**
   - *Automated:* `DeltaCalculatorTest` (first seen), and
     `CollectorIT.newStatementWhoseFirstRunSpansAPoll_isCounted`. That one is tricky because
     `pg_stat_statements` hides a statement until its first run finishes.

5. **As an on-call engineer, I can tell when the numbers aren't current.**
   - *Manually:* I stopped the collector for two minutes and the page warned that the numbers
     were not current. After a restart, the two minutes were stored as one longer interval
     ([stopped](docs/img/5-collector-stopped.png), [restarted](docs/img/6-collector-restarted.png)).
   - *Automated:* `CollectorIT.restartedCollector_continuesFromTheStoredSnapshot_countingEachCallOnce`
     and `CollectorIT.droppedConnection_failsOnePoll_thenReconnects_withNothingLostOrCountedTwice`.

## Key decisions and trade-offs

**From running totals to intervals.** `pg_stat_statements` keeps running totals per statement.
Each poll subtracts the previous reading (the "last snapshot") from the current one, with a few
special cases ([DESIGN.md §1](docs/DESIGN.md)):

| Situation | What gets stored |
|---|---|
| First poll, or the previous poll is more than 10 intervals old | Nothing, just a new snapshot. An hour squeezed into one interval would look like a spike |
| A statement not in the last snapshot | Its whole reading: it was created in this interval |
| `stats_since` changed, or a counter went down | Its whole reading, flagged `counters_restarted` |
| Anything else | Current minus last snapshot |

`stats_since` (PostgreSQL 17) catches every reset, even one where the counter has already grown
past its old value. On older versions, falling counters are the fallback.

Calls made just before a reset are lost at the source, so a flagged interval is a lower bound. I
kept the flag so those points stay identifiable
([ADR 0003](docs/adr/0003-intervals-with-a-counter-restart.md)). I never use total time to detect a reset: through Supabase's pooler a float can come back a last
digit lower, which was a real bug I hit (DESIGN.md §8).

**One poll, one transaction.** The deltas and the new snapshot are written together, so a failed
poll stores nothing and the next one simply covers a longer interval. The collector keeps no
state in memory, so a restart continues from the database. Each poll writes only what changed:
about 32 statements per poll instead of 190 in my first version
([ADR 0007](docs/adr/0007-collector-writes-only-what-changed.md)).

**Ignoring its own queries.** The tool recognises its own queries by who runs them, not by their
text. The collector runs as its own role and skips it, and the UI's Data API roles are listed in
`IGNORED_ROLES`. Role DDL is never copied,
since it can contain a password and `monitoring` is readable with the public key.

**Tables** ([ADR 0002](docs/adr/0002-monitoring-tables.md)): `poll` (when the collector looked),
`statement` (the SQL text, once), `statement_delta` (one row per statement per interval) and
`last_snapshot` (the totals the next poll subtracts). The mean is always computed as total /
calls, never stored, so a window's mean is never an average of averages.

**Calls per minute on the chart.** Intervals aren't all the same length (after a gap one can be
minutes long), so the chart shows calls per minute rather than raw calls per interval. Otherwise
a long interval would look like a burst.

**The UI loads the hour once.** One function, `monitoring.feed(after)`, returns the last hour on
the first call and only the new poll after that
([ADR 0006](docs/adr/0006-read-side-local-first.md)). The page computes the table and charts
locally, so switching the window, sorting or clicking a row makes no request. The chart is plain
SVG, which kept the bundle at 87 kB instead of 262 kB.

**Small on purpose.** Plain Java, no framework, a poll-and-sleep loop on one thread. I tried a
scheduler, a shutdown hook, an advisory lock and an in-memory cache, and took each out again
because it didn't earn its place ([ADR 0004](docs/adr/0004-collector-extras-earn-their-place.md)).

## Limits

- Run only one collector per database; two polling at once would count an interval twice.
- Flagged intervals are lower bounds, and the chart doesn't mark them yet.
- The UI is fine up to a few hundred active statements per interval; beyond that the server
  should aggregate.
- Only finished statements show up. Queries running right now are in `pg_stat_activity`, which
  this tool doesn't read.
- `BEGIN`, `COMMIT` and `SET` show up too, because `track_utility` is on.
- If you change `IGNORED_ROLES`, clear the monitoring tables, or old entries will look new.

## How I used AI

I used **Claude Code** throughout (Claude Opus 5.5, and Fable 5.2 for parts of the design):

- **Design:** talking through the delta rule, the tables and the UI. The decisions were mine; the
  ADRs record them and the alternatives I rejected.
- **Code and tests:** written together with the AI, and I reviewed every commit.
- **Review:** each pull request went to a separate reviewer agent (set up in `.claude/`), and I
  checked its findings against the code and a real PostgreSQL before changing anything.
- **Verification:** checking how PostgreSQL and Supabase really behave, measuring the collector's
  cost, and taking the screenshots.

**An example where it was wrong.** A reviewer agent found a real bug: a statement missing from
the last snapshot would have its whole lifetime stored as one 15-second delta. It proposed a
guard: skip any statement whose `stats_since` is older than the previous poll. The main agent
accepted it, saying it had checked the edge cases. It hadn't.

The guard would also have dropped the first run of any new statement whose first execution spans a poll, because
`pg_stat_statements` hides a statement until its first run finishes and then dates `stats_since`
to its start. The "checked" claim also contradicted an earlier fact-check that had warned against
exactly this guard. During implementation the assumption was tested on a local PostgreSQL 17.
The statement was invisible during its first run, and afterwards `stats_since` showed its start
time. The guard was reverted, and the real cause was fixed instead: rows with unreadable query
text were being dropped. The case is now a test.

[docs/AI-LOG.md](docs/AI-LOG.md) has seven cases like this, written down as they happened.

## What I'd do next

- Mark flagged intervals on the chart.
- Percentiles: `pg_stat_statements` only has mean and standard deviation, and a mean hides the
  slow tail.
- A sessions view from `pg_stat_activity` for queries running right now.
- An advisory lock per poll, for setups that might briefly run two collectors.
- At larger scale: read `pg_stat_statements` without query text, aggregate on the server, and
  publish readings to a log for a keyed consumer.
