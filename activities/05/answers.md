# Ask, Verify, Teach: Deep RL

**Pair number:** [Enter pair number]  
**Partner 1:** [Name, student ID, AI tool]  
**Partner 2:** [Name, student ID, AI tool]

## Warm-up (each partner, before comparing)

**Partner 1:**

W1: [Partner 1's answer]

W2: [Partner 1's answer]

W3: [Partner 1's answer]

**Partner 2:**

**W1.** A reinforcement learning agent receives feedback from its environment after taking actions. This feedback comes in the form of rewards, helping it learn which actions produce better results.

**W2.** γ ≈ 0.836

**W3.** I would choose the longer middle path because it avoids the cliff. Taking extra steps is preferable to risking a large penalty from slipping.

---

## Station A (Partner 1)

**Explore:**

A1: [Partner 1's answer]

A2: [Partner 1's answer]

A3: [Partner 1's answer]

**Ask:**

[Partner 1's AI prompts and answers]

**Verify:**

[Each checkable AI answer, ✅/❌ and why]

**Summary (3 bullets):**

- [Summary point 1]
- [Summary point 2]
- [Summary point 3]

**Quiz question for Partner 2:**

[Partner 1's quiz question]

---

## Station B (Partner 2)

**Explore:**

- **B1.** With the deterministic policy, Right was selected in all 100 samples (100 Right, 0 Up). With the stochastic policy (Right = 0.7, Up = 0.3), the recorded combined result was 136 Right and 64 Up out of 200 samples. The separate counts for each 100-sample trial were not recorded.

- **B2.** At π(Right|s₅) = 0.5, the arrows show equal probabilities for Right and Up. At π(Right|s₅) = 1.0, the agent always chooses Right, so the Up action has zero probability.

- **B3.** The cell beside the trophy has a value of −1, while the starting cell has a value of −7. A value of −8 represents an expected return of −8, equivalent to approximately eight steps when each step costs −1.

**Value function:** Estimates the expected return from being in a particular state.

**Q-function:** Estimates the expected return from taking a particular action in a state and then following a policy.

**Model:** Represents how the environment changes and what rewards it provides.

**Ask:**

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

**Verify:**

- The deterministic policy consistently selects its designated action.
- The stochastic policy's observed 136 Right and 64 Up results are reasonably close to its intended 70% and 30% probabilities.
- The expected number of Right actions in 100 samples is 70, but random sampling does not guarantee exactly 70.
- The value and Q-function explanations distinguish evaluating a state from evaluating a particular action in that state.
- The model-free explanation agrees with the slide's description of learning through interaction and feedback.

**Summary (3 bullets):**

- A value function evaluates a state, while a Q-function evaluates an action taken in a particular state.
- A deterministic policy always selects its designated action, while a stochastic policy assigns probabilities to possible actions.
- Model-free learning relies on experience, while model-based learning uses an environment model to predict outcomes.

**Quiz question for Partner 1:**

What is the main difference between a value function and a Q-function?

**Answer:** A value function estimates the expected return from a state, while a Q-function estimates the expected return from taking a particular action in that state.

---

## Station C (Partner 1)

**Explore:**

C1: [Partner 1's answer]

C2: [Partner 1's answer]

C3: [Partner 1's answer]

**Ask:**

[Partner 1's AI prompts and answers]

**Verify:**

[Each checkable AI answer, ✅/❌ and why]

**Summary (3 bullets):**

- [Summary point 1]
- [Summary point 2]
- [Summary point 3]

**Quiz question for Partner 2:**

[Partner 1's quiz question]

---

## Station D (Partner 2)

**Explore:**

- **D1.** The greedy policy chooses the action with the highest Q-value in each state:
  - s₁: Left, because 0.5 is higher than 0.2.
  - s₂: Right, because 0.8 is higher than −0.1.
  - s₃: Either Left or Right because both have a value of 0.
  - s₄: Left, because 1.0 is higher than −0.5.

- **D2.** A 100 × 100 grid has 10,000 states. Since each state has 4 possible actions, we need 40,000 Q-values in total.

  For an 84 × 84 image, there are 7,056 pixels. Each pixel has 256 possible values, so the total number of possible images is:

  256^7056 ≈ 10^16992.54

  That is approximately **10^16993 possible images**.

- **D3.** The Actor (Policy Network) gives scores for the available actions, which are converted into probabilities using softmax. The Critic (Value Network) gives one value, V(s) ≈ 7.3, to estimate the expected future reward from the current state. After receiving a reward, the critic updates its estimate using Temporal Difference, while the actor improves its policy using Policy Gradient and the critic's feedback.

- **D4.** The three algorithms under Actor-Critic are PPO, DDPG, and SAC.
  - **PPO:** Uses a clipped objective to prevent policy updates from changing too much, making learning more stable.
  - **DDPG:** Uses experience replay and target networks to help with continuous control tasks, like controlling a robotic arm.
  - **SAC:** Uses both reward and policy entropy to encourage exploration and make learning more stable.

**Ask:**

**Prompt 1:**

Can you explain these three things in simple terms?

1. Why is DQN limited to discrete actions?
2. What do experience replay and target networks do?
3. Why does REINFORCE have high variance?

**AI answer:**

1. DQN is limited to discrete actions because it gives a Q-value for each available action. This works when there are only a few fixed actions, but it becomes difficult with continuous actions because there are too many possible choices.

2. Experience replay saves previous experiences so the agent can use them again during training. Target networks help make learning more stable by preventing the target values from changing too quickly.

3. REINFORCE has high variance because it uses the total rewards from complete episodes to update its policy. Since rewards can be different in every episode, its learning can become unstable.

**Prompt 2:**

How many possible 84 × 84 grayscale images are there if each pixel has 256 possible values? Please show the calculation and final answer.

**AI answer:**

An 84 × 84 image has 7,056 pixels. Since each pixel has 256 possible values, we calculate:

256^7056 = (2^8)^7056 = 2^56448

This is approximately:

10^16992.54

So there are around **10^16993 possible images**.

**Own prompt:**

Which Actor-Critic algorithm would be a good choice for teaching a robotic arm to reach for a cup? Explain why.

**AI answer:**

DDPG would be a good choice because it is designed for continuous control tasks. A robotic arm needs to make precise movements, and DDPG can handle those kinds of actions. It also uses experience replay and target networks to make learning more stable.

**Verify:**

- **Prompt 1, Question 1 — ✅ Correct.** Slide 26 explains that DQN works with a fixed set of discrete actions because it outputs a Q-value for each action.
- **Prompt 1, Question 2 — ✅ Correct.** Slide 26 discusses experience replay and target networks as ways to make DQN training more stable.
- **Prompt 1, Question 3 — ✅ Correct.** Slide 26 explains that REINFORCE has high variance because it uses episode returns when updating the policy.
- **Prompt 2 — ✅ Correct.** The calculation uses 7,056 pixels, with 256 possible values per pixel. The result is approximately 10^16993.
- **Own prompt — ✅ Correct.** Slide 27 identifies DDPG as an algorithm for continuous control tasks, including robotic arm movements.

**Summary (3 bullets):**

- Deep Reinforcement Learning uses neural networks because keeping values for every possible state and action can become too difficult.
- Different algorithms work better for different situations. DQN is for discrete actions, while other methods can handle continuous actions.
- Actor-Critic combines an actor that chooses actions and a critic that evaluates them. Examples include PPO, DDPG, and SAC.

**Quiz question for Partner 1:**

Which Actor-Critic algorithm uses reward and policy entropy to encourage exploration and improve stability?

---

## Teach-backs

**Station A:**

- Claim checked:
- Slide:
- Result:
- Listener's initials:
- Quiz answer:
- Was the answer correct?

**Station B:**

- Claim checked:
- Slide:
- Result:
- Listener's initials:
- Quiz answer:
- Was the answer correct?

**Station C:**

- Claim checked:
- Slide:
- Result:
- Listener's initials:
- Quiz answer:
- Was the answer correct?

**Station D:**

- Claim checked:
- Slide:
- Result:
- Listener's initials:
- Quiz answer:
- Was the answer correct?

---

## Catch the AI

**Prompt:** [Insert the prompt used]

**What the AI said:** [Record the AI's answer]

**Why it's wrong (slide and numbers):** [Explain the error using the lecture material]

---

## Exit ticket (each partner alone, no AI)

**Partner 1:**

E1: [Answer]

E2: [Answer]

E3: [Answer]

E4: [Answer]

**Partner 2:**

E1: [Answer]

E2: [Answer]

E3: [Answer]

E4: [Answer]

---

## Quiz answers

**Station A quiz:** [Partner 2's answer]

**Station B quiz:** A value function estimates the expected return from a state, while a Q-function estimates the expected return from taking a particular action in that state.

**Station C quiz:** [Partner 2's answer]

**Station D quiz:** [Partner 1's answer]
