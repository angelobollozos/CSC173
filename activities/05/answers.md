# Partner 2 — Answers

## Warm-up, no AI

**W1.** A reinforcement learning agent receives feedback from its environment after taking actions. This feedback comes in the form of rewards, helping it learn which actions produce better results.

**W2.** γ ≈ 0.836

**W3.** I would choose the longer middle path because it avoids the cliff. Taking extra steps is preferable to risking a large penalty from slipping.

---

## Station B. Core Agent Components (slides 10–13)

**Explore (no AI)**

- **B1.** With a deterministic policy, the agent selects the action with a fixed probability. In the recorded demonstration, Right was selected 100% of the time, while Up was selected 0% of the time.
- **B2.** With a stochastic policy assigning 0.7 probability to Right and 0.3 to Up, the recorded combined sample showed 136 Right actions and 64 Up actions out of 200. This corresponds to 68% Right and 32% Up.
- **B3.** When both actions have a probability of 0.5, the agent has an equal chance of choosing Right or Up. The demonstration displayed 50% for each action.
- **Value function:** Estimates the expected return from being in a particular state.
- **Q-function:** Estimates the expected return from taking a particular action in a state and then following a policy.
- **Model:** Represents how the environment changes and what rewards it provides.

**Ask**

**Prompt 1: What is the difference between a value function and a Q-function?**

A value function evaluates a state by estimating the expected future return from that state. A Q-function evaluates a state-action pair, estimating the expected return when a particular action is selected. The Q-function is useful when comparing which action is better in the same state.

**Prompt 2: If the probability of choosing Right is 0.7 and there are 100 samples, how many Right actions should we expect?**

Expected Right actions = 100 × 0.7 = **70**.

This is an expected count, not a guaranteed result. Random sampling may produce a slightly different number.

**Own prompt: What is the difference between model-based and model-free reinforcement learning?**

Model-based reinforcement learning uses a representation of the environment to predict possible next states and rewards. Model-free reinforcement learning learns from experience without relying on an explicit environment model.

**Verify**

- The deterministic policy consistently selects its designated action.
- The stochastic policy's observed 136 Right and 64 Up results are reasonably close to its intended 70% and 30% probabilities.
- The expected number of Right actions in 100 samples is 70.
- The value and Q-function explanations agree with their respective purposes: evaluating states versus evaluating state-action pairs.

---

## Station D. Going Deep (slides 22–27)

**Explore (no AI)**

- **D1.** The Q-values in the displayed table can be compared to determine the best action in each state:
  - s1: Left (0.5)
  - s2: Right (0.8)
  - s3: Tie (0 and 0)
  - s4: Left (1.0)

- **D2.** A 3×3 grid has 9 states. With 4 possible actions per state, it needs 36 Q-values. A 100×100 grid requires 40,000 Q-values. This shows how quickly a Q-table grows as the state space increases.

- **D3.** The policy network acts as the actor because it chooses actions. The value or Q-network acts as the critic because it evaluates states or actions and estimates their expected returns.

- **D4.** Deep reinforcement learning uses neural networks to handle large state spaces that would be difficult to represent using ordinary Q-tables.

**Ask**

**Prompt 1: Why do Q-tables become impractical for large state spaces?**

A Q-table needs a separate value for every state-action combination. As the number of states increases, the table becomes extremely large and requires more memory and learning experience. Neural networks can instead approximate these values using learned patterns.

**Prompt 2: What are the roles of the actor and critic in Actor-Critic methods?**

The actor determines which actions the agent should take by learning a policy. The critic evaluates the actor's decisions by estimating the value of states or actions. Their combined learning helps improve the agent's decisions.

**Own prompt: How do DQN, PPO, DDPG, and SAC differ?**

DQN learns action values and is designed for discrete actions. PPO improves a policy using a clipped objective to make updates more stable. DDPG uses an actor and critic for continuous control. SAC also uses an actor-critic approach but encourages exploration through entropy while maximizing reward.

**Verify**

- The best action in each displayed state is the action with the highest Q-value.
- The number of Q-values is calculated by multiplying the number of states by the number of available actions.
- The actor selects actions, while the critic evaluates them.
- The algorithms use different approaches depending on the action space and learning objective.

