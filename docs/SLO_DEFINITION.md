# GeoThrust / Proxima — SLO Definition

## Availability

`geothrust_graph_loaded == 1` for ≥ 99.9% of any 30-minute window.

Alert expression:
```promql
avg_over_time(geothrust_graph_loaded[30m]) < 0.999
```

## Latency

| Endpoint | SLO |
|---|---|
| `POST /v1/distance-matrix` | P99 < 100ms |
| `PATCH /v1/weights` | P95 < 100ms (customize_partial) |

PromQL:
```promql
# Distance-matrix P99
histogram_quantile(0.99,
  sum(rate(geothrust_request_latency_ms_bucket{endpoint="/v1/distance-matrix"}[5m])) by (le)
) < 100

# Weight-update P95 (customize_partial only — APSP rebuild is not SLO-bound)
histogram_quantile(0.95,
  sum(rate(geothrust_refresh_latency_ms_bucket{method="customize_partial"}[5m])) by (le)
) < 100
```

## Freshness (weight update acknowledgement)

`P95(geothrust_refresh_latency_ms{method="customize_partial"}) < 100ms`

Background APSP rebuild is **not** SLO-bound. Expected rebuild time: ~43s on NYC 5-boro scale (615K nodes). Queries during the rebuild window return the previous APSP matrix (`apsp_status: stale`).

## Error budget

```promql
# Error rate over any 30-minute window
rate(geothrust_requests_total{status_code=~"5.."}[30m])
/ rate(geothrust_requests_total[30m])
```

Budget: error rate < 0.1% (`< 0.001`).

Alert:
```promql
(
  rate(geothrust_requests_total{status_code=~"5.."}[30m])
  / rate(geothrust_requests_total[30m])
) > 0.001
```

## Notes

- Single-worker deployment only. `_apsp_lock` is not safe across processes. Do not run multiple uvicorn workers.
- APSP rebuild is a background operation. The SLO for `/v1/weights` measures customize_partial latency only.
- If `apsp_status` stays `stale` for > 10 minutes after a weight update, investigate the rebuild thread.
