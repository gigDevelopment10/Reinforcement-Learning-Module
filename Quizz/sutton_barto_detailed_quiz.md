# Sutton & Barto Reinforcement Learning - Detailed Comprehensive Quiz

## Quiz 1: Introduction & Value Functions (Sections 1.1-1.4, 1.6-1.7, 3.1-3.8, 16.1-16.8)

### Section 1.1-1.4: Introduction to Reinforcement Learning

**Question 1**
**Which of the following best describes the fundamental characteristics that distinguish reinforcement learning from other machine learning paradigms?**
a) Learning through supervised feedback with labeled examples and explicit error signals
b) Learning by discovering patterns in unlabeled data without explicit feedback
c) ✅ Learning through trial-and-error interaction where actions influence both rewards and future data distribution
d) Learning by memorizing training examples and generalizing to similar cases

**Question 2**
**Which of the following statements correctly characterize reinforcement learning and distinguish it from supervised and unsupervised learning? Select all that apply.**
[ ] Unsupervised learning and reinforcement learning are similar in that both optimize objectives defined only on the input distribution, whereas supervised learning relies on external targets.
[ ] ✅ Reinforcement learning problems are inherently sequential, meaning that actions influence future states and rewards, which fundamentally distinguishes them from supervised and unsupervised learning setups.
[ ] Reinforcement learning is a form of unsupervised learning because rewards do not specify the correct action at each state, and the agent must infer structure from observations alone.
[ ] ✅ Reinforcement learning differs from supervised and unsupervised learning in that it explicitly learns a policy whose quality is defined by expected cumulative return under environment dynamics, rather than by prediction or reconstruction error.
[ ] ✅ In reinforcement learning, the learning signal is typically a scalar reward that may be delayed and action-dependent, unlike supervised learning where feedback directly specifies the desired output.
[ ] Reinforcement learning is similar to supervised learning in that rewards act as labels for actions, and the agent's objective is to choose actions that maximize the immediate reward signal at each step.

**Question 3**
**Which of the following statements correctly describe the exploration vs exploitation dilemma in reinforcement learning and explain why it is distinctive compared to supervised or unsupervised learning? Select all that apply.**
[ ] Once an agent has found a policy that performs well, exploration is no longer necessary, even if the environment may change over time.
[ ] ✅ Exploration is necessary in reinforcement learning because the agent must gather information about the environment through its own actions, rather than being told the correct action in advance.
[ ] In supervised learning, a similar dilemma exists because the model must decide whether to explore new labels or exploit known labels during training.
[ ] ✅ The dilemma is unique to reinforcement learning because the agent's actions influence both the rewards it receives and the data it collects for future learning.
[ ] Exploration and exploitation are mutually exclusive strategies, and effective reinforcement learning algorithms must strictly opt for one of the two.
[ ] ✅ Excessive exploitation can prevent the agent from discovering better strategies, while excessive exploration can slow learning by foregoing known high-reward actions.

### Section 1.6-1.7: The RL Agent

**Question 4**
**What is the primary role of a Markov Decision Process (MDP) in reinforcement learning? Select all that apply.**
[ ] An MDP provides a mathematical framework that formalizes reinforcement learning as sequential decision-making under uncertainty enabling the definition and computation of policies that maximize expected cumulative return.
[ ] An MDP replaces the need for learning by fully specifying the optimal policy in advance, so reinforcement learning algorithms are only needed when the MDP is unknown.
[ ] An MDP defines a deterministic mapping from states to optimal actions, allowing reinforcement learning agents to avoid exploration once the state space is known.
[ ] ✅ An MDP is mainly a conceptual tool for describing simple reinforcement learning problems with small, discrete state and action spaces, and it becomes impractical for complex or large-scale environments.

**Question 5**
**You are designing an RL-based recommendation agent for TikTok. Which of the following choices are reasonable and correct ways to define the components of the MDP for this task? Select all that apply.**
[ ] Transition probabilities: A deterministic rule stating that if a video is recommended, it is always successful and the user watches it fully.
[ ] Reward: The identity of the video that was recommended, since different videos correspond to different outcomes.
[ ] State: A user representation that includes only static demographic attributes and excludes recent interaction history, to enforce the Markovian property of MDPs.
[ ] Action: Whether the user watches, likes, or skips the recommended video.
[ ] ✅ Reward: A scalar signal derived from user engagement metrics such as watch time, likes, shares, or long-term retention.
[ ] ✅ Transition probabilities: A stochastic model describing how the user state may change after a recommendation, reflecting uncertainty in user behavior.
[ ] ✅ Action: Selecting which video (or ranked list of videos) to recommend to the user at the current decision point.
[ ] ✅ State: A compact representation of the user at a given time that summarizes relevant interaction history and inferred preferences into a single state, so that future dynamics depend only on this state and the agent's action.

**Question 6**
**Which of the following statements correctly describe the differences between the reward, the return, and the value function in reinforcement learning? Select all that apply.**
[ ] The reward signal and the value function represent the same quantity, except that the value function is averaged over multiple episodes.
[ ] ✅ A value function estimates the expected return starting from a given state or state-action pair, under a particular policy.
[ ] The return corresponds to a single reward received after an episode terminates, while intermediate rewards are ignored.
[ ] ✅ The return is the cumulative sum of future rewards, typically discounted over time, that the agent seeks to maximize.
[ ] ✅ The reward signal is the immediate scalar feedback provided by the environment after an action, reflecting the short-term outcome of that action.
[ ] Maximizing rewards in reinforcement learning means choosing actions that yield the highest immediate reward at each time step.

**Question 7**
**Imagine an autonomous drone exploring a disaster area. The RL agent chooses among:**
1. **Scan**: reward +10, consumes 2 battery units
2. **Move**: reward +5, consumes 1 battery unit  
3. **Return to base**: reward −50, restores battery to full (takes 1 step)

**Battery starts at 6 units. If battery reaches 0, the mission terminates immediately and an additional terminal penalty of −200 is incurred (mission failure). The episode ends either when mission fails or after 20 steps.**

**Why might the agent choose to return to base before the battery is empty, rather than scanning immediately? Select all that apply.**
[ ] ✅ The terminal failure state has very low value due to the large penalty and loss of future rewards, so actions that reduce the probability of entering it can be optimal even if they give negative immediate reward.
[ ] ✅ Battery level is part of the state, and different battery levels induce different optimal actions even when immediate rewards for scanning remain unchanged.
[ ] ✅ Returning to base transitions the agent to a state with higher long-term value because restored battery enables many future actions that would otherwise be impossible.
[ ] Returning to base early is optimal only because scanning and moving have stochastic rewards, while returning has a deterministic outcome.
[ ] The agent prefers returning early because the return-to-base action has the highest reward once the battery level is low.
[ ] ✅ The discount factor can make future rewards sufficiently important that preserving the episode length outweighs short-term gains.

### Section 3.1-3.8: Value Functions

**Question 8**
**Which of the following best describes what the Bellman equations express?**
a) A closed-form solution for the optimal policy in any MDP, obtainable in a single step.
b) A statistical test for whether a sequence of states satisfies the Markov property.
c) A direct mapping from states to optimal actions, derived without reference to future rewards.
d) ✅ A recursive relationship between the value of a state (or state-action pair) and the expected values of its successor states, under a given policy or under optimality.

**Question 9**
**Which of the following statements about the scope of the Bellman equations are true? Select all that apply.**
[ ] They are only meaningful when γ < 1; with γ = 1 the equations become undefined.
[ ] ✅ They can be formulated for continuous state and/or action spaces, typically using integrals in place of sums and often requiring function approximation to solve.
[ ] ✅ They can be written in both a policy-evaluation form (for a fixed policy π) and an optimality form (for π* or v*).
[ ] ✅ They apply to a broad class of sequential decision-making problems, not just reinforcement learning tasks.
[ ] They require the transition dynamics P to be known in closed form in order to be written down.
[ ] They are only valid in fully observable settings; no analogous equations exist for partially observable problems.
[ ] ✅ Their fixed-point structure is what justifies iterative methods like value iteration and policy iteration.
[ ] ✅ They predate reinforcement learning and were originally developed in the context of dynamic programming.

**Question 10**
**Which of the following statements correctly describe what a policy is in reinforcement learning and how it guides an agent's behavior? Select all that apply.**
[ ] Policies are only used during training; once learning is complete, the agent no longer relies on a policy to act.
[ ] A policy defines the reward function the agent uses to evaluate its actions.
[ ] Policies must be deterministic because reinforcement learning aims to find a single optimal action for each state.
[ ] ✅ A stochastic policy can be beneficial because it enables exploration and can help the agent avoid getting stuck in suboptimal behaviors.
[ ] ✅ A policy specifies how an agent selects actions based on the current state of the environment, thereby directly determining the agent's behavior.
[ ] Policies are typically stochastic during training to encourage exploration, but they must become deterministic once training is complete.

**Question 11**
**You are training a reinforcement-learning agent that controls a security robot patrolling a large area. The agent uses an ε-greedy policy with a fixed exploration probability of ε = 0.1. Which of the following are potential issues with this approach?**
[ ] ✅ A fixed ε does not adapt to the agent's learning stage, potentially causing too little exploration early in training and too much exploration later.
[ ] ✅ Using a fixed ε removes the exploration-exploitation trade-off, since the agent explores and exploits at the same rate throughout training.
[ ] A fixed ε-greedy policy ensures convergence to the optimal policy in finite time, regardless of the size or structure of the environment.
[ ] ✅ With a fixed and relatively small exploration rate, some regions of the environment may be visited too infrequently, causing the agent to miss threats in rarely explored areas.
[ ] A fixed ε-greedy policy guarantees uniform coverage of the environment, ensuring that all regions are explored equally often.
[ ] ✅ Even after the agent has learned a good policy, a fixed ε forces random actions that may reduce performance or lead to unsafe behavior in a security-critical setting.

### Section 16.1-16.8: Options and Temporal Abstraction

**Question 12**
**Which of the following best describes the key innovation that options provide over primitive actions in reinforcement learning?**
a) Options provide a way to parameterize policies using neural networks instead of tables
b) Options allow the agent to learn multiple value functions simultaneously
c) ✅ Options enable temporally extended actions that can execute over multiple time steps, providing abstraction and potentially improving learning efficiency
d) Options are a method for handling continuous action spaces by discretizing them

**Question 13**
**Which of the following components are required to fully specify an option in the options framework? Select all that apply.**
[ ] ✅ Policy π: a mapping from states to actions (or action probabilities) that guides behavior while the option is active
[ ] ✅ Termination condition β: a function that specifies the probability of terminating the option in each state
[ ] ✅ Initiation set I: the set of states where the option can be initiated
[ ] Reward function R: the immediate reward received for executing the option
[ ] Value function V: the expected return when following the option
[ ] Discount factor γ: the discount rate specific to the option

**Question 14**
**What is the primary advantage of using options in reinforcement learning environments with long time horizons or sparse rewards?**
a) Options guarantee convergence to the optimal solution faster than primitive actions
b) Options eliminate the need for exploration by providing predetermined action sequences
c) ✅ Options can provide meaningful subgoals and temporal structure that help guide learning and reduce the effective planning depth
d) Options reduce the computational complexity by decreasing the number of possible states

**Question 15**
**Which of the following statements correctly describe the relationship between options and hierarchical reinforcement learning? Select all that apply.**
[ ] Options and hierarchical RL are completely unrelated concepts with different goals
[ ] Options are only useful in single-agent settings, while hierarchical RL is for multi-agent systems
[ ] ✅ Options provide a concrete framework for implementing hierarchical policies, where high-level policies select options and low-level policies execute them
[ ] ✅ Hierarchical RL can be viewed as a generalization of the options framework to multiple levels of abstraction
[ ] Options always require a predefined hierarchy, while hierarchical RL learns the hierarchy automatically
[ ] ✅ Both options and hierarchical RL aim to address the curse of dimensionality and improve sample efficiency through temporal abstraction

---

## Quiz 2: Dynamic Programming & Planning (Sections 4.1-4.8, 8.1-8.5, 8.12-8.13, 5.1-5.4, 5.10, 6.1-6.7, 6.9)

### Section 4.1-4.8: Dynamic Programming

**Question 16**
**Which of the following best captures the defining benefit of an off-policy algorithm?**
a) It guarantees faster convergence than any on-policy algorithm in the same environment.
b) It avoids the need for a value function by directly optimizing the policy from sampled returns.
c) ✅ It can learn about a target policy using data generated by a different behavior policy, enabling reuse of past experience and exploration data.
d) It eliminates the need for exploration because the target policy can be learned purely from optimal demonstrations.

**Question 17**
**A classmate argues: "We should always prefer off-policy algorithms over on-policy ones, because they're strictly more sample-efficient and converge faster." What is the best response?**
a) Agree: off-policy methods dominate on-policy methods in both sample efficiency and wall-clock convergence.
b) Agree in theory, but disagree in practice only because off-policy methods require more compute per update.
c) Disagree: off-policy methods are actually less sample-efficient because they must correct for the mismatch between behavior and target policies.
d) ✅ Disagree: off-policy methods are often more sample-efficient due to data reuse, but they can be harder to stabilize (especially with function approximation) and are not universally faster to converge.

**Question 18**
**Which of the following statements correctly describe the fundamental differences between policy iteration and value iteration in dynamic programming? Select all that apply.**
[ ] Policy iteration always converges in fewer iterations than value iteration.
[ ] Value iteration requires explicit policy evaluation steps, while policy iteration does not.
[ ] ✅ Policy iteration alternates between policy evaluation and policy improvement, while value iteration combines these into a single update step.
[ ] ✅ Value iteration updates values using the Bellman optimality equation directly, while policy iteration uses the Bellman evaluation equation during evaluation phases.
[ ] Policy iteration is guaranteed to converge to the optimal policy, while value iteration may converge to a suboptimal policy.
[ ] ✅ Both methods are guaranteed to converge to the optimal value function given sufficient iterations, but they differ in their computational trade-offs.

**Question 19**
**Consider the claim: "Problems that can be represented as POMDPs cannot be represented as MDPs." Which of the following best evaluates this claim?**
a) True: partial observability fundamentally breaks the Markov property, so no MDP formulation of a POMDP is possible.
b) ✅ False: every POMDP can be reformulated as an MDP over belief states, where the belief (a probability distribution over the underlying states) serves as a Markov state that summarizes the entire observation-action history.
c) True: while POMDPs and MDPs share some structure, the hidden-state aspect of a POMDP cannot be captured in any MDP.
d) False: any POMDP reduces directly to an MDP over the original (hidden) state space once enough observations have been collected.

### Section 8.1-8.5, 8.12-8.13: Planning and Learning

**Question 20**
**Which of the following statements correctly distinguish between planning and learning in reinforcement learning? Select all that apply.**
[ ] Planning and learning are identical processes that both require interaction with the environment.
[ ] Planning is always more efficient than learning because it uses a model of the environment.
[ ] ✅ Planning uses a model of the environment to simulate experience and improve policies without real interaction, while learning learns directly from actual experience.
[ ] ✅ Planning can be performed offline before any real interaction, while learning requires ongoing interaction with the environment.
[ ] Learning is only necessary when the environment model is unknown, while planning requires a perfect model.
[ ] ✅ Model-based methods combine planning and learning by learning a model from experience and then using it for planning.

**Question 21**
**What is the key insight behind the Dyna architecture for integrating planning and learning?**
a) Dyna separates planning and learning completely to avoid interference between them
b) Dyna uses planning only for evaluation and learning only for improvement
c) ✅ Dyna intermixes real experience with simulated experience from a learned model, using both to update value estimates
d) Dyna replaces learning entirely with planning once a sufficient model is learned

**Question 22**
**Which of the following statements correctly describe prioritized sweeping and its advantages over standard planning methods? Select all that apply.**
[ ] Prioritized sweeping updates states in random order to ensure uniform coverage.
[ ] Prioritized sweeping requires more computation per update than standard sweeping.
[ ] ✅ Prioritized sweeping prioritizes updates to states whose values are expected to change the most, potentially improving efficiency.
[ ] ✅ Prioritized sweeping can focus computational effort on the most relevant parts of the state space, leading to faster convergence.
[ ] Prioritized sweeping is only applicable to deterministic environments.
[ ] ✅ Prioritized sweeping uses a priority queue to determine which state updates to perform first, based on the magnitude of Bellman errors.

### Section 5.1-5.4, 5.10: Monte Carlo Methods

**Question 23**
**Which of the following statements correctly describe the fundamental characteristics of Monte Carlo methods in reinforcement learning? Select all that apply.**
[ ] Monte Carlo methods require a complete model of the environment to compute value estimates.
[ ] Monte Carlo methods update value estimates after every action, providing immediate feedback.
[ ] ✅ Monte Carlo methods learn from complete episodes, using the actual return experienced rather than estimated returns.
[ ] ✅ Monte Carlo methods can learn optimal behavior without requiring knowledge of the environment dynamics.
[ ] Monte Carlo methods are only applicable to episodic tasks that naturally terminate.
[ ] ✅ Monte Carlo methods have the advantage of being unbiased in their value estimates, unlike temporal difference methods.

**Question 24**
**What is the key difference between first-visit and every-visit Monte Carlo methods?**
a) First-visit methods only work for deterministic policies, while every-visit methods work for stochastic policies
b) First-visit methods converge faster than every-visit methods in all environments
c) ✅ First-visit methods use only the return following the first visit to a state in an episode, while every-visit methods average returns from all visits to a state
d) First-visit methods require less memory than every-visit methods

**Question 25**
**Which of the following statements correctly describe off-policy learning in the context of Monte Carlo methods? Select all that apply.**
[ ] Off-policy Monte Carlo methods are always more sample-efficient than on-policy methods.
[ ] Off-policy learning requires the behavior and target policies to be identical.
[ ] ✅ Off-policy Monte Carlo methods use importance sampling to evaluate a target policy using data from a different behavior policy.
[ ] ✅ Ordinary importance sampling can have high variance, while weighted importance sampling can reduce variance at the cost of some bias.
[ ] Off-policy Monte Carlo methods eliminate the need for exploration entirely.
[ ] ✅ Off-policy learning enables the reuse of experience collected under different policies, potentially improving sample efficiency.

### Section 6.1-6.7, 6.9: Temporal Difference Learning

**Question 26**
**Which of the following statements correctly describe the fundamental concept of Temporal-Difference (TD) learning and how it differs from other reinforcement learning methods? Select all that apply.**
[ ] TD learning avoids using value functions entirely and instead searches directly over policies using population-based optimization.
[ ] TD learning requires complete knowledge of the environment's transition probabilities and reward function in order to compute value updates.
[ ] ✅ By relying on bootstrapped estimates of future value, TD learning can learn from incomplete episodes and does not require waiting for terminal states.
[ ] TD learning guarantees faster convergence than Monte Carlo methods in all environments because it uses bootstrapping.
[ ] ✅ TD learning updates value estimates using the difference between successive predictions, rather than waiting until the end of an episode to observe the full return.
[ ] ✅ TD learning combines ideas from dynamic programming and Monte Carlo methods by using bootstrapping while still learning directly from experience.

**Question 27**
**What is the TD error and why is it central to TD learning algorithms?**
a) The TD error is the difference between the actual reward and the predicted reward, used to update the reward function
b) The TD error is a measure of how much the policy has changed between updates
c) ✅ The TD error is the difference between the predicted value and the updated estimate based on the next state and reward, serving as the learning signal for value updates
d) The TD error is the computational error that occurs when TD algorithms fail to converge

**Question 28**
**Which of the following statements correctly distinguish between SARSA and Q-learning? Select all that apply.**
[ ] SARSA is an off-policy algorithm, while Q-learning is an on-policy algorithm.
[ ] Q-learning always converges faster than SARSA in all environments.
[ ] ✅ SARSA updates Q-values using the action actually taken in the next state (following the current policy), while Q-learning uses the maximum Q-value over all possible actions in the next state.
[ ] ✅ SARSA is an on-policy algorithm that learns the value of the policy being followed, while Q-learning is off-policy and learns the optimal policy regardless of the behavior policy.
[ ] Q-learning is only suitable for deterministic environments, while SARSA works in stochastic environments.
[ ] ✅ In environments with significant exploration requirements, SARSA may learn more conservative policies that account for the exploration strategy, while Q-learning learns the optimal policy assuming no exploration.

**Question 29**
**What problem does double Q-learning address and how does it solve it?**
a) Double Q-learning addresses the high variance of TD learning by using two separate learning rates
b) Double Q-learning solves the problem of slow convergence by updating Q-values twice per step
c) ✅ Double Q-learning addresses the overestimation bias in Q-learning by using two Q-functions and having each evaluate the other's actions
d) Double Q-learning eliminates the need for exploration by using double the exploration strategies

---

## Quiz 3: Function Approximation & Policy Gradient (Sections 7.1-7.2, 7.7, 12.1-12.5, 12.7, 12.10-12.13)

### Section 7.1-7.2, 7.7: Function Approximation

**Question 30**
**Why is function approximation often necessary in reinforcement learning? Select all that apply.**
[ ] Tabular methods cannot converge to optimal solutions.
[ ] Neural networks require it to compute gradients.
[ ] ✅ The environment may have continuous state variables.
[ ] ✅ Function approximation enables generalization across similar states.
[ ] ✅ The state or action space may be too large to enumerate explicitly.

**Question 31**
**Which of the following statements correctly describe the primary trade-offs and challenges associated with using function approximation in reinforcement learning? Select all that apply.**
[ ] ✅ It reduces memory requirements in problems with very large or continuous state spaces.
[ ] It guarantees improved sample efficiency because fewer parameters are stored than in a table.
[ ] ✅ It can lead to instability or divergence, particularly when combined with bootstrapping and nonlinear function approximators.
[ ] It eliminates variance in value estimates by smoothing across states.
[ ] ✅ It may introduce approximation bias if the chosen model class cannot represent the true value function.
[ ] Function approximation removes the need to carefully tune learning rates since parameters are shared across states.
[ ] Any bias introduced by function approximation necessarily harms convergence and should be avoided entirely.
[ ] It requires deep neural networks; linear models cannot meaningfully generalize.
[ ] ✅ It enables generalization across similar states or actions, which is essential in large or continuous spaces.
[ ] ✅ It may overfit limited or correlated training data, degrading generalization performance.

**Question 32**
**A self-driving car uses a neural network–based function approximator to estimate Q-values in a continuous state space. During training, it frequently collides with obstacles in certain scenarios. Which of the following factors are plausible contributors to this issue, and which interventions could meaningfully improve performance? Select all that apply.**
[ ] Reducing the learning rate is guaranteed to eliminate instability caused by bootstrapping.
[ ] Increasing network depth alone will guarantee improved safety performance by enhancing representational power.
[ ] ✅ Bootstrapped targets combined with nonlinear function approximation can amplify estimation errors and destabilize learning.
[ ] Because neural networks generalize across nearby states, localized failures imply insufficient training time rather than architectural limitations.
[ ] ✅ If collisions occur only in rare scenarios, insufficient state-space coverage during exploration may prevent accurate value estimation in those regions.
[ ] The use of a neural network implies approximation bias is negligible compared to tabular methods.
[ ] ✅ The neural network may not adequately represent steep changes in the value function near obstacles, leading to systematically inaccurate Q-estimates in safety-critical regions.
[ ] ✅ Correlated updates from sequential driving data may bias gradient steps and slow or destabilize convergence.

### Section 12.1-12.5, 12.7, 12.10-12.13: Policy Gradient Methods

**Question 33**
**Which statements correctly describe key differences between action-value-based methods (e.g., Q-learning-style approaches) and policy gradient methods, and when one may be preferable? Select all that apply.**
[ ] The defining distinction is that action-value methods are always on-policy while policy gradient methods are always off-policy.
[ ] ✅ Policy gradient methods directly optimize a parameterized policy by ascending an objective such as expected return, without requiring an explicit maximization over actions.
[ ] Action-value-based methods are completely unsuitable for continuous action spaces and can never be used unless the action space is discrete.
[ ] Policy gradient methods cannot make use of value functions; they only operate on policies and returns.
[ ] ✅ Action-value-based methods primarily learn an estimate of Q(s,a) and then derive a policy from it (e.g., by choosing actions that maximize the estimated action-value).
[ ] ✅ Policy gradient methods are often a natural fit for continuous action spaces because they can parameterize a continuous action distribution (e.g., Gaussian) and sample actions from it, avoiding discretization.

**Question 34**
**Policy gradient methods such as REINFORCE often exhibit high variance in their gradient estimates. Which of the following statements correctly describe (i) sources of this variance and/or (ii) techniques used to mitigate it?**
[ ] ✅ Actor-critic methods reduce variance by using a learned value function (critic) to provide lower-variance targets for policy updates.
[ ] ✅ High variance primarily affects the speed and stability of learning rather than the asymptotic optimality of the method (assuming sufficient exploration and training).
[ ] ✅ Reward normalization or rescaling (e.g., standardizing returns within a batch) can help stabilize updates and improve learning dynamics.
[ ] The primary source of variance in policy gradient methods is stochastic action sampling; eliminating stochasticity from the policy removes the main variance problem.
[ ] High variance in policy gradient methods is fundamentally unavoidable and cannot be meaningfully reduced without introducing bias.
[ ] ✅ A major source of variance in REINFORCE is the Monte Carlo estimation of returns over full trajectories, which introduces noise into gradient updates.

**Question 35**
**You are designing a reinforcement learning controller for a robot arm that must pick up and place fragile objects using a continuous action space. Which of the following statements provide sound reasoning about algorithm choice and sim-to-real transfer? Select all that apply.**
[ ] If training occurs in a noise-free simulator, no additional steps are required to handle real-world sensor noise during deployment.
[ ] ✅ Policy gradient methods are often a natural choice for continuous control because they directly parameterize a policy over continuous actions, avoiding the need for explicit action maximization.
[ ] ✅ Modeling a stochastic policy during training can help the agent manage uncertainty and improve exploration in delicate manipulation tasks.
[ ] Policy gradient methods inherently solve all optimization and stability challenges in continuous control tasks without additional architectural considerations.
[ ] ✅ Action-value-based methods can be adapted to continuous action spaces (e.g., via discretization or specialized architectures), but this may introduce inefficiencies or optimization challenges.
[ ] To ensure successful transfer to the real robot, it is best to keep the simulator perfectly noise-free so the learned policy does not become confused by artificial perturbations.
[ ] ✅ Actor-critic approaches can improve stability in continuous control by combining a parameterized policy (actor) with a learned value function (critic).

**Question 36**
**What is the policy gradient theorem and why is it fundamental to policy gradient methods?**
a) The policy gradient theorem states that all policy gradient methods converge to the same optimal policy
b) The policy gradient theorem provides a way to compute the exact gradient of the expected return with respect to policy parameters
c) ✅ The policy gradient theorem provides an expression for the gradient of the expected return that can be estimated from sampled trajectories, forming the basis for policy gradient algorithms
d) The policy gradient theorem proves that policy gradient methods are always superior to value-based methods

**Question 37**
**Which of the following statements correctly describe natural policy gradient and its relationship to standard policy gradient methods?**
a) Natural policy gradient is simply a policy gradient method with a smaller learning rate
b) Natural policy gradient always converges faster than standard policy gradient methods
c) ✅ Natural policy gradient follows the steepest descent direction in the space of policies when measured using the Fisher information metric, potentially leading to more stable updates
d) Natural policy gradient eliminates the need for baseline functions in policy gradient methods

**Question 38**
**What is the key innovation of Proximal Policy Optimization (PPO) and how does it address stability issues in policy gradient methods?**
a) PPO uses multiple parallel workers to collect experience more efficiently
b) PPO implements a complex trust region optimization algorithm
c) ✅ PPO uses a clipped surrogate objective that prevents large policy updates, improving stability while maintaining simplicity
d) PPO combines policy gradient with Q-learning to get the best of both approaches

---

## Quiz 4: Advanced Topics (Sections 9.1-9.5, 9.7, 9.12, 10.1, 10.6, 11.1-11.3, 11.10, 13.1-13.8)

### Section 9.1-9.5, 9.7, 9.12: On-policy and Off-policy Methods

**Question 39**
**The deadly triad (function approximation, bootstrapping, and off-policy learning) can lead to instability or divergence in reinforcement learning. Which of the following statements correctly explain why off-policy algorithms are generally more prone to instability than on-policy algorithms? Select all that apply.**
[ ] A stochastic policy can be beneficial because it enables exploration and can help the agent avoid getting stuck in suboptimal behaviors.
[ ] ✅ Off-policy learning introduces a mismatch between the behavior policy (that generates data) and the target policy (being evaluated or improved), which can amplify approximation and bootstrapping errors.
[ ] ✅ On-policy methods such as SARSA reduce instability risk because the behavior and target policies are aligned, limiting distribution mismatch during updates.
[ ] The deadly triad only arises in tabular settings; instability is primarily a concern when using deep neural networks.
[ ] ✅ In Q-learning, the use of a max operator over estimated action values during bootstrapping can propagate overestimation or approximation errors when learning from off-policy data.
[ ] Off-policy algorithms are inherently unstable and cannot be made stable when combined with function approximation.
[ ] ✅ Bootstrapping with function approximation can cause instability even in on-policy methods, though the risk is typically lower than in off-policy settings.
[ ] SARSA is completely immune to instability from the deadly triad because it updates using data generated by its own policy.

**Question 40**
**An agent is learning a complex video game using Q-learning with function approximation, bootstrapping, and off-policy updates. During training, the Q-values begin to fluctuate wildly and eventually diverge. Performance deteriorates as the agent explores more states. Which of the following statements correctly diagnose the likely cause of the instability? Select all that apply.**
[ ] The instability occurs because the agent explores more states; exploration itself is the fundamental cause of divergence.
[ ] On-policy methods are immune to similar instability issues when combined with function approximation and bootstrapping.
[ ] Increasing the amount of training data alone will reliably eliminate the instability.
[ ] ✅ Off-policy updates can propagate errors because the targets depend on estimated Q-values that may be inaccurate or poorly represented by the function approximator.
[ ] The divergence is caused solely by the use of function approximation; removing bootstrapping would not affect stability.
[ ] ✅ The instability likely arises from the interaction of function approximation, bootstrapping, and off-policy learning (the deadly triad), which can amplify approximation errors.
[ ] ✅ As Q-learning bootstraps using a max over estimated Q-values, errors can be recursively reinforced and grow over time when combined with function approximation.

**Question 41**
**Given the instability described above, which of the following are sound mitigation strategies, and why? Select all that apply.**
[ ] If divergence occurs, the most reliable solution is simply to collect more off-policy data without modifying the update rule.
[ ] ✅ Careful hyperparameter tuning (e.g., learning rate, batch size, exploration schedule) can improve stability, though it may not be sufficient on its own.
[ ] ✅ Using a target network that updates more slowly than the online network can reduce harmful feedback loops in bootstrapped targets.
[ ] ✅ Experience replay can improve stability by breaking temporal correlations between consecutive samples and smoothing updates.
[ ] Experience replay guarantees convergence because it ensures the data distribution becomes stationary.
[ ] Increasing the learning rate allows the model to correct divergence faster and therefore improves stability.
[ ] ✅ Combining experience replay, target networks, and appropriate hyperparameter tuning is often more effective than relying on any single intervention.

**Question 42**
**In deep Q-learning, instability often arises due to the interaction of function approximation, bootstrapping, and off-policy updates. Techniques such as experience replay and target networks are commonly used to mitigate divergence. Which of the following statements correctly explain why these techniques improve stability? Select all that apply.**
[ ] ✅ A slowly updated target network helps prevent harmful feedback loops in which the network rapidly chases a moving bootstrap target.
[ ] ✅ Without target networks, the same parameters are used to compute both the current Q-values and the bootstrap targets, which can amplify approximation errors.
[ ] ✅ Experience replay reduces temporal correlation between consecutive samples, making stochastic gradient updates closer to i.i.d. assumptions underlying many optimization methods.
[ ] ✅ Experience replay smooths the data distribution seen during updates, reducing oscillations caused by rapid shifts in visited states.
[ ] Target networks guarantee that the Bellman operator becomes a contraction, ensuring convergence under all function approximators.
[ ] Experience replay eliminates the deadly triad by removing off-policy learning from the update rule.

### Section 10.1, 10.6: Approximate Solution Methods

**Question 43**
**Which of the following statements correctly describe least-squares TD methods and their advantages over standard TD learning?**
a) Least-squares TD methods use stochastic gradient descent to minimize TD error
b) Least-squares TD methods are always faster than standard TD methods in all environments
c) ✅ Least-squares TD methods use batch least-squares regression to find the optimal function approximation parameters directly, potentially converging in fewer iterations
d) Least-squares TD methods eliminate the need for exploration entirely

**Question 44**
**What is the key challenge in applying dynamic programming methods to large-scale reinforcement learning problems, and how do approximate methods address this?**
a) The challenge is that dynamic programming methods require too much memory; approximate methods use less memory
b) The challenge is that dynamic programming methods are too slow; approximate methods use faster algorithms
c) ✅ The challenge is that dynamic programming methods require iterating over all states, which is infeasible for large or continuous state spaces; approximate methods use function approximation to generalize across states
d) The challenge is that dynamic programming methods don't work with stochastic environments; approximate methods handle stochasticity

### Section 11.1-11.3, 11.10: Eligibility Traces

**Question 45**
**Which of the following statements correctly describe the concept of eligibility traces and their role in reinforcement learning? Select all that apply.**
[ ] Eligibility traces are only used in Monte Carlo methods and have no application in TD learning.
[ ] Eligibility traces eliminate the need for discount factors in reinforcement learning.
[ ] ✅ Eligibility traces provide a mechanism for assigning credit to past states and actions that contributed to the current reward.
[ ] ✅ Eligibility traces can be viewed as a bridge between Monte Carlo methods (full credit assignment) and TD methods (one-step credit assignment).
[ ] Eligibility traces are only applicable to episodic tasks and cannot be used in continuing tasks.
[ ] ✅ The trace decay parameter λ determines how far back in time credit is assigned, with λ = 0 reducing to one-step TD and λ = 1 approaching Monte Carlo behavior.

**Question 46**
**What is the fundamental difference between the forward view and backward view of eligibility traces?**
a) The forward view looks backward in time while the backward view looks forward in time
b) The forward view is used for on-policy learning while the backward view is used for off-policy learning
c) ✅ The forward view considers the contribution of current rewards to future value estimates, while the backward view updates past states based on current TD errors
d) The forward view requires knowledge of future rewards while the backward view only requires current information

**Question 47**
**How does the parameter λ (lambda) in eligibility traces control the trade-off between different learning methods?**
a) λ controls the learning rate, with higher values leading to faster learning
b) λ controls the exploration rate, with higher values leading to more exploration
c) ✅ λ controls the temporal extent of credit assignment, with λ = 0 corresponding to one-step TD learning and λ = 1 corresponding to Monte Carlo learning
d) λ controls the discount factor, replacing the need for γ in the return calculation

### Section 13.1-13.8: Policy Gradient with Function Approximation

**Question 48**
**Which of the following statements correctly describe the compatible function approximation condition in policy gradient methods?**
a) The condition requires that the function approximator be a neural network
b) The condition ensures that the policy gradient is always positive
c) ✅ The condition specifies that the function approximator's gradient with respect to parameters should be proportional to the feature vector used in the policy gradient update
d) The condition guarantees convergence to the optimal policy

**Question 49**
**What is the advantage function in actor-critic methods and how does it improve learning?**
a) The advantage function is the same as the Q-function and provides no additional benefit
b) The advantage function replaces the need for a value function in actor-critic methods
c) ✅ The advantage function A(s,a) = Q(s,a) - V(s) measures how much better an action is than the average action in a state, reducing variance in policy gradient updates
d) The advantage function is only used in on-policy actor-critic methods

**Question 50**
**Which of the following statements correctly describe the relationship between natural policy gradient and trust region methods in policy optimization?**
a) Natural policy gradient and trust region methods are completely unrelated approaches
b) Natural policy gradient is a specific implementation of trust region methods
c) ✅ Both methods aim to make more conservative policy updates, but natural gradient uses the Fisher information metric while trust region methods explicitly constrain policy changes
d) Trust region methods are always superior to natural policy gradient methods

---

## Quiz 5: Psychology and Neuroscience (Section 17.3)

### Section 17.3: Psychological and Neuroscientific Models

**Question 51**
**Which of the following best describes the temporal difference (TD) error model of dopamine signaling in the brain?**
a) The theory that dopamine neurons encode reward prediction errors in a supervised learning framework
b) A model suggesting that dopamine release is proportional to the magnitude of rewards received
c) ✅ The theory that phasic dopamine neuron activity encodes TD prediction errors, firing when rewards are better than expected and being suppressed when worse than expected
d) A model proposing that dopamine controls the learning rate in neural circuits

**Question 52**
**Which of the following evidence supports the TD error model of dopamine signaling? Select all that apply.**
[ ] Dopamine neurons fire at the same rate regardless of reward magnitude
[ ] Lesions to dopamine systems have no effect on learning-like behaviors
[ ] ✅ Dopamine neurons show phasic responses to unexpected rewards and conditioned stimuli that predict reward
[ ] ✅ The pattern of dopamine neuron activity shifts from reward delivery to reward-predicting cues during learning, consistent with TD error predictions
[ ] ✅ Pharmacological manipulation of dopamine systems affects behaviors consistent with RL-like prediction error signaling
[ ] Human imaging studies show dopamine-related brain regions responding to prediction errors

**Question 53**
**What is the distinction between model-based and model-free reinforcement learning in the brain, and how does this relate to different neural systems?**
a) Model-based learning occurs in the motor cortex while model-free learning occurs in sensory cortex
b) Model-based learning uses explicit models while model-free learning uses cached values; they involve different brain regions like prefrontal cortex vs. striatum
c) ✅ Model-free learning involves cached value signals in the striatum (habit system), while model-based learning involves planning and prospective thinking in prefrontal cortex and hippocampus
d) Model-based learning is faster than model-free learning and involves different neurotransmitters

**Question 54**
**How does the successor representation relate to traditional reinforcement learning frameworks and what neural evidence supports it?**
a) The successor representation is identical to the standard value function used in RL
b) The successor representation replaces the need for dopamine in learning
c) ✅ The successor representation separates expected future state occupancy from reward predictions, with evidence from hippocampal place cells and grid cells
d) The successor representation is only applicable to artificial neural networks

**Question 55**
**Which of the following statements correctly describe the relationship between reinforcement learning algorithms and neural implementation in the brain? Select all that apply.**
[ ] The brain implements exact RL algorithms with perfect mathematical precision
[ ] Dopamine signals implement the exact TD error formula with no noise or approximation
[ ] ✅ Neural systems implement approximate versions of RL algorithms, with noise, constraints, and biological limitations
[ ] ✅ Different brain regions appear to implement different components of RL frameworks (e.g., striatum for value, dopamine for prediction errors, prefrontal cortex for planning)
[ ] ✅ The correspondence between RL algorithms and neural systems is metaphorical rather than literal, with many simplifications and approximations
[ ] All RL algorithms have direct one-to-one mappings onto specific neural circuits

---

## Quiz 6: Multi-armed Bandits (Sections 2.1-2.7, 2.10)

### Section 2.1-2.7, 2.10: Multi-armed Bandit Problems

**Question 56**
**Which of the following best describes the fundamental challenge in the k-armed bandit problem?**
a) The agent must learn the optimal action without any feedback from the environment
b) The agent must choose between exploration and exploitation with incomplete information about action values
c) ✅ The agent faces the exploration-exploitation dilemma: it must balance trying new actions to discover their values with exploiting known good actions to maximize reward
d) The agent must handle a large state space with limited computational resources

**Question 57**
**Which of the following statements correctly describe the action-value estimates in bandit problems and how they are updated? Select all that apply.**
[ ] Action-value estimates are always exact and require no approximation
[ ] Action-value estimates are updated only at the end of each episode
[ ] ✅ Action-value estimates Q_t(a) represent the expected reward for taking action a, updated incrementally as new rewards are observed
[ ] ✅ The sample-average method updates Q_t(a) by maintaining the running average of rewards received for action a
[ ] ✅ Incremental update formulas allow constant-time and constant-memory updates to action-value estimates
[ ] Action-value estimates can never be negative in bandit problems

**Question 58**
**What is the key insight behind upper-confidence bound (UCB) action selection in bandits?**
a) UCB selects actions that have the highest estimated value regardless of uncertainty
b) UCB uses a fixed exploration rate like ε-greedy but with better theoretical properties
c) ✅ UCB balances exploration and exploitation by selecting actions that could plausibly be optimal based on both their estimated values and the uncertainty in those estimates
d) UCB requires prior knowledge about the true action values to work effectively

**Question 59**
**Which of the following statements correctly describe the optimism in the face of uncertainty principle and its implementation in bandit algorithms? Select all that apply.**
[ ] Optimism means always assuming the worst-case scenario for each action
[ ] Optimism requires knowing the true action values in advance
[ ] ✅ Optimism in the face of uncertainty involves initializing action-value estimates optimistically (higher than the true expected values) to encourage exploration
[ ] ✅ Optimistic initialization can be viewed as a simple way to implement exploration that gradually shifts to exploitation as estimates become more accurate
[ ] ✅ The effectiveness of optimistic initialization depends on the problem structure and can sometimes lead to suboptimal behavior
[ ] Optimism is equivalent to using a high exploration rate in ε-greedy methods

**Question 60**
**How do gradient bandit algorithms differ from value-based methods like ε-greedy and UCB?**
a) Gradient bandits use neural networks while value-based methods use tables
b) Gradient bandits only work for continuous action spaces
c) ✅ Gradient bandits learn a preference for each action using stochastic gradient ascent on the numerical preference values, rather than explicitly estimating action values
d) Gradient bandits always converge faster than value-based methods

**Question 61**
**Which of the following statements correctly describe contextual bandits and how they extend the basic bandit framework?**
a) Contextual bandits are identical to basic bandits but with more actions
b) Contextual bandits require the context to be independent of the rewards
c) ✅ Contextual bandits extend the basic framework by providing additional information (context) at each step that can help predict which actions will be effective
d) Contextual bandits eliminate the exploration-exploitation trade-off

**Question 62**
**What is the key assumption that makes the bandit problem simpler than full reinforcement learning problems?**
a) Bandit problems assume deterministic rewards
b) Bandit problems assume no discounting of future rewards
c) ✅ Bandit problems assume a single state, so actions don't affect future states or the availability of future rewards
d) Bandit problems assume the agent knows the true reward probabilities

**Question 63**
**Which of the following statements correctly describe the relationship between bandit problems and reinforcement learning more generally? Select all that apply.**
[ ] Bandit problems are completely unrelated to reinforcement learning
[ ] All reinforcement learning problems can be reduced to bandit problems
[ ] ✅ Bandit problems can be viewed as a special case of reinforcement learning where there is only one state
[ ] ✅ Many concepts from bandit problems (exploration-exploitation, action-value estimation) generalize to full reinforcement learning
[ ] ✅ Bandit algorithms provide insight into the exploration-exploitation trade-off that is fundamental to all of reinforcement learning
[ ] Bandit problems always have optimal solutions that can be found analytically

---

## Answer Key

### Quiz 1 Answers
1: c) ✅ Learning through trial-and-error interaction where actions influence both rewards and future data distribution
2: ✅ Reinforcement learning problems are inherently sequential... ✅ Reinforcement learning differs from supervised and unsupervised learning... ✅ In reinforcement learning, the learning signal is typically a scalar reward...
3: ✅ Exploration is necessary in reinforcement learning... ✅ The dilemma is unique to reinforcement learning... ✅ Excessive exploitation can prevent the agent...
4: ✅ An MDP is mainly a conceptual tool for describing simple reinforcement learning problems...
5: ✅ Reward: A scalar signal derived from user engagement metrics... ✅ Transition probabilities: A stochastic model... ✅ Action: Selecting which video... ✅ State: A compact representation of the user...
6: ✅ A value function estimates the expected return... ✅ The return is the cumulative sum of future rewards... ✅ The reward signal is the immediate scalar feedback...
7: ✅ The terminal failure state has very low value... ✅ Battery level is part of the state... ✅ Returning to base transitions the agent... ✅ The discount factor can make future rewards...
8: d) ✅ A recursive relationship between the value of a state...
9: ✅ They can be formulated for continuous state and/or action spaces... ✅ They can be written in both a policy-evaluation form... ✅ They apply to a broad class of sequential decision-making problems... ✅ Their fixed-point structure is what justifies iterative methods... ✅ They predate reinforcement learning...
10: ✅ A stochastic policy can be beneficial... ✅ A policy specifies how an agent selects actions...
11: ✅ A fixed ε does not adapt to the agent's learning stage... ✅ Using a fixed ε removes the exploration-exploitation trade-off... ✅ With a fixed and relatively small exploration rate... ✅ Even after the agent has learned a good policy...
12: c) ✅ Options enable temporally extended actions...
13: ✅ Policy π: a mapping from states to actions... ✅ Termination condition β: a function that specifies... ✅ Initiation set I: the set of states...
14: c) ✅ Options can provide meaningful subgoals...
15: ✅ Options provide a concrete framework for implementing hierarchical policies... ✅ Hierarchical RL can be viewed as a generalization... ✅ Both options and hierarchical RL aim to address...

### Quiz 2 Answers
16: c) ✅ It can learn about a target policy using data generated by a different behavior policy...
17: d) ✅ Disagree: off-policy methods are often more sample-efficient...
18: ✅ Policy iteration alternates between policy evaluation and policy improvement... ✅ Value iteration updates values using the Bellman optimality equation... ✅ Both methods are guaranteed to converge...
19: b) ✅ False: every POMDP can be reformulated as an MDP over belief states...
20: ✅ Planning uses a model of the environment to simulate experience... ✅ Planning can be performed offline before any real interaction... ✅ Model-based methods combine planning and learning...
21: c) ✅ Dyna intermixes real experience with simulated experience...
22: ✅ Prioritized sweeping prioritizes updates to states... ✅ Prioritized sweeping can focus computational effort... ✅ Prioritized sweeping uses a priority queue...
23: ✅ Monte Carlo methods learn from complete episodes... ✅ Monte Carlo methods can learn optimal behavior... ✅ Monte Carlo methods have the advantage of being unbiased...
24: c) ✅ First-visit methods use only the return following the first visit...
25: ✅ Off-policy Monte Carlo methods use importance sampling... ✅ Ordinary importance sampling can have high variance... ✅ Off-policy learning enables the reuse of experience...
26: ✅ By relying on bootstrapped estimates of future value... ✅ TD learning updates value estimates using the difference... ✅ TD learning combines ideas from dynamic programming and Monte Carlo...
27: c) ✅ The TD error is the difference between the predicted value...
28: ✅ SARSA updates Q-values using the action actually taken... ✅ SARSA is an on-policy algorithm... ✅ In environments with significant exploration requirements...
29: c) ✅ Double Q-learning addresses the overestimation bias...

### Quiz 3 Answers
30: ✅ The environment may have continuous state variables... ✅ Function approximation enables generalization... ✅ The state or action space may be too large...
31: ✅ It reduces memory requirements... ✅ It can lead to instability or divergence... ✅ It may introduce approximation bias... ✅ It enables generalization... ✅ It may overfit limited or correlated training data...
32: ✅ Bootstrapped targets combined with nonlinear function approximation... ✅ If collisions occur only in rare scenarios... ✅ The neural network may not adequately represent steep changes... ✅ Correlated updates from sequential driving data...
33: ✅ Policy gradient methods directly optimize a parameterized policy... ✅ Action-value-based methods primarily learn an estimate... ✅ Policy gradient methods are often a natural fit...
34: ✅ Actor-critic methods reduce variance... ✅ High variance primarily affects the speed and stability... ✅ Reward normalization or rescaling... ✅ A major source of variance in REINFORCE...
35: ✅ Policy gradient methods are often a natural choice... ✅ Modeling a stochastic policy during training... ✅ Action-value-based methods can be adapted... ✅ Actor-critic approaches can improve stability...
36: c) ✅ The policy gradient theorem provides an expression for the gradient...
37: c) ✅ Natural policy gradient follows the steepest descent direction...
38: c) ✅ PPO uses a clipped surrogate objective...

### Quiz 4 Answers
39: ✅ Off-policy learning introduces a mismatch... ✅ On-policy methods such as SARSA reduce instability risk... ✅ In Q-learning, the use of a max operator... ✅ Bootstrapping with function approximation can cause instability...
40: ✅ Off-policy updates can propagate errors... ✅ The instability likely arises from the interaction... ✅ As Q-learning bootstraps using a max...
41: ✅ Careful hyperparameter tuning... ✅ Using a target network that updates more slowly... ✅ Experience replay can improve stability... ✅ Combining experience replay, target networks...
42: ✅ A slowly updated target network helps prevent harmful feedback loops... ✅ Without target networks, the same parameters are used... ✅ Experience replay reduces temporal correlation... ✅ Experience replay smooths the data distribution...
43: c) ✅ Least-squares TD methods use batch least-squares regression...
44: c) ✅ The challenge is that dynamic programming methods require iterating over all states...
45: ✅ Eligibility traces provide a mechanism for assigning credit... ✅ Eligibility traces can be viewed as a bridge... ✅ The trace decay parameter λ determines...
46: c) ✅ The forward view considers the contribution of current rewards... ✅ The backward view updates past states...
47: c) ✅ λ controls the temporal extent of credit assignment...
48: c) ✅ The condition specifies that the function approximator's gradient...
49: c) ✅ The advantage function A(s,a) = Q(s,a) - V(s) measures...
50: c) ✅ Both methods aim to make more conservative policy updates...

### Quiz 5 Answers
51: c) ✅ The theory that phasic dopamine neuron activity encodes TD prediction errors...
52: ✅ Dopamine neurons show phasic responses to unexpected rewards... ✅ The pattern of dopamine neuron activity shifts... ✅ Pharmacological manipulation of dopamine systems...
53: c) ✅ Model-free learning involves cached value signals in the striatum...
54: c) ✅ The successor representation separates expected future state occupancy...
55: ✅ Neural systems implement approximate versions... ✅ Different brain regions appear to implement different components... ✅ The correspondence between RL algorithms and neural systems...

### Quiz 6 Answers
56: c) ✅ The agent faces the exploration-exploitation dilemma...
57: ✅ Action-value estimates Q_t(a) represent the expected reward... ✅ The sample-average method updates Q_t(a)... ✅ Incremental update formulas allow constant-time...
58: c) ✅ UCB balances exploration and exploitation by selecting actions...
59: ✅ Optimism in the face of uncertainty involves initializing... ✅ Optimistic initialization can be viewed as a simple way... ✅ The effectiveness of optimistic initialization...
60: c) ✅ Gradient bandits learn a preference for each action...
61: c) ✅ Contextual bandits extend the basic framework by providing...
62: c) ✅ Bandit problems assume a single state...
63: ✅ Bandit problems can be viewed as a special case... ✅ Many concepts from bandit problems... ✅ Bandit algorithms provide insight...
