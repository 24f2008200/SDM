# IITM Course: Combined Revision Notes

> Converted from the downloaded course assessment JSON files. Mathematical expressions are retained as LaTeX. GitHub supports inline math with `$...$` or `\(...\)` and display math with `$$...$$` or `\[...\]`.

## Contents

1. [Week-1 | Graded Assignment-1](#week-1--graded-assignment-1) (28 questions)
2. [Week-2 | Graded Assignment-2](#week-2--graded-assignment-2) (22 questions)
3. [Week-3 | Graded Assignment-3](#week-3--graded-assignment-3) (18 questions)
4. [Week-4 | Graded Assignment-4](#week-4--graded-assignment-4) (23 questions)
5. [Week-5 | Graded Assignment-5](#week-5--graded-assignment-5) (23 questions)
6. [Week-6 | Graded Assignment-6](#week-6--graded-assignment-6) (20 questions)
7. [Week-7 | Graded Assignment-7](#week-7--graded-assignment-7) (24 questions)
8. [Week-8 | Graded Assignment-8](#week-8--graded-assignment-8) (24 questions)
9. [Week-9 | Graded Assignment-9](#week-9--graded-assignment-9) (21 questions)
10. [Week-10 | Graded Assignment-10](#week-10--graded-assignment-10) (13 questions)
11. [Week-11 | Practice Assignment](#week-11--practice-assignment) (15 questions)
12. [Week-12 | Practice Assignment](#week-12--practice-assignment) (24 questions)

---

# Week-1 | Graded Assignment-1

Recorded score: **93** | Submitted: **Yes**

## Question 1 (mcq)

A cloud routing system chooses one network path out of \(n\) available routes to send a data packet. At the end of the transmission cycle, the infrastructure reports the precise latency and congestion metrics for all \(n\) available paths simultaneously. This scenario belongs to which paradigm?

- **0.** Full information  (**CORRECT**; **YOUR SELECTION**)
- **1.** Partial information
- **2.** Partial information with state change

## Question 2 (mcq)

Consider an online learning setup with \(d = 32\) financial experts, where at least one expert is a perfect stock-market guru who makes zero mistakes. Using the Majority algorithm, what is the maximum number of mistakes the algorithm can make over any time horizon \(T\)? Assume that ties are broken arbitrarily.

- **0.** 31
- **1.** 16
- **2.** 5  (**CORRECT**; **YOUR SELECTION**)
- **3.** 4

## Question 3 (mcq)

Consider the Majority algorithm running on a set of \(d = 200\) experts containing at least one perfect guru. In a specific execution over \(T\) rounds, the algorithm accumulates a total of \(k\) mistakes. Let \(|C^{t+1}|\) denote the size of the active expert pool immediately following the \(t\)-th round. Which of the following conditions must hold regarding the final candidate pool size \(|C^{T+1}|\)?

- **0.** \(|C^{T+1}| = \lfloor 200 / 2^k \rfloor\)
- **1.** \(|C^{T+1}| \geqslant 100 - k\)
- **2.** \(1 \leqslant |C^{T+1}| \leqslant \lfloor 200 / 2^k \rfloor\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(|C^{T+1}| = \lceil 200 / 2^k \rceil\)

## Question 4 (mcq)

Is the following statement true or false?

For a set of \(d\) experts containing at least one perfect guru, the Majority algorithm is guaranteed to make at most \(\lfloor \log_2 d \rfloor\) mistakes.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 5 (short_answer)

Consider the Majority algorithm running on a set of \(d = 250\) experts containing exactly two perfect gurus. Suppose that in every round that has at least three experts, exactly one expert disagrees with the gurus while all other experts agree. What is the exact number of rounds required to eliminate all non-guru experts, leaving only the two gurus in the candidate pool?

**Expected answer / accepted response:** 248

**Your selected option IDs:** 0

## Question 6 (mcq)

**Shared question context**

Consider an online learning setup with three experts. The advice of the three experts, \(e_k\), the decision made by the algorithm, \(\hat{y}\), and the true label, \(y\), returned by the environment are provided for five time steps in the table given below.

\[
\begin{array}{|c|c|c|c|c|c|}
\hline
t & e_{1} & e_{2} & e_{3} & \hat{y} & y\\
\hline
1 & 1 & 0 & 1 & 1 & 0\\
\hline
2 & 0 & 0 & 1 & 0 & 1\\
\hline
3 & 1 & 1 & 0 & 0 & 0\\
\hline
4 & 0 & 1 & 0 & 1 & 1\\
\hline
5 & 1 & 1 & 0 & 0 & 1\\
\hline
\end{array}
\]

At the end of round 3, which expert has made the least number of mistakes?

- **0.** Expert-1
- **1.** Expert-2
- **2.** Expert-3  (**CORRECT**; **YOUR SELECTION**)

## Question 7 (short_answer)

Find the regret of the algorithm at the end of round 3.

**Expected answer / accepted response:** 1

**Your selected option IDs:** 2

## Question 8 (mcq)

At the end of round 5, which expert has made the least number of mistakes?

- **0.** Expert-1
- **1.** Expert-2  (**CORRECT**; **YOUR SELECTION**)
- **2.** Expert-3

## Question 9 (short_answer)

Find the per-round regret after five rounds. Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.19,0.21

**Your selected option IDs:** 1

## Question 10 (mcq)

Does this expert panel have a perfect expert?

- **0.** One of these experts might be infallible.
- **1.** No, none of these experts are infallible.  (**CORRECT**; **YOUR SELECTION**)
- **2.** Insufficient information to answer this question.

## Question 11 (mcq)

In the Weighted Majority algorithm, the weight of an expert who makes a mistake is scaled by a factor of \(1 - \epsilon\) whenever the algorithm also makes a mistake. For what value of \(\epsilon\) does the algorithm reduce to the Majority algorithm?

- **0.** \(\epsilon = 0\)
- **1.** \(\epsilon = 0.5\)
- **2.** \(\epsilon = 1\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\epsilon \in (0, 1)\)

## Question 12 (short_answer)

**Shared question context**

Consider an online learning problem with three experts. The advice of the three experts and the true label returned by the environment are provided for five time steps in the table given below.

\[
\begin{array}{|c|c|c|c|c|}
\hline
t & e_{1} & e_{2} & e_{3} & y\\
\hline
1 & 1 & 0 & 1 & 0\\
\hline
2 & 0 & 0 & 1 & 1\\
\hline
3 & 1 & 1 & 0 & 1\\
\hline
4 & 0 & 1 & 0 & 1\\
\hline
5 & 1 & 1 & 0 & 1\\
\hline
\end{array}
\]

\(w_{k}^{t}\) represents the weight assigned to expert-\(k\) at the beginning of round-\(t\). \(\phi ^{t}\) is the sum of the weights of all experts at the beginning of round-\(t\). Assume that \(w^{1} = (1, 1, 1)\). In the case of a tie in scores, predict class \(1\). Run the Weighted Majority algorithm with \(\epsilon =0.2\).

What is the prediction of the algorithm in round-1? That is, find \(\hat{y}^{1}\).

**Expected answer / accepted response:** 1

**Your selected option IDs:** 2

## Question 13 (short_answer)

What is \(\phi ^{2}\)? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 2.59,2.61

**Your selected option IDs:** 2

## Question 14 (short_answer)

What is \(w_{2}^{3}\)? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.79,0.81

**Your selected option IDs:** 2

## Question 15 (short_answer)

What is \(\phi ^{5}\)? Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 1.94,1.96

**Your selected option IDs:** 2

## Question 16 (short_answer)

What is the prediction of the algorithm in round-5? That is, find \(\hat{y}^{5}\).

**Expected answer / accepted response:** 1

**Your selected option IDs:** 2

## Question 17 (short_answer)

How many mistakes does the algorithm make?

**Expected answer / accepted response:** 3

**Your selected option IDs:** 2

## Question 18 (short_answer)

What is the regret of the algorithm at the end of round-\(5\)?

**Expected answer / accepted response:** 2

**Your selected option IDs:** 2

## Question 19 (mcq)

Consider the Weighted Majority algorithm with \(d\) experts and parameter \(\epsilon\). If \(M\) is the number of mistakes made by the algorithm at the end of the first \(T\) rounds, and \(\phi^{T+1}\) denotes the sum of the weights of all experts at the beginning of round \(T+1\) (after round \(T\) updates), which of the following is true?

- **0.** \(\phi^{T+1} = d\left(1 - \cfrac{\epsilon}{2}\right)^{M}\)
- **1.** \(\phi^{T+1} \geqslant d\left(1 - \cfrac{\epsilon}{2}\right)^{M}\)
- **2.** \(\phi^{T+1} \leqslant d\left(1 - \cfrac{\epsilon}{2}\right)^{M}\)  (**CORRECT**; **YOUR SELECTION**)

## Question 20 (short_answer)

**Shared question context**

Consider the Weighted Majority algorithm with \(15\) experts and parameter \(\epsilon =0.1\). The first expert has made five mistakes over ten rounds. Also, the algorithm's prediction matches the first expert's advice in each of the ten rounds.

What is the weight of the first expert at the beginning of the eleventh round? Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 0.58,0.60

**Your selected option IDs:** 2

## Question 21 (mcq)

How many mistakes has the algorithm made over these ten rounds? Choose the most appropriate answer.

- **0.** At least five.
- **1.** Exactly five.  (**CORRECT**; **YOUR SELECTION**)
- **2.** At most five.
- **3.** Insufficient information.

## Question 22 (mcq)

Which of the following is/are true about the regret of the algorithm at the end of 10 rounds?

- **0.** The regret is at most five.  (**CORRECT**; **YOUR SELECTION**)
- **1.** The regret is at least five.
- **2.** The regret is non-negative.  (**CORRECT**; **YOUR SELECTION**)
- **3.** The regret is non-positive.
- **4.** The regret is zero.

## Question 23 (mcq)

In the Weighted Majority algorithm with \(0 < \epsilon < 1\), let \(i^{*}\) be the best expert at the end of \(T\) rounds and let \(M_{i^*}\) be the number of mistakes made by the best expert at the end of \(T\) rounds. If \(w_{i^*}^{T+1}\) is the weight of this expert at the end of \(T\) rounds, which of the following is true? Note that \(w_k^{t}\) is defined as the weight of expert-\(k\) at the beginning of round-\(t\). So the weight at the end of round-\(t\) is the same as the weight at the beginning of round-\(t+1\), each of which is equal to \(w_k^{t+1}\). As usual, assume \(w_k^{1} = 1\).

- **0.** \(w_{i^{*}}^{T+1} = (1 - \epsilon)^{M_{i^{*}}}\)  (**YOUR SELECTION**)
- **1.** \(w_{i^{*}}^{T+1} \leqslant (1 - \epsilon)^{M_{i^{*}}}\)
- **2.** \(w_{i^{*}}^{T+1} \geqslant (1 - \epsilon)^{M_{i^{*}}}\)  (**CORRECT**)
- **3.** Insufficient information

## Question 24 (mcq)

Which of the following is/are true about the Weighted Majority algorithm with parameter \(\epsilon\)?

- **0.** If an expert makes a mistake then his weight is reduced by a factor of \(1 - \epsilon\), irrespective of the algorithm's prediction.  (**YOUR SELECTION**)
- **1.** If the algorithm makes a mistake, then the weight of each expert who gave the same prediction as the algorithm is reduced by a factor of \(1 - \epsilon\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** If the algorithm makes a mistake, then the weights of all experts are reduced by a factor of \(1 - \epsilon\)
- **3.** It is possible for the weights of all the experts to remain unchanged in two consecutive rounds  (**CORRECT**; **YOUR SELECTION**)

## Question 25 (mcq)

**Shared question context**

Consider an online learning problem with two experts. The first expert always outputs \(1\) while the second always outputs \(0\). Now, consider some algorithm \(\mathcal{A}\) and a merciless adversary who negates the decision made by the algorithm in every round. \(T\) rounds are played and \(N\) is the number of times the algorithm outputs \(1\).

How many mistakes does the algorithm make?

- **0.** \(N\)
- **1.** \(T\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(N+T\)
- **3.** \(T-N\)

## Question 26 (mcq)

How many mistakes does the first expert make?

- **0.** \(N\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(T\)
- **2.** \(N+T\)
- **3.** \(T-N\)

## Question 27 (mcq)

How many mistakes does the second expert make?

- **0.** \(N\)
- **1.** \(T\)
- **2.** \(N+T\)
- **3.** \(T-N\)  (**CORRECT**; **YOUR SELECTION**)

## Question 28 (mcq)

Find the regret of the algorithm after \(T\) rounds.

- **0.** \(R_T(\mathcal{A}) = T\)
- **1.** \(R_T(\mathcal{A}) = N\)
- **2.** \(R_T(\mathcal{A}) = T - N\)
- **3.** \(R_T(\mathcal{A}) = \max(N, T - N)\)  (**CORRECT**; **YOUR SELECTION**)
- **4.** \(R_T(\mathcal{A}) = \min(N, T - N)\)

---

# Week-2 | Graded Assignment-2

Recorded score: **98** | Submitted: **Yes**

## Question 1 (mcq)

For all questions that involve multiple coin tosses, assume that the tosses are independent of each other.

- **0.** Okay.  (**CORRECT**; **YOUR SELECTION**)
- **1.** Not okay.

## Question 2 (short_answer)

Consider an online learning problem with three experts in which a randomized algorithm \(\mathcal{A}\) makes decisions by flipping a fair coin; if the coin lands heads, it outputs \(1\) and \(0\) if it lands tails. Five rounds of this algorithm are tabulated below:    \[
\begin{array}{|c|c|c|c|c|}
\hline
t & y^{t} & x_{1}^{t} & x_{2}^{t} & x_{3}^{t}\\
\hline
1 & 1 & 1 & 1 & 0\\
\hline
2 & 0 & 0 & 0 & 1\\
\hline
3 & 0 & 1 & 0 & 1\\
\hline
4 & 1 & 0 & 1 & 0\\
\hline
5 & 1 & 0 & 0 & 1\\
\hline
\end{array}
\]The true label at time \(t\) is given by \(y^{t}\). The prediction by the experts at time \(t\) is denoted by \(x_k^{t}\). Find the expected regret after \(5\) rounds, i.e, compute \(R_{5}(\mathcal{A})\). Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 1.49,1.51

**Your selected option IDs:** 0

## Question 3 (short_answer)

In an online learning problem with three experts, the Randomized Weighted Majority algorithm is run for a certain number of rounds. At the beginning of some round, the weights of the three experts are \((0.2, 0.3, 0.25)\). The predictions of the experts for this round are encoded in the vector \((1, 0, 1)\). What is the probability with which the algorithm predicts \(1\) in this round? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.59,0.61

**Your selected option IDs:** 0

## Question 4 (mcq)

**Shared question context**

Consider an online learning problem with \(d\) experts. The Randomized Weighted Majority algorithm is run for a finite horizon of \(T\) rounds with \(d\) experts and penalty parameter \(\epsilon \).

Which of the following expressions, expressed as a function of \(\epsilon\), upper bounds the expected regret over a finite horizon of \(T\) rounds?

- **0.** \(f(\epsilon)=\cfrac{\ln d}{\epsilon } -\epsilon T\)
- **1.** \(f(\epsilon)=\cfrac{\ln d}{\epsilon }\)
- **2.** \(f(\epsilon)=\cfrac{\ln d}{\epsilon } -\epsilon \sqrt{T}\)
- **3.** \(f(\epsilon)=\cfrac{\ln d}{\epsilon } +\epsilon T\)  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (short_answer)

For \(T=100\) and \(d=20\), find the value of \(\epsilon ^{*}\) that will minimize this upper bound. Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.168,0.178

**Your selected option IDs:** 3

## Question 6 (mcq)

How can you be sure that this value minimizes \(f(\epsilon)\)? Compute \(f^{\prime \prime}(\epsilon^{*})\). What is the sign of this quantity?

- **0.** Positive  (**CORRECT**; **YOUR SELECTION**)
- **1.** Negative
- **2.** The quantity is equal to zero and hence is neither positive nor negative.

## Question 7 (short_answer)

With the \(\epsilon ^{*}\) computed above find an upper bound on the expected regret at the end of \(T=100\) rounds. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 34.57,34.67

**Your selected option IDs:** 0

## Question 8 (mcq)

Consider an online learning problem with an oblivious adversary who tosses a fair coin and outputs \(1\) if it lands heads and \(0\) otherwise. A randomized algorithm outputs \(1\) in round-\(t\) with probability \(p_t\) and \(0\) with probability \(1 - p_t\). Find the expected number of mistakes made by this algorithm at the end of \(100\) rounds. Note the following:

The expectation is over the randomness in both the algorithm and the adversary's choices.

The adversary being oblivious, generates a sample of 100 bits before the game begins.

In any given round, the algorithm is shown the adversary's response only after it generates its prediction for that round.

- **0.** \(\sum \limits_{t = 1}^{100} p_{t}\)
- **1.** \(100\)
- **2.** \(100 \sum \limits_{t = 1}^{100} p_{t}\)
- **3.** \(50\)  (**CORRECT**; **YOUR SELECTION**)

## Question 9 (short_answer)

Consider an online learning problem in which a deterministic environment outputs the values \(1, 0, 0, 1, 0, 1, 1\) over seven rounds. There is a randomized algorithm that makes decisions as follows: toss a biased coin with \(P(H)=0.25\); if the coin lands heads, predict \(1\) and \(0\) otherwise. Find the expected number of mistakes made by this algorithm at the end of seven rounds. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 3.74,3.76

**Your selected option IDs:** 3

## Question 10 (mcq)

Which of the following is/are true for an online learning problem with expert advice in the presence of an oblivious adversary?

- **0.** Weighted Majority is a sub-linear regret algorithm.
- **1.** Randomized Weighted Majority is a sub-linear regret algorithm in both finite and infinite time horizon.  (**CORRECT**)
- **2.** There is no deterministic sub-linear regret algorithm for this problem.  (**CORRECT**; **YOUR SELECTION**)
- **3.** Randomized Weighted Majority is optimal for this problem.  (**CORRECT**; **YOUR SELECTION**)

## Question 11 (short_answer)

**Shared question context**

In an online learning problem with \(d\) experts, the adversary generates true labels by tossing a fair coin; the output is \(1\) if the coin lands heads and \(0\) otherwise. Among the experts, there is an incurable optimist who always predicts \(1\).

Find the expected number of mistakes made by this expert over \(10\) rounds.

**Expected answer / accepted response:** 5

**Your selected option IDs:** 2, 3

## Question 12 (short_answer)

Find the probability that this expert makes exactly \(4\) mistakes over \(10\) rounds. Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.20,0.21

**Your selected option IDs:** 2, 3

## Question 13 (short_answer)

Find the probability that this expert makes at least \(4\) mistakes over \(10\) rounds. Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.823,0.833

**Your selected option IDs:** 2, 3

## Question 14 (mcq)

Which of the following points belong to the simplex \(\Delta_4\)?

- **0.** \((1, 0, 0, 0)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \((0.1, 0.3, 0.4, 0.2)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0, 2, -1, 0)\)
- **3.** \((0.1, 0.1, 0.1, 0.1)\)

## Question 15 (mcq)

Think about the linear game on a simplex as an alternative paradigm for learning with expert advice. Now consider a problem with \(5\) experts. In some round \(t\), the predictions of the experts are encoded in the vector \((1, 0, 1, 1, 0)\). If the true label at this time step is \(1\), find the loss vector corresponding to this round under the new interpretation.

- **0.** \((1, 1, 1, 1, 1)\)
- **1.** \((0, 0, 0, 0, 0\)
- **2.** \((0, 1, 0, 0, 1)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \((1, 0, 1, 1, 0)\)

## Question 16 (short_answer)

**Shared question context**

Consider a linear game on the simplex \(\Delta _{4}\). The loss vectors over five rounds of the game and the point played from the simplex in each round are given in the table below:

\[
\begin{array}{|c|l|c|}
\hline
t & p^{t} & l^{t}\\
\hline
1 & ( 0.1,0.3,0.4,0.2) & ( 1,0,1,1)\\
\hline
2 & ( 0.25,0.25,0.25,0.25) & ( 0,0,0,1)\\
\hline
3 & ( 0,0,0.5,0.5) & ( 1,0,1,0)\\
\hline
4 & ( 0.1,0.4,0.5,0) & ( 0,0,1,1)\\
\hline
5 & ( 0.3,0.4,0.1,0.2) & ( 0,1,0,1)\\
\hline
\end{array}
\]

Find the expected loss in round \(4\) suffered by the player. Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.49,0.51

**Your selected option IDs:** 2

## Question 17 (short_answer)

Find the total expected loss of the player at the end of five rounds. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 2.5,2.6

**Your selected option IDs:** 2

## Question 18 (mcq)

Which of the following points in the simplex when played consistently over all five rounds will guarantee the least cumulative expected loss?

- **0.** \((1, 0, 0, 0)\)
- **1.** \((0, 1, 0, 0)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0, 0, 1, 0)\)
- **3.** \((0, 0, 0, 1)\)

## Question 19 (short_answer)

Find the expected regret at the end of five rounds. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 1.5,1.6

**Your selected option IDs:** 1

## Question 20 (mcq)

**Shared question context**

Assume that the loss vector in the linear game on a simplex \(\Delta _{d}\) is in \(\{0,1\}^{d}\). In the Hedge algorithm with parameter \(\eta \), the weight of expert \(k\) is scaled by a factor \(\alpha \) in round-\(t\) if the loss is non-zero.

Now, connect this with the problem of learning with expert advice with \(d\) experts. In the Randomized Weighted Majority algorithm with parameter \(\epsilon \), assume that the algorithm has made a mistake in round-\(t\). If expert-\(k\) has also made a mistake in this round, then its weight is scaled by \(\beta \).

What is \(\alpha \)?

- **0.** \(e^{\eta }\)
- **1.** \(e^{-\eta }\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\eta \)
- **3.** \(\cfrac{1}{\eta }\)

## Question 21 (mcq)

What is \(\beta \)?

- **0.** \(\epsilon \)
- **1.** \(\cfrac{1}{\epsilon }\)
- **2.** \(1+\epsilon \)
- **3.** \(1-\epsilon \)  (**CORRECT**; **YOUR SELECTION**)

## Question 22 (mcq)

If \(\alpha =\beta \), then express \(\eta \) as a function of \(\epsilon \).

- **0.** \(\eta =\ln\left(\cfrac{1}{1-\epsilon }\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\eta =e^{1-\epsilon }\)
- **2.** \(\eta =\cfrac{1}{1-\epsilon }\)
- **3.** \(\eta =\ln( 1+\epsilon )\)

---

# Week-3 | Graded Assignment-3

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

**Shared question context**

Let \[\Delta_4=\Big\{x\in\mathbb{R}^4:\ \sum_{i=1}^{4}x_i=1,\ 0\le x_i\le 1\Big\}.\]

denote the probability simplex.

In each round \(t\), a player chooses a point \(p^t\in\Delta_4\). The adversary then reveals a loss vector \(l^t\in\mathbb{R}^4\), and the player suffers the linear loss \(\langle p^t,l^t\rangle\). The play \(p^t\) and the loss vectors \(l^t\) over \(T=5\) rounds are given below.

\[
\begin{array}{|c|c|c|}
\hline
t & p^{t} & l^{t}\\
\hline
1 & (0.1,\ 0.3,\ 0.4,\ 0.2) & (1,\ 0,\ 1,\ 1)\\
\hline
2 & (0.25,\ 0.25,\ 0.25,\ 0.25) & (0,\ 0,\ 0,\ 1)\\
\hline
3 & (0,\ 0,\ 0.5,\ 0.5) & (1,\ 0,\ 1,\ 0)\\
\hline
4 & (0.1,\ 0.4,\ 0.5,\ 0) & (0,\ 0,\ 1,\ 1)\\
\hline
5 & (0.3,\ 0.4,\ 0.1,\ 0.2) & (0,\ 1,\ 0,\ 1)\\
\hline
\end{array}
\]

Compute the total loss of the player, i.e., \(\sum_{t=1}^{5}\langle p^t,l^t\rangle\). Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 2.54,2.56

**Your selected option IDs:** 0

## Question 2 (short_answer)

What is the total loss suffered over the five rounds by a player who always plays  \((1, 0, 0, 0)\) from the simplex?

**Expected answer / accepted response:** 2

**Your selected option IDs:** 0

## Question 3 (mcq)

Which point \(p\in\Delta_4\) minimizes \(\sum_{t=1}^{5}\langle p,l^t\rangle\)?

- **0.** \((1,0,0,0)\)
- **1.** \((0,1,0,0)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0.25,0.25,0.25,0.25)\)
- **3.** \((0.5,0.5,0,0)\)

## Question 4 (short_answer)

Compute the regret of the player after \(T=5\) rounds. Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 1.54,1.56

**Your selected option IDs:** 1

## Question 5 (mcq)

Consider the Hedge algorithm for an online learning problem with \(d\) experts.  The initial weights are \(w^1=(1,1,\dots,1)\in\mathbb{R}^d\). In each round \(t=1,2,\dots,T\), the algorithm plays

\[
p^t=\frac{w^t}{\Phi^t},\qquad \Phi^t=\sum_{i=1}^{d}w_i^t,
\]

and receives a loss vector \(l^t\in\mathbb{R}^d_+\). The weights are updated as

\[
w_i^{t+1}=w_i^t\,e^{-\eta\,l_i^t},\qquad 1\leq i\leq d,
\]

where \(\eta>0\) is the  learning rate. Which of the following statements are correct when \(\eta = 0\)?

- **0.** \(p^t\sim\) Uniform\(\{1, 2, \ldots, d\}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** All the weights go to \(0\).
- **2.** The total loss of the algorithm approaches \(0\).
- **3.** The regret of the algorithm becomes \(0\).

## Question 6 (short_answer)

An investor splits money across four mutual funds using the hedge algorithm. \(p^t = (p^t_1, p^t_2, p^t_3, p^t_4)\in \Delta_4\) is the allocation of money across the four funds at time \(t\). Each month, market reveals a loss vector \(l^t = (l^t_1, l^t_2, l^t_3, l^t_4)\), where \(l_i^t\) is the loss of fund \(i\) in month \(t\).  Suppose after \(T\) months the cumulative loss vector is given by \(L^T=[L^T_1, L^T_2, L^T_3, L^T_4]^T = [12.4,\ 9.8,\ 10.5,\ 15.1]^T\), where \(L^T_i\) denotes the cumulative loss of fund \(i\). If the investor's  realized cumulative loss is \(\sum\limits_{t=1}^T\langle p^t, l^t \rangle=14.6\), what will be the regret at time \(T\)? Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 4.79,4.81

**Your selected option IDs:** 0

## Question 7 (short_answer)

Consider the hedge algorithm with \(d\) experts, run for \(T=1000\) rounds, where loss \(0\leq l_i^t \leq B\) with \(B=1\). What is the largest number of experts \(d\) for which the regret bound of the hedge algorithm is at most \(100\)?

**Expected answer / accepted response:** 148

**Your selected option IDs:** 0

## Question 8 (mcq)

**Shared question context**

A player plays Rock-Paper-Scissors (Rock beats Scissors, Scissors beats Paper, Paper beats Rock) using the Hedge algorithm over \(d=3\) experts: Suppose

Expert 1 always plays Rock

Expert 2 always plays Scissors

Expert 3 always plays Paper

The adversary plays Rock in rounds 1-10,  Scissors in rounds 11-20, and Paper in rounds 21-30. In each round, the loss of the player is 0 if he wins, 1 if he ties, and 2 if he loses the game.

Which of the following is the loss vector \(l^t=(l^t_1,\ l^t_2,\ l^t_3)\) in every round of the third phase, i.e., from rounds 21-30?

- **0.** \((1,\ 2,\ 0)\)
- **1.** \((0,\ 1,\ 2)\)
- **2.** \((2,\ 0,\ 1)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \((0,\ 2,\ 1)\)

## Question 9 (short_answer)

Compute \(\min_{i\in[3]}L_i^{20}\), the cumulative loss of the best expert in hindsight at time step \(T = 20\).

**Expected answer / accepted response:** 10

**Your selected option IDs:** 2

## Question 10 (short_answer)

Similarly, compute \(\min_{i\in[3]}L_i^{30}\).

**Expected answer / accepted response:** 30

**Your selected option IDs:** 2

## Question 11 (short_answer)

Compute the regret bound  that hedge guarantees at time \(T = 30\). Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 16.23,16.25

**Your selected option IDs:** 2

## Question 12 (mcq)

Consider the assignment problem with \(n\) vehicles and \(n\) routes. Suppose we represent each action using an \(n\times n\) permutation matrix, and hedge maintains a probability vector \(p^t\) over the actions for round \(t = 1, 2, \ldots, T\). Select the correct options from the following.

- **0.** The number of actions is \(n^2\).
- **1.** The number of actions is \(n!\).  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(p^t\in\mathbb{R}^{n!}\).  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(p^t \in \mathbb{R}^{n^2}\)

## Question 13 (short_answer)

**Shared question context**

Consider the assignment problem where we can think of the assignments  as corner points of a six-dimensional simplex. For time step \(t = 1, 2, \dots, T\), you play the actions from the actions set \(\mathcal{A} = \{a_1, a_2, a_3, a_4, a_5, a_6\}\), where

\[a_1=(1,2,3),\quad a_2=(1,3,2),\quad a_3=(2,1,3),\\a_4=(2,3,1),\quad a_5=(3,1,2),\quad a_6=(3,2,1).\]

Note that \(a_5=(3,1,2)\) means  \(V_1\rightarrow R_3\), \(V_2\rightarrow R_1\), \(V_3\rightarrow R_2\). At time step \(t\), Hedge outputs a probability vector \(p^t\), where \(p^t_i\) denotes the probability of playing action \(a_i\) at time step \(t.\) Suppose

\[
p^t=(0.25,\ 0.10,\ 0.15,\ 0.20,\ 0.20,\ 0.10).
\]

At the end of time step \(t\), nature responds with the following matrix of travel times (in hours), whose \((i,j)\) entry is the time taken by \(V_i\) on \(R_j\):

\[
\begin{array}{c|ccc}
& R_1 & R_2 & R_3\\ \hline
V_1 & 7 & 12 & 5\\
V_2 & 10 & 6 & 9\\
V_3 & 4 & 8 & 11
\end{array}
\]

The loss of an action is the total travel time of the three vehicles on their assigned routes.

What is the probability that vehicle \(V_1\) is assigned to route \(R_3\) at time step \(t\)?

**Expected answer / accepted response:** 0.29,0.31

**Your selected option IDs:** 1, 2

## Question 14 (mcq)

Which action has the smallest loss at time step \(t\)?

- **0.** \(a_1\)
- **1.** \(a_2\)
- **2.** \(a_3\)
- **3.** \(a_4\)
- **4.** \(a_5\)
- **5.** \(a_6\)  (**CORRECT**; **YOUR SELECTION**)

## Question 15 (short_answer)

Compute the expected loss of hedge at time step \(t\), \(\langle p^t, l^t\rangle\), where \(l^t\in\mathbb{R}^6\) is the vector of action losses. Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 24.44,24.46

**Your selected option IDs:** 5

## Question 16 (mcq)

**Shared question context**

A transportation company has three vehicles \(V_1,V_2,V_3\) and three routes \(R_1,R_2,R_3\). Each day it assigns every vehicle to exactly one route, and every route receives exactly one vehicle. In the context of online learning, suppose at the end of day \(t\), nature responds with the following matrix, whose \((i,j)\)-th entry is the time (in hours) taken by vehicle \(V_i\) on route \(R_j\):

\[
\begin{array}{c|ccc}
& R_1 & R_2 & R_3\\ \hline
V_1 & 9 & 6 & 4\\
V_2 & 5 & 8 & 7\\
V_3 & 3 & 10 & 2
\end{array}
\]

Suppose we represent each assignment as a permutation matrix, which is a \(3\times 3\) matrix \(X\) with \(X_{ij}=1\) if vehicle \(V_i\) is assigned to route \(R_j\), and \(X_{ij}=0\) otherwise (rows denote the vehicles and columns denote the routes). Which matrix represents the assignment \(V_1\rightarrow R_3\), \(V_2\rightarrow R_1\), \(V_3\rightarrow R_2\)?

- **0.** 
- **1.** 
- **2.**   (**CORRECT**; **YOUR SELECTION**)
- **3.** 

## Question 17 (short_answer)

Now consider the assignment \(a = \begin{bmatrix}0&1&0\\1&0&0\\0&0&1\end{bmatrix}\). Suppose the loss of an assignment is defined as the sum of the times taken by the vehicles along their assigned routes, then compute the loss of the assignment \(a\) at round \(t\).

**Expected answer / accepted response:** 13

**Your selected option IDs:** 2

## Question 18 (mcq)

Now extend the previous problem from three vehicles and three routes to \(n\) vehicles and \(n\) routes. At the end of round \(t\), an assignment is represented by an \(n\times n\) permutation matrix \(X\), where
\[
X_{ij}=\begin{cases}1 & \text{if vehicle } V_i \text{ is assigned to route } R_j,\\ 0 & \text{otherwise.}\end{cases}
\]
Nature responds with an \(n\times n\) matrix \(M\), where \(M_{ij}\ge0\) is the time taken by vehicle \(V_i\) on route \(R_j\). Flattening \(X\) and \(M\) row by row gives vectors \(a_t, m_t \in\mathbb{R}^{n^2}\). Which of the following expressions is/are equal to the loss for every permutation matrix \(X\) and every matrix \(M\)?

- **0.** \(XM\)
- **1.** \(\displaystyle\sum_{i=1}^{n}\sum_{j=1}^{n}X_{ij}M_{ij}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** The sum of all entries of \(XM\)
- **3.** Product of all the entries of \(XM\)

---

# Week-4 | Graded Assignment-4

Recorded score: **96** | Submitted: **Yes**

## Question 1 (mcq)

State whether the following statement is true or false.

Any convex combination of a set of doubly stochastic matrices is also a doubly stochastic matrix.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 2 (short_answer)

For what value of \(w\) will the following matrix be  doubly stochastic?

\[
\begin{bmatrix}
0.2 & 0.3 & 0.5\\
0.3 & 0.4 & y\\
z & 0.3 & w
\end{bmatrix}.
\]

Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 0.19,0.21

**Your selected option IDs:** 0

## Question 3 (mcq)

**Shared question context**

Let \(e_1,e_2,e_3,e_4\) be the standard basis vectors of \(\mathbb{R}^4\), and let
\[
\Delta_4=\mathrm{conv}\{e_1,e_2,e_3,e_4\}=\Big\{x\in\mathbb{R}^4: x_i\ge0, \sum_{i=1}^{4}x_i=1\Big\}
\]
be the probability simplex.

What is the convex hull of \(\Delta_4\)?

- **0.** \(\{e_1,e_2,e_3,e_4\}\), the vertices of \(\Delta_4\)
- **1.** \(\Delta_4\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** The hyperplane \(\{x\in\mathbb{R}^4: x_1+x_2+x_3+x_4=1\}\)
- **3.** The unit ball \(\{x\in\mathbb{R}^4: ||x||_2\le1\}\)

## Question 4 (mcq)

For every non-empty subset \(B\subseteq\{e_1,e_2,e_3,e_4\}\), the set \(\mathrm{conv}\,B\) is also a simplex.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 5 (mcq)

Consider \(p=(0.5,\ 0,\ 0.5,\ 0)\in\Delta_4\). Which is the smallest convex set  that contains \(p\) from the following?

- **0.** \(\mathrm{conv}\{e_1\}\)
- **1.** \(\mathrm{conv}\{e_1,e_3\}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\mathrm{conv}\{e_1,e_2,e_3\}\)
- **3.** \(\Delta_4\)

## Question 6 (mcq)

Let \(A\) and \(B\) be \(n\times n\) doubly stochastic matrices. Which of the following matrices are also doubly stochastic? Select all that apply.

- **0.** \(AB\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\dfrac{1}{2}(A+B)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(A^T\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** The element-wise product \(A\circ B\), with \((A\circ B)_{ij}=A_{ij}B_{ij}\)

## Question 7 (short_answer)

**Shared question context**

Consider the six points in \(\mathbb{R}^3\)

\[\ \ \ a_1=(0,0,0),\quad a_2=(1,0,0),\quad a_3=(0,1,0),\\
\quad a_4=(0,0,1),\quad a_5=(1,1,1),\quad a_6=(1,1,0),\]

and let \(\mathcal{C}=CH(a_1,a_2,\dots,a_6)\) denote their convex hull. Let \(p=(0.5,\ 0.5,\ 0.5)\in\mathcal{C}\).

By Caratheodory's theorem, what is the maximum number of the points \(a_1,\dots,a_6\) needed to write any point of \(\mathcal{C}\) as its convex combination?

**Expected answer / accepted response:** 4

**Your selected option IDs:** 0, 1, 2

## Question 8 (mcq)

Which of the following are valid ways of writing \(p\) as a convex combination of the given points?

- **0.** \(p=0.5a_1+0.5a_5\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(p=0.25a_1+0.25a_4+0.25a_5+0.25a_6\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(p=0.5a_2+0.5a_3\)
- **3.** \(p=\dfrac{1}{3}a_2+\dfrac{1}{3}a_3+\dfrac{1}{3}a_4\)
- **4.** \(p=0.5a_4+0.5a_6\)  (**CORRECT**; **YOUR SELECTION**)

## Question 9 (mcq)

**Shared question context**

Consider the following doubly stochastic matrix:
\[
D=\begin{bmatrix}
0&0.6&0.4\\
0.3&0.4&0.3\\
0.7&0&0.3
\end{bmatrix}
\]

Which of the following bi-partite graphs represent the above matrix?

- **0.** [image]
- **1.** [image]  (**CORRECT**; **YOUR SELECTION**)
- **2.** [image]
- **3.** [image]

## Question 10 (short_answer)

Suppose we want to decompose the matrix \(D\) as \(D = D_1 + \lambda P_1\), where \(D_1\) is a scaled doubly stochastic matrix and \(P_1 = \begin{bmatrix}
0 & 0 & 1\\
0 & 1 & 0\\
1 & 0 & 0
\end{bmatrix}\). Find \(\lambda\) as per Birkhoff's algorithm  done in the class. Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 0.39,0.41

**Your selected option IDs:** 1

## Question 11 (mcq)

Find \(D_1\).

- **0.** 
- **1.** 
- **2.** 
- **3.**   (**CORRECT**; **YOUR SELECTION**)

## Question 12 (mcq)

**Shared question context**

Consider the combinatorial version of Hedge for an assignment problem with \(n=2\) vehicles and \(2\) routes. The two permutation matrices are
\[
I=\begin{bmatrix}1&0\\0&1\end{bmatrix}\ (V_1\to R_1,\ V_2\to R_2),\qquad S=\begin{bmatrix}0&1\\1&0\end{bmatrix}\ (V_1\to R_2,\ V_2\to R_1).
\]
The algorithm starts with \(W^1=\begin{bmatrix}1&1\\1&1\end{bmatrix}\). In each round \(t\), it converts \(W^t\) into a doubly stochastic matrix \(P^t\) using Sinkhorn balancing. We decompose  \(P^t\) into a convex combination of permutation matrices \(M_i^t\, ,i: 1\xrightarrow{}{2}\). The algorithm picks a permutation matrix sampled from that decomposition,  receives a loss matrix \(L^t\in\mathbb{R}^{2\times2}_+\) and suffers the expected loss \(\langle P^t,L^t\rangle\). The updated weights for the next round are
\[
W^{t+1}_{ij}=W^t_{ij}\,e^{-\eta L^t_{ij}}.
\]
Assume \(\eta=\ln 2\).

What is \(P^1\)?

- **0.** 
- **1.** 
- **2.** 
- **3.**   (**CORRECT**; **YOUR SELECTION**)

## Question 13 (short_answer)

With what probability is the action \(\begin{bmatrix}0&1\\1&0\end{bmatrix}\) chosen at time step 1? Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 0.49,0.51

**Your selected option IDs:** 3

## Question 14 (short_answer)

In round 1, the loss matrix is \(L^1=\begin{bmatrix}1&3\\2&0\end{bmatrix}\). Compute the expected loss suffered in round 1.

**Expected answer / accepted response:** 3

**Your selected option IDs:** 3

## Question 15 (mcq)

Which of the following is \(W^2\)?

- **0.**   (**CORRECT**; **YOUR SELECTION**)
- **1.** 
- **2.** 
- **3.** 

## Question 16 (mcq)

For a positive \(2\times2\) matrix \(W = \begin{bmatrix}
W_{11} & W_{12}\\
W_{21} & W_{22}
\end{bmatrix}\), it is known that Sinkhorn balancing converges to
\[
P = \begin{bmatrix}a&1-a\\1-a&a\end{bmatrix},
\]
where \(a = \dfrac{\sqrt{C(W)}}{1+\sqrt{C(W)}}\; \text{and} ~C(W)=\dfrac{W_{11}\,W_{22}}{W_{12}\,W_{21}}\). Compute \(P^2\).

- **0.** 
- **1.** 
- **2.**   (**CORRECT**; **YOUR SELECTION**)
- **3.** 

## Question 17 (short_answer)

With what probability is the action \(\begin{bmatrix}0&1\\1&0\end{bmatrix}\) chosen at time step 2? Use Birkhoff's algorithm for the decomposition. Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 0.19,0.21

**Your selected option IDs:** 2

## Question 18 (short_answer)

If the same loss matrix is revealed again in round 2 (i.e., \(L^2=L^1\)), what is the expected loss suffered in round 2?

**Expected answer / accepted response:** 1.79,1.81

**Your selected option IDs:** 2

## Question 19 (short_answer)

**Shared question context**

For an \(n\times n\) doubly stochastic matrix \(M\), define the weighted bipartite graph \(G(M)\) with row nodes \(\{1,\dots,n\}\) on the left, column nodes \(\{1,\dots,n\}\) on the right, and an edge \((i,j)\) with weight \(M_{ij}\) whenever \(M_{ij}>0\). A perfect matching is a set of \(n\) edges that uses every left node and every right node exactly once and it corresponds to a permutation matrix.
Consider the doubly stochastic matrix
\[
D=\begin{bmatrix}0&0.6&0.4\\0.3&0.4&0.3\\0.7&0&0.3\end{bmatrix}.
\]
\(D\) is decomposed into a convex combination of permutation matrices as follows. Set \(D_0=D\). At step \(k\), choose a perfect matching in \(G(D_k)\). Let \(P_k\) be its permutation matrix and \(\lambda_k\) the smallest weight on that matching. Set \(D_{k+1}=D_k-\lambda_kP_k\) and repeat until the matrix becomes \(0\).

How many edges does \(G(D)\) have?

**Expected answer / accepted response:** 7

**Your selected option IDs:** 2

## Question 20 (mcq)

Which of the following perfect matchings can be obtained from \(G(D)\)? Here \((i, j, k)\) denotes the permutation/matching where row node 1 goes to column node \(i\),  row node 2 goes to column node \(j\), and row node 3 goes to column node \(k\).

- **0.** \((2,1,3)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \((3,2,1)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((1,2,3)\)
- **3.** \((3,1,2)\)

## Question 21 (short_answer)

In the first step, suppose the matching \((3,2,1)\) is chosen. What is \(\lambda_0\)?

**Expected answer / accepted response:** 0.39,0.41

**Your selected option IDs:** 0, 1

## Question 22 (short_answer)

How many edges does \(G(D_1)\) have?

**Expected answer / accepted response:** 5

**Your selected option IDs:** 0, 1

## Question 23 (mcq)

Which of the following is the final decomposition of \(D\)? Here \(P_{(i, j, k)}\) denotes the permutation matrix corresponding to the permutation/matching \((i, j, k)\).

- **0.** \(0.4\,P_{(3,2,1)}+0.3\,P_{(2,1,3)}+0.3\,P_{(2,3,1)}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(0.4\,P_{(3,2,1)}+0.6\,P_{(2,1,3)}\)
- **2.** \(0.4\,P_{(3,2,1)}+0.3\,P_{(2,1,3)}+0.3\,P_{(3,1,2)}\)
- **3.** \(0.3\,P_{(3,2,1)}+0.3\,P_{(2,1,3)}+0.4\,P_{(2,3,1)}\)

---

# Week-5 | Graded Assignment-5

Recorded score: **100** | Submitted: **Yes**

## Question 1 (short_answer)

**Shared question context**

Consider an online learning problem in which the player plays \(w_{t} \in \mathbb{R}\). The function \(f_{t} :\mathbb{R}\rightarrow \mathbb{R}\) returned by the environment is given by \(f_{t}( w) =( wx_{t} -y_{t})^{2}\), where \(( x_{t} ,y_{t})\) is specified below for three rounds:

\[
\begin{array}{ c c }
( x_{1} ,y_{1}) & =( 2,3)\\
( x_{2} ,y_{2}) & =( 3,1)\\
( x_{3} ,y_{3}) & =( 5,0)
\end{array}
\]

If \(w_{t} =0\) for \(1\leqslant t\leqslant 3\), answer the following questions.

Find the loss incurred by the player over the three rounds.

**Expected answer / accepted response:** 10

**Your selected option IDs:** 0

## Question 2 (short_answer)

Let \(u^{*} =\underset{u\in \mathbb{R}}{\arg\min} \ \sum\limits _{t=1}^{3} f_{t}(u)\). Enter the value of \(u^{*}\) correct to two decimal places.

**Expected answer / accepted response:** 0.22,0.26

**Your selected option IDs:** 0

## Question 3 (short_answer)

Find the regret of the algorithm at the end of three rounds. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 2.11,2.15

**Your selected option IDs:** 0

## Question 4 (mcq)

**Shared question context**

Answer the following questions about the FTL and BTL algorithms.

Which of the following is true?

- **0.** \(w^{FTL}_t = w^{BTL}_t\) for \(t \geqslant 2\)
- **1.** \(w^{FTL}_{t+1} = w^{BTL}_t\) for \(t \geqslant 1\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(w^{FTL}_{t} = w^{BTL}_{t+1}\) for \(t \geqslant 2\)
- **3.** \(w^{FTL}_{t} = w^{FTL}_{t+1}\) for \(t \geqslant 2\)

## Question 5 (mcq)

Which of the following is chosen randomly?

- **0.** Only \(w^{BTL}_{1}\)
- **1.** Only \(w^{FTL}_{1}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** Both \(w^{BTL}_{1}\) and \(w^{FTL}_{1}\)
- **3.** Neither \(w^{BTL}_{1}\) nor \(w^{FTL}_{1}\)

## Question 6 (mcq)

Which of the following represents the loss of BTL over \(T\) rounds?

- **0.** \(\sum \limits_{t=1}^{T} f_t\left(w^{FTL}_{t}\right)\)
- **1.** \(\sum \limits_{t=1}^{T} f_t\left(w^{FTL}_{t+1}\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\sum \limits_{t=1}^{T} f_t\left(w^{BTL}_{t}\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\sum \limits_{t=1}^{T} f_t\left(w^{BTL}_{t+1}\right)\)

## Question 7 (short_answer)

**Shared question context**

Consider an online learning problem in which the set from which the player can play is given by the closed interval \(S=[ -1,1]\). The function \(f_{t} :S\rightarrow \mathbb{R}\) returned by the environment is specified for five rounds:

\[
\begin{array}{ l l }
f_{1}( w) & =1\\
f_{2}( w) & =-2w\\
f_{3}( w) & =w^{2}\\
f_{4}( w) & =-1\\
f_{5}( w) & =2w^{4} +1
\end{array}
\]

Set \(w_1^{FTL} = 0\). For \(1\leqslant t\leqslant 5\), whenever multiple choices for either \(w_{t}^{FTL}\) or \(w_{t}^{BTL}\) are available, always choose \(0\) if it belongs to the set of possible choices. Also, remember that \(w_t^{FTL}, w_t^{BTL} \in S\).

For how many values of \(t\) is \(w_{t}^{FTL} \neq w_{t}^{BTL}\)? In other words, find the cardinality of the set \(\left\{t:w_{t}^{FTL} \neq w_{t}^{BTL} ,1\leqslant t\leqslant 5\right\}\).

**Expected answer / accepted response:** 2

**Your selected option IDs:** 1, 2

## Question 8 (short_answer)

Find the cumulative loss of FTL at the end of five rounds. That is, compute \(\sum\limits _{t=1}^{5} f_{t}\left( w_{t}^{FTL}\right)\).

**Expected answer / accepted response:** 4

**Your selected option IDs:** 1, 2

## Question 9 (short_answer)

Let \(u^{*} \in S\) be the point that minimizes the cumulative loss when it is consistently played across the five rounds. That is, \(u^{*} =\underset{u\in S}{\arg\min} \ \sum\limits _{t=1}^{5} f_{t}( u)\). Find \(\sum\limits _{t=1}^{5} f_{t}\left( u^{*}\right)\). Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.370,0.380

**Your selected option IDs:** 1, 2

## Question 10 (short_answer)

Find the regret of FTL at the end of five rounds. Call this \(r\). Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 3.620,3.630

**Your selected option IDs:** 1, 2

## Question 11 (short_answer)

Find the difference between the cumulative loss of FTL and BTL. That is, compute \(\sum\limits _{t=1}^{5}\left[ f_{t}\left( w_{t}^{FTL}\right) -f_{t}\left( w_{t}^{BTL}\right)\right]\). Call this \(\theta \). Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 3.870,3.880

**Your selected option IDs:** 1, 2

## Question 12 (short_answer)

Recall that the quantity computed in the previous question, \(\theta \), is an upper bound on the regret. It is useful to understand how tight the upper bound is. Compute \(\theta -r\) and enter the answer correct to two decimal places.

**Expected answer / accepted response:** 0.24,0.26

**Your selected option IDs:** 1, 2

## Question 13 (mcq)

Consider an online learning problem with a quadratic adversary that returns \(f_{t} :\mathbb{R}^{d}\rightarrow \mathbb{R}\) in round-\(t\) as \(f_{t}( w) =\frac{1}{2} \cdot ||w-z_{t} ||^{2}\), where \(||z_{t} ||\leqslant L\). Which of the following is/are true if \(w_{1}^{FTL}\) is the zero vector?

- **0.** \(||w_{t}^{FTL} ||\leqslant L\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(||w_{t}^{BTL} ||\leqslant L\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(w_{t+1}^{BTL} =\frac{t-1}{t} \cdot w_{t}^{FTL} +\frac{1}{t} \cdot z_{t}\)
- **3.** \(w_{t}^{BTL} =\frac{t-1}{t} \cdot w_{t}^{FTL} +\frac{1}{t} \cdot z_{t}\)  (**CORRECT**; **YOUR SELECTION**)
- **4.** \(w_{t}^{BTL} =\frac{t}{t+1} \cdot w_{t}^{FTL} +\frac{1}{t+1} \cdot z_{t+1}\)

## Question 14 (mcq)

**Shared question context**

Consider an online learning problem in \(\mathbb{R}^{2}\) with a quadratic adversary. In each round \(t \in \{1, 2, 3, 4\}\), the adversary reveals a loss function \(f_t: \mathbb{R}^2 \rightarrow \mathbb{R}\) defined as:

\[f_t(w) = \frac{1}{2} \Vert{}w - z_t\Vert{}^2\]

where \(w, z_t \in \mathbb{R}^2\). Assume that \(w_1^{FTL} = (0, 0)\).

The adversary plays the following sequence of target vectors across the four rounds:

Round 1: \(z_1 = (2, 2)\)

Round 2: \(z_2 = (0, 4)\)

Round 3: \(z_3 = (4, 0)\)

Round 4: \(z_4 = (6, 6)\)

Which of the following is \(w_3^{FTL}\)?

- **0.** \((1, 3)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \((2, 2)\)
- **2.** \((3, 1)\)
- **3.** \((0, 4)\)

## Question 15 (mcq)

Which of the following is/are true?

- **0.** \(w_1^{\text{BTL}} = (2, 2)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(w_2^{\text{BTL}} = (1, 3)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(w_3^{\text{BTL}} = (3, 1)\)
- **3.** \(w_4^{\text{BTL}} = (3, 3)\)  (**CORRECT**; **YOUR SELECTION**)

## Question 16 (short_answer)

Calculate the loss incurred by FTL at round \(t = 3\), i.e., \(f_3(w_3^{FTL})\).

**Expected answer / accepted response:** 9

**Your selected option IDs:** 0, 1, 3

## Question 17 (short_answer)

Calculate the cumulative loss incurred by BTL over all four rounds, i.e., \(\sum \limits_{t=1}^4 f_t(w_t^{BTL})\).

**Expected answer / accepted response:** 14

**Your selected option IDs:** 0, 1, 3

## Question 18 (short_answer)

Calculate the regret of FTL at the end of four rounds.
\[
\text{Regret}_4(\text{FTL}) = \sum \limits_{t=1}^4 f_t(w_t^{FTL}) - \min_{w \in \mathbb{R}^2} \sum_{t=1}^4 f_t(w)
\]

**Expected answer / accepted response:** 13

**Your selected option IDs:** 0, 1, 3

## Question 19 (mcq)

**Shared question context**

Consider an online learning problem in \(\mathbb{R}^{2}\) with a linear adversary that returns \(f_{t} :S\rightarrow \mathbb{R}\) in round-\(t\) as \(f_{t}( w) =w^{T} z_{t}\), where \(S=\left\{x:\|x\|\leqslant 1,x\in \mathbb{R}^{2}\right\}\) is the ball of unit radius centered at the origin. Both \(w_{t} ,z_{t} \in S\). Consider the following values of \(z_{t}\) over four rounds.

\[
\begin{array}{ r l }
z_{1} & =( 1,0)\\\\
z_{2} & =\left(\cfrac{1}{2} ,\cfrac{-1}{2}\right)\\\\
z_{3} & =\left(\cfrac{1}{2} ,\cfrac{1}{2}\right)\\\\
z_{4} & =( 0,0)
\end{array}
\]

Set \(w_{1}^{FTL} =( 0,0)\).

Which of the following is/are true?

- **0.** \(w_{2}^{FTL} =( -1,0)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(w_{2}^{BTL} =\frac{1}{\sqrt{10}}( -3,1)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(w_{3}^{FTL} =( -3,1)\)
- **3.** \(w_{4}^{BTL} =( -1,0)\)  (**CORRECT**; **YOUR SELECTION**)

## Question 20 (mcq)

Consider the following statements.

\(w_{t}^{BTL}\) lies on the circumference of the circle of radius \(1\) centered at the origin for \(1\leqslant t\leqslant 4\).

\(w_{t}^{FTL}\) lies on the circumference of the circle of radius \(1\) centered at the origin for \(1\leqslant t\leqslant 4\).

- **0.** (1) is true, (2) is false  (**CORRECT**; **YOUR SELECTION**)
- **1.** (1) is false, (2) is true
- **2.** Both (1) and (2) are true
- **3.** Both (1) and (2) are false

## Question 21 (short_answer)

Find the cumulative loss of FTL at the end of four rounds. That is, compute \(\sum\limits _{t=1}^{4} f_{t}\left( w_{t}^{FTL}\right)\). Enter your answer correct to three decimal places.

**Expected answer / accepted response:** -0.821,-0.811

**Your selected option IDs:** 0

## Question 22 (short_answer)

Let \(u^{*} \in S\) be the point that gives the least cumulative loss when it is played consistently across the four rounds. Find \(\sum\limits _{t=1}^{4} f_{t}\left( u^{*}\right)\).

**Expected answer / accepted response:** -2

**Your selected option IDs:** 0

## Question 23 (short_answer)

Find the regret of FTL at the end of four rounds. Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 1.179,1.189

**Your selected option IDs:** 0

---

# Week-6 | Graded Assignment-6

Recorded score: **100** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Consider an online learning problem in which the player plays \(w_t\in\mathbb{R}^d\) and the adversary returns the linear loss \(f_t(w)=w^Tz_t\), where \(\lVert z_t\rVert\leqslant L\). In round \(t\), FTRL plays
\[
w_t^{FTRL}=\arg\min_{w\in\mathbb{R}^d}\left(\sum_{i=1}^{t-1}f_i(w)+R(w)\right),
\]
with the quadratic regularizer \(R(w)=\dfrac{1}{2\eta}\lVert w\rVert^2\).

State whether the following statement is true or false.

\(w_1^{FTRL}\) is chosen randomly, as in FTL.

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)

## Question 2 (mcq)

Consider the following statements.

As \(\eta\rightarrow\infty\), FTRL reduces to FTL.

As \(\eta\rightarrow0\), \(w_t^{FTRL}\) approaches the zero vector for every \(t\).

- **0.** (1) is true, (2) is false
- **1.** (1) is false, (2) is true
- **2.** Both (1) and (2) are true  (**CORRECT**; **YOUR SELECTION**)
- **3.** Both (1) and (2) are false

## Question 3 (mcq)

Which of the following is/are true? Select all that apply.

- **0.** \(w_{t+1}^{FTRL}=w_t^{FTRL}-\eta z_t\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(w_t^{FTRL}=-\eta\sum\limits_{i=1}^{t}z_i\)
- **2.** \(\lVert w_t^{FTRL}-w_{t+1}^{FTRL}\rVert \leq \eta L\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\lVert w_t^{FTRL}\rVert\leq \eta tL\)  (**CORRECT**; **YOUR SELECTION**)

## Question 4 (mcq)

**Shared question context**

Consider FTRL for linear losses \(f_t(w)=w^Tz_t\), \(w\in\mathbb{R}^2\), with the quadratic regularizer \(R(w)=\dfrac{1}{2\eta}\lVert w\rVert^2\), where \(\eta=0.5\). The vectors \(z_t\) over three rounds are
\[
z_1=(2,0),\qquad z_2=(0,-2),\qquad z_3=(-2,2).
\]

FTRL can be viewed as FTL played on the sequence \(f_0, f_1, f_2, \ldots\), where \(f_t(w)=w^Tz_t\) for \(t\geq 1\). Which of the following is \(f_0(w)\)?

- **0.** \(\dfrac12\lVert w\rVert^2\)
- **1.** \(\dfrac14\lVert w\rVert^2\)
- **2.** \(\lVert w\rVert^2\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(w^Tz_1\)

## Question 5 (mcq)

Which of the following is \(w_2^{FTRL}\)?

- **0.** \((0,\ 0)\)
- **1.** \((-1,\ 1)\)
- **2.** \((1,\ -1)\)
- **3.** \((-1,\ 0)\)  (**CORRECT**; **YOUR SELECTION**)

## Question 6 (mcq)

Which of the following is \(w_3^{FTRL}\)?

- **0.** \((-1,\ 0)\)
- **1.** \((-1,\ 1)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((1,\ -1)\)
- **3.** \((-2,\ 2)\)

## Question 7 (short_answer)

Compute the total loss of FTRL over the three rounds, \(\sum\limits_{t=1}^{3}f_t(w_t^{FTRL})\).

**Expected answer / accepted response:** 4

**Your selected option IDs:** 1

## Question 8 (short_answer)

Compute the regret of FTRL after three rounds, \(\sum\limits_{t=1}^{3}f_t(w_t^{FTRL})-\min\limits_{\lVert u\rVert\leqslant1}\sum\limits_{t=1}^{3}f_t(u)\).

**Expected answer / accepted response:** 4

**Your selected option IDs:** 1

## Question 9 (short_answer)

**Shared question context**

Consider an online learning problem in which the player plays \(w_t\in\mathbb{R}^d\) and the adversary returns the linear loss \(f_t(w)=w^Tz_t\) in round \(t\), where \(\lVert z_t\rVert\leqslant L\). The player uses FTRL with the quadratic regularizer \(R(w)=\dfrac{1}{2\eta}\lVert w\rVert^2\), and is compared against points \(u\) with \(\lVert u\rVert\leqslant B\). Recall that
\[
\text{Regret(FTRL)}\leqslant\frac{B^2}{2\eta}+\eta L^2T .
\]
Let \(L=2\) and \(B= 1\). Answer the following questions.

Let \(T = 200\). What is the optimal value of \(\eta\)? Enter the answer correct to three decimal places.

**Expected answer / accepted response:** 0.024,0.026

**Your selected option IDs:** 1

## Question 10 (short_answer)

Find the upper bound on the regret at the end of \(200\) rounds with \(\eta\)  chosen as above.

**Expected answer / accepted response:** 40

**Your selected option IDs:** 1

## Question 11 (short_answer)

With the optimal choice of \(\eta\), find the smallest number of rounds \(T\) for which the upper bound on the average regret per round is at most \(0.1\).

**Expected answer / accepted response:** 800

**Your selected option IDs:** 1

## Question 12 (mcq)

Consider the two points \(u=\left(\dfrac12,\ \dfrac12,\ 0\right)\) and \(v=\left(\dfrac23,\ \dfrac16,\ \dfrac16\right)\) in \(\Delta_3\). Let \(R_q(w)=\dfrac12\sum\limits_{i=1}^{3}w_i^2\) be the quadratic regularizer and \(R_e(w)=\sum\limits_{i=1}^{3}w_i\log w_i\) be the entropic regularizer. Which of the following statements are correct? Select all that apply.

- **0.** \(u\) and \(v\) lie on the same contour of \(R_q\).  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(u\) and \(v\) lie on the same contour of \(R_e\).
- **2.** \(R_e\) penalizes \(u\) more than \(v\), i.e., \(R_e(u)>R_e(v)\).  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(R_q\) attains its minimum over \(\Delta_3\) at the vertices of \(\Delta_3\).

## Question 13 (mcq)

**Shared question context**

Consider the best expert problem with \(d=2\) experts. In each round \(t\), the player places a probability distribution \(w^t\in\Delta_2\) over the two experts, the adversary reveals the loss vector \(z^t = (z^t_1,\ z^t_2)\), where \(z^t_j\) is the loss of expert \(j\), and the player suffers the expected loss \( (w^t)^Tz^t\). The player uses FTRL with the entropic regularizer \(R(w)=\sum\limits_{i=1}^{2}w_i\log w_i\) which gives
\[
w_j^{t+1}=\frac{e^{-\eta l_j^t}}{\sum_{i=1}^{2}e^{-\eta l_i^t}},\qquad l_j^t=\sum_{k=1}^{t}z_j^k.
\]
Assume \(\eta=1\) and \(w^1=\left(\dfrac12,\dfrac12\right)\). In every round, the adversary gives the loss vector \(z^t=(0,\ 1)\).

Which of the following is \(w_2^{t+1}\)?

- **0.** \(\dfrac{1}{1+e^{t}}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\dfrac{e^{t}}{1+e^{t}}\)
- **2.** \(e^{-t}\)
- **3.** \(\dfrac{1}{t+1}\)

## Question 14 (mcq)

Which of the following is correct?

- **0.** \(\dfrac{w_2^{t+1}}{w_1^{t+1}}=e^{-\eta\left(l_1^t-l_2^t\right)}\)
- **1.** In round 2, the player places all of its weight on expert 1.
- **2.** \(w^{t}\) approaches the vertex \((1,\ 0)\) of \(\Delta_2\) as \(t\rightarrow\infty\).  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(w^{t}\) approaches the vertex \((0,\ 1)\) of \(\Delta_2\) as \(t\rightarrow\infty\).

## Question 15 (short_answer)

Find the regret of the player at the end of three rounds. Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 0.88,0.90

**Your selected option IDs:** 2

## Question 16 (mcq)

Which of the following functions of \(w\in\mathbb{R}\) are convex? Select all that apply.

- **0.** \(f(w)=\log\left(1+e^{-w}\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(f(w)=\max(1-2w,\ 0)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(f(w)=\dfrac{1}{1+e^{-w}}\)
- **3.** \(f(w)=-w^2\)

## Question 17 (mcq)

**Shared question context**

Consider the problem of minimizing the function
\[
f(w)=\frac13\sum_{i=1}^{3}\max\big(1-w^Tx_iy_i,\ 0\big),\qquad w\in\mathbb{R}^2,
\]
using stochastic gradient descent (SGD), where \((x_i,y_i)\) is given below:
\[
\begin{array}{|c|c|c|}
\hline
i & x_i & y_i\\
\hline
1 & (1,\ 2) & 1\\
\hline
2 & (1,\ -1) & -1\\
\hline
3 & (0,\ 1) & 1\\
\hline
\end{array}
\]
In step \(t\), an index \(i_t\) is sampled uniformly at random from \(\{1,2,3\}\), and the noisy gradient \(\tilde z_t\) is the subgradient of \(\max\big(1-w^Tx_{i_t}y_{i_t},\ 0\big)\) at \(w_t\):
\[
\tilde z_t=\begin{cases}
-y_{i_t}x_{i_t}, & \text{if } 1-w_t^Tx_{i_t}y_{i_t}>0,\\
0, & \text{otherwise.}
\end{cases}
\]
SGD updates \(w_{t+1}=w_t-\eta\,\tilde z_t\) and outputs \(\bar w_T=\dfrac1T\sum\limits_{t=1}^{T}w_t\). Let \(w_1=(0,0)\) and \(\eta=0.5\), and suppose the indices sampled in the first three steps are \(i_1=1\), \(i_2=2\) and \(i_3=3\).

Which of the following is \(\nabla f(w_1)\)?

- **0.** \(\left(0,\ -\dfrac43\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \((-1,\ -2)\)
- **2.** \((0,\ -4)\)
- **3.** \(\left(-\dfrac13,\ -\dfrac23\right)\)

## Question 18 (mcq)

Which of the following is \(w_3\)?

- **0.** \((0.5,\ 1)\)
- **1.** \((0,\ 1.5)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((1,\ 0.5)\)
- **3.** \((0,\ 0)\)

## Question 19 (short_answer)

Compute \(f(\bar w_3)\). Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 0.16,0.18

**Your selected option IDs:** 1

## Question 20 (short_answer)

Let \(w^*=(0,\ 2)\) be a minimizer of \(f\). Using the regret bound of online gradient descent with the optimal choice of \(\eta\), compute the upper bound on \(\mathbb{E}\left[f(\bar w_3)\right]-f(w^*)\). Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 3.64,3.66

**Your selected option IDs:** 1

---

# Week-7 | Graded Assignment-7

Recorded score: **91** | Submitted: **Yes**

## Question 1 (mcq)

**Common Information**

Unless otherwise specified, consider the loss-based vanilla EXP3 algorithm with \(K\) arms and initial weights \(w_{1,i}=1\).

At round \(t\), the algorithm computes

\[
p_{t,i}
=
\frac{w_{t,i}}
{\sum_{j=1}^{K}w_{t,j}}.
\]

The algorithm samples an arm \(I_t\sim p_t\) and observes only its loss \(\ell_{t,I_t}\in[0,1]\).

The estimated loss is

\[
\hat{\ell}_{t,i}
=
\frac{
\ell_{t,I_t}\mathbf{1}\{I_t=i\}
}{
p_{t,i}
}.
\]

The weights are updated as

\[
w_{t+1,i}
=
w_{t,i}e^{-\eta\hat{\ell}_{t,i}},
\]

where \(\eta>0\) is the learning rate.

All numerical answers should be rounded to the number of decimal places specified in the respective questions.

- **0.** I have read the common information.  (**CORRECT**; **YOUR SELECTION**)
- **1.** I haven't read this. Too busy.

## Question 2 (mcq)

Consider an adversarial multi-armed bandit problem with \(K\) arms.

Which of the following statements about the vanilla EXP3 algorithm are correct? Select all that apply.

- **0.** EXP3 observes the loss of only the arm selected in a round.  (**CORRECT**; **YOUR SELECTION**)
- **1.** EXP3 requires the losses of all arms to update their weights.
- **2.** EXP3 assigns a strictly positive selection probability to every arm, allowing exploration even without an explicit uniform exploration term.  (**CORRECT**; **YOUR SELECTION**)
- **3.** EXP3 always selects the arm with the highest weight.

## Question 3 (short_answer)

**Shared question context**

Consider EXP3 with three arms. At the beginning of round \(t\), the weights are
\[
w_t=(4,3,1).
\]

What is the probability of selecting arm 2?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.374,0.376

**Your selected option IDs:** 0, 2

## Question 4 (short_answer)

What is the probability that the algorithm selects either arm 1 or arm 3?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.624,0.626

**Your selected option IDs:** 0, 2

## Question 5 (short_answer)

**Shared question context**

Consider EXP3 with three arms. At some round \(t\), the probability distribution is

\[
p_t=(0.5,0.3,0.2).
\]

Suppose arm 3 is selected and suffers a loss of \(0.8\).

What is the estimated loss \(\hat{\ell}_{t,3}\)?

**Expected answer / accepted response:** 4

**Your selected option IDs:** 0, 2

## Question 6 (mcq)

Which of the following is the estimated loss vector?

- **0.** \((0,0,0.8)\)
- **1.** \((0,0,4)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0.5,0.3,0.8)\)
- **3.** \((0,0,0.16)\)

## Question 7 (short_answer)

**Shared question context**

Consider EXP3 with two arms and learning rate

\[
\eta=\frac{\ln 2}{2}.
\]

Initially,

\[
w_1=(1,1).
\]

In round 1, arm 1 is selected and incurs loss \(0.5\).

What is the estimated loss of arm 1?

**Expected answer / accepted response:** 1

**Your selected option IDs:** 1

## Question 8 (mcq)

Which of the following is the weight vector at the beginning of round 2?

- **0.** \((1,1)\)
- **1.** \((1/\sqrt{2},1)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((1,1/\sqrt{2})\)
- **3.** \((1/2,1)\)

## Question 9 (short_answer)

What is the probability of selecting arm 1 in round 2?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.413,0.415

**Your selected option IDs:** 1

## Question 10 (mcq)

Consider two independent runs of EXP3 with identical current weights, the same selected arm, and the same positive observed loss.

The selection probability of the chosen arm is the same in both runs.

The learning rates are

\[
\eta_A=0.1,
\qquad
\eta_B=0.5.
\]

Which of the following statements are correct? Select all that apply.

- **0.** The selected arm's weight decreases more strongly in run B.  (**CORRECT**; **YOUR SELECTION**)
- **1.** A larger learning rate makes the algorithm more responsive to the observed loss.  (**CORRECT**; **YOUR SELECTION**)
- **2.** A larger learning rate always guarantees smaller cumulative regret.
- **3.** The weights of all unselected arms decrease in both runs.

## Question 11 (short_answer)

**Shared question context**

Consider EXP3 with two arms and initial weights

\[
w_1=(1,1).
\]

In round 1, arm 1 is selected and incurs loss \(1\).

Two runs use different learning rates:

\[
\eta_A=\frac{\ln 2}{2},
\qquad
\eta_B=\ln 2.
\]

Under learning rate \(\eta_A\), what is the probability of selecting arm 1 in round 2?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.32,0.34

**Your selected option IDs:** 0, 1

## Question 12 (short_answer)

Under learning rate \(\eta_B\), what is the probability of selecting arm 1 in round 2?

Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.19,0.21

**Your selected option IDs:** 0, 1

## Question 13 (mcq)

Consider vanilla EXP3 with \(K=4\) arms. At the beginning of round \(t\), the weights are

\[
w_t=(100,1,1,1).
\]

Which of the following statements are correct? Select all that apply.

- **0.** Arm 1 has the highest probability of selection.  (**CORRECT**; **YOUR SELECTION**)
- **1.** The algorithm will always select arm 1.
- **2.** Each of the other three arms has a strictly positive probability of selection.  (**CORRECT**; **YOUR SELECTION**)
- **3.** Vanilla EXP3 adds an explicit uniform exploration term to its probability distribution.

## Question 14 (short_answer)

Consider EXP3 with two arms. At some round \(t\), the selection probabilities are

\[
p_t=(0.9,0.1).
\]

Suppose arm 2 is selected and incurs loss \(0.6\).

The learning rate is \(\eta=0.2\).

By what multiplicative factor is the weight of arm 2 updated?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.300,0.302

**Your selected option IDs:** 0, 2

## Question 15 (short_answer)

**Shared question context**

Consider EXP3 with two arms, initial weights

\[
w_1=(1,1),
\]

and learning rate

\[
\eta=\ln2.
\]

In round 1, arm 1 is selected and incurs loss \(0.5\).

In round 2, arm 2 is selected and incurs loss \(0.5\).

What is the probability of selecting arm 2 at the beginning of round 2?

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.66,0.68

**Your selected option IDs:** 0, 2

## Question 16 (short_answer)

What is the estimated loss of arm 2 in round 2?

Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 0.74,0.76

**Your selected option IDs:** 0, 2

## Question 17 (mcq)

Which of the following expressions gives the weight of arm 2 at the beginning of round 3?

- **0.** \(2^{-1/2}\)
- **1.** \(2^{-3/4}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(2^{-1}\)
- **3.** \(2^{-\sqrt{2}}\)

## Question 18 (mcq)

Consider EXP3 with \(K\) arms and a fixed loss vector \(\ell_t\) at round \(t\).

What is the conditional expectation \(\mathbb{E}[\hat{\ell}_{t,i}]\), where the expectation is over the algorithm's random selection of an arm?

- **0.** \(p_{t,i}\ell_{t,i}\)
- **1.** \(\ell_{t,i}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\dfrac{\ell_{t,i}}{p_{t,i}}\)
- **3.** \(0\)

## Question 19 (short_answer)

Consider vanilla EXP3 with \(K\) arms over \(T\) rounds, with losses in \([0,1]\).

Suppose a regret analysis gives the following upper bound:

\[
\mathbb{E}[R_T]
\leq
\frac{\ln K}{\eta}
+
\frac{\eta KT}{2}.
\]

For \(K=4\) and \(T=200\), find the value of \(\eta>0\) that minimizes this upper bound.

Enter your answer correct to three decimal places.

**Expected answer / accepted response:** 0.054,0.064

**Your selected option IDs:** 1

## Question 20 (short_answer)

**Shared question context**

Consider EXP3 with three arms and current weights

\[
w_t=(8,1,1).
\]

The algorithm selects arm 1 and incurs loss \(0.5\).

Let the learning rate be

\[
\eta=\ln2.
\]

What is the probability of selecting arm 1 at the beginning of the round? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.79,0.81

**Your selected option IDs:** 1

## Question 21 (mcq)

After the weight update, which of the following statements are correct? Select all that apply.

- **0.** The weight of arm 1 decreases.  (**CORRECT**; **YOUR SELECTION**)
- **1.** The weights of arms 2 and 3 remain unchanged.  (**CORRECT**; **YOUR SELECTION**)
- **2.** The probability of selecting arm 1 in the next round decreases.  (**CORRECT**; **YOUR SELECTION**)
- **3.** The probability of selecting arm 1 in the next round becomes zero.

## Question 22 (short_answer)

**Shared question context**

Consider the EXP3-IX algorithm with \(K=3\) arms.

Unlike vanilla EXP3, EXP3-IX uses the estimated loss

\[
\hat{\ell}_{t,i}
=
\frac{
\ell_{t,I_t}\mathbf{1}\{I_t=i\}
}{
p_{t,i}+\xi
},
\]

where \(\xi>0\) is the implicit exploration parameter.

At some round \(t\), suppose

\[
p_t=(0.5,0.3,0.2),
\qquad
\xi=0.1.
\]

Arm 3 is selected and incurs a loss of \(0.9\).

What is the estimated loss of arm 3 under EXP3-IX?

**Expected answer / accepted response:** 3

**Your selected option IDs:** 0, 1, 2

## Question 23 (short_answer)

Suppose vanilla EXP3 is used instead, with the same probability distribution and observed loss. What is the difference between the estimated losses of arm 3 under vanilla EXP3 and EXP3-IX? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 1.49,1.51

**Your selected option IDs:** 0, 1, 2

## Question 24 (mcq)

Which of the following statements are correct regarding EXP3-IX?

Select all that apply.

- **0.** EXP3-IX modifies the importance-weighted loss estimator by adding a positive parameter to the denominator.  (**CORRECT**; **YOUR SELECTION**)
- **1.** For a fixed observed loss and selection probability, increasing the implicit exploration parameter reduces the estimated loss of the selected arm.  (**CORRECT**; **YOUR SELECTION**)
- **2.** EXP3-IX requires the losses of all arms to be observed at each round.
- **3.** Unlike the unbiased estimator used in vanilla EXP3, the EXP3-IX estimator is generally biased downward for nonnegative losses.  (**CORRECT**; **YOUR SELECTION**)

---

# Week-8 | Graded Assignment-8

Recorded score: **100** | Submitted: **Yes**

## Question 1 (mcq)

In the contextual bandits setting, consider a context class \(\mathcal{F}\) with \(|\mathcal{F} |=k\). If there are \(d\) arms, then how many policies can be defined from \(\mathcal{F}\) to \([ d]\)?

- **0.** \(k\)
- **1.** \(d\)
- **2.** \(kd\)
- **3.** \(d^{k}\)  (**CORRECT**; **YOUR SELECTION**)
- **4.** \(k^{d}\)

## Question 2 (short_answer)

**Shared question context**

Consider a contextual bandits setting with contexts given by two movie types:

\(F=\left\{\text{comedy},\text{action}\right\}\), that is, a user could belong to one of these two types. There are four movies that we wish to recommend to a user. The contexts and the loss vectors for five rounds are given below.

\[
\begin{array}{|c|l|c|c|c|c|}
\hline
t & f_t & l_1^t & l_2^t & l_3^t & l_4^t\\
\hline
1 & \text{comedy} & 0.1 & 0.8 & 0.3 & 0.8\\
\hline
2 & \text{action} & 0.7 & 0.1 & 0.9 & 0.3\\
\hline
3 & \text{comedy} & 0.2 & 0.7 & 0.4 & 0.9\\
\hline
4 & \text{action} & 0.8 & 0.2 & 0.9 & 0.2\\
\hline
5 & \text{action} & 0.9 & 0.2 & 0.8 & 0.4\\
\hline
\end{array}
\]

**Remark**: This is a partial information setting and the losses for all actions will not be available. Specifically, the algorithm will have access only to the loss corresponding to the arm it picks in any given round. So think of yourself as an omniscient observer who has access to both the algorithm and the environment. This question is to help you get a sense of what we mean by a policy and what the best policy is in a given situation.

Find the loss suffered by the policy \(\text{comedy}:2,\text{action}:1\) at the end of five rounds. Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 3.89,3.91

**Your selected option IDs:** 3

## Question 3 (mcq)

Which of the following is the best policy over the five rounds? That is, find the policy with the least cumulative loss over the five rounds.

- **0.** \(\text{comedy}:1,\text{action}:1\)
- **1.** \(\text{comedy}:1,\text{action}:2\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\text{comedy}:2,\text{action}:1\)
- **3.** \(\text{comedy}:3,\text{action}:3\)
- **4.** \(\text{comedy}:4,\text{action}:1\)

## Question 4 (short_answer)

What is the cumulative loss suffered by the best policy
over the five rounds? Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 0.79,0.81

**Your selected option IDs:** 1

## Question 5 (short_answer)

If the movies chosen by an algorithm over five rounds are \(1,3,2,4,2\), find the regret of this algorithm over the five rounds. Enter your answer correct to one decimal place.

**Expected answer / accepted response:** 1.29,1.31

**Your selected option IDs:** 1

## Question 6 (mcq)

**Shared question context**

This is a continuation of the previous setup, but with a different loss matrix. We will now run CMAB-EXP-3. Assume that the movies sampled over the five rounds are \(1,4,3,2,3\). The table of losses and the contexts are given below. The remark concerning the partial information setting is applicable here as well. However, we will proceed.

[image]

We will use the following convention: \(w^t\) refers to the weight vector at the beginning of round-\(t\) for the context corresponding to that round. For example, \(w^1,w^3\) are the weight vectors corresponding to the first two time steps in the comedy context and \(w^2,w^4,w^5\) are the weight vectors corresponding to the first three time steps in the action context.

Set \(w^1=(1,1,1,1)\), \(w^2=(1,1,1,1)\), and \(\eta=\ln 2\) for both contexts. For each context, use the following EXP3 probability, estimated-loss, and weight-update rules. If a context that appeared at time \(t\) next appears at \(t + k\), then:

\[
\begin{aligned}
p_i^t &= \frac{w_i^t}{\displaystyle\sum_{j=1}^{d}w_j^t},\\[10pt]
\hat{l}_i^t &=
\begin{cases}
\displaystyle\frac{l_i^t}{p_i^t}, & \text{if arm }i\text{ is selected},\\[6pt]
0, & \text{otherwise},
\end{cases}\\[12pt]
w_i^{t+k} &= w_i^t\cdot e^{-\eta\hat{l}_i^t}.
\end{aligned}
\]

What is \(w_1^3\)?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{3}{4}\)
- **3.** \(1\)

## Question 7 (mcq)

What is the probability of choosing movie \(3\) in the third round?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{2}{7}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{1}{3}\)
- **3.** \(\cfrac{1}{2}\)

## Question 8 (mcq)

What is \(w_4^4\)?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{3}{4}\)
- **3.** \(1\)

## Question 9 (mcq)

What is the fake loss vector \(\hat{l}^5\)?

- **0.** \((0,0,\cfrac{2}{3},0)\)
- **1.** \((0,0,\cfrac{1}{3},0)\)
- **2.** \((0,0,2,0)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \((0,0,3,0)\)

## Question 10 (short_answer)

If \(\pi^{*}:\{\text{comedy}, \text{action}\} \rightarrow\{1, 2, 3, 4\}\) is the best policy over the five rounds, find \(\pi^{*}(\text{comedy}) + \pi^{*}(\text{action})\).

**Expected answer / accepted response:** 3

**Your selected option IDs:** 2

## Question 11 (mcq)

What is the regret of CMAB-EXP-3 at the end of five rounds?

- **0.** \(\cfrac{5}{42}\)
- **1.** \(\cfrac{19}{42}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{9}{7}\)
- **3.** \(\cfrac{73}{42}\)

## Question 12 (mcq)

**Shared question context**

Consider a multi-armed bandits problem with \(d=4\) arms and \(N=3\) experts. Each expert provides a probability distribution over the four arms. The advice distributions are fixed across all rounds and are given below.

[image]

We will run EXP3-Naive, treating the experts as meta-arms. In each round, the algorithm first samples an expert and then samples an arm according to the advice distribution of the chosen expert. The loss vectors over five rounds are given below.

[image]

**Remark:** This is a partial information setting. In each round, the algorithm observes only the loss of the sampled arm, not the entire loss vector. The complete loss table is provided so that you can identify the best expert in hindsight and calculate the regret.

Let \(q_j^t\) denote the probability of selecting expert \(j\) in round \(t\), and let \(a_{j,i}^t\) denote the probability assigned to arm \(i\) by expert \(j\).

The algorithm first samples \(e_t\sim q^t\) and then samples \(i_t\sim a_{e_t}^t\).

Use the following EXP3-Naive updates:

\[
\begin{aligned}
q_j^t &= \cfrac{w_j^t}{\displaystyle\sum_{k=1}^{N}w_k^t},
\\[12pt]
\hat y_j^t &= \cfrac{l_{i_t}^t}{q_{e_t}^t} \cdot \mathbb{I}(e_t=j),
\\[12pt]
w_j^{t+1} &= w_j^t e^{-\eta\hat y_j^t}.
\end{aligned}
\]

Set \(w^1=(1,1,1)\) and \(\eta=\ln 2\).

Assume that the experts sampled over the five rounds are \(1,3,2,1,3\), and the corresponding arms sampled are \(1,4,2,2,3\).

For regret, compare the algorithm's realized cumulative loss with the cumulative expected loss of the best fixed expert in hindsight.

What is \(w_1^2\)?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{3}{4}\)
- **3.** \(1\)

## Question 13 (mcq)

What is the probability \(q_2^3\) of selecting expert 2 in round 3?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{3}\)
- **2.** \(\cfrac{1}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\cfrac{2}{3}\)

## Question 14 (mcq)

What is the marginal probability of sampling arm 2 in round 3?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{3}{8}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{1}{2}\)
- **3.** \(\cfrac{3}{4}\)

## Question 15 (mcq)

What is the fake loss vector \(\hat y^3\)?

- **0.** \((0,\cfrac{1}{2},0)\)
- **1.** \((0,1,0)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0,\cfrac{4}{3},0)\)
- **3.** \((1,1,0)\)

## Question 16 (mcq)

What is \(w_2^4\)?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{3}{4}\)
- **3.** \(1\)

## Question 17 (mcq)

What is \(w_1^5\)?

- **0.** \(\cfrac{1}{4}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\cfrac{1}{2}\)
- **2.** \(\cfrac{3}{4}\)
- **3.** \(1\)

## Question 18 (mcq)

What is the probability \(q_3^5\) of selecting expert 3 in round 5?

- **0.** \(\cfrac{1}{4}\)
- **1.** \(\cfrac{1}{3}\)
- **2.** \(\cfrac{2}{5}\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\cfrac{1}{2}\)

## Question 19 (mcq)

What is the fake loss vector \(\hat y^5\)?

- **0.** \((0,0,1)\)
- **1.** \((0,0,\cfrac{4}{5})\)
- **2.** \((0,0,2)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \((0,0,\cfrac{5}{2})\)

## Question 20 (mcq)

What is \(w_3^6\), the weight of expert 3 after round 5?

- **0.** \(\cfrac{1}{8}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\cfrac{1}{4}\)
- **2.** \(\cfrac{1}{2}\)
- **3.** \(1\)

## Question 21 (mcq)

What is the cumulative loss suffered by the algorithm over five rounds?

- **0.** \(\cfrac{3}{2}\)
- **1.** \(2\)
- **2.** \(\cfrac{71}{30}\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\cfrac{13}{15}\)

## Question 22 (mcq)

Which is the best fixed expert in hindsight over the five rounds?

- **0.** Expert-1
- **1.** Expert-2
- **2.** Expert-3  (**CORRECT**; **YOUR SELECTION**)

## Question 23 (mcq)

What is the cumulative expected loss of the best fixed expert?

- **0.** \(\cfrac{3}{2}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\cfrac{51}{20}\)
- **2.** \(\cfrac{71}{30}\)
- **3.** \(\cfrac{77}{24}\)

## Question 24 (mcq)

What is the realized regret of EXP3-Naive over the five rounds, relative to the best fixed expert?

- **0.** \(\cfrac{1}{2}\)
- **1.** \(\cfrac{13}{15}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{3}{2}\)
- **3.** \(\cfrac{71}{30}\)

---

# Week-9 | Graded Assignment-9

Recorded score: **95** | Submitted: **Yes**

## Question 1 (mcq)

State whether the following statement is true or false.

For any stochastic bandit instance, the sub-optimality gap of every arm satisfies \(\Delta_i=\mu_i-\mu_{i}^*\geq 0\), where \(i^*\) is the optimal arm.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 2 (mcq)

Consider a \(d\)-armed stochastic bandit run for \(T\) rounds by an algorithm \(\mathcal{A}\), and let \(i^*=\arg\min\limits_i \mu_i\)denote the optimal arm, where \(\mu_i\) is the mean of arm \(i\). Let \(n_T(i)\) denote the number of times arm \(i\) is played, and let \(\Delta_i=\mu_i-\mu_{i^*}\). Which of the following is/are correct?

- **0.** \(\sum\limits_{i=1}^{d} n_T(i)=T\) always.  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(R_T(\mathcal{A})=\sum\limits_{i=1}^{d}\Delta_i\,E[n_T(i)]\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(E[n_T(i^*)]=0\) for every algorithm.
- **3.** \(\Delta_{i^*}=0\)  (**CORRECT**; **YOUR SELECTION**)

## Question 3 (short_answer)

A 2-armed stochastic bandit has mean losses \(\mu_1=0.2\) and \(\mu_2=0.6\). A strategy \(\mathcal{A}\) ignores all feedback and simply alternates: it plays Arm 1 on every even round and Arm 2 on every odd round. Compute the regret \(R_T(\mathcal{A})\) after \(T = 20\) rounds.

**Expected answer / accepted response:** 4

**Your selected option IDs:** 0, 1, 3

## Question 4 (mcq)

**Shared question context**

A 3-armed stochastic bandit has mean losses \(\mu_1=0.2\), \(\mu_2=0.55, \mu_3=0.8.\) An algorithm \(\mathcal{A}\) is run for \(T=4\) rounds. In each round \(t\), the algorithm plays arm \(i\) with probability \(p_i^t\), independently across rounds, as given below.

\[\begin{array}{|c|c|c|c|}
\hline
t & p_1^t & p_2^t & p_3^t\\
\hline
1 & 0.5 & 0.3 & 0.2\\
\hline
2 & 0.6 & 0.3 & 0.1\\
\hline
3 & 0.7 & 0.2 & 0.1\\
\hline
4 & 0.8 & 0.1 & 0.1\\
\hline
\end{array}\]

Which is the optimal arm?

- **0.** Arm 1  (**CORRECT**; **YOUR SELECTION**)
- **1.** Arm 2
- **2.** Arm 3

## Question 5 (mcq)

Compute the sub-optimality gaps \((\Delta_1,\Delta_2,\Delta_3)\).

- **0.** \((0,-0.35,-0.6)\)
- **1.** \((0,0.35,0.6)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \((0.6,0.35,0)\)
- **3.** \((0.2,0.55,0.8)\)

## Question 6 (short_answer)

Find the expected regret \(R_T(\mathcal{A})\). Enter the answer correct to three decimal places.

**Expected answer / accepted response:** 0.613,0.617

**Your selected option IDs:** 1

## Question 7 (short_answer)

Suppose you repeatedly play a \(4\)-armed stochastic bandit for \(T=500\) rounds using the pure exploration strategy. The sub-optimality gaps of the four arms are given to be: \(\Delta_1=0\), \(\Delta_2=0.2\), \(\Delta_3=0.5\), \(\Delta_4=0.8\). Compute the regret \(R_T(\mathcal{A})\). Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 187.4,187.6

**Your selected option IDs:** 1

## Question 8 (mcq)

**Shared question context**

Consider a 2-arm stochastic bandit played using pure-exploitation, with \(\mu_1=0.25\) and \(\mu_2=0.65\) (loss convention). Each arm's loss follows a Bernoulli distribution with \(P(\text{Arm }i=1)=\mu_i\). The algorithm plays each arm once, then commits forever to whichever arm showed the smaller observed loss, breaking ties in favor of Arm 1.

Which arm is the sub-optimal arm?

- **0.** Arm 1
- **1.** Arm 2  (**CORRECT**; **YOUR SELECTION**)

## Question 9 (short_answer)

What is the probability of Arm 1 showing a loss of 1 in round 1?

**Expected answer / accepted response:** 0.25

**Your selected option IDs:** 1

## Question 10 (short_answer)

What is the probability of Arm 2 showing a loss of 0 in round 2?

**Expected answer / accepted response:** 0.35

**Your selected option IDs:** 1

## Question 11 (short_answer)

What is the probability of the event \(\{1,0\}\), i.e., Arm 1 shows a loss of 1 and Arm 2 shows a loss of 0? Enter the answer correct to four decimal places.

**Expected answer / accepted response:** 0.0873,0.0877

**Your selected option IDs:** 1

## Question 12 (mcq)

If this event occurs, which arm does pure-exploitation commit to for all the remaining rounds?

- **0.** Arm 1
- **1.** Arm 2  (**CORRECT**; **YOUR SELECTION**)

## Question 13 (short_answer)

If the algorithm is run for 52 rounds, then compute the lower bound on the regret contributed by the observed event \(\{1, 0\}\). Enter the answer correct to two decimal places.

**Expected answer / accepted response:** 1.74,1.76

**Your selected option IDs:** 1

## Question 14 (mcq)

In the Explore-then-Commit (ETC) algorithm, each arm is played \(T_0/d\) times during the exploration phase before the algorithm commits. For what value of the exploration budget \(T_0\) does ETC reduce exactly to the pure-exploitation  strategy?

- **0.** \(T_0=1\)
- **1.** \(T_0=d\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(T_0=T\)
- **3.** \(T_0=d^2\)

## Question 15 (short_answer)

**Shared question context**

Consider a 3-armed stochastic bandit (\(d=3\)) played using Explore-then-Commit with exploration budget \(T_0=6\). Arms are played in the order \(\text{Arm}\, 1 \xrightarrow{} \text{Arm}\, 2 \xrightarrow{} \text{Arm}\, 3 \xrightarrow{} \text{Arm}\, 1\xrightarrow{} \text{Arm}\, 2\xrightarrow{} \text{Arm}\, 3\), followed by commitment to the empirically best arm for the remaining rounds. The algorithm is run for \(T=10\) rounds. The arm played at each round, \(i_t\), and their corresponding losses  \(l_{i_t}^t\) observed by the algorithm is given in the following table:

\[\begin{array}{|c|c|c|}
\hline
t & i_t & (l_1^t,\ l_2^t,\ l_3^t)\\
\hline
1 & 1 & (4,\ 2,\ 1)\\
\hline
2 & 2 & (3,\ 3,\ 1)\\
\hline
3 & 3 & (5,\ 4,\ 2)\\
\hline
4 & 1 & (4,\ 2,\ 1)\\
\hline
5 & 2 & (3,\ 3,\ 2)\\
\hline
6 & 3 & (5,\ 4,\ 1)\\
\hline
7 & i_7 & (4,\ 2,\ 1)\\
\hline
8 & i_8 & (3,\ 3,\ 2)\\
\hline
9 & i_9 & (5,\ 4,\ 1)\\
\hline
10 & i_{10} & (4,\ 2,\ 2)\\
\hline
\end{array}\]

How many times is each arm played during the exploration phase?

**Expected answer / accepted response:** 2

**Your selected option IDs:** 1

## Question 16 (short_answer)

What is the total loss suffered over the ten rounds by a player who always plays Arm \(1\)?

**Expected answer / accepted response:** 40

**Your selected option IDs:** 1

## Question 17 (mcq)

Compute the empirical means \((\hat\mu_1,\hat\mu_2,\hat\mu_3)\) at the end of the exploration phase (\(T_0=6\)).

- **0.** \((4,\ 3,\ 2)\)
- **1.** \((4,\ 3,\ 1)\)
- **2.** \((4,\ 3,\ 1.5)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \((8,\ 6,\ 3)\)

## Question 18 (mcq)

Which arm does the algorithm commit to for rounds \(7 - 10\)?

- **0.** Arm \(1\)
- **1.** Arm \(2\)
- **2.** Arm \(3\)  (**CORRECT**; **YOUR SELECTION**)

## Question 19 (short_answer)

Suppose that the true mean losses are \(\mu_1=0.8,\mu_2=0.6,\mu_3=0.2\). Find \(\Delta=\min_i\Delta_i\), where \(\Delta_i\) is the sub-optimal gap for arm \(i\). Enter the answer correct to one decimal place.

**Expected answer / accepted response:** 0.4

**Your selected option IDs:** 2

## Question 20 (short_answer)

Suppose that the bandit is run over a horizon \(T = 1000\), then compute the optimal exploration budget \(T_0^{*}\). Round your answer to the nearest integer.

**Expected answer / accepted response:** 190

**Your selected option IDs:** 2

## Question 21 (mcq)

What is the probability of choosing Arm 1 at the end of exploration round?

- **0.** \(1.12\times10^{-5}\)
- **1.** \(1.26\times10^{-2}\)
- **2.** \(2.51\times10^{-10}\)  (**YOUR SELECTION**)
- **3.** \(2.24\times10^{-5}\)  (**CORRECT**)

---

# Week-10 | Graded Assignment-10

Recorded score: **100** | Submitted: **Yes**

## Question 1 (mcq)

**Shared question context**

Consider a game between two players, Player-1 and Player-2. Both players know the loss function \(L(x_1,x_2)\). Player-1 seeks to minimize the loss and controls only \(x_1\). Player-2 seeks to maximize the loss and controls only \(x_2\). Each player can choose any value for their variable. In each scenario, there are two moves, one by each player.

\(\textbf{Scenario-1.}\) Player-1 chooses \(x_1^{(1)}\) first. Player-2 observes this choice and responds by choosing \(x_2^{(1)}\).

\(\textbf{Scenario-2.}\) Player-2 chooses \(x_2^{(2)}\) first. Player-1 observes this choice and responds by choosing \(x_1^{(2)}\).

The superscript denotes the scenario index. Let \(x^{*(1)}=(x_1^{*(1)},x_2^{*(1)})\) and \(x^{*(2)}=(x_1^{*(2)},x_2^{*(2)})\) denote the optimal choices in the two scenarios. Assume these choices exist. Each player acts in their own best interest and knows that the other player does the same.

Which of the following is the optimization problem that corresponds to Scenario-1?

- **0.** \(\displaystyle \max_{x_1}\min_{x_2}L(x_1,x_2)\)
- **1.** \(\displaystyle \max_{x_2}\min_{x_1}L(x_1,x_2)\)
- **2.** \(\displaystyle \min_{x_1}\max_{x_2}L(x_1,x_2)\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\displaystyle \min_{x_2}\max_{x_1}L(x_1,x_2)\)

## Question 2 (mcq)

Which of the following is the optimization problem that corresponds to Scenario-2?

- **0.** \(\displaystyle \max_{x_1}\min_{x_2}L(x_1,x_2)\)
- **1.** \(\displaystyle \max_{x_2}\min_{x_1}L(x_1,x_2)\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\displaystyle \min_{x_1}\max_{x_2}L(x_1,x_2)\)
- **3.** \(\displaystyle \min_{x_2}\max_{x_1}L(x_1,x_2)\)

## Question 3 (mcq)

Is the following equality always true?

\[
L\left(x_1^{*(1)},x_2^{*(1)}\right)=L\left(x_1^{*(2)},x_2^{*(2)}\right)
\]

- **0.** Yes, it is always true.
- **1.** No, it is not always true.  (**CORRECT**; **YOUR SELECTION**)

## Question 4 (mcq)

Which of the following relations is guaranteed to hold under the stated assumptions?

- **0.** \(\displaystyle \min_{x_1}\max_{x_2}L(x_1,x_2)=\max_{x_2}\min_{x_1}L(x_1,x_2)\)
- **1.** \(\displaystyle \min_{x_1}\max_{x_2}L(x_1,x_2)\leqslant\max_{x_2}\min_{x_1}L(x_1,x_2)\)
- **2.** \(\displaystyle \min_{x_1}\max_{x_2}L(x_1,x_2)\geqslant\max_{x_2}\min_{x_1}L(x_1,x_2)\)  (**CORRECT**; **YOUR SELECTION**)

## Question 5 (mcq)

Which of the following is true regarding the order of play?

- **0.** Playing first could be a disadvantage for either player.  (**CORRECT**; **YOUR SELECTION**)
- **1.** Playing first could be an advantage for either player.
- **2.** The order of play doesn't affect the outcome for either of the players.

## Question 6 (mcq)

Which of the following statements about the optimal choices in the two scenarios are true? Select all that apply.

- **0.** In Scenario-1, \(x_1^{*(1)}\) is played first and \(x_2^{*(1)}\) is computed using the value of \(x_1^{*(1)}\).  (**CORRECT**; **YOUR SELECTION**)
- **1.** In Scenario-2, \(x_2^{*(2)}\) is played first and \(x_1^{*(2)}\) is computed using the value of \(x_2^{*(2)}\).  (**CORRECT**; **YOUR SELECTION**)
- **2.** In Scenario-1, \(x_1^{*(1)}\) is played first and \(x_2^{*(1)}\) can always be computed independently of the value of \(x_1^{*(1)}\).
- **3.** In Scenario-1, \(x_2^{*(1)}\) is played first and \(x_1^{*(1)}\) is computed using the value of \(x_2^{*(1)}\).

## Question 7 (mcq)

Which of the following connections to the stochastic bandit setup and the explore-then-commit (ETC) algorithm are appropriate? Select all that apply.

- **0.** Player-1 corresponds to the adversary who chooses the gap \(\Delta\), and Player-2 corresponds to the algorithm that chooses the exploration budget \(T_0\).
- **1.** Player-2 corresponds to the adversary who chooses the gap \(\Delta\), and Player-1 corresponds to the algorithm that chooses the exploration budget \(T_0\).  (**CORRECT**; **YOUR SELECTION**)
- **2.** With the right choice of players, Scenario-1 leads to the gap-independent bound for the regret of ETC.  (**CORRECT**; **YOUR SELECTION**)
- **3.** With the right choice of players, Scenario-1 leads to the gap-dependent bound for the regret of ETC in the worst case.
- **4.** With the right choice of players, Scenario-2 leads to the gap-dependent bound for the regret of ETC in the worst case.  (**CORRECT**; **YOUR SELECTION**)

## Question 8 (mcq)

In the \(\displaystyle \epsilon \)-greedy algorithm, recall that in round-\(\displaystyle t\), with probability \(\displaystyle 1-\epsilon _{t}\), the algorithm pulls the greedy arm. With probability \(\displaystyle \epsilon _{t}\), it picks an arm uniformly at random from all \(\displaystyle d\) arms, including the greedy arm. What is the overall probability of pulling the greedy arm in this round?

- **0.** \(\displaystyle \epsilon _{t}\)
- **1.** \(\displaystyle 1-\epsilon _{t}\)
- **2.** \(\displaystyle \frac{\epsilon _{t}}{d} +( 1-\epsilon _{t})\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(\displaystyle \frac{\epsilon _{t}}{d}\)

## Question 9 (short_answer)

**Shared question context**

Consider a stochastic bandit problem with five arms indexed by \(\{1,2,3,4,5\}\). The loss returned by arm \(i\) is sampled from \(\mathcal{N}(i,1)\), the Gaussian distribution with mean \(\mu_i = i\) and variance \(1\).

Run the \(\epsilon\)-greedy algorithm for \(T=1{,}000{,}000\) rounds. Pull each arm once during the first five rounds. In each of the remaining \(T-5\) rounds, choose uniformly from all five arms with probability \(\epsilon=0.1\). Otherwise, choose an arm with the smallest empirical mean loss.

The per-round regret is \(R_T(\mathcal{A})/T\). The number of times the best arm is pulled is

\[
\sum_{t=1}^{T}\mathbb{I}\left[i_t=i^*\right],\qquad i^*=\arg\min_{i\in\{1,2,3,4,5\}}\mu_i,
\]

where \(i_t\) is the index of the arm pulled in round \(t\).

What is \(\Delta_3\)? Recall that \(\Delta_i=\mu_i-\mu_{i^*}\).

**Expected answer / accepted response:** 2

**Your selected option IDs:** 2

## Question 10 (short_answer)

What is the average loss over the \(T\) rounds? Compute

\[
\cfrac{1}{T}\sum_{t=1}^{T}l_{i_t}^{t}.
\]

Enter your answer to one decimal place.

**Expected answer / accepted response:** 1.18,1.22

**Your selected option IDs:** 2

## Question 11 (short_answer)

What is the estimated per-round regret? Enter your answer to one decimal place.

**Expected answer / accepted response:** 0.18,0.22

**Your selected option IDs:** 2

## Question 12 (mcq)

In approximately what percentage of the \(T\) rounds is the best arm pulled?

- **0.** \(10\%\)
- **1.** \(90\%\)
- **2.** \(91\%\)
- **3.** \(92\%\)  (**CORRECT**; **YOUR SELECTION**)

## Question 13 (mcq)

Run the experiment again with \(\epsilon=0.01\) after the same five initial pulls. What do you observe? Select all that apply.

- **0.** There is no change in the average loss or the per-round regret compared with the \(\epsilon=0.1\) experiment.
- **1.** The per-round regret is approximately \(0.02\).  (**CORRECT**; **YOUR SELECTION**)
- **2.** The per-round regret is equal to zero.
- **3.** The best arm is chosen in roughly \(99.2\%\) of the rounds.  (**CORRECT**; **YOUR SELECTION**)

---

# Week-11 | Practice Assignment

Recorded score: **78** | Submitted: **Yes**

## Question 1 (mcq)

In the \(\epsilon\)-greedy algorithm, the arm with the highest empirical mean reward can also be selected during exploration.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 2 (mcq)

In the \(\epsilon\)-greedy algorithm with uniform exploration and a fixed \(\epsilon>0\), the probability of selecting a suboptimal arm eventually becomes zero as the number of rounds increases.

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

## Question 3 (mcq)

In the Successive Elimination algorithm, an arm is eliminated as soon as its empirical mean reward becomes smaller than the empirical mean reward of another arm.

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)

## Question 4 (mcq)

In the standard Successive Elimination algorithm, once an arm is eliminated, it will not be considered for selection in subsequent rounds.

- **0.** True  (**CORRECT**)
- **1.** False  (**YOUR SELECTION**)

## Question 5 (mcq)

In the UCB algorithm, if two arms have the same empirical mean reward but have been selected a different number of times, the algorithm assigns a higher UCB value to the arm that has been selected fewer times.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 6 (mcq)

If a multi-armed bandit algorithm has an expected cumulative regret bound of \(O(\log T)\), then its expected average regret converges to zero as \(T\rightarrow\infty\).

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 7 (mcq)

In a stochastic multi-armed bandit problem with at least two arms and a unique optimal arm, the \(\epsilon\)-greedy algorithm with uniform exploration and a fixed \(\epsilon>0\) achieves sublinear expected cumulative regret.

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

## Question 8 (mcq)

**Shared question context**

Consider a stochastic multi-armed bandit problem with four arms. After 20 rounds, the following information is available:

\[
\begin{array}{ccc}
\textbf{Arm} & \textbf{Number of selections} & \textbf{Cumulative reward}\\
\hline
A_1 & 5 & 3\\
A_2 & 5 & 4\\
A_3 & 5 & 2\\
A_4 & 5 & 1
\end{array}
\]

Suppose the learner uses the \(\epsilon\)-greedy algorithm with \(\epsilon=0.2\). During exploration, the learner selects an arm uniformly at random from all four arms. During exploitation, the learner selects the arm with the highest empirical mean reward.

What is the probability that the learner selects arm \(A_2\) in the next round?

- **0.** 0.80
- **1.** 0.85  (**CORRECT**; **YOUR SELECTION**)
- **2.** 0.20
- **3.** 0.05

## Question 9 (mcq)

Suppose arm \(A_1\) is selected in the next round and the learner receives a reward of \(1\). What is the updated empirical mean reward of arm \(A_1\)? Round your answer to three decimal places.

- **0.** 0.600
- **1.** 0.800
- **2.** 0.667  (**CORRECT**; **YOUR SELECTION**)
- **3.** 0.750

## Question 10 (mcq)

**Shared question context**

Consider a stochastic multi-armed bandit problem with four arms. At the end of a particular phase of the Successive Elimination algorithm, the empirical mean rewards are as follows:

\[
\begin{array}{cc}
\textbf{Arm} & \textbf{Empirical mean reward}\\
\hline
A_1 & 0.80\\
A_2 & 0.65\\
A_3 & 0.55\\
A_4 & 0.30
\end{array}
\]

The confidence radius for each arm is \(c=0.10\).

The upper and lower confidence bounds for arm \(i\) are given by

\[
UCB_i=\hat{\mu}_i+c
\]

and

\[
LCB_i=\hat{\mu}_i-c.
\]

An arm is eliminated if its upper confidence bound is strictly smaller than the maximum lower confidence bound among the active arms.

Which of the following arms will be eliminated at the end of this phase?

- **0.** \(A_4\) only
- **1.** \(A_3\) and \(A_4\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(A_2\), \(A_3\) and \(A_4\)
- **3.** None of the arms

## Question 11 (mcq)

Suppose the confidence radius decreases to \(0.05\) in the next phase, while the empirical mean rewards of the remaining arms remain unchanged. Which of the following represents the set of active arms after elimination in this phase?

- **0.** \(\{A_1\}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\{A_1,A_2\}\)
- **2.** \(\{A_2\}\)
- **3.** \(\{A_1,A_2,A_3,A_4\}\)

## Question 12 (mcq)

Consider a stochastic multi-armed bandit problem with three arms. After 20 rounds, the following information is available:

\[
\begin{array}{ccc}
\textbf{Arm} & \textbf{Number of selections } (N_i) & \textbf{Empirical mean } (\hat{\mu}_i)\\
\hline
A_1 & 10 & 0.80\\
A_2 & 8 & 0.75\\
A_3 & 2 & 0.50
\end{array}
\]

The learner uses the UCB algorithm with the following upper confidence bound:

\[
UCB_i(t)=\hat{\mu}_i+
\sqrt{\frac{2\ln t}{N_i}}.
\]

Using \(t=20\) and \(\ln(20)\approx 3\), which arm will be selected in the next round?

- **0.** \(A_1\)
- **1.** \(A_2\)
- **2.** \(A_3\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** All arms are equally likely to be selected.

## Question 13 (mcq)

Consider a stochastic multi-armed bandit problem with four arms having the following true mean rewards. After 100 rounds, the number of times each arm has been selected is given below.

\[
\begin{array}{ccc}
\textbf{Arm} & \textbf{True mean reward } (\mu_i) & \textbf{Number of selections } (N_i)\\
\hline
A_1 & 0.8 & 50\\
A_2 & 0.6 & 25\\
A_3 & 0.4 & 15\\
A_4 & 0.2 & 10
\end{array}
\]

Calculate the cumulative pseudo-regret associated with the given selection counts.

- **0.** \(12\)
- **1.** \(15\)
- **2.** \(17\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(20\)

## Question 14 (mcq)

Consider a stochastic multi-armed bandit problem with three arms having true mean rewards

\[
\mu_1=0.8,\qquad
\mu_2=0.6,\qquad
\mu_3=0.7.
\]

Suppose the gap-dependent expected regret bound for the Successive Elimination algorithm is

\[
R_T=O\left(
\sum_{i:\Delta_i>0}
\frac{\log T}{\Delta_i}
\right),
\]

where \(\Delta_i=\mu^*-\mu_i\) and \(\mu^*=\max_i\mu_i\).

Find the value of

\[
\sum_{i:\Delta_i>0}\frac{1}{\Delta_i}.
\]

- **0.** \(5\)
- **1.** \(10\)
- **2.** \(15\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(20\)

## Question 15 (mcq)

Consider a stochastic multi-armed bandit problem with three arms. The true mean rewards are

\[
\mu_1=0.9,\qquad
\mu_2=0.7,\qquad
\mu_3=0.8.
\]

Suppose the expected number of selections of a suboptimal arm under the UCB algorithm is bounded by

\[
\mathbb{E}[N_i(T)]
\leq
\frac{8\ln T}{\Delta_i^2}+4,
\]

where \(\Delta_i=\mu^*-\mu_i\) and \(T>1\).

Which of the following statements is/are correct? Select all that apply.

- **0.** The upper bound on the expected number of selections of \(A_3\) is greater than that of \(A_2\).  (**CORRECT**; **YOUR SELECTION**)
- **1.** The expected cumulative regret is upper bounded by \(120\ln T+1.2\).  (**CORRECT**)
- **2.** The expected cumulative regret grows at most logarithmically with \(T\).  (**CORRECT**; **YOUR SELECTION**)
- **3.** The upper bound on the expected number of selections of a suboptimal arm decreases as its reward gap decreases.

---

# Week-12 | Practice Assignment

Recorded score: **96** | Submitted: **Yes**

## Question 1 (mcq)

In Bayesian estimation, an unknown parameter is represented by a probability distribution that is updated after observing data.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 2 (mcq)

If a prior distribution is conjugate to a likelihood function, the prior and posterior distributions must have identical parameter values.

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)

## Question 3 (mcq)

In a stochastic multi-armed bandit problem, Thompson Sampling always selects the arm having the highest posterior mean reward.

- **0.** True  (**YOUR SELECTION**)
- **1.** False  (**CORRECT**)

## Question 4 (mcq)

In the disjoint Lin-UCB algorithm, where each arm has its own parameter vector, only the matrix and reward vector corresponding to the selected arm are updated after observing a reward.

- **0.** True  (**CORRECT**; **YOUR SELECTION**)
- **1.** False

## Question 5 (mcq)

If two arms have been selected an equal number of times, their exploration bonuses in Lin-UCB must be equal for every context vector.

- **0.** True
- **1.** False  (**CORRECT**; **YOUR SELECTION**)

## Question 6 (mcq)

Suppose observations \(X_1,X_2,\ldots,X_n\) are independently drawn from a Bernoulli distribution with an unknown parameter \(\theta\). Let

\[
\sum_{j=1}^{n}X_j=s.
\]

Which of the following represents the likelihood function of \(\theta\)?

- **0.** \(\theta^n(1-\theta)^s\)
- **1.** \(\theta^s(1-\theta)^{n-s}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\theta^{n-s}(1-\theta)^s\)
- **3.** \(\theta^s(1-\theta)^n\)

## Question 7 (mcq)

Consider a stochastic multi-armed bandit problem with three Bernoulli arms. Their current posterior distributions are

\[
\begin{aligned}
\theta_1\mid D
&\sim\operatorname{Beta}(8,2),\\
\theta_2\mid D
&\sim\operatorname{Beta}(4,4),\\
\theta_3\mid D
&\sim\operatorname{Beta}(3,7).
\end{aligned}
\]

At a particular round, Thompson Sampling independently generates the following samples:

\[
\widetilde{\theta}_1=0.65,\qquad
\widetilde{\theta}_2=0.72,\qquad
\widetilde{\theta}_3=0.40.
\]

Which arm will be selected?

- **0.** Arm 1
- **1.** Arm 2  (**CORRECT**; **YOUR SELECTION**)
- **2.** Arm 3
- **3.** The arm cannot be determined without calculating the posterior means.

## Question 8 (mcq)

Consider a stochastic contextual multi-armed bandit problem with expected reward

\[
\mathbb{E}[r_t\mid x_{t,i},I_t=i]
=x_{t,i}^{T}\theta_i,
\]

where \(x_{t,i}\) is the observed context vector for arm \(i\), \(\theta_i\) is its unknown parameter vector, and \(I_t\) denotes the arm selected at round \(t\).

Suppose the posterior distribution of \(\theta_i\) is

\[
\theta_i\mid D_t
\sim\mathcal{N}(\mu_i,\Sigma_i),
\]

where \(D_t\) denotes the history available before round \(t\).

Which of the following correctly describes the arm-selection procedure in contextual Thompson Sampling?

- **0.** Select the arm with the largest posterior variance.
- **1.** Select the arm with the largest \(x_{t,i}^{T}\mu_i\).
- **2.** Sample \(\widetilde{\theta}_i\) from the posterior distribution of each arm and select \(I_t=\arg\max_i
x_{t,i}^{T}\widetilde{\theta}_i.\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** Select an arm uniformly at random, irrespective of the observed context.

## Question 9 (mcq)

In the disjoint Lin-UCB algorithm, the score corresponding to arm \(i\) is calculated as

\[
p_{t,i}
=
x_{t,i}^{T}\widehat{\theta}_i
+
\beta\sqrt{x_{t,i}^{T}A_i^{-1}x_{t,i}},
\]

where

\[
\widehat{\theta}_i=A_i^{-1}b_i.
\]

Which term represents the exploration bonus?

- **0.** \(x_{t,i}^{T}\widehat{\theta}_i\)
- **1.** \(A_i^{-1}b_i\)
- **2.** \(\beta\sqrt{x_{t,i}^{T}A_i^{-1}x_{t,i}}\)  (**CORRECT**; **YOUR SELECTION**)
- **3.** \(x_{t,i}^{T}A_ix_{t,i}\)

## Question 10 (mcq)

**Shared question context**

Consider a Bernoulli arm with an unknown success probability \(\theta\). The prior distribution is

\[
\theta\sim\operatorname{Beta}(2,3).
\]

The arm is selected 10 times, and the following rewards are observed:

\[
1,0,1,1,0,1,0,1,1,0.
\]

Answer the following:

Determine the posterior distribution of \(\theta\).

- **0.** \(\theta\ |\ D = \text{Beta}(8, 7)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\theta\ |\ D = \text{Beta}(7, 8)\)
- **2.** \(\theta\ |\ D = \text{Beta}(5, 4)\)

## Question 11 (short_answer)

Calculate the posterior mean. Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 0.52,0.54

**Your selected option IDs:** 0

## Question 12 (short_answer)

Calculate the MAP estimate of \(\theta\). Enter your answer correct to two decimal places.

**Expected answer / accepted response:** 0.52,0.56

**Your selected option IDs:** 0

## Question 13 (short_answer)

**Shared question context**

Suppose the rewards generated by an arm follow

\[
X_j\mid\theta\sim\mathcal{N}(\theta,1),
\]

independently conditional on \(\theta\), where the mean parameter \(\theta\) is unknown. The prior distribution of \(\theta\) is

\[
\theta\sim\mathcal{N}(0,1).
\]

Two rewards are observed:

\[
X_1=2,\qquad X_2=4.
\]

Determine the posterior mean of \(\theta\).

**Expected answer / accepted response:** 2

**Your selected option IDs:** 0

## Question 14 (mcq)

Determine the posterior variance of \(\theta\).

- **0.** \(\cfrac{2}{3}\)
- **1.** \(\cfrac{1}{3}\)  (**CORRECT**; **YOUR SELECTION**)
- **2.** \(\cfrac{1}{6}\)

## Question 15 (mcq)

Determine the posterior distribution of \(\theta\).

- **0.** \(\theta\ |\ D \sim \mathcal{N}\left(2, \cfrac{1}{3}\right)\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\theta\ |\ D \sim \mathcal{N}\left(2, \cfrac{1}{6}\right)\)
- **2.** \(\theta\ |\ D \sim \mathcal{N}\left(1, \cfrac{1}{3}\right)\)

## Question 16 (short_answer)

Consider a stochastic two-armed Bernoulli bandit problem. The independent posterior distributions of the success probabilities are

\[
\theta_1\sim\operatorname{Beta}(2,1)
\]

and

\[
\theta_2\sim\operatorname{Beta}(1,1).
\]

At each round, Thompson Sampling independently draws

\[
\widetilde{\theta}_1\sim\operatorname{Beta}(2,1),
\qquad
\widetilde{\theta}_2\sim\operatorname{Beta}(1,1),
\]

and selects the arm with the larger sampled value.

Calculate the probability that Arm 1 is selected. Enter your answer correct to two decimal places.

**Useful data**

\[f_{\widetilde{\theta}_1}(x)=2x, 0 < x<1\]

and

\[f_{\widetilde{\theta}_2}(x)=1,0 < x < 1\]

**Expected answer / accepted response:** 0.66,0.68

**Your selected option IDs:** 0

## Question 17 (mcq)

**Shared question context**

Consider a stochastic contextual bandit problem in which the reward corresponding to arm \(i\), when selected, follows the linear Gaussian model
\[
r_t=x_{t,i}^{T}\theta_i+\epsilon_t,
\]
where
\[
\epsilon_t\sim\mathcal{N}(0,1)
\]
independently across rounds.

Assume the prior distribution is
\[
\theta_i\sim\mathcal{N}(0,I_2).
\]

The following observations are obtained after selecting arm \(i\) twice:

\[
\begin{array}{c|c|c}
\textbf{Round}
& \textbf{Context vector } x_{t,i}^{T}
& \textbf{Reward } r_t\\
\hline
1 & (1,0) & 1\\
2 & (1,1) & 2
\end{array}
\]

The posterior distribution is
\[
\theta_i\mid D
\sim\mathcal{N}(\mu_i,\Sigma_i),
\]
where
\[
\Sigma_i=
\left(
I_2+\sum_{t=1}^{2}x_{t,i}x_{t,i}^{T}
\right)^{-1}
\]
and
\[
\mu_i=
\Sigma_i\sum_{t=1}^{2}r_tx_{t,i}.
\]

Answer the following:

Calculate the posterior covariance matrix \(\Sigma_i\).

- **0.** \(\cfrac{1}{5}\begin{bmatrix}2 & -1\\-1 & 3\end{bmatrix}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\cfrac{1}{5}\begin{bmatrix}1 & -1\\-1 & 3\end{bmatrix}\)

## Question 18 (mcq)

Calculate the posterior mean vector \(\mu_i\).

- **0.**   (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\begin{bmatrix}3/5&4/5\end{bmatrix}\)

## Question 19 (short_answer)

For a new context vector
\[
x_{\mathrm{new},i}
=
\begin{pmatrix}
0\\
1
\end{pmatrix},
\]
calculate the posterior mean and variance of the expected reward \(x_{\mathrm{new},i}^{T}\theta_i\).

**Expected answer / accepted response:** 0.6

**Your selected option IDs:** 0

## Question 20 (mcq)

**Shared question context**

Consider a stochastic contextual multi-armed bandit problem with two arms. At the beginning of round \(t\), the Lin-UCB algorithm maintains

\[
A_1=
\begin{pmatrix}
4&0\\
0&1
\end{pmatrix},
\qquad
b_1=
\begin{pmatrix}
3\\
0
\end{pmatrix},
\]

and

\[
A_2=
\begin{pmatrix}
1&0\\
0&2
\end{pmatrix},
\qquad
b_2=
\begin{pmatrix}
0\\
1
\end{pmatrix}.
\]

The context vector for both arms is

\[
x_{t,1}=x_{t,2}=x_t=
\begin{pmatrix}
1\\
0
\end{pmatrix}.
\]

The Lin-UCB score is calculated using

\[
\widehat{\theta}_i=A_i^{-1}b_i
\]

and

\[
p_{t,i}
=
x_t^{T}\widehat{\theta}_i+
\alpha\sqrt{x_t^{T}A_i^{-1}x_t}.
\]

Answer the following:

Calculate \(\widehat{\theta}_1\).

- **0.** \(\begin{bmatrix}0.75\\0\end{bmatrix}\)  (**CORRECT**; **YOUR SELECTION**)
- **1.** \(\begin{bmatrix}0\\0.75\end{bmatrix}\)
- **2.** \(\begin{bmatrix}0.5\\0\end{bmatrix}\)
- **3.** \(\begin{bmatrix}0\\0.5\end{bmatrix}\)

## Question 21 (mcq)

Calculate \(\widehat{\theta}_2\).

- **0.** \(\begin{bmatrix}0.75\\0\end{bmatrix}\)
- **1.** \(\begin{bmatrix}0\\0.75\end{bmatrix}\)
- **2.** \(\begin{bmatrix}0.5\\0\end{bmatrix}\)
- **3.** \(\begin{bmatrix}0\\0.5\end{bmatrix}\)  (**CORRECT**; **YOUR SELECTION**)

## Question 22 (mcq)

Calculate the Lin-UCB scores of both arms when \(\alpha=1\). Which arm is selected?

- **0.** Arm-1  (**CORRECT**; **YOUR SELECTION**)
- **1.** Arm-2

## Question 23 (mcq)

If the exploration parameter is changed to \(\alpha=2\), which arm will be selected instead?

- **0.** Arm-1
- **1.** Arm-2  (**CORRECT**; **YOUR SELECTION**)

## Question 24 (mcq)

In the original case with \(\alpha=1\), suppose the selected arm generates a reward of 1. Calculate the updated statistics using
\[
A_{I_t}\leftarrow A_{I_t}+x_tx_t^T
\]
and
\[
b_{I_t}\leftarrow b_{I_t}+r_tx_t.
\]

- **0.** The updated matrix is \(\begin{bmatrix}5 & 0\\0 & 1\end{bmatrix}\).  (**CORRECT**; **YOUR SELECTION**)
- **1.** The updated matrix is \(\begin{bmatrix}5 & 1\\1 & 1\end{bmatrix}\).
- **2.** The updated reward vector is \(\begin{bmatrix}4\\0\end{bmatrix}\).  (**CORRECT**; **YOUR SELECTION**)
- **3.** The updated reward vector is \(\begin{bmatrix}3\\0\end{bmatrix}\).
