<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Policy Optimization Methods </h2>
</div>

# Table of Contents

- [About](#about)

# About

Policy Optimization Methods optimize the Policy parameters `either directly`, computing the `gradient ascent` of the performance objective $J(\pi_{\theta})$ (a.k.a. expected return under the parameterized policy), `or indirectly`, by maximizing `local approximations` of $J(\pi_{\theta})$. Algorithms of this class are compatible with nonlinear function approximators, such as multilayer perceptron neural networks (MLPs) and recurrent neural networks (LSTMs). MLP-based implementations, since they lack convolutional neural networks, are more suitable for fully observed, non-image-based RL environments. Algorithms of this class are also more stable (less variance) than Q-learning; however, they tend to be less sample efficient, as they are `almost always based on on-policy` learning. Examples of algorithms: DFO, hill climbing, finite difference methods, likelihood ratio policy gradients.

See [Derivative-free Optimization](derivative_free.md) and [Policy Gradient](policy_gradient.md).
