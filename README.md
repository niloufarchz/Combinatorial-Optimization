# Combinatorial-Optimization

# Reinforcement Learning for the 0-1 Knapsack Problem

A small learning project exploring how reinforcement learning (Q-learning in particular) can be applied to a combinatorial optimization problem, and whether what an agent learns generalizes to instances it has never seen.

This is an early-stage exploration and is not a research result. See [Limitations](#limitations).

## Files

| File | Description |
|---|---|
| `Solving the 0-1 Knapsack Problem using Q-Learning Experiment.py` | The full project: instance generation, baselines, Q-learning agents, and the generalization experiment. Every line is commented. |

## The problem

Given items with a weight and a value, and a knapsack with a capacity, choose the items that maximize total value without exceeding the capacity. The agent decides on the items one at a time (skip or take). The state is the current item and the remaining capacity. Taking an item earns its value, and actions that would exceed the capacity are masked out.

## The experiment

Random instances: 10 items, weights 1 to 10, values 1 to 20, capacity equal to 40% of the total weight. The exact optimum is computed by dynamic programming. Four methods are compared on 50 unseen test instances, repeated for 7 random seeds:

- **A. Greedy**: take items by value per unit of weight (no learning).
- **B. Tabular Q-learning, retrained for each instance**: 5,000 training episodes per instance.
- **C. Tabular Q-learning trained on one instance**, then reused on the test instances.
- **D. Q-learning with a linear function approximator**: eight hand-designed features of the current decision, trained once on 30,000 random instances, then applied to unseen instances.

## Results (mean over 7 seeds)

| Method | Mean optimality gap | Std across seeds | Instances solved optimally |
|---|---|---|---|
| A. Greedy (value/weight) | 1.54% | 0.16 | 66.4% |
| B. Tabular, retrained per instance | 1.28% | 0.26 | 76.8% |
| C. Tabular, trained on 1 instance | 84.84% | 9.16 | 0.0% |
| D. Linear approximator, trained on many | 11.20% | 0.72 | 18.4% |

### What the results show

- **A table does not generalize (C).** A Q-table is indexed by (item number, remaining capacity) and knows nothing about the actual weights and values, so a table trained on one instance is useless on another (84.84% gap).
- **Retraining per instance works but is not a useful approach (B).** It is comparable to the greedy heuristic (the difference is small relative to the spread across seeds) but needs thousands of training episodes for every new instance, whereas exact dynamic programming solves each instance instantly.
- **A learned model that sees item features can transfer (D).** One training run gives a policy that works on unseen instances (11.20% gap, versus 84.84% for the transferred table). However, it is clearly worse than the simple greedy heuristic. Tuning the learning rate and the number of training episodes on a separate validation seed did not change this (about 11% in all settings), which suggests the model is too limited, not badly tuned.

The takeaway is that learning across instances requires a model that takes the instance data as input, and that a simple linear model is not expressive enough here. This motivates richer models such as neural networks, which I would like to study next.

## How to run

```bash
Solving the 0-1 Knapsack Problem using Q-Learning Experiment.py   # takes about 1 minute
```

Only the Python standard library is needed (tested with Python 3).

## Limitations

- **Small, synthetic problems.** Instances have 10 items with randomly generated numbers. Real optimization problems are far larger and more structured.
- **One problem type.** Only the 0-1 knapsack problem is tested, not scheduling or routing.
- **The best methods here are not learning methods.** Exact dynamic programming solves every instance optimally and instantly, and the greedy heuristic is hard to beat. Reinforcement learning is not competitive on this problem.
- **No neural networks.** Method D uses a linear model with hand-designed features. I have not yet implemented structured neural networks (for example graph neural networks).
- **Limited evaluation.** 50 test instances and 7 seeds, reported as mean and standard deviation, without statistical tests. Hyperparameters were tuned only lightly, and only for method D.
- **No explainability.** I have not studied why the learned policies make their decisions.

## Next steps

- Replace the linear model with a neural network and test on larger instances.
- Move from knapsack to a scheduling problem.
- Study how well learned policies generalize when instance size or distribution changes.
- Investigate ways to explain the learned decisions.
