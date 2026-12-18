# Grafana screenshots (monitoring evidence, Deliverable 3 sections 3.1 and 3.3)

Recorded on 18 Dec 2026 on the prototype cluster, PredictScale dashboard (`k8s/monitoring/dashboards`).
The time axis is wall-clock time. At 12x compression, 5 s of wall time is 1 simulated minute, so one wall
minute on these charts is 12 simulated minutes. The runs behind them are in `results/demo_runs/` (`surge_day_predictive/` for the last one; it is not part of the results matrix).

| File | Run | What it shows |
|---|---|---|
| `demo_predictive.png` | `demo_predictive` (Wednesday 09:30-10:45 simulated), the live-demo scenario | The forecast F_max (blue) rises about 1.4 wall minutes (about 17 simulated minutes) before demand (grey). The floor and ready pods go from 3 to 9 before the surge peaks at 10:00 simulated (about 09:59:50 on the axis). 0 of 51,263 requests failed, p95 58 ms. The short red mark at the start is the first cycle before any data, when the policy falls back by design. |
| `demo_reactive.png` | `demo_reactive`, same window and traffic, HPA alone | The forecaster is not used in this mode, so its panels read "Fallback" and a stale error; ignore them. Ready pods drop to 0 several times as pods fail their readiness probe, and the served rate has gaps. 9 pods are ready only at about 10:30 simulated. 6,987 of 51,263 requests failed (13.6 %), p95 5.3 s. This run started from 1 pod at 09:30, which is harsher than the surge-day matrix runs (start 09:00, 0.81 % failed). |
| `surge_day_predictive.png` | `predictive` (Wednesday 09:00-14:30 simulated), a repeat of the matrix scenario | The whole cycle (section 3.3). The floor starts rising at 09:29 simulated (about 10:21 on the axis) and pods are ready before the surge; the HPA adds a 10th pod above the floor at the peak; pods are released from about 13:16 simulated as demand falls, down to 5 at the end of the run (14:30). 0 of 243,908 requests failed, p95 44 ms. Two short fallbacks: the first cycle before any data, and 4 simulated minutes at 09:24-09:28 when the rolling error was just above the 25 % threshold (25.1-25.6 %) while its window was still filling. |
