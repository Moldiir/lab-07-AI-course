# JUSTIFICATION: which route, and why

All numbers below were printed by my notebook (`lab07_three_routes.ipynb`) and are also in `results.json`. The shop is the synthetic Lecture 11.1 shop (capacity 10, price 500, unit cost 300 tenge, mean demand 2.48 units per day). The discount is γ = 0.95, the start stock is 5, and every randomised route uses the same ten seeds (0 to 9).

## 1. What was held identical

I wrote three functions: `bellman_backup` (value iteration's one-step lookahead), `epsilon_greedy` (Q-learning's choice) and `q_update` (Q-learning's update, in place). The shop, the harness (`lab07_core.py`), the drivers `run_value_iteration`, `run_q_learning` and `run_order_up_to_sweep`, `score_policy` and `compare_strategies` were supplied. My checks passed: `check_bellman_backup` printed "all three tests passed" and `check_q_learning` printed "all tests passed". These are small tests of the functions. They do not show that Q-learning learns a good policy on the real shop. That is what the runs in Parts 2b to 4 show.

Identical for all three routes: the shop, γ = 0.95, and the scoring rule (the exact expected discounted return of the policy in an endless shop, from stock 5, computed by `score_policy`, so the score itself has no simulation noise), and the same ten seeds for the two randomised routes (`SEEDS` in the notebook). In Part 4 only the fee changed.

Not identical: the data each route used. The order-up-to sweep used 33,000 simulated days (30 episodes × 100 days × 11 levels), value iteration used 0 days (it reads the model), and Q-learning used 100,000 days. Part 4c equalises the days. There the sweep runs at least 2 episodes per level, so at budgets of 1,000 and 3,000 days it actually used 2,200 days.

## 2. Why each route behaves as it does

**Order-up-to sweep.** It is a direct search over one family of policies, "order up to S", scored by simulation. I expected it to find the best S in the family and no more. At fee 0 it picked level 4 and scored 8,460.2 tenge, equal to the optimum, because the optimal policy of this shop (order up to 4 when stock ≤ 3) belongs to the family. At fee 200 it still picked level 4 on all ten seeds (sd 0.0) and scored 5,082.2 against an optimum of 6,065.5, a regret of 983.3. The reason is the family, not the search: a fixed fee makes the best policy order rarely but in larger amounts, which needs two numbers (when to order, how far to top up), and one number S cannot express that. The route stops applying when the best policy is not in the family, and also when the shop cannot be simulated.

**Value iteration.** It repeats the Bellman backup Q(s,a) = R(s,a) + γ Σ P(s′|s,a) V(s′) and takes the best action in each state. Because γ < 1 the repeated backup converges to a single fixed point, so I expected the exact optimum with no randomness. The notebook shows this: sd 0.0, regret 0.0 at both fees, 386 sweeps and 25,476 backups at fee 0 and 24,882 backups at fee 200, with 0 days of experience and 0.02 s per run. It also found the policy shape the fee demands: "order up to 6 when stock ≤ 2". It stops applying when the model (P and R) is not known, or when the state space is too big to hold the table.

**Q-learning.** It replaces the expectation in the backup with one sampled day and nudges one table entry by a step size: Q(s,a) ← Q(s,a) + α[r + γ max Q(s′,a′) − Q(s,a)]. In my run α = 0.5 and the step size decays as α/(1 + n/half_life) with half_life = 50 and ε = 0.2 (also written in `results.json`). The principle says it can approach the optimum only if every (state, action) pair is tried often enough and the steps shrink, so I expected an approximate answer that improves with days and varies between seeds. That is what happened: at fee 0, mean regret 39.2 (sd 41.5, score from 8,341.5 to 8,460.2), and at fee 200 mean regret 86.2 (sd 108.2, score from 5,691.6 to 6,044.3). One more principle mattered: the 100-day cut is truncation, not termination, so the update looks ahead from the last stock instead of treating the future as worth zero. It stops applying when it cannot be given enough days, since a day in a real shop is a day.

## 3. What was measured

Measurements were taken under the scoring rule of Section 1, on ten seeds, with Q-learning at 100,000 days (and at 1,000, 3,000, 10,000 and 30,000 in Part 4c), α = 0.5, half_life = 50, ε = 0.2. The code is in the notebook and the numbers are in `results.json`, so they can be reproduced.

Fee 0 (lecture shop), optimum 8,460.2:

| route | mean score | sd | regret (mean) | days | backups |
|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 |
| value iteration | 8,460.2 | 0.0 | 0.0 | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 |

Fee 200, optimum 6,065.5:

| route | mean score | sd | regret (mean) | days | backups |
|---|---|---|---|---|---|
| order-up-to sweep | 5,082.2 | 0.0 | 983.3 | 33,000 | 0 |
| value iteration | 6,065.5 | 0.0 | 0.0 | 0 | 24,882 |
| Q-learning | 5,979.3 | 108.2 | 86.2 | 100,000 | 100,000 |

**Why fee 200.** Part 4a printed the regret of the best order-up-to rule at each fee: 0.0 at fee 0, 54.3 at 50, 352.1 at 100, 983.3 at 200, 1,896.2 at 300 and 2,864.5 at 400. At fee 50 the loss is small, and at 300 and 400 the fee is above the 200-tenge margin of one unit, so the shop would hardly sell anything at a profit. Fee 200 is the margin of one unit, and there the best order-up-to rule (level 4) loses clearly.

**Why regret, not score.** With a fixed fee the scores fall, and in the sweep at fee 0 the score of level 0 is already negative (−2,221.6). A percentage of a negative number means nothing, while regret in tenge is the same kind of number for every route and every fee. I used the same seeds for every route so that the comparison does not depend on which random draws a route happened to get.

Equal days (Part 4c, fee 200, mean regret, Q-learning vs sweep):

| days | Q-learning mean (sd, max) | sweep mean (max) |
|---|---|---|
| 1,000 | 641.8 (355.3, 1,424.8) | 1,004.2 (1,192.5), 2,200 days used |
| 3,000 | 351.4 (221.3, 747.6) | 1,004.2 (1,192.5), 2,200 days used |
| 10,000 | 204.6 (203.2, 687.3) | 1,004.2 (1,192.5), 9,900 days used |
| 30,000 | 46.2 (40.5, 135.5) | 983.3 (983.3), 29,700 days used |
| 100,000 | 86.2 (108.2, 373.9) | 983.3 (983.3), 99,000 days used |

## 4. The choice, and what would reverse it

**Recommendation.** For a manager who knows the transition table and the rewards (the model), value iteration. At fee 200 it is exact (regret 0.0, optimum 6,065.5), uses 0 days of experience and takes 0.02 s per run. Against the sweep it wins by 983.3 tenge of regret, and against Q-learning by 86.2 tenge of mean regret, and it has no spread between seeds.

For a manager who knows only the days that have passed, Q-learning, because it is the only one of the three that works with no model and no simulator, and each day it uses is a real day of the shop. At fee 200 its mean regret was lower than the sweep's at every budget I tried, and even its worst seed at 100,000 days (score 5,691.6) beat the sweep (5,082.2). That manager should not trust a single run: the sd was 108.2 at 100,000 days, and at 1,000 days the worst seed (regret 1,424.8) was worse than the sweep's worst (1,192.5).

**What would reverse it.**
- If the fee is 0 and the shop can be simulated, the simple sweep is as good as the optimum (regret 0.0 at 33,000 simulated days), so I would pick it for its simplicity.
- If the model is known but wrong, value iteration would be exact for the wrong shop. I did not test this, so I cannot say how much it would cost.
- If the manager has only a very small budget (about 1,000 days), Q-learning has a better mean than the sweep but a worse worst case, so a manager who fears the worst run might prefer the sweep.
- If the shop became too large to hold a table, value iteration would not be usable in this form.

## 5. What this comparison cannot settle

The comparison rests on ten seeds, one shop and two fees (0 and 200). I did not vary the learner's settings (α, half_life, ε), so I do not know how much of Q-learning's regret is the method and how much is my settings. The wall-clock times (4.15 s and 4.24 s per Q-learning run) were measured once on one machine and are only indicative.

Some differences are smaller than the spread between seeds. At fee 200, Q-learning's mean regret at 30,000 days (46.2, sd 40.5) and at 100,000 days (86.2, sd 108.2) cannot be told apart reliably, so I cannot claim that more days made it worse, and I cannot say what caused the rise. Likewise the sweep's mean regret of 1,004.2 at small budgets against 983.3 at large ones is a small change next to its gap from the optimum.

The ranking value iteration > Q-learning > sweep at fee 200 is large compared with the spread (983.3 against 86.2 ± 108.2), so I am confident of it for this shop. The finer claims are not settled: how fast Q-learning improves with days, and which budget is enough. To make them reliable I would run many more seeds, repeat the 4c table at more fees and with other values of α and ε, and test value iteration with a slightly wrong model.

## AI-use declaration

## AI-use declaration

I used Claude (Anthropic's AI assistant) while working on this lab. I used it first to understand the task: what the three routes need and give, how the scoring rule and regret work, and how to read the result tables. 
