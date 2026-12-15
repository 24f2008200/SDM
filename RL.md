This statement captures one of the most fundamental differences between **Reinforcement Learning (RL) and Supervised Learning**.

The distinction may initially appear subtle, but it changes the entire way a machine learns.

Let's build the intuition through examples.

## **1. Two fundamentally different ways of teaching**

Imagine you are teaching a child to play chess.

There are two possible approaches.

**Approach A: Teach by giving correct answers (Supervised Learning)**

You show the child thousands of chess positions and tell them:

- In position 1, move the knight to C3.
- In position 2, move the bishop to B5.
- In position 3, move the pawn to E4.

The child learns by comparing their answers with the correct answers provided by the teacher.

The training information tells the learner:

*This is what you should have done.*

**Approach B: Teach by evaluating the consequences (Reinforcement Learning)**

Now imagine you don't tell the child which move to make.

Instead:

- The child makes a move.
- You tell them whether that move was good or bad.
- They make another move.
- Eventually, they either win or lose the game.

You never provide the correct move.

You only provide feedback about the quality of the decisions.

The child must discover which actions lead to better outcomes.

This is Reinforcement Learning.

[Charlotte Chess Center (CCC) | US Award Winning Chess Club](https://images.openai.com/static-rsc-4/R3i_ibFpa1sXRmYINCBEHD2OgBVSskvAl8FaN67WupIwvwVBKSaCCJMUpT9CHYeIZrikdr54jTjcJShz5wQ5DskP8J3sPI_QifCBkcbcCPXjciwAG8p6zwJS58xwY0cxPe2RfD-oU4TcrhlPNNsXTMY2GKiS6XGsWrAFYAIQTyk?purpose=inline)

**Supervised learning**

Teacher says: Make this move.

[Jeux de société qui développent l'intelligence des enfants — Guide 202](https://images.openai.com/static-rsc-4/s9uMGbhuTbpv0otCPhZYdQPaWTfbD-Tmz-HELKV6ZLcG2yFWQd0ryCtaBVoo6JeT0irC-xrT4pPOgN2oSWeApgHfwnXNOjymDXvhPCbQaKLyzFq7ZETRrcw6H1CDtXwQVVHV1FNmzJAaDUJ6JiyVhZZo4Or9PvOpOzF-TPJe_sc?purpose=inline)

**Reinforcement learning**

Teacher says: That move earned you a reward.

The key difference:

- Supervised learning provides **the correct action**.
- Reinforcement learning provides **feedback on the action taken**.

## **2. What does "evaluates rather than instructs" really mean?**

Let's examine a simple example.

Imagine a robot learning to walk.

At every moment, it has several possible actions:

- Move the left leg forward.
- Move the right leg forward.
- Shift its body weight.
- Adjust its balance.

### **Supervised learning approach**

Suppose an expert demonstrates walking and records the correct movements.

The training dataset contains:

| Robot's situation | Correct action     |
| ----------------- | ------------------ |
| Left leg forward  | Move right leg     |
| Body tilting left | Shift weight right |
| Right leg forward | Move left leg      |

The robot learns to imitate the expert.

The training data tells it what action it should take in each situation.

### **Reinforcement learning approach**

Now remove the expert's instructions.

Let the robot experiment.

- It takes a step and falls. Penalty: -10.
- It tries another movement and remains standing. Reward: +2.
- It walks three steps. Reward: +5.
- It walks ten steps without falling. Reward: +20.

Notice something important.

Nobody told the robot:

*"When your left leg is forward, move your right leg."*

It discovers a useful sequence of actions through experimentation.

The reward evaluates the outcome, not the correctness of an individual action.

This is the essence of reinforcement learning.

## **3. A more interesting example: Learning to navigate a maze**

[Labirent Oyunu Yapımı ve Gerekecek Arkaplan Görseli - Atatürk Ortaokulu](https://images.openai.com/static-rsc-4/luHbswiXI2ZQOMttFxeIDe4HT2Vsp0WRBpwcBbgqLGVeSQo_nKSVd4uro5_CVvZCCpknI0iSYawEC26I6Bpq5R-NyHKVu1Tng9ytPeyLg0IN8O4gHTHvcjG_hpwp2lNVD5A5aIe9M2yI0Mj7FgXu5jQc3auB-uGaYWmqV02JvQ0?purpose=inline)

[sisliataturk.meb.k12.tr](https://sisliataturk.meb.k12.tr/icerikler/labirentoyunuyapimivegerekecekarkaplangorseli_3261865.html?utm_source=chatgpt.com)

Imagine an agent placed inside a maze.

It can move:

- Up
- Down
- Left
- Right

Its objective is to reach the destination.

Suppose the maze has no pre-recorded correct paths.

The agent explores.

| Action            | Result                      | Reward |
| ----------------- | --------------------------- | ------ |
| Move right        | Hits a wall                 | -5     |
| Move up           | Moves closer to destination | -1     |
| Move left         | Moves away                  | -1     |
| Reach destination | Successfully completes maze | +100   |

Here is the interesting part.

The agent is not necessarily told whether moving up, down, left or right is the correct action.

It receives feedback based on what happens.

Over repeated attempts, it learns which decisions are likely to lead to the destination.

One subtlety: the -1 reward for each step encourages it to find a shorter route. The agent is therefore learning not merely to reach the destination, but to reach it efficiently.

## **4. Why is this different from ordinary supervised learning?**

Let's compare the nature of the training information.

| Feature              | Supervised Learning       | Reinforcement Learning      |
| -------------------- | ------------------------- | --------------------------- |
| Training information | Correct answer            | Reward or penalty           |
| Feedback             | What should be predicted  | How good the action was     |
| Learner's task       | Minimize prediction error | Maximize cumulative reward  |
| Feedback timing      | Usually immediate         | Can be delayed              |
| Exploration          | Not inherently required   | Often essential             |
| Typical application  | Image classification      | Robotics, games, navigation |

There is another important distinction.

In supervised learning, the teacher generally knows the correct answer for every training example.

In reinforcement learning, the teacher may not know the best action at all!

The learner has to discover it.

That is a much harder problem.

## **5. The mathematical formulation**

Now let's connect this intuition to the mathematics.

An RL problem is commonly represented using a Markov Decision Process (MDP).

At each time step \\(t\\):

1. The agent observes the current state \\(S_t\\).
2. It chooses an action \\(A_t\\).
3. The environment moves to a new state \\(S\_{t+1}\\).
4. The agent receives a reward \\(R\_{t+1}\\).

## **The reinforcement learning loop**

**Agent**

Chooses action \\(A_t\\)

Action

**Environment**

Changes state to \\(S\_{t+1}\\)

New state and reward

**Agent**

Evaluates the outcome and improves its policy

The cycle repeats.

The objective is to maximize the expected cumulative discounted reward:

\\[ G_t=R\_{t+1}+\gamma R\_{t+2} +\gamma^2R\_{t+3}+\cdots \\]

Here:

- \\(R\\) = reward received.
- \\(\gamma\\) = discount factor, between 0 and 1.
- \\(G_t\\) = total future reward, discounted by how far into the future it occurs.

Why do we need this?

Because an action that gives an immediate reward may lead to a bad outcome later.

For example, in chess, capturing an opponent's pawn might be immediately beneficial, but it could expose your king and eventually cause you to lose.

RL must learn to evaluate actions in terms of their longer-term consequences.

This is a major difference from simply rewarding every individually good-looking action.

## **6. The really interesting distinction: Reward is not the same as instruction**

Consider a self-driving car learning to drive.

Suppose we reward it for:

- Staying within the lane.
- Avoiding collisions.
- Reaching its destination.
- Minimizing unnecessary braking.

But we never tell it exactly how much to turn the steering wheel at every instant.

The car must learn an appropriate driving policy.

However, there is a catch.

A poorly designed reward system can produce undesirable behaviour.

For example, if we reward only reaching the destination quickly, the car might learn to drive dangerously.

This illustrates an important RL principle:

**The agent optimizes the reward it is given, not necessarily the objective we intended.**

Designing the reward function is therefore a very important part of reinforcement learning.

## **7. Test your understanding**

Let's try three questions. These are useful because they expose the subtle distinction between instructions and evaluations.

**Check your understanding**

0/3 answered

**1. A model is shown 10,000 photographs. Each photograph is labelled 'cat' or 'dog'. Which learning approach is this?**

Supervised learning

Reinforcement learning

Unsupervised learning

**2. A robot tries different ways of picking up a glass. It receives a reward when the glass is lifted successfully, but is never shown the correct grip. Which approach is this?**

Supervised learning

Reinforcement learning

Unsupervised learning

**3. A chess program receives +1 for a win and -1 for a loss. It receives no feedback about individual moves. What makes this particularly challenging?**

It has no possible actions

It must learn which earlier actions contributed to the eventual outcome

It is given too many correct answers

Check answers

## **8. One final insight worth remembering**

There is a deeper philosophical difference between these two learning approaches.

In supervised learning, we learn from somebody else's knowledge.

In reinforcement learning, we learn from the consequences of our own decisions.

The first is learning through examples.

The second is learning through experience.

And this brings us to a particularly important concept in RL:

**Exploration versus exploitation.**

- Exploration: Try something new to discover whether it works better.
- Exploitation: Use what you have already learned because you believe it works.

An RL agent must balance these two.

If it only exploits, it may never discover a better strategy. If it only explores, it may never make good use of what it has learned.

That tension is what makes reinforcement learning such a fascinating field.

*Perhaps the simplest way to remember the original statement is:*

> Supervised learning says, "This is the right answer."
>
> Reinforcement learning says, "You made this decision. Now observe what happened, learn from it, and decide better next time."
