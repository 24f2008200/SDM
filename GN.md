Mastering Sequential Decision Making: A Conceptual Study Guide
The study of  Sequential Decision Making (SDM)  addresses how an autonomous agent or algorithm ought to choose a sequence of actions over time to minimize cumulative losses (or maximize rewards) in uncertain, dynamic environments. Unlike static machine learning, where predictions are made on independent, identically distributed datasets with complete ground truth, sequential decision making operates online across successive rounds. At each step, the decision maker's choice determines immediate feedback and influences future outcomes.
This study guide provides a structured, conceptual roadmap through the core theoretical frameworks and models taught in the Sequential Decision Making course. To build intuition and high-level comprehension, this guide focuses on the underlying ideas, mechanics, advantages, and limitations of each paradigm while setting aside heavy algebraic derivations and formal mathematical proofs.
1. Foundations of Sequential Decision Making & The Regret Framework
1.1 The Spectrum of Feedback Paradigms
Sequential decision problems are fundamentally categorized by the nature and completeness of the feedback the agent receives after taking an action:
Full Information (Online Learning) : In this paradigm, after the agent selects an action or decision vector in a given round, the environment reveals the complete loss or reward across  all  possible actions that could have been chosen. The primary challenge is predicting effectively in the face of adversarial or arbitrary sequence changes over time.
Partial Information (Multi-Armed Bandits) : The agent receives feedback  only  for the specific action or "arm" chosen in that round. The loss or reward of unchosen alternatives remains entirely hidden (bandit feedback). This introduces the fundamental trade-off between  exploration  (gathering information about unknown actions) and  exploitation  (leveraging actions currently known to yield good outcomes).
Partial Information with State Transitions (Reinforcement Learning / MDPs) : In addition to partial feedback, the agent's action causes the environment to transition into a new state. Actions have long-term consequences that alter future decision possibilities and reward availability.
1.2 The Concept of Regret
In online and sequential decision making, traditional statistical metrics like generalization error or accuracy are insufficient because the environment may be non-stationary or adversarial. Instead, algorithm performance is evaluated using  Regret .
Regret measures the cumulative difference between the total loss suffered by the algorithm over  $T$  rounds and the total loss of the single best fixed benchmark strategy chosen in hindsight.
Key Concept : A decision algorithm is considered effective if it achieves  sublinear regret . Sublinear regret means that as the number of rounds  $T$  grows to infinity, the average regret per round approaches zero ( $R_T / T \to 0$ ). This guarantees that the algorithm performs, on average, as well as the best fixed decision strategy in hindsight.
1.3 Adversary Models
The environment framing determines the difficulty of the learning task:
Oblivious Adversary : Selects the sequence of losses or rewards for all actions in advance, independent of the algorithm's actual choices during execution.
Adaptive Adversary : Generates the loss in each round based on the past history and decisions made by the algorithm up to that round.
Stochastic Environment : Losses or rewards are drawn independently from unknown, fixed probability distributions associated with each action.
2. Full Information Setting: Learning from Expert Advice & Online Learning
2.1 Learning with Expert Advice
In the classic full-information setting, an algorithm seeks to make predictions by consulting  $d$  "experts." At each round, each expert provides a recommendation, the algorithm makes a choice, and the true outcome is revealed along with the loss incurred by every expert.
Deterministic Weighted Majority (WM)
The Deterministic Weighted Majority algorithm maintains a positive weight for each expert, initialized equally. In each round, the algorithm predicts according to the majority vote of the experts (weighted by their current standings). Whenever an expert makes an incorrect prediction, its weight is penalized by multiplying it by a discount factor  $(1 - \epsilon)$ .
Mechanic : Majority voting based on accumulated credibility weights, followed by multiplicative weight reduction for erroneous experts.
Advantage : Highly intuitive and simple to execute.
Limitation : Vulnerable to adversarial manipulation. Because the decision rule is deterministic, an adversary who knows the algorithm can craft an outcome sequence that repeatedly forces the weighted majority to be wrong, resulting in  linear regret   $O(T)$ .
Randomized Weighted Majority (RWM) / Hedge Algorithm
To overcome the limitations of deterministic decision-making, the Randomized Weighted Majority (also known as the  Hedge  algorithm) introduces randomization. Instead of taking a hard majority vote, the algorithm converts expert weights into a probability distribution over actions and samples an action randomly according to this distribution.
Mechanic : Action selection via sampling from a normalized weight distribution, with exponential weight updates based on observed losses.
Advantage : Randomization prevents the adversary from deterministically predicting and exploiting the algorithm's choice. Hedge achieves  sublinear regret  scaling as  $O(\sqrt{T \log d})$ , where  $d$  is the number of experts.
Limitation : Requires full-information feedback (observing losses for all experts in every round) and requires maintaining and updating weights across all  $d$  candidates.
2.2 The Doubling Trick & Horizon Independence
Standard online algorithms often require knowing the total number of rounds  $T$  in advance to set parameters such as the learning rate or discount factor  $\epsilon$ . When the horizon  $T$  is unknown, algorithms employ the  Doubling Trick .
Mechanic : The algorithm divides time into doubling epochs (e.g., periods of length 1, 2, 4, 8, 16...). In each epoch, the learning rate is fixed based on that epoch's length, and weights are reset or scaled. This preserves the optimal  $O(\sqrt{T \log d})$  sublinear regret bound without requiring prior knowledge of the total runtime.
3. Online Convex Optimization: Follow the Leader & Regularization
3.1 Follow the Leader (FTL)
When the action space is continuous and decision vectors  $w$  are chosen from a convex set, a natural baseline strategy is  Follow the Leader (FTL) . In each round, FTL selects the decision vector that minimizes the cumulative loss incurred over all past rounds.
Mechanic : Pure empirical loss minimization over historical data up to round  $t-1$ .
Advantage : Exceptional performance when loss functions are strongly convex or quadratic, achieving  logarithmic regret   $O(\log T)$ .
Limitation : Unstable under linear loss functions. Small shifts in past losses can cause the selected leader to jump violently between extreme points of the decision space, leading to worst-case  linear regret   $O(T)$ .
3.2 Follow the Regularized Leader (FTRL) & Projected Online Gradient Descent
To stabilize FTL against linear or non-strongly-convex losses,  Follow the Regularized Leader (FTRL)  adds a convex regularizer  $R(w)$  to the historical loss objective. The regularizer penalizes extreme changes in decision vectors and keeps decisions close to a safe central origin.
Mechanic : Joint minimization of cumulative past losses plus a regularizing function (e.g., quadratic penalty).
Relationship to Online Gradient Descent : When using a quadratic regularizer on linear losses, FTRL is mathematically equivalent to  Online Gradient Descent (OGD) . If the decision space is constrained, projecting back onto the feasible set yields  Projected Online Gradient Descent (POGD) .
Advantage : Guarantees  sublinear regret   $O(\sqrt{T})$  across arbitrary convex and linear loss sequences under adversarial conditions.
Limitation : Performance depends on choosing an appropriate regularizer strength and learning rate; computational cost can increase if historical loss accumulation requires complex constrained optimization in each round.
The following structured comparison illustrates the evolution of decision models in full-information environments:
Model / Paradigm,Core Decision Mechanic,Primary Advantage,Major Limitation / Vulnerability,Regret Upper Bound
Deterministic Weighted Majority (WM),Hard majority vote weighted by past expert accuracy.,Simple conceptual rule and implementation.,Adversary can force repeated errors; fails to achieve sublinear regret.,Linear:  $O(T)$
Randomized Weighted Majority / Hedge,Sampling actions probabilistically from normalized exponential weights.,Prevents adversarial exploitation via randomization.,Requires full loss feedback for all actions every round.,Sublinear:  $O(\sqrt{T \log d})$
Follow the Leader (FTL),Greedily choosing the action minimizing past total loss.,Optimal for strongly convex/quadratic environments.,Extreme instability under linear losses; leads to linear regret.,Quadratic:  $O(\log T)$ Linear Loss:  $O(T)$
Follow the Regularized Leader (FTRL) / POGD,Minimizing past loss plus a convex regularizer (quadratic penalty).,Smooths decisions; guarantees sublinear regret on general convex losses.,Requires parameter tuning for regularizer strength.,Sublinear:  $O(\sqrt{T})$
4. Partial Information Setting: Adversarial Multi-Armed Bandits
In partial information settings, the decision maker only observes the outcome of the chosen action. Under adversarial bandit conditions, losses are assigned arbitrarily by an adversary without structural or distributional assumptions.
4.1 The EXP3 Algorithm (Exponential Weights for Exploration and Exploitation)
To operate under partial feedback, the  EXP3  algorithm extends the Hedge concept by constructing an  unbiased loss estimator  (often termed a "fake loss vector").
Unbiased Loss Estimation : For the arm that was actually played, its observed loss is scaled inversely by the probability  $p_t$  with which it was chosen (Importance Sampling / Inverse Propensity Scoring). For all unplayed arms, the estimated loss is set to zero.
Mechanic : Maintains weights over arms, samples an arm according to current probabilities, observes partial loss, builds the unbiased loss estimator vector, and updates weights exponentially.
Advantage : Balances exploration and exploitation in purely adversarial environments without assuming any fixed underlying probability distribution. Achieves  sublinear regret   $O(\sqrt{T d \log d})$ .
Limitation : Loss estimates have high variance due to dividing by small probabilities, requiring careful learning rate control. Learning is slower compared to full-information settings due to information loss.
4.2 EXP4: Bandits with Expert Advice
When partial feedback is paired with expert recommendations, the  EXP4  (Exponential Weights for Exploration and Exploitation with Experts) algorithm maintains weights over  $L$  experts rather than directly over  $d$  arms.
Mechanic : In each round, expert recommendations (which are probability distributions over arms) are blended into a single composite arm distribution using the current expert weights. An arm is sampled, its partial loss is observed, an unbiased loss vector across arms is constructed, and this feedback is projected back to update the credibility weights of all  $L$  experts.
Advantage : Efficiently leverages structured advice from complex expert strategies under partial feedback.
Limitation : Computational complexity scales with the number of experts  $L$ , which can be exponentially large in rich strategy spaces.
5. Stochastic Bandits & Fundamental Exploration-Exploitation Trade-offs
When the environment is stochastic, each arm  $i$  yields rewards or losses drawn independently from a fixed, unknown probability distribution with mean  $\mu_i$ . The optimal arm has mean  $\mu_$ , and any other arm has a  suboptimality gap   $\Delta_i = \mu_ - \mu_i$ .
5.1 Pitfalls of Pure Strategies
To illustrate why balanced algorithms are necessary, consider two naive extreme approaches:
Pure Exploration : Pulling arms uniformly at random in every round to collect data.
Failure : Continues pulling bad arms indefinitely, resulting in  linear regret   $O(T)$ .
Pure Exploitation (Greedy) : Pulling each arm once, then permanently committing to the arm that yielded the best initial empirical result.
Failure : Due to stochastic noise, a suboptimal arm may yield a good initial outcome while the best arm yields a bad one. The greedy strategy gets trapped in the suboptimal arm with positive probability, incurring  linear regret   $O(T)$ .
5.2 Explore-Then-Commit (ETC)
The  Explore-Then-Commit (ETC)  algorithm formalizes a distinct two-phase schedule:
Exploration Phase : Play every arm  $m$  times (total exploration  $T_0 = m \cdot d$ ).
Commitment Phase : Identify the arm with the highest empirical mean and play it exclusively for all remaining rounds up to  $T$ .
Advantage : Simple to analyze and conceptualize; completely separates data collection from decision exploitation.
Limitation : Highly sensitive to the choice of  $T_0$ . If  $T_0$  is too small, the algorithm commits to a suboptimal arm. If  $T_0$  is too large, excessive rounds are wasted on bad arms. Setting  $T_0$  optimally requires knowing the horizon  $T$  and the suboptimality gaps  $\Delta_i$  in advance.
5.3 Successive Elimination (SE)
Instead of a fixed commitment point,  Successive Elimination  operates in phases. In each phase, all remaining active arms are played equally. At the end of a phase, empirical confidence intervals are calculated around each arm's mean. Any arm whose upper confidence bound falls below the lower confidence bound of another arm is eliminated from future consideration.
Advantage : Automatically drops clearly inferior arms early without needing prior knowledge of individual suboptimality gaps.
Regret Bounds : Achieves  gap-dependent regret  scaling as  $O\left(\sum_{i: \Delta_i > 0} \frac{\log(dT)}{\Delta_i}\right)$  and  gap-independent regret  scaling as  $O(\sqrt{T d \log(dT)})$ .
6. Advanced Exploration Frameworks: Confidence Bounds, Bayesian Sampling & Contexts
6.1  $\epsilon$ -Greedy Algorithm
The  $\epsilon$ -Greedy strategy introduces controlled exploration into greedy selection. In each round, with probability  $1 - \epsilon_t$ , the algorithm plays the empirical best arm (exploitation); with probability  $\epsilon_t$ , it selects an arm uniformly at random (exploration).
Mechanic : Forced uniform exploration mixed with greedy action selection.
Advantage : Extremely simple to code and deploy.
Limitation : Uniform exploration is inefficient because it treats clearly terrible arms the same as near-optimal arms. To achieve sublinear regret,  $\epsilon_t$  must decay precisely over time (e.g.,  $\epsilon_t \propto 1/t$ ).
6.2 Upper Confidence Bound (UCB)
The  Upper Confidence Bound (UCB)  framework embodies the principle of  Optimism in the Face of Uncertainty . Rather than exploring randomly, UCB measures both the estimated performance and the statistical uncertainty of each arm.
Mechanic : For each arm, UCB calculates an index equal to its empirical mean  $\hat{\mu}_i$  plus an  uncertainty bonus   $b_i(t)$ . The uncertainty bonus shrinks as an arm is played more often and grows as other arms are played. In every round, the algorithm plays the arm with the highest UCB index.
Theoretical Basis : Built on concentration inequalities (such as Hoeffding's inequality) which guarantee that the true mean lies below the upper confidence bound with high probability.
Advantage : Directs exploration intelligently toward arms that are either empirically strong or highly uncertain. Achieves the theoretically optimal gap-dependent sublinear regret  $O\left(\sum \frac{\log T}{\Delta_i}\right)$ .
Limitation : Can be overly conservative in early rounds or in environments with complex noise structures.
6.3 Thompson Sampling (Posterior Sampling)
Thompson Sampling  approaches exploration from a Bayesian perspective. Instead of deterministic upper bounds, it maintains a probability distribution (posterior) over the expected reward of each arm.
Mechanic :
Maintain a prior/posterior distribution for each arm (e.g., Beta distributions for Bernoulli rewards).
In each round, sample a random parameter  $\theta_i$  from each arm's current posterior distribution.
Play the arm with the highest sampled value.
Update the posterior distribution of the played arm using Bayes' rule based on the observed outcome.
Advantage : Naturally balances exploration and exploitation by sampling actions according to their probability of being optimal. Demonstrates smoother, superior empirical performance compared to UCB while matching optimal theoretical regret bounds.
Limitation : Exact posterior updating can become computationally intractable for non-conjugate or highly complex probability distributions.
6.4 Linear Contextual Bandits (LinUCB)
In many real-world applications (such as news recommendation or ad targeting), actions are accompanied by side information or  context  (features describing the user, time of day, or item attributes). Standard bandit algorithms that treat each arm independently fail when the number of arms is massive or infinite.
Mechanic :  LinUCB  assumes the expected reward of an arm is a linear function of its  $d$ -dimensional feature vector  $x_t$  and an unknown parameter vector  $\theta^*$ .
Estimates  $\theta^*$  online using Ridge Regression (Regularized Least Squares).
Constructs a confidence ellipsoid around the parameter estimate using the feature covariance matrix.
Selects the action that maximizes the predicted reward plus an ellipsoid-based uncertainty bonus ( $x_t^T V_t^{-1} x_t$ ).
Advantage : Shares learning across arms by generalizing through feature representations. Regret scales with the feature dimension  $d$  as  $O(d \sqrt{T \log T})$  rather than with the total number of arms.
Limitation : Performance relies heavily on the linear reward assumption; mis-specified feature representations can degrade learning efficiency.
The matrix below contrasts the core stochastic and contextual decision algorithms:
Stochastic / Contextual Model,Exploration Principle,Primary Advantage,Major Limitation / Vulnerability,Regret Characteristic
Explore-Then-Commit (ETC),"Phase-based: Explore all arms  $m$  times, then commit.",Clean separation of exploration and exploitation.,Sensitive to  $T_0$ ; requires knowing  $T$  and gaps  $\Delta_i$  beforehand.,Suboptimal if  $T_0$  misconfigured.
Successive Elimination (SE),Phased pruning of arms whose UCBs fall below others' LCBs.,Automatically prunes bad arms without knowing gaps in advance.,Requires synchronized phase execution across arms.,Gap-Dependent:  $O\left(\sum \frac{\log T}{\Delta_i}\right)$ Gap-Independent:  $O(\sqrt{T d \log T})$
$\epsilon$  -Greedy,"Random coin flip: Explore uniformly with prob  $\epsilon_t$ , else exploit.",Exceptionally easy to implement.,Explores uniformly; wastes pulls on obviously bad arms.,Sublinear only with decaying  $\epsilon_t \propto 1/t$ .
Upper Confidence Bound (UCB),Optimism in the Face of Uncertainty (Empirical Mean + Uncertainty Bonus).,Intelligently directs exploration; achieves theoretical optimality.,Can be overly conservative under heavy-tailed noise.,Optimal Gap-Dependent:  $O\left(\sum \frac{\log T}{\Delta_i}\right)$
Thompson Sampling,Bayesian Posterior Sampling (Act according to probability of optimality).,Superior empirical performance; smooth adaptive exploration.,Posterior updates require conjugate priors or approximate sampling.,Matches optimal UCB bounds in practice.
Linear UCB (LinUCB),Feature-based confidence ellipsoids via Ridge Regression.,Generalizes across arms using context features  $x_t$ ; scales with feature dim  $d$ .,Vulnerable to non-linearities and feature mis-specification.,Scales with feature dimension:  $O(d \sqrt{T \log T})$
7. Concept Review & Self-Assessment
7.1 Short-Answer Review Questions
Why does the Deterministic Weighted Majority algorithm fail to achieve sublinear regret against an adversarial opponent?
How does the Randomized Weighted Majority (Hedge) algorithm prevent adversarial exploitation?
What is the core difference between Full-Information feedback and Partial (Bandit) feedback?
Why does Follow the Leader (FTL) perform well on strongly convex losses but fail on linear losses?
How does Follow the Regularized Leader (FTRL) resolve the instability of FTL?
What is the purpose of the "fake loss vector" (unbiased estimator) in the EXP3 algorithm?
Why do both Pure Exploration and Pure Exploitation result in linear regret in stochastic bandit environments?
What is the principle of "Optimism in the Face of Uncertainty" as implemented in UCB algorithms?
How does Thompson Sampling decide which arm to pull in a given round?
Why are Contextual Bandits (like LinUCB) necessary when dealing with large or continuous action spaces?
7.2 Answer Key & Explanations
Deterministic Weighted Majority fails because its decision rule is fully deterministic. An adversary who knows the algorithm can predict its exact choice in every round and set the true outcome to the opposite, forcing the algorithm to make a mistake in 100% of rounds, leading to linear regret  $O(T)$  .
Randomized Weighted Majority converts expert weights into a probability distribution and samples actions randomly. Randomization prevents the adversary from knowing the algorithm's exact choice beforehand, guaranteeing sublinear regret  $O(\sqrt{T \log d})$  .
Full-Information feedback reveals the losses/rewards for all possible actions in every round regardless of what was chosen. Partial (Bandit) feedback reveals the loss/reward ONLY for the specific action selected by the agent.
Strongly convex losses have a unique, stable minimum that moves smoothly as past losses accumulate. Linear losses have minima at extreme boundary points; adding a single new linear loss can cause the optimal choice to jump violently across the decision space, causing FTL to oscillate inefficiently.
FTRL adds a convex regularizer (such as a quadratic penalty) to historical losses. The regularizer penalizes large changes between consecutive decision vectors, stabilizing the algorithm and guaranteeing  $O(\sqrt{T})$  sublinear regret.
Because the agent only sees the loss of the played arm, EXP3 uses Importance Sampling (dividing the observed loss by the probability of choosing that arm) to create a vector whose mathematical expectation equals the true underlying loss vector. This allows full-information algorithms like Hedge to run on partial feedback.
Pure Exploration pulls bad arms randomly forever, wasting pulls and accumulating linear regret. Pure Exploitation pulls each arm once and commits permanently; due to random noise, a bad arm might look best initially, trapping the algorithm into playing a suboptimal arm indefinitely.
UCB calculates an upper confidence bound for each arm (Empirical Mean + Uncertainty Bonus). It acts as if an arm is as good as its highest plausible potential. This forces the algorithm to explore arms with high uncertainty while naturally exploiting arms with high empirical means.
Thompson Sampling maintains a Bayesian posterior probability distribution over each arm's expected reward. In each round, it samples a random number from each arm's posterior and plays the arm with the highest sample. Arms with higher probabilities of being optimal are sampled more frequently.
When the number of arms is huge or infinite, standard bandit algorithms cannot pull every arm to estimate its mean. Contextual bandits use feature vectors to represent arms and contexts, allowing the algorithm to generalize knowledge across similar actions using models like Ridge Regression.
8. Conceptual Discussion & Essay Questions
Synthesizing Feedback Regimes : Compare and contrast how information flows in Full Information (Hedge), Partial Information Adversarial (EXP3), and Partial Information Stochastic (UCB) settings. How does the nature of feedback directly impact the theoretical lower bounds on regret in each setting?
The Evolution of Decision Stability : Trace the conceptual progression from Follow the Leader (FTL) to Follow the Regularized Leader (FTRL) and Projected Online Gradient Descent (POGD). Why is decision stability the fundamental prerequisite for achieving sublinear regret in continuous online optimization?
Adversarial vs. Stochastic Worldviews : Contrast how the EXP3 algorithm and the UCB algorithm handle uncertainty. What assumptions does each model make about the environment, and what are the trade-offs of deploying a stochastic algorithm in an adversarial environment (or vice versa)?
Bayesian vs. Frequentist Exploration : Compare Upper Confidence Bound (UCB) and Thompson Sampling. Both achieve optimal sublinear regret, but their mechanics differ fundamentally (deterministic bounds vs. stochastic posterior sampling). What are the practical and conceptual advantages of each approach?
Scaling Decision Making via Representation : Discuss how Linear Contextual Bandits (LinUCB) bridge the gap between multi-armed bandits and supervised learning. How does feature representation allow algorithms to overcome the curse of dimensionality when action spaces grow extremely large?
9. Conceptual Glossary
Sublinear Regret : A performance threshold where cumulative regret grows slower than  $T$  (e.g.,  $O(\sqrt{T})$  or  $O(\log T)$ ), ensuring that average regret per round approaches zero as  $T \to \infty$ .
Full Information : A decision-making environment where the losses or rewards of all possible actions are revealed at the end of each round.
Partial (Bandit) Feedback : An environment where feedback is restricted solely to the loss or reward of the chosen action.
Exploration-Exploitation Trade-off : The core dilemma in partial feedback environments between testing under-explored actions to gather information (exploration) and selecting the best-known action to maximize immediate reward (exploitation).
Oblivious Adversary : An environment adversary that determines the entire sequence of losses prior to the start of the game, independent of the agent's actions.
Adaptive Adversary : An environment adversary that dynamically chooses losses in each round based on the past actions taken by the learning algorithm.
Multiplicative Weight Update : An algorithmic technique that maintains weights over choices and scales them exponentially based on observed performance penalties or rewards.
Follow the Leader (FTL) : An online decision strategy that greedily selects the action minimizing total historical loss up to the current round.
Follow the Regularized Leader (FTRL) : An online strategy that minimizes cumulative historical losses plus a convex regularizing function to ensure decision stability.
Unbiased Loss Estimator : A constructed loss vector (such as Inverse Propensity Scoring in EXP3) whose conditional expectation equals the true unobserved loss vector.
Suboptimality Gap (  $\Delta_i$  ) : In stochastic bandits, the quantitative difference between the expected reward of the optimal arm and the expected reward of arm  $i$ .
Explore-Then-Commit (ETC) : A stochastic bandit strategy that explores all arms for a fixed number of rounds before committing permanently to the empirical best arm.
Successive Elimination : An exploration strategy that progressively eliminates suboptimal arms as their confidence intervals fall below those of superior arms.
Upper Confidence Bound (UCB) : An index-based exploration method that selects actions based on optimism in the face of uncertainty (Empirical Estimate + Uncertainty Bonus).
Thompson Sampling : A Bayesian exploration method that samples actions probabilistically from their posterior distributions of being optimal.
Contextual Bandit : An extended bandit framework where decisions are guided by feature vectors (side information) associated with the environment or available actions.

