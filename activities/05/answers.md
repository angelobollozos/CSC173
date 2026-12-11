# Ask, Verify, Teach: Deep RL

**Course:** CSC173 — Intelligent Systems  
**Activity:** Ask, Verify, Teach: Deep RL  
**Pair:** Partner 1 and Partner 2  
**Repository:** CSC173

> **Important:** The activity requires both partners to commit identical copies of `answers.md` and `ai-log.md` to their own repositories. Replace the partner labels with the required names/details if your instructor requires them. Keep uncompleted experiments marked as pending; do not invent results.

---

# Warm-up (no AI)

## Partner 1

**W1.** In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?

Reinforcement Learning Agents receive a reward or punishment based on their predictions and then learn by maximizing the reward and minimizing the punishment.

**W2.** An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈

0.8

**W3.** In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?

Assuming myself to be that of an agent in a reinforcement learning environment, I am to seek a path wherein I would minimize the risk of punishment (slipping) while maximizing the reward. Especially since the grid is merely 3×3, taking the "longer" route would not incur much delays.

## Partner 2

**W1.** Complete individually without AI.

**W2.** Complete individually without AI.

**W3.** Complete individually without AI.

---

# Station A — The RL Problem (Partner 1, slides 3–8)

## Explore (no AI)

### A1. Slide 5 — robot learning

The robot first reached the trophy at the 10th episode. Then, with an optimal route now forming with the right decisions as rewarded, the exploration rate gradually decreased which allowed the robot to reach a stabilizing point at episode 18—eventually reaching **10 of the last 10** at episode 30. Considering this to be the final set route, this took a total of 16 steps.

### A2. Slide 6 — episode trajectory

For the sake of this question, Episode 30 was considered for analysis. The coordinates below assume the entire grid is mapped starting at (0,0) from the top-left corner, increasing x-wise to the right and y-wise to the bottom.

- Episode 1: fell into a dead end after 11 steps (return −14.6).
- Episode 30: reached the trophy in 16 steps (return 8.5).
- Reached the trophy in 10 of the last 10 episodes; exploration ε = 0.06.

| Step | Current state | Action | Next state |
|---:|---|---|---|
| 1 | S₀ = (3, 1) | A₀ = Up | S₁ = (2, 1) |
| 2 | S₁ = (2, 1) | A₁ = Up | S₂ = (1, 1) |
| 3 | S₂ = (1, 1) | A₂ = Right | S₃ = (1, 2) |
| 4 | S₃ = (1, 2) | A₃ = Right | S₄ = (1, 3) |
| 5 | S₄ = (1, 3) | A₄ = Down | S₅ = (2, 3) |
| 6 | S₅ = (2, 3) | A₅ = Down | S₆ = (3, 3) |
| 7 | S₆ = (3, 3) | A₆ = Right | S₇ = (3, 4) |
| 8 | S₇ = (3, 4) | A₇ = Right | S₈ = (3, 5) |
| 9 | S₈ = (3, 5) | A₈ = Up | S₉ = (2, 5) |
| 10 | S₉ = (2, 5) | A₉ = Up | S₁₀ = (1, 5) |
| 11 | S₁₀ = (1, 5) | A₁₀ = Right | S₁₁ = (1, 6) |
| 12 | S₁₁ = (1, 6) | A₁₁ = Right | S₁₂ = (1, 7) |
| 13 | S₁₂ = (1, 7) | A₁₂ = Down | S₁₃ = (2, 7) |
| 14 | S₁₃ = (2, 7) | A₁₃ = Down | S₁₄ = (3, 7) |
| 15 | S₁₄ = (3, 7) | A₁₄ = Right | S₁₅ = (3, 8) |
| 16 | S₁₅ = (3, 8) | A₁₅ = Right toward trophy | S₁₆ = Trophy (terminal) |

**Total reward:** 8.5 (as recorded for Episode 30).

### A3. Slide 8 — discount factor

At γ = 0.8:

- G(snack) = 2 × γ⁰ = 2.00
- G(feast) = 10 × γ⁹ = 10 × 0.134 = 1.34
- The agent prefers Snack now (short-sighted).

At γ = 0.83:

- G(snack) = 2 × γ⁰ = 2.00
- G(feast) = 10 × γ⁹ = 10 × 0.187 = 1.87
- The agent prefers Snack now (short-sighted).

At γ = 0.84:

- G(snack) = 2 × γ⁰ = 2.00
- G(feast) = 10 × γ⁹ = 10 × 0.208 = 2.08
- The agent prefers Feast later (far-sighted).

At γ = 0.9:

- G(snack) = 2 × γ⁰ = 2.00
- G(feast) = 10 × γ⁹ = 10 × 0.387 = 3.87
- The agent prefers Feast later (far-sighted).

## Station A — AI answer verification

See Partner 1's four entries in `ai-log.md` for the Markov property, return calculation, Bellman action values, and cliff explanation.

## Station A summary (3 bullets)

_To be completed by Partner 1 in their own words._

## Station A quiz question for Partner 2

_To be supplied by Partner 1._

---

# Station B — Agent Components (Partner 2, slides 10–13)

## Explore (no AI)

### B1. Slide 11 — sampling actions from a policy

**Deterministic policy — 100 samples**

| Action | Number of samples |
|---|---:|
| Right | 100 |
| Up | 0 |
| Left | 0 |
| Down | 0 |
| **Total** | **100** |

**Observation:** The deterministic policy π(s₅) = Right always selects Right in state s₅.

**Stochastic policy — first 100-sample experiment**

The slide showed π(Right | s₅) = 0.40. The observed result was:

| Action | Number of samples | Observed percentage |
|---|---:|---:|
| Right | 35 | 35% |
| Up | 65 | 65% |
| Left | 0 | 0% |
| Down | 0 | 0% |
| **Total** | **100** | **100%** |

**Observation:** The stochastic sample produced 35 Right actions and 65 Up actions. The result does not have to be exactly 40 Right actions because sampling is random.

**Second stochastic 100-sample experiment:** Pending. Record the actual counts after repeating the experiment.

### B2. Slide 11 — changing the Right probability

**π(Right | s₅) = 0.5:** Pending observation from the demo.

**π(Right | s₅) = 1.0:** Pending observation from the demo.

**What happens to the arrows on the grid?** Record what the demo actually displays for each setting.

### B3. Slide 12 — value function maze

- Value of the cell right next to the trophy: Pending demo observation.
- Value of the starting cell: Pending demo observation.
- Meaning of a value of −8: Pending verification against the demo/slide.

## Station B — Ask Claude

### Required prompt 1: V and Q

**Prompt:**

Here is a slide from my lecture: “[paste slide 12 text about V and Q]”. Explain the difference between Vπ(s) and Qπ(s, a) with a small grid example. Then explain why an agent with Q can choose actions without knowing the environment’s transition probabilities, but an agent with only V cannot.

**Claude's answer summary:** Pending. Add a 1–2 line summary of Claude's actual response to `ai-log.md`.

**Verification:** Pending.

### Required prompt 2: stochastic sampling

**Prompt:**

If π(Right | s₅) = 0.7 and π(Up | s₅) = 0.3, and the agent samples 100 actions, how many will be Right?

**Claude's answer summary:** Pending. Add a 1–2 line summary of Claude's actual response to `ai-log.md`.

**Verification:** Compare Claude's “how many will be Right?” answer with the two B1 samples. The expected number is about 70, not guaranteed to be exactly 70, because the actions are sampled randomly.

### Partner 2's own prompt

**Suggested prompt:**

Is the robot on slide 5 model-based or model-free, and what would it need to become model-based? Use the definitions on slide 13.

**Claude's answer summary and verification:** Pending.

## Station B summary (3 bullets)

_To be completed in your own words after B1–B3 and the AI checks._

## Station B quiz question for Partner 1

_To be written by Partner 2. The answer should be checkable on slides 10–13._

---

# Station C — Grid World by Hand (Partner 1, slides 15–20)

**Demo rule:** The agent moves as intended 90% of the time, and the other 10% is shared equally among the other neighbouring squares. Bumping into the edge gives −1 and the agent stays.

## Explore (no AI)

### C1. Slide 16 — stochastic transitions

**From s₈, action Right:**

- 90% → s₉ (r = 10)
- 5.0% → s₅ (r = 0)
- 5.0% → s₇ (r = 0)
- 100 tries: 90 went as intended, 10 slipped.
- Average reward: 9.00.

**From s₃, action Right:**

- 90% → wall, stay in s₃ (r = −1)
- 5.0% → s₆ (r = 0)
- 5.0% → s₂ (r = 0)
- 100 tries: 85 went as intended, 15 slipped.
- Average reward: −0.85.

Since s₃ is an edge tile situated in the top-right-most corner, moving to the right would make the robot bump into a wall, which causes a punishment. With the probability set at 90%, most tries stay in place and incur the penalty, producing a negative average reward.

### C2. Slide 18 — action values for s₈

| Action | Weighted outcome terms | Value |
|---|---|---:|
| → Right | 0.9 × (10 + 0.9 × 0) → s₉; 0.05 × (0 + 0.9 × 0) → s₅; 0.05 × (0 + 0.9 × 0) → s₇ | 9.00 |
| ↑ Up | 0.9 × (0 + 0.9 × 0) → s₅; 0.05 × (0 + 0.9 × 0) → s₇; 0.05 × (10 + 0.9 × 0) → s₉ | 0.50 |
| ← Left | 0.9 × (0 + 0.9 × 0) → s₇; 0.05 × (0 + 0.9 × 0) → s₅; 0.05 × (10 + 0.9 × 0) → s₉ | 0.50 |
| ↓ Down | 0.9 × (−1 + 0.9 × 0) → wall; 0.033 × (0 + 0.9 × 0) → s₅; 0.033 × (0 + 0.9 × 0) → s₇; 0.033 × (10 + 0.9 × 0) → s₉ | −0.57 |

### C3. Slide 19 — value iteration

**Run to convergence (after 17 sweeps):**

| State | Value |
|---|---:|
| V(s₁) | 6.96 |
| V(s₅) | 8.68 |
| V(s₈) | 9.78 |

**With s₆ as a cliff:**

| State | Value | Arrow |
|---|---:|---|
| s₃ | 4.67 | ← Left |

## Station C — AI answer verification

See Partner 1's AI log entries for the Bellman action values and the cliff explanation.

## Station C summary (3 bullets)

_To be completed by Partner 1 in their own words._

## Station C quiz question for Partner 2

_To be supplied by Partner 1._

---

# Station D — Going Deep (Partner 2, slides 22–27)

## Explore (no AI)

### D1. Slide 22 — greedy action per state

Pending: press “Show the greedy action per state,” record the greedy policy, and identify the state that is a tie.

### D2. Slide 23 — Q-table size and image states

Pending: set grid side to 100 and record the number of Q-values. Set screen pixels to 84 × 84 and record the number of possible states.

### D3. Slide 24 — actor and critic

Pending: step through the actor and critic demo. Record which network outputs a single number and which outputs a probability for each action.

### D4. Slide 27 — Actor-Critic algorithms

Pending: highlight “Actor-Critic” and record which algorithms light up.

## Station D — Ask Claude

### Required prompt 1: DQN and REINFORCE

**Prompt:**

Here are two tables from my lecture: “[paste the slide 26 and slide 27 tables]”. Explain in simple terms (1) why value-based methods like DQN are restricted to discrete actions, (2) what experience replay and target networks do in DQN, and (3) why REINFORCE has high variance. Keep each answer under 80 words.

**Claude's answer summary and verification:** Pending.

### Required prompt 2: image-state calculation

**Prompt:**

How many different 84×84 grayscale images are there if each pixel has 256 levels? Give the answer as a power of 10 and show how you got it.

**Claude's answer summary and verification:** Pending. Check the calculation against slide 23.

### Partner 2's own prompt

**Suggested prompt:**

Which algorithm from slide 27 would you choose to teach a robot arm to reach for a cup, and why? Use the Use Case column on slide 27.

**Claude's answer summary and verification:** Pending.

## Station D summary (3 bullets)

_To be completed in your own words after D1–D4 and the AI checks._

## Station D quiz question for Partner 1

_To be written by Partner 2. The answer should be checkable on slides 22–27._

---

# Teach-backs

## Teach-back 1 — Stations A and B

**Partner 1 teaches Station A (3 minutes).**

- Claim checked by listener: Pending.
- Slide checked: Pending.
- Verification mark: Pending.
- Listener's initials: Pending.
- Partner 2's answer to Partner 1's quiz question: Pending.
- Was the answer correct? Pending.

**Partner 2 teaches Station B (3 minutes).**

- Claim checked by listener: Pending.
- Slide checked: Pending.
- Verification mark: Pending.
- Listener's initials: Pending.
- Partner 1's answer to Partner 2's quiz question: Pending.
- Was the answer correct? Pending.

## Teach-back 2 — Stations C and D

**Partner 1 teaches Station C (3 minutes).**

- Claim checked by listener: Pending.
- Slide checked: Pending.
- Verification mark: Pending.
- Listener's initials: Pending.
- Partner 2's answer to Partner 1's quiz question: Pending.
- Was the answer correct? Pending.

**Partner 2 teaches Station D (3 minutes).**

- Claim checked by listener: Pending.
- Slide checked: Pending.
- Verification mark: Pending.
- Listener's initials: Pending.
- Partner 1's answer to Partner 2's quiz question: Pending.
- Was the answer correct? Pending.

---

# Catch the AI (together)

**Prompt:** Pending.  
**What the AI said:** Pending.  
**Why it is wrong (slide and numbers):** Pending.

---

# Exit Ticket (each partner alone, no AI)

> Complete these independently without AI. Do not use AI-generated answers for this section.

## Partner 1

**E1.** Name the four things in the agent–environment loop, and say which one is the agent’s only learning signal.

Action, Environment, Rewards, Feedback Loop. Rewards is what prompts the agent to learn.

**E2.** With γ = 0.9, is +10 three steps from now worth more or less than +8 right now? Show the multiplication.

Partner 1's supplied explanation discusses the snack/feast example rather than this exact question. Recalculate and answer the stated E2 question independently.

**E3.** In one sentence: why did the agent on slide 19 avoid walking past the cliff even though the path is shorter?

The agent avoided walking past the cliff as this would incur great punishment upon it, which is a metric that they ought to minimize as part of their learning process.

**E4.** Why can’t we store a Q-table for an Atari game played from pixels, and what replaces it?

The supplied response explains that the complexity of learning grows exponentially with the number of possible states or actions. It begins to describe the large number of pixel configurations, but the supplied answer is cut off. Partner 1 should complete/check their own answer.

## Partner 2

**E1.** Complete individually without AI.

**E2.** Complete individually without AI.

**E3.** Complete individually without AI.

**E4.** Complete individually without AI.

---

# Quiz answers

- Station A quiz answer: Pending.
- Station B quiz answer: Pending.
- Station C quiz answer: Pending.
- Station D quiz answer: Pending.

---

# Submission checklist

- [ ] Both partners' names and required details are included.
- [ ] `answers.md` is complete and identical in both repositories.
- [ ] `ai-log.md` contains both partners' actual prompts and answer summaries.
- [ ] Every checkable AI answer has a verification mark and explanation.
- [ ] All required demo measurements are recorded.
- [ ] Teach-back checks and quiz answers are recorded.
- [ ] Catch the AI includes a real mistake and evidence from the deck.
- [ ] Each partner completes their own exit ticket without AI.
- [ ] Each partner commits the same two files to their own repository.
- [ ] Each partner submits their own repository URL and latest commit hash on Moodle.
