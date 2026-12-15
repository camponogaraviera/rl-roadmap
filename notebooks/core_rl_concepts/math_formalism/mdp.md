<div align='center'>
    <h1> Mathematical Formalism of Reinforcement Learning </h1>
    <h2> Markov Decision Process (MDP) </h2>
</div>

# Table of Contents

- [About](#about)

# About

<!-- MDP -->
<div align="center">
  <picture>
    <!-- dark mode -->
    <source srcset="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_white.png" width="500" alt="Light Logo">
    <!-- light mode -->
    <img src="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_black.png" width="500" alt="Dark Logo">
  </picture>
</div>

A **Markov Decision Process (MDP)** is a `discrete-time stochastic control process` that models the interaction between an agent and an environment with transitions satisfying the `Markov property`, and is defined as a 5-tuple:

$$(S, A, \mathcal{P}, R, \rho_0).$$

Legend:

- $S$ is the state space.

- $A$ is the action space.

- $\mathcal{P}: S \times A \rightarrow  \Delta(S)$ is the transition probability distribution.

- $R(s, a, s') or R: S \times A \times S \rightarrow {\rm I\!R}$ is the reward function.

- $\rho_0 \in \Delta(S)$ is the initial (starting) state distribution.

- $\Delta(S)$ is the set of probability distributions over $S$.

According to the `Markov property`, a state $s_t$ is a `Markov state` (information state) if and only if the probability of the next state $s_{t+1}$ conditioned on the current state $s_t$ and action $a_t$ is equal to the probability of the next state conditioned on the full history.

This can be mathematically formalized as:

$$\mathcal{P}(s_{t+1} | s_t, a_t) = \mathbb{P}(s_{t+1} | s_0, a_0, \cdots, s_t, a_t).$$

Equivalently:

$$\mathcal{P}(s_{t+1}, r_{t+1} | s_t, a_t) = \mathbb{P}(s_{t+1}, r_{t+1} | s_0, a_0, \cdots, s_t, a_t).$$

The Markov property implies that transitions do not depend on prior history, only on the current state and action. In other words: the future is independent of the past given the present.  

An MDP is a stochastic control process because its dynamics (transitions) are modeled using conditional probability distributions, even though the underlying system (environment) may be deterministic.

Probabilities give a unified language to represent:

- Deterministic systems (special case).
- Stochastic systems (general case).
- Unknown systems (most RL problems).

Suppose a deterministic system has a function:

$$s_{t+1} = f(s_t, a_t).$$

This function can be represented directly as a Dirac distribution:

```math
\mathcal{P}(s_{t+1} \mid s_t,a_t) =
\begin{cases}
1 & \text{if } s' = f(s,a) \\
0 & \text{otherwise}
\end{cases}
```
