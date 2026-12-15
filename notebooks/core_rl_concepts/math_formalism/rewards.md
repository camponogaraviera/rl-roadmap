<div align='center'>
    <h1> Reward Model, Reward Function, and Return </h1>
</div>

# Table of Contents

- [Reward Model](#reward-model)
- [Reward Function](#reward-function)
- [Return](#return)

# Reward Model

The **reward model** ($\mathcal{R}$) predicts the next (immediate) reward signal. Gives the expected reward given the current state and action.

$$\mathcal{R}_s^a = \mathbb{E}\Big[R (\tau) = G_t | S = s_t, A = a_t\Big] \in {\rm I\!R}.$$

# Reward Function

The **Reward function ($\mathcal{R}_{t}$)** computes the reward signal, a scalar feedback value from the environment after taking action $a_t$ in state $s_t$ and transitioning to state $s_{t+1}$

$$r_{t} := \mathcal{R}(s_t, a_t, s_{t+1}) \in {\rm I\!R}.$$

# Return

The **Return ($G_t$)** is the sum of rewards accumulated over one episode (or trajectory) starting from time step $t$ onwards. The agent's goal is to maximize the expected return or cumulative reward.

- **Finite-horizon undiscounted return of trajectory $\tau$:** $$\mathcal{R}(\tau) \doteq G_t := \sum_{t=0}^{T-1} r_t \in {\rm I\!R},$$ where $T$ is the number of time steps in the episode.

- **Finite-horizon discounted return of trajectory $\tau$:** $$\mathcal{R}(\tau) \doteq G_t :=  \sum_{t'=t}^{T-1} \gamma^{t'-t} r_t' \in {\rm I\!R}.$$

- **Infinite-horizon discounted return for a trajectory $\tau$:** $$\mathcal{R}(\tau) \doteq G_t := \sum_{n=0}^{\infty} \gamma^n r_{t+n+1} \in {\rm I\!R} = r_{t+1} + \gamma G_{t+1} \text{ (via Recursion).}$$

**The discount factor ($\gamma \in [0, 1]$)** is a scalar parameter used to guarantee the convergence of the infinite series above. It determines the importance of future rewards relative to immediate rewards. For instance, $\gamma=0$ considers only immediate rewards (myopic agent), while $\gamma \approx 1$ gives more importance to future rewards (far-sighted agent).
