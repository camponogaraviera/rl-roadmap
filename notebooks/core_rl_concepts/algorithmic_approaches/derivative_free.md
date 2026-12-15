<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Derivative-free Optimization </h2>
</div>

# Table of Contents

- [About](#about)
- [Algorithms](#algorithms)

# About

Derivative-free Optimization (DFO), a.k.a. evolutionary algorithms, treats the entire process of reward generation as a black box and optimizes over the policy parameter vector $\theta_i$ (that follows some distribution such as a Gaussian) to maximize the return. The inputs ($\theta_i$) to the black box can be chosen; the outputs (rewards) can only be observed. Algorithms of this class do not scale well with the number of parameters.

---

# Algorithms

Examples include:

- Cross-Entropy Method (CEM): learns a parameterized Policy with a neural network without backpropagation.
