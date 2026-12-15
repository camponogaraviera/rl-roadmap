<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Policy Gradient </h2>
</div>

# Table of Contents

- [About](#about)
- [RL Goal](#rl-goal)
- [Policy Gradient](#policy-gradient)
- [Algorithms](#algorithms)

# About

Policy Gradient measures the `gradient of the policy performance objective` $J(\pi_{\theta})$ with respect to the parameters $\theta$ of a parameterized Policy $\pi_{\theta}$ that is approximated/represented by a `neural network` as an expressive nonlinear function approximator. The Policy could be either `deterministic` or `stochastic`. Algorithms of this class scale well with the number of parameters.

# RL Goal

The goal of reinforcement learning is to maximize the expected cumulative reward (a.k.a. expected return) $J(\pi)$ under a policy $\pi$:

$$\text{max } J(\pi) = \text{max } \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau) | \pi].$$

In Policy Gradient algorithms, such as VPG, this can be achieved by directly updating/optimizing the parameters $\theta_t$ of the parameterized Policy $\pi_{\theta}$, computing the `gradient ascent` of the performance objective $J(\pi_{\theta})$ with respect to the Policy parameters:

```math
\begin{aligned}
\theta_{k+1} &= \theta_k + \alpha \nabla_{\theta} J(\pi_{\theta}) \big|_{\theta = \theta_k} \\
&= \theta_k + \alpha \nabla_{\theta} \mathbb{E}_{\tau \sim \pi_{\theta}}[\mathcal{R}(\tau)] \big|_{\theta = \theta_k}
\end{aligned}
```

The general form of the Policy Gradient, which follows from the **Policy Gradient Theorem** (Sutton et al., 1999), is: 

$$ 
\nabla_{\theta} J(\pi_{\theta}) = \mathbb{E}_{\tau \sim \pi_{\theta}} \sum_{t=0}^T \Phi_t \nabla_{\theta} log \left( \pi_{\theta} (a_t | s_t) \right),
$$

where $\Phi_t$ is any of the following functions:

- $\Phi_t = \sum_{t=0}^T r_t.$ Total reward of the trajectory.
- $\Phi_t = \sum_{t'=t}^T  r_t'.$ Reward following action $a_t$.
- $\Phi_t = \sum_{t'=t}^T r_t' - b(s_t).$ Baselined version.
- $\Phi_t = r_t + \gamma V^{\pi}(s_{t+1}) - V^{\pi}(s_t)$. TD error (residual).
- $\Phi_t = Q^{\pi_{\theta}} (s_t, a_t)$.
- $\Phi_t = A^{\pi_{\theta}} (s_t, a_t)$.
  
Legend:

-  $\pi_{\theta} (\cdot)$ is the parameterized Policy function represented by a neural network as an expressive nonlinear function approximation.
  
- $Q^{\pi_{\theta}}$ denotes the On-Policy Action-Value function.

- $A^{\pi_{\theta}}$ denotes the Advantage function.

- $b (s_t)$ denotes the baseline.
  
- $\alpha \in [0, 1]$ is the learning rate that determines how big the step is to update the current estimate $Q(s, a)$ towards the TD target. A larger $\alpha$ allows faster updates (but can cause instability), while a lower $\alpha=1$ leads to slower, more stable learning.
  
- $\gamma \in [0, 1]$ is the discount factor that determines the importance of future rewards relative to immediate rewards. For instance, $\gamma=0$ considers only immediate rewards (myopic agent), while $\gamma \approx 1$ gives more importance to future rewards (far-sighted agent).

---

# Policy Gradient 

Considering the infinite-horizon discounted return function $\mathcal{R}(\tau)$, the performance objective $J(\pi_{\theta})$ can be defined as the expected cumulative reward under a parameterized policy $\pi_{\theta}$, which is mathematically represented as:

$$J(\pi_{\theta}) =  \mathbb{E}_{\tau \sim \pi_{\theta}}[\mathcal{R}(\tau)] = \int_{\tau} \underbrace{\mathbb{P}(\tau | \theta)}_{\text{Trajectory prob.}}  \underbrace{\mathcal{R}(\tau)}_{\text{Return}}.$$
 
Where the probability of trajectory $\tau$ under the policy $\pi_{\theta}$ is given by

$$\mathbb{P}(\tau | \theta) = \underbrace{\rho_0(s_0)}_{\text{start-state dist.}} \prod_{t=0}^{T} \underbrace{\underbrace{\mathbb{P}(s_{t+1}|s_t,a_t)}_{\text{State transition prob.}}}_{\text{Env. model.}} \cdot \underbrace{\underbrace{\pi_{\theta}(a_t | s_t)}_{\text{Action prob.}}}_{\text{Control function.}}.$$

Decomposing the integral, one has:

$$
J(\pi_{\theta}) = 
\int_{S} \Bigg( \rho_0(s_0) \prod_{t=0}^T \mathbb{P}(s_{t+1}|s_t,a_t) \Bigg) ds
\int_{A} \Bigg( \pi_{\theta}(a_t | s_t) \mathcal{R}(\tau) \Bigg) da.
$$

This expression includes the state transition probability $\mathbb{P}(s_{t+1}|s_t, a_t)$, which represents the dynamics of the environment. In `model-based` reinforcement learning, these dynamics are **explicitly** modeled. In `model-free` reinforcement learning, there is no model of the environment, i.e., no state transition probability for planning (lookahead). Instead, algorithms of this kind (such as VPG, DDPG, TRPO, PPO, etc.) rely on sampling trajectories from the unknown environment to approximate the gradient of the policy. These trajectories are collected via trial-and-error interactions.

**Why is the state transition probability used in the derivation of the policy gradient for model-free RL?** Even though the transition probability appears in the theoretical definition of the prob. of a trajectory and the performance objective $J(\pi_{\theta})$, the policy gradient theorem reformulates the gradient into an expectation over sampled trajectories, eliminating the need for explicit knowledge or modeling of the transition probabilities. These transition probabilities are implicitly accounted for when sampling trajectories from the environment.

Legend:

- $\tau = (s_0, a_0, s_1, a_1, \dots)$ represents a trajectory (a sequence of states and actions).

- $\pi_{\theta}$ is the parameterized Policy represented by a neural network as an expressive nonlinear function approximator to estimate/represent the Policy function $\pi$, i.e., the stochastic action probability distribution, a.k.a. control function.

- $\mathbb{P(\tau | \theta)}$: is the probability of getting a trajectory $\tau$ with $T$ time steps acting according to policy $\pi_{\theta}$.

- $\mathbb{P}(s_{t+1}|s_t,a_t)$ denotes the state transition probability of ending up in the next state $s_{t+1}$ given the current state $s_t$ and action $a_t$.

- $\rho_0$ denotes the initial (start) state probability distribution. The initial state $s_0$ is sampled from the probability distribution: $s_0 \sim \rho_0(\cdot).$

- $\mathcal{R}(\tau) = \sum_{t=0}^{T} \gamma^t r_t$ is the cumulative (discounted) reward for the trajectory over an episode.

- $\gamma \in [0, 1]$ is the discount factor.

---

To compute the policy gradient numerically, one must first derive an analytical expression for the policy gradient in terms of the expected value and then sample trajectories through agent-environment interaction steps. The policy gradient reads:

```math
\begin{aligned}
\nabla_{\theta} J(\pi_{\theta}) &= \nabla_{\theta} \mathbb{E}_{\tau \sim \pi_{\theta}} \left[ \mathcal{R}(\tau) \right] && \text{(Eq. 1.1)} \\
&= \nabla_{\theta} \int_{\tau} \mathbb{P}(\tau | \theta) \, \mathcal{R}(\tau) \, d\tau && \text{(Eq. 1.2)} \\
&= \int_{\tau} \nabla_{\theta} \mathbb{P}(\tau | \theta) \, \mathcal{R}(\tau) \, d\tau && \text{(Eq. 1.3)} \\
&= \int_{\tau} \mathbb{P}(\tau | \theta) \, \nabla_{\theta} \log \mathbb{P}(\tau | \theta) \, \mathcal{R}(\tau) \, d\tau && \text{(Eq. 1.4)} \\
&= \mathbb{E}_{\tau \sim \pi_{\theta}} \left[ \nabla_{\theta} \log \mathbb{P}(\tau | \theta) \, \mathcal{R}(\tau) \right] && \text{(Eq. 1.5)} \\
&= \mathbb{E}_{\tau \sim \pi_{\theta}} \left[ \sum_{t=0}^{T} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) \, \mathcal{R}(\tau) \right] && \text{(Eq. 1.6)} \\
&\approx \frac{1}{|\mathcal{D}|} \sum_{\tau \in \mathcal{D}} \sum_{t=0}^{T} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) \, \mathcal{R}(\tau) && \text{(Eq. 1.7)}
\end{aligned}
```

Eq. 1.2 uses the definition of the expected return, noting that $\mathbb{E} [\cdot] = \int \mathbb{P}(\cdot) [\cdot]$.

<div style="background-color: green; padding: 10px; border-radius: 5px;">

**Expected value (a.k.a. population mean or weighted average)  of a distribution:**

- Expected value for **discrete variables**:
    $$\mu \doteq  \mathbb{E}[X]  \doteq \langle X\rangle = \sum_{j=1}^{\dim \Omega = d} x_jP(x_j).$$
    The expected value is not the most likely value of $X$ and may not even be a possible value of $X$, but it is bound by
    $$X_{\min} \leq\langle X\rangle\leq X_{\max}.$$

- Expected value for **continuous variables**:
    $$\langle X \rangle = \int_{-\infty}^{+\infty} x \rho(x) dx.$$
  
</div>
  
- Eq. 1.3 uses the [Leibniz integral rule](https://en.wikipedia.org/wiki/Leibniz_integral_rule) to bring the gradient symbol under the integral sign. This is possible because the integration domain (over $\tau$) does not depend on $\theta$. 
  
- Eq. 1.4 uses the log-derivative trick:

```math
\begin{aligned}
& \frac{d}{dx} \ln f(x) = \frac{1}{f(x)} \frac{d}{dx} f(x) \\
\Rightarrow \quad & \nabla_{\theta} \log \mathbb{P}(\tau | \theta) = \frac{1}{\mathbb{P}(\tau | \theta)} \nabla_{\theta} \mathbb{P}(\tau | \theta) \\
\Rightarrow \quad & \nabla_{\theta} \mathbb{P}(\tau | \theta) = \mathbb{P}(\tau | \theta) \, \nabla_{\theta} \log \mathbb{P}(\tau | \theta)
\end{aligned}
```

- Eq. 1.5 is the expectation form of Eq. 1.4 using $\mathbb{E} [\cdot] = \int \mathbb{P}(\cdot) [\cdot]$.

- Eq. 1.6, known as the `policy gradient theorem`, denotes the expected value of the **gradient of the log-probability of a trajectory**, weighted by the return $\mathcal{R}$, over all trajectories sampled i.i.d. from the policy.

<div style="background-color: green; padding: 10px; border-radius: 5px;">

**Derivation:**

```math
\begin{aligned}
\nabla_{\theta} \log \mathbb{P}(\tau | \theta) &= \nabla_{\theta} \log \left( \rho_0(s_0) \prod_{t=0}^{T} \mathbb{P}(s_{t+1} | s_t, a_t) \, \pi_{\theta}(a_t | s_t) \right) \\
&= \nabla_{\theta} \left[ \log \rho_0(s_0) + \log \prod_{t=0}^{T} \mathbb{P}(s_{t+1} | s_t, a_t) \, \pi_{\theta}(a_t | s_t) \right] \\
&= \nabla_{\theta} \left[ \log \rho_0(s_0) + \sum_{t=0}^{T} \log \Big( \mathbb{P}(s_{t+1} | s_t, a_t) \, \pi_{\theta}(a_t | s_t) \Big) \right] \\
&= \nabla_{\theta} \left[ \log \rho_0(s_0) + \sum_{t=0}^{T} \Big( \log \mathbb{P}(s_{t+1} | s_t, a_t) + \log \pi_{\theta}(a_t | s_t) \Big) \right] \\
&= \underbrace{\nabla_{\theta} \log \rho_0(s_0)}_{=0} + \sum_{t=0}^{T} \Big( \underbrace{\nabla_{\theta} \log \mathbb{P}(s_{t+1} | s_t, a_t)}_{=0} + \nabla_{\theta} \log \pi_{\theta}(a_t | s_t) \Big) \\
&= \sum_{t=0}^{T} \nabla_{\theta} \log \pi_{\theta}(a_t | s_t)
\end{aligned}
```

</div>

- Eq. 1.7 computes the empirical average (approximation) of Eq. 1.6. It is an unbiased estimator (sample mean) of the expectation $`\mathbb{E}_{\tau \sim \pi_{\theta_k}} [\cdot]`$ since trajectories are sampled i.i.d. from the policy. As the number of trajectories $|\mathcal{D}_k| \rightarrow \infty$, Eq. 1.7 converges to Eq. 1.6 due to the `law of large numbers`. The sample mean converges to the expected value as the sample size increases (law of large numbers) only if all observations (samples) in the dataset are drawn independently from the same probability distribution. In this case, the sample mean of the dataset serves as an unbiased estimator of the expected value. If sampling is biased, a large sample size will not guarantee convergence.
 
Legend:

- $\mathcal{D}_k$ denotes the set with a number $|\mathcal{D}_k|$ of trajectories sampled i.i.d from the Policy $\pi_k$ in the $k$-th iteration.
- i.i.d. means independent and identically distributed.
    - Independent: the outcome of one random variable does not affect the outcomes of the others.
    - Identically Distributed: all random variables in the collection follow the same probability distribution (e.g., same mean and variance). 

---

# Algorithms

Examples include:

- Finite Difference Methods.            
- VPG: learns a stochastic Policy in an on-policy way.
- And the following actor-critic methods: A2C, A3C, DPG, DDPG, D4PG, MADDPG, TRPO, PPG, TD3, and SVPG.
