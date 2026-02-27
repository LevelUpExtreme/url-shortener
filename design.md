# URL Shortener — System Design

## 1. Overview

A URL shortener takes a long URL and returns a short, unique alias (e.g., `shr.io/xK9mP2`) that redirects users to the original destination. The service must handle both write operations (creating short links) and read operations (redirecting), with reads expected to vastly outnumber writes — often by a factor of 100:1 or more. The design prioritizes low-latency redirects above everything else.

---

## 2. API Design

### POST /shorten

Creates a short URL.

**Request:**
```json
{
  "url": "https://www.example.com/some/very/long/path?with=params",
  "custom_alias": "my-link",   // optional
  "expires_at": "2025-12-31T23:59:59Z"  // optional
}
```

**Response `201 Created`:**
```json
{
  "short_url": "https://shr.io/xK9mP2",
  "short_id": "xK9mP2",
  "original_url": "https://www.example.com/some/very/long/path?with=params",
  "expires_at": null,
  "created_at": "2024-01-15T10:30:00Z"
}
```

**Error responses:**
- `400 Bad Request` — invalid or malformed URL
- `409 Conflict` — custom alias already taken
- `422 Unprocessable Entity` — URL fails validation (e.g., points to a blocked domain)

---

### GET /{short_id}

Redirects to the original URL.

**Response:** `302 Found` with `Location: <original_url>` header.

**Error responses:**
- `404 Not Found` — short ID doesn't exist
- `410 Gone` — link existed but has expired

---

### GET /api/info/{short_id}

Returns metadata about a short link (for dashboards, analytics).

**Response `200 OK`:**
```json
{
  "short_id": "xK9mP2",
  "original_url": "https://www.example.com/...",
  "click_count": 1042,
  "created_at": "2024-01-15T10:30:00Z",
  "expires_at": null
}
```

---

### DELETE /api/links/{short_id}

Deletes a short link. Requires authentication.

---

## 3. Short ID Generation

The short ID is the core of the service. It needs to be unique, short (6–8 characters), and URL-safe.

### Approach chosen: Base62 encoding over a distributed counter

**How it works:**
1. A distributed counter (backed by Redis or a dedicated counter service) increments atomically and returns a unique integer (e.g., `8934521`).
2. That integer is encoded in Base62 (`[0-9a-zA-Z]`), yielding a compact alphanumeric string.
3. With 6 characters of Base62, we get 62⁶ ≈ 56 billion unique IDs — more than enough for years of operation.

**Why not the alternatives?**

| Approach | Trade-off |
|---|---|
| MD5/SHA hash + truncate | Fast, but collision probability increases as the dataset grows; requires a collision-check loop |
| UUID | 36 characters — too long for a "short" URL |
| Nanoid (random) | Good entropy, but requires DB lookup to guarantee uniqueness before inserting |
| Auto-increment integer | Simple, but leaks business metrics (sequential IDs reveal creation volume) |
| **Base62 over counter**  | Compact, unique by construction, no collision checks needed, slightly predictable but acceptable |

**Collision handling:** Because IDs come from a monotonically increasing counter, there are no collisions by definition. The only case to handle is custom aliases, which require a uniqueness check against the database before insertion.

**Counter service options:**
- Redis `INCR` (single-node, fast, with persistence via AOF)
- Distributed: use a "ticket server" pattern — pre-allocate ranges of IDs to app servers (e.g., server A owns 1–1000, server B owns 1001–2000) to avoid every request hitting the counter

---

## 4. Storage

### Primary: PostgreSQL

Relational storage for link records. Links are small, writes are infrequent relative to reads, and we benefit from ACID guarantees for creation and deletion.

**Schema:**

```sql
CREATE TABLE links (
  id          BIGSERIAL PRIMARY KEY,
  short_id    VARCHAR(16) NOT NULL UNIQUE,
  original_url TEXT NOT NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  expires_at  TIMESTAMPTZ,
  click_count BIGINT NOT NULL DEFAULT 0
);

CREATE UNIQUE INDEX idx_links_short_id ON links(short_id);
```

### Cache: Redis

Redis sits in front of PostgreSQL for all redirect lookups. A short ID maps to its original URL — a textbook key/value use case.

```
key:   "link:xK9mP2"
value: "https://www.example.com/..."
TTL:   set to the link's expiration time, or a fixed 24h for non-expiring links
```

**Why both?**
- PostgreSQL is the source of truth. Data survives restarts, can be queried, and supports analytics.
- Redis eliminates DB reads on hot links. In practice, a small fraction of links receive the vast majority of traffic (power law distribution). Caching those few links handles most of the load.

---

## 5. Redirect Flow

```
User → CDN/Edge → App Server → Redis → (miss) → PostgreSQL → 302 to original URL
```

1. User requests `GET /xK9mP2`
2. CDN checks if this redirect is cached at the edge (only viable for 301 — see below)
3. App server checks Redis for `link:xK9mP2`
4. **Cache hit:** return `302 Found` with the original URL immediately
5. **Cache miss:** query PostgreSQL, write to Redis, return `302 Found`
6. If short ID not found: `404 Not Found`
7. If expired: `410 Gone`

### 301 vs 302 — the critical decision

**302 (Temporary Redirect) is the right choice for most URL shorteners.**

Here's why this matters:

- **301 (Permanent):** The browser caches the redirect forever. The next time the user clicks the link, the browser goes directly to the destination — **bypassing our servers entirely**. This is great for performance but means we lose all click analytics after the first visit, and we can never update or delete the destination URL because the browser has already committed to the old one.

- **302 (Temporary):** The browser does not cache the redirect. Every click hits our servers. This lets us track analytics, update destination URLs, and honor link expiration — all of which are fundamental features of a URL shortener.

The performance cost of 302 is mitigated by our Redis cache: the lookup is a sub-millisecond in-memory operation, not a disk read.

**Edge case:** If a user explicitly opts into a "permanent" link with no analytics, 301 could be offered as an option. But the default must be 302.

---

## 6. Edge Cases

### Same URL submitted twice

We do not deduplicate by default. Two POST requests for the same long URL return two different short IDs. This is simpler and avoids the need for a reverse index (`original_url → short_id`). If deduplication is a product requirement, we can add a unique index on `original_url` and return the existing record on conflict — but this creates coupling and complicates expiration logic.

### Invalid URLs

Validate on the way in:
- Must have a valid scheme (`http://` or `https://`)
- Must parse as a valid URI
- Should not point to our own domain (prevent redirect loops)
- Optionally: check against a blocklist of known phishing/malware domains (e.g., Google Safe Browsing API)

Return `400` for malformed URLs, `422` for URLs that are technically valid but rejected by policy.

### Link expiration

The `expires_at` field is checked on every redirect. If the current time is past `expires_at`:
- Return `410 Gone` (not 404 — 410 signals "it existed but is permanently gone")
- Set the Redis TTL to match `expires_at` so expired links naturally evict from cache
- A background job (cron, every hour) can hard-delete expired rows from PostgreSQL to keep the table clean

### Original URL goes down

We are a redirect service, not a proxy. If the destination is unreachable, the user's browser shows an error — the same as if they'd typed the URL directly. We don't monitor destination URLs in v1. This could be a future feature (periodic health checks), but it adds significant complexity for unclear user value.

---

## 7. Scale

### The scenario: 1 million concurrent users hitting one short link

This is a read-heavy spike on a single cache key. The architecture handles it well:

**CDN Layer**
Deploy a CDN (Cloudflare, CloudFront) in front of the app. For 302 redirects, CDN doesn't cache the redirect itself — but it absorbs the TLS termination overhead, routes traffic to the nearest region, and protects against DDoS.

For links where analytics don't matter, a special "cacheable" mode could return a 301, letting the CDN cache it and serve subsequent requests without touching the origin at all.

**Redis Cache**
A single Redis node can handle 100k+ reads per second. A single hot key (`link:xK9mP2`) can be served from memory. If needed, Redis Cluster distributes load across nodes, and read replicas can be added for popular keys.

**App Servers**
Horizontal scaling behind a load balancer. App servers are stateless — they hold no data, only compute. Adding more instances is trivial. Auto-scaling groups (AWS ASG, GCP MIG) handle traffic spikes automatically.

**PostgreSQL**
For reads, we add read replicas. The primary handles all writes (link creation/deletion). Read replicas serve queries that miss the cache (rare, since cache hit rate should be >95% for hot links).

For write throughput, connection pooling (PgBouncer) prevents connection exhaustion under load.

**What about 1 million people creating links at the same time?**
This is the write path — harder to scale. The counter service becomes a bottleneck. Solution: pre-allocate ID ranges to each app server (ticket pattern). Each server handles its own batch without contending on the counter for every request.

### Architecture diagram

```
                              ┌─────────────────┐
                              │      CDN         │
                              │  (Cloudflare)    │
                              └────────┬─────────┘
                                       │
                              ┌────────▼─────────┐
                              │  Load Balancer   │
                              └────┬────────┬────┘
                                   │        │
                         ┌─────────▼──┐  ┌──▼─────────┐
                         │  App Server│  │ App Server  │
                         │   (Node/Go)│  │  (Node/Go)  │
                         └─────┬──────┘  └─────┬───────┘
                               │               │
                         ┌─────▼───────────────▼─────┐
                         │         Redis Cache        │
                         │   (link:id → original_url) │
                         └─────────────┬──────────────┘
                                       │ cache miss
                         ┌─────────────▼──────────────┐
                         │        PostgreSQL           │
                         │   Primary + Read Replicas  │
                         └────────────────────────────┘
```

---

## 8. What We Would NOT Build in v1

**User accounts and authentication**
Adds significant complexity (sessions, password management, OAuth). v1 links are anonymous. Authentication comes in v2 when we need link management and analytics per user.

**Click analytics and dashboards**
Tracking clicks requires a write on every redirect — the hottest path in the system. In v1, we increment a counter in PostgreSQL (acceptable for low traffic). A proper analytics pipeline (Kafka → ClickHouse) is a v2 concern.

**Custom domains**
Supporting `my-brand.com/abc` instead of `shr.io/abc` requires wildcard DNS, TLS certificate management, and tenant isolation. High operational cost, niche user value at launch.

**Link preview / safety scanning**
Integrating with Safe Browsing APIs, showing a preview page before redirecting, bot detection — all real features, all out of scope for v1. Ship fast, observe abuse patterns, respond.

**Rate limiting**
We will add it, but not on day one. Basic IP-based rate limiting (via a Redis counter + sliding window) should be added early in v1.5 before going public, to prevent abuse of the creation endpoint.

**Why this matters:** Every feature left out of v1 is a week of engineering time redirected toward making the core experience — shorten a URL, click it, get there fast — rock solid. A slow, reliable shortener beats a feature-rich, unreliable one every time.

---

*Hardest decision: 301 vs 302. Choosing 302 means every click costs a server round-trip. But choosing 301 means giving up analytics and the ability to update or expire links — which are the entire reason to use a URL shortener over just copy-pasting a link. The redirect cache in Redis makes the 302 performance cost negligible.*
