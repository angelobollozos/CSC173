
## Partner 2

### Entry 1

**Station:** B (Slide 11)

**Prompt:**

I am a computer science student completing an activity about Deep Reinforcement Learning.

Here is the relevant text from my lecture slide:

Sampling actions from a policy in state s₅:
- Deterministic: π(s₅) = Right
- Stochastic: π(Right | s₅) = 0.70
- π(Up | s₅) = 0.30
- The policy can sample one action or 100 actions.
- Actions are Right, Up, Left, and Down.

Explain the difference between a deterministic policy and a stochastic policy in simple beginner-friendly language.

Then explain what should happen when I sample 100 actions using a stochastic policy where the probability of choosing Right is 0.70.

Keep your answer under 150 words. Do not claim that the result will be exactly 70 Right actions; explain why actual samples can vary.

**Approach summary:**

Compared deterministic and stochastic policies by sampling actions and observing their frequencies.

**Answer (1–2 lines):**

A deterministic policy always chooses the same action for a given state. A stochastic policy selects actions according to probabilities. With a 0.70 probability of Right, approximately 70 out of 100 samples are expected to be Right, but the actual count can vary.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

The deterministic experiment produced Right = 100 and Up = 0 out of 100 samples. The stochastic experiment with Right = 0.70 and Up = 0.30 produced 136 Right and 64 Up actions out of 200 samples, equivalent to 68% Right and 32% Up. This supports the explanation that random sampling does not guarantee an exact number of actions.

---

### Entry 2

**Station:** B (Slide 12)

**Prompt:**

I am a computer science student. Here is the content from my lecture slide:

State-Value Function (Vπ(s)): The expected return starting from state s and then following policy π.

Action-Value Function (Qπ(s,a)): The expected return starting from state s, taking action a, and then following policy π.

Explain the difference between Vπ(s) and Qπ(s,a) with a small grid example. Then explain why an agent with Q can choose actions without knowing the environment's transition probabilities, but an agent with only V cannot.

**Approach summary:**

Asked Claude to explain the difference between state-value and action-value functions and how they help an agent choose actions.

**Answer (1–2 lines):**

Vπ(s) evaluates the expected return of a state, while Qπ(s,a) evaluates the expected return of taking a particular action in that state. Q-values allow the agent to compare actions directly using learned experience, while V-values alone require transition information to determine which action is best.

**Verification mark:** ✅

**Explanation (slide, calculation, or demo):**

Claude's explanation matches Slide 12. The slide defines Vπ(s) as the expected return starting from a state and following policy π, while Qπ(s,a) includes taking a particular action before following the policy. Claude correctly explained that Q-values can be compared to select an action, while V-values evaluate states rather than individual actions. The numerical grid example was illustrative and was not taken from the actual slide.
