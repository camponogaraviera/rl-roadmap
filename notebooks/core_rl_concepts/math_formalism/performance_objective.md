<div align='center'>
    <h1> Performance Objective </h1>
</div>

# Table of Contents

- [About](#about)

# About

**Note: the following definition, using the integral sign $\int (\cdot)$, consider the infinite-horizon discounted return function. For the finite-horizon undiscounted return, one should replace the integral sign by the summation sign $\sum (\cdot)$.**

In the framework of model-based RL, where a state transition probability distribution is known, the performance objective can be written as:

$$J(\pi_{\theta}) =  \mathbb{E}_{\tau \sim \pi_{\theta}}[\mathcal{R}(\tau)] = \int_{\tau} \underbrace{\mathbb{P}(\tau | \theta)}_{\text{Trajectory prob.}} \underbrace{\mathcal{R}(\tau)}_{\text{Return}}.$$

Every model-based RL framework has a transition probability function, and every trajectory has an associate probability and cumulative reward (return). **If both the environment transitions and the Policy function are stochastic** (given by a probability distribution), the probability of a trajectory with $T$ time steps under a parameterized Policy $\pi$ can be written as:

$$\mathbb{P}(\tau | \theta) = \underbrace{\rho_0(s_0)}_{\text{start-state dist.}} \prod_{t=0}^{T} \underbrace{\underbrace{\mathcal{P}(s_{t+1}|s_t,a_t)}_{\text{State transition prob.}}}_{\text{Env. model.}} \cdot \underbrace{\underbrace{\pi_{\theta}(a_t | s_t)}_{\text{Action prob.}}}_{\text{Control function.}}.$$

Legend:

- $\tau = (s_0, a_0, r_0, s_1, a_1, r_1, \dots)$ represents a trajectory, i.e., a sequence of states, actions, and rewards.
- $\pi_{\theta}$ is the parameterized Policy represented by a neural network as the expressive nonlinear function approximator to estimate/represent the Policy function $\pi$, i.e., the stochastic action probability distribution a.k.a control function.
- $\rho_0$ denotes the initial (start)-state probability distribution.
- $s_0$ denotes the initial state sampled from the probability distribution: $s_0 \sim \rho_0(\cdot)$.
- $\mathcal{R}(\tau) = \sum_{t=0}^{T} \gamma^t r_t$ is the cumulative (discounted) reward for the trajectory over an episode.
- $\mathbb{P(\tau | \pi)}$: is the probability of getting a trajectory $\tau$ with $T$ time steps acting according to policy $\pi$.
- $\mathcal{P}(s_{t+1}|s_t,a_t)$ denotes the stochastic state transition probability distribution a.k.a the environment model.
