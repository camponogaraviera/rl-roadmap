<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Value Iteration </h2>
</div>

# Table of Contents

- [About](#about)

# About

Value Iteration is a `model-based` (uses a state transition probability) and non-parametric `tabular` (State-Value function is represented by a look-up table) dynamic programming algorithm that computes a `deterministic optimal policy` $\pi^*$ for a Markov Decision Process `without maintaining an explicit policy during intermediate iteration steps`. It consists of two main steps:
  
- **Finding the optimal state-value function**: the algorithm starts with a random State-Value function and through iterative updates via the `Bellman optimality equation` converges to the `optimal State-Value function` $V^*(s)$ for an MDP within a margin (threshold) of error. The algorithm can also be modified to solve for the Action-Value function.
  
- **One policy extraction**: once the optimal State-Value function $V^*(s)$ has converged, the deterministic optimal policy $\pi^* (s)$ is derived implicitly by selecting the action that maximizes this function according to:

```math
\pi^* (s) = \underset{a}{\text{arg max}} \ \sum_{s_{t+1}} \underbrace{\mathcal{P^a}(s_{t+1}|s_t,a_t)}_{\text{State transition prob.}}(s_{t+1}|s_t,a_t) [\mathcal{R} + \gamma V^{\pi^*} (s_{t+1})]
```
