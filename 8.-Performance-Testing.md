# Performance Testing

## Overview

Load tests are located in the `k6/` directory and use [k6](https://k6.io). Five scenarios were executed against the locally running Dockerized API to evaluate performance under different traffic patterns.

---

## Test Scenarios

| Script           | Endpoint                       | Pattern                        | Peak VUs | Duration |
|------------------|--------------------------------|--------------------------------|----------|----------|
| `read-heavy.js`  | GET /api/v1/incidents/         | Ramp up to 50 VUs, hold, down  | 50       | ~1 min   |
| `write-heavy.js` | POST /api/v1/reports/          | Ramp up to 30 VUs, hold, down  | 30       | ~1 min   |
| `mixed.js`       | 70% GET incidents / 30% POST reports | Ramp up to 30 VUs       | 30       | ~1 min   |
| `spike.js`       | GET /api/v1/incidents/         | Jump to 100 VUs in 20 seconds  | 100      | ~50 sec  |
| `soak.js`        | GET /api/v1/incidents/         | Hold 20 VUs steady             | 20       | ~4 min   |

---

## Results

| Test         | Avg Response | p95 Latency | Throughput   | Error Rate |
|--------------|--------------|-------------|--------------|------------|
| Read-Heavy   | 4.46 ms      | 6.04 ms     | 28.97 req/s  | 0.00%      |
| Write-Heavy  | 35.29 ms     | 92.97 ms    | 2.27 req/s   | 0.00%      |
| Mixed        | 16.82 ms     | 65.82 ms    | 5.07 req/s   | 0.00%      |
| Spike        | 4.16 ms      | 5.73 ms     | 28.26 req/s  | 0.00%      |
| Soak         | 4.72 ms      | 7.35 ms     | 8.77 req/s   | 0.00%      |

All thresholds passed across all five tests. Total requests executed: 7,857.

---

## Observed Limitations

**Write throughput is rate-limited by design.** The system enforces a maximum of 10 report submissions per user per hour. With 30 VUs sharing a single token, this limit was exhausted within seconds, producing a 99% error rate in the initial write-heavy run.

**Write operations are ~8x slower than reads.** Average write latency (35 ms) vs read latency (4.5 ms). Each report submission involves an abuse check (SELECT COUNT), a duplicate detection scan, and a DB INSERT with commit. Reads execute a single paginated SELECT.

**No caching on the incident listing.** Despite being the most-read endpoint, every GET /incidents/ hits PostgreSQL directly. Redis is present in the stack but unused for query result caching.

**Duplicate detection is O(n).** The `detect_duplicate` function fetches all reports from the last 2 hours in the same category and loops through each computing haversine distance. This will slow down as the reports table grows.

---

## Root Causes

- `check_abuse()` runs a COUNT(*) query on every single write request, adding a redundant DB round-trip.
- `detect_duplicate()` performs a linear scan with in-memory distance calculations rather than a spatial index query.
- No Redis caching layer for read endpoints despite Redis being available in the infrastructure.

---

## Optimizations Applied

**Per-VU user registration.** The initial write-heavy test used one shared token for all 30 VUs, causing immediate rate limit exhaustion. The fix registers a unique user per VU in `setup()`, giving each its own independent quota (30 users × 10 = 300 allowed submissions).

**Increased write sleep interval.** With `sleep(1s)`, each VU submitted ~50 reports but only 10 succeeded. Changing to `sleep(7s)` keeps each VU under 10 submissions per minute, staying within the rate limit.

**Bounding box pre-filter on duplicate detection.** `detect_duplicate()` previously fetched all recent reports in the same category and looped through every one in Python. A SQL bounding box filter (±0.0045°, equivalent to ±0.5 km) was added to cut the candidate set at the database level before the haversine loop runs. PostgreSQL handles the range scan; Python only iterates over the small number of reports already near the submitted coordinates — reducing the Python-side work from O(n) to near O(1) in the common case.

---

## Before / After Comparison

| Metric         | Before Fix (write-heavy)      | After Fix                     |
|----------------|-------------------------------|-------------------------------|
| Error rate     | 99.38%                        | 0.00%                         |
| Checks passed  | 10 / 1,785 (0.6%)             | 158 / 158 (100%)              |
| Root cause     | Rate limit hit in < 1 second  | Per-VU users + sleep(7s)      |

---

## How to Run

```bash
# read-heavy, spike, soak — requires an existing account
k6 run -e K6_EMAIL=your@email.com -e K6_PASSWORD=yourpassword k6/read-heavy.js
k6 run -e K6_EMAIL=your@email.com -e K6_PASSWORD=yourpassword k6/spike.js
k6 run -e K6_EMAIL=your@email.com -e K6_PASSWORD=yourpassword k6/soak.js

# write-heavy and mixed — self-register their own test users, no credentials needed
k6 run k6/write-heavy.js
k6 run k6/mixed.js
```
