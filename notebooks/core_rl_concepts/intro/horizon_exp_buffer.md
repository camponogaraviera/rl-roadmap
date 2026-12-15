<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> Horizon, Experience, and Replay Buffer </h2>
</div>

# Table of Contents

- [Horizon](#horizon)
- [Experience](#experience)
- [Replay Buffer](#replay-buffer)

# Horizon

The **horizon ($h$)** is the number of time steps in an episode or trajectory. It can be finite or infinite.

- **Finite Horizon:** The episode ends after a fixed number of time steps, denoted by $T$. For example, in a game where the agent has 100 moves to achieve a goal, the horizon is 100. In a finite horizon, there can be a `non-stationary optimal policy`.

- **Infinite Horizon:** The episode continues indefinitely, and the agent must make decisions without a predetermined endpoint. In practice, infinite-horizon problems are often approximated by using a discount factor to prioritize immediate rewards over distant future rewards. In an infinite horizon, there can be a `stationary optimal policy`.
  
---

# Experience

**Experience a.k.a. Transition** is a single interaction between the agent and the environment at a specific time step. 

A single experience can be represented as a tuple containing the current state $s_t$, current action $a_t$, current reward signal $r_t$, next state $s_{t+1}$, and an optional done (boolean) value $d_t$:

```math
(s_t, a_t, r_t, s_{t+1}).
```

Where:

- **State ($s_t$):** The current state of the environment at time step $t$.

- **Action ($a_t$):** The action taken by the agent at time step $t$.

- **Reward ($r_t$):** The immediate reward received after taking action $a_t$ in state $s_t$.

- **Next State ($s_{t+1}$):** The state of the environment after taking action $a_t$ in state $s_t$.

---

# Replay Buffer

A **replay buffer** (or experience replay) is a data structure used to store and manage the experiences collected by the agent during its interactions with the environment. The replay buffer allows the agent to sample past experiences for training, which helps to break the correlation between consecutive experiences and improves learning stability.

It is used in off-policy algorithms such as Q-learning, DDPG, D4PG, MADDPG, TD3, SAC, and ACER. It can be represented as:

```math
(s_t, a_t, r_{t}, s_{t+1}, d_{t}), (s_{t+1}, a_{t+1}, r_{t+1}, s_{t+2}, d_{t+1}), \cdots
```
