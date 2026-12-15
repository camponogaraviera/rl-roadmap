<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Model-free Reinforcement Learning Algorithms </h2>
</div>

# Table of Contents

- [About](#about)

# About

In model-free RL, there is no model of the environment. Instead, algorithms of this kind (such as VPG, DDPG, TRPO, PPO, etc.) rely on sampling trajectories from the unknown environment to approximate the gradient of the policy. These trajectories are collected via `trial-and-error interactions`. The algorithms are `less sample-efficient`, but easier to implement and tune. The agent can learn either the `Policy` and/or the `Value function`.

Model-free algorithms include [Q-learning](q_learning.md) and SARSA. The latter is a `model-free`, `on-policy`, and value-based Temporal Difference control algorithm that combines Monte Carlo and dynamic programming methods.

