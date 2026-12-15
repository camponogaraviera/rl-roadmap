<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> Environment </h2>
</div>

# Table of Contents

- [Definition](#definition)
- [Environment Types](#environment-types)

# Definition

<!-- MDP -->
<div align="center">
  <picture>
    <!-- dark mode -->
    <source srcset="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_white.png" width="500" alt="Light Logo">
    <!-- light mode -->
    <img src="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_black.png" width="500" alt="Dark Logo">
  </picture>
</div>

The **Environment** is the agent's world. At every time step, the environment returns an observation (environment state) and a reward signal.

# Environment Types

- **Fully observable environment:** all states of the environment are accessible to the agent, i.e., the observation that the agent sees is equal to the environment state and the agent state: $O_t = S^e_t = S^a_t$. Formally, this is a `Markov decision process (MDP)`.

- **Partially observable environment:** only some states of the environment are accessible to the agent which indirectly observes the environment. Formally, this is a `partially observable Markov decision process (POMDP)`.

- **Deterministic environment:** the next `state is completely determined` by the current state and action.

  - **Process is static:** the environment remains `stationary during runtime` and only changes upon actions.
  
  $$s_{t+1} = f(s_t, a_t) \in {\rm I\!R}^{d_s} \text{ (For a deterministic environment)}.$$

- **Stochastic environment:** the next `state is randomly sampled` from a probability distribution.
  - **Process is dynamic:** `state and reward signal changes` on its own during runtime.

      $$s_{t+1} \sim \mathbb{P}(r_{t+1}, s_{t+1} | s_t, a_t) \in {\rm I\!R}^{d_s} \text{ (For a stochastic environment)}.$$
  
- **Episodic:** the agent's experience is divided into periods or `time steps`.

- **Single or multiple agent.**
