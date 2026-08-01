# Usage of Libraries

> **gymnasium**: Creating Reinforcement learning environment
> **time**: Used to add a delay when displaying the Agent's moves


</br>

---

**Q1: Why is the Q-Table initialized with zeros at the beginning?**  
**A:** The Q-Table is initialized with zeros because the agent has not yet interacted with the environment and therefore possesses no prior knowledge or experience. Setting all values in the Q-Table to zero reflects this initial lack of information.

---

**Q2: Why is exploration important in reinforcement learning?**  
**A:** Exploration is essential because, at the start, the agent has no prior experience with the environment. By exploring, the agent gathers information about possible actions and their outcomes, enabling it to learn and improve its policy over time.

---


**Q3: Why do we call `env.reset()` before starting any operation in the environment?**  
**A:** We call `env.reset()` to initialize the environment to its starting state at the beginning of each new episode. This ensures a fresh start for the agent, clearing any previous state or progress and allowing learning or evaluation to always begin from the environment's initial conditions.
**A:** The Q-Table is initialized with zeros because the agent has not yet interacted with the environment and therefore possesses no prior knowledge or experience. Setting all values in the Q-Table to zero reflects this initial lack of information.

---

**Q4: Why is exploration important in reinforcement learning?**  
**A:** Exploration is essential because, at the start, the agent has no prior experience with the environment. By exploring, the agent gathers information about possible actions and their outcomes, enabling it to learn and improve its policy over time.

---

**Q5: What does `env.action_space.sample()` do and why is it important?**  
**A:** `env.action_space.sample()` picks a random action from the set of all possible actions in the environment. This is useful for beginners because it lets the agent randomly try different moves, helping the agent to explore the environment and see what might work before it learns the best actions to take. Random sampling is an easy way to make sure the agent doesn’t always do the same thing and gets to experience many different possibilities.

---

**Important Note about Terminal State:**  
When an episode ends and the environment reaches a terminal state, there is no subsequent state to receive further rewards. This means the agent does not update any future rewards after reaching the terminal state, as the episode has concluded.

```python
if terminated:
    target = reward
else:
    target = reward + DISCOUNT_FACTOR * max_future_q
```

Explanation:  
In the terminal state, the episode has ended and no further reward is received, so the target value is equal to just the current reward. However, if the episode has not ended, the target is calculated as the sum of the received reward and the highest Q value for the next state (multiplied by the discount factor).