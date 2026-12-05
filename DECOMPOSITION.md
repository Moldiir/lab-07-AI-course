# DECOMPOSITION: the task in named parts, before any code

Task: given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop changes, and recommend one route in writing.

## 1. The subproblems

| # | Subproblem | What it does |
|---|---|---|
| P1 | Shared setup | Fixes everything that must be the same for all routes: the shop (`ShopParams`), the discount γ = 0.95, the seeds, and the scoring rule (exact expected discounted return of a policy from start stock 5 in an endless shop, `score_policy`). |
| P2 | Order-up-to sweep | Tries every "top the shelf up to S" rule by simulating the shop, and returns the best S it tried as a policy. |
| P3 | Value iteration | From the model (transition table P and rewards R), repeats a one-step lookahead (the Bellman backup) until the values stop moving, and returns the greedy policy. I write the backup. |
| P4 | Q-learning | Lives the shop one day at a time with no model, chooses orders (ε-greedy), updates a table of values from each day, and returns the greedy policy. I write the choice and the update. |
| P5 | Comparison | Runs P2 to P4 on the same shop, the same γ and the same seeds, and reports score, regret against the optimum, spread across seeds, and cost (days drawn from the shop, backups). |
| P6 | Change one condition | Changes the shop by adding a fixed delivery fee per order day, picks a fee at which the simple rule clearly loses, and repeats P2 to P5 there. |
| P7 | Recommendation | Writes down which route to use, for which shop manager, against which alternatives, and what would change the choice. |

**Overlap and gaps.** The parts have separate jobs. P1 is the only part that defines the score, P2 to P4 each produce one policy, P5 only compares, P6 only changes the shop, and P7 only argues. A reader can check completeness against the task sentence: three routes (P2 to P4), one scoring rule (P1, P5), one changed condition (P6), a written recommendation (P7). Nothing in the task sentence is left out, and no sentence is covered twice.

**A smaller set?** P5 and P6 could be merged into one "experiments" step, since P6 reuses P5 with a different shop. I keep them apart because P5 answers "how do the routes compare on the lecture shop" and P6 answers "what changes when the shop changes", and a result can be right for one and wrong for the other.

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| P1 | nothing (constants) | `SHOP` (a `ShopParams`), `GAMMA` (float), `SEEDS` (tuple of ints), and the function `score_policy(shop, policy, gamma) -> float` |
| P2 | `shop`, `gamma`, number of episodes, seed | a result with the best level S, its policy, its score, days drawn |
| P3 | `p_next` (actions × states × states), `reward` (states × actions), `mask` (states × actions), `v` (states,), `gamma` | the backup returns `q` (states × actions); the driver returns a policy (states × actions probabilities), its score, the number of backups |
| P4 | `q` (states × actions, −inf where an order does not fit), `state`, `epsilon`, `mask`, `rng`; for the update also `action`, `reward`, `next_state`, `alpha`, `gamma` | the choice returns an action (int); the update changes `q[state, action]` in place and returns nothing |
| P5 | the three routes' results for one shop | a table: mean score, sd, min, max, regret, days, backups |
| P6 | the fee K (tenge) | a new shop `ShopParams(order_fixed_cost=K)` and the same table for it |
| P7 | the tables from P5 and P6 | the written recommendation (`JUSTIFICATION.md`) and the saved numbers (`results.json`) |

**Data flow.**
1. P1 fixes shop, γ, seeds and the scoring rule.
2. P2, P3 and P4 each take the shop and γ from P1 and each produce a policy.
3. Every policy goes back through the single scorer from P1, and the optimum comes from P3.
4. P5 turns the scores and costs into the table, with regret = optimum − score.
5. P6 changes the shop, and steps 2 to 4 are repeated on it.
6. P7 reads the tables and writes the recommendation, and the same numbers go to `results.json`.

**Could one part be built alone?** Yes. For example the Bellman backup can be implemented from the formula Q(s,a) = R(s,a) + γ Σ P(s′|s,a) V(s′) and the shapes above, without seeing Q-learning.

**What happens when something goes wrong.**
- P3: if the values do not stop moving, the driver's limit on sweeps ends the loop, and I would report that rather than present the policy as optimal.
- P3 and P4: orders that do not fit are excluded through `mask`, so a route cannot return a policy that orders more than the shelf holds.
- P4: with too few days the table is incomplete, and the policy is only as good as the days seen; that shows as a larger regret and a larger spread across seeds, and I report it as such.
- P5: if a route gives a score above the optimum, something is wrong (the optimum is exact under this rule), and I would look for an error before reporting.

## 3. Constraints, assumptions and the reason for the split

**Constraints.**
- P2 may use only a simulator of the shop (it needs to be able to run days).
- P3 may use the model P and R, and no simulated days.
- P4 may use only experienced days: no model and no peeking at the transition table.
- P1, P2, P3 and P4 must hold the same shop, γ, scoring rule and seeds, so that nothing but the route differs.
- P4's calendar cut after 100 days is truncation, not termination: the shop has no end state, so the last day's update must still look ahead.

**Assumptions.**
- The shop is stationary: the demand distribution and prices do not change from day to day (matters for P2, P3, P4 and for the exact score in P1).
- The state is the stock on the shelf alone, so tomorrow depends only on today's stock and order (matters for P3 and P4).
- The model given to P3 is correct for the shop that P1 scores (matters for P3).
- Demand is random and independent from day to day (matters for P2 and P4, because the average over seeds is meant to describe typical behaviour).

**Why this split.** I separate the three routes because each needs different things from the world (a simulator, a model, only experience), and that difference is what the task is about; the scoring is its own part because the comparison is only fair if one scorer judges all of them.

**An alternative I rejected.** I considered letting each route score itself with its own evaluation, which would remove a part from the list. I rejected it because then the routes could be compared on different rules (for example a simulated score for one and an exact one for another), and a difference in score could come from the scoring instead of the route.

**The assumption that would hurt most.** That the shop is stationary. All three routes and the exact score rely on one fixed demand distribution. If demand shifted over time, value iteration would be exact for a shop that no longer exists, the sweep would find a rule for the old demand, and Q-learning would be chasing a moving target.
