<!-- Badges -->
[![Maintenance](https://img.shields.io/badge/Maintained%3F-yes-green.svg)](https://github.com/camponogaraviera/rl-roadmap/graphs/commit-activity)

<!-- Title -->
<div align="center">
  <h1><b> Reinforcement Learning Roadmap </b></h1>
  <h2> Theory and Implementations of Deep Reinforcement Learning Algorithms </h2>
</div>

# About

This course bridges the gap between reinforcement learning (RL) theory and implementation, including custom RL systems built from scratch.

# Table of Contents

- [1. Review of Gradients and Statistical Mechanics](#review)
- [2. Core Reinforcement Learning Concepts](#core)
  - 2.1 Introduction to Reinforcement Learning
  - 2.2 Mathematical Formalism of Reinforcement Learning
  - 2.3 Algorithmic Approaches
  - 2.4 Challenges
- [3. Reinforcement Learning Algorithms](#algorithms)
  - 3.1 VPG (2000)
  - 3.2 TRPO (2015)
  - 3.3 DDPG (2015)
  - 3.4 PPO (2017)
  - 3.5 DDPO (2023)
  - 3.6 GRPO (2024)
  - 3.7 GSPO (2025)
  - 3.8 GMPO (2025)
  - 3.9 SAPO (2025)
  - 3.10 GDPO (2026)
  - 3.11 Summary
- [4. RL Systems](#systems)
  - RL DDPG Agent
- [References](#references)

---

<!-- #region Review -->
<details>
  <summary> <h1 id="review">1. Review of Gradients and Statistical Mechanics </h1></summary>

- [Math Notation](notebooks/math_and_stats/math_notation.ipynb)
- [Review of Gradients](notebooks/math_and_stats/gradients.ipynb)
  - Definition
  - Key Properties
  - Gradient Descent
  - Gradient Ascent
- [Review of Statistical Mechanics](notebooks/math_and_stats/statistical_mechanics.ipynb)
  - Vocabulary
  - Discrete Variables
    - Probability
    - Expected Value
    - Expected Value of a Function
    - Mean Value
    - Standard Deviation (SD)
    - Variance
  - Continuous Variables
    - Probability Density
    - Relative Frequency
    - Expected Value
    - Expected Value of a Function
    - Standard Deviation (SD)
    - Variance
  - Central Limit Theorem
  - Law of Large Numbers
  - Normal Distribution
  </details>
  <!-- #endregion -->

---

<!-- #region Core RL Concepts -->
<details>
  <summary><h1 id="core">2. Core Reinforcement Learning Concepts</h1></summary>

<!-- #region Introduction to RL -->
<details>
  <summary><h2 id="intro">2.1 Introduction to Reinforcement Learning</h2></summary>

- [The Reinforcement Learning Framework](notebooks/core_rl_concepts/intro/rl_framework.md)
- [Reinforcement Learning Paradigms](notebooks/core_rl_concepts/intro/rl_paradigms.md)
- [Environment](notebooks/core_rl_concepts/intro/environment.md)
- [Agent](notebooks/core_rl_concepts/intro/agent.md)
- [State Space and Observation](notebooks/core_rl_concepts/intro/state_space.md)
- [Action Space](notebooks/core_rl_concepts/intro/action_space.md)
- [Horizon, Experience, and Replay Buffer](notebooks/core_rl_concepts/intro/horizon_exp_buffer.md)
- [History/Trajectory/Episode/Rollout](notebooks/core_rl_concepts/intro/trajectory.md)

</details>
<!-- #endregion -->

---

<!-- #region Formalism of RL -->

  <details>
    <summary><h2 id="formalism">2.2 Mathematical Formalism of Reinforcement Learning</h2></summary>

- [Markov Decision Process (MDP)](notebooks/core_rl_concepts/math_formalism/mdp.md)
- [Markov Chain](notebooks/core_rl_concepts/math_formalism/markov_chain.md)
- [State Transition Probability Distribution](notebooks/core_rl_concepts/math_formalism/st_ts_prop_dist.md)
- [Reward Model, Reward Function, and Return](notebooks/core_rl_concepts/math_formalism/rewards.md)
- [Performance Objective](notebooks/core_rl_concepts/math_formalism/performance_objective.md)
- [Value Functions](notebooks/core_rl_concepts/math_formalism/value_functions.md)
- [Advantage Function](notebooks/core_rl_concepts/math_formalism/advantage_function.md)
- [Bellman Equations](notebooks/core_rl_concepts/math_formalism/bellman_equations.md)
- [Policy](notebooks/core_rl_concepts/math_formalism/policy.md)

</details>
<!-- #endregion -->

---

<!-- #region Algorithmic Approaches -->

  <details>
    <summary><h2 id="aproaches">2.3 Algorithmic Approaches</h2></summary>

- [Exploration vs Exploitation: The Reinforcement Learning Tradeoff](notebooks/core_rl_concepts/algorithmic_approaches/exploration_exploitation.md)
- [ϵ-greedy Policy](notebooks/core_rl_concepts/algorithmic_approaches/epsilon_greedy.md)
- [Importance Sampling](notebooks/core_rl_concepts/algorithmic_approaches/importance_sampling.md)
- [Bootstrapping and Temporal Difference (TD) Learning](notebooks/core_rl_concepts/algorithmic_approaches/bootstrapping_td.md)

- **Taxonomy**
  - [Model-based Reinforcement Learning Algorithms](notebooks/core_rl_concepts/algorithmic_approaches/model_based.md)
  - [Model-free Reinforcement Learning Algorithms](notebooks/core_rl_concepts/algorithmic_approaches/model_free.md)
  - [Dynamic Programming Methods](notebooks/core_rl_concepts/algorithmic_approaches/dynamic_programming.md)
    - [Policy Iteration](notebooks/core_rl_concepts/algorithmic_approaches/policy_iteration.md)
    - [Value Iteration](notebooks/core_rl_concepts/algorithmic_approaches/value_iteration.md)
    - [Q-learning](notebooks/core_rl_concepts/algorithmic_approaches/q_learning.md)
    - [Modified Policy Iteration](notebooks/core_rl_concepts/algorithmic_approaches/modified_policy_iteration.md)
  - [Policy Optimization Methods](notebooks/core_rl_concepts/algorithmic_approaches/policy_optimization.md)
    - [Derivative-free Optimization](notebooks/core_rl_concepts/algorithmic_approaches/derivative_free.md)
    - [Policy Gradient](notebooks/core_rl_concepts/algorithmic_approaches/policy_gradient.md)
  - [Deep Reinforcement Learning](notebooks/core_rl_concepts/algorithmic_approaches/deep_rl.md)
    - [Deep Q-Network (DQN)](notebooks/core_rl_concepts/algorithmic_approaches/dqn.md)
    - [Actor-Critic Methods](notebooks/core_rl_concepts/algorithmic_approaches/actor_critic.md)

- **Policy Optimization Algorithms**
  - Derivative-free Optimization Algorithms
    - [Cross Entropy Method (CEM)](notebooks/core_rl_concepts/algorithmic_approaches/ce.md)
  - [Policy Gradient Algorithms](notebooks/core_rl_concepts/algorithmic_approaches/policy_gradient.md)
  - [Actor-Critic Algorithms](notebooks/core_rl_concepts/algorithmic_approaches/actor_critic.md)

</details>
<!-- #endregion -->

---

<!-- #region Challenges -->

<details>
  <summary><h2 id="challenges">2.4 Challenges</h2></summary>

- [Deadly Triad Issue](notebooks/core_rl_concepts/challenges/deadly_triad.md)
- [Sparse Rewards](notebooks/core_rl_concepts/challenges/sparse_rewards.md)

</details>
<!-- #endregion -->

</details>
<!-- #endregion -->

---

<!-- #region RL Algorithms -->
<details>
  <summary><h1 id="algorithms">3. Reinforcement Learning Algorithms</h1></summary>

- 3.1 [VPG](notebooks/algorithms/vpg.ipynb) (2000)
- 3.2 [TRPO](notebooks/algorithms/trpo.ipynb) (2015)
- 3.3 [DDPG](notebooks/algorithms/ddpg.ipynb) (2015)
- 3.4 [PPO](notebooks/algorithms/ppo.ipynb) (2017)
- 3.5 [DDPO](notebooks/algorithms/ddpo.md) (2023)
- 3.6 [GRPO](notebooks/algorithms/grpo.ipynb) (2024)
- 3.7 [GSPO](notebooks/algorithms/gspo.md) (2025)
- 3.8 [GMPO](notebooks/algorithms/gmpo.md) (2025)
- 3.9 [SAPO](notebooks/algorithms/sapo.md) (2025)
- 3.10 [GDPO](notebooks/algorithms/gdpo.md) (2026)
- 3.11 [Summary](notebooks/algorithms/summary.md)

</details>
<!-- #endregion -->

---

<!-- #region RL Systems -->
<details open>
  <summary><h1 id="systems">4. RL Systems</h1></summary>

- [DDPG Agent with Custom Gym-compliant Environment](https://github.com/camponogaraviera/reinforce-transmon)
  - A DDPG-based reinforcement learning agent for finding optimal operating regimes (sweet spots) in [transmon qubits](https://journals.aps.org/pra/abstract/10.1103/PhysRevA.76.042319), maximizing anharmonicity and T2 coherence time.
  - Provides a custom `Gym-compliant` environment built from scratch with `NumPy` and `scQubits` to simulate superconducting qubits, featuring continuous observation and action spaces.
  - Implements a [DDPG](https://arxiv.org/abs/1509.02971)-based continuous control agent from scratch in TensorFlow 2 (Actor, Critic, target networks, learning method) without relying on high-level RL libraries.
  - Designed as a modular, production-grade Python package following industry best practices.

</details>
<!-- #endregion -->

---

<!-- #region References -->
<details>
  <summary><h1 id="references">References</h1></summary>

<!-- #region Papers -->
<details>
  <summary><h2 id="papers">Papers</h2></summary>

**1992 - REINFORCE Algorithms**

- Williams, R. J. (1992). _Simple statistical gradient-following algorithms for connectionist reinforcement learning_. [_Machine Learning, 8_(3–4), 229–256](https://doi.org/10.1007/BF00992696).

**2000 - Vanilla Policy Gradient (VPG)**

- Sutton, R. S., McAllester, D., Singh, S., & Mansour, Y. (2000). _Policy gradient methods for reinforcement learning with function approximation_. In [_Advances in Neural Information Processing Systems_ (Vol. 12)](http://papers.neurips.cc/paper/1713-policy-gradient-methods-for-reinforcement-learning-with-function-approximation.pdf).

**Feb 2015 - Trust Region Policy Optimization (TRPO)**

- Schulman, J., Levine, S., Moritz, P., Jordan, M., Abbeel, P. (2015). _Trust region policy optimization_. [arXiv preprint arXiv:1502.05477](https://arxiv.org/abs/1502.05477).

**Sep 2015 - Deep Deterministic Policy Gradient (DDPG)**

- Lillicrap, T. P., Hunt, J. J., Pritzel, A., Heess, N., Erez, T., Tassa, Y., Silver, D., & Wierstra, D. (2016). _Continuous control with deep reinforcement learning_. [arXiv preprint arXiv:1509.02971](https://arxiv.org/abs/1509.02971).

**Apr 2016 - Benchmarking**

- Duan, Y., Chen, X., Houthooft, R., Schulman, J., & Abbeel, P. (2016). _Benchmarking deep reinforcement learning for continuous control_. [arXiv preprint arXiv:1604.06778v3](https://arxiv.org/abs/1604.06778).

**Jul 2017 - Proximal Policy Optimization (PPO)**

- Schulman, J., Wolski, F., Dhariwal, P., Radford, A., & Klimov, O. (2017). _Proximal policy optimization algorithms_. [arXiv preprint arXiv:1707.06347v2](https://arxiv.org/abs/1707.06347).

**May 2023 - Denoising Diffusion Policy Optimization (DDPO)**

- Black, K. et al. (2023). _Training Diffusion Models with Reinforcement Learning_. [arXiv preprint arXiv:2305.13301](https://doi.org/10.48550/arXiv.2305.13301).

**Feb 2024 - Group Relative Policy Optimization (GRPO)**

- Shao, Z. et al. (2024). _DeepSeekMath: Pushing the limits of mathematical reasoning in open language models_. [arXiv preprint arXiv:2402.03300v3](https://arxiv.org/abs/2402.03300).

**24 Jul 2025 - Group Sequence Policy Optimization (GSPO)**

- Zheng, C. et al. (2025). _Group Sequence Policy Optimization_. [arXiv preprint arXiv:2507.18071](https://doi.org/10.48550/arXiv.2507.18071).

**28 Jul 2025 - Geometric-Mean Policy Optimization (GMPO)**

- Zhao, Y. et al. (2025). _Geometric-Mean Policy Optimization_. [arXiv preprint arXiv:2507.20673](https://arxiv.org/abs/2507.20673).

**25 Nov 2025 - Soft Adaptive Policy Optimization (SAPO)**

- Gao, C. et al. (2025). \_Soft Adaptive Policy Optimization. [arXiv preprint arXiv:2511.20347v2](https://doi.org/10.48550/arXiv.2511.20347).

</details>
<!-- #endregion -->

---

<!-- #region Thesis -->
<details>
  <summary><h2 id="thesis">Thesis</h2></summary>

- Schulman, J. (2016). _Optimizing expectations: From deep reinforcement learning to stochastic computation graphs_ (Doctoral dissertation, University of California, Berkeley). [EECS Department, University of California, Berkeley](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-217.html).

</details>
<!-- #endregion -->

---

<!-- #region Books -->
<details>
  <summary><h2 id="books">Books</h2></summary>

- Sutton, R. S., & Barto, A. G. (2018). _Reinforcement learning: An introduction_ (2nd ed.). MIT Press.
- Goodfellow, I., Bengio, Y., & Courville, A. (2016). _Deep learning_. MIT Press.

</details>
<!-- #endregion -->

---

<!-- #region Courses -->
<details>
  <summary><h2 id="courses">Courses</h2></summary>

- [UCL COMPM050/COMPGI13 (2015): RL by David Silver](https://www.davidsilver.uk/teaching/).
- [UC Berkeley CS285 (Fall 2022): Deep RL by Sergey Levine](http://rail.eecs.berkeley.edu/deeprlcourse/).
- [Deep RL Bootcamp, Berkeley CA](https://sites.google.com/view/deep-rl-bootcamp/lectures).
- [Spinning Up in Deep RL](https://spinningup.openai.com/en/latest/).

</details>
<!-- #endregion -->

</details>
<!-- #endregion -->

---

# License

This work is licensed under a [Creative Commons Zero v1.0 Universal](LICENSE.md) license.
