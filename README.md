<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.png" />
    <img src="docs/logo-light.png" alt="skaisearch" width="330" />
  </picture>
</p>

<p align="center">
  Three subsystems on one machine: collection, an application to operate it, and a gated AI model that has to earn its way into serving.
</p>

<p align="center">
  <a href="https://skaisearch.com"><img src="https://img.shields.io/badge/model%20page-live-2e9e63?style=flat-square" /></a>
  <a href="https://skaisearch.com/app"><img src="https://img.shields.io/badge/app-view--only%20guest-1976d2?style=flat-square" /></a>
  <img src="https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-17-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/TimescaleDB-FDB515?style=flat-square&logo=timescale&logoColor=black" />
  <img src="https://img.shields.io/badge/AI-6f42c1?style=flat-square" />
  <img src="https://img.shields.io/badge/Machine%20Learning-8957e5?style=flat-square" />
  <img src="https://img.shields.io/badge/XGBoost-EB4C42?style=flat-square" />
  <img src="https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
</p>

## 📊 Overview

| Subsystem | Owns | Public surface |
|---|---|---|
| **1 · Collection** | Three sources, up to four times a day, every outcome recorded | None, internal |
| **2 · Application** | API, dashboard, route pages, alerts, ops console | [skaisearch.com/app](https://skaisearch.com/app), opens as a view-only guest |
| **3 · Model (ML)** | Nightly retrain, promotion gate, inference | [skaisearch.com](https://skaisearch.com), no login |

<!-- stats:start:strip · generated from the live database, do not hand-edit -->
**46.1M+** price observations · **5.20M+** flights · **5,410k+** logged query attempts ·
**3,500+** collection runs · **72** active routes · **60** airports · **13.3 GB** on disk ·
collecting since 2026-02-02.
<!-- stats:end:strip -->

<!-- stats:start:codebase · generated from the schema and the working tree, do not hand-edit -->
32 tables · 51 migrations · 134 named queries.
<!-- stats:end:codebase -->

## 🏗 Architecture

### Deployment view

```mermaid
flowchart TB
  V["visitor"]
  V -->|"apex domain"| VER["Vercel<br/>React · Vite bundle"]
  V -->|"api subdomain"| CFL["Cloudflare<br/>proxy · edge rate limit"]
  VER -.->|"bundle calls the api host"| CFL
  CFL -->|"tunnel · no inbound ports"| API
  subgraph MM["Mac Mini M4 · OrbStack · linux/arm64 · launchd"]
    direction TB
    API["api container<br/>FastAPI · uvicorn · 2 workers"]
    PGX[("postgres container<br/>PG 17 + TimescaleDB + pgBackRest<br/>init as PID 1 · named volume")]
    FPX["ML sidecar<br/>no published port"]
    SCX["3 scraper containers<br/>one-shot, profile-gated"]
    R1[("backup copy<br/>Mac disk, outside the VM")]
    API --> PGX
    API <--> FPX
    SCX --> PGX
    PGX -->|"WAL · backups"| R1
  end
  PGX -->|"WAL · backups<br/>encrypted first"| B2[("Backblaze B2<br/>Object Lock · 14 days")]
```

| Non-functional requirement | Implementation |
|---|---|
| Apex domain | Vercel serves the built React bundle. The api container serves the same build, so the two cannot diverge |
| `api.` subdomain | The only hostname that reaches the machine: Cloudflare proxy, then an outbound tunnel. No inbound port is open on the machine or the router |
| Adminer | Unrouted, loopback only, and absent from the default compose up |
| Container runtime | OrbStack rather than Docker Desktop, set to start at login and never pause its VM while the host sleeps |
| CPU architecture | Every service pins `linux/arm64`; base images are version-locked, not floating tags |
| State | Postgres in a named volume, not a bind mount, which avoids the file-locking failure mode |
| Backups | Continuous WAL archiving to the Mac's disk and to Backblaze B2: at most about five minutes of data can be lost |
| Profiles | Scrapers and Adminer are profile-gated, so `compose up` starts only the long-running services |
| Scheduling | `launchd` on the host, not cron inside a container |
| Host tuning | Persistent sysctl ephemeral-port and TIME_WAIT tuning via a LaunchDaemon, after a TCP port-exhaustion outage |

### Component view

```mermaid
flowchart LR
  subgraph COL["1 · collection"]
    direction TB
    SC["3 scrapers · one per source<br/>one-shot, scheduled"]
    AT["attempt log<br/>every query outcome"]
    SC --> AT
  end
  subgraph APP["2 · application"]
    direction TB
    PG[("PostgreSQL 17<br/>+ TimescaleDB")]
    API2["FastAPI · 2 workers<br/>hardened"]
    PG --> API2
  end
  subgraph MOD["3 · ML model"]
    direction TB
    NJ["nightly retrain<br/>+ promotion gate"]
    FP["XGBoost sidecar<br/>internal only"]
    NJ -.artifacts.-> FP
  end
  SC --> PG
  AT --> PG
  PG --> NJ
  API2 <--> FP
```

| Service | Role | Isolation |
|---|---|---|
| `postgres` | TimescaleDB image with pgBackRest, named volume | Loopback-bound, healthchecked, per-role `statement_timeout`, `init: true` so a failed WAL push cannot restart it |
| `api` | REST, and serves the built frontend | `cap_drop: ALL`, read-only rootfs + tmpfs, non-root uid, CPU/mem/PID caps |
| ML sidecar | Inference only | Internal network only, no published port, hardened identically |
| 3 scrapers | One per source, one-shot | `init: true` for reaping, own process group per fetch, `cap_drop: ALL` |
| `adminer` | DB browser | Compose profile, absent from default `up` |

Three least-privilege roles. API and scrapers hold CRUD without DDL, so a leaked credential cannot alter
schema or read server files.

---

# 📥 1 · Collection

```mermaid
sequenceDiagram
  autonumber
  participant S as scraper
  participant PG as Postgres
  S->>PG: pg_advisory_lock(source key)
  PG-->>S: acquired, else exit
  Note over S: cross-container mutual exclusion.<br/>auto-released if the connection drops
  loop per query, date_range cohort first
    S->>S: fetch in its own process group
    S->>PG: INSERT scrape_attempt<br/>success · empty · error<br/>blocked · rate_limited · timeout
    S->>PG: SAVEPOINT, upsert fares, RELEASE
  end
  S->>PG: invalidate superseded rows for this source only
  S->>PG: close run
```

| Mechanism | Failure it addresses |
|---|---|
| Postgres advisory lock | Per-container `/tmp` made file locks non-exclusive across containers |
| `SAVEPOINT` per row | One bad row aborts the whole transaction, rejecting every later statement |
| Subprocess per fetch, killed by process group | `asyncio.run` on a non-main thread never returns, leaking a thread and a browser per hang |
| `init: true` as PID 1 | Python does not reap reparented children. Zombies exhausted the PID ceiling and new processes could not fork |
| Cohort ordering | A truncated run drops the cheap refillable tail, never the harder cohort |
| Server-side `now()` for timestamps | A VM clock jump wrote rows into the future, corrupting ordering and invalidation |
| Two sampling modes in parallel | A rolling lead-time ladder answers seasonality; only a fixed departure window accumulates a booking trajectory |
| Each leg's local times in a flight's identity | Flights alike in everything but their times shared one record, so a repricing looked the same as another flight becoming the cheapest |

**Every query writes an outcome, not only the ones that found fares.** That is what separates no-availability
from being blocked, and the distinction has teeth: one source once read as 40% empty, and 100% of those rows
had a successful result from a different source for the same route and date. Relabelled, and that class is
excluded from availability features. In December Google began answering some searches with a page that
checks for a browser running JavaScript, and the parser read it as no flights: about 370 false empties a run.
The page is now recognised and the search is asked again, through the proxy and after a short wait. One that
never gets past it is recorded as blocked.

The same log retires dead queries. A route that has had nothing but empty answers from a source for two
weeks since its last success stops being asked of that source, and gets one re-check a week. Only an empty
answer counts, never a block or an error, and the rule stands down for the run if it would cover more than
a quarter of a source's routes or the source has gone 48 hours without a success anywhere, so a broken
parser can't pass for a route the source doesn't cover. The first route it caught had been empty for over
three months, at 95 queries a run.

---

# 🖥 2 · Application

```mermaid
sequenceDiagram
  autonumber
  participant B as browser
  participant API as FastAPI
  participant PG as Postgres
  participant FP as sidecar
  B->>API: GET /stats/price-summary
  API->>PG: single UNION ALL, window aggregates
  PG-->>API: one row per route+source
  API->>FP: POST /predict-batch, every row in one call
  FP-->>API: predictions
  API-->>B: fares + percentile label + model delta
  Note over API,FP: bounded timeout. on failure that column is null<br/>and the page still renders
```

| Endpoint | Before | After | Change |
|---|---|---|---|
| `/flights/latest` | 2,500 ms | **128 ms** | Bounded window first, then `DISTINCT ON`, replacing a tuple-IN over a `MAX()` subquery |
| `/flights/departure-dates` | 1,820 ms | **1.7 ms** | Aggregated a route's entire history on every page load. Rolled up to one row per departure date per scrape day, refreshed when the writers finish |
| `/stats/airlines-on-routes` | 187 ms | **9.5 ms** | `EXISTS` planned as a 301k-loop nested join, rewritten to JOIN + DISTINCT for a hash join |
| Any request | ~4 ms | **~0.3 ms** | `psycopg_pool` instead of a per-request handshake |

The departure-dates one is the shape worth naming, because the query was not badly written. It scanned 2.4
million observations to return 304 rows, and it got slower every night, so rewriting it was never going to
fix the trend. The whole history rolls up to 61,179 rows. Both cheaper-looking fixes were dead ends, and
measuring said so before I committed to either: a validity filter cut the chart from 304 departure dates to
36, because this table keeps its history in the rows a later scrape supersedes, and a covering index for an
index-only scan bought nothing, because the cost was the row count rather than the access path. Scrapers are
the only writers, so the rollup refreshes when a run finishes and is never stale by more than the gap
between runs.

The homepage chart turned out to make the same mistake. Its caption promised the lowest price ever found
for each departure date, and it filtered on validity, so each date showed only its price from the latest
scrape: Shanghai on 20 December read A$11,284 when A$2,452 had been found a week earlier. In December it
moved to the same rollup, which answers in 0.05 s where the old query took 1.2 s.

Timing every endpoint to find the others turned up the opposite result too. The slowest one left, 4.1 s over
a 30 day window, had no caller anywhere, so it was deleted rather than optimised. Its window looked bounded
and its cost was not.

Indexes get the same treatment. One was a strict prefix of another and cost every price write. Before it
was dropped, every recorded query was re-planned against a physical copy of production: 918 of 921 plans
were unchanged, and the other three were as fast or faster.

Pool-level `statement_timeout` an order of magnitude above the heaviest legitimate query, so no request can
pin a pool slot against the scrapers.

### Storage

Collection is planned to run into 2028, and at about 0.65 GB a week the plain price table would not have
fitted the disk. In November it became a compressed TimescaleDB hypertable in weekly chunks. Chunks older
than 60 days compress from 2.4 GB to 304 MB, which took the table from 8.7 GB to 3.9 GB, and the
departure-date rollup refreshed in 23 s instead of up to a minute. The new table was built beside the
live one and swapped in with one short transaction, a three-and-a-half-minute job with the scrapers paused.

Compression changes what an update costs. One that can reach a compressed chunk unpacks all of it and
aborts at TimescaleDB's 100,000-row limit: on a trial copy, a routine invalidation tried to unpack 1.9
million rows, and bounded to recent rows the same update took 2 ms. So every UPDATE and DELETE on that
table now pins its time column, and the lint rejects one that doesn't.

Reads needed a limit too. After each run the scrapers re-check their cheapest fares, and the query that
finds them searched the whole history. On the compressed table it read every old chunk again for each date,
so the slowest calls took about four and a half minutes and a few hit the five-minute timeout. I limited it
to the last 45 days, since anything before that has already been replaced by a newer scrape. My first try
also timed out in testing, because the cutoff had no timezone. Without one, TimescaleDB can only skip old
chunks after the query has started, so the planner assumes it will read all of them and picks a slow join.
With a UTC cutoff a full check takes under 20 seconds per scraper.

### Auth, and a delivered response the browser threw away

```mermaid
sequenceDiagram
  autonumber
  participant B as browser
  participant API as FastAPI
  participant PG as Postgres
  B->>API: POST /auth/request-link
  API->>PG: store SHA-256(token), short expiry
  API-->>B: emailed link carries the raw token only
  B->>API: POST /auth/verify
  API->>PG: UPDATE … RETURNING, single-use, TOCTOU-safe
  API-->>B: httpOnly JWT cookie
```

```mermaid
sequenceDiagram
  autonumber
  participant B as browser
  participant API as origin
  B->>API: POST /auth/demo
  API-->>B: 200, session issued
  Note over B: engine rejects the delivered response.<br/>one opaque error, and a POST is never retried
  rect rgba(80,170,120,0.18)
  B->>API: GET /auth/me
  API-->>B: session present
  Note over B: adopt it, surface nothing
  end
```

| Control | Implementation |
|---|---|
| Token at rest | SHA-256, so a database read cannot be replayed into a session |
| 401 responses | One neutral message on every path, so the reason cannot be probed |
| Client retries | Transient statuses and fetch rejections only, bounded attempts, safe methods by default; a deliberate 4xx is final |
| Guest writes | Rejected for every unsafe method at one chokepoint in the auth dependency, not per endpoint |
| Guest reads | Explicit no-PII allow-list; user, alert and log endpoints stay admin-only |
| Admin SQL console | SELECT allow-list, side-effecting read functions denied, per-query timeout |

### Frontend

| Non-functional requirement | Implementation |
|---|---|
| Bundles | Code-split, chart library lazy so it arrives only with a chart |
| Build | Under a second, from roughly four |
| i18n | Full English and Italian, disclaimers included |
| Accessibility | Landmarks, focus rings, described sliders, canvas with a text alternative, AA contrast |
| Alerts | Drop, threshold and rising. Per recipient, per route, converted to the recipient's currency, deduplicated per route and departure date. A separate watcher fires once all three sources report for a window |

---

# 🤖 3 · AI model (machine learning)

```mermaid
flowchart LR
  RAW[("raw observations")] --> DD["dedupe to one cheapest fare<br/>per route · source · departure · scrape day"]
  DD --> FIT["fit, nightly on the host"]
  FIT --> EV["score on a strictly-later<br/>time split"]
  EV --> G{"beats the live<br/>champion?"}
  G -->|"yes"| PR["write version · flip is_live<br/>reload sidecar · rebuild public grid"]
  G -->|"no"| KP["log the metric<br/>champion untouched"]
  PR --> SV[("what gets served")]
  KP -.-> SV
```

Deduplication before the split is load-bearing: roughly four re-quotes a day of the same itinerary would
otherwise straddle the train/test boundary.

| Signal | State | Metric |
|---|---|---|
| Percentile price label | Live | Stable per-route spread, tightens with history |
| Event-driven seasonality | Live | Origin-holiday lift beats naive out-of-sample on every route the gate promotes |
| Per-month seasonality index | Rejected by the gate | A monthly mean flattens the in-holiday spike |
| Per-route climate lift | Rejected, retried nightly | Falls back to holiday-only until the data carries it |
| Booking-curve forecaster | Built, gated off | In-sample win was per-route leakage. Naive wins the time split at every horizon |
| Holiday calendars as price-model inputs | Live since late November 2026 | Beat the old model on three weeks of fresh fares. A calendar shifted two weeks still ties it on known routes |

<!-- stats:start:model · generated from the promoted model, do not hand-edit -->
The promoted model's typical error runs **59% below** a route×lead median baseline (RMSE **230** vs **562**), off by **10.5%** on average, fitted on
424,714 rows across 400 trees. Each figure is the median of 4 separate 14-day runs, so one lucky window can't carry it. On those same windows it scores R² 0.92 against a 0.54 baseline, quoted per-window because R² divides by each window's own variance and so isn't comparable between runs. Pushed to **49 days out** the reduction is **54%**, at **12.9%** error. Gain by feature:

| Feature | Gain | Feature | Gain |
|---|---|---|---|
| Distance / haul | ██████████ 41.6% | Origin | ▍ 1.6% |
| Trip type | ████▎ 18.0% | Domestic or international | ▎ 1.4% |
| Destination location | ██ 8.4% | Usual weather there | ▎ 1.4% |
| Christmas and Easter | █▏ 5.0% | Source | ▎ 1.3% |
| Holidays at home | █▏ 4.7% | Lead time (days) | ▏ 1.0% |
| Airline | ▉ 3.7% | Holidays there | ▏ 0.9% |
| Destination | ▋ 3.1% | Carriers | ▏ 0.6% |
| Stops | ▌ 2.4% | Climate season | ▏ 0.4% |
| Competition on the route | ▌ 2.2% | Day of week | ▏ 0.2% |
| Airport size | ▌ 2.2% |  |  |
<!-- stats:end:model -->

One feature module is imported by both trainer and sidecar, so no second implementation can drift. Published
hyperparameters are read from the training source, because a serialised model reports library defaults for
training-time settings. Every figure on the public model page comes from one generated metadata block, so
none of it depends on being manually updated.

That shared module sets the order for changing a feature: the sidecar ships first and has to serve the
current model byte-identically, then the nightly retrain promotes the new one. Climate season moved that way
from a month lookup, wrong on 18% of airport-days, to each destination's own season dates. Accuracy didn't
move, so it shipped for correctness, not for score.

The holiday calendars behind the seasonality signal had gaps nothing flagged. One source's Italian school
calendar stopped in mid-June 2026, so every Italian departure after that read as term time. Now every date
takes the best source that reaches it, official feeds first. Where school terms differ by state, an origin
reads its own state's calendar plus the national one, so Melbourne departures follow Victoria's terms, not
New South Wales's. Past the last published date, breaks are
projected from earlier years, and only for countries whose projection passes a held-out-year backtest. A
source that fails is never read as no holidays, a refresh that would shrink coverage is refused, and a daily
check measures how far each origin's calendar reaches against the 200-day pricing horizon.

Since late November 2026 the AI model reads those calendars directly. It prices a fare from a description
of the trip, such as the distance, the destination and its usual weather when you land, the holidays at both
ends and how many airlines fly the route. It no longer sees the date as a position in the year, so Easter
counts wherever it falls. Every row is also learned a second time with the place name blanked out, so it can
price somewhere it has never seen from the first night. On three weeks of fares scraped after both models
were trained, it beat the old one on routes we track (7.5% median error against 8.3%) and was about 10% off
on eight European destinations left out of training. Europe is where it has the most tracked neighbours. A
later test left seven Asian cities out one at a time, and they came out about 21% off, mostly too high, with
Bali 41% over. With a whole region left out it was 23 to 49% off. Two new routes were then priced before
their first fare. A week later Kuala Lumpur was 14% off and Mauritius 41%, both too low. Eight more Asian
cities followed: five came in at 11 to 13%, and Shanghai, Manila and Osaka at 16 to 23%. Scaling a route
by its first day's fares helps most where the first price was far off. Holiday knowledge itself is still
unproven. With one
Easter and one of each school break in the data, a calendar shifted by two weeks scores almost as well on the
routes it knows. It also over-prices those periods by 2 to 8.5% when they're booked six months ahead, since
most of what it learned about them came from fares close to departure. I'll retest once a second Easter is
in the data.

---

# 🚀 CI/CD and deployment

Four deploy targets, four mechanisms, because they have different constraints.

| Target | Trigger | Mechanism |
|---|---|---|
| **api** (backend, and the frontend build it serves) | Manual | Rolling `SIGHUP` for the Python code. Source and build are mounted read-only, so no image rebuild, and a rebuilt frontend needs no signal at all: it is read from disk per request |
| **frontend** (public apex) | Push to `main` | Vercel builds and deploys on its own |
| **scrapers** | Code change | Image rebuild. The next scheduled run picks it up, since these bake code in |
| **model** | Nightly promotion | Artifacts written to a shared volume, then the sidecar restarts to reload them |

```mermaid
sequenceDiagram
  autonumber
  participant OP as deploy
  participant UV as uvicorn manager
  participant W1 as worker 1
  participant W2 as worker 2
  OP->>UV: SIGHUP
  UV->>W1: terminate
  W1-->>UV: joined
  UV->>W1: start, new code
  UV->>W2: terminate
  W2-->>UV: joined
  UV->>W2: start, new code
  Note over UV: manager owns the listening socket throughout.<br/>nothing in flight is dropped, no image rebuild
```

| Property | Detail |
|---|---|
| Ships without an image rebuild | Frontend build and Python source mounted read-only |
| Previous behaviour | Container recreation dropped everything in flight: 14 deploys in 20 days, typically 11 s, once 8 m 09 s |
| Why it stayed invisible | The process that would have logged those errors was the one restarting |
| Consequence handled | Running more than one worker changed how request limits are accounted for, so they were retuned to hold the same effective envelope rather than left to drift |
| Still rebuilds | Scraper images bake code in |

### Scheduled work

| Job | Cadence | Runs |
|---|---|---|
| Keep the stack up | At login, then every 2 min | Starts any long-running service that is not running, and leaves healthy ones untouched |
| Collection | 4× daily per source, 3× for one | One-shot container per source |
| Nightly | 03:00 | Retrain and gate, recompute distributions, invalidate stale observations, refresh feature data, regenerate published figures, `pg_dump` |
| Backups | Daily 13:15, WAL continuously | Weekly full and daily differential to both copies, with the Mac copy's full early when its disk runs short, then a check of the bucket's protections. Four weeks after the last good drill, at the next Mac full, a restore drill from the offsite copy if the disk has room |
| Alert watcher | Every 10 min | Fires once all three sources report for a schedule window, with a timeout so a stalled source cannot block alerts |
| Host updates | 07:45 | Installs an OrbStack release once it has been on offer for 14 days, if no scrape is running and a recent backup is good, then checks the stack and mails the result. For macOS it only mails, since a restart needs a password typed at the Mac |
| Ops watchdog | Every 5 min | Mails when the API is down or slow, a query runs long, a container stops, disk runs low, a source stops saving data or a scheduled run never starts. Also when WAL archiving fails, a backup goes stale or the offsite bucket loses a protection or nears its cap |

### Resilience and disaster recovery

Since November the database is backed up continuously. pgBackRest archives the write-ahead log as it is
written and closes a segment at least every five minutes, which is the most data a failure can lose. With the
nightly dump alone it was up to a day. Every segment goes to two copies: a folder on the Mac outside the VM
image and a Backblaze B2 bucket. Everything bound for B2 is encrypted before upload, and the bucket has Object
Lock in compliance mode for seven days, so no one can delete a version inside that window, me and anyone
holding a stolen key included. A weekly full and a daily differential go to both. The Mac keeps only the
newest differential, since its full and the log reach every moment in between. When the Mac's disk runs short
its full runs that day instead of on Monday, and the old full goes with its week of log, which frees the space.
Four weeks after the last good drill, at the next Mac full, a drill restores the offsite copy on its own into a
throwaway container and checks the result: the first from B2 took 7 min 36 s, and its price table matched
production's row count. A restore needs room for the whole database, so the drill first checks that the disk
would stay above its alarm level, and otherwise waits and logs why. A script rebuilds the B2 repository as it
stood at a past moment, in case the bucket itself is damaged.

The nightly `pg_dump` stays as a second, logical method, and its restore is tested: run end to end into a
throwaway container, it brings back the 1.3 GB dump in 6 min 53 s with no errors. The first such run found the
script three bugs deep. Setup steps silently did nothing, the dump was piped to a parallel restore that
refuses piped input and failed after the drop, and a parallel restore done right still breaks TimescaleDB's
catalog. It now reads the dump's table of contents before dropping anything, snapshots first, recreates the
roles the dump deliberately omits, and restores serially. A test in November found one more gap: a rollup view
came back with 55,769 of its 140,804 rows, because the restore computes it while TimescaleDB still hides the
compressed chunks. The script now refreshes every materialized view once the data is in.

**Postgres needed an init process too.** pgBackRest pushes WAL from a detached process. When one exits, the
kernel hands it to PID 1. With the postmaster in that role, Postgres reaps it, sees an unknown child exit with
an error, takes it for a crashed backend and restarts the whole database. On a scratch copy with failing
pushes that meant 2 restarts in about 20 seconds; with an init process as PID 1, none in 9 failures. So a slow
or refused upload to B2 would have taken the live database down.

**The offsite copy filled its free tier in four days.** I had estimated two weeks to B2's free 10 GB. Measured
three days in, the bucket was growing about 2 GB a day, and the next backup took it to 10.3 GB. From then on
B2 refused every upload. Postgres counts a WAL segment as archived only once both copies hold it, so segments
piled up on the database's disk. After 20 hours the backlog hit its 4 GiB limit and pgBackRest dropped it. The
Mac copy already held all but the last one, and that single gap cut point-in-time recovery short until the
next backup. The nightly dump was unaffected. I now pay for storage past 10 GB, about 20 cents a month at the
projected peak, under a daily cap with a warning well before it.

Healthchecks assert what a container serves, not only what it depends on: the api's probes a live `SELECT 1`
and a non-5xx `/`, because a read-only bind mount resolves at container start and a stale one fails the
frontend while the database probe stays green. A 404 there is tolerated, since a container with no frontend
built yet is not a broken one.

**One source saved nothing for 12 days, and nothing mailed.** In October it stopped issuing a visitor's
session identity as a cookie and began serving it inside the page, so every warm-up failed from that hour on.
The runs still started and finished on schedule. The health page listed the errors, but it only answers when
asked. The scraper now reads the identity from the page, with the cookie as a fallback, and the gap has its
own check: per source, the age of the newest query that returned fares and the streak of runs that saved
none, mailed once either crosses its threshold. It fired on the live condition the day it shipped and cleared
during the first scheduled run on the fixed image.

---

# 🔒 Security

| Layer | Implementation |
|---|---|
| Database roles | Least-privilege. API and scrapers cannot change schema, so a leaked credential cannot drop a table or read server files |
| Secrets | File-mounted, absent from `docker inspect` |
| Scrapers | See only their own settings, and their database role cannot touch the login tables |
| Containers | All capabilities dropped, no escalation, non-root, read-only rootfs on the API, resource ceilings |
| Tokens | Sign-in tokens stored hashed, so a database read cannot be replayed into a session |
| Guest role | Writes rejected for every unsafe method at one chokepoint, not per endpoint; PII endpoints unreachable |
| Admin SQL console | SELECT allow-list, side-effecting read functions denied, per-query timeout |
| Headers | CSP with no third-party origins, HSTS preload, frame-deny, nosniff, strict referrer |
| Backups | Encrypted before upload with a passphrase only I hold, Object Lock in compliance mode, an access key for that bucket alone, its protections checked daily |
| Ingress | Tunnel only, no inbound ports. Logs never leave the machine, and the database leaves it only as encrypted backups |

---

# 🧠 AI in my workflow

```mermaid
flowchart TD
  subgraph CTX["context system"]
    direction TB
    BASE["base file · always loaded, small<br/>invariants · working rules · topic index"]
    TOPIC["14 topic files · trigger-indexed<br/>loaded one at a time, on demand"]
    MEM[("memory · decisions across sessions")]
    STAT["generated figures<br/>refreshed nightly from the database"]
  end
  CTX --> AG["agent implements inside the constraints"]
  AG --> LINT["pre-commit · SQL lint<br/>15 rules · rejects the commit"]
  LINT --> DOC["pre-push · doc-sync<br/>warns when docs lag code"]
  DOC --> REV["my review"]
  REV --> MAIN[("main")]
```

Two agent surfaces read the same files, one auto-loading the base file, the other over a filesystem MCP
scoped to the project directory. Those files also render in-app, so the repo and the product cannot diverge.

The context system is retrieval, not one long prompt. Topic files are trigger-indexed and pulled in one at a
time, so the LLM gets the document the task needs instead of the whole repository. It is the same RAG shape
as the Confluence retrieval surface I built at work, sized for a single codebase.

What follows is AI governance for agentic work: what an agent may never change, what the repository checks
without me, and the calls I keep.

### Invariants

| Invariant | Failure behind it |
|---|---|
| Re-query every count, never quote one from memory | Documented figures drift, and a confident stale number is worse than none |
| Do not regress the scraper isolation primitives | Process-group kills, PID-1 reaping, the advisory lock. Removing any one caused an outage |
| Roll the deploy, never recreate the container | The recreate path dropped every in-flight request, silently |
| Root cause over special case, and measure before naming | The crash that read as memory pressure |

### Guards

| Guard | Catches | When |
|---|---|---|
| SQL lint, 15 rules | SQLite dialect slips (`julianday`, `ifnull`, `INSERT OR`, `AUTOINCREMENT`, `strftime`, `datetime('now')`, `HAVING` on alias, unescaped `LIKE %`, `CROSS JOIN … ON`, two `COALESCE` cases, integer against BOOLEAN), plus two for the compressed price table: an UPDATE or DELETE that doesn't pin the time column, and a row count read from the table's empty parent | Pre-commit, blocking |
| Doc-sync | Docs lagging the code | Pre-push |
| Generated figures | Published counts diverging from the database | Nightly |
| Promotion gate | A model scoring better without generalising | Nightly |

A boolean migration once covered the named query files and missed the inline scraper SQL, dropping writes in
production. A review pass had already approved it. The newest rule has a similar origin: for a few hours after
the move to a hypertable, the dashboard's total read 0, because the quick row estimate it used comes from the
table's parent, which a hypertable leaves empty.

### Division of labour

| Ownership | Scope |
|---|---|
| **Mine** | Architecture, schema, reverse-engineering the sources, diagnosis when production misbehaves |
| **Delegated** | Implementation inside the constraints, cross-file refactors, doc drafts, analysis scripts |
| **Never delegated** | Whether a signal generalises well enough to serve |

---

# 🧰 Stack

| Layer | Components |
|---|---|
| Runtime | Docker Compose · OrbStack · launchd · linux/arm64 |
| Collect | Python 3.13 · Playwright · HTTP clients · rotating residential proxies |
| Store | PostgreSQL 17 · TimescaleDB · psycopg pool · aiosql · pgBackRest · Backblaze B2 · pg_dump |
| Serve | FastAPI · uvicorn · React · Vite · TypeScript · MUI · JWT · Cloudflare Tunnel · Vercel |
| AI / ML | XGBoost · pandas · scikit-learn · SHAP |

Source and data are private. <a href="https://klauslila.com">Klaus Lila</a> ·
<a href="https://github.com/klauslila/klauslila-showcase">klauslila.com write-up</a>

<sub>© 2024-2026 Klaus Lila. All rights reserved. Not licensed for reuse.</sub>
