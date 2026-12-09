# Sequential Decision Making — Week 10 Notes
**Gap-Independent ETC ($T^{2/3}$), Known-Gap vs Unknown-Gap (Min–Max vs Max–Min), and $\varepsilon$-Greedy**

> Continuation of Weeks 1–9. Built from lecture transcript Week_10 (two lectures).
> Math is GitHub-flavoured LaTeX (`$...$`, `$$...$$`).
> Notation (as in Week 9): $d$ arms, horizon $T$, loss means $\mu_i$, $i^{\ast}=\arg\min\mu_i$, gaps $\Delta_i=\mu_i-\mu_{i^{\ast}}$, $\Delta=\min_{i\ne i^{\ast}}\Delta_i$, exploration budget $T_0$ (total, over all arms; $T_0/d$ pulls per arm), $\hat\mu_i$ empirical means, $\hat\imath=\arg\min_i\hat\mu_i$, $\varepsilon_t$ = exploration probability, $\ln$ = natural log. Losses lie in $[0,1]$.
>
> **Source structure.** (1) Lecture on **gap-independent ETC**: the "game" view, the adversary's best gap, the player's best budget, the intuition, and the comparison with the known-gap worst case (for $d=2$). (2) Lecture on **$\varepsilon$-greedy** (interleaved exploration), whose regret is **stated without proof**. Items not in the lecture are marked **(beyond the lecture)**.

---

## Table of Contents
1. [One-page summary](#1-one-page-summary)
2. [Recap: ETC is gap-dependent](#2-recap-etc-is-gap-dependent)
3. [Goal: a gap-independent bound, and the "game" view](#3-goal-a-gap-independent-bound-and-the-game-view)
4. [Gap-independent analysis of ETC](#4-gap-independent-analysis-of-etc)
5. [Intuition: why the adversary picks $\Delta^{\ast}\approx T^{-1/3}$](#5-intuition-why-the-adversary-picks-delta-approx-t-13)
6. [The known-gap worst case ($d=2$): $O(\sqrt T)$](#6-the-known-gap-worst-case-d2-osqrt-t)
7. [The gap between the two: min–max $\neq$ max–min](#7-the-gap-between-the-two-minmax--maxmin)
8. [Why a better algorithm should exist: adaptivity](#8-why-a-better-algorithm-should-exist-adaptivity)
9. [$\varepsilon$-greedy: interleaving exploration and exploitation](#9-varepsilon-greedy-interleaving-exploration-and-exploitation)
10. [Formula table](#10-formula-table)
11. [Quiz preparation tips](#11-quiz-preparation-tips)
12. [Self-test questions with answers](#12-self-test-questions-with-answers)
13. [Lecture slips / things to double-check](#13-lecture-slips--things-to-double-check)
14. [Runnable verification code](#14-runnable-verification-code)

---

## 1. One-page summary

| Topic | Key facts |
|---|---|
| **ETC, gap-dependent (Week 9)** | If $\Delta$ is known, set $T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)$: $R_T\le\frac{2d}{\Delta^2}(1+\ln T\Delta^2)=O(\frac{d\ln T}{\Delta^2})$ |
| **Today's question** | Can we set $T_0$ **without knowing $\Delta$** and still get sublinear regret? ($\Rightarrow$ **gap-independent** bound) |
| **Game view** | *Gap-dependent:* adversary picks $\Delta$ first, algorithm responds with $T_0(\Delta)$ — **max–min**. *Gap-independent:* algorithm picks $T_0$ first, adversary replies with the worst $\Delta$ — **min–max** (the harder world) |
| **Starting bound (before tuning)** | $R_T\le T_0+2T\sum_{i\ne i^{\ast}}\Delta_i\,e^{-T_0\Delta_i^2/(2d)}$ (uses $\sum_{i\ne i^{\ast}}\Delta_i\le d$ for the first term) |
| **Adversary's best gap** | maximise $x\,e^{-T_0x^2/(2d)}$ $\Rightarrow$ $x^{\ast}=\sqrt{d/T_0}$ for **every** suboptimal arm; max value $\sqrt{d/T_0}\,e^{-1/2}$ |
| **Worst-case bound for budget $T_0$** | $R_T\le T_0+\dfrac{2\,T\,d^{3/2}}{\sqrt{e}\,\sqrt{T_0}}$ |
| **Player's best budget** | $T_0^{\ast}=e^{-1/3}\,d\,T^{2/3}$ (so each arm is explored $\approx e^{-1/3}T^{2/3}$ times) |
| **Gap-independent ETC regret** | $R_T\le3e^{-1/3}\,d\,T^{2/3}=\mathbf{O(d\,T^{2/3})}$ — **sublinear** but worse than $\sqrt T$ |
| **Adversary's resulting gap** | $\Delta^{\ast}=\sqrt{d/T_0^{\ast}}=e^{1/6}\,T^{-1/3}$ — a "sweet spot" (not too small, not too large) |
| **Known-gap worst case ($d=2$)** | $R_T\le\min\{\tfrac2\Delta(1+\ln T\Delta^2),\ T\Delta\}$; adversary maximises at $x=T\Delta^2$ with $x=2(1+\ln x)$, $x^{\ast}\approx5.36$ $\Rightarrow$ $R_T\le\sqrt{5.36}\sqrt T\approx2.3\sqrt T=\mathbf{O(\sqrt T)}$ |
| **Conclusion** | knowing the gap: $O(\sqrt T)$ worst case; not knowing it: $O(T^{2/3})$. **There is a price for ignorance** $\Rightarrow$ ETC is **not optimal**; look for better algorithms |
| **Why hope for better** | ETC explores **blindly and uniformly**, even arms that already look terrible; an **adaptive** algorithm could drop clearly bad arms early |
| **$\varepsilon$-greedy** | at round $t$: with probability $1-\varepsilon_t$ play $\arg\min_j\hat\mu_j(t-1)$, with probability $\varepsilon_t$ play a **uniform random arm**. Exploration is **interleaved** and its rate **decays**; $\sum_t\varepsilon_t$ plays the role of $T_0$ |
| **$\varepsilon$-greedy regret** (stated, not proved) | gap-dependent: $\log T$-type (with the gap known to tune $\varepsilon_t$); gap-independent: $T^{2/3}$-type with $\varepsilon_t\propto t^{-1/3}$ — **same story as ETC** |
| **Moral** | Interleaving alone does not help: the exploration decision ignores how arms are performing. Need algorithms that **use the observed performance to decide what to explore** |

**Five ideas to remember**
1. **Order of moves matters:** knowing $\Delta$ is like moving second ($\sqrt T$); not knowing it is like moving first ($T^{2/3}$). Min–max $\ne$ max–min here.
2. The adversary's best gap balances two effects: too small a gap $\Rightarrow$ wrong commitment is likely but **cheap**; too large $\Rightarrow$ wrong commitment is **expensive** but unlikely. The sweet spot is $\Delta^{\ast}\sim T^{-1/3}$.
3. **Tuning recipe repeated:** write the bound as (exploration cost) + (cost of wrong commitment), maximise over the adversary's parameter, then minimise over yours.
4. ETC's weakness is **uniform, non-adaptive exploration**; $\varepsilon$-greedy has the same weakness in a different shape.
5. A good algorithm should achieve $O(\log T)$ if gaps are large **and** $O(\sqrt T)$ in the worst case, **without knowing the gap**.

---

## 2. Recap: ETC is gap-dependent

**ETC($T_0$).** Pull each arm $T_0/d$ times, then commit to $\hat\imath=\arg\min_i\hat\mu_i$ for the remaining $T-T_0$ rounds.

**Gap-dependent bound (Week 9).** With $\Delta=\min_{i\ne i^{\ast}}\Delta_i$ **known**, choosing $T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)$ gives
$$R_T\le\frac{2d}{\Delta^2}\big(1+\ln(T\Delta^2)\big)=O\Big(\frac{d\ln T}{\Delta^2}\Big)\quad(\text{logarithmic in }T).$$

**The catch.** $T_0^{\ast}$ depends on $\Delta$, the gap between the best and the second-best arm, which is typically **unknown** in practice. Such a bound is called **gap-dependent** (problem-dependent).

---

## 3. Goal: a gap-independent bound, and the "game" view

> **Question.** Can we choose $T_0$ **independently of $\Delta$** (no knowledge of any suboptimality gap) and still get a sublinear regret bound?

### 3.1 Starting point: the regret before any tuning
For every suboptimal arm, exploration costs $\Delta_i\cdot\frac{T_0}{d}$, and the arm wins the exploration with probability at most $2e^{-T_0\Delta_i^2/(2d)}$ (Hoeffding, Week 9), after which it is played for at most $T$ rounds:

$$
R_T \leq
\sum_{i \neq i^{\ast}} \Delta_i \frac{T_0}{d}
+
2T \sum_{i \neq i^{\ast}} \Delta_i
\exp\left(-\frac{T_0 \Delta_i^2}{2d}\right)
$$

Since the means lie in $[0,1]$, every gap is $\le1$ and $\sum_{i\ne i^{\ast}}\Delta_i\le d-1\le d$, so the first term is at most $T_0$:

$$
R_T \leq
T_0 +
2T \sum_{i \neq i^{\ast}} \Delta_i
\exp\left(-\frac{T_0 \Delta_i^2}{2d}\right)
$$

This holds for any $T_0$ and any gaps; it has **not** been tuned yet.

### 3.2 The game view
Treat the problem as a game between the **player** (algorithm; controls $T_0$) and the **adversary** (nature; controls the gaps $\Delta_i$, i.e. the means).

| | **Gap-dependent (last time)** | **Gap-independent (today)** |
|---|---|---|
| Who moves first | **adversary** fixes $\Delta$ | **player** fixes $T_0$ |
| Who responds | player chooses $T_0(\Delta)$ knowing $\Delta$ | adversary chooses the worst $\Delta(T_0)$ knowing $T_0$ |
| Player's goal | minimise regret | minimise regret |
| Adversary's goal | maximise regret | maximise regret |
| Value | $\displaystyle\max_\Delta\ \min_{T_0}\ R_T$ (**max–min**) | $\displaystyle\min_{T_0}\ \max_\Delta\ R_T$ (**min–max**) |

* In the gap-dependent analysis, the algorithm *best-responds* to whatever $\Delta$ is announced. We did **not** ask how bad the regret can get if the adversary chooses $\Delta$ to hurt us the most; that comes in §6.
* In the gap-independent case the adversary sees the finished algorithm (including $T_0$) and picks the **worst** $\Delta$: a tougher world, so expect a worse bound.

---

## 4. Gap-independent analysis of ETC

### 4.1 Step 1: the adversary's best response to a fixed $T_0$
Given $T_0$, the adversary maximises (2). The term $T_0$ is out of its control (uniform exploration); the adversary controls each $\Delta_i$ in the sum. The sum has $d-1$ terms, one parameter each, so it maximises **each term separately**. Define

$$
h(x)=x\,e^{-T_0x^2/(2d)},\qquad x\in(0,1].
$$

$$
h'(x)=e^{-T_0x^2/(2d)}\Big(1-\frac{T_0}{d}x^2\Big)=0\ \Longrightarrow\ \boxed{\ x^{\ast}=\sqrt{\frac d{T_0}}\ }
$$

(the exponential never vanishes, so only the bracket can; $x^{\ast}\le1$ whenever $T_0\ge d$). Then

$$
h(x^{\ast})=\sqrt{\frac d{T_0}}\,e^{-1/2}=\sqrt{\frac{d}{e\,T_0}} .
$$

**Meaning:** the worst case is *every* suboptimal arm sitting exactly $\sqrt{d/T_0}$ above the best one.

### 4.2 Step 2: worst-case regret for the chosen $T_0$
Substituting into (2) with $d-1\le d$ identical terms:

$$
R_T \leq
T_0 + 2T d \sqrt{\frac{d}{eT_0}}=
T_0 + \frac{2T d^{3/2}}{\sqrt{e}} T_0^{-1/2}=: g(T_0)
$$

This is the **worst possible regret of ETC with exploration budget $T_0$, over all instances**; it no longer depends on any gap.

### 4.3 Step 3: the player's best budget
The player picks $T_0$ to **minimise** $g$. With $C=\frac{2Td^{3/2}}{\sqrt e}$:

$$
g'(T_0)=1-\frac C2\,T_0^{-3/2}=0\ \Longrightarrow\ T_0^{3/2}=\frac C2=\frac{T\,d^{3/2}}{\sqrt e}
\ \Longrightarrow\ \boxed{\ T_0^{\ast}=e^{-1/3}\,d\,T^{2/3}\ }
$$

(convex, so a minimum; the lecture mentions checking the second derivative). In words: the **total** exploration budget is $\Theta(d\,T^{2/3})$, i.e. **each arm is pulled about $e^{-1/3}T^{2/3}$ times** in the exploration phase (round up to an integer; it doesn't change the order). The commit phase gets the remaining $T-T_0^{\ast}$ rounds.

### 4.4 Step 4: the resulting regret
Plug $T_0^{\ast}$ back into (3):

$$
\begin{aligned}
T_0^{\ast}&=e^{-1/3}\,d\,T^{2/3},\\
\frac{2Td^{3/2}}{\sqrt e}\,(T_0^{\ast})^{-1/2}
&=\frac{2Td^{3/2}}{e^{1/2}}\cdot e^{1/6}d^{-1/2}T^{-1/3}=2\,e^{-1/3}\,d\,T^{2/3}.
\end{aligned}
$$

So the two terms are in ratio $1:2$ (not equal, because $T_0$ appears with different powers) and

$$
\boxed{\ R_T(\text{ETC, no gap knowledge})\ \le\ 3\,e^{-1/3}\,d\,T^{2/3}=O\big(d\,T^{2/3}\big)\ }
$$

* **Sublinear:** $R_T/T=O(T^{-1/3})\to0$. We now have a **no-regret** algorithm that needs **no knowledge of the problem instance**.
* Doubling trick extends it to an unknown horizon.
* **Worse than $\sqrt T$**: an exponent $2/3>1/2$.
* The bound holds for *every* $\Delta_i\in[0,1]$, which is what "gap-independent" means.
* (Checked numerically in the code. The bound is an **upper** bound; the actual regret is typically several times smaller.)

---

## 5. Intuition: why the adversary picks $\Delta^{\ast}\approx T^{-1/3}$

After the player commits to $T_0^{\ast}$, the adversary's gap is

$$
\Delta^{\ast}=\sqrt{\frac d{T_0^{\ast}}}=\sqrt{\frac{d}{e^{-1/3}dT^{2/3}}}=e^{1/6}\,T^{-1/3}=\Theta\big(T^{-1/3}\big).
$$

Why not an even smaller gap, "to make arms indistinguishable"? Two competing effects:

| Adversary's choice | Chance of committing to the wrong arm | Cost per commit round if wrong | Net effect |
|---|---|---|---|
| **$\Delta$ very small** | high (arms nearly indistinguishable) | tiny ($\Delta_{\hat\imath}\approx0$) | regret small: a wrong arm is nearly as good |
| **$\Delta$ very large** | exponentially small ($e^{-T_0\Delta^2/2d}$) | large | regret small: the algorithm almost never errs |
| **$\Delta\approx T^{-1/3}$** | moderate | moderate | **worst case** |

* The adversary's goal is not to make the algorithm pick the wrong arm but to make it **suffer regret**; that needs *both* a non-negligible chance of error *and* a non-negligible cost.
* The sweet spot is a $\Delta$ that matches the resolution of the algorithm's exploration: $\Delta\approx\sqrt{d/T_0}$ is exactly the accuracy of an average built from $T_0/d$ samples.

---

## 6. The known-gap worst case ($d=2$): $O(\sqrt T)$

Now the other order of play: **adversary first** (announces $\Delta$), **player second** (best response $T_0^{\ast}(\Delta)$). How bad can the adversary make it?

### 6.1 The two bounds that always hold
For $d=2$ there is one suboptimal arm with gap $\Delta$, so $\sum_{i\ne i^{\ast}}\Delta_i=\Delta$:

* **Tuned ETC bound** (Week 9, before multiplying out): $\ R_T\le\dfrac{2(1+\ln(T\Delta^2))}{\Delta}$ (the $\frac{2d}{\Delta^2}(\cdots)$ bound with $\Delta_i\to\Delta$ and $d\to$ the actual sum $\Delta$).
* **Trivial bound:** even if you pull the suboptimal arm in *every* round, you lose $\Delta$ per round: $\ R_T\le T\Delta$.

Hence

$$
R_T \leq
\min\left\{
\frac{2\left(1+\ln(T\Delta^2)\right)}{\Delta},
T\Delta
\right\}
$$

(The first bound blows up as $\Delta\to0$; the second caps it.)

### 6.2 Maximising over the adversary's $\Delta$
Substitute $x=T\Delta^2$, i.e. $\Delta=\sqrt{x/T}$:

$$
R_T \leq
\sqrt{T}\cdot
\min\left\{
\frac{2(1+\ln x)}{\sqrt{x}},
\sqrt{x}
\right\}
$$

* $\sqrt x$ is **increasing** in $x$; $\frac{2(1+\ln x)}{\sqrt x}$ is **decreasing** (for $x$ beyond a small value).
* The adversary wants the **minimum of the two to be as large as possible**, which happens where they **cross**:
* 
$$
\frac{2(1+\ln x)}{\sqrt x}=\sqrt x\ \Longleftrightarrow\ x^{\ast}=2\left(1+\ln x^{\ast}\right)\ \Longrightarrow\ x^{\ast}\approx5.36 .

$$

So the worst gap is $\Delta^{\ast}=\sqrt{x^{\ast}/T}\approx\dfrac{2.3}{\sqrt T}$ and the worst regret is

$$
\boxed{\ R_T\le\sqrt{x^{\ast}}\,\sqrt T\approx2.3\sqrt T=O(\sqrt T)\ \ (\text{for }d=2,\ \Delta\text{ known})\ }
$$

(Numerically $x^{\ast}=5.3567$; checked in the code.)

### 6.3 What the tuned algorithm does at that worst gap
$T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)=\frac{4T}{x^{\ast}}\ln x^{\ast}\approx1.25\,T$: more than the horizon, so the algorithm **explores throughout** and its regret is then $\approx\frac T2\Delta$, below the cap $T\Delta$. (The lecture notes that $T_0^{\ast}$ is "of order $T$" at this gap.)

---

## 7. The gap between the two: min–max $\neq$ max–min

| Order of play | Meaning | Worst-case regret of ETC |
|---|---|---|
| **Adversary first, player second** (gap known) | player tunes $T_0$ to $\Delta$ | $O(\sqrt T)$ (shown for $d=2$) |
| **Player first, adversary second** (gap unknown) | player must hedge against every $\Delta$ | $O(d\,T^{2/3})$ (shown for general $d$) |

* "If it so happened that min–max = max–min we would be happy: not knowing the gap would cost nothing." **It is not so** for ETC: $T^{2/3}\gg T^{1/2}$.
* **Interpretation.** The algorithm pays a **price for not knowing the gap** (a polynomially worse rate in $T$).
* Both statements are **upper bounds on ETC's regret** proved in the lecture; the lecture does not prove that $T^{2/3}$ is unavoidable *for ETC* (it is a known fact **(beyond the lecture)** that uniform-exploration ETC cannot do better in the worst case).
* **Open question:** is there a **better algorithm** that does not need the gap yet achieves $O(\sqrt T)$ in the worst case (matching the known-gap worst case) **and** $O(\log T)$-type bounds when the gaps are large?

---

## 8. Why a better algorithm should exist: adaptivity

* ETC's exploration phase is **blind**: every arm gets the same $\Theta(T^{2/3})$ pulls, **designed for the worst-case adversary**, regardless of what the data say.
* If the instance is *not* worst-case, information gathered **during** exploration may already show it (e.g. one arm is clearly terrible after a few pulls), yet ETC still explores that arm $\Theta(T^{2/3})$ times: **wasteful**.
* **Proposed direction.** Track how arms perform as you go, and **eliminate** an arm once there is **high confidence** that it cannot be the best (or accept a very small probability of error). Concentration inequalities give such confidence.
* **Target:** an algorithm that
  1. if the gap is large, quickly stops exploring bad arms ($\log T$-type regret);
  2. if the gap is tiny, still has a worst-case regret matching the known-gap worst case ($\sqrt T$-type);
  3. **needs no knowledge of the gap**.
* "Optimal" here means optimal **rate in $T$** (not zero regret). ETC is sublinear but **not optimal**.

---

## 9. $\varepsilon$-greedy: interleaving exploration and exploitation

### 9.1 Motivation
ETC's other flaw: **all exploration first, all exploitation after**; once committed you never revisit the choice. So try to **interleave**: never commit forever, keep exploring throughout, but explore **less and less** as information accumulates.

### 9.2 The algorithm
Play each arm once (first $d$ rounds). Then, for each round $t=d+1,\dots,T$:

1. **Greedy choice:** $\hat\imath_t=\arg\min_{j\in[d]}\hat\mu_j(t-1)$, with $\hat\mu_j(t-1)$ the empirical mean loss of arm $j$ over the rounds up to $t-1$.
2. Toss a coin with heads probability $\varepsilon_t$ (independent each round):
   * **heads (prob. $\varepsilon_t$):** **explore** — play an arm chosen **uniformly** from $[d]$;
   * **tails (prob. $1-\varepsilon_t$):** **exploit** — play $\hat\imath_t$.
3. Observe the loss; update the empirical means.

* $\varepsilon_t$ may **change with $t$** (a "schedule"); e.g. $\varepsilon_t=t^{-\alpha}$ is a polynomially decaying exploration rate.
* **Not the same as the greedy algorithm** of Week 8: here the greedy arm can change as the empirical means change (no permanent commitment), and there is always a chance to explore.
* **Not the same as ETC:** no separate phases.

### 9.3 Relation to ETC's budget
Expected number of exploratory rounds $=\sum_{t=1}^T\varepsilon_t$. This plays **the role of $T_0$**: choosing the schedule is the analogue of choosing $T_0$.

$$
\text{e.g. }\varepsilon_t=t^{-1/3}\ \Rightarrow\ \sum_{t\le T}\varepsilon_t\approx\tfrac32T^{2/3}\quad(\text{same order as }T_0^{\ast}\propto T^{2/3}).
$$

*(The sum is a simple integral estimate, checked numerically in the code.)*

### 9.4 Regret (stated in the lecture, **not proved**)
Whether the gap is known decides how to set the schedule, exactly as for ETC:

| Case | How $\varepsilon_t$ is set | Regret (as stated in the lecture) |
|---|---|---|
| **Gap-dependent** (gap known) | schedule tuned to $\Delta$ (decaying like $\frac{d}{\Delta^2t}$-type) | logarithmic in $T$: $O\!\Big(\dfrac{\ln T+d}{\Delta^2}\sum_{i\ne i^{\ast}}\Delta_i\Big)$-type, similar to ETC *(transcript wording unclear; see §13)* |
| **Gap-independent** (gap unknown) | player fixes a schedule $\varepsilon_t\propto t^{-\alpha}$; adversary replies with the worst $\Delta$; best choice $\alpha=\tfrac13$ | $O\big(T^{2/3}\,(d\ln d)^{1/3}\big)$-type *(transcript says "$d\log d$ to the $1/3$ times $T^{2/3}$")*, **the same $T^{2/3}$ as ETC** |

The proof is "not hard" (same style as ETC's: tune the schedule, play player-vs-adversary) but is skipped because $\varepsilon$-greedy is **not optimal**.

### 9.5 Moral of the story
> **Interleaving exploration and exploitation, by itself, does not give better regret.**

* The **decision to explore** is a coin toss that **ignores how the arms have been performing**. When exploring, $\varepsilon$-greedy plays an arm that has shown very high loss with the same probability as a promising arm. (ETC does the same during its exploration phase.)
* So both algorithms treat exploration and exploitation as **independent** activities. As long as exploration is **blind** to the observed performance, you are "bound to suffer".
* Next: algorithms that **inherently balance** exploration and exploitation using the **information in the data** (with the hope of truly optimal regret in $T$).

---

## 10. Formula table

| # | Concept | Formula | Notes |
|---|---|---|---|
| 1 | ETC gap-dependent | $T_0^{\ast}=\frac{2d}{\Delta^2}\ln(T\Delta^2)$; $R_T\le\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$ | Week 9 |
| 2 | Pre-tuning regret | $R_T\le\sum_{i\ne i^{\ast}}\Delta_i\frac{T_0}d+2T\sum_{i\ne i^{\ast}}\Delta_ie^{-T_0\Delta_i^2/(2d)}$ | (1) |
| 3 | Simplified | $R_T\le T_0+2T\sum_{i\ne i^{\ast}}\Delta_ie^{-T_0\Delta_i^2/(2d)}$ | uses $\sum\Delta_i\le d$ |
| 4 | Game values | gap-dep.: $\max_\Delta\min_{T_0}R_T$; gap-indep.: $\min_{T_0}\max_\Delta R_T$ | order of moves |
| 5 | Adversary's term | $h(x)=xe^{-T_0x^2/(2d)}$; $h'(x)=e^{-T_0x^2/(2d)}(1-\frac{T_0}dx^2)$ | |
| 6 | Worst gap | $x^{\ast}=\Delta^{\ast}=\sqrt{d/T_0}$ (all suboptimal arms) | needs $T_0\ge d$ |
| 7 | Max of term | $h(x^{\ast})=\sqrt{d/(eT_0)}$ | |
| 8 | Worst-case bound for $T_0$ | $g(T_0)=T_0+\frac{2Td^{3/2}}{\sqrt e}T_0^{-1/2}$ | $(d-1)\le d$ |
| 9 | Optimal budget | $T_0^{\ast}=e^{-1/3}\,d\,T^{2/3}$ | per arm $e^{-1/3}T^{2/3}$ |
| 10 | Two terms at optimum | $T_0^{\ast}=e^{-1/3}dT^{2/3}$ and $2e^{-1/3}dT^{2/3}$ | ratio $1:2$ |
| 11 | **Gap-independent ETC** | $R_T\le3e^{-1/3}dT^{2/3}=O(dT^{2/3})$ | sublinear; worse than $\sqrt T$ |
| 12 | Adversary's resulting gap | $\Delta^{\ast}=\sqrt{d/T_0^{\ast}}=e^{1/6}T^{-1/3}$ | $\Theta(T^{-1/3})$ |
| 13 | Known-gap worst case ($d=2$) | $R_T\le\min\{\frac{2(1+\ln T\Delta^2)}{\Delta},T\Delta\}$ | trivial cap $T\Delta$ |
| 14 | Substitution | $x=T\Delta^2$; $R_T\le\sqrt T\min\{\frac{2(1+\ln x)}{\sqrt x},\sqrt x\}$ | |
| 15 | Crossing point | $x^{\ast}=2(1+\ln x^{\ast})\approx5.36$ | $\Delta^{\ast}\approx\frac{2.3}{\sqrt T}$ |
| 16 | Known-gap worst case | $R_T\le\sqrt{x^{\ast}}\sqrt T\approx2.3\sqrt T=O(\sqrt T)$ | $d=2$ |
| 17 | $T_0$ at the worst gap | $T_0^{\ast}=\frac{4T}{x^{\ast}}\ln x^{\ast}\approx1.25T$ | $\ge T$: explores throughout |
| 18 | Rates compared | known gap $O(\sqrt T)$ vs unknown gap $O(T^{2/3})$ | min–max $\ne$ max–min |
| 19 | $\varepsilon$-greedy rule | w.p. $1-\varepsilon_t$ play $\arg\min_j\hat\mu_j(t-1)$; w.p. $\varepsilon_t$ play uniform arm | |
| 20 | Exploration budget | $\sum_{t=1}^T\varepsilon_t$ (analogue of $T_0$) | $\varepsilon_t=t^{-1/3}\Rightarrow\approx\frac32T^{2/3}$ |
| 21 | $\varepsilon$-greedy, gap-indep. | $\varepsilon_t\propto t^{-1/3}$; regret $\sim T^{2/3}$ | stated only |

---

## 11. Quiz preparation tips

### 11.1 Definitions to state precisely
* Gap-dependent vs gap-independent (instance-independent / worst-case) regret bounds.
* The min–max vs max–min game and who moves first in each analysis.
* Worst-case adversary for ETC; the "sweet-spot" gap $\Delta^{\ast}=\sqrt{d/T_0}$.
* $\varepsilon$-greedy and its exploration schedule $\varepsilon_t$; interleaved vs separated exploration.

### 11.2 Derivations likely to be asked
1. **Pre-tuning bound** $T_0+2T\sum_i\Delta_ie^{-T_0\Delta_i^2/(2d)}$.
2. **Maximising $x\,e^{-T_0x^2/(2d)}$** (derivative, $x^{\ast}=\sqrt{d/T_0}$).
3. **Substituting** to get $T_0+C\,T_0^{-1/2}$; **minimising** to get $T_0^{\ast}=e^{-1/3}dT^{2/3}$.
4. **Final regret** $O(dT^{2/3})$ (and the arithmetic of the exponents).
5. **$d=2$ known-gap worst case:** $\min\{\frac{2(1+\ln x)}{\sqrt x},\sqrt x\}\cdot\sqrt T$, crossing at $x=2(1+\ln x)\approx5.36$.
6. **Explain** why the adversary picks $\Delta\sim T^{-1/3}$ (too small: cheap errors; too large: rare errors).
7. **Explain** why $\varepsilon$-greedy has the same $T^{2/3}$ and why interleaving doesn't fix it.

### 11.3 Common traps
* **Order of optimisation:** gap-independent = **first the adversary maximises** over $\Delta$ (inside), **then the player minimises** over $T_0$ (outside). Don't swap.
* **$T_0$ is the total budget;** each arm gets $T_0/d$. $T_0^{\ast}=e^{-1/3}dT^{2/3}$ means $\Theta(T^{2/3})$ pulls **per arm**.
* **$d$ in the answer:** the lecture's final bound is $O(dT^{2/3})$ (factor $d$ from $d-1\le d$ identical worst-case terms and from the sum). Don't write $T^{2/3}$ alone unless $d$ is treated as a constant.
* **Worst gap is the same for all arms** ($\sqrt{d/T_0}$), not just the second-best.
* **The adversary does not want a tiny gap** (small gap = small cost of error).
* **Regret rates:** known gap, worst case $\sqrt T$ (for $d=2$ shown); unknown gap $T^{2/3}$; known gap, large $\Delta$: $\frac{d\ln T}{\Delta^2}$.
* **Trivial bound** $R_T\le T\Delta$ is what stops the $1/\Delta$ blow-up in §6.
* **$x^{\ast}\approx5.36$ solves $x=2(1+\ln x)$** (natural log); not $\log_2$.
* **$\varepsilon$-greedy $\ne$ greedy:** no permanent commitment, always some exploration; $\varepsilon_t$ may decay.
* **Exploration in $\varepsilon$-greedy is uniform** over all arms, regardless of performance: the key weakness.
* **Lecture states but does not prove** $\varepsilon$-greedy's bounds; know the statements and the reason (same structure as ETC), not a derivation.
* **$\varepsilon_t\propto t^{-1/3}$** (cube root), not $t^{-3}$.

### 11.4 Quick numeric practice patterns
* $d=5$, $T=10^5$: $T_0^{\ast}=e^{-1/3}\cdot5\cdot10^{10/3}\approx7719$ ($\approx1544$ per arm); bound $3e^{-1/3}\cdot5\cdot T^{2/3}\approx23{,}156$; adversary's gap $\approx e^{1/6}T^{-1/3}\approx0.0255$.
* $d=2$, known gap: worst gap $\Delta^{\ast}\approx2.3/\sqrt T$; regret $\le2.3\sqrt T$ (e.g. $T=10^6$: $\le2315$).
* Compare orders: $T=10^6$: $T^{2/3}=10^4$ vs $\sqrt T=10^3$ (ten times larger).
* $\sum_{t\le T}t^{-1/3}\approx1.5\,T^{2/3}$ ($T=10^5$: $\approx3232$).

---

## 12. Self-test questions with answers

**Q1.** Why is ETC's gap-dependent bound unsatisfactory in practice?
**A.** $T_0^{\ast}$ needs $\Delta$ (the gap between the best and second-best arms), which is generally unknown.

**Q2.** Describe the game view of gap-dependent vs gap-independent analysis.
**A.** Gap-dependent: adversary announces $\Delta$, player replies $T_0(\Delta)$ (max–min). Gap-independent: player fixes $T_0$, adversary replies with worst $\Delta(T_0)$ (min–max); harder for the player.

**Q3.** What is the adversary's best choice of gap against a fixed $T_0$?
**A.** Maximising $xe^{-T_0x^2/(2d)}$ gives $x^{\ast}=\sqrt{d/T_0}$ for every suboptimal arm.

**Q4.** What is the worst-case regret of ETC with budget $T_0$?
**A.** $T_0+\frac{2Td^{3/2}}{\sqrt e}T_0^{-1/2}$.

**Q5.** Derive the optimal budget.
**A.** Set the derivative to zero: $T_0^{3/2}=Td^{3/2}/\sqrt e$, so $T_0^{\ast}=e^{-1/3}dT^{2/3}$.

**Q6.** State the gap-independent regret of ETC.
**A.** $\le3e^{-1/3}dT^{2/3}=O(dT^{2/3})$: sublinear but not $\sqrt T$.

**Q7.** How many times is each arm explored under the gap-independent budget?
**A.** $T_0^{\ast}/d=e^{-1/3}T^{2/3}$ per arm.

**Q8.** What gap does the adversary then choose, and why that one?
**A.** $\Delta^{\ast}=\sqrt{d/T_0^{\ast}}=e^{1/6}T^{-1/3}$. Smaller gaps make wrong commitments cheap; larger gaps make them unlikely. The product (probability $\times$ cost) is largest in between.

**Q9.** Bound the known-gap regret for $d=2$ in terms of $\Delta$.
**A.** $R_T\le\min\{\frac{2(1+\ln T\Delta^2)}{\Delta},\,T\Delta\}$.

**Q10.** Find the adversary's worst gap and the worst regret there.
**A.** With $x=T\Delta^2$ the two terms cross at $x=2(1+\ln x)\approx5.36$; $\Delta^{\ast}\approx2.3/\sqrt T$; $R_T\le\sqrt{5.36}\sqrt T\approx2.3\sqrt T$.

**Q11.** What do the two analyses together show?
**A.** Knowing the gap: worst case $O(\sqrt T)$; not knowing it: $O(T^{2/3})$. min–max $\ne$ max–min for ETC; ignorance of the gap costs a polynomial factor.

**Q12.** Why should a better algorithm exist?
**A.** ETC explores every arm uniformly for the worst case, even arms that data already show to be bad; an adaptive algorithm could discard arms early with high confidence.

**Q13.** Define $\varepsilon$-greedy.
**A.** Each round (after playing each arm once): with probability $1-\varepsilon_t$ play the arm with smallest empirical mean, with probability $\varepsilon_t$ play a uniformly random arm.

**Q14.** What plays the role of $T_0$ in $\varepsilon$-greedy?
**A.** The expected number of exploratory rounds $\sum_t\varepsilon_t$.

**Q15.** What are $\varepsilon$-greedy's regret bounds?
**A.** Gap-dependent: logarithmic in $T$ (schedule tuned to the gap). Gap-independent: $T^{2/3}$-type with $\varepsilon_t\propto t^{-1/3}$. Both stated without proof; same as ETC.

**Q16.** Why does interleaving not improve the rate?
**A.** The exploration coin ignores arm performance; exploration is still blind and uniform.

---

## 13. Lecture slips / things to double-check

1. **Garbled algebra at the end of the gap-independent derivation.** The transcript's exponent bookkeeping ("$2T^{2/3}$ ... $e^{-2/3}$ ...") is hard to follow. Recomputed here: $T_0^{\ast}=e^{-1/3}dT^{2/3}$, second term $=2e^{-1/3}dT^{2/3}$, total $3e^{-1/3}dT^{2/3}=O(dT^{2/3})$ (the lecture's summary "order of $d\,T^{2/3}$" agrees).
2. **Comparison with my Week 9 preview.** In the Week 9 notes (§9) I mentioned a sharper gap-independent bound $O\big(T^{2/3}(d\ln T)^{1/3}\big)$ obtained by cutting arms at a gap threshold $\varepsilon$ **(beyond the lecture)**. The lecture's $O(dT^{2/3})$ is cruder in $d$ (it uses $d-1\le d$ identical worst-case terms) but has no $\ln T$; both are valid upper bounds with the same $T^{2/3}$ rate. For quizzes, quote the **lecture's** $O(dT^{2/3})$.
3. **Where the regret is summed.** In (1)–(2) the lecture bounds $\sum_{i\ne i^{\ast}}\Delta_i\le d$ in the **first** term only; the second term keeps $\Delta_i$ inside the sum (needed for the adversary's optimisation).
4. **Known-gap bound for $d=2$.** The lecture writes the tuned bound as $2(1+\ln T\Delta^2)/\Delta$  after cancelling one $\Delta$ against $\Delta^2$; this relies on $\sum_{i\ne i^{\ast}}\Delta_i=\Delta$ (only one suboptimal arm). For general $d$ the sum stays.
5. **$T_0^{\ast}$ at the worst known gap exceeds $T$.** The lecture says "order of $T$" (it is $\approx1.25T$). Exploring throughout is allowed (regret then $\approx\frac T2\Delta$).
6. **$\varepsilon$-greedy schedule exponent.** The transcript says "alpha = 3 ... go down as $1/t$ cubed" but the intended schedule is $\varepsilon_t\propto t^{-1/3}$ (cube **root**), which makes $\sum_t\varepsilon_t\sim T^{2/3}$.
7. **$\varepsilon$-greedy bounds are quoted from memory in the lecture and are garbled in the transcript.**

Gap-dependent: $(\log T+d)/\Delta^2 \cdot \sum_i\Delta_i$-type;

Gap-independent: $d\log d$ to the $1/3$ times $T^{2/3}$.

The latter is probably $(d\ln T)^{1/3}T^{2/3}$ (the usual statement) rather than $\ln d$; I did **not** verify these.

Safe to remember: *log-type if the gap is known, $T^{2/3}$ if not*.
8. **Min–max vs max–min is shown only as upper bounds.** The lecture proves $O(\sqrt T)$ for $d=2$ (known gap) and $O(dT^{2/3})$ (unknown gap) and says the algorithm "has to know the gap to do well"; it does not prove a matching lower bound for ETC.
9. **Condition $T_0\ge d$** (so that $x^{\ast}=\sqrt{d/T_0}\le1$) is mentioned in passing ("assume $T_0>d$").
10. **Rounding.** $T_0$ must be an integer multiple of $d$; ceiling/flooring doesn't change the order.

---

## 14. Runnable verification code

Checks numerically: the adversary's best gap $\sqrt{d/T_0}$ and the maximum $\sqrt{d/(eT_0)}$; the closed forms $T_0^{\ast}=e^{-1/3}dT^{2/3}$, minimum value $3e^{-1/3}dT^{2/3}$ and $\Delta^{\ast}=e^{1/6}T^{-1/3}$ (three $(d,T)$ pairs); simulated gap-independent ETC across gaps vs the bound; the $d=2$ known-gap analysis ($x^{\ast}=5.3567$, $\sup\min\{\cdot\}=\sqrt{x^{\ast}}$) and simulated regret scaling ($\propto\sqrt T$ for known gap vs $\propto T^{2/3}$ for unknown gap, with the exploration capped at the horizon); the exploration budget $\sum_t t^{-1/3}\approx1.5T^{2/3}$; and a sanity simulation of $\varepsilon$-greedy with a gap-tuned and a $t^{-1/3}$-type schedule. Requires `numpy` and `scipy`. Save as `verify_w10.py` and run `python verify_w10.py`.
