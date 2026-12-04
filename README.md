# Bakery Display Replenishment Planner

Small bakery display replenishment and waste planning. This repository contains a runnable scaffold, plans and tickets. The app still needs to be built.

## Run locally

Use Python 3.12. Start the server from the repository root and open http://127.0.0.1:8853/ in Chrome.

    python -m bakery_display_replenishment_planner serve

In a second terminal run the smoke test.

    python -m unittest discover -s tests

The home page shows the current scaffold status and /health reports that the local server is up. Setup uses the Python standard library. The local browser page works offline.

## Program goal

Build an offline age-aware stock planner using exact demand probabilities and inventory transitions. Extend it to shared oven capacity, multiple products, demand revisions and reproducible policy comparisons.

**Score.** Count wrong first actions, exact expected costs and stock-accounting failures against an independent scenario tree. The target is zero.

| Phase | Content and finish line | Hours (rough) | Issue |
| --- | --- | ---: | --- |
| 1 | Find a replenishment plan with exact expected waste and shortage costs. Match the exact expected cost and first bake choice on 250 small scenario trees. In the one-day case bake two at expected cost three. | 81 | [#1](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/1) |
| 2 | Products with shared capacity. Sixty two-product fixtures match exhaustive policy costs. | 90 | [#9](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/9) |
| 3 | Hourly demand windows. Seventy short window histories preserve stock and timing. | 87 | [#10](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/10) |
| 4 | Lead times and stock transfers. Fifty coupled-state cases match an independent tree. | 89 | [#11](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/11) |
| 5 | Versioned demand comparisons. One hundred changes reproduce all first-action deltas. | 86 | [#12](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/12) |
| 6 | Seasonal scenario bundles. Thirty local reports replay all order and waste totals. | 91 | [#13](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/13) |

Phase 1 is estimated at 81 engineer hours. The full program is estimated at 524 hours.

Read the [phase 1 plan](docs/PROJECT-PLAN.md), [architecture](docs/architecture.md) and [program issue](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/8). In an offline copy, use tickets/README.md to find the exported issues.

## Licence

MIT. See [LICENSE](LICENSE).
