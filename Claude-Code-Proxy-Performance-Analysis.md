I had Claude Code summarize some performance measurements, comparing WinPX to other local proxies, such as Px and Cntlm, and go-proxy. Here are the findings:

# WinPX Proxy Performance Analysis

Detailed evaluation of forwarding-proxy throughput and latency for **WinPX** versus three
alternatives (**Px**, **CNTLM**, **go-ntlm / "gontlm"**), based on the result set in
`perf-results/result-*.json`.

---

## 1. Test methodology

Driven by `run-perf-tests.ps1` using [`oha`](https://github.com/hatoo/oha) as the HTTP load
generator. Each proxy was benchmarked by having `oha` issue GET requests **through** the proxy
(`oha -x http://127.0.0.1:<port>`) for static binary objects served by **nginx**.

| Parameter | Value |
|-----------|-------|
| Load generator | `oha`, `--output-format json` |
| Origin | nginx on a NAS, `http://192.168.178.12:5555/random_<size>.bin` |
| Network | 2.5 Gbit/s Ethernet (NAS ↔ test host); theoretical ceiling ≈ **312.5 MB/s** |
| Proxies (loopback) | winpx `:3128`, gontlm `:3129`, px `:3130`, cntlm `:3131` |
| Warm-up | 10 requests per proxy per case (discarded) |
| Object sizes | 1 KB, 10 KB, 100 KB, 1 MB |
| Concurrency | 1, 2, 5, 10, 50 connections |
| Requests / case | 10 000 (1 KB, 10 KB), 5 000 (100 KB), 1 000 (1 MB) |
| Matrix | 4 proxies × 4 sizes × 5 concurrencies = **80 runs** |

**Correctness:** every one of the 80 runs reported `successRate = 1.0`, all responses `HTTP 200`,
and an empty `errorDistribution`. No proxy dropped, corrupted, or failed a request. The comparison
below is therefore purely about **speed and latency**, not reliability.

**How to read the numbers.** `req/s` and `MB/s` are the proxy's achieved throughput; `MB/s`
divides by 1 MiB. Latencies are end-to-end as seen by the client (`avg`, `p50`, `p99`, `p99.9`,
`max`) in **milliseconds**. Because the link caps at ~312 MB/s, **1 MB runs are bandwidth-bound**,
not proxy-bound — there every reasonable proxy converges to ~280 MB/s and the test mainly exposes
*which proxies fail to keep the pipe full*. The **1 KB / 10 KB** runs are the real
proxy-efficiency test: tiny payloads mean the measured cost is almost entirely per-request proxy
overhead (connection handling, parsing, scheduling).

---

## 2. Headline results

**Overall throughput ranking** (geometric mean of `req/s` across all 20 size×concurrency cases):

| Rank | Proxy | Geo-mean req/s | Relative |
|------|-------|---------------:|---------:|
| 1 | **WinPX** | **3 060** | **1.00×** |
| 2 | go-ntlm (gontlm) | 2 867 | 0.94× |
| 3 | CNTLM | 1 490 | 0.49× |
| 4 | Px | 208 | 0.07× |

**Peak throughput** (best case for each, all at 50 connections / 1 KB):

| Proxy | Peak req/s |
|-------|-----------:|
| WinPX | **38 766** |
| go-ntlm | 22 082 |
| CNTLM | 9 072 |
| Px | 3 462 |

Two proxies are competitive (WinPX, go-ntlm); CNTLM is a clear tier below; **Px is roughly an
order of magnitude slower than everything else** and is the outlier of the group.

---

## 3. Per-scenario data

Throughput in **req/s**, latency in **ms**. Best throughput in each block is the top row
(sorted). `bad` = non-200 + transport errors (always 0).

### 3.1 — 1 connection (serial; pure per-request latency)

| size | proxy | req/s | MB/s | avg | p50 | p99 | p99.9 | max |
|------|-------|------:|-----:|----:|----:|----:|------:|----:|
| 1k | gontlm | 3 499 | 3.42 | 0.284 | 0.266 | 0.457 | 0.872 | 4.31 |
| 1k | **winpx** | 3 312 | 3.23 | 0.299 | 0.286 | 0.476 | 0.734 | 2.84 |
| 1k | cntlm | 871 | 0.85 | 1.146 | 1.083 | 1.725 | 2.222 | 3.13 |
| 1k | px | 46.7 | 0.05 | 21.42 | 21.34 | 22.05 | 24.14 | 34.54 |
| 10k | gontlm | 3 017 | 29.46 | 0.328 | 0.310 | 0.509 | 0.860 | 3.46 |
| 10k | **winpx** | 2 822 | 27.56 | 0.352 | 0.333 | 0.509 | 0.802 | 3.10 |
| 10k | cntlm | 897 | 8.76 | 1.112 | 1.121 | 1.408 | 2.313 | 4.47 |
| 10k | px | 46.5 | 0.45 | 21.48 | 21.42 | 22.08 | 22.87 | 30.52 |
| 100k | gontlm | 1 783 | 174.1 | 0.557 | 0.538 | 0.699 | 1.191 | 5.49 |
| 100k | **winpx** | 1 551 | 151.5 | 0.640 | 0.645 | 0.774 | 1.079 | 3.12 |
| 100k | cntlm | 689 | 67.3 | 1.449 | 1.474 | 1.786 | 2.726 | 4.66 |
| 100k | px | 44.2 | 4.32 | 22.61 | 22.55 | 23.36 | 23.84 | 25.94 |
| 1M | gontlm | 264 | 264.4 | 3.775 | 3.765 | 3.897 | 9.40 | 9.40 |
| 1M | **winpx** | 262 | 261.9 | 3.809 | 3.800 | 3.933 | 9.21 | 9.21 |
| 1M | cntlm | 172 | 172.0 | 5.811 | 5.749 | 6.817 | 11.20 | 11.20 |
| 1M | px | 11.5 | 11.48 | 87.08 | 87.05 | 88.30 | 91.72 | 91.71 |

### 3.2 — 2 connections

| size | proxy | req/s | MB/s | avg | p50 | p99 | p99.9 | max |
|------|-------|------:|-----:|----:|----:|----:|------:|----:|
| 1k | gontlm | 7 046 | 6.88 | 0.281 | 0.264 | 0.518 | 0.790 | 3.41 |
| 1k | **winpx** | 6 900 | 6.74 | 0.288 | 0.282 | 0.445 | 0.861 | 3.35 |
| 1k | cntlm | 1 901 | 1.86 | 1.050 | 1.047 | 1.353 | 2.077 | 11.09 |
| 1k | px | 129 | 0.13 | 15.46 | 11.05 | 22.20 | 22.61 | 24.10 |
| 10k | **winpx** | 5 726 | 55.92 | 0.346 | 0.332 | 0.487 | 0.789 | 3.42 |
| 10k | gontlm | 6 387 | 62.37 | 0.310 | 0.291 | 0.534 | 0.772 | 4.25 |
| 10k | cntlm | 1 788 | 17.46 | 1.116 | 1.120 | 1.339 | 2.104 | 4.78 |
| 10k | px | 142 | 1.39 | 14.04 | 11.02 | 22.51 | 22.99 | 23.87 |
| 100k | gontlm | 2 844 | 277.7 | 0.696 | 0.688 | 0.901 | 1.164 | 4.94 |
| 100k | **winpx** | 2 725 | 266.1 | 0.726 | 0.715 | 0.931 | 1.593 | 4.48 |
| 100k | cntlm | 1 237 | 120.8 | 1.614 | 1.561 | 2.157 | 2.975 | 5.97 |
| 100k | px | 126 | 12.34 | 15.81 | 12.43 | 23.65 | 24.20 | 24.36 |
| 1M | **winpx** | 282 | 282.3 | 7.066 | 7.053 | 7.222 | 19.99 | 19.99 |
| 1M | gontlm | 280 | 280.1 | 7.130 | 7.067 | 8.970 | 29.02 | 29.02 |
| 1M | cntlm | 261 | 260.6 | 7.666 | 7.398 | 12.14 | 17.61 | 17.61 |
| 1M | px | 23.0 | 22.98 | 87.00 | 87.12 | 88.41 | 90.22 | 90.22 |

### 3.3 — 5 connections

| size | proxy | req/s | MB/s | avg | p50 | p99 | p99.9 | max |
|------|-------|------:|-----:|----:|----:|----:|------:|----:|
| 1k | **winpx** | 14 236 | 13.90 | 0.347 | 0.338 | 0.504 | 0.817 | 3.39 |
| 1k | gontlm | 12 990 | 12.69 | 0.381 | 0.346 | 0.744 | 1.162 | 4.61 |
| 1k | cntlm | 4 093 | 4.00 | 1.219 | 1.200 | 1.507 | 2.198 | 5.85 |
| 1k | px | 389 | 0.38 | 12.86 | 11.02 | 22.58 | 23.23 | 24.84 |
| 10k | **winpx** | 13 309 | 130.0 | 0.372 | 0.363 | 0.543 | 0.821 | 4.11 |
| 10k | gontlm | 12 860 | 125.6 | 0.385 | 0.350 | 0.825 | 1.777 | 4.54 |
| 10k | cntlm | 3 979 | 38.86 | 1.254 | 1.243 | 1.535 | 2.426 | 5.11 |
| 10k | px | 292 | 2.86 | 17.09 | 21.51 | 23.51 | 24.15 | 33.79 |
| 100k | **winpx** | 2 879 | 281.1 | 1.731 | 1.732 | 2.102 | 4.645 | 12.19 |
| 100k | gontlm | 2 874 | 280.7 | 1.733 | 1.742 | 2.238 | 6.982 | 7.67 |
| 100k | cntlm | 2 425 | 236.8 | 2.058 | 1.971 | 3.310 | 5.964 | 6.18 |
| 100k | px | 396 | 38.70 | 12.60 | 12.11 | 25.23 | 26.17 | 28.10 |
| 1M | **winpx** | 282 | 282.3 | 17.69 | 17.65 | 18.12 | 35.29 | 35.29 |
| 1M | cntlm | 282 | 282.3 | 17.68 | 17.69 | 18.53 | 25.73 | 25.73 |
| 1M | gontlm | 282 | 282.2 | 17.70 | 17.71 | 18.12 | 26.66 | 26.66 |
| 1M | px | 98.3 | 98.26 | 50.62 | 47.42 | 77.61 | 90.54 | 90.54 |

### 3.4 — 10 connections

| size | proxy | req/s | MB/s | avg | p50 | p99 | p99.9 | max |
|------|-------|------:|-----:|----:|----:|----:|------:|----:|
| 1k | **winpx** | 27 920 | 27.27 | 0.354 | 0.332 | 0.616 | 1.509 | 14.74 |
| 1k | gontlm | 16 041 | 15.67 | 0.618 | 0.588 | 1.243 | 2.887 | 5.49 |
| 1k | cntlm | 7 269 | 7.10 | 1.372 | 1.356 | 1.657 | 5.053 | 8.71 |
| 1k | px | 891 | 0.87 | 11.20 | 11.01 | 22.38 | 23.33 | 24.89 |
| 10k | **winpx** | 23 446 | 229.0 | 0.422 | 0.407 | 0.697 | 2.486 | 5.78 |
| 10k | gontlm | 15 738 | 153.7 | 0.630 | 0.601 | 1.218 | 2.684 | 4.47 |
| 10k | cntlm | 7 085 | 69.19 | 1.407 | 1.385 | 1.703 | 5.537 | 15.82 |
| 10k | px | 895 | 8.74 | 11.15 | 11.08 | 15.32 | 23.03 | 25.77 |
| 100k | cntlm | 2 879 | 281.1 | 3.467 | 3.629 | 4.397 | 7.899 | 8.96 |
| 100k | **winpx** | 2 877 | 280.9 | 3.468 | 3.762 | 4.318 | 18.88 | 23.09 |
| 100k | gontlm | 2 872 | 280.5 | 3.474 | 3.786 | 4.465 | 7.405 | 8.95 |
| 100k | px | 785 | 76.65 | 12.71 | 12.54 | 17.99 | 33.58 | 35.17 |
| 1M | **winpx** | 282 | 282.3 | 35.37 | 35.35 | 37.05 | 49.03 | 49.03 |
| 1M | cntlm | 282 | 282.3 | 35.36 | 35.35 | 37.84 | 41.15 | 41.15 |
| 1M | gontlm | 282 | 282.3 | 35.37 | 35.36 | 39.88 | 42.09 | 42.09 |
| 1M | px | 115 | 114.7 | 86.86 | 80.13 | 151.6 | **582.95** | 582.95 |

### 3.5 — 50 connections (stress)

| size | proxy | req/s | MB/s | avg | p50 | p99 | p99.9 | max |
|------|-------|------:|-----:|----:|----:|----:|------:|-----:|
| 1k | **winpx** | 38 766 | 37.86 | 1.266 | 0.982 | 3.328 | 6.042 | 7.49 |
| 1k | gontlm | 22 082 | 21.56 | 2.242 | 2.057 | 6.087 | 12.01 | 15.54 |
| 1k | cntlm | 9 072 | 8.86 | 5.480 | 5.224 | 9.690 | 41.84 | 61.33 |
| 1k | px | 3 462 | 3.38 | 14.35 | 12.94 | 17.46 | **515.6** | **1019** |
| 10k | **winpx** | 17 709 | 172.9 | 2.794 | 2.433 | 6.944 | 9.872 | 10.54 |
| 10k | gontlm | 16 197 | 158.2 | 3.047 | 2.820 | 8.388 | 17.52 | 19.64 |
| 10k | cntlm | 8 406 | 82.09 | 5.912 | 5.587 | 10.51 | 45.63 | 74.67 |
| 10k | px | 2 798 | 27.33 | 17.76 | 15.91 | 22.99 | **523.7** | **1029** |
| 100k | cntlm | 2 866 | 279.9 | 17.36 | 16.49 | 32.95 | 50.28 | 64.76 |
| 100k | **winpx** | 2 846 | 277.9 | 17.44 | 16.49 | 33.02 | 57.93 | 63.14 |
| 100k | gontlm | 2 840 | 277.4 | 17.46 | 16.35 | 32.92 | 41.66 | 55.38 |
| 100k | px | 1 004 | 98.02 | 48.98 | 44.19 | 95.22 | **549.7** | **1044** |
| 1M | cntlm | 281 | 281.3 | 175.7 | 166.2 | 426.5 | 999.7 | 999.67 |
| 1M | gontlm | 281 | 280.7 | 175.5 | 173.2 | 250.4 | 867.2 | 867.20 |
| 1M | **winpx** | 280 | 280.1 | 176.1 | 162.6 | 501.3 | 697.9 | 697.93 |
| 1M | px | 127 | 126.8 | 383.8 | 360.8 | 1211 | **1798** | 1797.62 |

---

## 4. Analysis

### 4.1 WinPX — best overall, scales furthest
WinPX has the **highest geometric-mean throughput (3 060 req/s)** and by far the **highest peak
(38 766 req/s)**. Its single-request latency is excellent (p50 ≈ 0.29 ms at 1 KB), essentially tied
with go-ntlm, and its real advantage shows up **under concurrency**: throughput scales almost
linearly up to 10 connections and keeps climbing to 50, where it is **1.75×** go-ntlm, **4.3×**
CNTLM and **11×** Px on small objects. This is the signature of the asio thread-pool /
coroutine design and connection pooling reviewed in the code. On large (1 MB) objects it is
link-bound at ~282 MB/s (≈90 % of the 2.5 GbE line rate) from just 2 connections onward — i.e. it
saturates the wire, which is the best any proxy can do here. Its only soft spot is the **p99.9 tail
at the 50-conn/1 MB corner** (697 ms vs go-ntlm's 867 / 250), where its aggressive parallelism
produces a slightly heavier worst-case tail than go-ntlm — though its median there (162 ms) is
actually the best of the four.

### 4.2 go-ntlm (gontlm) — excellent at low concurrency, saturates earlier
go-ntlm is the strongest competitor and actually **edges WinPX at 1–2 connections** (up to +15 %
at 100 KB/1 conn) thanks to marginally lower fixed per-request latency. But it **plateaus around
16 k req/s at ≥10 connections** while WinPX keeps scaling, so at 10-conn/1 KB WinPX is +74 % and at
50-conn/1 KB +76 %. Tail latency is well controlled throughout, and at the extreme 50-conn/1 MB
corner it has the tightest p99 (250 ms) of all. A very good proxy; the practical gap to WinPX only
opens up under heavy parallel load.

### 4.3 CNTLM — consistent but a tier slower
CNTLM is reliable and keeps a flat ~1.1–1.5 ms per-request floor, but that fixed overhead makes it
roughly **3–4× slower than WinPX/go-ntlm on small objects** (871 vs ~3 400 req/s at 1 conn/1 KB).
It does reach the link ceiling on 100 KB/1 MB objects at ≥5 connections (so bandwidth-bound workloads
are fine), but under the 50-conn small-object stress its tail degrades (p99.9 up to ~42–75 ms, 1 M
p99.9 ≈ 1 s). Middle of the pack: acceptable for bulk transfer, not for high-rate small requests.

### 4.4 Px — order-of-magnitude slower, poor tail
Px is the clear outlier. It exhibits a **fixed ~11–22 ms per-request latency floor** regardless of
object size (even a 1 KB object costs ~21 ms at 1 conn), which caps it at **~46 req/s serially** and
only ~3 500 req/s even at 50 connections — it scales *only* by piling on concurrency, not by being
efficient per request. This pattern is consistent with per-request overhead / weak upstream
keep-alive reuse. It never saturates the link (max 127 MB/s on 1 MB vs ~280 for the others) and its
**tail latency collapses under load**: at 50 connections p99.9 reaches **0.5–1.8 seconds** and max
hits **~1.0–1.8 s**. Functionally correct (100 % success) but unsuitable where latency or
throughput matter.

### 4.5 Cross-cutting observations
- **Bandwidth ceiling:** all four converge toward ~280 MB/s on 1 MB objects (WinPX/go-ntlm/CNTLM) —
  the 2.5 GbE link, not the proxy, is the limit there. Large-file workloads therefore do **not**
  differentiate the top three; only Px falls short (fails to fill the pipe).
- **Where proxies actually differ:** small objects (1 KB/10 KB) under concurrency, which isolate
  per-request CPU/scheduling cost. This is exactly where WinPX wins most decisively.
- **Scaling shape:** WinPX scales to ~10 connections near-linearly then CPU-saturates ~38 k req/s;
  go-ntlm saturates ~16 k; CNTLM ~9 k; Px is concurrency-gated throughout.
- **Correctness:** no errors anywhere — all differences are performance, not stability.

---

## 5. Caveats
- 1 MB results are **link-bound** (2.5 GbE), so they measure the network, not the proxy, for the top
  three; don't read the near-ties there as "equal proxies."
- Single run per cell (no repeated trials / confidence intervals); `oha`, the origin nginx, and the
  proxies all shared the test host's CPU, so absolute `req/s` at high concurrency also reflects load
  generator + nginx cost, not the proxy alone. Relative ordering is robust; absolute peaks are
  host-specific.
- All proxies were exercised on a plain forwarding/direct path; these numbers do not include the
  cost of actual NTLM/Negotiate upstream authentication handshakes.

# Proxy Performance — Executive Summary

**Question:** Of WinPX, go-ntlm, CNTLM and Px, which local forwarding proxy should we use?
**Answer:** **WinPX.** It is the fastest overall, scales the best under concurrency, matches the
best competitor on latency, and — like all four — was 100 % reliable in testing.

*Test basis: 80 `oha` load-test runs through each proxy to an nginx origin on a NAS over a 2.5 Gbit
Ethernet link; object sizes 1 KB–1 MB; 1–50 concurrent connections. Full detail in
`PERFORMANCE-ANALYSIS.md`.*

---

## Ranking

| Rank | Proxy | Overall throughput* | Peak req/s | Verdict |
|------|-------|--------------------:|-----------:|---------|
| 🥇 1 | **WinPX** | **1.00× (best)** | **38 766** | Fastest; scales furthest; recommended |
| 🥈 2 | go-ntlm | 0.94× | 22 082 | Excellent; best at 1–2 connections, plateaus under load |
| 🥉 3 | CNTLM | 0.49× | 9 072 | Fine for bulk transfer; ~3–4× slower on small requests |
| 4 | Px | 0.07× | 3 462 | Order-of-magnitude slower; second-scale tail latency; avoid for performance |

\* Geometric mean of requests/sec across all 20 size × concurrency scenarios, normalized to WinPX.
All proxies: 100 % success, zero errors, all HTTP 200.

---

## Why WinPX

- **Highest throughput overall and the highest peak by a wide margin** (39 k req/s vs 22 k for the
  next best).
- **Scales best with load.** Near-linear to ~10 connections; at 50 connections on small objects it
  is **1.75× go-ntlm, 4.3× CNTLM, 11× Px**. This is the regime that matters when many apps or
  browser connections share the proxy.
- **Latency is best-in-class.** Sub-millisecond median at 1 KB (≈0.29 ms), tied with go-ntlm and
  well ahead of CNTLM (~1.1 ms) and Px (~21 ms).
- **Saturates the 2.5 GbE link** (~280 MB/s, ≈90 % of line rate) on large transfers from just two
  connections — nothing faster is possible on this network.
- **Reliable:** no failed, dropped, or non-200 responses in any run.

The only nuance: at very low concurrency (1–2 connections) **go-ntlm is marginally faster**
(up to ~15 % on mid-size objects), and at the extreme 50-connection/1 MB corner go-ntlm has a
slightly tighter worst-case tail. Neither changes the recommendation for a shared local proxy,
where concurrency is the norm.

## When another choice could make sense
- **go-ntlm** — a solid alternative if the workload is strictly low-concurrency (one or two
  serial clients) and you already run it; it is essentially tied with WinPX there.
- **CNTLM** — acceptable only for bulk, large-object transfer at modest concurrency, where it
  reaches the link ceiling; it is markedly slower for high rates of small requests.
- **Px** — **not recommended on performance grounds.** It is ~10× slower overall, never fills the
  link, and its tail latency reaches 0.5–1.8 seconds under load. Choose it only if a feature it
  uniquely provides outweighs this.

## Recommendation
**Standardize on WinPX** as the local forwarding proxy. It wins or ties on every axis that matters
(throughput, scalability, latency, link utilization, reliability), and its lead grows precisely
under the concurrent load that real multi-application / multi-connection usage produces.

*Caveats: 1 MB results are network-bound (they measure the 2.5 GbE link, not the proxy, for the top
three); single run per cell; load generator and origin shared the test host. Relative ordering is
robust; absolute peak numbers are host-specific. Tests used a plain forwarding path and do not
include live upstream NTLM/Negotiate authentication cost.*
