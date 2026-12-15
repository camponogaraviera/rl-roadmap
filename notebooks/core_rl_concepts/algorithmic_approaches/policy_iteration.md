<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Policy Iteration </h2>
</div>

# Table of Contents

- [About](#about)

# About

Policy Iteration is a `model-based` (uses a state transition probability), `on-policy` (no replay buffer), and non-parametric `tabular` (Policy is represented by a lookup table) dynamic programming algorithm that computes a `deterministic optimal policy` $\pi^*$ for a Markov Decision Process `maintaining an explicit policy that is updated in each iteration`. The algorithm starts with a random Policy and a random State-Value function and converges through a series of updates. It alternates between two steps in a feedback loop until convergence:

- **Policy evaluation:** updates the State-Value function $V^{\pi}(s)$ for a given Policy $\pi$ through iterative updates using the `Bellman equation` or by solving a system of linear equations.
  
- **Policy improvement:** greedly updates the deterministic Policy $\pi$ by selecting actions that maximize the State-Value function $V^{\pi}(s)$ for each state according to:

```math
\pi (s) = \underset{a}{\text{arg max}} \ \sum_{s_{t+1}} \underbrace{\mathcal{P^a}(s_{t+1}|s_t,a_t)}_{\text{State transition prob.}}(s_{t+1}|s_t,a_t) [\mathcal{R} + \gamma V^{\pi} (s_{t+1})]
```

In Modified Policy Iteration, the Policy evaluation step is repeated for $k$ updates.
