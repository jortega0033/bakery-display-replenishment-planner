# Architecture

Chrome calls the local HTTP adapter. The adapter serves a fixed set of browser files and translates requests into typed engine calls. The engine accepts plain values. Database transactions belong to the persistence layer. Tests and the future CLI call the same engine directly.

| Path | Ticket | Responsibility |
| --- | --- | --- |
| `bakery_display_replenishment_planner/server.py` | BR-01 | Loopback entry point and static resource allowlist. |
| `bakery_display_replenishment_planner/scenario.py` | BR-01 | Define stock ages and demand inputs. |
| `bakery_display_replenishment_planner/inventory.py` | BR-02 | Build oldest-first stock transitions. |
| `bakery_display_replenishment_planner/policy.py` | BR-03 | Solve exact replenishment decisions. |
| `bakery_display_replenishment_planner/oracle.py` | BR-04 | Compare with a separate demand tree. |
| `bakery_display_replenishment_planner/browser.py` | BR-05 | Build the bake and waste comparison screens. |
| `bakery_display_replenishment_planner/verification.py` | BR-06 | Connect offline policy replay and exports. |

The input module freezes data shapes used by the engine. Tests compute expected results independently. The server calls the engine and uses the same saved revision for inspection and export.

The current entry point starts the server and serves the scaffold page. Each planned module names its implementation ticket. See the [phase 1 plan](PROJECT-PLAN.md) for payload fields and hand-worked cases.
