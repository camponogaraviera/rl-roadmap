<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Epsilon-greedy Policy </h2>
</div>

# Table of Contents

- [About](#about)

# About

The $\epsilon$-greedy policy is used in discrete action spaces.

**Algorithm (adapted from Hado van Hasselt, UCL):**

- Generate a random number $\epsilon \in [0,1]$.

- Sample a greedy action (exploitation) with probability $1-\epsilon$:

```math
a(s_t) = \arg\max_{a \in A} Q_{\tau}(s_t, a) \quad \text{(discrete action space)}.
```

```math
a(s_t) \approx \text{arg} \ Q(s_t, \mu(s_t)) \text{ (Continuous Action space)}.
```

- Else, sample a random action (exploration) with probability $\epsilon$.

**Note:** to improve exploration, the parameter $\epsilon$ can be decreased over time (epsilon decay). A constant $\epsilon$ may lead to suboptimal action (linear expected total regret).


Summary:

- The greedy policy is deterministic.

- $\epsilon$-greedy policy is stochastic.
 
```math
\pi_t(a_t) =
\begin{cases}
  (1-\epsilon) + \dfrac{\epsilon}{|A|}, & \text{if } Q_{\tau}(s_t, a_t) = \max_{b \in A} Q_{\tau}(s_t, b), \\
  \dfrac{\epsilon}{|A|}, & \text{otherwise.}
\end{cases}
```

Even though DQN uses $\epsilon$-greedy policy (stochastic) during exploration, the policy produced by DQN after training (used in production/deployment) is deterministic. 
