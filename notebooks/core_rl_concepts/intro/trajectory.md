<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> History/Trajectory/Episode/Rollout </h2>
</div>

# Table of Contents

- [Definition](#Definition)

# Definition

An **Episodic Trajectory** ($\tau$) is a sequence of time steps (**transitions or experiences**) collected by the agent during an episodic environment (think of it as an entire gameplay session). 

Each time step $t$ consists of the state $s_t$, the action $a_t$, the resulting reward $r_{t+1}$, and next state $s_{t+1}$. It can be represented as follows:

$$\tau_i = (s_0, a_0, r_1, s_1, \cdots , s_{T_i-1}, a_{T_i-1}, r_{T_i}, s_{T_i}) \in \mathcal{S} \times (\mathcal{A} \times \mathcal{R} \times \mathcal{S})^{T_i}.$$

Where:

- $\tau_i$ is the trajectory of the $i$-th episode. The collection $\mathcal{D} = \\{ \tau_1, \cdots, \tau_N \\}$ is the dataset.
- $T_i$ is the length of the $i$-th episode, i.e., the number of time steps (actions taken) before reaching $s_{T_i}$.
- $s_t \in \mathcal{S}$ is the state at time step $t$.
- $a_t \in \mathcal{A} (s_t)$ is the action taken by the agent at time step $t$.
- $r_t \in \mathcal{R}$ is the reward received after taking action $a_{t-1}$ in state $s_{t-1}$. This is the Sutton & Barto convention.

The trajectory continues until a terminal state is reached or a predefined time limit is met.
