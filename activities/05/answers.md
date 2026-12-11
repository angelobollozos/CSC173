
# Partner 2 — Answers

## Warm-up, no AI

**W1.** A reinforcement learning agent receives feedback from its environment after taking actions. This feedback comes in the form of rewards, helping it learn which actions produce better results.

**W2.** γ ≈ 0.836

**W3.** I would choose the longer middle path because it avoids the cliff. Taking extra steps is preferable to risking a large penalty from slipping.

---

## Station B. Agent components (slides 10–13)

**Explore (no AI)**

- **B1.** With the deterministic policy, Right was selected in all 100 samples (100 Right, 0 Up). With the stochastic policy (Right = 0.7, Up = 0.3), the recorded combined result was 136 Right and 64 Up out of 200 samples. The separate counts for each 100-sample trial were not recorded.

- **B2.** At π(Right|s₅) = 0.5, the arrows show equal probabilities for Right and Up. At π(Right|s₅) = 1.0, the agent always chooses Right, so the Up action has zero probability.

- **B3.** The cell beside the trophy has a value of −1, while the starting cell has a value of −7. A value of −8 represents an expected return of −8, equivalent to approximately eight steps when each step costs −1.

**Value function:** Estimates the expected return from being in a particular state.

**Q-function:** Estimates the expected return from taking a particular action in a state and then following a policy.

**Model:** Represents how the environment changes and what rewards it provides.

**Ask**

**Prompt 1: What is the difference between Vπ(s) and Qπ(s, a)? Why can Q choose actions without transition probabilities, while V alone cannot?**

Vπ(s) represents the expected total future reward when starting in state s and following policy π. Qπ(s, a) represents the expected total future reward when starting in state s, taking action a, and then following policy π.

For example, in a grid maze, V tells us how valuable a particular cell is, while Q tells us how valuable moving Up, Down, Left, or Right from that cell would be.

An agent with Q-values can compare available actions directly and select the one with the highest value. An agent with only V-values needs transition probabilities to calculate the expected value of each possible action using the values of the possible next states.

**Prompt 2: If π(Right|s₅) = 0.7 and π(Up|s₅) = 0.3, and the agent samples 100 actions, how many will be Right?**

Expected Right actions = 100 × 0.7 = **70**.

This is an expected count, not a guaranteed result. Random sampling may produce a slightly different number. Therefore, approximately 70 is the correct answer rather than exactly 70.

**Own prompt: Is the robot on slide 5 model-based or model-free, and what would it need to become model-based?**

The robot on slide 5 is presented as model-free because it learns through trial and error by interacting with the maze and receiving feedback. The demonstration does not show it using an internal model to predict future outcomes.

To become model-based, it would need a model of the environment that describes possible next states and the rewards associated with its actions. It could then use this information to predict outcomes before choosing an action.

**Verify**

- The deterministic policy consistently selects its designated action.
- The stochastic policy's observed 136 Right and 64 Up results are reasonably close to its intended 70% and 30% probabilities.
- The expected number of Right actions in 100 samples is 70, but random sampling does not guarantee exactly 70.
- The value and Q-function explanations distinguish evaluating a state from evaluating a particular action in that state.
- The model-free explanation agrees with the slide's description of learning through interaction and feedback.
