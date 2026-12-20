# url-shortener

A URL shortener built in TypeScript to practise system design: unique ID generation, a read-heavy cache, async analytics, rate limiting and horizontal scaling. Every endpoint is a REST API callable from Postman.

> Status: planning done, implementation starting. This README holds the architecture plan (as of 2026-12-20).

# Architecture plan

## Goals and scope

We will build a URL shortener in TypeScript that is small enough to finish but deep enough to show the core system design ideas: unique ID generation, a read-heavy cache, async analytics, rate limiting and horizontal scaling. Every design choice below is one you can explain and defend in an interview.

**In scope for v1:** create a short link, redirect, optional custom alias, optional expiry, click counts, and a small web page to create links and see stats.

**Out of scope for v1:** user accounts, editing a link's target, QR codes, custom domains. Each is a later phase or a stretch goal.

**Guiding principle: every feature is a REST endpoint you can call from Postman.** Each endpoint we build gets a request in a shared Postman collection, grouped by area, and the collection is committed to the repo next to the code. A feature isn't done until its request is in the collection and returns the documented response.

## Requirements

The system is read-heavy: redirects outnumber new links about 100 to 1, so the redirect path gets the cache and the tightest latency budget.

**Functional**

- Shorten a long URL to a 7-character code, such as `sho.rt/aZ3kP9q`.
- Redirect `GET /{code}` to the long URL.
- Accept an optional custom alias and an optional expiry date.
- Count clicks per link per day.

**Non-functional**

- Redirect latency under 20 ms p99 inside the service, measured without the client's network.
- 99.9% availability for redirects; creating links may degrade first.
- Codes never collide, and are not trivially guessable in sequence.
- A created link keeps working until it expires, even if the cache is lost.

**Design targets** (assumptions for the exercise, so the trade-offs have numbers behind them; the real deployment will be far smaller)

| Measure | Target | How it's derived |
| --- | --- | --- |
| New links | 100M per month | about 40 writes/s average, 120/s peak |
| Redirects | 10B per month | 100:1 read ratio, about 4,000/s average, 12,000/s peak |
| Storage | about 3 TB over 5 years | 6B links × about 500 bytes per row |
| Code space | 3.5 trillion codes | 62^7 with base62 and 7 characters |
| Cache size | under 35 GB | 20% of a day's 345M redirects × 500 bytes, an upper bound since hot links repeat |

## API design

Four endpoints cover v1: one to create, one to redirect, two to read back. The API is versioned under `/api/v1`; the redirect lives at the root so short URLs stay short.

| Method and path | Body or result | Errors |
| --- | --- | --- |
| `POST /api/v1/links` | in: `{ url, alias?, expiresAt? }`; out 201: `{ code, shortUrl, url, expiresAt }` | 400 invalid URL, 409 alias taken, 429 rate limited |
| `GET /{code}` | 302 with `Location: <long url>` | 404 unknown, 410 expired |
| `GET /api/v1/links/{code}` | `{ code, url, createdAt, expiresAt }` | 404 |
| `GET /api/v1/links/{code}/stats` | `{ total, daily: [{ date, clicks }] }` | 404 |

**302, not 301.** A 301 is cached by the browser forever, so repeat clicks never reach us and analytics undercount. A 302 costs one extra hop per click but keeps every click visible and lets us expire links. This is a classic interview trade-off worth naming.

Request and response shapes are defined once as Zod schemas in a shared package, so the API and the web page validate with the same code.

**Postman collections.** Endpoints are grouped into folders that mirror the API: *Links* (create, get), *Redirect*, *Stats*, and later *Auth* and *Admin*. Conventions:

- A Postman environment per target (Local, Production) holding `baseUrl`, so the same collection runs anywhere.
- Every request has a saved example response for success and each error code in the table above.
- Simple tests in each request (status code, response shape), so the whole collection can run as a smoke test, in Postman or in CI with Newman.
- The API also serves an OpenAPI spec at `/docs/json` via `@fastify/swagger`, which Postman can import to regenerate requests when endpoints change.
- For `GET /{code}`, turn off "Automatically follow redirects" in the request settings, otherwise Postman shows the target page instead of our 302.

## High-level architecture

Four runtime pieces do the work: a stateless API, Redis as cache and event queue, Postgres as the source of truth, and a background worker for analytics.

```mermaid
flowchart LR
    Client["Client<br/><small>browser, web app</small>"] --> LB["Load balancer"]
    LB --> API["API service<br/><small>Fastify, stateless, N copies<br/>validates URLs, rate limits by IP<br/>reserves ID blocks, encodes base62</small>"]
    API -- "1. read" --> Cache[("Redis cache<br/><small>code to URL, LRU, 24 h TTL</small>")]
    API -- "2. on miss" --> PG[("PostgreSQL<br/><small>links, daily clicks, ID sequence</small>")]
    API -- "3. click event" --> Stream[["Redis Stream<br/><small>click events</small>"]]
    Stream -- "batch read" --> Worker["Analytics worker<br/><small>batches clicks per link per day</small>"]
    Worker -- "upserts" --> PG
```

A redirect reads Redis first (1), falls back to Postgres on a miss (2), then drops a click event on the stream (3) without waiting. Creating a link writes straight to Postgres. The worker turns the click stream into daily counts off the hot path.

## Data model and storage

PostgreSQL is the source of truth, with two tables. The access pattern is a plain key lookup by code, and Postgres gives us a unique constraint, sequences for ID generation and easy local setup.

```sql
CREATE TABLE links (
  id          BIGINT PRIMARY KEY,            -- from the ID allocator
  code        VARCHAR(32) NOT NULL UNIQUE,   -- base62 code or custom alias
  long_url    TEXT NOT NULL,                 -- max 2,048 chars, checked in the API
  is_custom   BOOLEAN NOT NULL DEFAULT false,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  expires_at  TIMESTAMPTZ                    -- NULL = never
);

CREATE TABLE link_daily_clicks (
  link_id  BIGINT NOT NULL REFERENCES links(id),
  day      DATE   NOT NULL,
  clicks   BIGINT NOT NULL DEFAULT 0,
  PRIMARY KEY (link_id, day)
);
```

Clicks are stored as daily counters, not one row per click, so the table grows with links × days rather than with traffic. Raw events can move to a columnar store such as ClickHouse later if we want referrer or country breakdowns.

**At the design-target scale,** one Postgres node would struggle with 3 TB and 12,000 reads/s. The answer to name in an interview: the cache absorbs most reads, read replicas take the rest, and `links` can be sharded by a hash of `code`. A key-value store such as DynamoDB or Cassandra is the other valid choice, since we never join.

## Short code generation

We recommend a counter with block allocation, scrambled before encoding: it can never collide, needs no retry loop, and still produces codes that don't reveal how many links exist.

| Approach | How it works | Strength | Weakness |
| --- | --- | --- | --- |
| Hash and truncate | MD5 or SHA-256 of the URL, keep 7 base62 chars | Same URL gives same code | Collisions grow with volume; needs check and rehash |
| Random code | 7 random base62 chars, insert, retry on conflict | Simple, unguessable | Retries rise as the space fills; a DB round trip per attempt |
| **Counter + scramble (chosen)** | Unique integer ID, run through a reversible permutation, base62 encode | Zero collisions, no retries, O(1) | Needs a shared counter; must scramble to avoid sequential codes |
| Pre-generated key service | A worker fills a pool of unused codes ahead of time | Fast at write time | An extra service and pool to run |

**How the chosen approach works**

1. Each API instance reserves a block of 1,000 IDs at once from a Postgres sequence (`nextval` with `INCREMENT BY 1000`), so the database is hit once per 1,000 links, not once per link.
2. The instance hands out IDs from its block in memory. A crash wastes the rest of the block, which is fine: the space holds 3.5 trillion.
3. The ID goes through a keyed, reversible permutation (a small Feistel network over the ID range), so ID 1001 and 1002 produce unrelated codes.
4. The result is base62 encoded and left-padded to 7 characters.

**Custom aliases** share the `code` column, so the unique constraint is the single guard. Aliases must be 4 to 32 characters from `[A-Za-z0-9_-]`, and a reserved list blocks words like `api`, `admin` and `health`. If a generated code ever hits an existing alias, the insert fails and the instance takes the next ID.

**Duplicate long URLs** get a new code each time in v1. Deduplication only makes sense per user, which needs accounts.

## Redirect path, caching and analytics

A redirect should touch only Redis on a cache hit and never wait on an analytics write.

**Redirect steps**

1. Validate the code's shape (base62 or alias characters); reject anything else with 404 before any lookup.
2. Read `link:{code}` from Redis. On a hit, go to step 5.
3. On a miss, read the row from Postgres. If found, write it to Redis with a TTL of 24 hours, or until `expires_at` if sooner.
4. If not found, cache a short "not found" marker for 60 seconds, so bots scanning random codes don't hammer the database.
5. If the link has expired, return 410. Otherwise return 302 with the `Location` header.
6. Push a click event to a Redis Stream with `XADD`, fire and forget, after the response is sent.

**Cache policy.** Cache-aside with Redis set to `allkeys-lru`, so the hottest links stay in memory without manual eviction. Links don't change after creation, so there is no invalidation problem until we add editing or deletion; then the API deletes the key on write.

**Analytics worker.** A separate process reads the stream in batches with a consumer group (`XREADGROUP`), sums clicks per link per day in memory, and upserts `link_daily_clicks` once per batch. One DB write per batch instead of one per click is what keeps the redirect path fast at 12,000 clicks/s. If the worker falls behind, clicks queue in the stream instead of slowing redirects.

## Scaling, reliability and abuse

The API holds no state, so it scales by adding instances behind the load balancer; Postgres is the one part that needs real care.

| Concern | v1 approach | At design-target scale |
| --- | --- | --- |
| API throughput | 2 instances behind a load balancer | Autoscale on CPU and request rate |
| Read load | Redis cache, target hit ratio above 90% | Redis cluster, plus a small in-process LRU per instance for the top links |
| Database | Single Postgres with backups | Read replicas, then shard `links` by hash of `code` |
| Redis outage | Redirects fall back to Postgres; a circuit breaker stops retrying a dead Redis | Same, with replicas for failover |
| Write abuse | Token bucket per IP in Redis: 10 links per minute | Per-account quotas once accounts exist |
| Bad URLs | Only `http` and `https`, max 2,048 chars, block our own domain to stop redirect loops | Check against a malware list such as Google Safe Browsing |
| Expired links | Checked on every read; nightly job deletes rows expired over 30 days | Same, run in batches |
| Observability | Structured logs with pino, Prometheus metrics, `/health` and `/ready` | OpenTelemetry traces across API, Redis and Postgres |

The metrics worth putting on a dashboard, and later in the README: redirect p50 and p99 latency, cache hit ratio, links created per minute, 4xx and 5xx rates, and analytics stream lag.

## TypeScript stack and repo layout

One pnpm monorepo with three apps and a shared package, so types and validation are written once and used by backend, worker and frontend alike.

| Layer | Choice | Why |
| --- | --- | --- |
| Runtime | Node.js, current LTS | Standard for TypeScript backends |
| HTTP framework | Fastify | Fast, schema-first, first-class TypeScript; lighter than NestJS for a focused service |
| Validation | Zod, shared between API and web | One schema for request checks and form checks |
| Database access | Drizzle ORM with SQL migrations | Typed queries that still read like SQL |
| Cache and queue | Redis via ioredis | Cache, rate limiter and Redis Streams in one dependency |
| Frontend | React with Vite | Create-link form and stats page; shows the full-stack side |
| Tests | Vitest, plus Testcontainers for real Postgres and Redis | Integration tests against real services, not mocks |
| Load testing | k6 | Produces the latency and throughput numbers for the README |
| Local and CI | Docker Compose, GitHub Actions | One command to run everything; tests on every PR |

```text
url-shortener/
├─ apps/
│  ├─ api/        Fastify service: create, redirect, stats
│  ├─ worker/     Analytics consumer for the click stream
│  └─ web/        React + Vite frontend
├─ packages/
│  └─ shared/     Zod schemas, types, base62 and ID scrambling
├─ infra/        docker-compose.yml, k6 scripts
├─ postman/      collection and environment JSON exports
└─ docs/         ARCHITECTURE.md, decision records
```

Short architecture decision records in `docs/` (for example "302 over 301" or "counter over random codes") are cheap to write and stand out to reviewers reading the repo.

## Roadmap and open questions

Build in four phases, each ending with something working that can be demoed and committed.

1. **Core.** Monorepo setup, `POST /links` and `GET /{code}` on Postgres, counter-based codes, URL validation, integration tests, the first Postman collection.
2. **Performance.** Redis cache with negative caching, rate limiting, a k6 load test whose numbers go in the README.
3. **Analytics and frontend.** Click stream and worker, stats endpoint, React page to create links and view clicks.
4. **Production.** Docker images, CI, a public deployment, metrics dashboard, architecture decision records.

**Open questions**

- [ ] Where should it be deployed: a free tier such as Fly.io or Railway, or a cloud provider you want on the resume (AWS, GCP)?
- [ ] Should user accounts and "my links" be part of v1, or stay a later phase?
- [ ] Any preference between Fastify and NestJS? NestJS is heavier but common in enterprise job listings.
- [ ] Is a custom short domain worth buying, or is the hosting provider's subdomain fine?
