<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Bootstrapping and Temporal Difference (TD) Learning </h2>
</div>

# Table of Contents

- [Bootstrapping](#bootstrapping)

# Bootstrapping

**In statistics**: bootstrapping refers to a statistical technique that consists of `sampling with replacement` while pretending that the sample dataset is the population dataset.

- Problem: suppose we want to estimate the average height of people in a large population. It is not feasible to measure the height of each person individually.
    - First solution: use Monte Carlo by sampling 1000 people randomly and then taking the average of the sample dataset. The mean average will be closer to the population average given the law of large numbers.
    - Second solution: use Bootstrapping. Pretend that the sample dataset is the population dataset. Then apply the Monte Carlo method, i.e., sample 1000 people randomly, and then take the average of the sample dataset. Now, repeat (say 100 times) the same procedure with replacement. In the end, there will be 100 estimates of the height. Finally, take the standard deviation from those estimates.
    
**In reinforcement learning:** bootstrapping refers to a different concept than the statistical bootstrapping technique, and it does not involve resampling data. In RL, it refers to the idea of updating an estimate based on another estimate, i.e., the agent updates its current value by using estimates/predictions of future values.

---

# Temporal Difference

Temporal Difference (TD) is a combination of Monte Carlo and Dynamic Programming (DP) methods (Sutton and Barto, Pg. 148). It is a bootstrapping method used for approximating the Action-Value $Q(s, a)$ and State-Value $V(s)$ functions defined by the Bellman equations. TD learns a guess from a guess (bootstrap), i.e., it uses the current estimate of the value function to update the value function itself, allowing for incremental updates based on sampled experiences. One advantage of TD over DP methods (value and policy iteration) is to be model-free, i.e., TD do not require a model of the environment (no transition probability).

**The generic TD update rule is:**

$$ NewEstimate ← OldEstimate + StepSize [Target − OldEstimate] $$

**The TD update rule for the Action-Value function is**: 

$$Q(s_t ,a_t) \leftarrow Q(s_t , a_t) + \alpha \delta_t,$$

Legend:

- $\alpha \in [0, 1]$ is the step size that determines how big the step is to update the current/old estimate $Q(s, a)$ towards the TD target. A larger $\alpha$ allows faster updates (but can cause instability), while a lower $\alpha$ leads to slower, more stable learning.
  
- $\delta_t = r_t + \gamma Q(s_{t+1}, a_{t+1}) - Q(s_t, a_t)$ is the TD error (residual) in the estimate.
  
- $r_t+\gamma Q(s_{t+1}, a_{t+1})$ is the TD target value for $Q(s, a)$. It provides an incremental update to improve the value function estimate based on sampled experience.

- $r_t$ is the reward from state $s_t$.
  
**The TD update rule for the State-Value function is**: 

$$V(s_t) \leftarrow V(s_t) + \alpha \delta_t.$$

Legend:

- $\alpha \in [0, 1]$ is the step size.
  
- $\delta_t = r_t + \gamma V(s_{t+1}) - V(s_t)$ is the TD error (residual) in the estimate.

- $r_t+\gamma V(s_{t+1})$ is the TD target value for $V(s)$.
