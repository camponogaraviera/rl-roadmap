<div align='center'>
    <h1> Sparse Rewards </h1>
</div>

# Table of Contents

- [Definition](#definition)
- [Reward Shaping](#reward-shaping)
- [Reinforcement Learning with Sparse Rewards](#reinforcement-learning-with-sparse-rewards)

# Definition

Sparse rewards happen when the agent only gets a reward after the end of the episode, since it does not know which of the actions in the trajectory were the cause of negative scores. It arises from the fact that we don't know the target labels that the network should produce from the input data, so the agent should learn from sparse feedback.

---

# Reward Shaping

One solution to the `sparse rewards` problem is to craft a new reward function at each time step. However, this approach is not scalable as each new environment will need a tailored reward.

Reward shaping suffers from the alignment problem, where the policy overfits to the specific reward function without generalizing or behaving as expected.

---

# Reinforcement Learning with Sparse Rewards

- [Auxiliary Reward signals](https://arxiv.org/abs/1611.05397): Augment the sparse reward signal coming from the environment by additional feedback signal.
  
- [Epsilon-greedy exploration](): Choose a random action with probability $p$ or pick the top action from the policy network with probability $1-p$. Does not work when the environment is too complex to explore.
  
- [Curiosity-driven exploration by self-supervised prediction](https://arxiv.org/abs/1705.05363): Incentivize exploration in the environment with a forward model, i.e., encode the input state (observation) into a latent representation and then use the forward model to predict this same representation for the next frame of the env. It tries to learn the dynamics of the env. This should be used as an additional feedback signal on top of the sparse reward.
- [Hindsight Experience Replay (HER)](https://arxiv.org/abs/1707.01495): The idea is to make the agent learn even from unsuccessful episodes by creating a dense reward setting with modified virtual goals that will turn a failure into a success.
