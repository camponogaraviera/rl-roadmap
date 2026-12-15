<div align='center'>
    <h1> Bellman Equations </h1>
</div>

# Table of Contents

- [About](#about)

# About

The Bellman equations correspond to a set of four self-consistency equations:

- **The state-value function can be decomposed into:**

```math
V^\pi(s) = \mathbb{E}_{\substack{a \sim \pi \\ s' \sim \mathcal{P}}} \left[ \mathcal{R}(s, a) + \gamma V^{\pi}(s') \mid S = s \right]
```

- **The Q-value function can be decomposed into:**

```math
Q^{\pi}(s, a) = \mathbb{E}_{s' \sim \mathcal{P}} \left[ \mathcal{R}(s,a) + \gamma \, \mathbb{E}_{a' \sim \pi} \left[ Q^{\pi}(s', a') \right] \mid S = s, A = a \right]
```

- **Bellman equation for the optimal state-value function:**

```math
V^*(s) = \max_{a} \, \mathbb{E}_{s' \sim \mathcal{P}} \left[ \mathcal{R}(s, a) + \gamma V^*(s') \mid S = s \right]
```

- **Bellman equation for the optimal Q-value function:**

```math
Q^*(s, a) = \mathbb{E}_{s' \sim \mathcal{P}} \left[ \mathcal{R}(s,a) + \gamma \max_{a'} Q^*(s', a') \mid S = s, A = a \right]
```

The Bellman equation provides the recursive relationship for $Q(s, a)$ and $V(s)$. However, in practice, Temporal Difference (TD) methods are often used to estimate these values numerically.

---

- **Bellman backup:** is the term on the right-hand side (RHS) of the Bellman equation.

**Proof:**

```math
\begin{align}
V(s) &= \mathbb{E} [\mathcal{R}_t| S_t = s] \\
&= \mathbb{E} [r_t + \gamma r_{t+1} + \gamma^2 r_{t+2} + \gamma^3 r_{t+3} + ... | S_t = s] \\
&= \mathbb{E} [r_t + \gamma (r_{t+1} + \gamma r_{t+2} + \gamma^2 r_{t+3} + ...) | S_t = s] \\
&= \mathbb{E} [r_t + \gamma \mathcal{R}_{t+1} | S_t = s] \\
&= \mathbb{E} [r_t| S_t = s] + \mathbb{E}[\gamma \mathcal{R}_{t+1} | S_t = s] \ \color{green}{\text{(using property 1).}} \\
&= \mathbb{E} [r_t| S_t = s] + \gamma \mathbb{E}[\mathcal{R}_{t+1} | S_t = s] \ \color{green}{\text{(using property 2).}}\\
&= \mathbb{E} [r_t| S_t = s] + \gamma V(S*{t+1}) \ \color{green}{\text{(using the definition of state-value function).}}\\
&= \mathbb{E} [r_t | S_t = s] + \mathbb{E}[\gamma V(S*{t+1})| S*t = s] \ \color{green}{\text{(using property 3).}}\\
&= \mathbb{E} [r_t + \gamma V(S*{t+1}) | S_t = s] \ \color{green}{\text{(using property 1).}}
\end{align}
```

---

Where it was used $\mathbb{E}[G_{t+1}|S_t=s] = V(S_{t+1})$ and the following properties:

1. The expected value of a sum is the sum of the expectations:

$$\mathbb{E}[X+Y] = \mathbb{E}[X]+ \mathbb{E}[Y].$$

2. The expected value with a constant is the constant multiplied by the expected value:

$$\mathbb{E}(\gamma X) = \gamma \mathbb{E}(X).$$

3. [Law of iterated expectations a.k.a law of total expectation](https://en.wikipedia.org/wiki/Law_of_total_expectation): the expected value of an expected value is

$$\mathbb{E}[\mathbb{E}[X]]=\mathbb{E}[X],$$

with consequences such as $$\mathbb{E}(2X\mathbb{E}(X)) = 2E(X\mathbb{E}(X))=2\mathbb{E}(X)\mathbb{E}(X),$$

which can be used to prove the identity

$$\text{Var}(X) = \mathbb{E}((X-\mathbb{E}(X))^2) = \mathbb{E}(X^2) - (\mathbb{E}(X))^2.$$

---

Using the Bellman equation, one can write:

$$V(s)= r +\gamma \sum_{s' \in S} \mathcal{P}{ss'}V(S'),$$

and also

$$V= r+\gamma \mathcal{P}V.$$

This is a linear equation whose solution is also the solution for the MDP:

```math
\begin{align}
V &= r+\gamma \mathcal{P}V \\
&\implies r = V-\gamma \mathcal{P}V \\
&\implies r = (\mathcal{I}-\gamma \mathcal{P})V \\
&\implies (\mathcal{I}-\gamma \mathcal{P})^{-1} r = (\mathcal{I}-\gamma \mathcal{P})^{-1}(\mathcal{I}-\gamma \mathcal{P})V = V
\end{align}
```

The computational complexity for calculating the inverse matrix is $\mathcal{O}(n^3)$, meaning that a direct solution is only possible for small MRPs.

---

The Bellman Optimality Equation is non-linear and, therefore, cannot be solved by linear algebra methods such as the previous matrix inversion. And, in general, it has no [closed-form solution](https://en.wikipedia.org/wiki/Closed-form_expression). To solve this recursive equation, one needs iterative methods such as dynamic programming (Value iteration and Policy iteration.

Algorithms that use the Bellman equation are:

- **Value iteration (on-Policy learning).**
- **Policy iteration (on-Policy learning).**
- **Q-learning (almost always off-policy learning).**
- **Sarsa (on-Policy learning).**
- **DQN (off-Policy).**
- **DDPG (off-Policy):** uses temporal difference to estimate the target Q-value derived from the Bellman equation.
- **PPO (on-Policy):** uses temporal difference to estimate the Generalized Advantage Estimate (GAE) based on the State-Value function as a baseline defined by the Bellman equation.
