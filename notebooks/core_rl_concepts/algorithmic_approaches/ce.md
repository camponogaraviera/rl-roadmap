<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Cross Entropy Method (CEM) </h2>
</div>

# Table of Contents

- [About](#about)
- [Algorithm](#algorithm)

# About

Gradient-based reinforcement learning might be overkill for some tasks. Therefore, it is worth first investigating derivative-free optimization algorithms such as the Cross-Entropy Method (CEM).

The Cross-Entropy Method (CEM) is one example of an evolutionary algorithm that works with Gaussian distributions through successful updates of the mean and variance. CEM shows better performance in the game Tetris (used as a task benchmark) than Policy Gradient Methods. This may be due to the discount factor that limits the scalability of the action space since future rewards are less valuable.

---

# Algorithm

---
**Pseudocode: Cross-Entropy Method Algorithm (adapted from John Schulman)**

---

- Input: initialize two $d$-dimensional vectors: generate a Gaussian distribution with mean $\mu \in \mathbb{R}^d$, and standard deviation $\sigma \in \mathbb{R}^d$.

- for iteration = 1, 2, ... , n do:

    - Collect $n$ samples $\theta_i$ (the weights, a.k.a. parameters of the Policy) from the Gaussian distribution, i.e., $\theta_i ∼ N(μ, diag(σ))$.
    
    - Run one episode with each $\theta_i$ and collect the return $R_i \sim \theta_i$.
    
    - Select the top $p$% of samples (e.g., $p = 20$) and store them in an "elite set".
    
    - Fit a Gaussian distribution, with diagonal covariance, to the elite set, obtaining the new mean $\mu$ and standard deviation $\sigma$.
    
- end for.

- Return the final mean $\mu$.

---
