<div align='center'>
    <h1> Algorithmic Approaches </h1>
    <h2> Model-based Reinforcement Learning Algorithms </h2>
</div>

# Table of Contents

- [About](#about)

# About

In model-based RL, there is a model of the environment for planning (lookahead), i.e., a function to predict future situations (state transitions and rewards) without interacting with the environment. Although the agent uses a learned model to plan and optimize its policy, it `still requires trial-and-error interactions` with the environment for exploration. Algorithms of this kind are `more sample-efficient`. The agent can learn either the `Policy` and/or the `Value function`.

Model-based algorithms include [Policy Iteration](policy_iteration.md) and [Value Iteration](value_iteration.md) algorithms.
