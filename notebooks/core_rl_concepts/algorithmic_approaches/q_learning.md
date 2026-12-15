<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Q-learning </h2>
</div>

# Table of Contents

- [About](#about)

# About

Q-learning is an approximate version of value iteration. Is a `model-free` (no state transition probability distribution), `off-policy` (uses a replay buffer), `temporal difference`, and `tabular method` (Q-function is represented by a look-up table of Q-values) that computes the `optimal Q-function` $Q^*(s_t, a_t)$ for each state-action pair. It learns an implicit greedy `deterministic Policy using a behaviour stochastic Policy` (usually $\epsilon$-greedy). The objective function is based on the optimal Bellman equation.

Examples of Q-learning algorithms include C51.
