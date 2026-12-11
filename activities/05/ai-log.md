# Activity 5 — AI Logs

Verification marks: ✅ verified · ❌ wrong · ❓ couldn't check.

## Partner 1

### Entry 1

**Station:** A (slide 7)

**Prompt:**

I am a computer science student. Here is a slide from my lecture: “[paste slide 7 text]”. Explain the Markov property with one example where it holds and one where it does not. Then explain the discount factor γ using one everyday analogy. Keep it under 200 words.

## Markov Decision Process (MDP)

An MDP is the mathematical framework for RL. It formalizes the interaction between an agent and its environment.

It assumes the **Markov Property**:

“The future state of a system depends only on the current state and action, not on the entire history of past states and actions.”

The ultimate goal of an agent is to maximize the total future reward, the Return **Gt**

Gt = Rt+1 + γRt+2 + γ²Rt+3 + ⋯ = Σ γᵏRt+ᵏ+1

Where,

- **Discount Factor (γ) ∈ [0,1]**. When close to 1, future rewards matter more making agent “far-sighted” focusing on long-term reward. When close to 0, focus on immediate reward making agent “short-sighted”.

**Approach summary:**

Compare a fixed grid with one whose doors depend on past actions. Use an allowance to illustrate how γ weights delayed rewards.

**Answer (1–2 lines):**

A maze tile is a Markov state if the next tile depends only on the current tile and chosen direction, while a door controlled by an earlier switch press also requires tracking the switch state. With γ = 0.9, next week’s $10 allowance counts as $9 today, and a smaller γ gives delayed rewards less weight.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

The AI's explanation on the Markov state is supported by slide 7's highlighted quote “The future state of a system depends only on the current state and action, not on the entire history of past states and actions"—which is exemplified by the given situation regarding the tile and the door. The former example represents the Markov state as there is no need for any history to be considered for the next action to be taken, whilst the latter represents a non-Markov state as it requires an external condition beyond the simple current tile state and the probable directions. The discount factor, γ, has also been explained correctly as a determinant for how the return is evaluated by the agent. With a high value such as 0.9, delayed rewards appear more delectable (far-sighted) whilst lower values would introduce a huge rate of decay to delayed rewards and thus making closer rewards more delectable (short-sighted). For the given example, this can be calculated by $10 × 0.9 = $9; $10 × 0.5 = $5.

---

### Entry 2

**Station:** A (slide 6)

**Prompt:**

On my slide 6 the rewards in one episode were R₁ = 0, R₂ = +1, R₃ = +5, R₄ = 0, R₅ = +10. Compute the return G₀ with γ = 0.9 using Gₜ = Rₜ₊₁ + γRₜ₊₂ + γ²Rₜ₊₃ + ⋯. Show every term.

**Approach summary:**

Multiply each reward Rₖ by γ raised to k − 1, then add the five terms.

**Answer (1–2 lines):**

G₀ = 0 + 0.9(1) + 0.9²(5) + 0.9³(0) + 0.9⁴(10) = **11.511**.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

Based on the formula shown in slide 7, the reward is calculated by multiplying the Return at that step with the discount factor, γ, raised to the k-1 wherein k is the step number. Solving for G₀ with γ = 0.9 yields the solution as provided by the AI. Performing the calculation on the calculator yielded the exact result.

---

### Entry 3

**Station:** Bellman action values

**Prompt:**

Grid World: 3×3 grid, states s₁ to s₉ in rows (s₁ s₂ s₃ / s₄ s₅ s₆ / s₇ s₈ s₉). s₉ is the goal: entering it gives +10 and the episode ends. Moving off the grid gives −1 and the agent stays. Other moves give 0. Each action goes as intended with probability 0.9; the other 0.1 is shared equally among the other neighbouring squares. γ = 0.9, and all V values are currently 0. Compute Q(s₈, a) for a = Right, Up, Left and Down. Show every term.

**Approach summary:**

Sum the probability-weighted reward and discounted next-state value for each outcome. A valid intended move leaves two other neighboring squares for slip. Down hits a wall, leaving all three neighboring squares for slip.

**Answer (1–2 lines):**

With all discounted next-state values zero, Right = 0.9(10) + 0.05(0) + 0.05(0) = **9**, and Up = Left = 0.9(0) + 0.05(0) + 0.05(10) = **0.5**. Down = 0.9(−1) + (0.1/3)(0 + 0 + 10) ≈ **−0.57**.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

In consideration of the current state values set at 0, each term is equal to the outcome probability multiplied by its immediate reward. As has been observed in the demonstration in slide 16, s₈ is situated in the middle row of the bottom edge of the 3x3 grid environment. For the actions Up and Left, there is a 90% chance of the agent moving as intended, however the value is at zero and thus incur no rewards. With the 10% chance of spilling distributed amongst the other adjacent possible actions—with an emphasis on possible: 5% to each (only two possible moves would be available at this state and action). Moving to the right shares the same probability of success and follows the same convention as Up and Left but with the additional fact of having a reward at the intended action, thus yielding a high value for average reward. Moving down, however, forces the agent against the wall which incurs a punishment. As the other three paths are possible, the remaining 10% is split amongst the three. All these observations have been properly represented in the calculations made by the AI.

| Action | Calculation | Q(s₈, a) |
|:---|:---|---:|
| → Right | 0.9 × 10 (s₉) + 0.05 × 0 (s₅) + 0.05 × 0 (s₇) | 9.00 |
| ↑ Up | 0.9 × 0 (s₅) + 0.05 × 0 (s₇) + 0.05 × 10 (s₉) | 0.50 |
| ← Left | 0.9 × 0 (s₇) + 0.05 × 0 (s₅) + 0.05 × 10 (s₉) | 0.50 |
| ↓ Down | 0.9 × (−1) (wall) + (0.1/3) × 0 (s₅) + (0.1/3) × 0 (s₇) + (0.1/3) × 10 (s₉) | ≈ −0.57 |

---

### Entry 4

**Station:** Value iteration with a cliff

**Prompt:**

In the same Grid World, s₆ becomes a cliff: entering it gives −10 and the episode ends. Explain why the best action in s₃ changes from Down to Left.

**Approach summary:**

Compare the intended outcomes and the chance of slipping into s₆ from s₃.

**Answer (1–2 lines):**

Down used to lead toward the goal through s₆. Once s₆ becomes a cliff, Down hits it 90% of the time and Left hits it only 10% of the time.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

Since a punishment has been introduced to s₆, which is the next Down tile of s₃, the agent would seek to avoid it as much as possible as minimizing punishment is one of its learning strategies. As has been observed in the demonstration in slide 16, moving Down from s₃ would have a 90% chance of moving as intended and being penalized whereas moving Left would only have a 10% chance of slipping down to s₆. This behavior has been further exemplified in the demonstration in slide 19 where the agent has given greater values to the path around s₆.

---

## Partner 2

### Entry 1

**Station:** B (Slide 11)

**Prompt:**

I am a computer science student completing an activity about Deep Reinforcement Learning.

Here is the relevant text from my lecture slide:

Sampling actions from a policy in state s₅:
- Deterministic: π(s₅) = Right
- Stochastic: π(Right | s₅) = 0.40
- The policy can sample one action or 100 actions.
- Actions are Right, Up, Left, and Down.

Explain the difference between a deterministic policy and a stochastic policy in simple beginner-friendly language.

Then explain what should happen when I sample 100 actions using a stochastic policy where the probability of choosing Right is 0.40.

Keep your answer under 150 words. Do not claim that the result will be exactly 40 Right actions; explain why actual samples can vary.

**Approach summary:**

Asked Claude to explain deterministic and stochastic policies and predict the expected sampling behavior.

**Answer (1–2 lines):**

A deterministic policy always chooses the same action for a given state. A stochastic policy selects actions according to probabilities; with a 0.40 probability of Right, approximately 40 out of 100 samples are expected to be Right, but the actual count can vary.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

Slide 11 defines the deterministic policy as always choosing Right in state s₅. The deterministic experiment produced Right = 100, Up = 0, Left = 0, and Down = 0. The stochastic experiment produced Right = 35, Up = 65, Left = 0, and Down = 0. The result supports Claude's explanation that random sampling does not guarantee exactly 40 Right actions.
