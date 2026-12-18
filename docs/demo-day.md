# Demo day: step-by-step guide

Everything runs on Ali's laptop. Times below are **real (wall-clock)** unless they say "simulated".
In the demo, 5 real seconds = 1 simulated minute (12x).

All commands are run from the repository folder:

```bash
cd "/Users/aliabdullah/Documents/Cloud Computing/Project/Cloud_Computing_Project"
```

## The day before (10 minutes)

1. Charge the laptop fully and pack the charger.
2. `git pull` (gets the final version, tag `d3-final`).
3. Do one full rehearsal with the slides (`docs/slides/PredictScale_demo.pptx`; presenter for each slide is in its notes).

## 30 minutes before the session

Plug the laptop in. Open two Terminal windows (Terminal 1 for the run, Terminal 2 for live `kubectl`), both in the
repository folder.

| Step | Command (Terminal 1) | Wait | What you should see |
|---|---|---|---|
| 1. Stop the laptop sleeping | `sudo pmset -a disablesleep 1` | - | asks for your Mac password |
| 2. Start Docker | `colima start` | 30-60 s | ends with `done` (if it says it is already running, fine) |
| 3. Check the cluster | `kubectl get nodes` | up to 3 min after a restart | 3 nodes, all `Ready` |
| 4. Check every pod | `kubectl get pods -A \| grep -v Running` | repeat until clean | only the header line |
| 5. Check metrics | `kubectl top nodes` | up to 1 min | 3 lines with CPU and memory (an error means wait and retry) |
| 6. Dashboard | `kubectl apply -k k8s/monitoring/dashboards` | 1 min for Grafana to load it | `configmap/predictscale-dashboard unchanged` (or `created`) |
| 7. Tests | `.venv/bin/python -m pytest -q tests` | 5 s | `74 passed` |
| 8. Warm-up run | `.venv/bin/python -m experiments.run demo_predictive --out /tmp/warmup` | about 8 min | last line `{"p95_ms": ..., "errors": 0, ...}` |

Step 8 is a full dress rehearsal of the live part. If it shows `errors: 0` you are ready.

Then open, and leave open:

* **Grafana**: http://localhost:30300/d/predictscale, log in `admin` / `predictscale`. Top right: time range
  **Last 15 minutes**, refresh **5s**.
* **The slides** (PowerPoint, presenter view).
* **A Finder or editor window** on the repository, for the result files (table at the end).

## During the session (about 20 minutes)

### Slides 1-3: problem and architecture (Ali, 4 min)
Talk through the slides. Optionally, in Terminal 2, show what is deployed:
```bash
kubectl get deploy,svc,hpa -A | grep -E "demo|predictscale|monitoring"
```

### Slide 4: live demo (Ali, about 8 min)
Start the run in **Terminal 1**:
```bash
.venv/bin/python -m experiments.run demo_predictive --out /tmp/demo
```
Switch to Grafana. What happens, by real time after you press Enter:

| Real time | Simulated | What to point at in Grafana |
|---|---|---|
| 0:00-1:00 | - | Setup: the runner resets the cluster (pods scale, control plane starts, agent starts). Nothing to show yet. |
| about 1:00 | 09:30 | Traffic starts: "Demand and forecast" shows about 50 req/s; "Ready pods" = 3. |
| about 1:50-2:40 | 09:40-09:50 | **Key moment.** The blue forecast line rises while grey demand is still flat; in "Pods and floor" the floor and ready pods step from 3 up to 9. |
| about 2:50 | 09:52 | In Terminal 2: `kubectl -n predictscale logs deploy/agent --tail=5` shows `set_floor` events (agent writing minReplicas). |
| about 3:00-3:30 | 09:54-10:00 | **The surge.** Demand jumps from 50 to 180 req/s. Pods are already ready; "p95 handler time" stays well under 300 ms. |
| 3:30-7:15 | 10:00-10:45 | Demand stays at about 180 req/s on 9 pods. Use this time to take questions. |
| about 7:30 | - | Terminal 1 prints `[demo_predictive rep1] 75 sim-min = 6.2 wall-min` and then `{"p95_ms": ..., "errors": 0, ...}`: **0 failed requests**. |

Optional, only if there is time (another 8 minutes): the same surge with the reactive HPA alone,
`.venv/bin/python -m experiments.run demo_reactive --out /tmp/demo`. Ready pods drop and requests fail. It is
quicker to show the recorded screenshot `results/screenshots/demo_reactive.png`.

### Slides 5-9: results, elasticity, operations, cost (Omer, 8 min)
Talk through the slides. If asked for the raw evidence, open the files in the table below.
For the software-update scenario you can also do it live (about 2 minutes, Terminal 2):
```bash
kubectl -n demo set image deploy/webapp app=predictscale/app:0.3    # start the update
kubectl -n demo rollout status deploy/webapp                         # wait about 25 s: "successfully rolled out"
curl localhost:30080/version                                          # {"version":"0.3"}
kubectl -n demo rollout undo deploy/webapp                            # roll back
kubectl -n demo rollout status deploy/webapp                         # about 25 s; version 0.2 has no /version (404)
```

### Slides 10-12: design differences, forecasting, limits (Musa, 4 min)
Then questions: answers with sources are in `docs/qa.md`.

## Where the results are

| What | File |
|---|---|
| Surge day: fixed vs reactive vs tuned reactive vs predictive | `results/summary.md`, `README.md` (table at the top) |
| Low / Normal / Peak table (section 3.3) | `results/levels_table.md`, write-up `docs/elasticity.md` |
| Resources and cost of each component (section 3.2) | `results/platform_usage.md`, `docs/resources.md` |
| Operational scenarios (section 3.4) | `results/ops/` (one folder per scenario), write-up `docs/operations.md` |
| Economics (section 3.5) | `docs/economics.md` |
| Figures | `results/figures/` (`fig_surge_day.png`, `fig_elasticity.png`, `fig_spike.png`, ...) |
| Grafana screenshots | `results/screenshots/` (captions in its `README.md`) |
| Every run's raw data | `results/runs/<scenario>_rep<N>/` (`timeseries.csv`, `meta.json`, logs) |
| Today's live run | `/tmp/demo/demo_predictive_rep1/` (`meta.json` has the totals) |
| Likely questions | `docs/qa.md` |

## If something goes wrong

| Problem | What to do |
|---|---|
| `kubectl` says connection refused | `colima start`, wait about 3 minutes, then steps 3-5 above. |
| Grafana says "Dashboard not found" | `kubectl apply -k k8s/monitoring/dashboards`, wait 1 minute, reload. |
| Grafana panels empty | Time range must be "Last 15 minutes"; the run may still be in its first minute of setup. |
| The run prints an error or hangs for more than 2 minutes before traffic | Press Ctrl+C, run the same command again. If it fails twice, show `results/screenshots/demo_predictive.png` and slide 5 instead. |
| App not answering | `kubectl -n demo rollout restart deploy/webapp`, wait 30 s. |
| Anything else | Do not rebuild the cluster during the session. Use the recorded evidence: screenshots, figures, tables. |

## After the session

```bash
sudo pmset -a disablesleep 0     # normal sleep again
colima stop                      # optional: frees memory; the cluster comes back with "colima start"
```
