<div align='center'>
    <h1> Mathematical Formalism of Reinforcement Learning </h1>
    <h2> State Transition Probability Distribution </h2>
</div>

# Table of Contents

- [State Transition Model](#state-transition-model)
- [Transition Probability Distribution](#transition-probability-distribution)

# State Transition Model

The **state transition model** ($\mathcal{P}$) predicts the next state, i.e., the environment dynamics. It gives the probability of being in the next state given the previous state and action. The agent can learn the transition probability distribution:

$$\mathcal{P}_{ss'}^a = \mathbb{P}\Big[S' = s' =| s_{t+1} | S=s_t, A=a_t\Big] \in {\rm I\!R}^{d}.$$

# Transition Probability Distribution

The **transition probability distribution** ($\mathcal{P}$) is a function that gives the conditional probability of ending up in state $s_{t+1}$ with reward signal $r_{t+1}$ after taking action $a_t$ in state $s_t$. It can be encoded as a matrix of real numbers. 

This can be mathematically represented by:

$$\mathcal{P}(S) = \mathbb{P}(r_{t+1}, s_{t+1} | s_t, a_t) \in {\rm I\!R}^{d}.$$

Every model-based RL framework has a transition probability function, while model-free RL does not.

The **initial (start)-state distribution** is the initial state $s_0$ is sampled from a probability distribution $\rho_0$.

$$s_0 \sim \rho_0(\cdot).$$

The squiggle sign $\sim$ (tilde) reads `"sampled from"`.
