<div align='center'>
    <h1> Value Functions </h1>
</div>

# Table of Contents

- [About](#about)

# About

The value function gives the expected cumulative future reward, a.k.a. expected (average) return, an agent can get if starting from state $s_t$ and acting according to actions $a_t$ sampled from a parameterized policy. The expectation is used to yield a normalized estimate of the reward. There are four types of value functions, as outlined below.

**Note:** value functions with `time-dependence` denote the use of `finite-horizon undiscounted return`, while value functions `without time-dependence` denote the use of `infinite-horizon discounted return`.

---

- **Action-Value Function a.k.a. state-action value function $Q^{\pi}(s, a)$:** gives the expected cumulative future reward, a.k.a. expected return, an agent will get if starting from state $s_0=s$, taking arbitrary action $a_0=a$ (not necessarily from the Policy), and always acting under Policy $\pi$ thereafter. In other words, it evaluates how good action $ a \ in A$ is in state $s \in S$.

$$Q^{\pi}(s, a): S \rightarrow {\rm I\!R} \text{ (the mapping)}.$$
$$Q^{\pi}(s, a) := \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau) | s_0 = s, a_0 = a].$$

When the Policy function is implicit, i.e., when the agent does not have direct access to the Policy, actions are computed from the $Q$-value according to:

$$
a(s) = \arg\max_{a} Q(s,a)
\qquad \text{(Discrete Action Space)}
$$

$$
a(s) \approx \arg\max_{a} Q(s,\mu(s))
\qquad \text{(Continuous Action Space)}
$$

In this case, the Policy $\mu(s)$ is deterministic.

---

- **State-Value Function $V^{\pi}(s_t)$:** gives the expected cumulative future reward a.k.a expected return an agent will get from state $s_0$ onwards while acting according to Policy $\pi$.

$$V^{\pi}(s): S \rightarrow {\rm I\!R} \text{ (the mapping)}.$$
$$V^{\pi}(s) := \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau) | s_0 = s].$$
$$V^{\pi}(s) := \mathbb{E}_{a \sim \pi}[Q^{\pi}(s, a)].$$

- **Optimal Action-Value Function $Q^*(s, a)$:** gives the expected cumulative future reward a.k.a expected return an agent will get if starting from state $s_0=s$, taking arbitrary action $a_0 = a$, and then forever acting under the optimal Policy.

$$
Q^*(s, a) := \underset{\pi}{\max} \ \mathbb{E}_{\tau \sim \pi} [\mathcal{R}(\tau) \mid s_0 = s, a_0 = a].
$$

$$
a^*(s) = \max Q(s,a)
$$

- **Optimal State-Value Function $V^*(s_t)$:** gives the expected cumulative future reward a.k.a expected return from state $s_t = s$ onwards while acting according to the optimal Policy.

$$
V^*(s) := \max_{\pi} \mathbb{E}_{\tau \sim \pi} \left[ \mathcal{R}(\tau) \mid s_0 = s \right].
$$

$$
V*(s) = max_a Q*(s, a)
$$
