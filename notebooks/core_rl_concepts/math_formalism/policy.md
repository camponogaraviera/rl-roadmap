<div align='center'>
    <h1> Policy </h1>
</div>

# Table of Contents

- [About](#about)

# About

- **Policy $\pi$:** is a function that maps a state to an action (deterministic policy) or to a probability distribution over actions (stochastic policy). The agent's goal is to find the optimal Policy, i.e., the one that maximizes the expected cumulative (usually discounted) reward. The Policy can be encoded by a `simple function`, a `lookup table` (e.g., tabular methods such as policy iteration), or a `parameterized neural network` $\pi_{\theta}$ (e.g., VPG, AC, etc.). In value-based methods, the Policy is implicit: it is derived from a learned action-value function, stored either in a table (e.g., SARSA, Q-learning) or in a neural network $Q_{\theta}$ (e.g., DQN). The mapping is denoted by:

$$ \pi: S \rightarrow A \quad \text{(deterministic)}, \qquad \pi: S \rightarrow \Delta(A) \quad \text{(stochastic)},$$

where $\Delta(A)$ denotes the set of probability distributions over the action space $A$.

- **Target Policy** $\pi$: is the Policy being evaluated and improved, i.e., the Policy that the agent learns.

- **Behaviour Policy** $b$: is the Policy used for action selection, i.e., to interact with the environment and collect data. In off-policy learning, $b$ may differ from $\pi$. In on-policy learning, $b = \pi$.

- **Deterministic Policy** ($\mu(s_t)$): is a policy that always gives the same action for the same input state. The action is computed according to:

$$a_t = \mu(s_t) \in A,$$

where $A \subseteq {\rm I\!R}^{d_a}$ for a continuous action space of dimension $d_a$.

- **Stochastic Policy** ( $\pi(a_t |s_t)$ ): is a conditional probability distribution over actions, from which actions are sampled according to:

$$a_t \sim \pi(\cdot |s_t).$$

For a discrete action space, $\pi(a |s)$ is the probability of selecting action $a$ in state $s$:

$$\pi(a |s) = \mathbb{P}[A_t = a | S_t = s] \in [0, 1], \qquad \sum_{a \in A} \pi(a |s) = 1.$$

For a continuous action space, $\pi(a |s) \geq 0$ is a probability density, which integrates to one over $A$ and can take values greater than one.

The two most common types of stochastic policies are the `categorical policies` and the `diagonal Gaussian policies`.

- **Policy in Q-learning:** the optimal policy is greedy with respect to the optimal action-value function:

$$\pi^*(s) = \underset{a}{\text{arg max}} \ Q^* (s, a).$$

During training, the target policy is greedy with respect to the current estimate $Q$, while the behaviour policy is typically $\epsilon$-greedy to ensure exploration.

---

- **Parameterized Deterministic Policy ( $\mu_{\theta}(s_t)$ ):** The policy is represented by a neural network (NN), typically for a continuous action space. The action is computed according to: $$a_t = \mu_{\theta}(s_t) \doteq \mu (s_t | \theta) \in {\rm I\!R}^{d_a}.$$
  - **Discrete action space:** in practice, it is more common to use stochastic policies for discrete action spaces and deterministic policies for continuous action spaces.
  - **Continuous action space:** in Actor-Critic NNs, the final layer of the Actor network would have $n$ neurons, corresponding to an $n$-dimensional action vector ($n = d_a$). For example, each component of the vector could be a torque applied to a joint (actuator) of a robotic arm with values in the range $(-1,1)$. The final layer usually has a `Tanh activation function`, which bounds each component to $(-1,1)$ and can be rescaled to the actual action limits. A `linear activation function` can also be used, but it does not bound the actions, so they may need to be clipped. The Critic network takes the state and the action as input, and its final layer would have only one neuron (and a linear activation function) corresponding to the State-Action value.
    - Since the policy is deterministic, exploration is achieved by adding noise to the action during training.
    - `Algorithms:` DDPG, TD3 (which uses two Critic networks).

---

- **Parameterized Stochastic Policy** ( $\pi_{\theta}(\cdot |s_t)$ ): the policy is represented by a neural network (NN) for either a discrete or continuous action space. The NN outputs the parameters of a conditional distribution over actions. The action is sampled according to: $$a_t \sim \pi_{\theta}(\cdot |s_t) \doteq \pi(\cdot |s_t, \theta), \qquad a_t \in A.$$
  - **Categorical Policy (discrete action spaces):** uses a neural network (NN) that maps input states to a vector of logits, one for each action, followed by a `softmax activation function` to convert logits into probabilities (categorical distribution). Just like in a classifier, the `number of neurons in the last layer of the neural network is equal to the number of actions`.
    - `Algorithms:` VPG, TRPO, PPO, A2C.

  - **Diagonal Gaussian Policy (continuous action spaces):** uses a neural network that takes a state $s$ as input and outputs the parameters of a Gaussian distribution: the `mean value` $\mu_{\theta}(s)$ (the center of the distribution) and the `log standard deviation` $\log \sigma_{\theta}(s) \in (-\infty, \infty)$ (representing the degree of stochasticity of the action). The standard deviation determines the spread of the distribution and is used to build its diagonal covariance matrix, $\Sigma_{\theta}(s) = \text{diag}(\sigma_{\theta}^2(s))$.
    - In many implementations (e.g., of TRPO and PPO), $\log \sigma$ is a standalone learnable parameter vector that does not depend on the state. In others (e.g., SAC), it is an output of the neural network.
    - The activation function for the mean is often `Linear` or `Tanh`. Note that `Tanh` constrains only the mean, not the sampled action, which can still fall outside the range (e.g., -1 to 1) once noise is added. To bound the action itself, either clip it or apply `Tanh` to the sample (see the squashed Gaussian below).
    - For the neural network to output $\log \sigma$, the activation function should be `Linear`. Using $\log \sigma$ leaves the output unconstrained, since $\sigma = \exp(\log \sigma)$ is always positive. In practice, $\log \sigma$ is often clamped (e.g., to $[-20, 2]$) for numerical stability. For sampling actions, an `Exponential` function should be applied to transform the output back into $\sigma$.
    - For the neural network to output $\sigma$ directly, the activation function should be `Softplus`. This activation ensures that $\sigma$ is positive.
    - The action is sampled according to: $$a = \mu_{\theta}(s) + \sigma_{\theta}(s) \odot \epsilon .$$
      - $\mu_{\theta}(s)$ denotes the mean value vector.
      - $\sigma_{\theta}(s)$ denotes the standard deviation vector without the log.
      - $\epsilon \sim \mathcal{N}(0, I)$ denotes a vector of noise from a spherical Gaussian distribution.
      - $\odot$ denotes the element-wise product between two vectors (Hadamard product).
    - **Squashed Gaussian:** to keep actions within $(-1,1)$, SAC applies `Tanh` to the Gaussian sample $u$: $$a = \tanh(u), \qquad u = \mu_{\theta}(s) + \sigma_{\theta}(s) \odot \epsilon .$$ The log-probability must then be corrected with the change-of-variables formula: $$\log \pi_{\theta}(a |s) = \log \mathcal{N}(u; \mu_{\theta}(s), \Sigma_{\theta}(s)) - \sum_{i=1}^{d_a} \log \left(1 - \tanh^2(u_i)\right).$$
    - **Example -** Consider, for example, the problem of a self-driving car where actions such as Steering Angle and Throttle are modeled as continuous values. A Parameterized Stochastic Policy network with a state-dependent standard deviation would contain two pairs of neurons in the last layer. Each pair contains one neuron for the mean and another for the log standard deviation. With a state-independent standard deviation, the last layer would contain only the two neurons for the means.
    - `Algorithms:` VPG, TRPO, PPO, A2C, SAC (squashed Gaussian).
