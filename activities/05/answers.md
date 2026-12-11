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

