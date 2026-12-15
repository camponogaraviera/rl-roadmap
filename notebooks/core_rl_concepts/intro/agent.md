<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> Agent </h2>
</div>

# Table of Contents

- [Definition](#definition)
- [Components](#components)
- [Agent Types](#agent-types)

# Definition

The **Agent** is the entity that interacts with the environment and performs actions given the environment state or observation. The agent can be represented by any `decision-making algorithm` that collects trajectories from trial-and-error interactions with the environment and is trained to learn the optimal policy function that yields the best action given the current state.

# Components

An RL agent typically consists of the following components:

- **Policy ($\pi$):** the agent's function that determines the next action based on the current state or observation. The policy can be deterministic or stochastic.

- **Value Function ($V$ or $Q$):** estimates the expected return (cumulative future reward) from a given state (or state-action pair). The value function helps the agent evaluate the quality of states and actions.

- **Model (optional):** the agent's representation of the environment. The model predicts what the environment will do next.

# Agent Types

- **Value-based:** stores/learn the Action-Value function (Q-value). The Policy function is implicit.

- **Policy-based:** stores/learn the Policy function directly. The user can either define a deterministic Policy, or the Policy can be learned in a deep RL framework via some neural network. There's no Action-Value function (Q-value) here!

- **Actor-Critic (AC):** the agent stores/learns both the Policy function and the Action-Value function (Q-value).
