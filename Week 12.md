# Sequential Decision Making — Week 12 Notes (Final Lecture)
**Thompson Sampling (Bayesian Bandits), LinUCB (Linear Contextual Bandits), and a Course Wrap-Up**

> Continuation of Weeks 1–11. Built from lecture transcript Week_12 (two lectures: Thompson sampling, then LinUCB and the course summary).
> Math is GitHub-flavoured LaTeX (`$...$`, `$$...$$`).
> Notation: $d$ arms (or feature dimension in §8–§10), horizon $T$, $\mu_i$ = mean reward of arm $i$, $\theta^*$ = unknown parameter vector, $S_i,F_i$ = number of successes/failures of arm $i$, $\lambda$ = ridge parameter, $\ln$ = natural log. **Reward setting** throughout (best arm = largest mean), as in the UCB lecture.
>
> Items not in the lecture (my derivations, known results, extra checks) are marked **(beyond the lecture)**.

---

## Table of Contents
1. [One-page summary](#1-one-page-summary)
2. [Where we are](#2-where-we-are)
3. [Bayesian estimation: a very quick primer](#3-bayesian-estimation-a-very-quick-primer)
4. [The Beta distribution and conjugacy](#4-the-beta-distribution-and-conjugacy)
5. [Thompson sampling](#5-thompson-sampling)
6. [Stochastic bandits: the whole picture](#6-stochastic-bandits-the-whole-picture)
7. [From UCB to linear bandits: the representation view](#7-from-ucb-to-linear-bandits-the-representation-view)
8. [Arbitrary features: the invertibility problem and ridge regression](#8-arbitrary-features-the-invertibility-problem-and-ridge-regression)
9. [Confidence bound for a linear model (Cauchy–Schwarz) and LinUCB](#9-confidence-bound-for-a-linear-model-cauchyschwarz-and-linucb)
10. [Why LinUCB is powerful](#10-why-linucb-is-powerful)
11. [Course wrap-up: the map of the whole course](#11-course-wrap-up-the-map-of-the-whole-course)
12. [Formula table](#12-formula-table)
13. [Quiz preparation tips](#13-quiz-preparation-tips)
14. [Self-test questions with answers](#14-self-test-questions-with-answers)
15. [Lecture slips / things to double-check](#15-lecture-slips--things-to-double-check)
16. [Runnable verification code](#16-runnable-verification-code)

---

## 1. One-page summary

| Topic | Key facts |
|---|---|
| **Thompson sampling (TS)** | Bayesian/posterior-sampling algorithm for **Bernoulli bandits** (rewards in $\{0,1\}$). Keeps counts $S_i,F_i$ (successes/failures). Each round: sample $\theta_i(t)\sim\mathrm{Beta}(1+S_i,\,1+F_i)$ independently for each arm, **play $\arg\max_i\theta_i(t)$**, update $S_i$ or $F_i$ of the played arm only |
| **Why it works (idea)** | Posterior $\approx$ belief about $\mu_i$. Pretend a **sample** from the posterior is the true mean and play the best-looking arm. **Under-explored arms have wide posteriors**, so they sometimes produce a large sample and get explored; well-explored bad arms almost never win |
| **Bayes** | $p(\theta\mid D)=\dfrac{p(D\mid\theta)\,p(\theta)}{p(D)}$, evidence $p(D)=\int p(D\mid\theta)p(\theta)\,d\theta$ |
| **Conjugacy** | Prior $\mathrm{Beta}(\alpha,\beta)$ + Bernoulli data with $h$ heads, $t$ tails $\Rightarrow$ posterior $\mathrm{Beta}(\alpha+h,\ \beta+t)$. $\mathrm{Beta}(1,1)$ = uniform |
| **TS regret** | Stated, **not proved**: same order as UCB/SE: $O(\sqrt{dT\ln d})$ gap-independent, $O(\sum_i\ln T/\Delta_i)$ gap-dependent; optimal. (Algorithm from the 1930s; optimality proved only in the 2000s) |
| **Stochastic bandit algorithms** | greedy/uniform: linear; ETC, $\varepsilon$-greedy: $T^{2/3}$; **SE, UCB, TS: optimal** (same order; constants differ; try all in practice) |
| **LinUCB idea** | Rewrite UCB with arm $i\leftrightarrow$ basis vector $e_i$, $\theta^*=(\mu_1,\dots,\mu_d)$, $\mu_i=e_i^\top\theta^*$. Define $A_t=\sum_{s<t}x_sx_s^\top$, $b_t=\sum_{s<t}x_sr_s$. Then $\hat\theta_t=A_t^{-1}b_t$ = vector of empirical means and $\mathrm{UCB}_i=x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$ with $x=e_i$ (since $e_i^\top A_t^{-1}e_i=1/n_i(t-1)$) |
| **Generalise** | Let features $x\in\mathbb R^d$ be **arbitrary vectors** (user–item pairs); reward $=x^\top\theta^*+\text{noise}$ (**linear bandit**) |
| **Obstacle** | If features are dependent (e.g. $(1,1)$ and $(2,2)$), $A_t$ is singular |
| **Fix** | **Ridge regression:** $\hat\theta_t=(\sum xx^\top+\lambda I)^{-1}\sum xr=V_t^{-1}b_t$, $\ V_t=\lambda I+\sum_{s<t}x_sx_s^\top$ (always invertible; but **biased**) |
| **Confidence** | Cauchy–Schwarz: $\lvert x^\top(\hat\theta_t-\theta^*)\rvert\le\sqrt{x^\top V_t^{-1}x}\cdot\lVert\hat\theta_t-\theta^*\rVert_{V_t}$; **good event** $\lVert\hat\theta_t-\theta^*\rVert_{V_t}\le\beta_t$ holds w.h.p. (needs self-normalised martingale tools, not proved) |
| **LinUCB** | $x_t=\arg\max_{x\in\mathcal X_t}\ x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}$; update $V_{t+1}=V_t+x_tx_t^\top$, $b_{t+1}=b_t+r_tx_t$ |
| **LinUCB regret** | $O(d\sqrt T\log T)$ (sublinear); depends on the **dimension $d$**, not on the number of arms (can be **infinite**) |
| **Why it works** | **Linearity shares information across arms**: a reward for $x$ also informs every correlated $x'$ (that is what regression exploits) |
| **Course map** | Full information (online learning) $\to$ partial information (bandits) $\to$ partial information **with state change** (reinforcement learning: a separate course) |

**Five ideas to remember**
1. **UCB = optimism, TS = randomised belief:** both balance exploration and exploitation using *how much we know* about each arm; neither explores blindly.
2. **Beta–Bernoulli conjugacy** makes TS trivially cheap: the posterior is just two counters per arm.
3. **TS never needs a confidence radius** or a tuned parameter, yet has optimal-order regret.
4. **UCB is secretly a linear algorithm:** counts and empirical means are entries of $A_t$ and $A_t^{-1}b_t$, and the bonus is the quadratic form $\sqrt{x^\top A_t^{-1}x}$ — which generalises to arbitrary feature vectors.
5. **Ridge regularisation** repairs invertibility at the price of bias, and the bonus becomes $\sqrt{x^\top V_t^{-1}x}$; LinUCB's regret scales with the **feature dimension**, allowing infinitely many arms.

---

## 2. Where we are

* So far for stochastic multi-armed bandits: ETC and $\varepsilon$-greedy ($T^{2/3}$, not optimal), then **Successive Elimination** (confidence intervals, pessimistic for the best empirical arm and optimistic for the others) and **UCB** (optimistic estimate $\hat\mu_i+b_i$ for every arm). Both use **confidence bounds** (the good event $\lvert\hat\mu_i-\mu_i\rvert\le b$) and are optimal.
* **Today (first lecture): Thompson sampling**, which treats the unknown mean **as a random quantity with a probability distribution** (Bayesian view) instead of reasoning with a confidence interval.
  * A confidence interval says "$\mu$ lies somewhere in this window" but **not** which values inside the window are more plausible.
  * Bayesian estimation puts a **probability distribution (belief)** over the possible values of $\mu$.
  * (Frequentist view: $\mu_i$ is a fixed number; the randomness is only in the samples. The Bayesian algorithm uses a belief to *drive* its decisions.)
* **Today (second lecture): LinUCB**, a way to take UCB to much broader practical problems (recommendation, news), and a summary of the course.

---

## 3. Bayesian estimation: a very quick primer

**Setup.** Data $X$ comes from a distribution with unknown **parameter** $\theta$: e.g. $X\sim\mathrm{Bernoulli}(p)$ ($\theta=p$), or $X\sim\mathcal N(\mu,\sigma^2)$ ($\theta=(\mu,\sigma^2)$).

**Example.** A coin with true heads-probability $0.3$ (unknown). After $100$ tosses we see $35$ heads.
* **Frequentist:** maximum-likelihood estimate $35/100=0.35$; Hoeffding says the truth lies in a window around $0.35$ whose width depends on the number of tosses. That is all it can say.
* **Bayesian:** don't output a single number; maintain a **belief distribution** over all values of $\theta$.

**Three ingredients**
| Object | Meaning |
|---|---|
| **Prior** $p(\theta)$ | belief about $\theta$ **before** seeing data (e.g. peaked at $0.5$: "probably a fair coin"; must integrate to 1) |
| **Likelihood** $p(D\mid\theta)$ | how well the value $\theta$ explains the data (for coin tosses: Bernoulli likelihood) |
| **Posterior** $p(\theta\mid D)$ | belief **after** seeing data |

**Bayes' rule** (the update):
$$
\boxed{\ p(\theta\mid D)=\frac{p(D\mid\theta)\,p(\theta)}{p(D)},\qquad p(D)=\int p(D\mid\theta)\,p(\theta)\,d\theta\ }
$$
* $p(D)$ is the **evidence** (a normaliser making the area under the posterior equal to 1).
* After seeing data, the belief **increases** for some values of $\theta$ and **decreases** for others, depending on the prior and on how well each value explains the data.
* **Problem:** for an arbitrary prior this is an integral over a continuum of $\theta$'s, expensive or impossible to compute exactly.

**Conjugate priors.** If the posterior is in the **same family** as the prior, the update becomes a **parameter update** (like changing a Gaussian's mean and variance) instead of recomputing a whole function. Such a prior is called **conjugate** to the likelihood.

---

## 4. The Beta distribution and conjugacy

For a Bernoulli likelihood with unknown $p\in[0,1]$, the conjugate prior is the **Beta** distribution:
$$
p\sim\mathrm{Beta}(\alpha,\beta):\qquad f(p)=\frac{p^{\alpha-1}(1-p)^{\beta-1}}{Z(\alpha,\beta)},\quad p\in[0,1]
$$
($Z$ is the normaliser that makes the area $1$.)

| Prior | Shape | Meaning |
|---|---|---|
| $\mathrm{Beta}(1,1)$ | $p^0(1-p)^0/Z$ = **uniform** on $[0,1]$ | no idea at all about $p$ |
| $\mathrm{Beta}(2,2)$ | symmetric, peaks at $0.5$ | believe $p\approx0.5$, mildly |
| $\mathrm{Beta}(10,2)$ | peaks at a large value | believe $p$ is large |
| $\mathrm{Beta}(2,10)$ | peaks at a small value | believe $p$ is small |
| $\mathrm{Beta}(2,1)$ | density $\propto p$ (linear, increasing) | seen one success starting from uniform |

**Conjugacy (the key formula).** Start with $\mathrm{Beta}(\alpha,\beta)$ and observe a batch of Bernoulli data with $h$ successes (ones) and $t$ failures (zeros):
$$
\boxed{\ p\mid D\ \sim\ \mathrm{Beta}(\alpha+h,\ \beta+t)\ }
$$
e.g. prior $\mathrm{Beta}(2,2)$ after $35$ heads, $65$ tails $\Rightarrow$ $\mathrm{Beta}(37,67)$ (checked numerically in the code against the Bayes-rule posterior on a grid).

**Interpretation.** $\alpha,\beta$ behave like *pseudo-counts*; each success adds $1$ to $\alpha$, each failure adds $1$ to $\beta$. More data $\Rightarrow$ the density **concentrates**: more successes than failures $\Rightarrow$ mass on values $>0.5$; more failures $\Rightarrow$ mass near $0$. *(Beyond the lecture: mean of $\mathrm{Beta}(\alpha,\beta)$ is $\frac{\alpha}{\alpha+\beta}$, and the variance shrinks like $1/(\alpha+\beta)$.)*

---

## 5. Thompson sampling

### 5.1 History and setting
* One of the **oldest bandit algorithms (1930s, Thompson)**, introduced in a medical setting; used in practice for a long time before anyone proved it optimal.
* **Bernoulli bandits:** each reward is exactly $0$ or $1$ (a click/no click, selected/not selected). Arm $i$ has unknown success probability $\mu_i$. Example: show an advertisement or recommendation; the user clicks ($1$) or not ($0$).

### 5.2 The algorithm
Maintain, for every arm $i\in[d]$, $\ S_i=$ number of successes, $F_i=$ number of failures, both initialised to $0$.

**For each round $t=1,\dots,T$:**
1. **Sample** independently for every arm
$$
\theta_i(t)\ \sim\ \mathrm{Beta}\big(1+S_i,\ 1+F_i\big)\qquad(i=1,\dots,d).
$$
2. **Play** $\ I_t=\arg\max_{i\in[d]}\theta_i(t)$ and observe $r_t\in\{0,1\}$.
3. **Update** only the played arm: $\ S_{I_t}\leftarrow S_{I_t}+\mathbf 1[r_t=1]$, $\ F_{I_t}\leftarrow F_{I_t}+\mathbf 1[r_t=0]$.

* $(S_i,F_i)$ play the role of $(\alpha-1,\beta-1)$ for a **uniform prior** $\mathrm{Beta}(1,1)$. Step 1 samples from the **current posterior** of arm $i$'s mean, hence the alternative name **posterior sampling**.
* Pretend the sample is the true mean: it is then natural to play the arm with the highest sample. (UCB pretends the *optimistic bound* is the truth; SE uses a pessimistic guess for the empirically best arm and optimistic guesses for the others; TS pretends a *random draw from the belief* is the truth.)

### 5.3 What happens, step by step (4 arms)
* **Round 1:** all $\mathrm{Beta}(1,1)$ = uniform; all four samples are i.i.d. uniform, so each arm is chosen with probability $1/d$: a sophisticated way of **picking an arm uniformly at random** (checked numerically).
* Suppose arm 4 is played and succeeds: the other arms **keep** $\mathrm{Beta}(1,1)$ (not pulled, belief unchanged) and arm 4 becomes $\mathrm{Beta}(2,1)$, with density $\propto p$ (rising). In round 2, arm 4's sample is more likely to be large.
* Suppose it is played again and **fails**: now arm 4 is $\mathrm{Beta}(2,2)$, symmetric about $0.5$, slightly more concentrated than uniform ("more confident it is $\approx0.5$").
* As an arm accumulates **more successes than failures**, its posterior concentrates above $0.5$; with **more failures**, near $0$.

### 5.4 Why this balances exploration and exploitation
Three arms after many rounds:

| Arm | Posterior | Pulls | What its sample looks like |
|---|---|---|---|
| Blue | $\mathrm{Beta}(20,80)$ (peaks near $0.2$) | $\approx98$ | tightly around $0.2$ |
| Red | $\mathrm{Beta}(80,20)$ (peaks near $0.8$) | $\approx98$ | tightly around $0.8$ |
| Green | $\mathrm{Beta}(2,2)$ (peaks at $0.5$) | $2$ | **spread out**: could land low or high |

* Blue's sample will essentially never beat red's (or green's): **exploring blue further is pointless** and TS rarely does it.
* Green's wide density has mass on large values, so it has a **non-trivial chance** of producing the largest sample $\Rightarrow$ it **gets explored**. (In the code: green wins about $10\%$ of the time, blue about $0\%$.)
* If green's rewards are poor, its posterior moves left and narrows $\Rightarrow$ it stops being picked; if they are good it is picked more and more.

So: **under-explored arms have large posterior variance and therefore get explored; well-explored bad arms concentrate on low values and are (almost) never played.** Exploration is **driven by the data**, with no explicit confidence radius or elimination.

### 5.5 Regret
The lecture **does not prove** TS's regret; it states that it is **optimal**, matching UCB and SE:
$$
R_T(\text{TS})=O\!\big(\sqrt{d\,T\ln d}\big)\ \ (\text{gap-independent}),\qquad R_T(\text{TS})=O\Big(\sum_{i\ne i^*}\frac{\ln T}{\Delta_i}\Big)\ \ (\text{gap-dependent}).
$$
The algorithm dates from the 1930s, but its optimality was proved only in the late 2000s (this is why it was popular "without really knowing it is optimal").

---

## 6. Stochastic bandits: the whole picture

| Algorithm | Exploration | Needs gap? | Gap-independent | Gap-dependent |
|---|---|---|---|---|
| Greedy (pull each once, then best) | none | — | **linear** | linear |
| Uniform exploration | blind, always | — | **linear** | linear |
| Explore-then-commit | blind, first | yes | $T^{2/3}$ | $\frac{d\ln T}{\Delta^2}$ |
| $\varepsilon$-greedy | blind, interleaved | yes | $T^{2/3}$ | log-type |
| **Successive elimination** | eliminates arms (confidence intervals) | **no** | $\sqrt{dT\ln dT}$ | $\sum\frac{\ln T}{\Delta_i}$ |
| **UCB** | optimism (confidence bounds) | **no** | $\sqrt{dT\ln dT}$ | $\sum\frac{\ln T}{\Delta_i}$ |
| **Thompson sampling** | posterior sampling (no explicit bounds) | **no** | $\sqrt{dT\ln d}$ | $\sum\frac{\ln T}{\Delta_i}$ |

* SE, UCB and TS have **the same order**; constants differ (depends on how you analyse them). The lecture mentions a **lower bound** (not shown) saying no algorithm can do better in order: they are **optimal**.
* **In practice**, TS sometimes beats UCB and UCB sometimes beats SE: *try all algorithms*, since real data may violate the assumptions a bit. (In the code, TS has about a third of UCB's regret on one instance; the theoretical UCB bonus is conservative.)
* The next topic: the **contextual, stochastic** setting with a linear reward (last algorithm of the course). (Earlier, contextual bandits were treated only in the adversarial setting.)

---

## 7. From UCB to linear bandits: the representation view

### 7.1 UCB's selection rule
$$
I_t=\arg\max_{i\in[d]}\ \hat\mu_i(t-1)+\frac{\beta}{\sqrt{n_i(t-1)}},\qquad\beta=\sqrt{\frac{\ln(2dT^2)}{2}}
$$
($n_i(t-1)$ = number of pulls of arm $i$ in rounds $1..t-1$; $\beta$ chosen so the good event holds with high probability, which gave the optimal regret.) We now **re-read** this rule through linear algebra.

### 7.2 Representation of arms and rewards
* Represent arm $i$ by the **basis vector** $e_i\in\mathbb R^d$ (a $1$ in position $i$, zeros elsewhere).
* Collect the unknown expected rewards in a vector $\theta^*=(\mu_1,\dots,\mu_d)^\top\in\mathbb R^d$.
* Then $\ \mu_i=e_i^\top\theta^*$, and a pull of arm $i$ gives **$e_i^\top\theta^*+\text{noise}$** (Bernoulli, Gaussian, ...). *The whole bandit problem is "choose a representation, get a noisy linear reward."*

### 7.3 Three objects
Let $x_s=e_{I_s}$ be the representation of the arm played in round $s$ and $r_s$ the reward.
$$
A_t=\sum_{s=1}^{t-1}x_sx_s^\top\in\mathbb R^{d\times d},\qquad
b_t=\sum_{s=1}^{t-1}x_s\,r_s\in\mathbb R^{d}.
$$
$A_t$ is a (non-centered) **correlation matrix** of the played features.

**Example** ($d=3$ arms; arms played in rounds $1..5$: $1,3,2,1,2$). Then
$$
A_6=e_1e_1^\top+e_3e_3^\top+e_2e_2^\top+e_1e_1^\top+e_2e_2^\top=\begin{pmatrix}2&0&0\\0&2&0\\0&0&1\end{pmatrix}=\mathrm{diag}\big(n_1,n_2,n_3\big).
$$
In general
$$
\boxed{\ A_t=\mathrm{diag}\big(n_1(t-1),\dots,n_d(t-1)\big)\ }
$$
**the diagonal matrix of pull counts.** And the $i$-th entry of $b_t$ is the **sum of the rewards of arm $i$**, $\ =n_i(t-1)\,\hat\mu_i(t-1)$, i.e. $b_t=(n_1\hat\mu_1,\dots,n_d\hat\mu_d)^\top$.

### 7.4 Two identities
1. **Empirical means as a linear-algebra expression:**
$$
\hat\theta_t:=A_t^{-1}b_t=\big(\hat\mu_1(t-1),\dots,\hat\mu_d(t-1)\big)^\top
$$
(inverting a diagonal matrix just takes reciprocals, cancelling the counts in $b_t$). $\ \hat\mu_i=e_i^\top\hat\theta_t$.

2. **The bonus as a quadratic form:**
$$
e_i^\top A_t^{-1}e_i=\frac1{n_i(t-1)}\quad\Longrightarrow\quad\sqrt{e_i^\top A_t^{-1}e_i}=\frac1{\sqrt{n_i(t-1)}} .
$$

### 7.5 UCB rewritten
$$
\boxed{\ I_t=\arg\max_{x\in\{e_1,\dots,e_d\}}\ x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}\ }
$$
For $x=e_i$ this is exactly $\hat\mu_i+\beta/\sqrt{n_i}$: **an exact equivalence** with UCB (verified in the code: identical action sequences). The estimate term $x^\top\hat\theta_t$ is the "exploitation" part; the quadratic form is the "uncertainty/exploration" part: the less arm $x$ has been played, the larger $x^\top A_t^{-1}x$.

**Why bother?** The new form makes sense for **any** vector $x$, not just basis vectors.

---

## 8. Arbitrary features: the invertibility problem and ridge regression

### 8.1 The setting we really want
Replace basis vectors by **arbitrary feature vectors** $x\in\mathbb R^d$.
* **Example (recommendation).** A user arrives; there are many movies. Each (user, movie) pair has a **feature vector** (e.g. user features concatenated with movie features). **Playing an arm = showing that movie to that user**; the reward (e.g. watch/click) is, in expectation, a **linear function of the features**:
$$
\boxed{\ r_t=x_t^\top\theta^*+\eta_t,\qquad\mathbb E[\eta_t]=0\ }
$$
($\eta_t$ noise, ideally sub-Gaussian for the proofs). $\theta^*$ is **unknown**. If it were known we would just pick the $x$ with the largest $x^\top\theta^*$.
* In round $t$ a **set** $\mathcal X_t\subset\mathbb R^d$ of available feature vectors is shown (e.g. $100$ users $\times$ $10$ movies $=1000$ vectors), and we pick one.
* Applications: news and product recommendation, ads (many industrial uses; modern versions *learn* the features with neural networks).

### 8.2 Why not just use $\arg\max_{x\in\mathcal X_t}x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$?
Because it needs $A_t^{-1}$, and with general features $A_t$ may be **singular**. Example: features $x_1=(1,1)$ and $x_2=(2,2)$ are perfectly correlated; whichever we play, $A_t=\sum xx^\top$ has **rank 1** (not full rank $2$), hence is not invertible (checked in the code).

### 8.3 What $\hat\theta_t=A_t^{-1}b_t$ really is: least squares
Stack the played features as columns of $X=[x_1,\dots,x_{t-1}]$ and the rewards in $r=(r_1,\dots,r_{t-1})^\top$. Then $A_t=XX^\top$ and $b_t=Xr$, so
$$
\hat\theta_t=(XX^\top)^{-1}Xr=\arg\min_\theta\sum_{s=1}^{t-1}\big(x_s^\top\theta-r_s\big)^2 ,
$$
the **ordinary least-squares (linear regression)** solution (the best guess for $\theta^*$ given the data, since rewards are linear in features plus noise). For basis vectors, OLS returns the empirical means.

### 8.4 The standard fix: ridge regression
When $XX^\top$ is not invertible, regularise:
$$
\hat\theta_t=\arg\min_\theta\ \sum_{s<t}\big(x_s^\top\theta-r_s\big)^2+\lambda\lVert\theta\rVert^2 .
$$
Setting the gradient to zero, $2\sum x_s(x_s^\top\theta-r_s)+2\lambda\theta=0$, gives
$$
\boxed{\ \hat\theta_t=\big(XX^\top+\lambda I_d\big)^{-1}Xr=V_t^{-1}b_t,\qquad V_t=\lambda I_d+\sum_{s<t}x_sx_s^\top\ }
$$
* $V_t$ is **always invertible** (adding $\lambda I$ with $\lambda>0$ makes it positive definite; smallest eigenvalue $\ge\lambda$). Problem solved.
* $b_t$ is unchanged: $b_t=\sum_{s<t}r_sx_s$.

### 8.5 What the fix costs (two things to handle)
1. $\hat\theta_t$ is **no longer the unbiased OLS/MLE** estimate; it is **biased** by the regulariser, so the exact UCB correspondence (empirical means) is gone.
2. The uncertainty term is now $x^\top V_t^{-1}x$, **not** $x^\top A_t^{-1}x=1/n_i$. UCB's Hoeffding argument relied on counts, so the confidence term **must be controlled differently**.

---

## 9. Confidence bound for a linear model (Cauchy–Schwarz) and LinUCB

### 9.1 Good event in UCB, recalled
UCB's good event: for all arms and rounds, $\lvert\hat\mu_i-\mu_i\rvert\le$ bonus. Its analogue here is for the reward of a **general** feature $x$: $\lvert x^\top\hat\theta_t-x^\top\theta^*\rvert$ should be small.

### 9.2 A trick: split the difference into "feature part" and "estimation part"
Insert $V_t^{1/2}V_t^{-1/2}=I$ ($V_t$ is positive definite, so $V_t^{\pm1/2}$ exist):
$$
x^\top(\hat\theta_t-\theta^*)=\big(V_t^{-1/2}x\big)^\top\big(V_t^{1/2}(\hat\theta_t-\theta^*)\big).
$$
By **Cauchy–Schwarz**, $\lvert a^\top b\rvert\le\lVert a\rVert\lVert b\rVert$, with $\lVert a\rVert=\sqrt{a^\top a}$:
$$
\boxed{\ \big\lvert x^\top(\hat\theta_t-\theta^*)\big\rvert\ \le\ \sqrt{x^\top V_t^{-1}x}\ \cdot\ \sqrt{(\hat\theta_t-\theta^*)^\top V_t(\hat\theta_t-\theta^*)}\ =\ \lVert x\rVert_{V_t^{-1}}\ \lVert\hat\theta_t-\theta^*\rVert_{V_t}\ }
$$
(the term $\sqrt{x^\top V_t^{-1}x}$ appears naturally: this is the "uncertainty" we wanted; checked numerically.)

### 9.3 Good event and confidence interval
**Good event:** the estimate is close to the truth **in the $V_t$-norm** for all rounds,
$$
G=\Big\{\ \lVert\hat\theta_t-\theta^*\rVert_{V_t}\le\beta_t\ \ \ \forall t\le T\Big\}.
$$
On $G$, for **every** feature vector $x$ (whatever we might choose):
$$
x^\top\theta^*\ \in\ \Big[\ x^\top\hat\theta_t-\beta_t\sqrt{x^\top V_t^{-1}x},\ \ x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}\ \Big].
$$
* **Not proved in the lecture.** It turns out that $\Pr[G]\ge1-\delta$ (e.g. $\delta=1/T$) for a suitable $\beta_t$ that depends on $\lambda$, on $d$, on the noise level and on $t$; the proof uses **self-normalising martingale** tools (more machinery than the course has). The regulariser and the bias both feed into how $\beta_t$ must be chosen. *(Beyond the lecture: a standard choice is $\beta_t=\sigma\sqrt{d\ln\frac{1+t/\lambda}{\delta}}+\sqrt\lambda\,\lVert\theta^*\rVert$ for $\sigma$-sub-Gaussian noise.)*
* With high probability ($1-1/T$), the bad event contributes at most $1$ to the regret (as before).

### 9.4 Geometric meaning
$x^\top V_t^{-1}x$ is **large for directions in feature space that have not been explored** and small for directions where many points have been played (think of $V_t$ as encoding the directions seen so far; in 2D, if we have played many features along one direction, the perpendicular direction has large uncertainty). It is the exact geometric analogue of "$1/\sqrt{n_i}$ is large for arms played few times".

### 9.5 The LinUCB algorithm
Initialise $V_1=\lambda I_d$, $b_1=0$. For $t=1,\dots,T$:
1. Observe the set of available feature vectors $\mathcal X_t\subset\mathbb R^d$.
2. Compute $\hat\theta_t=V_t^{-1}b_t$ (ridge solution).
3. Play
$$
\boxed{\ x_t=\arg\max_{x\in\mathcal X_t}\ x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}\ }
$$
4. Observe $r_t$ and update (rank-one updates / running sums)
$$
V_{t+1}=V_t+x_tx_t^\top,\qquad b_{t+1}=b_t+r_t\,x_t .
$$
This is the **UCB analogue for linear rewards**, called **LinUCB** (developed around 2010 and still being extended).

### 9.6 Regret
$$
\boxed{\ R_T(\text{LinUCB})=O\big(d\sqrt T\log T\big)\ }
$$
(stated; the lecture says "we had almost all the pieces except the good event".) **Sublinear**, and the dependence is on the **dimension $d$ of the features**, **not on the number of arms**, which may be **infinitely large**.

*(Beyond the lecture, sanity: for basis vectors with $d$ arms the dedicated UCB bound is $O(\sqrt{dT\ln T})$, better than $d\sqrt T$; the linear bound pays for handling arbitrary, even infinite, arm sets.)*

---

## 10. Why LinUCB is powerful

* **Information sharing across arms.** If I play feature vector $(1,1)$ and observe a reward, I learn something about $(2,2)$ and $(1,3)$ too, because they are linked through the same $\theta^*$. A $d$-dimensional $\theta^*$ is learned from data on *any* vectors that span the space, so the number of **distinct** vectors does not matter. (Internally, ridge regression exploits exactly this.)
* **Contrast with UCB/TS on $d$ independent arms:** there, a pull of arm $i$ says nothing about arm $j$; with $10^6$ movies you would need $10^6$ separate estimates.
* **Practical.** Used heavily in recommendation (news, ads, movies); many variants, including deep-learning versions in which the features/representations are **learned by a neural network** (hence the lecturer's choice of the word "representation").

---

## 11. Course wrap-up: the map of the whole course

The course started from **three paradigms of sequential decision making**:
1. **Full information** (you see the feedback of every action) $\to$ **online learning** (Weeks 1–6).
2. **Partial information** (you see only the feedback of the chosen action) $\to$ **multi-armed bandits** (Weeks 7–12).
3. **Partial information with state change** $\to$ **reinforcement learning**: a **separate course** (the natural next course).

| Part | Setting | Main algorithms | Regret (order) |
|---|---|---|---|
| **Online learning** (full info) | experts, guru case | Majority | $\lceil\log_2d\rceil$ mistakes |
| | experts, adversarial | Weighted Majority (deterministic: fails), **Randomized WM**, **Hedge** (generalises RWM) | $\sqrt{T\ln d}$ |
| | general / convex losses | FTL (quadratic: $\log T$; linear: fails), **FTRL** (OGD with $L_2$; Hedge with entropy), online convex optimisation, **SGD** | $\sqrt T$ (convex), $1/\sqrt T$ (SGD) |
| | combinatorial | Hedge on permutation matrices (Sinkhorn, Birkhoff, Carathéodory) | $\sqrt{T\ln n!}$ |
| **Bandits, adversarial** | oblivious adversary | **EXP3** (Hedge on importance-weighted estimates), EXP3-IX | $\sqrt{Td\ln d}$ |
| | contextual / experts | CMAB-EXP3, **EXP4-type** mixing algorithm | $\sqrt{TKd\ln d}$, $\sqrt{Td\ln L}$ |
| **Bandits, stochastic** | i.i.d. arms | greedy, uniform (fail), **ETC**, **$\varepsilon$-greedy** ($T^{2/3}$), **SE**, **UCB**, **Thompson sampling** (optimal) | $\sum\frac{\ln T}\Delta$ / $\sqrt{dT\ln}$ |
| | linear rewards | **LinUCB** | $d\sqrt T\log T$ |

**Recurring tools and themes**
* **Regret** as the performance measure; **randomisation** to beat adversaries; the **potential-function** proof template; **learning-rate tuning** (balance two terms, tuned bound $2\sqrt{AC}$).
* **Importance weighting** (unbiased estimates from partial feedback); **regularisation** for stability (FTRL); **concentration** (Hoeffding + union bound) and **optimism/confidence intervals**; **posterior sampling**.
* **Batch $\to$ sequential:** many machine-learning algorithms (linear regression, SGD, ridge) have **online counterparts** with regret guarantees; the same tools apply in other areas of ML and computer science.
* **What next:** reinforcement learning (state changes).

---

## 12. Formula table

| # | Concept | Formula | Notes |
|---|---|---|---|
| 1 | Bayes' rule | $p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}$ | posterior $\propto$ likelihood $\times$ prior |
| 2 | Evidence | $p(D)=\int p(D\mid\theta)p(\theta)\,d\theta$ | normaliser |
| 3 | Beta density | $\mathrm{Beta}(\alpha,\beta):\ f(p)\propto p^{\alpha-1}(1-p)^{\beta-1}$ on $[0,1]$ | $\mathrm{Beta}(1,1)$ uniform |
| 4 | Beta–Bernoulli conjugacy | prior $\mathrm{Beta}(\alpha,\beta)$, $h$ ones, $t$ zeros $\Rightarrow\mathrm{Beta}(\alpha+h,\beta+t)$ | e.g. $(2,2)+(35,65)=(37,67)$ |
| 5 | TS sample | $\theta_i(t)\sim\mathrm{Beta}(1+S_i,1+F_i)$ independently | $S_i,F_i$ start at 0 |
| 6 | TS action | $I_t=\arg\max_i\theta_i(t)$ | reward setting |
| 7 | TS update | $S_{I_t}\mathrel{+}=\mathbf 1[r=1]$, $F_{I_t}\mathrel{+}=\mathbf 1[r=0]$ | only played arm |
| 8 | TS first round | $\Pr[I_1=i]=1/d$ | all Beta(1,1) |
| 9 | TS regret (stated) | $O(\sqrt{dT\ln d})$, $O(\sum\frac{\ln T}{\Delta_i})$ | optimal order |
| 10 | UCB rule | $I_t=\arg\max_i\hat\mu_i+\frac{\beta}{\sqrt{n_i(t-1)}}$, $\beta=\sqrt{\frac{\ln(2dT^2)}2}$ | Week 11 |
| 11 | Representation | arm $i\leftrightarrow e_i$; $\theta^*=(\mu_1..\mu_d)$; $\mu_i=e_i^\top\theta^*$ | |
| 12 | Correlation matrix | $A_t=\sum_{s<t}x_sx_s^\top=\mathrm{diag}(n_1(t-1),\dots,n_d(t-1))$ | basis case |
| 13 | Reward vector | $b_t=\sum_{s<t}x_sr_s=(n_1\hat\mu_1,\dots,n_d\hat\mu_d)$ | basis case |
| 14 | Estimate | $\hat\theta_t=A_t^{-1}b_t=(\hat\mu_1,\dots,\hat\mu_d)$ | basis case |
| 15 | Bonus | $e_i^\top A_t^{-1}e_i=\frac1{n_i(t-1)}$ | |
| 16 | UCB as linear | $\arg\max_{x\in\{e_i\}}x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$ | exact equivalence |
| 17 | Linear bandit | $r_t=x_t^\top\theta^*+\eta_t$, $\mathbb E\eta_t=0$ | arbitrary features |
| 18 | OLS | $\hat\theta_t=(XX^\top)^{-1}Xr=\arg\min\sum(x_s^\top\theta-r_s)^2$ | needs rank $d$ |
| 19 | Ridge | $\hat\theta_t=\arg\min\sum(x_s^\top\theta-r_s)^2+\lambda\lVert\theta\rVert^2=(XX^\top+\lambda I)^{-1}Xr$ | biased, always defined |
| 20 | Regularised matrix | $V_t=\lambda I_d+\sum_{s<t}x_sx_s^\top$, $\ \hat\theta_t=V_t^{-1}b_t$ | $\lambda_{\min}(V_t)\ge\lambda$ |
| 21 | Cauchy–Schwarz | $\lvert x^\top(\hat\theta-\theta^*)\rvert\le\sqrt{x^\top V_t^{-1}x}\ \lVert\hat\theta-\theta^*\rVert_{V_t}$ | $\lVert v\rVert_V=\sqrt{v^\top Vv}$ |
| 22 | Good event | $\lVert\hat\theta_t-\theta^*\rVert_{V_t}\le\beta_t\ \ \forall t$; $\Pr\ge1-\delta$ | proof not given |
| 23 | Confidence interval | $x^\top\theta^*\in x^\top\hat\theta_t\pm\beta_t\sqrt{x^\top V_t^{-1}x}$ | on $G$ |
| 24 | LinUCB rule | $x_t=\arg\max_{x\in\mathcal X_t}x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}$ | |
| 25 | LinUCB updates | $V_{t+1}=V_t+x_tx_t^\top$, $b_{t+1}=b_t+r_tx_t$ | $V_1=\lambda I$, $b_1=0$ |
| 26 | LinUCB regret | $O(d\sqrt T\log T)$ | independent of the number of arms |
| 27 | Standard $\beta_t$ *(beyond lecture)* | $\sigma\sqrt{d\ln\frac{1+t/\lambda}\delta}+\sqrt\lambda\lVert\theta^*\rVert$ | sub-Gaussian noise |

---

## 13. Quiz preparation tips

### 13.1 Definitions to state precisely
* Prior, likelihood, posterior, evidence; conjugate prior; Beta distribution and its parameters; Bernoulli bandit.
* Thompson sampling / posterior sampling; role of $S_i,F_i$.
* Representation (embedding) of arms, feature vector, linear reward, **LinUCB**, ridge regression, correlation matrix $A_t$, regularised matrix $V_t$, $V$-norm.

### 13.2 Derivations / computations likely to be asked
1. **Beta–Bernoulli update:** $\mathrm{Beta}(\alpha,\beta)\to\mathrm{Beta}(\alpha+h,\beta+t)$ and the TS posteriors $\mathrm{Beta}(1+S,1+F)$.
2. **TS step-by-step example** (uniform first round; $\mathrm{Beta}(2,1)$ after a success; $\mathrm{Beta}(2,2)$ after success + failure).
3. **Explain exploration/exploitation in TS** using wide vs narrow posteriors.
4. **$A_t$, $b_t$, $\hat\theta_t$ for the basis-vector case** (compute for a given arm sequence; e.g. $1,3,2,1,2\Rightarrow\mathrm{diag}(2,2,1)$).
5. **Show $e_i^\top A_t^{-1}e_i=1/n_i$** and rewrite UCB as $\arg\max x^\top\hat\theta+\beta\sqrt{x^\top A^{-1}x}$.
6. **Why $A_t$ can be singular** (example $(1,1),(2,2)$) and **how ridge fixes it** (closed form with $\lambda I$).
7. **Cauchy–Schwarz step** producing $\sqrt{x^\top V_t^{-1}x}$.
8. **LinUCB algorithm** (rule + updates) and its regret order.

### 13.3 Common traps
* **TS samples from the Beta posterior of each arm and plays the largest sample;** it does **not** play the arm with the largest posterior mean.
* **Update only the played arm's** $(S_i,F_i)$; unplayed arms keep their belief.
* **$\mathrm{Beta}(1+S_i,1+F_i)$, not $\mathrm{Beta}(S_i,F_i)$** (uniform prior; $\mathrm{Beta}(0,0)$ is undefined).
* **TS is for Bernoulli (0/1) rewards** in this lecture; other reward models need other priors.
* **TS regret is stated, not proved** here; don't try to derive it.
* **UCB $\Leftrightarrow$ LinUCB with basis vectors** needs $\lambda=0$ (OLS), valid after each arm has been played once.
* **Singular $A_t$** is caused by **linearly dependent features**, not by too few rounds alone.
* **Ridge penalty and closed form:** $\lambda\lVert\theta\rVert^2$ with squared loss gives $(XX^\top+\lambda I)^{-1}Xr$.
* **Ridge is biased:** the empirical-mean interpretation is lost; the bonus uses $V_t^{-1}$.
* **LinUCB's confidence term is a quadratic form** $\sqrt{x^\top V_t^{-1}x}$, not $1/\sqrt{n}$; it is **large in unexplored directions**.
* **The good event is in the $V_t$-norm** ($\lVert\hat\theta-\theta^*\rVert_{V_t}\le\beta_t$), and its proof is **outside the course**.
* **LinUCB's regret depends on $d$ (feature dimension), not on the number of arms**, which can be infinite.
* **Linear structure is what shares information across arms;** with independent arms (UCB) there is no such sharing.
* **The course's third paradigm (reinforcement learning, state changes) is not covered.**

### 13.4 Quick numeric practice patterns
* $\mathrm{Beta}(1,1)$ after $3$ successes, $1$ failure: $\mathrm{Beta}(4,2)$ (mean $4/6\approx0.67$).
* TS posterior of an arm with $79$ successes and $19$ failures: $\mathrm{Beta}(1+79,1+19)=\mathrm{Beta}(80,20)$ ($98$ pulls); with $19$ successes and $79$ failures: $\mathrm{Beta}(20,80)$.
* $A_t$ for arms $2,2,1,3,3,3$ ($d=3$): $\mathrm{diag}(1,2,3)$.
* Check singularity: $x_1=(1,2)$, $x_2=(2,4)$: $\sum xx^\top=\begin{pmatrix}5&10\\10&20\end{pmatrix}$, determinant $0$. With $\lambda=1$: $\begin{pmatrix}6&10\\10&21\end{pmatrix}$, determinant $26>0$.
* Ridge closed form for one observation $x=(1,0)$, $r=1$, $\lambda=1$: $V=\begin{pmatrix}2&0\\0&1\end{pmatrix}$, $b=(1,0)$, $\hat\theta=(0.5,0)$ (shrunk towards $0$: the bias).

---

## 14. Self-test questions with answers

**Q1.** What is the difference between a confidence interval and a posterior distribution?
**A.** A confidence interval says only that $\mu$ lies in a window; a posterior is a full probability distribution over the possible values of $\mu$ (so some values inside the window are more plausible than others).

**Q2.** State Bayes' rule and name its parts.
**A.** $p(\theta\mid D)=p(D\mid\theta)p(\theta)/p(D)$: posterior = likelihood $\times$ prior / evidence.

**Q3.** What is a conjugate prior and why is it useful?
**A.** A prior whose posterior is in the same family; the Bayes update becomes a cheap parameter update.

**Q4.** What is the posterior for a $\mathrm{Beta}(\alpha,\beta)$ prior after $h$ successes and $t$ failures?
**A.** $\mathrm{Beta}(\alpha+h,\beta+t)$.

**Q5.** State the Thompson sampling algorithm for Bernoulli bandits.
**A.** Counters $S_i,F_i=0$; each round sample $\theta_i\sim\mathrm{Beta}(1+S_i,1+F_i)$ independently, play $\arg\max_i\theta_i$, observe $r\in\{0,1\}$, update the played arm's $S$ or $F$.

**Q6.** What does TS do in round 1 and why?
**A.** All posteriors are uniform, samples are i.i.d.; each arm is played with probability $1/d$.

**Q7.** Explain how TS balances exploration and exploitation.
**A.** Well-explored arms have concentrated posteriors, so their samples stay near their estimated means (bad arms almost never win); under-explored arms have wide posteriors that can produce large samples, so they get explored until the data narrows them.

**Q8.** What is TS's regret?
**A.** Optimal order (same as UCB/SE): $O(\sqrt{dT\ln d})$ gap-independent, $O(\sum\ln T/\Delta_i)$ gap-dependent; not proved in the course.

**Q9.** Compare SE, UCB and TS.
**A.** SE eliminates arms using confidence intervals; UCB plays the largest optimistic estimate; TS samples from posteriors and uses no explicit bounds. All have the same optimal order; constants/performance differ in practice.

**Q10.** For $d=3$ arms and played arms $1,3,2,1,2$, find $A_6$.
**A.** $\mathrm{diag}(2,2,1)$ (the pull counts).

**Q11.** Show that UCB is $\arg\max_x x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$ over basis vectors.
**A.** $A_t=\mathrm{diag}(n_i)$, $\hat\theta_t=A_t^{-1}b_t=(\hat\mu_i)$, $e_i^\top A_t^{-1}e_i=1/n_i$, so the index of $e_i$ is $\hat\mu_i+\beta/\sqrt{n_i}$.

**Q12.** Why does the direct generalisation to arbitrary features fail?
**A.** With dependent features $A_t$ is singular (e.g. $(1,1)$, $(2,2)$ give rank 1), so $A_t^{-1}$ doesn't exist.

**Q13.** What is $\hat\theta_t=A_t^{-1}b_t$ statistically, and what is the fix?
**A.** The least-squares estimate; use ridge regression: $\hat\theta_t=(XX^\top+\lambda I)^{-1}Xr=V_t^{-1}b_t$.

**Q14.** What are the costs of ridge?
**A.** The estimate is biased and the uncertainty term becomes $x^\top V_t^{-1}x$ (no longer $1/n_i$), so the confidence bound must be re-derived.

**Q15.** Derive the confidence bound.
**A.** $x^\top(\hat\theta-\theta^*)=(V^{-1/2}x)^\top(V^{1/2}(\hat\theta-\theta^*))$; by Cauchy–Schwarz it is at most $\sqrt{x^\top V^{-1}x}\,\lVert\hat\theta-\theta^*\rVert_V$; on the good event the second factor is $\le\beta_t$.

**Q16.** State LinUCB and its regret.
**A.** $x_t=\arg\max_{x\in\mathcal X_t}x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}$ with $V_{t+1}=V_t+x_tx_t^\top$, $b_{t+1}=b_t+r_tx_t$; regret $O(d\sqrt T\log T)$.

**Q17.** Why can LinUCB handle infinitely many arms?
**A.** The regret depends only on the feature dimension $d$; because rewards are linear in the features, an observation about one vector gives information about all vectors.

**Q18.** What does $x^\top V_t^{-1}x$ measure?
**A.** The uncertainty about the reward of feature $x$: large for directions of feature space explored little.

**Q19.** Summarise the three paradigms of sequential decision making.
**A.** Full information (online learning), partial information (bandits), partial information with state change (reinforcement learning).

**Q20.** Which tools recur across the course?
**A.** Regret, randomisation, potential functions, learning-rate tuning, importance weighting, regularisation (FTRL), concentration + optimism, posterior sampling, batch-to-online conversions.

---

## 15. Lecture slips / things to double-check

1. **TS regret is stated, not proved.** The lecture says it matches UCB/SE ("square root of $T d\log d$" gap-independent, "$\log T/\Delta$" gap-dependent) and that optimality of TS was proved long after the algorithm was introduced (1930s $\to$ 2000s). Don't expect a derivation.
2. **Beta($0,1$) slip.** The transcript says "beta of $0,1$ is uniform"; it means $\mathrm{Beta}(1,1)$ (density $p^0(1-p)^0/Z$). Also "$1/Z$" in the transcript is the normaliser, not the number $1$.
3. **Arithmetic in the 3-arm picture.** "$1+79$, $1+19$, $79+19=98$": the posteriors are $\mathrm{Beta}(80,20)$ and $\mathrm{Beta}(20,80)$ with $98$ pulls each; the lecturer calls the third arm "green" $\mathrm{Beta}(2,2)$ ($2$ pulls). The transcript's colours (blue/red/green) get mixed up at times; the argument only needs "two concentrated posteriors + one wide posterior".
4. **Ridge penalty.** The transcript writes both $\lambda\lVert\theta\rVert^2$ and $\frac\lambda2\lVert\theta\rVert^2$ and then states the closed form $(XX^\top+\lambda I)^{-1}Xr$; that closed form corresponds to the penalty $\lambda\lVert\theta\rVert^2$ with the *unscaled* squared loss (my derivation in §8.4). With a $\frac\lambda2$ penalty one would need to scale the loss by $\frac12$ too.
5. **LinUCB regret order.** The transcript is garbled ("$d$ square root $t\log t$"). I read it as $O(d\sqrt T\log T)$; the literature states $\tilde O(d\sqrt T)$ (logs vary by analysis).
6. **$\beta_t$ not derived.** The lecture only says $\beta_t$ depends on $\lambda$ (and implicitly on $d$, $t$, $\delta$) and that the good event needs self-normalising martingale tools. The explicit formula in §9.3 and the code is the standard one from the literature (beyond the lecture).
7. **UCB $\Leftrightarrow$ LinUCB equivalence needs $\lambda=0$** and invertibility: after each arm has been pulled once. With $\lambda>0$ the estimates are shrunk (not the empirical means).
8. **"Contextual" meaning.** In Week 8 contextual bandits had a *finite* context set and adversarial losses; here contexts are *feature vectors* (possibly infinite sets) with *stochastic linear* rewards. The lecture contrasts the two at the end of the TS lecture.
9. **TS vs UCB in practice.** "TS sometimes performs better than UCB" is the lecturer's remark; my simulation (one instance, theoretical UCB bonus) agrees but shouldn't be over-interpreted.
10. **Dates/attribution.** TS (Thompson, 1930s); LinUCB (around 2010) — approximate, as stated in the lecture.

---

## 16. Runnable verification code

Checks numerically: Beta–Bernoulli conjugacy against a grid-based Bayes update; TS's uniform first round and the explore/exploit picture (wide vs narrow posteriors); TS vs UCB regret on Bernoulli bandits (logarithmic growth); the linear-algebra identities of the basis-vector case ($A_t=\mathrm{diag}(n_i)$, $b_t$, $\hat\theta_t$, $e_i^\top A_t^{-1}e_i=1/n_i$) and **exact equivalence of UCB and LinUCB** (identical action sequences); singularity of dependent features and the ridge closed form (zero gradient); the Cauchy–Schwarz inequality; and a LinUCB run with fresh random feature sets (sublinear regret). Requires `numpy` and `scipy`. Save as `verify_w12.py` and run `python verify_w12.py`.

```python
"""Runnable sanity checks for SDM Week 12: Beta-Bernoulli Thompson sampling and LinUCB."""
import numpy as np
from scipy import stats
rng = np.random.default_rng(8)

# ---------- 1. Beta is conjugate to Bernoulli: posterior = Beta(alpha + #successes, beta + #failures) ----------
a0, b0, heads, tails = 2.0, 2.0, 35, 65
th = np.linspace(1e-6, 1 - 1e-6, 200001)
post = stats.beta.pdf(th, a0, b0) * th**heads * (1 - th) ** tails        # prior x likelihood
post /= np.trapezoid(post, th)                                               # divide by the evidence
exact = stats.beta.pdf(th, a0 + heads, b0 + tails)
print(f"[conjugacy] max |grid posterior - Beta(alpha+35, beta+65)| = {np.max(np.abs(post - exact)):.2e}")
assert np.max(np.abs(post - exact)) < 1e-6
assert np.allclose(stats.beta.pdf(th[1000:-1000], 1, 1), 1.0)           # Beta(1,1) = uniform
print("            Beta(1,1) is uniform; Beta(2,2) mean/mode =", stats.beta.mean(2, 2), "; Beta(37,67) mean =", round(stats.beta.mean(37, 67), 4))

# ---------- 2. Thompson sampling: first round is a uniform choice; the explored/unexplored picture ----------
d = 4; first = np.bincount([int(np.argmax(rng.beta(1, 1, d))) for _ in range(40000)], minlength=d) / 40000
print("[TS round 1] P(arm i played) =", first.round(3), "(uniform 1/d = 0.25)")
assert np.allclose(first, 0.25, atol=0.01)
S = 200000
blue, red, green = rng.beta(20, 80, S), rng.beta(80, 20, S), rng.beta(2, 2, S)       # lecture's picture: blue/red well explored, green not
win = np.argmax(np.vstack([blue, red, green]), axis=0)
print(f"[explore/exploit] P(blue wins) = {np.mean(win==0):.4f}, P(red wins) = {np.mean(win==1):.4f}, P(under-explored green wins) = {np.mean(win==2):.4f}")
assert np.mean(win == 0) < 1e-3 and np.mean(win == 2) > 0.05

# ---------- 3. Thompson sampling vs UCB on Bernoulli bandits (rewards): logarithmic regret ----------
mu = np.array([0.7, 0.55, 0.5, 0.4, 0.3]); d = len(mu); gaps = mu.max() - mu; sub = gaps > 0

def thompson(mu, T, rng):
    d = len(mu); S = np.zeros(d); F = np.zeros(d); N = np.zeros(d, int)
    for t in range(T):
        i = int(np.argmax(rng.beta(1 + S, 1 + F)))
        r = rng.random() < mu[i]; S[i] += r; F[i] += 1 - r; N[i] += 1
    return N

def ucb(mu, T, rng):
    d = len(mu); n = np.zeros(d); s = np.zeros(d); L = np.log(2 * d * T**2)
    for t in range(T):
        i = t if t < d else int(np.argmax(s / n + np.sqrt(L / (2 * n))))
        s[i] += rng.random() < mu[i]; n[i] += 1
    return n

print("[TS vs UCB]   T | TS regret | UCB regret | TS regret / ln T")
prev = None
for T in (2000, 8000, 32000):
    Rts = np.mean([(thompson(mu, T, rng) * gaps).sum() for _ in range(15)])
    Ru = np.mean([(ucb(mu, T, rng) * gaps).sum() for _ in range(15)])
    print(f"           {T:6d} | {Rts:9.1f} | {Ru:10.1f} | {Rts/np.log(T):8.1f}")
    assert Rts < 0.25 * T * gaps.max()                 # far from linear
    if prev is not None: assert Rts / T < prev          # average regret per round keeps falling
    prev = Rts / T

# ---------- 4. UCB as a linear-representation algorithm: A_t, b_t, theta_hat, quadratic form ----------
arms = [1, 3, 2, 1, 2]; d3 = 3; r = np.array([0.4, 0.9, 0.2, 0.6, 0.8])      # lecture's example sequence 1,3,2,1,2 (rewards made up)
X = np.eye(d3)[[a - 1 for a in arms]]                                       # row s = x_s = e_{I_s}
A = sum(np.outer(x, x) for x in X); bvec = sum(rs * x for rs, x in zip(r, X))
print("[A_t, b_t] A =", np.diag(A), "(= pull counts 2,2,1); b =", bvec, "(= sums of rewards per arm)")
assert np.allclose(A, np.diag([2, 2, 1])) and np.allclose(bvec, [0.4 + 0.6, 0.2 + 0.8, 0.9])
theta_hat = np.linalg.solve(A, bvec)
assert np.allclose(theta_hat, [0.5, 0.5, 0.9])                              # = empirical means
for i in range(d3):
    e = np.eye(d3)[i]; assert np.isclose(e @ np.linalg.inv(A) @ e, 1 / A[i, i])
print("            theta_hat = A^-1 b = empirical means", theta_hat, "; e_i^T A^-1 e_i = 1/n_i: OK")

# exact equivalence: UCB decisions == LinUCB (basis vectors, lambda = 0 after one pull each) decisions on the same samples
T4, d4 = 3000, 5; mu4 = np.array([0.7, 0.6, 0.5, 0.4, 0.3]); U = rng.random((d4, T4)); beta = np.sqrt(np.log(2 * d4 * T4**2) / 2)
def run_ucb():
    n = np.zeros(d4, int); s = np.zeros(d4); acts = []
    for t in range(T4):
        i = t if t < d4 else int(np.argmax(s / n + beta / np.sqrt(n)))
        s[i] += U[i, n[i]] < mu4[i]; n[i] += 1; acts.append(i)
    return acts
def run_linucb():
    A = np.zeros((d4, d4)); b = np.zeros(d4); n = np.zeros(d4, int); acts = []
    for t in range(T4):
        if t < d4: x = np.eye(d4)[t]
        else:
            Ai = np.linalg.inv(A); th = Ai @ b
            idx = [np.eye(d4)[i] @ th + beta * np.sqrt(np.eye(d4)[i] @ Ai @ np.eye(d4)[i]) for i in range(d4)]
            x = np.eye(d4)[int(np.argmax(idx))]
        i = int(np.argmax(x)); rew = float(U[i, n[i]] < mu4[i]); n[i] += 1
        A += np.outer(x, x); b += rew * x; acts.append(i)
    return acts
assert run_ucb() == run_linucb()
print("[UCB = LinUCB] identical action sequences with basis-vector features, beta = sqrt(ln(2dT^2)/2)")

# ---------- 5. Dependent features: A_t singular; ridge fixes it; closed form = gradient solution ----------
x1, x2 = np.array([1.0, 1.0]), np.array([2.0, 2.0]); A2 = np.outer(x1, x1) + np.outer(x2, x2)
print(f"[singular] rank of sum x x^T for x1=(1,1), x2=(2,2): {np.linalg.matrix_rank(A2)} (< d = 2): not invertible")
assert np.linalg.matrix_rank(A2) == 1
Xm = rng.normal(size=(2, 30)); rv = rng.normal(size=30); lam = 0.7                                  # columns = features
theta_ridge = np.linalg.solve(Xm @ Xm.T + lam * np.eye(2), Xm @ rv)
grad = 2 * Xm @ (Xm.T @ theta_ridge - rv) + 2 * lam * theta_ridge                                  # gradient of sum (x^T th - r)^2 + lam ||th||^2
assert np.allclose(grad, 0)
Xs = np.hstack([Xm, np.zeros((2, 2))]); 
V = lam * np.eye(2) + A2; assert np.min(np.linalg.eigvalsh(V)) >= lam - 1e-12                       # V_t = lambda I + sum x x^T is invertible
print("[ridge] theta_hat = (X X^T + lambda I)^-1 X r solves the ridge problem (zero gradient); V_t = lambda I + sum x x^T has min eigenvalue >= lambda")

# ---------- 6. Cauchy-Schwarz step:  |x^T (theta_hat - theta*)| <= sqrt(x^T V^-1 x) * ||theta_hat - theta*||_V ----------
viol = 0
for _ in range(20000):
    dd = 4; M = rng.normal(size=(dd, dd)); V = M @ M.T + 0.1 * np.eye(dd); x = rng.normal(size=dd); dlt = rng.normal(size=dd)
    lhs = abs(x @ dlt); rhs = np.sqrt(x @ np.linalg.solve(V, x)) * np.sqrt(dlt @ V @ dlt)
    viol += lhs > rhs + 1e-9
print(f"[Cauchy-Schwarz] violations in 20000 random trials: {viol}"); assert viol == 0

# ---------- 7. LinUCB with many arms (fresh random feature set each round): sublinear regret ----------
def linucb_run(T, d=5, K=8, sigma=0.1, lam=1.0, rng=rng, use_bonus=True):
    th = rng.normal(size=d); th /= np.linalg.norm(th); V = lam * np.eye(d); b = np.zeros(d); reg = 0.0; out = {}
    delta = 1 / T
    for t in range(1, T + 1):
        Xt = rng.normal(size=(K, d)); Xt /= np.linalg.norm(Xt, axis=1, keepdims=True)           # K=8 candidate feature vectors
        Vi = np.linalg.inv(V); that = Vi @ b
        beta_t = sigma * np.sqrt(d * np.log((1 + t / lam) / delta)) + np.sqrt(lam) * 1.0         # standard choice (beyond the lecture)
        score = Xt @ that + (beta_t * np.sqrt(np.einsum('ij,jk,ik->i', Xt, Vi, Xt)) if use_bonus else 0)
        i = int(np.argmax(score)); x = Xt[i]
        reg += (Xt @ th).max() - x @ th
        V += np.outer(x, x); b += (x @ th + sigma * rng.normal()) * x
        if t in (500, 2000, 8000): out[t] = reg
    return out
res = {T: [] for T in (500, 2000, 8000)}
for _ in range(5):
    o = linucb_run(8000)
    for T in res: res[T].append(o[T])
print("[LinUCB, d=5, 8 fresh arms per round]  T | mean regret | regret / T | d sqrt(T) ln T")
last = None
for T in (500, 2000, 8000):
    m = np.mean(res[T]); print(f"                                 {T:5d} | {m:11.1f} | {m/T:10.4f} | {5*np.sqrt(T)*np.log(T):10.1f}")
    if last is not None: assert m / T < last
    last = m / T
print("All checks passed.")

```

**Expected output** (Monte-Carlo numbers vary slightly with the seed/NumPy version; the assertions are what matter)

```text
[conjugacy] max |grid posterior - Beta(alpha+35, beta+65)| = 9.77e-14
            Beta(1,1) is uniform; Beta(2,2) mean/mode = 0.5 ; Beta(37,67) mean = 0.3558
[TS round 1] P(arm i played) = [0.251 0.247 0.25  0.252] (uniform 1/d = 0.25)
[explore/exploit] P(blue wins) = 0.0000, P(red wins) = 0.8934, P(under-explored green wins) = 0.1066
[TS vs UCB]   T | TS regret | UCB regret | TS regret / ln T
             2000 |      29.5 |       84.5 |      3.9
             8000 |      40.8 |      124.8 |      4.5
            32000 |      49.9 |      161.4 |      4.8
[A_t, b_t] A = [2. 2. 1.] (= pull counts 2,2,1); b = [1.  1.  0.9] (= sums of rewards per arm)
            theta_hat = A^-1 b = empirical means [0.5 0.5 0.9] ; e_i^T A^-1 e_i = 1/n_i: OK
[UCB = LinUCB] identical action sequences with basis-vector features, beta = sqrt(ln(2dT^2)/2)
[singular] rank of sum x x^T for x1=(1,1), x2=(2,2): 1 (< d = 2): not invertible
[ridge] theta_hat = (X X^T + lambda I)^-1 X r solves the ridge problem (zero gradient); V_t = lambda I + sum x x^T has min eigenvalue >= lambda
[Cauchy-Schwarz] violations in 20000 random trials: 0
[LinUCB, d=5, 8 fresh arms per round]  T | mean regret | regret / T | d sqrt(T) ln T
                                   500 |         3.3 |     0.0066 |      694.8
                                  2000 |         3.4 |     0.0017 |     1699.6
                                  8000 |         3.5 |     0.0004 |     4019.2
All checks passed.
```

---
*End of Week 12 notes — and of the course.*
