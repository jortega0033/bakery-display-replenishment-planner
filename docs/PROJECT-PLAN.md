# Bakery Display Replenishment Planner

Phase 1 of [the program](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/8). This is a specification for the implementation tickets. The local scaffold is available now.

## Product requirements

| User need | First-release behavior | Evidence |
| --- | --- | --- |
| Plan the next bake | Use uncertain demand and leftover stock in the calculation | The example chooses two units |
| See why more stock costs money | Show shortage, waste and future outcomes separately | Baking one gives seven halves in expected cost |
| Compare saved scenarios | Keep exact inputs and a result trace | Restart and export the same plan |

## Technical design

### Runtime and boundaries

Python 3.12 standard library serves local HTML and JavaScript to Chrome on 127.0.0.1. The engine is a pure Python library used by the local HTTP adapter and the verification entry point. SQLite stores immutable input revisions and saved results. Export includes the input revision and exact output.

Phase 1 uses one product, up to five days, three stock-age buckets and a daily cap of 20 units. Demand and carry limits are entered scenario values.

### Core method

1. A state has remaining day and whole-unit stock by age. For each bake amount within capacity, add fresh stock, satisfy each demand outcome by taking oldest units first, count shortage, then age and discard stock according to the scenario. On the final day charge disposal for remaining stock.
2. Use exact rational demand probabilities with sum one per day. Minimize production cost plus expected shortage, waste and next-state costs. Memoize by day and age tuple. Break ties with the smaller bake amount.
3. Keep a trace of every immediate cost and successor for the selected action. Check conservation for each transition and compare against an independent brute-force policy tree on small plans.

### Data contracts

- Scenario holds daily demand values and rational probabilities, bake cap, initial stock by age and whole costs. State has day and ordered age counts.
- Plan result includes action, exact expected cost, outcome rows and the input revision.

### Local workflow and failure boundaries

Open the one-day bakery example, compare the three costs, change the demand chances and save the new plan. Report validation as a field or operation error with a stable code. Validate an entire proposed write before publishing it. Use one transaction for related rows. Check a revision identifier on edits that replace a saved plan, configuration or run. Bound request size and require same-origin writes. Serve static assets from a fixed list. Export a reproduction input and the result using stable ordering.

## Verification fixtures

These are expected results for the future engine. The tests will keep the expected outputs independent of its implementation.

1. One day, demand zero or two with equal chance, production one per unit, shortage four and disposal one. Baking zero costs four in expectation. Baking one costs seven halves. Baking two costs three, the optimum.
2. With one old unit and one fresh unit and demand one, use the old unit. Only the fresh unit carries forward when its declared age allows it.
3. Demand exceeding total stock records the exact shortage and leaves zero stock.

Match the exact expected cost and first bake choice on 250 small scenario trees. In the one-day case bake two at expected cost three.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/1) lists the finish line. Estimated effort is 81 engineer hours.

1. Match the exact expected cost and first bake choice on 250 small scenario trees. In the one-day case bake two at expected cost three.
2. Check all stock movements, oldest-first use and disposal independently. A duplicated stock unit fails validation.
3. In offline Chrome, compare two demand plans, inspect the cost of each bake choice, save and reopen the selected run and export it.
4. Run `python -m unittest discover -s tests` successfully on Linux and Windows with Python 3.12. Record the fixture totals and offline Chrome observations for the same revision.

| Order | Ticket | Depends on | Estimated hours |
| ---: | --- | --- | ---: |
| 1 | #2 BR-01 Define stock ages and demand inputs | The current scaffold | 13 |
| 2 | #3 BR-02 Build oldest-first stock transitions | #2 BR-01 | 13 |
| 3 | #4 BR-03 Solve exact replenishment decisions | #3 BR-02 | 16 |
| 4 | #5 BR-04 Compare with a separate demand tree | #2 BR-01 | 13 |
| 5 | #6 BR-05 Build the bake and waste comparison screens | #4 BR-03 | 13 |
| 6 | #7 BR-06 Connect offline policy replay and exports | #5 BR-04, #6 BR-05 | 13 |

Freeze inputs in BR-01. The engine follows BR-02 and BR-03. Reference work in BR-04 can start after the input format is fixed. The browser and verification tickets bring the results together.
