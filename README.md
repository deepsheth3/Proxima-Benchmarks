# Proxima — Benchmarks & Results

GPU-accelerated driving-time matrices on real OSM road graphs.

This repository contains the raw benchmark data, charts, and engineering writeups
for the **Proxima** routing engine.

> **Engine source is in a separate private repository.**
> Available as a read-only collaborator on request — open an issue or email
> `deepsheth3@gmail.com` if you'd like access for technical due diligence.

---

## Headline numbers

### Driving-time matrix throughput

![Driving-time matrix throughput — Manhattan on GH200](results/charts/chart_matrix.png)

| Matrix size | OD pairs | Wall time | Throughput | Validated |
|---|---|---|---|---|
| 100 × 100 | 10,000 | 27.5 ms | 0.36 M elem/s | ✓ |
| 1,000 × 1,000 | 1,000,000 | 211 ms | 4.73 M elem/s | ✓ |
| **5,000 × 5,000** | **25,000,000** | **742 ms** | **33.7 M elem/s** | ✓ |

Max abs error vs full Dijkstra: **5 × 10⁻⁶ km** (sub-millimeter, well below GPS precision).
Full table and methodology: [`results/crp_manhattan_gpu_v3.md`](results/crp_manhattan_gpu_v3.md).

### Traffic-update acknowledgment latency

![Ack latency — NYC 5-boro on GH200](results/charts/chart_latency.png)

| Metric | Value | Source |
|---|---|---|
| Graph | NYC 5-borough OSM, 616,031 intersections, turn restrictions enabled | — |
| Hardware | NVIDIA GH200 (Lambda Cloud) | — |
| **p50 ack latency** | **30.3 ms** | [raw](results/raw/stale_refresh_nyc_5boro_gh200.json) |
| **p95 ack latency** | **36.8 ms** | [raw](results/raw/stale_refresh_nyc_5boro_gh200.json) |
| Background full-APSP rebuild | 43.5 s on a dedicated CUDA stream | [raw](results/raw/stale_refresh_nyc_5boro_gh200.json) |
| Post-rebuild 50 × 50 query | 21 ms | [raw](results/raw/stale_refresh_nyc_5boro_gh200.json) |

The architectural insight: weight updates ack on the default stream in ~30 ms via a
**partial customization** of only the affected cells, while a **full all-pairs-shortest-paths
rebuild** runs in the background on a second CUDA stream. Live queries never block.

### Partial-overlay APSP — refresh on traffic change

![Partial-overlay speedup vs full refresh](results/charts/chart_speedup.png)

| Metric | Value | Source |
|---|---|---|
| Graph | Manhattan OSM, 158,628 intersections, 318 cells | — |
| Full re-customization (all 318 cells) | 17.4 s | [raw](results/raw/p1_p2_localized_apsp_gh200.json) |
| **Strict partial overlay (only dirty cells)** | **1.3 s** | [raw](results/raw/p1_p2_localized_apsp_gh200.json) |
| **Speedup** | **13.2× faster, exact** | — |
| Max abs error vs full Dijkstra | **0.0 km** across all 9 perturbations | [raw](results/raw/p1_p2_localized_apsp_gh200.json) |

The "strict" mode returns the **same** boundary distances as a full re-customization —
verified pair-by-pair against ground truth. This is the defensible number to cite.

---

## How it works (at a glance)

- **Custom Triton min-plus kernel** — the algebraic primitive that maps shortest-path search onto a GPU. Tensor cores can't run it (they're hardwired to the (+, ×) semiring; shortest paths need (min, +)), so the kernel lives on the standard cores with aggressive tiling and autotuning.
- **CRP partition + partial-overlay APSP** — the road graph is partitioned with METIS; overlays are computed per cell; traffic updates only re-customize the affected overlays.
- **Stale-then-refresh** — weight updates ack on the default CUDA stream in ~30 ms; the full APSP rebuild runs concurrently on a second stream so live queries never block.
- **Real OSM** — turn restrictions enabled, real road networks, validated against full Dijkstra to 5 × 10⁻⁶ km absolute error.

---

## What's in this repo

| Path | Contents |
|---|---|
| `results/charts/` | PNG visualisations of the headline numbers |
| `results/raw/` | Raw benchmark JSON output, one file per measurement run |
| `results/CLIENT_RESULTS.md` | CPU vs GPU A/B, scale-rung warm-batch grid up to 5000 × 5000 |
| `results/MANHATTAN_CRP_ENGINEERING_AND_RESULTS.md` | Engineering deep-dive, partition structure, error analysis |
| `results/crp_manhattan_gpu_v3.md` | Full K×M sweep — preprocess, customize, query, throughput, finite fraction |
| `docs/SLO_DEFINITION.md` | Production SLO targets and Prometheus alert expressions |

## What's **not** in this repo

- **Engine source code** — kept in a separate private repository. Read-only collaborator access available on request for technical due diligence.
- **Graph binaries** — `data/*.hilbert.bin` files are derived from OpenStreetMap and not redistributed here.
- **Benchmark harness scripts** — kept in the private engine repo. Methodology is described in the markdown writeups; raw JSON outputs are sufficient to verify the headline numbers.

---

## Methodology & reproducibility caveats

- All benchmarks measured on **one Lambda Cloud GH200 instance** (480 GB version for Manhattan; 120 GB for NYC 5-boro).
- The GH200 instances used have since been torn down — re-running on demand requires renting a new GPU.
- The OSRM head-to-head comparison on identical hardware is on the roadmap.
- Numbers are point-in-time. Measurement dates are annotated in each writeup.

---

## Stack

Python, Triton, PyTorch, FastAPI. Single-engineer project.

## Contact

Deep Sheth — `deepsheth3@gmail.com`
