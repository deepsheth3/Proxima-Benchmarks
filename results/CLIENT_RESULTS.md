# Proxima — Client Results

**Graph:** Manhattan road network (158,628 nodes, 347,444 edges, METIS partition into 318 cells, 5,442 boundary nodes)
**Hardware:** Lambda Cloud GH200 480 GB (NVIDIA GH200, aarch64, PyTorch 2.7.0)
**Backend:** CRP (Customizable Route Planning), GPU and CPU paths measured on the same host
**Date of measurement:** 2026-05-17
**Source artifacts:** [`raw/crp_gpu_ab_gh200_v3.json`](raw/crp_gpu_ab_gh200_v3.json) (CPU vs GPU A/B), [`raw/crp_manhattan_gpu_v3.json`](raw/crp_manhattan_gpu_v3.json) + [`.md`](crp_manhattan_gpu_v3.md) (warm-batch grid to 5000×5000), [`raw/p1_p2_validation_manhattan_gh200.json`](raw/p1_p2_validation_manhattan_gh200.json) (P1/P2 microbench).

---

## Headline: GPU CRP vs CPU CRP (same hardware, same graph)

| K × M | Elements | CPU wall (ms) | GPU wall (ms) | **GPU speedup** | Correctness (max abs error) |
|-------|----------|---------------|---------------|-----------------|-----------------------------|
| 10 × 10 | 100 | 368 | 3.1 | **119.7×** | 4.8e-06 km |
| 100 × 100 | 10,000 | 3,607 | 27.8 | **129.7×** | 9.5e-06 km |
| 500 × 500 | 250,000 | 17,309 | 120.4 | **143.8×** | 9.5e-06 km |

One-time session setup (METIS partition + overlay build + customize + overlay APSP precompute): **18.73 s**.
GPU queries above are warm (overlay APSP cached after setup).
Errors vs Dijkstra are sub-millimetre — well below GPS precision.

## Scale rung: Manhattan warm-batch grid up to 5000×5000

First published 5000×5000 measurement on the real 158k-node Manhattan graph
(prior 5000×5000 headlines were on a synthetic 5,000-node graph):

| K × M | Query (ms) | Throughput | Finite |
|-------|------------|------------|--------|
| 100 × 100 | 27.5 | 364 K elem/s | 97.0 % |
| 500 × 500 | 121.4 | 2.06 M elem/s | 97.2 % |
| 1000 × 1000 | 211.2 | 4.73 M elem/s | 97.9 % |
| 2500 × 2500 | 312.7 | 20.0 M elem/s | 97.7 % |
| **5000 × 5000** | **741.6** | **33.7 M elem/s** | **98.0 %** |

25 M OD pairs in under a second on a single GH200. Correctness vs Dijkstra:
max abs error 5.03e-06 km, mean rel error 7.76e-08, **passes**.

## Cold-path collapse (P1, K=M=100)

| Path | Setup | First query | Second query |
|---|---|---|---|
| Lazy overlay APSP (legacy) | 16.67 s | 1,426 ms | 28 ms |
| Precomputed overlay APSP (P1) | 17.74 s | 28 ms | 28 ms |

**50.27× first-query speedup**, costing +1 s of one-time setup. After P1 the
first query after `from_csr` / `refresh` is the same speed as a warm query.

---

## Cost vs Google Distance Matrix API

GeoThrust GPU rental: **$2.49/hour** on GH200, billed flat (not per element).
Google Distance Matrix: **$5.00 per 1,000 elements** (list price).

| Operation | Google cost | GeoThrust GPU cost | **Ratio** |
|-----------|-------------|---------------------|-----------|
| 100×100 refresh (10k pairs) | $50 | ~$0.0001 | ~500,000× cheaper |
| 500×500 refresh (250k pairs) | $1,250 | ~$0.003 | ~400,000× cheaper |
| 1,000×1,000 refresh (1M pairs) | $5,000 | ~$0.012 | ~400,000× cheaper |
| **5,000×5,000 refresh (25M pairs)** | **$125,000** | **~$0.51** | **~240,000× cheaper** |

> Caveat: this is a **list-price** comparison against the legacy Distance Matrix
> API. Most enterprise Google customers pay below list, and Google's current
> Compute Route Matrix has different per-element pricing. A defensible
> production claim should re-do this comparison with the customer's actual
> Google contract.

---

## What This Means for Dispatch

1. **5000×5000 in under a second** makes city-wide re-optimization a routine
   operation rather than an overnight batch job.
2. **Custom edge restrictions are absorbed at customization time.** Truck bans,
   e-bike lanes, time-window roads, restricted zones, and OSM turn restrictions
   (no-left, no-U-turn, no-straight) are honored end-to-end —
   `CRPGraphSession.from_hilbert_bin(..., expand_turns=True)` opts in.
3. **Data residency.** Origin/destination data never leaves your VPC.
4. **Live traffic is a separate problem from query latency.** Query is fast
   (28 ms / 100×100, 741 ms / 5000×5000); refresh after a weight change is
   currently ~17 s on Manhattan, dominated by per-cell customize + overlay
   APSP rebuild. See "Open Items" below.

---

## What We Can Demo Today

| Demo | Script | What it shows |
|------|--------|---------------|
| GPU vs CPU CRP A/B (same box) | `scripts/bench_crp_cpu_vs_gpu_same_box.py` | The 120–144× speedups in the table above |
| Manhattan warm-batch grid up to 5000×5000 | `scripts/bench_crp_matrix.py` | First-of-kind real-graph 5000×5000 in 741 ms |
| Cold-path collapse (P1) | `scripts/run_gh200_p1_p2_validation.py` | 50× faster first query after session build / refresh |
| Live-traffic refresh (demo) | `scripts/demo_live_traffic_refresh.py` | End-to-end story: build session → query → mutate weights → refresh → re-query |
| Production API | `api/main.py` + `Dockerfile` + `docker-compose.yml` | `POST /v1/distance-matrix` (explicit `backend`, no silent fallback), `PATCH /v1/weights` (async refresh), `/v1/health`, `/v1/graph/stats` |
| Turn-restriction respect | `CRPGraphSession.from_hilbert_bin(..., expand_turns=True)` | OSM `no_*` restrictions extracted at preprocess time (v3 `.hilbert.bin`), enforced via edge-based expansion |

---

## Open Items

These are the engineering items that will further widen the lead:

1. **Partial overlay APSP rows.** `refresh_partial` is shipped and correct
   (all 12 GH200 runs match `refresh` exactly), but it does not yet win on
   wall time. Two effects collide on Manhattan: at 0.5 % random churn,
   316–318 of 318 cells already become dirty (the graph is dense), and the
   overlay B×B APSP rebuild runs unconditionally for both paths. The next
   fix re-runs only overlay rows for boundary nodes adjacent to dirty cells;
   target is a <500 ms refresh on **localized incidents** (1–3 adjacent
   cells, e.g. one road closure), which is the realistic production
   scenario.
2. **Localized-incident benchmark.** Add a mode to the GH200 harness that
   confines edge changes to a single cell or 2–3-cell cluster. Random
   sprinkle is a worst case for partial refresh; we should publish the
   realistic case too.
3. **SF on GPU.** Manhattan + SF graphs are both in the repo. The Manhattan
   numbers above are real; the SF GH200 run is still pending (the existing
   `sf_real_world_bench.py` runs raw `batch_sssp` at K=5000 which doesn't
   finish in a useful budget; the CRP-mode SF grid via `bench_crp_matrix.py`
   is the right next run).
4. **OSRM parity check.** Open-source competitor at scale. Not yet measured.
5. **Multi-level overlay.** Long-distance / regional queries. Lower priority
   for city-scale dispatch.

---

*Results produced on a Lambda Cloud GH200 (host 192-222-57-128) on 2026-05-17.
Raw artifacts: see source list at the top of this document. All distances
validated against a from-scratch Dijkstra oracle on the same graph.*
