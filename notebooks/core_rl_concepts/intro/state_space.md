<div align='center'>
    <h1> Introduction to Reinforcement Learning </h1>
    <h2> State Space and Observation </h2>
</div>

# Table of Contents

- [State space](#state-space)
- [Observation](#observation)
  - [Fully Observable Environments](#fully-observable-environments)
  - [Partially Observable Environments](#partially-observable-environments)

# State space

The **State space ($S$)** is the set of all possible states of the environment.

The state can be deterministic, i.e., the next state is completely determined by the current state and action:

$$s_{t+1} = f(s_t, a_t) \in {\rm I\!R}^{d_s} \text{ (For a deterministic environment)}.$$

The state can be stochastic, i.e., the next state is randomly sampled from a probability distribution:

$$s_{t+1} \sim \mathbb{P}(r_{t+1}, s_{t+1} | s_t, a_t) \in {\rm I\!R}^{d_s} \text{ (For a stochastic environment)}.$$

Where $\mathbb{P}(r_{t+1}, s_{t+1} | s_t, a_t)$ is the state transition probability distribution.

# Observation

The **Observation space ($O_t$)** is the set of all possible observations that the agent can receive from the environment.

## Fully Observable Environments

In **fully observable environments**, the observation space is equivalent to the state space, i.e., the observation that the agent sees is equal to the environment state and the agent state:

$$O_t = S^e_t = S^a_t.$$

The environment state ($S_t^e \in S$) is the private representation of the environment. The environment can be at only one state at a given time step.

## Partially Observable Environments

In **partially observable environments**, the observation space is a subset of the state space:

$$O_t \subseteq S^e_t.$$

In this case, the agent must construct its own state representation $S_t^a$.

- The 1st approach or naive approach considers the agent state as the whole history: $S_t^a = \mathcal{H}_t$.

- The 2nd approach uses Beliefs of environment state (bayesian approach), i.e., builds a probability distribution for the agent state:

$$S_t^a = [\mathbb{P}(S_t^e = s^1), \cdots, \mathbb{P}(S_t^e = s^n)].$$

Where $S_t^e$ is a vector of probabilities of finding the environment state in the state $s^1$ to $s^n$.

- The 3rd approach uses a recurrent neural network:

$$S_t^a = \sigma(S_{t-1}^a W_s + O_t W_o).$$
