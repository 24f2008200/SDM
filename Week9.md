# Sequential Decision Making — Week 9 Notes
**Stochastic Bandits and Explore-Then-Commit (ETC): a Logarithmic, Gap-Dependent Regret Bound**

> Continuation of Weeks 1–8. Built from lecture transcript L9 (the Week 9 file).
> Math is GitHub-flavoured LaTeX (`$...$`, `$$...$$`).
> Notation: $d$ = number of arms, $T$ = horizon, $\mu_i$ = true mean **loss** of arm $i$, $i^{\ast}=\arg\min_i\mu_i$, $\Delta_i=\mu_i-\mu_{i^{\ast}}$, $\Delta=\min_{i\ne i^{\ast}}\Delta_i$ (gap to the second-best arm), $N_i(T)$ = number of pulls of arm $i$, $T_0$ = exploration budget, $m=T_0/d$ = pulls per arm in exploration, $\hat\mu_i$ = empirical mean of arm $i$, $\hat\imath$ = arm chosen for commitment, $\ln$ = natural log.
>
> **About the source file.** L9 contains three segments: (1) the **introduction to stochastic bandits** (setup, regret decomposition; largely a recap of the end of Week 8), (2) the **Explore-Then-Commit lecture** (the new material of this week), (3) a **repeat of the "pure exploration / pure greedy fail" lecture**, already covered in the Week 8 notes (§9–§10), so only summarised here. The ETC lecture ends by asking for a **gap-independent** bound, which is deferred to the next lecture. Items not in the lecture are marked **(beyond the lecture)**.

---

## Table of Contents
1. [One-page summary](#1-one-page-summary)
2. [Stochastic bandits: setup](#2-stochastic-bandits-setup)
3. [Regret and its decomposition over arms](#3-regret-and-its-decomposition-over-arms)
4. [Why exploration and exploitation must be balanced](#4-why-exploration-and-exploitation-must-be-balanced)
5. [Explore-Then-Commit (ETC): the algorithm](#5-explore-then-commit-etc-the-algorithm)
6. [Analysis of ETC](#6-analysis-of-etc)
7. [Choosing the exploration budget $T_0$](#7-choosing-the-exploration-budget-t_0)
8. [Interpreting the bound; the catch (gap-dependent)](#8-interpreting-the-bound-the-catch-gap-dependent)
9. [Where next: gap-independent bounds](#9-where-next-gap-independent-bounds)
10. [Formula table](#10-formula-table)
11. [Quiz preparation tips](#11-quiz-preparation-tips)
12. [Self-test questions with answers](#12-self-test-questions-with-answers)
13. [Lecture slips / things to double-check](#13-lecture-slips--things-to-double-check)
14. [Runnable verification code](#14-runnable-verification-code)

---

## 1. One-page summary

| Topic | Key facts |
|---|---|
| **Setting** | Arm $i$ is a **fixed random variable** with unknown mean $\mu_i$; each pull gives an **i.i.d.** sample. No adversary: the same distribution every round, so **the past tells you about the future** (you can *learn*) |
| **Assumption** | losses in $[0,1]$ (for range $[0,B]$ constants carry $B$) |
| **Regret** | $R_T=\mathbb E\sum_t\mu_{I_t}-T\mu_{i^{\ast}}$ |
| **Decomposition** | $\displaystyle R_T=\sum_{i=1}^d\Delta_i\,\mathbb E[N_i(T)]$ $\Rightarrow$ to bound regret, bound the **expected number of pulls of each suboptimal arm** |
| **Pure exploration** | uniform random arm: $R_T=\frac Td\sum_i\Delta_i=\Theta(T)$ (linear) |
| **Pure greedy** | pull each arm once then commit: constant probability of locking onto a bad arm $\Rightarrow$ $\Theta(T)$ (e.g. $0.16\cdot0.2\,(T-2)$) |
| **ETC($T_0$)** | **Explore:** pull each arm $m=T_0/d$ times; compute $\hat\mu_i$. **Commit:** play $\hat\imath=\arg\min_i\hat\mu_i$ for the remaining $T-T_0$ rounds. ($T_0=d$ gives greedy) |
| **Key lemma** | $\Pr[\hat\imath=i]\le\Pr[\hat\mu_i\le\hat\mu_{i^{\ast}}]\le2\exp\!\Big(-\dfrac{T_0\,\Delta_i^2}{2d}\Big)$ |
| **Proof tools** | (i) event inclusion $A\Rightarrow B$ via the **midpoint trick** (contrapositive), (ii) **union bound**, (iii) **one-sided Hoeffding** |
| **Regret in terms of $T_0$** | $R_T\le T_0+2\,d\,T\,e^{-T_0\Delta^2/(2d)}$ |
| **Optimal budget** | $T_0^{\ast}=\dfrac{2d}{\Delta^2}\ln(T\Delta^2)$ |
| **ETC regret** | $R_T\le\dfrac{2d}{\Delta^2}\big(1+\ln(T\Delta^2)\big)=\mathbf{O\!\Big(\dfrac{d\ln T}{\Delta^2}\Big)}$ — **logarithmic in $T$** |
| **Catch** | **Gap-dependent:** $T_0^{\ast}$ needs $\Delta$ (a lower bound suffices). Without knowing $\Delta$ the choice is unclear $\Rightarrow$ next lecture (gap-independent bound) |
| **Moral** | Each suboptimal arm is explored only about $\frac{2}{\Delta^2}\ln(T\Delta^2)$ times: close competitors need more exploration |

**Five ideas to remember**
1. In the stochastic world the regret **decomposes over arms**: $\sum_i\Delta_i\,\mathbb E[N_i]$ — a pull of arm $i$ costs exactly $\Delta_i$ in expectation.
2. ETC mends greedy by exploring **more than once** per arm before committing; the extra exploration makes a **bad commitment exponentially unlikely** in the number of exploration pulls.
3. **Comparing two random quantities** ($\hat\mu_i$ vs $\hat\mu_{i^{\ast}}$) is awkward; the midpoint trick converts it into two statements about **each empirical mean vs its own true mean**, where Hoeffding applies.
4. **Trade-off in $T_0$:** more exploration $\Rightarrow$ lower chance of a bad commitment but more rounds spent on bad arms; the optimum is where the two terms balance ($T_0^{\ast}\propto\frac{d}{\Delta^2}\ln(T\Delta^2)$).
5. Logarithmic regret needs the **gap** $\Delta$; closeness of the two best arms decides how long you must explore.

---

## 2. Stochastic bandits: setup

* $d$ arms (levers) $1,\dots,d$. Pulling arm $i$ in round $t$ yields a loss (or reward) $\ell_{t,i}$ drawn **i.i.d.** from a distribution attached to arm $i$.
* **Mean:** $\ \mathbb E[\ell_{t,i}]=\mu_i\ \ \forall i,t$.
  * The dependence on $t$ is **only on the left**: whenever you pull arm $i$, you get an instantiation of the **same** random variable. Arms don't evolve.
  * Analogies: each arm hides a **coin** (bias unknown, you see heads/tails); or each arm is a **horse** with an unknown chance of winning.
* **Reward vs loss.** Equivalent by negation; these notes use **losses**, so the best arm has the **smallest** mean.
  * Example (coins): a reward of ₹1 on heads $\Leftrightarrow$ a loss of 1 on tails; if $\mu_i$ is the probability of tails, you want the arm with the smallest $\mu_i$.
* **Difference from the adversarial setting:** the "adversary" is not trying to hurt you; it has randomness with a fixed structure. Consequently **learning is possible**: what you learn from the past reflects the future. (In the adversarial setting you could not rely on past behaviour.)
* **No algorithm knows $i^{\ast}$.** You must spend some rounds to find out which arm is best.

---

## 3. Regret and its decomposition over arms

### 3.1 Regret

$$
R_T=\mathbb E\Big[\sum_{t=1}^T\ell_{t,I_t}\Big]-\min_{i}\sum_{t=1}^T\mathbb E[\ell_{t,i}]=\mathbb E\Big[\sum_{t=1}^T\mu_{I_t}\Big]-T\,\mu_{i^{\ast}}
$$

(here the benchmark is the expected loss of the best arm, $\mu_{i^{\ast}}=\min_i\mu_i$).

### 3.2 Round-by-round form
In round $t$ you suffer $\mu_{I_t}$ in expectation, whereas the best arm would cost $\mu_{i^{\ast}}$:

$$
R_T=\mathbb E\sum_{t=1}^T\big(\mu_{I_t}-\mu_{i^{\ast}}\big).
$$

(If the arm you pull is the best one, the term is $0$.)

### 3.3 Grouping by arm
Define the **suboptimality gap** $\Delta_i=\mu_i-\mu_{i^{\ast}}\ge0$ (zero only for the best arm). Group the rounds by which arm was pulled; arm $i$ contributes $\Delta_i$ each time it is pulled:

$$
\boxed{\ R_T=\sum_{i=1}^d\Delta_i\ \mathbb E\big[N_i(T)\big],\qquad N_i(T)=\sum_{t=1}^T\mathbf 1[I_t=i]\ }
$$

* $\Delta_i$: **how bad** arm $i$ is — nature-given; **you cannot control it** (two horses may be neck and neck).
* $\mathbb E[N_i(T)]$: **how often** you pull it — **this is what the algorithm controls.**
* The best arm contributes $0$ however often it is pulled. Regret only depends on suboptimal arms.
* **This simplification is special to the stochastic setup.** In the adversarial case you could not write "the difference between what you did and what you should have done" as a fixed gap.

### 3.4 Consequence
> **To prove a regret bound, bound $\mathbb E[N_i(T)]$ for every suboptimal arm.** Pulling a very suboptimal arm (large $\Delta_i$) is especially costly.

Regret cannot be zero (a zero-regret algorithm would always pull the best arm without knowing which it is). "Optimal" means the best achievable growth rate in $T$; the plan of the coming weeks is to go from the simplest algorithm to optimal ones.

---

## 4. Why exploration and exploitation must be balanced

* **Explore:** keep pulling arms that currently look bad: with randomness, an arm may look bad although its true mean is low.
* **Exploit:** keep playing arms that already look good.
* Neither alone works. The lecture recalls (see Week 8 notes, §9–§10):

| Strategy | Regret | Reason |
|---|---|---|
| **Pure exploration** (uniform random arm every round, ignores losses) | $R_T=\frac Td\sum_i\Delta_i$ — **exactly linear** if any arm is suboptimal | $\mathbb E[N_i]=T/d$ for every arm |
| **Pure greedy** (pull each arm once, then play the smallest empirical loss forever) | **linear** | with constant probability the first samples mislead: 2 arms with loss means $0.4$ and $0.6$: the bad event "arm 1 gives 1, arm 2 gives 0" has probability $0.4\times0.4=0.16$; then regret $\ge0.16\times0.2\times(T-2)=0.032\,(T-2)$ |

* To show an algorithm is bad, **one counterexample suffices**; to be good it must work on **every** instance.
* **Two ways to improve:** (a) make pure exploration *use* the observed losses (adaptive sampling); (b) make greedy explore **more than once per arm** (10 times? 50 times? a number depending on $T$?). This week follows route (b): **Explore-Then-Commit.**

---

## 5. Explore-Then-Commit (ETC): the algorithm

**Input:** horizon $T$, exploration budget $T_0$ (a multiple of $d$; otherwise use a ceiling/floor, which doesn't matter for the order of the bound).

**Phase 1 — Explore ($T_0$ rounds).** Play **each arm $m=T_0/d$ times**, in any order (every pull is an independent i.i.d. sample, so order is irrelevant).
At the end compute, for each arm $i$,

$$
\hat\mu_i=\frac1m\sum_{\text{pulls of }i\text{ in exploration}}\ell_{t,i}\qquad(\text{empirical mean loss}).
$$

**Choose:**

$$
\hat\imath=\arg\min_{i\in[d]}\hat\mu_i\qquad(\text{the arm that }\textit{looks}\text{ best so far; not necessarily }i^{\ast}).
$$

**Phase 2 — Commit ($T-T_0$ rounds).** Play $\hat\imath$ in every remaining round.

**Remarks**
* **ETC with $T_0=d$ is exactly the greedy algorithm** (each arm once). Greedy failed because it did not explore enough; ETC gives more budget. ETC with $T_0=T$ would be pure exploration. The question: *how large should $T_0$ be?*
* Analysis is for a **fixed horizon $T$**; the **doubling trick** extends it to unknown $T$.
* **What can go wrong:** the empirical means may mislead, so $\hat\imath\ne i^{\ast}$; then **every** commit round costs $\Delta_{\hat\imath}$. The hope: this happens with **small enough probability**.

---

## 6. Analysis of ETC

### 6.1 Expected number of pulls
By the decomposition (§3.3) we need $\mathbb E[N_i(T)]$:

$$
\mathbb E[N_i(T)]=\underbrace{\frac{T_0}{d}}_{\text{exploration (deterministic)}}+\underbrace{(T-T_0)\,\mathbb E\big[\mathbf 1[\hat\imath=i]\big]}_{\text{commit phase}}
=\frac{T_0}{d}+(T-T_0)\Pr[\hat\imath=i].
$$

* Every arm gets exactly $T_0/d$ pulls in exploration (nothing random there).
* In the commit phase arm $i$ is played in all $T-T_0$ rounds **iff** it was selected, and the expectation of an indicator is a probability.
* For the best arm the gap is $0$, so only $\Pr[\hat\imath=i]$ for **suboptimal** $i$ matters: *"what is the chance that a wrong arm wins the exploration?"*

### 6.2 Step 1: event inclusion
Fix a suboptimal arm $i\ne i^{\ast}$.

If $\hat\imath=i$, then $i$ has the smallest empirical mean, in particular

$$
\hat\mu_i\le\hat\mu_{i^{\ast}}.
$$

So $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^{\ast}}\}$ and therefore

$$
\Pr[\hat\imath=i]\le\Pr[\hat\mu_i\le\hat\mu_{i^{\ast}}].
$$


(The converse inclusion is **false**: $\hat\mu_i<\hat\mu_{i^{\ast}}$ doesn't make $i$ the winner, since some third arm $j$ may be even smaller. That is why we only get an inequality, "the bigger set has the bigger probability".)

### 6.3 Step 2: the awkward probability and the midpoint trick
$\Pr[\hat\mu_i\le\hat\mu_{i^{\ast}}]$ compares **two random quantities**. Standard concentration inequalities control **one random quantity against its own (non-random) mean**, not two random variables against each other. So we **convert** the event.

Define the events

$$
\begin{aligned}
A&:\ \hat\mu_i\le\hat\mu_{i^{\ast}}\quad(\text{the bad empirical reversal}),\\
B&:\ \Big(\hat\mu_i\le\mu_i-\tfrac{\Delta_i}{2}\Big)\ \ \text{or}\ \ \Big(\hat\mu_{i^{\ast}}\ge\mu_{i^{\ast}}+\tfrac{\Delta_i}{2}\Big).
\end{aligned}
$$

**Picture.** On the $[0,1]$ line, $\mu_{i^{\ast}}$ and $\mu_i=\mu_{i^{\ast}}+\Delta_i$ are $\Delta_i$ apart, and the **midpoint** is $\mu_{i^{\ast}}+\frac{\Delta_i}2=\mu_i-\frac{\Delta_i}2$. Event $B$ says: either $\hat\mu_i$ fell at least $\frac{\Delta_i}2$ **below** $\mu_i$ (past the midpoint towards $\mu_{i^{\ast}}$), or $\hat\mu_{i^{\ast}}$ rose at least $\frac{\Delta_i}2$ **above** $\mu_{i^{\ast}}$ (past the midpoint towards $\mu_i$). i.e. at least one of the two empirical means is "badly estimated" by half a gap.

**Claim: $A\Rightarrow B$.** Prove the contrapositive $\neg B\Rightarrow\neg A$. Suppose $B$ fails:

$$
\hat\mu_i>\mu_i-\tfrac{\Delta_i}2\quad\text{and}\quad\hat\mu_{i^{\ast}}<\mu_{i^{\ast}}+\tfrac{\Delta_i}2 .
$$

Subtract the second from the first:

$$
\hat\mu_i-\hat\mu_{i^{\ast}}>\big(\mu_i-\mu_{i^{\ast}}\big)-\tfrac{\Delta_i}2-\tfrac{\Delta_i}2=\Delta_i-\Delta_i=0,
$$

so $\hat\mu_i>\hat\mu_{i^{\ast}}$, i.e. $A$ **fails**. $\blacksquare$ (Checked numerically in the code.)

Hence

$$
\Pr[A]\le\Pr[B]=\Pr\Big[\hat\mu_i\le\mu_i-\tfrac{\Delta_i}2\ \text{ or }\ \hat\mu_{i^{\ast}}\ge\mu_{i^{\ast}}+\tfrac{\Delta_i}2\Big].
$$

### 6.4 Step 3: now each event concerns one empirical mean and its own expectation
$\hat\mu_i$ is the average of $m=T_0/d$ i.i.d. samples of mean $\mu_i$, so by linearity

$$
\mathbb E[\hat\mu_i]=\frac1m\sum_{s=1}^m\mathbb E[\ell_{s,i}]=\frac1m\cdot m\,\mu_i=\mu_i,
$$

and likewise $\mathbb E[\hat\mu_{i^{\ast}}]=\mu_{i^{\ast}}$. So $B$ says: $\hat\mu_i$ is far (by $\frac{\Delta_i}2$) below its **own mean**, or $\hat\mu_{i^{\ast}}$ is far above **its own mean**.

### 6.5 Step 4: union bound
With $E_1:\ \hat\mu_i\le\mu_i-\frac{\Delta_i}2$ and $E_2:\ \hat\mu_{i^{\ast}}\ge\mu_{i^{\ast}}+\frac{\Delta_i}2$:

$$
\Pr[E_1\cup E_2]=\Pr[E_1]+\Pr[E_2]-\Pr[E_1\cap E_2]\le\Pr[E_1]+\Pr[E_2].
$$

(Both can occur at once; we don't need that case, the inequality drops the intersection.)

### 6.6 Step 5: Hoeffding's inequality (used, not proved)
**One-sided Hoeffding.** If $X_1,\dots,X_m$ are independent with values in $[0,1]$ and $\bar X=\frac1m\sum X_s$, then for any $\varepsilon>0$

$$
\Pr\big[\bar X\le\mathbb E\bar X-\varepsilon\big]\le e^{-2m\varepsilon^2},\qquad
\Pr\big[\bar X\ge\mathbb E\bar X+\varepsilon\big]\le e^{-2m\varepsilon^2}.
$$

It captures both effects: **how far** you care about ($\varepsilon$) and **how many samples** you averaged ($m$): the probability of a large deviation decays **exponentially** in $m\varepsilon^2$ (flip a coin once vs a thousand times). For losses in $[0,B]$ the exponent becomes $-2m\varepsilon^2/B^2$.

Apply with $\varepsilon=\frac{\Delta_i}2$ and $m=\frac{T_0}d$ (arm $i^{\ast}$ is also pulled $\frac{T_0}d$ times, so **the same bound** holds for both events):

$$
\Pr[E_1],\ \Pr[E_2]\le\exp\!\Big(-2\cdot\frac{T_0}{d}\cdot\frac{\Delta_i^2}{4}\Big)=\exp\!\Big(-\frac{T_0\,\Delta_i^2}{2d}\Big).
$$

### 6.7 Key lemma

$$
\boxed{\ \Pr[\hat\imath=i]\ \le\ 2\exp\!\Big(-\frac{T_0\,\Delta_i^2}{2d}\Big)\qquad(i\ne i^{\ast})\ }
$$

**Chain of inequalities:** $\Pr[\hat\imath=i]\le\Pr[A]\le\Pr[B]\le\Pr[E_1]+\Pr[E_2]\le2e^{-T_0\Delta_i^2/(2d)}$.

* **Reading:** the chance that a bad arm wins the exploration **shrinks exponentially** in the exploration budget per arm ($T_0/d$) and in the squared gap.
* **But more exploration costs regret.** Every exploration pull of a bad arm costs $\Delta_i$. Exploring forever is pure exploration (linear regret). We still must balance.
* Summing over suboptimal arms: $\Pr[\hat\imath\ne i^{\ast}]=\sum_{i\ne i^{\ast}}\Pr[\hat\imath=i]\le2d\,e^{-T_0\Delta^2/(2d)}$ (events "arm $i$ wins" are mutually exclusive; $d-1\le d$ terms, each bounded using the smallest gap $\Delta$).

### 6.8 Regret as a function of $T_0$
Using $\mathbb E[N_i]=\frac{T_0}d+(T-T_0)\Pr[\hat\imath=i]\le\frac{T_0}d+T\Pr[\hat\imath=i]$:

$$
R_T=\sum_{i\ne i^{\ast}}\Delta_i\,\mathbb E[N_i]\ \le\ \sum_{i\ne i^{\ast}}\Delta_i\frac{T_0}{d}+2T\sum_{i\ne i^{\ast}}\Delta_i\,e^{-T_0\Delta_i^2/(2d)} .
$$

Now simplify with
* $\Delta_i\ge\Delta=\min_{i\ne i^{\ast}}\Delta_i$ so $e^{-T_0\Delta_i^2/(2d)}\le e^{-T_0\Delta^2/(2d)}$ (the exponent is smaller for a smaller gap, so the bound with $\Delta$ is larger/safe);
* $\sum_{i\ne i^{\ast}}\Delta_i\le d$ (at most $d-1$ gaps, each $\le1$ since means lie in $[0,1]$).

$$
\boxed{\ R_T\ \le\ d\Big[\frac{T_0}{d}+2T\,e^{-T_0\Delta^2/(2d)}\Big]=T_0+2\,d\,T\,e^{-T_0\Delta^2/(2d)}\ }
$$

* **First term** (grows with $T_0$): the **price of exploration**.
* **Second term** (shrinks with $T_0$): the **price of committing to the wrong arm**.
* This is exactly the kind of trade-off seen with $\epsilon$ in RWM and $\eta$ in Hedge: choose $T_0$ to minimise the sum.

---

## 7. Choosing the exploration budget $T_0$

Minimise $g(T_0)=\dfrac{T_0}{d}+2T\,e^{-T_0\Delta^2/(2d)}$ (the factor $d$ in front doesn't change the minimiser):

$$
g'(T_0)=\frac1d-2T\cdot\frac{\Delta^2}{2d}\,e^{-T_0\Delta^2/(2d)}=\frac1d\Big(1-T\Delta^2e^{-T_0\Delta^2/(2d)}\Big)=0
$$

$$
\Rightarrow\ e^{-T_0\Delta^2/(2d)}=\frac1{T\Delta^2}\ \Rightarrow\ 
\boxed{\ T_0^{\ast}=\frac{2d}{\Delta^2}\,\ln\!\big(T\Delta^2\big)\ }
$$

(requires $T\Delta^2>1$ so that $T_0^{\ast}>0$; $g$ is convex, so this is the minimum.)

**Plug back in.** $\ \dfrac{T_0^{\ast}}{d}=\dfrac2{\Delta^2}\ln(T\Delta^2)$, and $\ 2T\,e^{-T_0^{\ast}\Delta^2/(2d)}=\dfrac{2T}{T\Delta^2}=\dfrac2{\Delta^2}$. So $g(T_0^{\ast})=\dfrac{2}{\Delta^2}\big(\ln(T\Delta^2)+1\big)$ and multiplying by $d$:

$$
\boxed{\ R_T(\text{ETC})\ \le\ \frac{2d}{\Delta^2}\Big(1+\ln\big(T\Delta^2\big)\Big)\ =\ O\!\Big(\frac{d\,\ln T}{\Delta^2}\Big)\ }
$$

(Verified numerically: the closed-form $T_0^{\ast}$ coincides with the numerical minimiser and the minimum value equals this expression; see the code.)

**Dividing by $T$:** the first part vanishes, and the whole regret grows only like $\ln T$, so $R_T/T\to0$: **ETC is a no-regret algorithm for stochastic bandits**, with **logarithmic** (not $\sqrt T$) regret.

---

## 8. Interpreting the bound; the catch (gap-dependent)

* **Logarithmic regret.** Total exploration $T_0^{\ast}$ is only $\frac{2d}{\Delta^2}\ln(T\Delta^2)$: each suboptimal arm is pulled about $\frac2{\Delta^2}\ln(T\Delta^2)=O(\ln T)$ times in expectation. Compare with the adversarial $\sqrt{Td\ln d}$ of EXP3: **more structure (i.i.d.) $\Rightarrow$ better rate.**
* **Dependence on the gap $\Delta$ (second-best arm).** $\Delta=\min_{i\ne i^{\ast}}\Delta_i$ is how far the best arm is from the **second-best**. If two arms are very close ($\Delta$ small), the bound is large ($1/\Delta^2$): you must sample much longer to tell them apart. If the second-best arm is far, little exploration suffices. Intuitively sensible.
* **Why only $\Delta$ (and not each $\Delta_i$) in the exploration length?** Every arm is explored equally ($T_0/d$ times), so the budget must be large enough to resolve the *hardest* comparison, i.e. the smallest gap.
* **The catch: ETC must know $\Delta$** to set $T_0^{\ast}$. Such bounds are called **gap-dependent** (or problem-dependent / instance-dependent).
  * A **lower bound on $\Delta$** can be used instead (use a smaller $\Delta$ $\Rightarrow$ explore more; the guarantee still holds with that value).
  * If the best and second-best arms can be **arbitrarily close** and nothing is known, this fails: you cannot set $T_0$ sensibly.
* **Other practical notes.** Fixed-horizon analysis (extend by doubling); losses in $[0,1]$ (otherwise constants with the range $B$); $T_0$ rounded to a multiple of $d$.

---

## 9. Where next: gap-independent bounds

The lecture closes with the open question: **can we choose $T_0$ without knowing $\Delta$ and still get a sublinear regret bound?** — a **gap-independent** (worst-case over instances) bound. Next lecture.

> **(beyond the lecture, a preview)** The standard answer: use the *two* regimes. Arms with gap $\le\varepsilon$ cost at most $\varepsilon T$ in total; for gaps $>\varepsilon$ the bound above applies with $\Delta\to\varepsilon$. Choosing $T_0\propto\frac{d\ln T}{\varepsilon^2}$ and balancing $\varepsilon T$ against $T_0$ gives $\varepsilon\sim\big(\frac{d\ln T}{T}\big)^{1/3}$ and
> $$R_T=O\Big(T^{2/3}\,(d\ln T)^{1/3}\Big),$$
> sublinear but worse than $\sqrt T$ (checked roughly in the code). Better gap-independent rates need algorithms that explore **adaptively**, not in a fixed block — the algorithms that follow.

---

## 10. Formula table

| # | Concept | Formula | Notes |
|---|---|---|---|
| 1 | Stochastic arm | $\mathbb E[\ell_{t,i}]=\mu_i$ for all $t$; i.i.d. in $t$ | losses in $[0,1]$ |
| 2 | Best arm, gap | $\mu_{i^{\ast}}=\min_i\mu_i$; $\Delta_i=\mu_i-\mu_{i^{\ast}}$ | $\Delta_{i^{\ast}}=0$ |
| 3 | Smallest gap | $\Delta=\min_{i\ne i^{\ast}}\Delta_i$ | second-best arm |
| 4 | Regret (rounds) | $R_T=\mathbb E\sum_t(\mu_{I_t}-\mu_{i^{\ast}})$ | |
| 5 | **Regret decomposition** | $R_T=\sum_i\Delta_i\,\mathbb E[N_i(T)]$ | $N_i=\sum_t\mathbf 1[I_t=i]$ |
| 6 | Pure exploration | $\mathbb E[N_i]=T/d$; $R_T=\frac Td\sum_i\Delta_i$ | linear |
| 7 | Greedy counter-example | $\Pr[\text{bad}]=0.4\cdot0.4=0.16$; $R_T\ge0.032(T-2)$ | means $0.4$ vs $0.6$ |
| 8 | ETC exploration | each arm $m=T_0/d$ times | $T_0=d$: greedy |
| 9 | Empirical mean | $\hat\mu_i=\frac1m\sum_{s\le m}\ell_{s,i}$; $\ \mathbb E\hat\mu_i=\mu_i$ | |
| 10 | Selected arm | $\hat\imath=\arg\min_i\hat\mu_i$ | commit for $T-T_0$ rounds |
| 11 | Expected pulls | $\mathbb E[N_i]=\frac{T_0}d+(T-T_0)\Pr[\hat\imath=i]$ | |
| 12 | Inclusion | $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^{\ast}}\}$ | converse false |
| 13 | Midpoint events | $E_1:\hat\mu_i\le\mu_i-\frac{\Delta_i}2$; $E_2:\hat\mu_{i^{\ast}}\ge\mu_{i^{\ast}}+\frac{\Delta_i}2$ | $A\Rightarrow E_1\cup E_2$ |
| 14 | Union bound | $\Pr[E_1\cup E_2]\le\Pr[E_1]+\Pr[E_2]$ | |
| 15 | Hoeffding (one-sided, $[0,1]$) | $\Pr[\bar X\le\mathbb E\bar X-\varepsilon]\le e^{-2m\varepsilon^2}$ | same for $\ge$ |
| 16 | **Key lemma** | $\Pr[\hat\imath=i]\le2\exp\!\big(-\frac{T_0\Delta_i^2}{2d}\big)$ | $\varepsilon=\Delta_i/2$, $m=T_0/d$ |
| 17 | Regret vs $T_0$ | $R_T\le T_0+2dT\,e^{-T_0\Delta^2/(2d)}$ | uses $\sum\Delta_i\le d$, $\Delta_i\ge\Delta$ |
| 18 | Optimal exploration | $T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)$ | needs $T\Delta^2>1$ |
| 19 | **ETC regret** | $R_T\le\frac{2d}{\Delta^2}\big(1+\ln(T\Delta^2)\big)=O\big(\frac{d\ln T}{\Delta^2}\big)$ | gap-dependent |
| 20 | Pulls per suboptimal arm | $\approx\frac{T_0^{\ast}}{d}=\frac2{\Delta^2}\ln(T\Delta^2)$ | $O(\ln T)$ |
| 21 | Gap-independent ETC *(beyond lecture)* | $R_T=O\big(T^{2/3}(d\ln T)^{1/3}\big)$ | $T_0\propto T^{2/3}$ |

---

## 11. Quiz preparation tips

### 11.1 Definitions to state precisely
* Stochastic bandit (i.i.d. arms, $\mathbb E[\ell_{t,i}]=\mu_i$ for all $t$); best arm; suboptimality gap $\Delta_i$; minimum gap $\Delta$.
* Regret in the stochastic setting and its decomposition $\sum_i\Delta_i\mathbb E[N_i(T)]$.
* Explore-Then-Commit; exploration budget $T_0$; empirical mean; selected arm $\hat\imath$.
* **Gap-dependent** vs **gap-independent** bound.
* Hoeffding's inequality (one-sided, $[0,1]$ range); union bound.

### 11.2 Derivations likely to be asked
1. **Regret decomposition** (group rounds by arm).
2. **ETC expected pulls** $\frac{T_0}d+(T-T_0)\Pr[\hat\imath=i]$.
3. **The $A\Rightarrow B$ midpoint argument** (contrapositive) — be able to draw the line with $\mu_{i^{\ast}}$, midpoint, $\mu_i$.
4. **Lemma** $\Pr[\hat\imath=i]\le2e^{-T_0\Delta_i^2/(2d)}$: inclusion $\to$ midpoint $\to$ union $\to$ Hoeffding.
5. **Optimising $T_0$** and the final $O(d\ln T/\Delta^2)$.
6. **Why greedy / pure exploration fail** (numbers $0.16$, $0.032(T-2)$).

### 11.3 Common traps
* **Loss convention:** best arm has the **smallest** mean; $\Delta_i=\mu_i-\mu_{i^{\ast}}$ (positive). Flip signs for rewards.
* **Inclusion goes one way:** $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^{\ast}}\}$, never the reverse.
* **Don't compare two random variables directly:** introduce the midpoint events so that each empirical mean is compared with **its own** expectation.
* **Hoeffding exponent:** $e^{-2m\varepsilon^2}$ with $\varepsilon=\Delta_i/2$ and $m=T_0/d$ gives $e^{-T_0\Delta_i^2/(2d)}$ (the factor $\tfrac14\cdot2=\tfrac12$). The "2" in front of $e^{\cdots}$ comes from the **union bound** (two events).
* **$m=T_0/d$ pulls *per arm*** (not $T_0$): the exponent contains $T_0/d$.
* **Which gap in $T_0^{\ast}$:** the **minimum** gap $\Delta$ (second-best arm), not $\Delta_i$ of a particular arm.
* **$\ln(T\Delta^2)$, not $\ln T$,** in $T_0^{\ast}$ (needs $T\Delta^2>1$); in $O(\cdot)$ it becomes $\ln T$.
* **The final bound has $d$ in the numerator and $\Delta^2$ in the denominator** (and not $\Delta$).
* **Gap-dependent:** you need $\Delta$ (or a lower bound) to run ETC with the optimal $T_0$. This is the main limitation; the question for next time.
* **ETC is not adaptive:** exploration is a fixed block, exploitation a fixed block; a wrong commitment is never revisited.
* **Exploration pulls are not wasted in the sense of information** but they are in the sense of regret: every exploration pull of arm $i$ costs $\Delta_i$.
* **Equivalent forms:** pure exploration is $T_0=T$; greedy is $T_0=d$.

### 11.4 Quick numeric practice patterns
* $d=5$, $\Delta=0.15$, $T=20000$: $T\Delta^2=450$, $T_0^{\ast}=\frac{10}{0.0225}\ln450\approx2715$ (so each arm $\approx543$ times), bound $\frac{10}{0.0225}(1+\ln450)\approx3160$.
* $d=2$, $\Delta=0.2$, $T=10^4$: $T\Delta^2=400$; $T_0^{\ast}=\frac{4}{0.04}\ln400\approx599$; bound $100\,(1+5.99)\approx699$.
* Probability bound for $T_0=200$, $d=5$, $\Delta_i=0.3$: $2e^{-200\cdot0.09/10}=2e^{-1.8}\approx0.33$.
* Doubling $T$ adds only $\frac{2d}{\Delta^2}\ln2$ to the bound (logarithmic growth).

---

## 12. Self-test questions with answers

**Q1.** What distinguishes stochastic from adversarial bandits, and what does it allow?
**A.** Each arm has a fixed distribution (i.i.d. samples, mean $\mu_i$ not depending on $t$); the past is informative about the future, so you can learn which arm is best.

**Q2.** Derive $R_T=\sum_i\Delta_i\mathbb E[N_i(T)]$.
**A.** $R_T=\mathbb E\sum_t(\mu_{I_t}-\mu_{i^{\ast}})$; group rounds by the arm pulled: each pull of $i$ contributes $\Delta_i$.

**Q3.** Why does this decomposition not exist in the adversarial setting?
**A.** There, losses are not i.i.d. with a fixed mean, so there is no per-arm gap that is constant across rounds.

**Q4.** Describe ETC.
**A.** Pull each arm $T_0/d$ times; compute empirical means; commit to the arm with the smallest one for the remaining $T-T_0$ rounds.

**Q5.** How is ETC related to greedy and to pure exploration?
**A.** $T_0=d$ is greedy; $T_0=T$ is pure (uniform) exploration.

**Q6.** Why is $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^{\ast}}\}$ but not conversely?
**A.** If $i$ is chosen it beats $i^{\ast}$ empirically; but $i$ beating $i^{\ast}$ doesn't make it the minimum, another arm $j$ may be smaller.

**Q7.** Prove $A\Rightarrow B$.
**A.** If both $\hat\mu_i>\mu_i-\frac{\Delta_i}2$ and $\hat\mu_{i^{\ast}}<\mu_{i^{\ast}}+\frac{\Delta_i}2$, subtracting gives $\hat\mu_i-\hat\mu_{i^{\ast}}>\Delta_i-\Delta_i=0$, so $A$ fails.

**Q8.** Why introduce $B$ at all?
**A.** $A$ compares two random quantities, which concentration inequalities cannot handle directly; $B$ compares each empirical mean with its own expectation.

**Q9.** State the lemma on $\Pr[\hat\imath=i]$ and name each step.
**A.** $\Pr[\hat\imath=i]\le2\exp(-T_0\Delta_i^2/(2d))$: inclusion $\to$ $A\Rightarrow B$ $\to$ union bound $\to$ Hoeffding with $\varepsilon=\Delta_i/2$, $m=T_0/d$.

**Q10.** Show $\mathbb E[\hat\mu_i]=\mu_i$.
**A.** Linearity of expectation over the $m$ i.i.d. pulls, each with mean $\mu_i$; the $\frac1m$ cancels the sum of $m$ copies.

**Q11.** What is the regret bound in terms of $T_0$?
**A.** $R_T\le T_0+2dT\,e^{-T_0\Delta^2/(2d)}$.

**Q12.** Derive $T_0^{\ast}$ and the final regret.
**A.** Setting the derivative to zero gives $e^{-T_0\Delta^2/(2d)}=1/(T\Delta^2)$, so $T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)$ and $R_T\le\frac{2d}{\Delta^2}(1+\ln(T\Delta^2))$.

**Q13.** How does the gap $\Delta$ affect the exploration length and why?
**A.** $T_0^{\ast}\propto1/\Delta^2$: close competitors need many samples to be told apart; far-apart arms need few.

**Q14.** What is the main drawback of the ETC bound?
**A.** It is gap-dependent: $T_0^{\ast}$ needs $\Delta$ (or a lower bound on it); if unknown or arbitrarily small there is no sensible setting.

**Q15.** Compare ETC's rate with EXP3's.
**A.** ETC (stochastic, gap known): $O(d\ln T/\Delta^2)$ — logarithmic in $T$; EXP3 (adversarial): $O(\sqrt{Td\ln d})$. The i.i.d. structure buys a better rate in $T$.

**Q16.** What does a bad commitment cost?
**A.** $\Delta_{\hat\imath}$ in every one of the $T-T_0$ commit rounds — linear in $T$; hence its probability must be $\approx1/T$ or smaller (that is what the exponential bound and the choice of $T_0^{\ast}$ achieve: $e^{-T_0^{\ast}\Delta^2/(2d)}=1/(T\Delta^2)$).

---

## 13. Lecture slips / things to double-check

1. **Repeated segment.** The last third of the file repeats the "pure exploration / pure greedy" lecture already in the Week 8 notes. The first third repeats (and slightly extends) the stochastic-bandit introduction recalled at the end of the Week 8 file. They are consolidated here and in Week 8.
2. **"$T_0$ divides $d$".** The lecture says "assume $T_0$ divides $d$"; it means **$d$ divides $T_0$** (so that $T_0/d$ is an integer).
3. **Constants dropped.** The lecture ends with "$O(d\ln T/\Delta^2)$"; the explicit chain gives $\frac{2d}{\Delta^2}(1+\ln(T\Delta^2))$ (§7). The lecture bounds $\sum_{i\ne i^{\ast}}\Delta_i\le d$ (really $d-1$) and uses $T-T_0\le T$.
4. **Replacing $\Delta_i$ by $\Delta$.** In the transcript the lecturer momentarily keeps "$\Delta_i$" in the exponent and then switches to $\Delta=\min_i\Delta_i$ and corrects himself ("this should be $\Delta$"). The replacement is valid because $e^{-T_0\Delta_i^2/(2d)}\le e^{-T_0\Delta^2/(2d)}$ for $\Delta_i\ge\Delta$ (§6.8).
5. **Event notation.** The transcript's rearrangement for the contrapositive is partly garbled (it writes things like "$\mu_i-\mu_{i^{\ast}}$ is less than ..."); the clean version is in §6.3: subtract the two negated inequalities to get $\hat\mu_i-\hat\mu_{i^{\ast}}>0$.
6. **Strict vs non-strict.** The lecture writes $\hat\mu_i<\hat\mu_{i^{\ast}}$ in places and $\le$ in others (tie-breaking). Using $\le$ is the safe choice; the bound is unchanged.
7. **Hoeffding is stated without proof**, and only for $[0,1]$-valued losses; for losses in $[0,B]$ the exponent carries $1/B^2$. The lecture treats it as a prerequisite.
8. **"Regret equals" vs "at most".** The lecture first writes an equality, then upper-bounds $(T-T_0)\le T$; the final statement is an upper bound.
9. **Condition $T\Delta^2>1$** for $T_0^{\ast}>0$ is not mentioned in the lecture. (If $T\Delta^2\le1$ the trivial bound $R_T\le\Delta T\le1/\Delta$ is already tiny.)
10. **Gap-independent preview (§9).** The $T^{2/3}$ rate is **not** in this lecture (it ends with the question); it is a known result I added, flagged as beyond the lecture.

---

## 14. Runnable verification code

Checks numerically: the contrapositive step $\neg B\Rightarrow\neg A$ on 200,000 random instances; the lemma $\Pr[\hat\imath=i]\le2e^{-T_0\Delta_i^2/(2d)}$ by Monte Carlo; that the closed-form $T_0^{\ast}$ equals the numerical minimiser of $T_0+2dTe^{-T_0\Delta^2/(2d)}$ and gives $\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$; ETC's simulated regret against the bound (with logarithmic growth in $T$); that ETC with $T_0=d$ (greedy) has regret growing linearly; and, beyond the lecture, a gap-independent ETC with $T_0\sim T^{2/3}$. Requires `numpy` and `scipy`. Save as `verify_w9.py` and run `python verify_w9.py`.

```python
"""Runnable sanity checks for SDM Week 9: stochastic bandits and Explore-Then-Commit (ETC)."""
import numpy as np
from scipy.optimize import minimize_scalar
rng = np.random.default_rng(5)

# ---------- 1. Contrapositive step:  (not B)  =>  (not A)   [pure algebra, checked on random numbers] ----------
viol = 0
for _ in range(200000):
    mu_star, gap = rng.random() * 0.5, rng.random() * 0.5 + 1e-6
    mu_i = mu_star + gap
    hat_i, hat_star = rng.random() * 1.2 - 0.1, rng.random() * 1.2 - 0.1
    notB = (hat_i > mu_i - gap / 2) and (hat_star < mu_star + gap / 2)
    if notB and not (hat_i > hat_star): viol += 1             # not B must force  mu_hat_i > mu_hat_star  (i.e. not A)
print(f"[A => B] counter-examples to 'not B => not A' in 200000 random trials: {viol}")
assert viol == 0

# ---------- 2. Regret decomposition  R_T = sum_i Delta_i E[N_i]  and ETC implementation ----------
mu = np.array([0.30, 0.45, 0.50, 0.60, 0.70])                 # loss means; arm 0 is best
d = len(mu); gaps = mu - mu.min(); istar = int(np.argmin(mu)); Dmin = np.min(gaps[gaps > 0])

def etc(T, T0, rng):
    """Explore-Then-Commit: each arm T0/d times, then commit to arm with smallest empirical mean. Returns (N, chosen arm)."""
    m = T0 // d
    N = np.zeros(d, int); means = np.zeros(d)
    for i in range(d):
        means[i] = (rng.random(m) < mu[i]).mean(); N[i] += m   # Bernoulli(mu_i) losses
    ihat = int(np.argmin(means))                                # ties -> smallest index
    N[ihat] += T - m * d
    return N, ihat

# ---------- 3. P(ihat = i) <= 2 exp(-T0 Delta_i^2 / (2d))   (union bound + one-sided Hoeffding) ----------
T0 = 200
cnt = np.zeros(d)
R = 20000
for _ in range(R):
    _, ih = etc(1000, T0, rng); cnt[ih] += 1
print("[P(ihat=i)]  arm | empirical | bound 2exp(-T0 Delta^2/2d)")
for i in range(d):
    if i == istar: continue
    b = 2 * np.exp(-T0 * gaps[i] ** 2 / (2 * d))
    print(f"             {i:3d} | {cnt[i]/R:9.4f} | {min(b,1):9.4f}")
    assert cnt[i] / R <= b + 3 * np.sqrt(b / R) + 1e-3

# ---------- 4. Optimal exploration budget:  T0* = (2d/Delta^2) ln(T Delta^2),  bound (2d/Delta^2)(1 + ln(T Delta^2)) ----------
T = 20000
f = lambda t0: t0 + 2 * d * T * np.exp(-t0 * Dmin ** 2 / (2 * d))
t0_closed = 2 * d / Dmin ** 2 * np.log(T * Dmin ** 2)
res = minimize_scalar(f, bounds=(1, T), method="bounded", options={"xatol": 1e-9})
print(f"[T0*] Delta = {Dmin:.2f}: closed form {t0_closed:.1f}, numeric argmin {res.x:.1f};  min value {res.fun:.1f} vs (2d/D^2)(1+ln(T D^2)) = {2*d/Dmin**2*(1+np.log(T*Dmin**2)):.1f}")
assert abs(res.x - t0_closed) / t0_closed < 1e-3
assert np.isclose(res.fun, 2 * d / Dmin ** 2 * (1 + np.log(T * Dmin ** 2)), rtol=1e-3)

# ---------- 5. ETC regret vs the gap-dependent bound; logarithmic growth in T ----------
print("[ETC regret]     T | T0 used | mean regret | bound (2d/D^2)(1+ln(T D^2)) | regret / ln T")
for T in (2000, 10000, 50000, 250000):
    T0 = int(np.ceil(2 * d / Dmin ** 2 * np.log(T * Dmin ** 2) / d) * d)
    regs = []
    for _ in range(300):
        N, _ih = etc(T, T0, rng); regs.append(np.dot(gaps, N))            # pseudo-regret sum_i Delta_i N_i
    bound = 2 * d / Dmin ** 2 * (1 + np.log(T * Dmin ** 2))
    print(f"                 {T:7d} | {T0:7d} | {np.mean(regs):11.1f} | {bound:27.1f} | {np.mean(regs)/np.log(T):8.1f}")
    assert np.mean(regs) <= bound

# ---------- 6. ETC with T0 = d is exactly the greedy algorithm (each arm once): linear regret ----------
T = 50000; regs = [np.dot(gaps, etc(T, d, rng)[0]) for _ in range(2000)]
print(f"[ETC with T0=d (greedy)] mean regret = {np.mean(regs):.0f}, regret/T = {np.mean(regs)/T:.4f}  (does not vanish)")
assert np.mean(regs) / T > 0.01

# ---------- 7. Gap-independent version (beyond the lecture): T0 ~ T^(2/3) (d ln T)^(1/3) gives ~ T^(2/3) regret ----------
print("[gap-independent ETC]  T | T0 | mean regret | T^(2/3) (d ln T)^(1/3)")
for T in (10000, 100000):
    T0 = int(np.ceil(2 * T ** (2 / 3) * (d * np.log(T)) ** (1 / 3) / d) * d)
    regs = [np.dot(gaps, etc(T, T0, rng)[0]) for _ in range(300)]
    print(f"                       {T:7d} | {T0:6d} | {np.mean(regs):11.1f} | {T**(2/3)*(d*np.log(T))**(1/3):10.1f}")
print("All checks passed.")

```

**Expected output** (Monte-Carlo numbers vary slightly with the seed/NumPy version; the assertions are what matter)

```text
[A => B] counter-examples to 'not B => not A' in 200000 random trials: 0
[P(ihat=i)]  arm | empirical | bound 2exp(-T0 Delta^2/2d)
               1 |    0.0638 |    1.0000
               2 |    0.0168 |    0.8987
               3 |    0.0010 |    0.3306
               4 |    0.0000 |    0.0815
[T0*] Delta = 0.15: closed form 2715.2, numeric argmin 2715.2;  min value 3159.7 vs (2d/D^2)(1+ln(T D^2)) = 3159.7
[ETC regret]     T | T0 used | mean regret | bound (2d/D^2)(1+ln(T D^2)) | regret / ln T
                    2000 |    1695 |       355.9 |                      2136.3 |     46.8
                   10000 |    2410 |       506.1 |                      2851.6 |     54.9
                   50000 |    3125 |       656.2 |                      3566.9 |     60.7
                  250000 |    3840 |       806.4 |                      4282.2 |     64.9
[ETC with T0=d (greedy)] mean regret = 2623, regret/T = 0.0525  (does not vanish)
[gap-independent ETC]  T | T0 | mean regret | T^(2/3) (d ln T)^(1/3)
                         10000 |   3330 |       699.3 |     1663.7
                        100000 |  16640 |      3494.4 |     8318.6
All checks passed.
```

---
*End of Week 9 notes.*
