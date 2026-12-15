<div align='center'>
    <h1> Advantage Function </h1>
</div>

# Table of Contents

- [Definition](#definition)
- [Computation](#computation)

# Definition

The advantage function measures how much better an action $a_t$ is compared to the average action in state $s_t$. It quantifies the relative value of taking a specific action $a_t$ (not necessarily from the Policy) in a given state $s_t$ compared to the expected value of all possible actions in that state. For this purpose, the advantage function is defined as the difference between the on-policy Action-Value function and the baseline estimate (usually the on-policy State-Value function):

$$A^{\pi}(s_t, a_t) = Q^{\pi}(s_t, a_t) - V^{\pi}(s_t).$$

- If $A^{\pi}(s_t, a_t) > 0$ (action better than average), the policy gradient is positive $\rightarrow$ the optimizer will increase the log probability of the action.
- If $A^{\pi}(s_t, a_t) < 0$ (action worse than average), the policy gradient is negative $\rightarrow$ the optimizer will decrease the log probability of the action.

- Key Takeaways
  - Explicitly highlights actions that perform better than the baseline, encouraging the agent to exploit high-reward actions. Since it provides relative (not absolute) action quality, it can also help exploration by emphasizing underrated actions that may have been overlooked. This facilitates the exploration-exploitation trade-off.
  - Helps to stabilize learning by comparing the action's value $Q(s, a)$ to the state's average value $V(s)$, providing a more accurate estimate of the value of actions.
  - Reduces variance in policy gradient updates (e.g., VPG).
  - Used in PPO with clipping to stabilize updates.

---

# Computation

The computation of the advantage function relies on the Bellman equation to define $Q^{\pi}(s_t, a_t)$ and $V^{\pi}(s_t)$. However, in practice, these values are estimated either via `Monte Carlo` or `Temporal Difference (TD) learning` using sampled experiences.

Vanilla Policy Gradient (VPG) algorithms use the Full Monte Carlo return to estimate the advantage function, as follows:

$$A^{\pi}(s_t, a_t) = G_t - V^{\pi}(s_t)  = \sum_{k=t}^T \gamma^{k-t}r_k - V^{\pi}(s_t).$$

Where $G_t$ is the return (cumulative reward) from time step $t$ onwards.

Actor-Critic algorithms use Temporal Difference (TD) learning to estimate the advantage function.

**The generic TD update rule is:**

$$ NewEstimate ← OldEstimate + StepSize [Target - OldEstimate] $$

**The TD for the Advantage function in actor-critic algorithms is**:

$$A(s_t ,a_t) \leftarrow A(s_t , a_t) + \alpha \delta_t.$$

Modern actor-critic algorithms (e.g., A3C, PPO) avoid maintaining separate advantage estimates and instead use a one-step estimate of the advantage with TD errors on the fly:

$$A(s_t ,a_t) \approx \delta_t.$$

Legend:

- $\alpha \in [0, 1]$ is the step size that determines how big the step is to update the current/old estimate $A(s_t, a_t)$ towards the TD target. A larger $\alpha$ allows faster updates (but can cause instability), while a lower $\alpha$ leads to slower, more stable learning.

- $\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ is the TD error (residual), which is the difference between the TD target value and the current estimate of the value function. It measures how much the current estimate deviates from the expected value of the next state.

- $r_t+\gamma V(s_{t+1})$ is the TD target value for $V(s)$.

**The TD update rule for the Generalized Advantage Estimate (GAE) is**:

```math
\begin{aligned}
A_t^{\text{GAE}}(s_t, a_t) := \sum_{i=0}^{T} (\gamma \lambda)^i \, \delta_{t+i} = \delta_t + (\gamma \lambda)\, \delta_{t+1} + \cdots = \delta_t + (\gamma \lambda)\, A_{t+1}^{\text{GAE}}
\end{aligned}
```

Legend:

- $\gamma \in [0, 1]$ is the discount factor that determines the importance of future rewards relative to immediate rewards. For instance, $\gamma=0$ considers only immediate rewards (myopic agent), while $\gamma \approx 1$ gives more importance to future rewards (far-sighted agent).
- $\lambda$ is a parameter used to reduce the variance (~0.95).
