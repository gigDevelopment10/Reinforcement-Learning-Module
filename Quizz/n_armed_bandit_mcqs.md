# N-Armed Bandit Problem - MCQs for Exam Preparation

## Section 1: Fundamentals of N-Armed Bandit Problem

**1. What is the primary objective in the n-armed bandit problem?**
a) To minimize the number of action selections
b) To maximize the expected total reward over a time period
c) To identify the worst-performing action quickly
d) To ensure equal selection of all actions

**2. The n-armed bandit problem is named by analogy to:**
a) A multi-tool Swiss army knife
b) A slot machine with multiple levers
c) A traffic light system
d) A restaurant with multiple menu options

**3. In the n-armed bandit problem, each action selection is analogous to:**
a) Making a reservation at a restaurant
b) Playing one of the slot machine's levers
c) Choosing a route on a GPS
d) Selecting a book from a library

**4. What does "stationary probability distribution" mean in this context?**
a) The distribution changes over time
b) The distribution remains constant over time
c) The distribution is always normal
d) The distribution depends on previous actions

## Section 2: Action Values and Greedy Actions

**5. The "value" of an action in the n-armed bandit problem refers to:**
a) The maximum possible reward from that action
b) The minimum possible reward from that action
c) The expected or mean reward for that action
d) The variance of rewards for that action

**6. If you knew the exact value of each action, what would be the optimal strategy?**
a) Randomly select actions
b) Always select the action with the lowest value
c) Always select the action with the highest value
d) Alternate between all actions equally

**7. A "greedy action" is defined as:**
a) The action with the lowest estimated value
b) Any action that has been tried before
c) The action whose estimated value is greatest
d) The action that was selected most recently

**8. What is the main challenge when you don't know action values with certainty?**
a) There is no optimal strategy
b) You must rely on estimates of action values
c) All actions will have equal value
d) The problem becomes unsolvable

## Section 3: Exploration vs Exploitation

**9. "Exploitation" means:**
a) Selecting a nongreedy action to improve estimates
b) Selecting a greedy action to maximize immediate expected reward
c) Selecting actions randomly
d) Avoiding any action selection

**10. "Exploration" means:**
a) Selecting a greedy action to maximize immediate reward
b) Selecting a nongreedy action to improve value estimates
c) Selecting the same action repeatedly
d) Stopping the learning process

**11. The "conflict" between exploration and exploitation arises because:**
a) Both can be achieved simultaneously with one action
b) It is impossible to both explore and exploit with any single action selection
c) Exploration always yields better rewards than exploitation
d) Exploitation always yields better rewards than exploration

**12. When might exploration be better than exploitation?**
a) When you have very few time steps remaining
b) When the greedy action's value is known with certainty and others are worse
c) When you have many time steps ahead and other actions might be better
d) When all actions have the same estimated value

**13. Exploration typically results in:**
a) Higher rewards in the short run, lower rewards in the long run
b) Lower rewards in the short run, higher rewards in the long run
c) Equal rewards in both short and long run
d) No rewards at any time

## Section 4: Problem Characteristics and Assumptions

**14. What assumption is made about the reward distributions in the basic n-armed bandit problem?**
a) They are non-stationary and change over time
b) They are stationary and depend only on the action selected
c) They are always normally distributed
d) They are always uniformly distributed

**15. The doctor choosing between experimental treatments is an analogy where:**
a) Each action selection is a treatment selection
b) Each reward is the patient's survival or well-being
c) Both a and b are correct
d) Neither a nor b is correct

**16. Sophisticated methods for balancing exploration and exploitation often:**
a) Make strong assumptions about stationarity and prior knowledge
b) Work well in all real-world applications
c) Require no assumptions at all
d) Are always better than simple methods

**17. Why might the guarantees of optimality for sophisticated methods be of "little comfort" in practice?**
a) The methods are too computationally expensive
b) The assumptions of their theory often don't apply in real applications
c) The methods don't actually work
d) The guarantees are only valid for one-step problems

## Section 5: Learning and Estimation

**18. If you maintain estimates of action values, what can you say about these estimates?**
a) They are always exactly correct
b) They may be incorrect but improve over time
c) They are always worse than the true values
d) They never change after initial estimation

**19. Uncertainty in action value estimates is important because:**
a) It makes exploration unnecessary
b) It suggests that some nongreedy actions might actually be better
c) It means all actions are equally good
d) It guarantees that the greedy action is optimal

**20. The text suggests that in this book, the approach to exploration-exploitation balance is:**
a) To use the most sophisticated mathematical methods available
b) To worry only about balancing them at all, not in a sophisticated way
c) To always exploit and never explore
d) To always explore and never exploit

## Section 6: Applications and Extensions

**21. The n-armed bandit problem is useful for understanding reinforcement learning because:**
a) It's exactly the same as full reinforcement learning
b) It shows the exploration-exploitation challenge in a simple form
c) It has no relevance to real-world problems
d) It only involves exploitation, not exploration

**22. Today the term "n-armed bandit problem" sometimes refers to:**
a) Only the original simple case described in the text
b) A generalization of the original problem
c) A completely different problem
d) Only medical applications

**23. The simplicity of the n-armed bandit problem enables:**
a) Complex mathematical analysis only
b) Clear demonstration of the exploration-exploitation challenge
c) Immediate solution without any learning
d) No need for any balancing methods

## Answer Key

1. b) To maximize the expected total reward over a time period
2. b) A slot machine with multiple levers
3. b) Playing one of the slot machine's levers
4. b) The distribution remains constant over time
5. c) The expected or mean reward for that action
6. c) Always select the action with the highest value
7. c) The action whose estimated value is greatest
8. b) You must rely on estimates of action values
9. b) Selecting a greedy action to maximize immediate expected reward
10. b) Selecting a nongreedy action to improve value estimates
11. b) It is impossible to both explore and exploit with any single action selection
12. c) When you have many time steps ahead and other actions might be better
13. b) Lower rewards in the short run, higher rewards in the long run
14. b) They are stationary and depend only on the action selected
15. c) Both a and b are correct
16. a) Make strong assumptions about stationarity and prior knowledge
17. b) The assumptions of their theory often don't apply in real applications
18. b) They may be incorrect but improve over time
19. b) It suggests that some nongreedy actions might actually be better
20. b) To worry only about balancing them at all, not in a sophisticated way
21. b) It shows the exploration-exploitation challenge in a simple form
22. b) A generalization of the original problem
23. b) Clear demonstration of the exploration-exploitation challenge

## Study Tips

- Focus on understanding the exploration-exploitation tradeoff
- Remember the key difference between greedy and nongreedy actions
- Understand why uncertainty in estimates matters
- Think about real-world analogies (medical treatments, slot machines)
- Consider when exploration vs exploitation is appropriate
