# Bakery Display Replenishment Planner

Phase 1 of [the program](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/8). The engine is planned. The runnable scaffold is available now.

## Product requirements

| User story | First-release behavior | Evidence |
| --- | --- | --- |
| As a bakery owner, I want to fit all products into the same oven | Find one exact first bake vector under the shared cap and the lead-time rules | The 60 reference cases agree on cost and first bake choice |
| As a bakery owner, I want to see why stock will be used or lost | Show consumption, expiry, shortage and pipeline arrivals by product and day | A duplicated unit fails the accounting check |
| As a bakery owner, I want to look at a saved plan during the day | Reopen the same scenario and compare its first choices and exact costs | The offline Chrome export agrees with the checked run |

## Technical design

### Runtime and boundaries

Use Python 3.12 and the standard library. The local browser scaffold runs on 127.0.0.1. SQLite stores immutable scenario revisions and exact saved results.

Phase 1 supports three products, a 14-day horizon, up to three age buckets and a lead time of zero to two days per product. The shared oven budget and joint demand cases are entered scenario values.

### Core method

1. Use state (day, ordered stock-age queues, pending arrivals by product and due day). Enumerate nonnegative bake starts whose summed oven use fits the day. A lead time of zero arrives before that day's sales. Later starts enter the pipeline and arrive before sales on the due day. Avoid starts due after the horizon. For each entered joint demand outcome consume oldest first, count shortage, then age and discard. Account for each product and queue independently. Dispose of remaining shelf stock at the end of the last day.
2. Use rational probabilities summing to one per day. Minimize production cost plus expected shortage, waste and next-state costs by backward induction. The single-product solver establishes the recurrence before sharing oven time. The joint solver packs a deterministic tuple key, memoizes exact fractions and uses the lexicographically smallest bake vector in original product-key order on a tie.
3. Canonicalize permutations only among products with identical age, cost, lead-time and oven rules whose joint demand laws are invariant under the same permutation on every day. Recompute the first-action tie in original product order. Prune actions with the same outcome-to-successor signature when they have strictly higher expected immediate cost, or give the tie to the smaller original vector. Use a nonnegative remaining-cost bound and keep branches that can tie. Compare exact results with optimizations disabled.
4. Write an independent scenario tree in tests using explicit arrays and direct recursion. It must not import the solver, compressed keys or pruning. Validate each transition using initial, started, arrived, served, expired and remaining counts. Seed any generated small-case inputs and print the first differing trace.

### Data contracts

- Scenario has named products, per-product costs, oven minutes per unit, entered shelf lives, lead times and integer initial age buckets. Each day supplies a finite joint vector distribution.
- State includes day, shelf counts and future arrivals. Result has exact fraction cost, ordered first bake vector, inventory/tradeoff traces and a complete or unfinished status.

### Benchmark case

Use the pinned BR-Large case with three products, 14 days and four oven units per day. Starts consume one unit each. Initial stock is zero. Limit each product to two starts per day. Shelf lives are two days and lead times are 0, 0 and 1. Production, shortage and disposal costs are 1, 4 and 1 per unit. Each day has joint outcomes (1,1,1) and (0,0,2) with probability one half each. Record the CPU, Python version, visited states, exact cost and first vector. Phase 1 targets a complete run within 120 seconds on the recorded CPU. A timeout is an unfinished result.

### Local workflow and failure boundaries

Run the single and joint solvers through a local CLI on pinned cases. Phase 1 adds a thin Chrome view for comparing first actions and cost traces. Save the input revision and exact result, restart and export the same result.

## Verification fixtures

These are expected results for the future engine. Keep the fixture expectations independent of production code.

1. One product, one day. Demand zero or two with equal chance, production one per unit, shortage four and disposal one. Bake zero costs four, one costs seven halves and two costs three.
2. One old and one fresh unit with demand one uses the old unit. A lead-one bake on day zero arrives on day one and cannot fulfill day-zero demand.
3. Two products with certain demand one each, shared oven cap one, unit bake cost one, shortage costs four and two, and no stock. Bake the first product. Total cost is three.
4. A trace that counts a carried or arriving unit twice fails the independent conservation check.

## Phase 1 epic

[Issue #1](https://github.com/jortega0033/bakery-display-replenishment-planner/issues/1) lists the finish line. Estimated effort is 114 engineer hours.

1. Match exact cost and first bake on 60 independent small multi-product scenario trees. Keep the one-day bake-two and cost-three fixture as a base check.
2. An independent inventory validator rejects a duplicated unit. Check oldest-first use and lead-time arrivals. Optimized and unpruned runs give the same cost and first vector on all 60 cases.
3. Complete BR-Large with three products and 14 days within 120 seconds on the recorded CPU and retain the exact result.
4. In offline Chrome, compare bake choices, save and reopen the same run and export its exact cost and inventory trace. Run the Python suite on Linux and Windows.

| Ticket | Work | Prerequisites | Estimated hours |
| --- | --- | --- | ---: |
| #2 BR-01 | Define stock ages and validate transitions | Current scaffold | 19 |
| #3 BR-02 | Build the independent scenario tree | #2 | 20 |
| #4 BR-03 | Solve one product exactly | #2, #3 | 17 |
| #5 BR-04 | Encode and solve the shared-capacity state | #4 | 21 |
| #6 BR-05 | Add lead times, pruning and benchmark | #5 | 21 |
| #7 BR-06 | Build the offline planner and export | #6 | 16 |

BR-01 freezes stock transitions before the independent tree and single-product solver. The joint state follows the verified recurrence. The pruning and benchmark ticket checks the joint result before it is shown in Chrome.
