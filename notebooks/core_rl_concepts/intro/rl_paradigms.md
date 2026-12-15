<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> Reinforcement Learning Paradigms </h2>
</div>

# Table of Contents

- [Paradigms](#paradigms)

# Paradigms

- **Online RL:** the algorithm uses only data from trajectories collected during runtime via direct interaction with the environment.

- **Offline RL:** the algorithm uses an external dataset of logged transitions collected only once using some external behavioral Policy that is not assumed to be Markov. This dataset can be hand crafted by the engineer.

- **On-Policy RL:** each update/optimization of the Policy parameters uses data collected only with the latest (most recent) Policy. Each Experience (a.k.a Transition) is used only once before it is discarded. The target Policy (the one being evaluated and improved) that the agent learns is equal to the behavior Policy (the one used for action selection). Examples of algorithms: Policy iteration, Policy evaluation, SARSA, and Policy optimization methods (DFO, Policy Gradient: PPO, A2C, etc.).

- **Off-Policy RL:** all the data collected by the model's latest Policy is accumulated into a replay buffer for later use. The target Policy is different from the behavior Policy. This method is used to increase sample efficiency and also for: continuous exploration, learning from demonstration and parallel learning. Examples of algorithms: Q-learning, DQN, DDPG, expected SARSA.

  - **Target Policy $\pi$:** is the Policy being evaluated and improved during off-policy learning, i.e, is the Policy that the agent learns.

  - **Behaviour Policy $b$:** is the agent's behavioral function used for action selection during the exploration phase of the off-policy learning, where the agent explores the environment to gather experiences.
