<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> Action Space </h2>
</div>

# Table of Contents

- [Definition](#definition)
- [Action Space Types](#action-space-types)
- [Action Selection](#action-selection)

# Definition

- **Action space ($A$):** is the set of all possible actions the agent can select at each time step.

- **Action ($a_t \in A$):** The agent's decision making in the env. The environment goes from state $s_t$ to state $s_{t+1}$ under action $a_t$. The agent can `act randomly` or `act greedily`.

# Action Space Types

- **Discrete action space:** allows only a `limited number of actions` (Atari, Go, Chess, left or right in the cart-pole env.).

- **Continuous action space:** allows a `continuous range of actions` (turning the wheel of a self-driving car). Here, actions are encoded as real-valued vectors.

# Action Selection

For either a discrete or continuous action space, actions are obtained from the Policy function according to:

$$a_t = \pi(s_t) \equiv \mu(s_t) \in {\rm I\!R}^{d_a} \text{ (Action for a deterministic policy)}.$$
$$a_t \sim \pi(\cdot | s_t) = \mathbb{P}[A_t = a_t | S_t = s_t] \in {\rm I\!R}^{d_a} \text{ (Action sample for a stochastic policy)}.$$

And for parameterized policies:

$$a_t = \pi_{\theta}(s_t) \equiv \mu_{\theta}(s_t) \in {\rm I\!R}^{d_a} \text{ (Action for a parameterized deterministic policy)}.$$
$$a_t \sim \pi_{\theta}(\cdot | s_t) = \mathbb{P}[A_t = a_t | S_t = s_t] \in {\rm I\!R}^{d_a} \text{ (Action sample for a parameterized stochastic policy)}.$$

In value-based reinforcement learning methods, where the policy is not explicitly learned, actions are typically selected by computing the maximum over $Q$-values:

```math
a(s_t) = \underset{a}{\arg\max}\; Q(s_t, a_t) \quad \text{(Discrete action space)}
```

```math
a(s_t) \approx \underset{a}{\arg\max}\; Q(s_t, a) = \mu(s_t) \quad \text{(Continuous action space)}
```

This results in an implicit greedy policy, which is deterministic. However, exploration strategies such as $\epsilon$-greedy use a stochastic policy.
