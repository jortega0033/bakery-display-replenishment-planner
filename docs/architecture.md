# Architecture

Use state (day, ordered stock-age queues, pending arrivals by product and due day). Enumerate nonnegative bake starts whose summed oven use fits the day. A lead time of zero arrives before that day's sales. Later starts enter the pipeline and arrive before sales on the due day. Avoid starts due after the horizon. For each entered joint demand outcome consume oldest first, count shortage, then age and discard. Account for each product and queue independently. Dispose of remaining shelf stock at the end of the last day. The engine and independent reference read the same input shapes. Keep their calculations separate. The browser uses the saved revision for inspection and export.

| Path | Ticket | Phase | Responsibility |
| --- | --- | ---: | --- |
| `bakery_display_replenishment_planner/scenario.py` | #2 BR-01 | 1 | Define stock ages and validate transitions. |
| `bakery_display_replenishment_planner/inventory.py` | #2 BR-01 | 1 | Define stock ages and validate transitions. |
| `bakery_display_replenishment_planner/oracle.py` | #3 BR-02 | 1 | Build the independent scenario tree. |
| `bakery_display_replenishment_planner/policy.py` | #4 BR-03 | 1 | Solve one product exactly. |
| `bakery_display_replenishment_planner/joint.py` | #5 BR-04 | 1 | Encode and solve the shared-capacity state. |
| `bakery_display_replenishment_planner/pruning.py` | #6 BR-05 | 1 | Add lead times, pruning and benchmark. |
| `bakery_display_replenishment_planner/benchmark.py` | #6 BR-05 | 1 | Add lead times, pruning and benchmark. |
| `bakery_display_replenishment_planner/browser.py` | #7 BR-06 | 1 | Build the offline planner and export. |
| `bakery_display_replenishment_planner/verification.py` | #7 BR-06 | 1 | Build the offline planner and export. |

The scaffold entry point starts a loopback server and serves its static page. The planned modules name their implementation tickets. See the [phase 1 plan](PROJECT-PLAN.md) for the engine contracts and fixture values.
