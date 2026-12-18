# Questions to expect in the live demonstration

Short answers to the questions an examiner is likely to ask, each with the file that backs it up. Numbers are
means over the repeated runs unless stated. Simulated times run at 12x: 5 s of wall time is 1 simulated minute.

## The system (section 3.1)

**1. What does PredictScale do, in one sentence?**
It forecasts the request rate 15 minutes ahead and raises the Kubernetes HPA's `minReplicas` before a predictable
surge, while the ordinary CPU-based HPA keeps scaling above that floor. (`docs/architecture.md`)

**2. Which component talks to which?**
Prometheus scrapes the app's request counter. The agent, inside the customer's cluster, reads the rate from Prometheus
and sends it to the control plane. The control plane forecasts, applies the policy and returns a recommended floor
with a 2-minute expiry. The agent writes that floor to the HPA. Grafana shows all of it. (`docs/architecture.md`,
`k8s/predictscale.yaml`)

**3. Where is data stored and processed?**
Metrics in Prometheus (in-cluster, no persistence in the prototype). Forecast state in the control plane's memory.
Run results as CSV and JSON under `results/`. The Assignment 2 design keeps control-plane state in RDS; the prototype
does not, which is why a restarted control plane must be re-initialised. (`docs/architecture.md`, `docs/operations.md`)

**4. How does the prototype differ from the Assignment 2 design?**
Local kind cluster instead of AWS, in-memory state instead of RDS, a plain Python agent instead of a kopf operator,
SARIMA only offline, 180 req/s peak instead of 6,000, and 12x time compression. The scaling logic is the same.
(`docs/architecture.md`, slide 10)

**5. Why a laptop and not AWS?**
Cost and repeatability: 29 recorded runs of up to 30 minutes each, plus the operational scenarios, with the same cluster every time. All costs are priced as
an AWS deployment with Assignment 2's list prices: the prototype as EKS with 2 m5.large workers is $0.292/h,
$213.16/month. (`docs/resources.md`)

## Resources and elasticity (sections 3.2 and 3.3)

**6. What resources does PredictScale itself use?**
Agent: 6.6m CPU and 56.6 MiB on average (about $0.48/month of a node). Control plane: 8.1m CPU and 140.6 MiB on
average, 195.7 MiB at most. (`results/platform_usage.md`, `python -m analysis.cost`)

**7. Is scaling automatic? How are resources released?**
Yes, nobody changes the pod count by hand. Pods went 1 / 3 / 8-9 at Low / Normal / Peak with 0 failed requests.
Release is automatic but slow on purpose: a 15 simulated-minute cooldown on the floor, then the HPA's scale-down
window. (`results/levels_table.md`, `docs/elasticity.md`)

**8. What is the bottleneck?**
CPU per pod. One pod serves about 35 req/s within the 300 ms target. Memory stayed at 17 % of the limit at every
level. The HPA maximum of 14 pods caps the system at about 490 req/s. (`docs/calibration.md`, `docs/elasticity.md`)

**9. Why does the cost per million requests fall as demand rises?**
One pod is the minimum, so at Low demand it is mostly idle: $0.45 per million requests at Low, $0.16 at Peak, for the
Assignment 2 workload priced on AWS. (`results/levels_table.md`)

**10. Your time is compressed 12x. Does that bias the result?**
Yes, in favour of predictive. Kubernetes control loops (HPA sync, pod start-up, probes) run in real time, so the
reactive HPA looks 12x slower relative to demand than it would on a real cluster. We say this in the README
limitations. (`docs/architecture.md`, `README.md`)

## Results

**11. Did predictive save money, as Assignment 2 claimed?**
No. It used 9.7 % more pod-hours than the 50 % HPA (42.4 against 38.6) and costs 8.6 % more per month. The design
estimated 24 % fewer pod-hours and a 9.9 % saving. What it bought was reliability: 0 failed requests against 0.81 %,
p95 123 ms against 304 ms. (`docs/results.md`, `docs/economics.md`)

**12. Couldn't you just tune the HPA instead?**
We tried: at a 30 % CPU target the HPA also had 0 failures and a lower p95 (64 ms), but it used 64.4 pod-hours,
52 % more than predictive, and costs $1,084 against $785 a month (27.6 % more). For the same reliability, predictive
is cheaper. (`docs/results.md`, `docs/economics.md`)

**13. What happens with a surge the forecast did not see?**
Both policies fail: 7.4 % of requests failed with predictive (4 runs) and 17.2 % with reactive (2 runs). We do not
claim the forecast caused the difference: the forecast fell during the burst and the HPA reacted first. (`README.md`,
`docs/results.md`)

**14. Why do ready pods drop to 0 under overload?**
The readiness probe checks every second and fails after 3 misses, so overloaded pods are all taken out of service
within seconds; liveness restarts follow 20-30 s later. All 5 burst runs that recorded restarts show this order. A
longer probe timeout is the cheap fix. (`k8s/app.yaml`, `README.md`)

**15. Which forecasting model do you use, and does it work on real traffic?**
Seasonal-naive (last week again, adjusted to the current level): 4.3 % error in cross-validation. Daily
Holt-Winters over-forecasts the surge 3.1-4.6x because its fitted daily shape never updates, but live selection still
picked it 15-46 % of the time at Low and Normal demand. On the real NASA-HTTP log (1995) our weekly forecast was worse
than "the last 15 minutes continue" (24.3 % vs 17.6 % F_max error in July), so the synthetic results are a best case.
(`docs/forecasting.md`, `docs/nasa-trace.md`, `docs/elasticity.md`)

**16. You found a flaw in the fallback. Did the fix work?**
No. Holding the floor while demand is above the forecast gave 9.7 % failed requests in the burst (2 runs) against
7.4 % for the default policy, one run better and one worse. On the surge day (1 run) 2 of 243,908 requests failed and
p95 was above 300 ms for 10 simulated minutes at the onset. We kept the default policy. (`docs/results.md`)

## Operations (section 3.4)

**17. Which operational scenarios did you run?**
Three, under 70 req/s of live traffic: a rolling update of the app from 0.2 to 0.3 and a rollback (2 of 16,705
requests failed, about 24 s each way), a control-plane restart (0 failed; the floor expires and the HPA keeps
scaling), and a node drain (1 failed, all 6 pods ready again in 13.5 s). (`docs/operations.md`, `results/ops/`)

**18. Is the control plane a single point of failure?**
No for availability, yes for the benefit. If it disappears, the agent's floor expires within 2 simulated minutes and
the HPA scales alone: when we killed it before the surge, about 1 % of requests failed, like reactive.
(`docs/operations.md`, `docs/results.md`)

**19. What are the security implications?**
The agent's service account can only `get`, `list` and `patch` HPAs and read deployments, and only in the app's
namespace (`demo`). The control plane is a ClusterIP service with no external port. In the prototype the agent and
control plane talk over plain HTTP inside the cluster; the Assignment 2 design requires TLS 1.2+, mutual TLS for
agents and outbound-only HTTPS from the customer cluster (NFR in Assignment 2). (`k8s/predictscale.yaml`,
`docs/reference/assignment2_extracts.txt`)

## Economics (section 3.5)

**20. Does the business still work?**
Break-even is still 33 customers, recomputed from Assignment 2 inputs (not measured). The $23,980 initial investment
(Assignment 2, table 19) pays back in about 28 months at 60 customers. Predictive uses 20,207 of the 21,900 pod-hours
in the Pro plan (92 %). (`docs/economics.md`, `docs/reference/assignment2_extracts.txt`)

**21. Who should buy it?**
Customers with predictable surges who today keep a fixed reserve: predictive costs $2,302 a month (74.6 %) less than
that reserve, with the same 0 failures. (`docs/economics.md`)

## What next, and if the demo fails

**22. What would you do next?**
Remove Holt-Winters from live selection, lengthen the readiness probe timeout, keep control-plane state outside the
pod, and run on real traffic with a repeating surge. (`docs/results.md`, `docs/architecture.md`)

**23. If the live demo fails?**
Show the recorded evidence: `results/screenshots/` (Grafana during a recorded demo and a full surge day),
`results/figures/fig_surge_day.png` and `results/levels_table.md`. A laptop restart is recovered with `colima start`
in about 3 minutes (`docs/demo.md`, "If something breaks").
