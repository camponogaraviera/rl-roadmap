<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> The Reinforcement Learning Framework </h2>
</div>

# Table of Contents

- [Problem Setup](#problem-setup)
- [The RL Goal](#the-rl-goal)

# Problem Setup

<!-- MDP -->
<div align="center">
  <picture>
    <!-- dark mode -->
    <source srcset="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_white.png" width="500" alt="Light Logo">
    <!-- light mode -->
    <img src="https://github.com/camponogaraviera/rl-roadmap/blob/main/assets/mdp_black.png" width="500" alt="Dark Logo">
  </picture>
</div>

> Image showing an Agent-Environment feedback loop in the framework of a Markov Decision Process (MDP).
>
> © Image Credits: [Open AI](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html).

Reinforcement learning (RL) is a framework for sequential decision-making, often formalized as a Markov Decision Process (MDP). In practice, some settings involve partial observability, for example, a Partially Observable Markov Decision Process (POMDP) where the agent does not have access to the full state of the environment.

There are two fundamental problem setups (frameworks) in tabular rasa sequential decision-making.

- Model-based RL, a.k.a. The Planning Setup (framework):
  - A model of the environment is known (the agent knows all the rules of the game, the differential equations of motion, etc.).
  - The agent performs computations with the model (without any external interaction).
  - The agent improves its Policy function. Known as deliberation, reasoning, introspection, pondering, thought, and search.
  - There is a transition probability distribution (function) giving the conditional probability of the next state and associated reward signal given the current state-action pair.

$\quad$

- Model-free RL, a.k.a The Reinforcement Learning Setup (framework):
  - The environment is initially unknown.
  - The agent learns solely via trial-and-error interactions with the unknown environment.
  - The agent improves its Policy function.
  - There is no transition probability distribution.

In the RL setting, the environment gives a state $s_t$ and a reward signal $r_t$ to the agent, which acts $a_t$ at time step $t$ according to some Policy function $\pi(\theta)$. This process repeats in a feedback loop.

- At each time step, the agent:

  - Executes action $a_t$.
  - Receives observation $O_t = s_t$.
  - Receives scalar feedback reward signal $r_t$.

- The environment:
  - Receives action $a_t$.
  - Emits observation $O_{t+1} = s_{t+1}$.
  - Emits scalar reward signal $r_{t+1}$.

# The RL Goal

**Reward Hypothesis:** all goals can be described by the maximization of the expected cumulative reward, regardless of the return function (infinite-horizon discounted, or finite-horizon undiscounted) or the Policy (deterministic, or stochastic).

**The agent's goal (a.k.a objective) in RL** is to select a policy $\pi$ that maximizes the expected return a.k.a expected cumulative reward $J(\pi) = \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau)]$ over an episode (a.k.a trajectory or rollout). The expected return $J(\pi)$ is also known as the performance objective.

The goal can be represented by the following equation:

$$
\begin{aligned}
  \text{max } J(\pi) &=& \text{max } \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau) | \pi] \\
  &=&\text{max } \mathbb{E}_{\tau \sim \pi}\left[\sum*{t'=t}^{T \rightarrow \infty} \gamma^{t'-t} r*{t'} | \pi\right], t'-t \rightarrow n \\
  &=&\text{max } \mathbb{E}_{\tau \sim \pi}\left[\sum_{n=0}^{T \rightarrow \infty} \gamma^n r*{t+n} | \pi\right] \\
  &=& \text{max } \mathbb{E}*{\tau \sim \pi}[r*t + \gamma r*{t+1} + \gamma^2 r*{t+2} + \cdots + \gamma^{T} r*{t+T} | \pi] \in {\rm I\!R}.
\end{aligned}
$$

This can be restated in terms of the optimal Policy function $\pi^*$ as:

$$
\pi^* := \underset{\pi}{\arg\max}\ J(\pi).
$$

The expected return, considering a finite-horizon undiscounted return, is given by:

$$J(\pi) := \mathbb{E} [\mathcal{R}(\tau)] = \sum_{r \in \mathcal{R}} r \sum_{s \in s'} \rho(s', r | s, a).$$

The expected return, considering an infinite-horizon discounted return, is given by:

$$J(\pi) := \mathbb{E}_{\tau \sim \pi}[\mathcal{R}(\tau)] = \int_{\tau} \underbrace{\mathbb{P}(\tau | \pi)}_{\text{Trajectory prob.}}  \underbrace{\mathcal{R}(\tau)}_{\text{Return}}.$$

# References 

[1] [John Schulman's PhD Thesis](https://www2.eecs.berkeley.edu/Pubs/TechRpts/2016/EECS-2016-217.html).

[2] [David Silver's RL course](https://www.davidsilver.uk/teaching/).

[3] [Open AI](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html).
