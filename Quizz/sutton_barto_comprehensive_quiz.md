# Sutton & Barto Reinforcement Learning - Comprehensive Quiz

## Quiz 1: Introduction & Value Functions (Sections 1.1-1.4, 1.6-1.7, 3.1-3.8, 16.1-16.8)

### Section 1.1-1.4: Introduction to Reinforcement Learning

**1.1 What are the main characteristics of reinforcement learning?**
a) Learning from labeled datasets
b) Learning through trial and error interaction
c) Learning by memorizing patterns
d) Learning from human demonstrations

**1.2 Which of the following is NOT a key element of RL?**
a) Agent
b) Environment
c) Reward signal
d) Training data

**1.3 What is the exploration-exploitation dilemma?**
a) Choosing between different algorithms
b) Balancing trying new actions vs using known good actions
c) Deciding between supervised and unsupervised learning
d) Selecting hyperparameters

**1.4 What distinguishes RL from other types of machine learning?**
a) It requires explicit labels
b) It learns from feedback without explicit supervision
c) It only works with discrete actions
d) It needs large datasets

### Section 1.6-1.7: The RL Agent

**1.5 What is a policy in reinforcement learning?**
a) The reward structure
b) The agent's behavior function
c) The environment dynamics
d) The value function

**1.6 What is a value function?**
a) The total reward accumulated
b) The expected future reward from a state
c) The immediate reward
d) The probability of success

**1.7 What is a model in RL?**
a) The neural network architecture
b) The agent's internal representation of the environment
c) The policy function
d) The reward function only

### Section 3.1-3.8: Value Functions

**3.1 What is the difference between state-value and action-value functions?**
a) State-value depends only on state, action-value depends on both state and action
b) They are the same thing
c) State-value is for deterministic policies, action-value for stochastic
d) State-value uses discount factor, action-value doesn't

**3.2 What is the Bellman equation for state values?**
a) v(s) = E[R(t+1) + γv(S(t+1)) | S(t) = s]
b) v(s) = max_a q(s,a)
c) v(s) = E[R(t+1) | S(t) = s]
d) v(s) = γ * v(next_state)

**3.3 What is optimality in terms of value functions?**
a) Having the highest immediate reward
b) Having the highest expected return from each state
c) Having the fastest convergence
d) Having the most complex policy

**3.4 What is the optimal policy?**
a) The policy that always chooses the action with highest immediate reward
b) The policy that maximizes the expected return from all states
c) The random policy
d) The greedy policy with respect to any value function

**3.5 What is the relationship between optimal state-value and action-value functions?**
a) v*(s) = max_a q*(s,a)
b) q*(s,a) = v*(s) + R(s,a)
c) v*(s) = q*(s,a) for all a
d) They are independent

**3.6 What is a backup operation?**
a) Saving the model parameters
b) Updating value estimates based on other value estimates
c) Storing experience replay
d) Creating backup copies of data

**3.7 What is the principle of optimality?**
a) Optimal policies have optimal sub-policies
b) The optimal solution is unique
c) Optimal policies are deterministic
d) Optimal value functions are linear

**3.8 What does contraction mapping mean in the context of value functions?**
a) Value functions shrink over time
b) The Bellman operator brings value functions closer together
c) Policies converge to a single point
d) Rewards decrease over time

### Section 16.1-16.8: Options and Temporal Abstraction

**16.1 What is an option in reinforcement learning?**
a) A choice between different algorithms
b) A temporally extended action
c) A hyperparameter setting
d) A type of reward

**16.2 What are the components of an option?**
a) Policy, termination condition, initiation set
b) Reward, state, action
c) Value function, policy, model
d) Discount factor, learning rate, exploration rate

**16.3 What is the initiation set of an option?**
a) The set of states where the option can be started
b) The set of actions the option can take
c) The set of rewards the option can receive
d) The set of goals the option can achieve

**16.4 What is the intra-option learning framework?**
a) Learning about options while executing other options
b) Learning only within a single option
c) Learning between different options
d) Learning option parameters only

**16.5 What is the advantage of using options?**
a) They provide temporal abstraction and can speed up learning
b) They guarantee optimal solutions
c) They reduce the state space size
d) They eliminate the need for exploration

**16.6 What is the option-critic architecture?**
a) A method for learning options end-to-end
b) A critic that evaluates options only
c) An architecture for option discovery
d) A method for option termination

**16.7 What is hierarchical reinforcement learning?**
a) Learning policies at multiple levels of abstraction
b) Learning in hierarchical environments
c) Learning with hierarchical neural networks
d) Learning with hierarchical optimization

**16.8 What is the relationship between options and macro-actions?**
a) They are essentially the same concept
b) Options are more general than macro-actions
c) Macro-actions are more general than options
d) They are completely different concepts

---

## Quiz 2: Dynamic Programming & Planning (Sections 4.1-4.8, 8.1-8.5, 8.12-8.13, 5.1-5.4, 5.10, 6.1-6.7, 6.9)

### Section 4.1-4.8: Dynamic Programming

**4.1 What is dynamic programming in the context of RL?**
a) Programming with dynamic data structures
b) Methods for solving optimal control problems using full knowledge of the environment
c) Programming with time-varying parameters
d) Methods for online learning

**4.2 What is policy evaluation?**
a) Finding the optimal policy
b) Computing the state-value function for a given policy
c) Evaluating different policies
d) Measuring policy performance

**4.3 What is policy improvement?**
a) Making a policy deterministic
b) Finding a better policy based on current value function
c) Improving policy execution speed
d) Reducing policy complexity

**4.4 What is policy iteration?**
a) Alternating between policy evaluation and improvement
b) Iterating over different policies randomly
c) Improving a single policy over time
d) Evaluating all possible policies

**4.5 What is value iteration?**
a) Iterating value updates without explicit policy
b) Iterating over different value functions
c) Improving value function accuracy
d) Computing value functions for all policies

**4.6 What is the difference between policy iteration and value iteration?**
a) Policy iteration includes explicit policy evaluation steps
b) Value iteration is always faster
c) Policy iteration only works for deterministic policies
d) Value iteration requires a model

**4.7 What is generalized policy iteration (GPI)?**
a) The general idea of policy evaluation and improvement interacting
b) A specific algorithm for all RL problems
c) A method for generalizing policies
d) A framework for policy transfer

**4.8 What is asynchronous DP?**
a) DP methods that update values in any order
b) DP methods that run in parallel
c) DP methods that don't use synchronization
d) DP methods for asynchronous environments

### Section 8.1-8.5, 8.12-8.13: Planning and Learning

**8.1 What is planning in reinforcement learning?**
a) Creating a schedule for learning
b) Using a model to improve a policy or value function
c) Planning future actions in advance
d) Setting learning goals

**8.2 What is the difference between planning and learning?**
a) Planning uses a model, learning learns from experience
b) Planning is offline, learning is online
c) Planning is deterministic, learning is stochastic
d) Planning is faster than learning

**8.3 What is Dyna?**
a) A specific RL algorithm
b) An architecture that integrates planning, acting, and learning
c) A programming language for RL
d) A framework for dynamic programming

**8.4 What is prioritized sweeping?**
a) A method that prioritizes which state updates to perform
b) A method for cleaning up experience
c) A method for prioritizing actions
d) A method for sweeping the state space

**8.5 What is trajectory sampling?**
a) Sampling states according to their visitation frequency
b) Sampling random trajectories
c) Sampling from the optimal trajectory
d) Sampling trajectories from a demonstration

**8.12 What is the role of planning in model-based RL?**
a) To replace learning entirely
b) To improve sample efficiency by using the model
c) To generate training data
d) To validate the learned model

**8.13 What is expected vs. sample updates?**
a) Expected updates use true expectations, sample updates use samples
b) Expected updates are faster, sample updates are more accurate
c) Expected updates work for continuous spaces, sample for discrete
d) Expected updates require models, sample updates don't

### Section 5.1-5.4, 5.10: Monte Carlo Methods

**5.1 What is Monte Carlo learning?**
a) Learning methods based on averaging sample returns
b) Learning using random exploration
c) Learning with Monte Carlo simulations
d) Learning from complete episodes

**5.2 What is the key assumption of Monte Carlo methods?**
a) Episodes must terminate
b) The environment must be deterministic
c) Rewards must be bounded
d) The policy must be stationary

**5.3 What is first-visit Monte Carlo?**
a) Using the return from the first visit to a state
b) Visiting states in order
c) The first MC method developed
d) MC method for episodic tasks

**5.4 What is every-visit Monte Carlo?**
a) Using returns from every visit to a state
b) Visiting every state in an episode
c) MC method that visits all states
d) MC method for continuous tasks

**5.10 What is off-policy learning?**
a) Learning about a policy different from the behavior policy
b) Learning without a policy
c) Learning from offline data
d) Learning with multiple policies

### Section 6.1-6.7, 6.9: Temporal Difference Learning

**6.1 What is temporal difference (TD) learning?**
a) Learning that combines ideas from Monte Carlo and DP
b) Learning about time differences
c) Learning with temporal sequences
d) Learning that requires time steps

**6.2 What is TD error?**
a) The difference between predicted and observed value
b) The error in time estimation
c) The difference between TD and MC methods
d) The temporal discount error

**6.3 What is TD(0)?**
a) One-step TD learning
b) TD learning with zero learning rate
c) TD learning for zero-sum games
d) TD learning with no discounting

**6.4 What is the advantage of TD methods over Monte Carlo?**
a) TD methods can learn from incomplete sequences
b) TD methods are always more accurate
c) TD methods require less computation
d) TD methods don't need exploration

**6.5 What is SARSA?**
a) State-Action-Reward-State-Action algorithm
b) A TD control method for on-policy learning
c) A variant of Q-learning
d) A method for SARSA environments

**6.6 What is Q-learning?**
a) An off-policy TD control algorithm
b) A method for learning Q-functions
c) A TD method for continuous actions
d) A variant of SARSA

**6.7 What is the difference between SARSA and Q-learning?**
a) SARSA is on-policy, Q-learning is off-policy
b) SARSA uses different update rules
c) Q-learning converges faster
d) SARSA works only for deterministic policies

**6.9 What is double Q-learning?**
a) Using two Q-functions to reduce overestimation bias
b) Learning Q-values twice as fast
b) A method for double-action environments
c) Q-learning with double learning rate

---

## Quiz 3: Function Approximation & Policy Gradient (Sections 7.1-7.2, 7.7, 12.1-12.5, 12.7, 12.10-12.13)

### Section 7.1-7.2, 7.7: Function Approximation

**7.1 Why do we need function approximation in RL?**
a) To handle large or continuous state spaces
b) To speed up computation
c) To improve accuracy
d) To reduce memory usage

**7.2 What is the main challenge of using function approximation in RL?**
a) The non-stationarity of the target function
b) The computational complexity
c) The memory requirements
d) The convergence speed

**7.7 What is experience replay?**
a) Storing and reusing past experiences for training
b) Replaying successful experiences
c) Experiencing the environment again
d) A method for exploration

### Section 12.1-12.5, 12.7, 12.10-12.13: Policy Gradient Methods

**12.1 What is policy gradient methods?**
a) Methods that parameterize the policy and optimize parameters directly
b) Methods that gradient descent on policies
c) Methods for continuous policies only
d) Methods that use policy gradients as features

**12.2 What is the policy gradient theorem?**
a) It provides a way to compute the gradient of the expected return
b) It states that policies always have gradients
c) It describes optimal policy gradients
d) It relates policy gradients to value gradients

**12.3 What is REINFORCE?**
a) A Monte Carlo policy gradient algorithm
b) A method for reinforcing policies
c) A variant of Q-learning
d) A method for policy improvement

**12.4 What is actor-critic methods?**
a) Methods that combine policy gradient and value function approximation
b) Methods with actors and critics
c) Methods for evaluating policies
d) Methods for improving policies

**12.5 What is the advantage function?**
a) A(s,a) = Q(s,a) - V(s)
b) A measure of policy advantage
c) The gradient of the advantage
d) The advantage of one policy over another

**12.7 What is natural policy gradient?**
a) Policy gradient that follows the steepest descent in the policy space
b) A natural way to compute gradients
c) Gradient methods for natural policies
d) Policy gradient with natural learning rates

**12.10 What is trust region methods?**
a) Methods that constrain policy updates to a trust region
b) Methods that trust the policy
c) Methods for regional policies
d) Methods that build trust in the agent

**12.11 What is PPO (Proximal Policy Optimization)?**
a) A policy optimization method that clips the objective
b) A method for proximal policies
c) A policy optimization method for continuous spaces
d) A method for policy proximity

**12.12 What is A3C (Asynchronous Advantage Actor-Critic)?**
a) An asynchronous version of A2C
b) An actor-critic method with multiple workers
c) A method for asynchronous environments
d) A variant of advantage actor-critic

**12.13 What is deterministic policy gradient?**
a) Policy gradient for deterministic policies
b) A gradient that is deterministic
c) A method for deterministic environments
d) A policy gradient method with deterministic updates

---

## Quiz 4: Advanced Topics (Sections 9.1-9.5, 9.7, 9.12, 10.1, 10.6, 11.1-11.3, 11.10, 13.1-13.8)

### Section 9.1-9.5, 9.7, 9.12: On-policy and Off-policy Methods

**9.1 What is on-policy learning?**
a) Learning about the same policy that is used for exploration
b) Learning while on a policy
c) Learning with online policies
d) Learning for policy evaluation

**9.2 What is off-policy learning?**
a) Learning about a target policy while following a behavior policy
b) Learning offline
c) Learning without policies
d) Learning from off-policy data

**9.3 What is importance sampling?**
a) A technique to estimate expectations under one distribution using samples from another
b) A method for sampling important states
c) A technique for weighting important experiences
d) A method for important policy updates

**9.4 What is the problem with importance sampling in RL?**
a) High variance due to product of importance sampling ratios
b) Computational complexity
c) Bias in estimates
d) Convergence issues

**9.5 What is per-decision importance sampling?**
a) Importance sampling applied to individual time steps
b) Sampling important decisions
c) Importance sampling for decision making
d) A method for important per-decision updates

**9.7 What is the trade-off between on-policy and off-policy methods?**
a) On-policy methods are more stable, off-policy are more sample efficient
b) On-policy methods are faster, off-policy are more accurate
c) On-policy methods require less data, off-policy require more
d) On-policy methods work for continuous actions, off-policy for discrete

**9.12 What is the off-policy correction?**
a) Methods to correct for the distribution mismatch in off-policy learning
b) Correcting policies offline
c) Fixing off-policy errors
d) A method for policy correction

### Section 10.1, 10.6: Approximate Solution Methods

**10.1 What is approximate dynamic programming?**
a) DP methods with function approximation
b) Approximate solutions to DP problems
c) DP with approximate models
d) Approximate DP algorithms

**10.6 What is least-squares TD?**
a) A TD learning method using least-squares regression
b) A method for minimizing TD error squared
c) A TD method for least squares problems
d) A variant of TD learning

### Section 11.1-11.3, 11.10: Eligibility Traces

**11.1 What are eligibility traces?**
a) A mechanism for assigning credit to past states and actions
b) Traces of eligible states
c) A method for tracking eligibility
d) A trace of policy eligibility

**11.2 What is the forward view of eligibility traces?**
a) Looking at future returns with eligibility decay
b) Moving forward in time
c) A forward-looking eligibility mechanism
d) Computing eligibility traces in advance

**11.3 What is the backward view of eligibility traces?**
a) Updating states as they are visited with decaying eligibility
b) Looking backward in time
c) A backward-looking eligibility mechanism
d) Computing eligibility traces from past data

**11.10 What is the relationship between λ and eligibility traces?**
a) λ controls the decay rate of eligibility traces
b) λ is the learning rate for eligibility traces
c) λ determines the length of traces
d) λ is the eligibility trace parameter

### Section 13.1-13.8: Policy Gradient with Function Approximation

**13.1 What is the challenge of combining policy gradient with function approximation?**
a) Ensuring convergence while maintaining exploration
b) Reducing variance in gradient estimates
c) Handling non-linear function approximation
d) Balancing bias and variance

**13.2 What is the actor-critic architecture with function approximation?**
a) Actor parameterizes policy, critic parameterizes value function
b) Both actor and critic use function approximation
c) Actor uses neural network, critic uses linear approximation
d) Architecture for actor-critic methods

**13.3 What is the advantage of using baseline in policy gradient?**
a) Reduces variance without introducing bias
b) Increases learning speed
c) Improves exploration
d) Handles non-stationarity

**13.4 What is the compatible function approximation condition?**
a) The approximation architecture should be compatible with the policy gradient
b) Function approximation should be compatible with the environment
c) The approximation should be compatible with the policy
d) A condition for compatible approximations

**13.5 What is natural actor-critic?**
a) Actor-critic methods using natural policy gradient
b) Natural methods for actor-critic
c) Actor-critic with natural gradients
d) A variant of actor-critic methods

**13.6 What is the trust region policy optimization (TRPO) objective?**
a) A surrogate objective with trust region constraint
b) An objective for trust regions
c) A policy optimization objective
d) An objective for TRPO methods

**13.7 What is the relationship between policy gradient and Q-learning?**
a) Both can be seen as special cases of a more general framework
b) Policy gradient is a variant of Q-learning
c) Q-learning is a special case of policy gradient
d) They are completely different approaches

**13.8 What is the sample efficiency of policy gradient methods?**
a) Generally lower than value-based methods
b) Higher than value-based methods
c) Similar to value-based methods
d) Depends on the specific algorithm

---

## Quiz 5: Psychology and Neuroscience (Section 17.3)

### Section 17.3: Psychological and Neuroscientific Models

**17.1 What is the temporal difference (TD) error model of dopamine?**
a) The theory that dopamine neurons encode TD prediction errors
b) A model of dopamine release timing
c) A psychological model of temporal differences
d) A neuroscientific model of TD learning

**17.2 What evidence supports the TD error model of dopamine?**
a) Dopamine neurons show phasic responses to unexpected rewards
b) Dopamine levels correlate with TD errors
c) Lesions to dopamine systems affect RL-like behavior
d) All of the above

**17.3 What is the role of the basal ganglia in reinforcement learning?**
a) It implements action selection and RL algorithms
b) It stores memories about rewards
c) It generates reward signals
d) It controls dopamine release

**17.4 What is model-based vs. model-free reinforcement learning in the brain?**
a) Model-free uses cached values, model-based uses planning
b) Model-free is unconscious, model-based is conscious
c) Model-free is fast, model-based is slow
d) Model-free uses habits, model-based uses goals

**17.5 What is the successor representation in neuroscience?**
a) A representation of expected future state occupancy
b) A representation of successful outcomes
c) A representation of state transitions
d) A representation of reward predictions

---

## Quiz 6: Multi-armed Bandits (Sections 2.1-2.7, 2.10)

### Section 2.1-2.7, 2.10: Multi-armed Bandit Problems

**2.1 What is a k-armed bandit problem?**
a) A simplified RL problem with a single state and k actions
b) A problem with k bandits playing against each other
c) A gambling problem with k slot machines
d) A problem with k states and one action

**2.2 What is the action-value in a bandit problem?**
a) The expected reward given that action is selected
b) The value of taking an action
c) The reward from an action
d) The probability of success for an action

**2.3 What is the exploration-exploitation dilemma in bandits?**
a) Choosing between trying new arms vs. using the known best arm
b) Exploring the bandit vs. exploiting rewards
c) Exploring new strategies vs. exploiting known ones
d) Trading exploration for exploitation

**2.4 What is an ε-greedy action selection method?**
a) Select the greedy action with probability 1-ε, random action with probability ε
b) Select actions based on ε-greedy policy
c) A method for ε exploration
d) A greedy method with ε parameter

**2.5 What is upper-confidence bound (UCB) action selection?**
a) Select action with highest upper confidence bound on value
b) A method for confidence-based selection
c) An upper bound on action selection
d) A confidence-based greedy method

**2.6 What is the optimism in the face of uncertainty principle?**
a) Initialize estimates optimistically to encourage exploration
b) Be optimistic about uncertain situations
c) A principle for optimistic exploration
d) An uncertainty-based optimism principle

**2.7 What is gradient bandit algorithm?**
a) A method that learns a preference for each action using gradient ascent
b) A bandit algorithm using gradients
c) A gradient-based bandit method
d) A method for gradient bandits

**2.10 What is the contextual bandit problem?**
a) A bandit problem where context information is available
b) A bandit problem with context
c) A contextual version of bandits
d) A bandit problem in a context

---

## Answer Key

### Quiz 1 Answers
1.1: b) Learning through trial and error interaction
1.2: d) Training data
1.3: b) Balancing trying new actions vs using known good actions
1.4: b) It learns from feedback without explicit supervision
1.5: b) The agent's behavior function
1.6: b) The expected future reward from a state
1.7: b) The agent's internal representation of the environment
3.1: a) State-value depends only on state, action-value depends on both state and action
3.2: a) v(s) = E[R(t+1) + γv(S(t+1)) | S(t) = s]
3.3: b) Having the highest expected return from each state
3.4: b) The policy that maximizes the expected return from all states
3.5: a) v*(s) = max_a q*(s,a)
3.6: b) Updating value estimates based on other value estimates
3.7: a) Optimal policies have optimal sub-policies
3.8: b) The Bellman operator brings value functions closer together
16.1: b) A temporally extended action
16.2: a) Policy, termination condition, initiation set
16.3: a) The set of states where the option can be started
16.4: a) Learning about options while executing other options
16.5: a) They provide temporal abstraction and can speed up learning
16.6: a) A method for learning options end-to-end
16.7: a) Learning policies at multiple levels of abstraction
16.8: a) They are essentially the same concept

### Quiz 2 Answers
4.1: b) Methods for solving optimal control problems using full knowledge of the environment
4.2: b) Computing the state-value function for a given policy
4.3: b) Finding a better policy based on current value function
4.4: a) Alternating between policy evaluation and improvement
4.5: a) Iterating value updates without explicit policy
4.6: a) Policy iteration includes explicit policy evaluation steps
4.7: a) The general idea of policy evaluation and improvement interacting
4.8: a) DP methods that update values in any order
8.1: b) Using a model to improve a policy or value function
8.2: a) Planning uses a model, learning learns from experience
8.3: b) An architecture that integrates planning, acting, and learning
8.4: a) A method that prioritizes which state updates to perform
8.5: a) Sampling states according to their visitation frequency
8.12: b) To improve sample efficiency by using the model
8.13: a) Expected updates use true expectations, sample updates use samples
5.1: a) Learning methods based on averaging sample returns
5.2: a) Episodes must terminate
5.3: a) Using the return from the first visit to a state
5.4: a) Using returns from every visit to a state
5.10: a) Learning about a policy different from the behavior policy
6.1: a) Learning that combines ideas from Monte Carlo and DP
6.2: a) The difference between predicted and observed value
6.3: a) One-step TD learning
6.4: a) TD methods can learn from incomplete sequences
6.5: a) State-Action-Reward-State-Action algorithm
6.6: a) An off-policy TD control algorithm
6.7: a) SARSA is on-policy, Q-learning is off-policy
6.9: a) Using two Q-functions to reduce overestimation bias

### Quiz 3 Answers
7.1: a) To handle large or continuous state spaces
7.2: a) The non-stationarity of the target function
7.7: a) Storing and reusing past experiences for training
12.1: a) Methods that parameterize the policy and optimize parameters directly
12.2: a) It provides a way to compute the gradient of the expected return
12.3: a) A Monte Carlo policy gradient algorithm
12.4: a) Methods that combine policy gradient and value function approximation
12.5: a) A(s,a) = Q(s,a) - V(s)
12.7: a) Policy gradient that follows the steepest descent in the policy space
12.10: a) Methods that constrain policy updates to a trust region
12.11: a) A policy optimization method that clips the objective
12.12: a) An asynchronous version of A2C
12.13: a) Policy gradient for deterministic policies

### Quiz 4 Answers
9.1: a) Learning about the same policy that is used for exploration
9.2: a) Learning about a target policy while following a behavior policy
9.3: a) A technique to estimate expectations under one distribution using samples from another
9.4: a) High variance due to product of importance sampling ratios
9.5: a) Importance sampling applied to individual time steps
9.7: a) On-policy methods are more stable, off-policy are more sample efficient
9.12: a) Methods to correct for the distribution mismatch in off-policy learning
10.1: a) DP methods with function approximation
10.6: a) A TD learning method using least-squares regression
11.1: a) A mechanism for assigning credit to past states and actions
11.2: a) Looking at future returns with eligibility decay
11.3: a) Updating states as they are visited with decaying eligibility
11.10: a) λ controls the decay rate of eligibility traces
13.1: a) Ensuring convergence while maintaining exploration
13.2: a) Actor parameterizes policy, critic parameterizes value function
13.3: a) Reduces variance without introducing bias
13.4: a) The approximation architecture should be compatible with the policy gradient
13.5: a) Actor-critic methods using natural policy gradient
13.6: a) A surrogate objective with trust region constraint
13.7: a) Both can be seen as special cases of a more general framework
13.8: a) Generally lower than value-based methods

### Quiz 5 Answers
17.1: a) The theory that dopamine neurons encode TD prediction errors
17.2: d) All of the above
17.3: a) It implements action selection and RL algorithms
17.4: a) Model-free uses cached values, model-based uses planning
17.5: a) A representation of expected future state occupancy

### Quiz 6 Answers
2.1: a) A simplified RL problem with a single state and k actions
2.2: a) The expected reward given that action is selected
2.3: a) Choosing between trying new arms vs. using the known best arm
2.4: a) Select the greedy action with probability 1-ε, random action with probability ε
2.5: a) Select action with highest upper confidence bound on value
2.6: a) Initialize estimates optimistically to encourage exploration
2.7: a) A method that learns a preference for each action using gradient ascent
2.10: a) A bandit problem where context information is available
