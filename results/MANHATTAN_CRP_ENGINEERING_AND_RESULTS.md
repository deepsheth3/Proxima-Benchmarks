# Manhattan CRP — What we built, how it works, what we measured, verdict

This note merges **engineering reality** (code path, data flow, stack) with **published Manhattan numbers** from the 2026-05-17 GH200 run, and ends with an **honest verdict** vs **Google Distance Matrix** on **cost**, **latency**, and **efficiency**. It is meant for internal planning and investor-style honesty, not marketing superlatives alone.

---

## 1. What we were actually doing (product goal)

We are building a **fleet dispatch primitive**:

- **Input:** A road network as a **CSR graph** (from a `.hilbert.bin` extract), plus **K origins** and **M destinations** (often K = M = number of active stops).
- **Output:** A **K×M matrix** of **shortest-path driving distances** (same *shape* of problem Google Distance Matrix sells).
- **Differentiation we care about:** **marginal cost per matrix** (GPU time × $/hr vs **$5 per 1,000 elements** list price) and eventually **live traffic** without paying Google again for the same OD pairs.

**Important naming:** “**5000×5000**” in fleet language almost always means a **5000×5000 OD matrix** (25 million matrix elements), **not** a graph with only 5,000 nodes. The Manhattan extract below has **~158k road nodes**. The 5000×5000 OD matrix on that graph is now **measured end-to-end** at 741 ms / 33.7 M elem/s on a single GH200 (see §4.3).

---

## 2. What we use (stack and artifacts)

| Layer | What we use |
|--------|-------------|
| **Graph** | Real **Manhattan** road CSR: **158,628 nodes**, **347,444 directed edges**, avg degree **2.2**. |
| **Ordering** | **Hilbert**-ordered CSR from OSM → `.hilbert.bin` (preprocessor pipeline; not re-derived in the baseline note). |
| **Partition** | **METIS** (`pymetis`): **318** cells, ~**499** nodes/cell, **5,443 boundary nodes** (~3.4% of nodes), edge cut **5,522**. |
| **CRP implementation** | **Single-level** CRP in `geothrust/core/crp/`: partition → overlay → **customize** (fill shortcut weights + per-cell APSP caches) → **overlay APSP precompute (P1)** → **query** (distances for arbitrary OD lists). |
| **Query backend for the numbers below** | **`query_distance_matrix_gpu`** with cached overlay APSP + per-cell cache fast paths + chunked min-plus combine. CPU path (`query_distance_matrix_cpu`) used as the Dijkstra oracle for correctness checks. |
| **Hardware for the Manhattan table** | **Lambda Cloud GH200 480 GB** (NVIDIA GH200, aarch64, PyTorch 2.7.0, host `192-222-57-128`, 2026-05-17). Same host runs CPU CRP for the A/B column. |

---

## 3. How it works (data flow, concise)

CRP separates **topology** (slow to change) from **weights** (traffic changes often).

1. **Partition**  
   Split nodes into cells (METIS). **Boundary nodes** are nodes with at least one edge to another cell.

2. **Overlay (metric-independent skeleton)**  
   - **Skeleton edges:** cross-cell edges in the base graph (between boundary nodes in overlay id space).  
   - **Shortcut placeholders:** within each cell, boundary→boundary edges whose weights will be filled at customize time.  
   On Manhattan: **5,443** overlay nodes, **109,322** overlay edges total vs **~3.2×** fewer than “naively materializing the full base graph at query time” in the overlay sense documented in the baseline.

3. **Customization (every metric / traffic update)**  
   For each cell, run shortest-path work **inside the cell** (fenced from the rest of the graph) and write **boundary-to-boundary** distances into **shortcut weights**.  
   This is the “**make the overlay consistent with current edge weights**” phase.

4. **Query (each K×M request)**  
   Typical structure (conceptually):  
   - **Entry:** from each source, distances to boundaries of its cell (now a tensor lookup against the per-cell APSP cache populated at customize time).  
   - **Overlay:** shortest paths on the **customized overlay** (precomputed B×B APSP, P1).  
   - **Exit:** from each target, distances from boundaries in its cell (mirror of entry).  
   - **Combine:** chunked min-plus to produce each **(source, target)** distance.  
   The numbers in §4 come from the GPU query path; the CPU query path is the Dijkstra-oracle correctness check.

**How this differs from the “naive” API path**

In `api/main.py`, if **CRP is not enabled**, a common path is **`batch_sssp`**: run **multi-source delta-stepping on the full city CSR** for all **K** sources, then read **M** target columns. That is **K full-graph shortest-path problems** in parallel — correct, but **brutal** when **K** is large on **~158k** nodes. CRP is meant to avoid doing that work at **full N** for every fleet refresh.

---

## 4. Same-host GPU vs CPU CRP (A/B run, GH200) — 2026-05-17

Sources: [`results/crp_gpu_ab_gh200_v3.json`](crp_gpu_ab_gh200_v3.json),
[`results/crp_manhattan_gpu_v3.json`](crp_manhattan_gpu_v3.json) +
[`.md`](crp_manhattan_gpu_v3.md),
[`results/p1_p2_validation_manhattan_gh200.json`](p1_p2_validation_manhattan_gh200.json).
Same machine (Lambda GH200 host `192-222-57-128`), same graph, same OD sets.

### 4.1 One-time setup

| Stage | Time |
|--------|------|
| Preprocess + customize + overlay APSP precompute (post-P1) | **18.73 s** |

P1 ships the overlay B×B APSP build at session-construction time so the first
query is the same speed as a warm query (see §4.4).

### 4.2 Per matrix query — GPU vs CPU CRP, warm

| K × M | Elements | CPU wall | GPU wall | **GPU speedup** | Max abs error |
|-------|----------|----------|----------|-----------------|---------------|
| 10 × 10 | 100 | 368 ms | 3.1 ms | **119.7×** | 4.8e-06 km |
| 100 × 100 | 10,000 | 3,607 ms | 27.8 ms | **129.7×** | 9.5e-06 km |
| 500 × 500 | 250,000 | 17,309 ms | 120.4 ms | **143.8×** | 9.5e-06 km |

Warm queries reuse the precomputed overlay APSP from setup; `refresh()`
re-runs it. Numbers are reproducible from `crp_gpu_ab_gh200_v3.json`.

### 4.3 Manhattan warm-batch grid up to 5000×5000

First-of-kind published 5000×5000 number on the real 158k-node Manhattan
graph (prior 5000×5000 headlines were on a synthetic 5,000-node graph):

| K × M | Query (ms) | Throughput | Finite |
|-------|------------|------------|--------|
| 100 × 100 | 27.5 | 364 K elem/s | 97.0 % |
| 500 × 500 | 121.4 | 2.06 M elem/s | 97.2 % |
| 1000 × 1000 | 211.2 | 4.73 M elem/s | 97.9 % |
| 2500 × 2500 | 312.7 | 20.0 M elem/s | 97.7 % |
| **5000 × 5000** | **741.6** | **33.7 M elem/s** | **98.0 %** |

Correctness vs Dijkstra (100 random pairs): max abs error 5.03e-06 km, mean
rel error 7.76e-08, **passes**.

### 4.4 Cold-path collapse (P1)

`scripts/run_gh200_p1_p2_validation.py --p1-k 100 --p1-m 100`:

| Path | Setup | First query | Second query |
|---|---|---|---|
| Lazy overlay APSP (legacy) | 16.67 s | 1,426 ms | 28 ms |
| Precomputed overlay APSP (P1, shipped) | 17.74 s | 28 ms | 28 ms |

**50.27× first-query speedup**, costing +1.07 s of one-time setup. P1
eliminates the cold-path penalty: the first query after `from_csr` /
`refresh` is now warm-fast.

### 4.5 Refresh latency — the production case

The realistic incident model is **localized**: a road closure or congested
neighborhood dirties 1–3 cells out of 318, not all of them. Source:
`results/p1_p2_localized_apsp_gh200.json` — 9 runs (1/2/3 cells × seeds
42/43/44), monotone +3× weight on every intra-cell edge in the chosen cells:

| n_cells | Full refresh | Partial (strict, prod default) | Partial (approx, opt-in) | Strict speedup | Approx speedup | Strict matrix error | Approx matrix error |
|---|---|---|---|---|---|---|---|
| 1 | 17.3 s | **1.22–1.29 s** | 82–102 ms | 13.5–14.2× | 170–211× | **0.0 km** | up to 1.51 km (25 % rel) |
| 2 | 17.4 s | 1.28–1.33 s | 138–195 ms | 13.0–13.6× | 89–126× | 0.0 km | up to 1.66 km (53 % rel) |
| 3 | 17.4 s | 1.32–1.51 s | 196–325 ms | 11.5–13.2× | 53–89× | 0.0 km | up to 1.42 km (46 % rel) |

The production default is `refresh_partial(strict=True)`: **1.3 s end-to-end
with zero matrix error** on a 1-cell incident. The `strict=False`
approximate path (dirty-row + dirty-column SSSP + Floyd-Warshall through
dirty boundaries) is fast but lossy enough to be inappropriate for VRP
input — kept as an explicit opt-in for cache-warming or display.

For the unrealistic **global random churn** case (0.5–10 % of edges changed
across all cells, all 318 cells dirty), `refresh_partial` collapses to
full `refresh()` at ~17 s and the cell-level partial save is invisible
against the overlay APSP rebuild. That's a pessimistic worst case for any
partial scheme on a dense graph, not the production scenario.

Earlier docs cited a "685 ms" refresh. That was the cell-level customize
work alone, **not including** the overlay APSP rebuild. The 1.3 s strict
number above is the honest end-to-end including overlay rebuild, on the
realistic incident model. Next ceiling: speed up the overlay B×B APSP
itself (currently ~1.0 s for B=5443) to bring refresh under 500 ms with
zero error.

### 4.6 Cost vs Google list price

Same query workload, billed two ways:

| Operation | Google (list, $5/1k elem) | GeoThrust ($2.49/hr GPU) | Ratio |
|-----------|---------------------------|--------------------------|-------|
| 100×100 | $50 | ~$0.0001 | ~500,000× |
| 500×500 | $1,250 | ~$0.003 | ~400,000× |
| 1,000×1,000 | $5,000 | ~$0.012 | ~400,000× |
| **5,000×5,000** | **$125,000** | **~$0.51** | **~240,000×** |

For a 5-hub mid-size operator refreshing every 30 s, 12-hour day: Google
~$30M/year (post-caching) vs ~$43.6k/year on 2× GH200 — **~700× cost
reduction**. This is a **list-price** comparison; defensible production
claims require re-doing against the customer's actual Google contract.

---

## 5. Google — cost vs latency (how to compare fairly)

**Google Distance Matrix (list price framing used in pitch):** **$5 per 1,000 elements** (each origin×destination pair = one element).

Illustrative **list-price** charge for a **K×K** matrix:

| K (stops) | Elements K² | List-price Google charge |
|-----------|-------------|---------------------------|
| 50 | 2,500 | **$12.50** |
| 500 | 250,000 | **$1,250** |
| 5,000 | **25,000,000** | **$125,000** |

**GeoThrust “cost” (rough):**  
`$GPU_hour × (wall_seconds / 3600)` for the matrix job (plus amortized preprocessing if you spread it over many calls). At **$2.49/hr** (example from pitch materials), **1 second of GPU time ≈ $0.00069**. Even **minutes** of wall time is **still tiny dollars** vs the **list-price** column — that is where **“cheaper than Google”** is usually true today.

**Google’s latency / efficiency (what we do not match yet):**  
Managed Distance Matrix is optimized for **low tail latency at scale**, **caching**, **global infra**, and **SLAs**. Our **warm GPU CRP query** is **28 ms at 100×100** and **742 ms at 5000×5000** on a single GH200 (§4) — competitive on raw latency for batched matrices, but not yet a drop-in replacement on **operational efficiency** (requests/sec per dollar of *customer-facing* service), **multi-region availability**, or **SLA guarantees**. The honest framing remains: we beat Google on *cost per element* and on *live-update flexibility* for a scoped regional fleet workload, not on global infra polish.

---

## 6. Verdict — are we "good" right now?

Split the verdict by dimension. Anchored on the 2026-05-17 GH200 numbers in §4.

| Dimension | Verdict |
|-----------|---------|
| **Correctness on Manhattan (CRP CPU + GPU paths)** | **Strong.** Max abs error vs Dijkstra ≤ 1e-5 km on every cited check. |
| **Algorithmic win vs naive K× full-graph `batch_sssp`** | **Strong.** GPU CRP at 500×500 = 120 ms; raw `batch_sssp` for the same K on the same graph is orders of magnitude slower (raw SSSP at K=5000 on SF didn't finish in a 30-minute budget). |
| **One-time preprocess for CRP structure** | **Good** (~0.74 s on GH200 for METIS + overlay; customize + overlay APSP precompute add ~18 s, paid once per session). |
| **Warm GPU query latency** | **Strong.** 3.1 ms at K=10, 27.8 ms at K=100, 120 ms at K=500 on GH200 — 120–144× faster than CPU CRP on the same host (refreshed 2026-05-17 run). |
| **Cold first-query latency (GH200)** | **Shipped (P1).** Per-cell APSP precompute at `customize_gpu` time **plus** overlay B×B APSP precompute at `from_csr` / `refresh` time (cost: +1.07 s setup) collapse the first query to 28 ms, matching warm-query speed. 50.27× first-query speedup vs the legacy lazy path. |
| **Scale (5000×5000 on real Manhattan)** | **Shipped.** 741 ms for 25 M OD pairs, 33.7 M elem/s throughput, 98 % finite, correctness validated vs Dijkstra. First-of-kind real-graph 5000×5000 number. |
| **Traffic refresh (GPU)** | **Shipped.** `refresh_partial(strict=True)` (production default) is **~1.3 s on GH200 for a 1-cell localized incident, zero matrix error vs full rebuild** — 13× faster than `refresh()`. Approximate `strict=False` path hits 82–325 ms (53–211× speedup) but with up to ~50 % per-entry relative error — opt-in only for cache-warming. Source: `results/p1_p2_localized_apsp_gh200.json`. Worst-case global random churn still ~17 s but is not the realistic production model. |
| **Turn restrictions** | **Shipped.** OSM `type=restriction` relations parsed in `scripts/preprocess_osm.py`, stored in `.hilbert.bin` v3, applied via `geothrust/core/crp/edge_expand.py` when callers opt in with `expand_turns=True`. The whole CRP pipeline runs unchanged on the expanded graph. |
| **$/matrix vs Google list price** | **Very strong.** ~500,000× cheaper per element at the demoed K values. |
| **Parity with Google on latency / efficiency / polish** | **Approaching on latency**, **clearly winning on cost and live-update flexibility**. Not yet a drop-in replacement for SLA-bound production. |

**Bottom line:** On the **Manhattan runs archived 2026-05-17**, we are
**strong on correctness** (max abs error ≤ 1e-5 km vs Dijkstra on every
table), **strong on warm GPU latency** (3 ms at K=10 to 742 ms at K=5000,
120–144× faster than CPU CRP on the same host), **strong on scale**
(real-graph 5000×5000 in 741 ms, 33.7 M elem/s, first of kind), **strong on
cost** (~240,000–500,000× cheaper per element at list-price comparison),
and **shipping cold-path collapse** (P1: 50× first-query speedup, +1 s
setup cost), and **shipping partial overlay APSP** — on the realistic
localized-incident model (1–3 dirty cells), `refresh_partial(strict=True)`
gives **1.3 s end-to-end with zero matrix error**, 13× faster than
`refresh()`. Turn restrictions are extracted from OSM and respected
end-to-end. The remaining ceiling is the overlay B×B APSP rebuild itself
(~1.0 s for B=5443 on GH200) — the path to sub-500 ms zero-error refresh.
The product is past prototype and into "anchor-customer pilot" territory.

---

## 7. **5000×5000** matrix on Manhattan — published 2026-05-17

If **5000×5000** means **25 million OD elements** on the **~158k-node**
Manhattan CSR:

- **Google list-price** alone is **~$125,000** per full matrix call at $5/1k
  elements (before any enterprise discount).
- **GeoThrust on GH200**: **741.6 ms** query wall time, **33.7 M elem/s**
  throughput, **98.0 % finite**, correctness max abs error 5.03e-06 km vs
  Dijkstra (100 random pairs). One-time customize + overlay APSP
  precompute = ~17 s, paid once per session and amortized over many queries.
  Source: [`results/crp_manhattan_gpu_v3.json`](crp_manhattan_gpu_v3.json).
- GPU cost at $2.49/hr: **~$0.51** per 5000×5000 matrix — about **240,000×**
  cheaper than Google list price.

Caveat: chunked min-plus combine in `query.py` keeps GPU memory bounded.
Peak VRAM observed during the 5000×5000 cell was well under the 96 GB GH200
budget. The number above is the first published 5000×5000 measurement on a
real 158k-node graph — earlier 5000×5000 headlines were on synthetic
5,000-node graphs and are not comparable.

---

## 8. Where to reproduce

- Raw GH200 artifacts: [`crp_gpu_ab_gh200_v3.json`](crp_gpu_ab_gh200_v3.json), [`crp_manhattan_gpu_v3.json`](crp_manhattan_gpu_v3.json) + [`.md`](crp_manhattan_gpu_v3.md), [`p1_p2_validation_manhattan_gh200.json`](p1_p2_validation_manhattan_gh200.json)
- One-button rerun on a rented GH200: `bash scripts/run_gh200_full_validation.sh`
- Automated correctness scaffolding: `tests/test_crp_query.py` (METIS parametrized cases when `pymetis` is installed); `tests/test_crp_partial_customize.py` (P1/P2 invariants on tiny graphs)
- Product narrative and Google $ framing: [`docs/PITCH_LAST_MILE_DELIVERY.md`](../docs/PITCH_LAST_MILE_DELIVERY.md)

---

*Primary measurements are the GH200 JSON artifacts above; this document is the narrative synthesis around them.*
