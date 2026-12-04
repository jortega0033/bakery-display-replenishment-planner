# Bakery Display Replenishment Planner

Small bakery display replenishment and waste planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8853/ in Chrome.

    python -m bakery_display_replenishment_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline multi-product policy solver that uses an exact stock-age and lead-time state, shared oven capacity and checked pruning. Extend it to more products, demand revisions and comparisons.

**Score.** Count wrong expected costs, first bake vectors and invalid inventory transitions against independent checks. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Solve exact multi-product replenishment under a shared oven cap. Match exact cost and first bake on 60 independent small multi-product scenario trees. Keep the one-day bake-two and cost-three fixture as a base check. | 114 | [#1](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/1) |
| 2 | More products and shared resources. Sixty wider fixtures match exact results under independent oven and tray constraints. | 90 | [#9](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/9) |
| 3 | Hourly demand windows. Seventy short window histories preserve stock and timing. | 87 | [#10](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/10) |
| 4 | Stock transfers between counters. Fifty linked-counter cases match an independent scenario tree. | 89 | [#11](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/11) |
| 5 | Versioned demand comparisons. One hundred changes reproduce all first-action deltas. | 86 | [#12](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/12) |
| 6 | Seasonal scenario bundles. Thirty local reports replay all order and waste totals. | 91 | [#13](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/13) |

Phase 1 is estimated at 114 engineer hours. The full program is estimated at 557 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
