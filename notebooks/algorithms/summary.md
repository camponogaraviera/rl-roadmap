<div align="center">
  <h1> 3. Reinforcement Learning Algorithms </h1>
  <h2> Summary </h2>
</div>

<table>
  <thead>
    <tr>
      <th>Feature / Algorithm</th>
      <th>Vanilla Policy Gradient (VPG)</th>
      <th>Deep Deterministic Policy Gradient (DDPG)</th>
      <th>Proximal Policy Optimization (PPO)</th>
      <th>Group Relative Policy Optimization (GRPO)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>On-policy / Off-policy</strong></td>
      <td>On-policy.</td>
      <td>Off-policy.</td>
      <td>On-policy.</td>
      <td>On-policy.</td>
    </tr>
    <tr>
      <td><strong>Policy type</strong></td>
      <td>Stochastic.</td>
      <td>Deterministic.</td>
      <td>Stochastic.</td>
      <td>Stochastic and Deterministic.</td>
    </tr>
    <tr>
      <td><strong>Critic Network</strong></td>
      <td>Optional. If using baseline <code>V<sub>φ</sub>(s)</code>.</td>
      <td>Yes. Predicts the action-value function <code>Q(s, a)</code>. Input: state + action. Output: Q-value.</td>
      <td>Yes. Predicts the state-value function <code>V(s)</code>. Input: state only. Output: value.</td>
      <td>None.</td>
    </tr>
    <tr>
      <td><strong>Baseline</strong></td>
      <td>Optional. The Critic <code>V<sub>φ</sub>(s)</code> predicts the state-value function <code>V(s)</code>.</td>
      <td>None. Policy gradient uses <code>∇<sub>θ</sub> Q(s,a)</code> instead of <code>A<sup>π<sub>θ</sub></sup>(s,a)</code>.</td>
      <td>Yes. The Critic <code>V<sub>φ</sub>(s)</code> predicts the state-value function <code>V(s)</code>.</td>
      <td>Yes. Estimated from the average reward of multiple sampled outputs (group scores).</td>
    </tr>
    <tr>
      <td><strong>Advantage</strong></td>
      <td>Yes. <code>A<sup>π<sub>θ</sub></sup>(s,a) = G<sub>t</sub> - V<sub>φ</sub>(s)</code> if baseline is used; else only the returns <code>G<sub>t</sub></code> collected with Monte Carlo through rollouts are used.</td>
      <td>None. Policy gradient uses <code>∇<sub>θ</sub> Q(s,a)</code> instead of <code>A<sup>π<sub>θ</sub></sup>(s,a)</code>.</td>
      <td>Yes. <code>A<sub>t</sub><sup>GAE</sup> = Σ<sub>i=0</sub> (γλ)<sup>i</sup> δ<sub>t+i</sub></code>, where <code>δ<sub>t+i</sub> = r<sub>t</sub> + γV<sub>φ</sub>(s<sub>t+1</sub>) - V<sub>φ</sub>(s<sub>t</sub>)</code>.</td>
      <td>Yes. Computed via group relative advantage estimation.</td>
    </tr>
    <tr>
      <td><strong>Variance reduction</strong></td>
      <td>Baseline reduces variance via advantage.</td>
      <td>Replay buffer and target networks stabilize gradient estimation and learning.</td>
      <td>Baseline reduces variance via advantage.</td>
      <td>Baseline reduces variance via group-relative advantage.</td>
    </tr>
    <tr>
      <td><strong>Bootstrapping</strong></td>
      <td>No. Uses Monte Carlo sampling to collect reward signals through rollouts.</td>
      <td>Yes. Uses TD to compute <code>Q</code> in the Bellman update <code>r + γQ(s, μ(s))</code>.</td>
      <td>Yes. Uses TD to compute GAE.</td>
      <td>Optional.</td>
    </tr>
  </tbody>
</table>
