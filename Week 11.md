# Sequential Decision Making — Week 11 Notes
**Successive Elimination and UCB: Adaptive Exploration, Logarithmic Gap-Dependent Regret, $\sqrt T$ Gap-Independent Regret — Without Knowing the Gaps**

> Continuation of Weeks 1–10. Built from lecture transcript Week_11 (two lectures: Successive Elimination, then UCB).
> Math is GitHub-flavoured LaTeX (`$...$`, `$$...$$`).
> Notation: $d$ arms, horizon $T$ (capital $T$ appears inside logarithms), $\mu_i$ = mean of arm $i$, $i^{\ast}$ = best arm, $\Delta_i=\lvert\mu_i-\mu_{i^{\ast}}\rvert$ (gap), $\hat\mu_i$ = empirical mean, $b$ = confidence radius, $n_i(t)$ = number of pulls of arm $i$ up to round $t$, $G$ = good event, $\ln$ = natural log. Rewards/losses lie in $[0,1]$.
>
> **Loss vs reward convention (important).** Lecture 1 (Successive Elimination) is presented with **losses** (best arm = smallest mean); Lecture 2 (UCB) with **rewards** (best arm = largest mean, $\Delta_i=\mu_{i^{\ast}}-\mu_i$). The notes keep each lecture's convention and show how to convert (§9.3). Items not in the lecture are marked **(beyond the lecture)**.

---

$\mu_i+2b_i(t)\ge\mathrm{UCB}_i$
 $\mathrm{UCB}_i\ge\mathrm{UCB}_{i^{\ast}}$ $\mathrm{UCB}_{i^{\ast}}\ge\mu_{i^{\ast}}$ $\Rightarrow\Delta_i\le2b_i(t)$ $\Rightarrow n_i(t-1)\le\frac{2\ln(2dT^2)}{\Delta_i^2}$

if a suboptimal $i$ is played:

$$
\begin{aligned}
\mu_i + 2b_i(t) &\ge \mathrm{UCB}_i\\
\mathrm{UCB}_i &\ge \mathrm{UCB}_{i^{\ast}}\\
\mathrm{UCB}_{i^{\ast}} &\ge \mu_{i^{\ast}}\\
\Rightarrow \Delta_i &\le 2b_i(t)\\
\Rightarrow n_i(t-1) &\le \frac{2\ln(2dT^2)}{\Delta_i^2}
\end{aligned}
$$
## Table of Contents
1. [One-page summary](#1-one-page-summary)
2. [Why a new algorithm: exploration must not be blind](#2-why-a-new-algorithm-exploration-must-not-be-blind)
3. [Successive Elimination (SE): the algorithm](#3-successive-elimination-se-the-algorithm)
4. [Intuition for the elimination rule (confidence intervals)](#4-intuition-for-the-elimination-rule-confidence-intervals)
5. [Analysis of SE](#5-analysis-of-se)
6. [Regret of SE: gap-dependent and gap-independent](#6-regret-of-se-gap-dependent-and-gap-independent)
7. [UCB: the algorithm](#7-ucb-the-algorithm)
8. [Analysis of UCB](#8-analysis-of-ucb)
9. [Optimism in the face of uncertainty](#9-optimism-in-the-face-of-uncertainty)
10. [Comparing ETC, SE and UCB; optimality](#10-comparing-etc-se-and-ucb-optimality)
11. [Where next: Thompson sampling](#11-where-next-thompson-sampling)
12. [Formula table](#12-formula-table)
13. [Quiz preparation tips](#13-quiz-preparation-tips)
14. [Self-test questions with answers](#14-self-test-questions-with-answers)
15. [Lecture slips / things to double-check](#15-lecture-slips--things-to-double-check)
16. [Runnable verification code](#16-runnable-verification-code)

---

## 1. One-page summary

| Topic | Key facts |
|---|---|
| **Problem with ETC / $\varepsilon$-greedy** | Exploration is **blind** (same chance/number of pulls for every arm); gap-independent regret $T^{2/3}$; need the gap for good gap-dependent bounds |
| **Key idea** | **Don't explore arms that cannot be the best**: use **confidence intervals**, throw away (or stop favouring) arms that are provably worse |
| **Confidence radius** | $b(t)=\sqrt{\dfrac{\ln(2dT^2)}{2t}}$ (SE: $t$ = pulls per surviving arm); UCB: $b_i(t)=\sqrt{\dfrac{\ln(2dT^2)}{2\,n_i(t-1)}}$ |
| **Good event** | $G=\bigcap_{i,t}\{\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)\}$; $\ \Pr[G^c]\le\sum_{t\le T}\sum_{i\le d}2e^{-2tb(t)^2}=\dfrac1T$ (Hoeffding + union bound) |
| **Bad event costs $\le1$** | regret$\ \le$ regret on $G$ $+\ T\cdot\Pr[G^c]\le$ regret on $G$ $+\ 1$ |
| **SE algorithm** | Phases: pull every **active** arm once; compute $\hat\imath=\arg\min\hat\mu_j$; **eliminate** $j$ if $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$ (i.e. $\hat\mu_j-\hat\mu_{\hat\imath}>2b$); an eliminated arm never returns; if one arm is left, play it forever |
| **SE correctness (on $G$)** | the **best arm is never eliminated** ($\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\le2b$); a suboptimal arm is eliminated once $\Delta_k>4b(t)$ |
| **SE pulls** | $\Delta_k>4b(t)\iff t>\dfrac{8\ln(2dT^2)}{\Delta_k^2}$, so arm $k$ is pulled $\lesssim\dfrac{8\ln(2dT^2)}{\Delta_k^2}$ times |
| **SE regret** | gap-dependent: $R_T\le8\ln(2dT^2)\sum_{i\ne i^{\ast}}\frac1{\Delta_i}+1=O\big(\sum_i\frac{\ln T}{\Delta_i}\big)$; gap-independent: $R_T\le2\sqrt{8dT\ln(2dT^2)}+1=O\big(\sqrt{dT\ln(dT)}\big)$ |
| **UCB algorithm** | Pull each arm once; then at every round play $\ \arg\max_i\big[\hat\mu_i+b_i(t)\big]$ (reward setting): **no explicit elimination, no phases** |
| **UCB key step (on $G$)** |if a suboptimal $i$ is played: $\mu_i+2b_i(t)\ge\mathrm{UCB}_i$
 $\mathrm{UCB}_i\ge\mathrm{UCB}_{i^{\ast}}$ $\mathrm{UCB}_{i^{\ast}}\ge\mu_{i^{\ast}}$ $\Rightarrow\Delta_i\le2b_i(t)$ $\Rightarrow n_i(t-1)\le\frac{2\ln(2dT^2)}{\Delta_i^2}$|
| **UCB regret** | gap-dependent: $R_T\le2\ln(2dT^2)\sum_{i\ne i^{\ast}}\frac1{\Delta_i}+\sum_i\Delta_i+1=O\big(\sum\frac{\ln T}{\Delta_i}\big)$; gap-independent: $O\big(\sqrt{dT\ln(dT)}\big)$ (same split argument as SE) |
| **Big win** | **neither algorithm needs the gaps**, yet both get $\log T$ (gap-dependent) **and** $\sqrt T$ (gap-independent): order-optimal in $T$ (up to logs) |
| **Principle** | **Optimism in the face of uncertainty** (UCB). Pessimism (LCB) fails: "rich get richer" |
| **Next** | Thompson sampling (Bayesian, sampling-based) |

**Five ideas to remember**
1. **Exploring by exploiting information:** the confidence interval of an arm shrinks as it is pulled; an arm is dropped (SE) or implicitly ignored (UCB) as soon as it **cannot be the best**.
2. **Compare worst case of the empirically best arm with best case of every other arm** (SE): that comparison cannot discard the true best arm on the good event.
3. **The algorithm never uses $\Delta_i$**, but the **analysis** shows that arm $i$ is pulled only $O(\ln T/\Delta_i^2)$ times — large gaps are dismissed quickly, small gaps hurt little.
4. **One proof recipe for both:** good event $G$ with $\Pr[G^c]\le1/T$ $\$ pull-count bound per suboptimal arm $\Rightarrow$ $R_T=\sum\Delta_i\mathbb E[N_i]$ $\Rightarrow$ (gap-independent) split arms at a threshold $\varepsilon$.
5. SE and UCB have the **same order** of regret; UCB has the better constant in the bound (2 vs 8) and in practice, and is simpler to implement.

---

## 2. Why a new algorithm: exploration must not be blind

* **Explore-Then-Commit** and **$\varepsilon$-greedy** both give sublinear regret, but their gap-independent bound is $T^{2/3}$, and they are not optimal. The reason: they treat **exploration independently of exploitation**. While exploring, they ignore how an arm has been performing and sample every arm equally (same probability in $\varepsilon$-greedy, same number of rounds in ETC). Whether exploration comes first (ETC) or is interleaved ($\varepsilon$-greedy), the gap-independent rate stays $T^{2/3}$.
* **Intuition for the fix.** We cannot dedicate a round to exploring an arm *without looking at how good it has been so far*. More sharply: **don't explore arms that don't need to be explored** — if there is enough evidence that an arm can never be the optimal arm, stop spending rounds on it.
* **The difficulty.** Everything is stochastic: an arm may look bad now only because of unlucky samples. So *when* is it safe to discard an arm? **Concentration inequalities** answer this: they tell us how far an empirical mean can be from the truth with high probability.

---

## 3. Successive Elimination (SE): the algorithm

(Loss setting as in the lecture: the best arm has the **smallest** mean.)

**Notation.** $\mathcal A$ = **active set**, the arms still believed to possibly be the best. Initially $\mathcal A=[d]$ (all arms in the race). The algorithm runs in **phases**, indexed by $t$.

**Phase $t$:**
1. **Play every arm in $\mathcal A$ once.** (So in phase $t$, every surviving arm has been pulled exactly $t$ times in total.)
2. **Update the empirical means** $\hat\mu_{j}$ of the active arms.
3. **Greedy arm** (not played, only computed): $\ \hat\imath_t=\arg\min_{j\in\mathcal A}\hat\mu_j$.
4. **Elimination rule:** remove arm $j$ if
$$
\boxed{\ \hat\mu_{\hat\imath_t}+b(t)\ <\ \hat\mu_j-b(t)\ }\quad\Longleftrightarrow\quad\hat\mu_j-\hat\mu_{\hat\imath_t}>2\,b(t),
$$
where $b(t)$ is a **confidence radius** (fixed in §5.4).
5. **New active set:** $\mathcal A\leftarrow\{j\in\mathcal A:\ \hat\mu_{\hat\imath_t}+b(t)\ge\hat\mu_j-b(t)\}$ (the arms that were *not* eliminated).
6. **Corner case:** if $\lvert\mathcal A\rvert=1$, **play that arm for all the remaining rounds** (no more phases). Otherwise repeat.

The algorithm stops when the budget of $T$ **pulls** is exhausted. An eliminated arm is **gone forever**.

---

## 4. Intuition for the elimination rule (confidence intervals)

Suppose each empirical mean is within $b$ of its true mean (a "confidence interval" of half-width $b$ around each $\hat\mu_j$ contains $\mu_j$).

* **Ideal world:** if $\hat\mu_j=\mu_j$ exactly, just play the greedy arm. Probability of this happening is essentially zero.
* **Next best:** confidence intervals do not overlap $\Rightarrow$ the greedy arm is the best. Needs many samples; not available at the start.
* **Realistic:** intervals overlap partially. Then compare **the worst case of the empirically best arm** (its right end, $\hat\mu_{\hat\imath}+b$) with **the best case of every other arm** (its left end, $\hat\mu_j-b$):
  * if $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$ even the **worst** the greedy arm can be is better than the **best** arm $j$ can be $\Rightarrow$ $j$ can no longer be the winner: **eliminate**;
  * otherwise arm $j$ could still, in some plausible reality, be better than the greedy arm, so **keep** it.

**Example** (four arms, greedy arm in orange): green and yellow intervals reach below the orange arm's right end $\Rightarrow$ kept; blue's interval lies completely to the right $\Rightarrow$ eliminated.

**The question this rule must answer.** The empirically best arm $\hat\imath$ need not be the true best arm $i^{\ast}$. If the rule could eliminate $i^{\ast}$, we would pay regret in **every** later round. §5.2 shows this cannot happen on the good event.

---

## 5. Analysis of SE

### 5.1 The assumption (to be justified in §5.4)
> **(A)** For every arm and every phase $t$: $\ \lvert\hat\mu_{j,t}-\mu_j\rvert\le b(t)$.

On (A) we prove two facts. Let $i^{\ast}$ be the true best arm and $\hat\imath$ the empirically best arm. Always:
$$
\hat\mu_{\hat\imath}\le\hat\mu_{i^{\ast}}\quad(\hat\imath\text{ is empirically smallest}),\qquad\mu_{\hat\imath}\ge\mu_{i^{\ast}}\quad(i^{\ast}\text{ is truly smallest}).
$$

### 5.2 Fact 1: the best arm is never eliminated
From (A): $\ \mu_{\hat\imath}\le\hat\mu_{\hat\imath}+b$, hence
$$
\hat\mu_{\hat\imath}\ \ge\ \mu_{\hat\imath}-b\ \ge\ \mu_{i^{\ast}}-b\ \ge\ \hat\mu_{i^{\ast}}-2b
$$
(first step: (A); second: $\mu_{\hat\imath}\ge\mu_{i^{\ast}}$; third: (A) again for $i^{\ast}$). Rearranging:
$$
\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\ \le\ 2\,b(t).
$$
But the rule eliminates an arm $j$ only if $\hat\mu_j-\hat\mu_{\hat\imath}>2b(t)$ **strictly**. So $i^{\ast}$ is **never eliminated**.

**Consequences.** The active set never becomes empty (it always contains $i^{\ast}$). If at some point only one arm remains, it **must be $i^{\ast}$**, and from then on the regret is **zero**. The empirical value of $i^{\ast}$ can still be worse than $\hat\imath$'s (allowed), but its *best case* stays better than the greedy arm's *worst case*.

### 5.3 Fact 2: suboptimal arms get eliminated
Take a suboptimal arm $k$ (gap $\Delta_k=\mu_k-\mu_{i^{\ast}}>0$). On (A):
$$
\hat\mu_k-\hat\mu_{\hat\imath}\ \ge\ \hat\mu_k-\hat\mu_{i^{\ast}}\ \ge\ (\mu_k-b)-(\mu_{i^{\ast}}+b)=\Delta_k-2b(t)
$$
(first step because $\hat\mu_{\hat\imath}\le\hat\mu_{i^{\ast}}$ — we subtract the smallest empirical mean; second by (A)). Arm $k$ is eliminated when $\hat\mu_k-\hat\mu_{\hat\imath}>2b(t)$, which is guaranteed as soon as
$$
\boxed{\ \Delta_k>4\,b(t)\ }\qquad(\text{then }\hat\mu_k-\hat\mu_{\hat\imath}>4b-2b=2b).
$$
Since $b(t)$ **shrinks as $t$ grows**, every suboptimal arm is eventually eliminated; how fast depends on $\Delta_k$ (the algorithm does **not know** $\Delta_k$).

So under (A): the best arm stays; every other arm leaves after a number of phases depending on its gap; eventually only $i^{\ast}$ remains.

### 5.4 Choosing $b(t)$: the good event and its probability
Assumption (A) can fail because of randomness, so define the **good event**
$$
G=\bigcap_{i=1}^{d}\ \bigcap_{t=1}^{T}\Big\{\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)\Big\},
$$
where $\hat\mu_{i,t}$ is the empirical mean of arm $i$ after $t$ pulls. $G$ is an intersection of $dT$ events, so study the complement (De Morgan): $G^c$ = "for **some** $(i,t)$ the bound fails". **Union bound** + **two-sided Hoeffding** (average of $t$ i.i.d. $[0,1]$ samples):
$$
\Pr[G^c]\ \le\ \sum_{i=1}^d\sum_{t=1}^T\Pr\big[\lvert\hat\mu_{i,t}-\mu_i\rvert>b(t)\big]\ \le\ \sum_{i=1}^d\sum_{t=1}^T2\,e^{-2t\,b(t)^2}.
$$
(The two-sided inequality has the factor **2**; the lecture first forgot it and then corrected it.)

**How small must $\Pr[G^c]$ be?** On the bad event the regret is at most $1$ per round, i.e. $\le T$ in total:
$$
R_T=R_T\mid G\cdot\Pr[G]+R_T\mid G^c\cdot\Pr[G^c]\ \le\ R_T\mid G+T\cdot\Pr[G^c].
$$
To make the second term $O(1)$ we need $\Pr[G^c]\le\frac1T$. Choose
$$
\boxed{\ b(t)=\sqrt{\frac{\ln(2dT^2)}{2t}}\ }\ \Longrightarrow\ 2e^{-2tb(t)^2}=2e^{-\ln(2dT^2)}=\frac1{dT^2},
$$
so $\ \Pr[G^c]\le dT\cdot\frac1{dT^2}=\dfrac1T$ (checked numerically in the code). Hence
$$
R_T\ \le\ R_T\mid G\ +\ 1 .
$$
(The same $b(t)$ can be obtained by *setting* $\Pr[G^c]\le1/T$ and solving for $b(t)$.)

### 5.5 Pulls of a suboptimal arm
On $G$, arm $k$ is eliminated as soon as $\Delta_k>4b(t)$:
$$
\Delta_k>4\sqrt{\frac{\ln(2dT^2)}{2t}}\ \Longleftrightarrow\ \Delta_k^2>\frac{8\ln(2dT^2)}{t}\ \Longleftrightarrow\ t>\frac{8\ln(2dT^2)}{\Delta_k^2}.
$$
Every phase pulls a surviving arm once, so arm $k$ is pulled at most
$$
\boxed{\ N_k(T)\ \lesssim\ \frac{8\ln(2dT^2)}{\Delta_k^2}\ }\quad(\text{+1 from rounding up to an integer phase}).
$$
* **Large gap $\Rightarrow$ few pulls** (it is dismissed quickly): this is exactly what blind exploration lacked.
* **Small gap $\Rightarrow$ many pulls**, but such an arm costs little per pull.

---

## 6. Regret of SE: gap-dependent and gap-independent

### 6.1 Gap-dependent
On $G$: $R_T=\sum_{k\ne i^{\ast}}\Delta_k\,\mathbb E[N_k]\le\sum_{k\ne i^{\ast}}\Delta_k\cdot\frac{8\ln(2dT^2)}{\Delta_k^2}$ (one $\Delta_k$ cancels). Adding the bad-event cost:
$$
\boxed{\ R_T(\text{SE})\ \le\ 8\ln(2dT^2)\sum_{k\ne i^{\ast}}\frac1{\Delta_k}+1=O\Big(\sum_{k\ne i^{\ast}}\frac{\ln(dT)}{\Delta_k}\Big)\ }
$$
($\ln(2dT^2)=\ln(2d)+2\ln T$, so the dependence on $T$ is **logarithmic**.)

* **Key point:** the bound depends on the gaps, **but the algorithm does not use them** (no parameter to tune). Contrast ETC/$\varepsilon$-greedy, which needed the gap to set $T_0$ or $\varepsilon_t$.

### 6.2 Gap-independent bound (split the arms at a threshold $\varepsilon$)
The gap-dependent bound blows up when some $\Delta_k$ is tiny, but an arm with a tiny gap also costs almost nothing per pull. Split the suboptimal arms:
$$
R_T=\underbrace{\sum_{\Delta_k\le\varepsilon}\Delta_k\mathbb E[N_k]}_{\text{small gaps}}+\underbrace{\sum_{\Delta_k>\varepsilon}\Delta_k\mathbb E[N_k]}_{\text{large gaps}}.
$$
* **Small gaps:** each round loses at most $\varepsilon$, so the total is $\le T\varepsilon$ (whatever the algorithm does; no use of the good event).
* **Large gaps** (on $G$): $\ \Delta_k\cdot\frac{8\ln(2dT^2)}{\Delta_k^2}=\frac{8\ln(2dT^2)}{\Delta_k}<\frac{8\ln(2dT^2)}{\varepsilon}$, and there are at most $d$ such arms: total $\le\dfrac{8\,d\ln(2dT^2)}{\varepsilon}$.

Together with the bad-event $+1$, for **any** $\varepsilon$:
$$
R_T\le T\varepsilon+\frac{8d\ln(2dT^2)}{\varepsilon}+1 .
$$
$\varepsilon$ is an **analysis device**, not an algorithm parameter, so choose the best one: $\ \frac{d}{d\varepsilon}\Rightarrow T=\frac{8d\ln(2dT^2)}{\varepsilon^2}$,
$$
\varepsilon^{\ast}=\sqrt{\frac{8d\ln(2dT^2)}{T}},\qquad
\boxed{\ R_T(\text{SE})\le2\sqrt{8\,d\,T\,\ln(2dT^2)}+1=O\Big(\sqrt{d\,T\,\ln(dT)}\Big)\ }
$$
(both terms equal $\sqrt{8dT\ln(2dT^2)}$ at the optimum). This is the "optimise a trade-off" template from Hedge/RWM again.

### 6.3 What this achieves
| | gap-dependent | gap-independent | needs gaps? |
|---|---|---|---|
| ETC | $O(\frac{d\ln T}{\Delta^2})$ | $O(dT^{2/3})$ | **yes** (for the first) |
| $\varepsilon$-greedy | log-type | $T^{2/3}$-type | yes |
| **SE** | $O(\sum_i\frac{\ln T}{\Delta_i})$ | $O(\sqrt{dT\ln(dT)})$ | **no** |

* SE is **our first (order-)optimal algorithm** for stochastic bandits: logarithmic in $T$ in the gap-dependent view and $\sqrt T$ in the gap-independent view — **both without knowing the gaps**.
* **We may still play suboptimal arms until the end:** arms with tiny gaps may never be eliminated, but playing them costs little, which is all a regret bound asks ("be competitive", not "find the exact best arm").
* The one-line summary: **bad arms are not explored unnecessarily.**

---

## 7. UCB: the algorithm

### 7.1 Why look beyond SE?
SE is order-optimal and works well, but order-optimality hides **constants**, and two algorithms of the same order can differ a lot in practice. Also, SE's structure has a visible weakness:
* In phase $t$ **all surviving arms have been pulled the same number of times**, so all have the same confidence radius.
* Every survivor "could still contain $\mu_{i^{\ast}}$ in its interval", so SE treats all survivors as equally likely winners and pulls each once, **even though their empirical means differ**.
* Better question: if I had a budget of **just one pull** this round, **which arm would I pull, and why?**

### 7.2 The algorithm (reward setting, best arm = largest mean)
$$
\mu_{i^{\ast}}=\max_i\mu_i,\qquad\Delta_i=\mu_{i^{\ast}}-\mu_i,\qquad R_T=\sum_{i\ne i^{\ast}}\Delta_i\,\mathbb E[N_i(T)].
$$

**Initialisation** ($t=1,\dots,d$): pull each arm once.

**For $t=d+1,\dots,T$:**
1. Play
$$
\boxed{\ I_t=\arg\max_{i\in[d]}\ \mathrm{UCB}_i(t),\qquad \mathrm{UCB}_i(t)=\hat\mu_i(t-1)+b_i(t)\ }
$$
where $\hat\mu_i(t-1)$ is the empirical mean after $t-1$ rounds and $b_i(t)$ is a **bonus** (confidence radius) depending on $i$ (set in §8.1).
2. Observe the reward $r_t$ and update the empirical mean (and the pull count) of $I_t$.

* **No explicit elimination, no phases.** It is simply greedy on the *empirical mean plus a bonus*; with $b\equiv0$ it would be the (bad) greedy algorithm.
* UCB = **U**pper **C**onfidence **B**ound; due to Auer et al. (early 2000s). Very popular; the basis of many extensions.

---

## 8. Analysis of UCB

### 8.1 Bonus and good event
Let $n_i(t-1)$ = number of times arm $i$ was played in rounds $1..t-1$ (different for different arms now). Those $n_i(t-1)$ rewards are i.i.d. with mean $\mu_i$, so Hoeffding gives
$$
\Pr\big[\lvert\hat\mu_i(t-1)-\mu_i\rvert\ge b_i(t)\big]\le2\exp\!\big(-2\,n_i(t-1)\,b_i(t)^2\big).
$$
Choose, exactly as in SE but with the arm's own pull count:
$$
\boxed{\ b_i(t)=\sqrt{\frac{\ln(2dT^2)}{2\,n_i(t-1)}}\ }\ \Longrightarrow\ \Pr\big[\lvert\hat\mu_i-\mu_i\rvert\ge b_i(t)\big]\le\frac1{dT^2}.
$$
The good event $G=\bigcap_{i}\bigcap_{t\le T}\{\lvert\hat\mu_i(t-1)-\mu_i\rvert\le b_i(t)\}$ has $dT$ events, so by the union bound $\Pr[G^c]\le dT\cdot\frac1{dT^2}=\frac1T$, and as before
$$
R_T\le R_T\mid G+T\cdot\Pr[G^c]\le R_T\mid G+1.
$$
(Exactly the same argument as SE. A rigorous treatment of the *random* number of pulls $n_i$ needs a small extra argument; the lecture applies Hoeffding directly. See §15.)

### 8.2 Key step: a suboptimal arm played $\Rightarrow$ small gap relative to its radius
Fix a round $t>d$ in which UCB plays a **suboptimal** arm $i$. By the algorithm's rule
$$
\mathrm{UCB}_i(t)\ \ge\ \mathrm{UCB}_{i^{\ast}}(t).\tag{A}
$$
On the good event, two facts (reward setting):

1. **UCB of the best arm is optimistic:** $\ \mathrm{UCB}_{i^{\ast}}(t)=\hat\mu_{i^{\ast}}+b_{i^{\ast}}\ge\mu_{i^{\ast}}$ (since $\mu_{i^{\ast}}\le\hat\mu_{i^{\ast}}+b_{i^{\ast}}$).
2. **UCB of arm $i$ is not too optimistic:** $\ \mathrm{UCB}_i(t)=\hat\mu_i+b_i\le(\mu_i+b_i)+b_i=\mu_i+2b_i(t)$ (since $\hat\mu_i\le\mu_i+b_i$).

Chain them with (A):
$$
\mu_i+2b_i(t)\ \ge\ \mathrm{UCB}_i(t)\ \ge\ \mathrm{UCB}_{i^{\ast}}(t)\ \ge\ \mu_{i^{\ast}}
\ \Longrightarrow\ \boxed{\ \Delta_i=\mu_{i^{\ast}}-\mu_i\ \le\ 2\,b_i(t)\ }
$$
(the first and last inequalities come from the good event, the middle from the algorithm).

### 8.3 Bound on the number of pulls
Substitute $b_i(t)$ and square: $\ \Delta_i^2\le4\,b_i(t)^2=\dfrac{4\ln(2dT^2)}{2\,n_i(t-1)}=\dfrac{2\ln(2dT^2)}{n_i(t-1)}$, i.e.
$$
n_i(t-1)\ \le\ \frac{2\ln(2dT^2)}{\Delta_i^2}.
$$
The right-hand side does not depend on $t$: **whenever a suboptimal arm is played, it has been played at most this many times before.** Adding the final pull (and the initial one):
$$
\boxed{\ N_i(T)\ \le\ 1+\frac{2\ln(2dT^2)}{\Delta_i^2}\ }
$$
(Compare SE: $\frac{8\ln(2dT^2)}{\Delta_i^2}$ — four times larger bound. The algorithm doesn't know $\Delta_i$ yet its play depends on it.)

### 8.4 Regret
**Gap-dependent.** On $G$: $\ \sum_{i\ne i^{\ast}}\Delta_i\big(1+\tfrac{2\ln(2dT^2)}{\Delta_i^2}\big)$; adding the bad-event $+1$:
$$
\boxed{\ R_T(\text{UCB})\le2\ln(2dT^2)\sum_{i\ne i^{\ast}}\frac1{\Delta_i}+\sum_{i\ne i^{\ast}}\Delta_i+1=O\Big(\sum_{i\ne i^{\ast}}\frac{\ln(dT)}{\Delta_i}\Big)\ }
$$
($t^2$ inside the log only contributes a factor 2; the dependence on $T$ is logarithmic.)

**Gap-independent.** The same threshold argument as SE: small gaps ($\le\varepsilon$) contribute $\le T\varepsilon$; large gaps contribute $\le\sum_{\Delta_i>\varepsilon}(\Delta_i+\frac{2\ln(2dT^2)}{\Delta_i})\le d+\frac{2d\ln(2dT^2)}{\varepsilon}$. Optimising $\varepsilon$:
$$
\varepsilon^{\ast}=\sqrt{\frac{2d\ln(2dT^2)}{T}},\qquad R_T(\text{UCB})\le2\sqrt{2\,d\,T\ln(2dT^2)}+d+1=O\Big(\sqrt{dT\ln(dT)}\Big).
$$
*(The lecture says the analysis is identical to SE's and states the order $O(\sqrt{dT\ln T})$; the explicit constants here are my computation, **beyond the lecture**.)*

**Conclusion:** UCB has **exactly the same order** as SE (logarithmic gap-dependent, $\sqrt T$ gap-independent) without any explicit elimination.

---

## 9. Optimism in the face of uncertainty

### 9.1 What UCB does
Guiding principle: **optimism in the face of uncertainty.** Each arm's bonus encodes uncertainty: it **shrinks as the arm is pulled** ($b_i\propto1/\sqrt{n_i}$).

**Example.** Arm 1 pulled $10{,}000$ times (small bonus), arm 2 pulled only $10$ times (large bonus). A greedy algorithm compares $\hat\mu_1$ with $\hat\mu_2$ and may ignore arm 2 because its empirical mean is lower. UCB compares $\hat\mu_1+b_1$ with $\hat\mu_2+b_2$: arm 2's wide interval gives it the **benefit of the doubt**, so UCB **plays arm 2**.
* If arm 2 really is bad: its rewards are poor, its empirical mean drops, its bonus also shrinks, and it stops being chosen.
* If arm 2 really is better: it produces good rewards, $\hat\mu_2$ rises, and it is played a lot.

Either way an **under-explored arm must be explored if it optimistically beats all others**: exploration and exploitation are balanced automatically, and **exploration is driven by how much information we have about each arm**, not by a blind coin toss.

### 9.2 Why not pessimism? (thought experiment)
Alternative: $I_t=\arg\max_i[\hat\mu_i-b_i(t)]$ (lower confidence bound). The interval is symmetric, so why should optimism be preferred?
* A **well-explored** arm has a small bonus, hence a **higher LCB** than an equally good but under-explored arm. So the over-explored arm gets even **more** pulls: **"the rich get richer"** — a self-reinforcing lock-in, exactly the failure mode of greedy. Under-explored arms are penalised for being uncertain and never get the data needed to resolve the uncertainty.
* In the simulation of the code, LCB stays stuck on a bad arm in a sizeable fraction of runs and has several times the regret of UCB.

### 9.3 Loss vs reward (conversion)
UCB is written for **rewards** (maximise). For **losses** (minimise), the optimistic choice is the **smallest lower confidence bound**:
$$
I_t=\arg\min_i\big[\hat\mu_i^{\text{loss}}(t-1)-b_i(t)\big]\qquad(\text{optimism}=\text{most favourable value for a loss}).
$$
This is exactly UCB applied to rewards $r=1-\ell$ (since $\hat\mu^{\text{rew}}=1-\hat\mu^{\text{loss}}$): identical decisions on the same samples (checked in the code). *(Beyond the lecture; careful with this "LCB" in the loss setting: it is the **optimistic** rule, not the pessimistic one of §9.2.)*

### 9.4 Relation between SE and UCB
* Both use the **same confidence radius** and the same good event.
* SE: survivors are all pulled equally and eliminated explicitly; UCB: a single arm is chosen each round by optimism, and bad arms are **implicitly** starved because their UCB falls below the best arm's.
* UCB "is like SE, but instead of playing all surviving arms once, we pick one based on the optimistic estimate".

---

## 10. Comparing ETC, SE and UCB; optimality

| | ETC | $\varepsilon$-greedy | **SE** | **UCB** |
|---|---|---|---|---|
| Exploration is... | uniform, first | uniform coin, interleaved | **adaptive** (drops bad arms) | **adaptive** (optimism) |
| Needs the gap? | yes (to set $T_0$) | yes (to set $\varepsilon_t$) | **no** | **no** |
| Tuning parameter | $T_0$ | schedule $\varepsilon_t$ | none | none |
| Gap-dependent regret | $O(\frac{d\ln T}{\Delta^2})$ | log-type | $O(\sum_i\frac{\ln T}{\Delta_i})$ | $O(\sum_i\frac{\ln T}{\Delta_i})$ |
| Gap-independent regret | $O(dT^{2/3})$ | $T^{2/3}$-type | $O(\sqrt{dT\ln dT})$ | $O(\sqrt{dT\ln dT})$ |
| Bound on pulls of suboptimal $i$ | — | — | $\frac{8\ln(2dT^2)}{\Delta_i^2}$ | $1+\frac{2\ln(2dT^2)}{\Delta_i^2}$ |

* **Optimality.** The lecture says (without proof) that $\log T$ in the gap-dependent case and $\sqrt T$ in the gap-independent case are the best possible orders, up to logarithmic factors; hence SE and UCB are **order-optimal**. *(Beyond the lecture: the known lower bounds are $\Omega(\sqrt{dT})$ minimax and $\Omega(\sum_i\ln T/\Delta_i)$ gap-dependent.)*
* **Why still study UCB after SE?** Same order, but a **smaller constant** in the bound and typically **better practical performance**; simpler to implement (no phases, no elimination set).
* Many extensions of bandits use **UCB's optimism principle** (contextual/structured settings).

---

## 11. Where next: Thompson sampling

The next lecture introduces **Thompson sampling**: chronologically the oldest bandit algorithm (widely used long before its optimality was understood; proving it optimal took a long time, so the course will not prove the bounds). It is a **sampling-based**, **Bayesian** idea (prior and posterior over the arm means, as in a machine-learning foundations course).

---

## 12. Formula table

| # | Concept | Formula | Notes |
|---|---|---|---|
| 1 | Hoeffding (two-sided, $[0,1]$) | $\Pr[\lvert\hat\mu-\mu\rvert\ge\varepsilon]\le2e^{-2m\varepsilon^2}$ | $m$ i.i.d. samples |
| 2 | SE confidence radius | $b(t)=\sqrt{\frac{\ln(2dT^2)}{2t}}$ | $t$ = pulls per surviving arm |
| 3 | UCB bonus | $b_i(t)=\sqrt{\frac{\ln(2dT^2)}{2n_i(t-1)}}$ | $n_i(t-1)$ = own pulls |
| 4 | Per-event failure probability | $2e^{-2tb(t)^2}=\frac1{dT^2}$ | |
| 5 | Good event | $G=\bigcap_{i\le d}\bigcap_{t\le T}\{\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)\}$ | $dT$ events |
| 6 | Bad event | $\Pr[G^c]\le\sum_i\sum_t2e^{-2tb^2}=\frac1T$ | union bound |
| 7 | Bad-event cost | $R_T\le R_T\mid G+T\Pr[G^c]\le R_T\mid G+1$ | per-round regret $\le1$ |
| 8 | SE elimination rule | eliminate $j$ iff $\hat\mu_{\hat\imath}+b<\hat\mu_j-b\iff\hat\mu_j-\hat\mu_{\hat\imath}>2b$ | losses; $\hat\imath=\arg\min\hat\mu$ |
| 9 | Best arm is safe | $\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\le2b(t)$ on $G$ | $\Rightarrow$ never eliminated |
| 10 | Elimination of a suboptimal arm | $\hat\mu_k-\hat\mu_{\hat\imath}\ge\Delta_k-2b$; eliminated once $\Delta_k>4b(t)$ | |
| 11 | SE pull bound | $\Delta_k>4b(t)\iff t>\frac{8\ln(2dT^2)}{\Delta_k^2}$; $\ N_k\lesssim\frac{8\ln(2dT^2)}{\Delta_k^2}$ | $+1$ rounding |
| 12 | SE gap-dependent regret | $R_T\le8\ln(2dT^2)\sum_{k\ne i^{\ast}}\frac1{\Delta_k}+1$ | $O(\sum\frac{\ln T}{\Delta_k})$ |
| 13 | Gap-independent split | $R_T\le T\varepsilon+\sum_{\Delta_k>\varepsilon}\frac{C\ln(2dT^2)}{\Delta_k}+1\le T\varepsilon+\frac{C\,d\ln(2dT^2)}{\varepsilon}+1$ | $C=8$ (SE), $C=2$ (UCB) |
| 14 | Optimal threshold | $\varepsilon^{\ast}=\sqrt{\frac{C\,d\ln(2dT^2)}{T}}$; value $2\sqrt{C\,dT\ln(2dT^2)}$ | $\frac A\varepsilon+\varepsilon C'$ template |
| 15 | SE gap-independent regret | $2\sqrt{8dT\ln(2dT^2)}+1=O(\sqrt{dT\ln dT})$ | |
| 16 | UCB index (rewards) | $I_t=\arg\max_i[\hat\mu_i(t-1)+b_i(t)]$ | first $d$ rounds: one pull each |
| 17 | UCB chain on $G$ | $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^{\ast}}\ge\mu_{i^{\ast}}$ | |
| 18 | Key inequality | $\Delta_i\le2b_i(t)$ | when a suboptimal $i$ is played |
| 19 | UCB pull bound | $n_i(t-1)\le\frac{2\ln(2dT^2)}{\Delta_i^2}$; $\ N_i(T)\le1+\frac{2\ln(2dT^2)}{\Delta_i^2}$ | |
| 20 | UCB gap-dependent regret | $R_T\le2\ln(2dT^2)\sum_{i\ne i^{\ast}}\frac1{\Delta_i}+\sum_{i\ne i^{\ast}}\Delta_i+1$ | *(constants: mine)* |
| 21 | UCB gap-independent regret | $\le2\sqrt{2dT\ln(2dT^2)}+d+1=O(\sqrt{dT\ln dT})$ | *(constants: mine)* |
| 22 | Reward gap | $\Delta_i=\mu_{i^{\ast}}-\mu_i$ (rewards) / $\mu_i-\mu_{i^{\ast}}$ (losses) | |
| 23 | Loss version of UCB | $I_t=\arg\min_i[\hat\mu_i^{\text{loss}}-b_i(t)]$ | optimism for losses |
| 24 | Pessimism (LCB, reward setting) | $\arg\max_i[\hat\mu_i-b_i]$ — **fails** (rich get richer) | thought experiment |
| 25 | Regret decomposition | $R_T=\sum_{i\ne i^{\ast}}\Delta_i\mathbb E[N_i(T)]$ | all stochastic results |

**Numeric anchors** ($d=5$, $T=20{,}000$): $\ln(2dT^2)=\ln(4\times10^9)\approx22.11$. For a gap $\Delta=0.15$: SE pulls $\le8\cdot22.11/0.0225\approx7862$, UCB pulls $\le1+2\cdot22.11/0.0225\approx1966$. Gap-independent ($d=10$, $T=10^5$): SE $2\sqrt{8dT\ln(2dT^2)}\approx28{,}856$, UCB $\approx14{,}428$.

---

## 13. Quiz preparation tips

### 13.1 Definitions to state precisely
* Active set, phase, confidence radius $b(t)$, good event $G$; elimination rule (and why strict inequality).
* Optimism in the face of uncertainty; upper confidence bound; bonus; $n_i(t-1)$.
* Gap-dependent vs gap-independent regret; why the **algorithm** needs no gaps while the **bound** uses them.

### 13.2 Derivations likely to be asked
1. **Best arm is never eliminated** (SE): the three-step inequality chain ending with $\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\le2b$.
2. **Suboptimal arm eliminated when $\Delta_k>4b(t)$** (subtract confidence bounds).
3. **Choosing $b(t)$:** good event, De Morgan, union bound over $dT$ events, Hoeffding, solve for $b$ so that $\Pr[G^c]\le1/T$.
4. **Pull bound** $\frac{8\ln(2dT^2)}{\Delta^2}$ (SE) and $1+\frac{2\ln(2dT^2)}{\Delta^2}$ (UCB), then the **regret** (gap-dependent).
5. **Gap-independent regret:** threshold $\varepsilon$ split, optimise $\varepsilon$, final $O(\sqrt{dT\ln dT})$.
6. **UCB chain** $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^{\ast}}\ge\mu_{i^{\ast}}$.
7. **Why optimism and not pessimism** (rich-get-richer).

### 13.3 Common traps
* **Loss vs reward:** SE lecture is in **losses** ($\arg\min$, eliminate if $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$); UCB lecture is in **rewards** ($\arg\max$, add the bonus). Don't mix signs. For losses UCB becomes $\arg\min(\hat\mu-b)$.
* **SE rule direction:** compare the **worst case of the greedy arm** ($+b$) with the **best case of the challenger** ($-b$) — in the loss setting.
* **Strict inequality** in the elimination rule is what protects $i^{\ast}$ (we show $\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\le2b$, not $<$).
* **Factor 4 vs factor 2:** SE eliminates when $\Delta>4b$; UCB's key inequality is $\Delta\le2b$. Hence $8\ln$ vs $2\ln$ in the pull bounds.
* **Hoeffding factor 2** (two-sided) is what makes $b=\sqrt{\ln(2dT^2)/(2t)}$ contain "$2d$".
* **$T$ vs $t$:** capital $T$ (horizon) is inside the logarithm (it comes from the union bound over $T$ times and the target $1/T$); small $t$ (pulls) is in the denominator.
* **UCB's $n_i(t-1)$ differs per arm** (SE: all survivors equal). That is why UCB's analysis is per arm.
* **Good event vs bad event:** all the nice properties hold **on $G$**; the bad event is paid for by $T\cdot\frac1T=1$.
* **The algorithms don't know $\Delta_i$;** only the *analysis* does. This is the main advantage over ETC and $\varepsilon$-greedy.
* **$\varepsilon$ in the gap-independent argument is not a parameter of SE/UCB** (unlike $\varepsilon_t$ in $\varepsilon$-greedy); it is chosen only to tighten the bound.
* **The first $d$ rounds of UCB** are initialisation (each arm once): hence the "$+1$" in the pull bound.
* **"Order-optimal" $\ne$ best constants** (SE vs UCB).
* Pessimistic (LCB) selection is a **bad** algorithm; don't confuse it with the loss-setting form of UCB.

### 13.4 Quick numeric practice patterns
* $\ln(2dT^2)$ for $d=2$, $T=1000$: $\ln(4\times10^6)\approx15.20$.
* Radius at $t$ pulls: $b(t)=\sqrt{15.20/(2t)}$; at $t=100$: $\approx0.276$; elimination needs $\Delta>4b\approx1.10$ (impossible since $\Delta\le1$: SE cannot eliminate yet) — the bound only bites after $t>8\ln(2dT^2)/\Delta^2$ (e.g. $\Delta=0.5$: $t>486$).
* UCB with $n_1=10{,}000$, $n_2=10$ ($d=2,T=10^5$; $\ln(2dT^2)\approx24.4$): $b_1\approx0.035$, $b_2\approx1.10$; arm 2's UCB exceeds arm 1's unless $\hat\mu_1-\hat\mu_2>1.07$.
* Pulls vs gap: halving $\Delta$ **quadruples** the pull bound.

---

## 14. Self-test questions with answers

**Q1.** Why are ETC and $\varepsilon$-greedy not optimal?
**A.** They explore blindly (independent of arm performance), leading to $T^{2/3}$ gap-independent regret.

**Q2.** State the main idea behind SE.
**A.** Keep a set of arms still possibly optimal; use confidence intervals to permanently discard arms that cannot be the best.

**Q3.** State the elimination rule (losses) and explain it in words.
**A.** Eliminate $j$ if $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$: the worst case of the empirically best arm is better than the best case of $j$.

**Q4.** Show that $i^{\ast}$ is never eliminated on the good event.
**A.** $\hat\mu_{\hat\imath}\ge\mu_{\hat\imath}-b\ge\mu_{i^{\ast}}-b\ge\hat\mu_{i^{\ast}}-2b$, so $\hat\mu_{i^{\ast}}-\hat\mu_{\hat\imath}\le2b$, never exceeding the threshold $2b$ required for elimination.

**Q5.** When is a suboptimal arm $k$ guaranteed to be eliminated?
**A.** When $\Delta_k>4b(t)$, because then $\hat\mu_k-\hat\mu_{\hat\imath}\ge\Delta_k-2b>2b$.

**Q6.** Define the good event and bound its complement.
**A.** $G=\bigcap_{i,t}\{\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)\}$; $\Pr[G^c]\le\sum_{i,t}2e^{-2tb(t)^2}$; with $b(t)=\sqrt{\ln(2dT^2)/(2t)}$ this is $\le dT\cdot\frac1{dT^2}=\frac1T$.

**Q7.** Why do we want $\Pr[G^c]\le1/T$?
**A.** On $G^c$ regret is at most $T$, so its contribution $T\cdot\Pr[G^c]$ is $O(1)$.

**Q8.** How many times can SE pull a suboptimal arm?
**A.** About $\frac{8\ln(2dT^2)}{\Delta_k^2}$ (from $\Delta_k>4b(t)$).

**Q9.** SE's gap-dependent regret?
**A.** $8\ln(2dT^2)\sum_{k\ne i^{\ast}}\frac1{\Delta_k}+1=O(\sum\frac{\ln T}{\Delta_k})$.

**Q10.** Derive the gap-independent bound.
**A.** Split at $\varepsilon$: small gaps $\le T\varepsilon$, large gaps $\le\frac{8d\ln(2dT^2)}\varepsilon$; $\varepsilon^{\ast}=\sqrt{8d\ln(2dT^2)/T}$; $R_T\le2\sqrt{8dT\ln(2dT^2)}+1$.

**Q11.** Why is SE better than ETC even though both use confidence-type arguments?
**A.** It needs no gap knowledge and attains $\log T$ (gap-dependent) and $\sqrt T$ (gap-independent) simultaneously; ETC needs the gap and has $T^{2/3}$.

**Q12.** State the UCB algorithm.
**A.** Pull each arm once; then play $\arg\max_i[\hat\mu_i+b_i(t)]$ with $b_i(t)=\sqrt{\ln(2dT^2)/(2n_i(t-1))}$.

**Q13.** Why is UCB called "optimism in the face of uncertainty"?
**A.** Each arm's mean is assumed to be its upper confidence bound; arms with few pulls have wide intervals and get the benefit of the doubt.

**Q14.** Prove $\Delta_i\le2b_i(t)$ when a suboptimal arm is played.
**A.** On $G$: $\mu_i+2b_i\ge\hat\mu_i+b_i=\mathrm{UCB}_i\ge\mathrm{UCB}_{i^{\ast}}\ge\mu_{i^{\ast}}$.

**Q15.** What does that imply for the number of pulls?
**A.** $n_i(t-1)\le\frac{2\ln(2dT^2)}{\Delta_i^2}$, so $N_i(T)\le1+\frac{2\ln(2dT^2)}{\Delta_i^2}$.

**Q16.** UCB's regret?
**A.** $O(\sum_{i\ne i^{\ast}}\frac{\ln T}{\Delta_i})$ gap-dependent; $O(\sqrt{dT\ln T})$ gap-independent (same order as SE).

**Q17.** Why not choose the arm with the highest *lower* confidence bound?
**A.** Well-explored arms have narrower intervals, hence higher LCBs, so they are favoured and explored even more; under-explored arms are never resolved ("rich get richer"). It behaves like greedy.

**Q18.** If arms are losses instead of rewards, what is UCB's rule?
**A.** $\arg\min_i[\hat\mu_i-b_i(t)]$ (equivalently UCB on rewards $1-\ell$).

**Q19.** Compare SE and UCB.
**A.** Same confidence radius, same order of regret; SE plays all survivors equally and eliminates explicitly (constant 8), UCB picks one arm by optimism with no elimination (constant 2 in the bound, better in practice).

**Q20.** Why does the regret bound depend on $\Delta_i$ if the algorithm doesn't use it?
**A.** The confidence radius shrinks with the number of pulls; the number of pulls needed before an arm can be discarded (or stops being optimistic) is determined by its gap.

---

## 15. Lecture slips / things to double-check

1. **Hoeffding factor 2.** In SE the lecturer first writes the tail bound without the factor 2 ("I think I missed a constant 2"), then corrects it. The two-sided bound is $2e^{-2tb^2}$; with it, $b(t)=\sqrt{\ln(2dT^2)/(2t)}$ gives exactly $\Pr[G^c]\le1/T$.
2. **Transcript noise in $b(t)$ and $T$ vs $t$.** The transcript writes "$\log2dt^2$" where capital $T$ is meant (horizon), and in the UCB lecture says "choose $b_i(t)$ as 2 square root of ..."; the "2" is a stray (the later algebra, $\Delta_i^2\le4b^2=\frac{2\ln(2dT^2)}{n_i}$, matches $b_i(t)=\sqrt{\ln(2dT^2)/(2n_i(t-1))}$).
3. **Loss vs reward.** Lecture 1 (SE) is in the loss setting; Lecture 2 describes SE "in the reward setting" and UCB in the reward setting. The SE rule in rewards would be: eliminate $j$ if $\hat\mu_j+b<\hat\mu_{\hat\imath}-b$ with $\hat\imath=\arg\max$. These notes keep the lecture's conventions.
4. **Rounding.** The lecture omits the "+1" from rounding in SE's pull bound ($t$ must be an integer phase); UCB includes it. It is lower order ($\sum_i\Delta_i\le d$).
5. **UCB gap-independent constants.** The lecture says "same analysis as SE" and states the order only; my constants ($2\sqrt{2dT\ln(2dT^2)}+d+1$) are computed here. Also the lecture writes the order as $\sqrt{dT\ln T}$ or $\sqrt{dT\log(dT)}$ — same order.
6. **Random number of pulls in UCB.** The lecture applies Hoeffding to $\hat\mu_i$ after $n_i(t-1)$ pulls and a union bound over rounds; since $n_i(t-1)$ is random (it depends on past rewards), a fully rigorous proof uses the standard "reward table / stack of rewards" argument and a union bound over the values $n\in\{1,\dots,T\}$. This is a technicality; the final bounds are the same. *(Beyond the lecture.)*
7. **Optimality is stated, not proved.** The lecture says the orders ($\log T$, $\sqrt T$) are the best possible up to log factors ("I didn't prove it"). The matching lower bounds are known results (beyond the lecture).
8. **The phase "budget of $T$ pulls".** In SE the budget is counted in pulls, so the last phase may be incomplete; this doesn't affect the bounds.
9. **Why $t^2$ inside the log.** $\ln(2dT^2)=\ln(2d)+2\ln T$ is $O(\ln(dT))$; some statements in the transcript drop $d$ or the factor 2 inside the order notation.
10. **Practical comparison claims** ("UCB works better than SE in practice") are the lecturer's; the code reproduces this on one instance only.

---

## 16. Runnable verification code

Checks numerically: the union bound $\Pr[G^c]=1/T$ for $b(t)=\sqrt{\ln(2dT^2)/(2t)}$; the deterministic logic of SE on the good event (best arm never eliminated; arms with gap $>4b$ always eliminated) over $10^5$ random trials; simulations of SE (loss setting) and UCB (reward setting) against the pull-count and regret bounds, with UCB's regret below SE's; the failure of the pessimistic LCB rule; the equivalence of UCB on rewards and "$\arg\min(\hat\mu-b)$" on losses; and the optimal threshold $\varepsilon^{\ast}$ and value $2\sqrt{C\,dT\ln(2dT^2)}$ for $C=8$ (SE) and $C=2$ (UCB). Requires `numpy` and `scipy`. Save as `verify_w11.py` and run `python verify_w11.py`.

```python
"""Runnable sanity checks for SDM Week 11: Successive Elimination (SE) and UCB for stochastic bandits."""
import numpy as np
from scipy.optimize import minimize_scalar
rng = np.random.default_rng(7)

# ---------- 1. Union bound:  sum_{t<=T} sum_{i<=d} 2 exp(-2 t b(t)^2) = 1/T   for  b(t) = sqrt(ln(2 d T^2) / (2 t)) ----------
for d, T in [(2, 100), (5, 10**4), (20, 10**6)]:
    t = np.arange(1, T + 1); b = np.sqrt(np.log(2 * d * T**2) / (2 * t))
    tot = d * np.sum(2 * np.exp(-2 * t * b**2))
    print(f"[union bound] d={d:2d} T={T:8d}:  P(G^c) <= {tot:.3e}  vs 1/T = {1/T:.3e}")
    assert np.isclose(tot, 1 / T)

# ---------- 2. Deterministic logic of the good event (loss setting) ----------
# (a) the best arm is never eliminated, (b) an arm with gap > 4 b is always eliminated, whenever |muhat_i - mu_i| <= b for all i
viol_a = viol_b = n_b = 0
for _ in range(100000):
    d = rng.integers(2, 7); mu = rng.random(d); b = rng.random() * 0.2 + 1e-3
    muhat = mu + rng.uniform(-b, b, d)                       # a point of the good event
    ihat = int(np.argmin(muhat)); istar = int(np.argmin(mu))
    eliminated = muhat[ihat] + b < muhat - b                 # SE rule: muhat_ihat + b < muhat_j - b
    if eliminated[istar]: viol_a += 1
    gaps = mu - mu[istar]
    for j in range(d):
        if gaps[j] > 4 * b:
            n_b += 1; viol_b += int(not eliminated[j])
print(f"[SE logic] best arm eliminated in {viol_a} of 100000 good-event trials; arms with gap > 4b not eliminated: {viol_b} of {n_b}")
assert viol_a == 0 and viol_b == 0

# ---------- 3. Simulation of Successive Elimination (loss setting) ----------
def successive_elimination(mu, T, rng):
    d = len(mu); active = list(range(d)); sums = np.zeros(d); pulls = np.zeros(d, int); used = 0; n = 0
    L = np.log(2 * d * T**2)
    while used < T:
        if len(active) == 1:
            pulls[active[0]] += T - used; break                  # only one arm left: play it for the rest
        for i in active:                                         # one phase: every active arm once
            if used == T: break
            sums[i] += rng.random() < mu[i]; pulls[i] += 1; used += 1
        else:
            n += 1; b = np.sqrt(L / (2 * n)); means = {i: sums[i] / n for i in active}
            ih = min(active, key=lambda j: means[j])
            active = [j for j in active if not (means[ih] + b < means[j] - b)]
    return pulls

mu_loss = np.array([0.30, 0.45, 0.50, 0.60, 0.70]); d = len(mu_loss); gaps = mu_loss - mu_loss.min(); sub = gaps > 0
T = 20000; L = np.log(2 * d * T**2)
P = np.array([successive_elimination(mu_loss, T, rng) for _ in range(100)])
reg = (P * gaps).sum(1)
bound_dep = 8 * L * np.sum(1 / gaps[sub]) + 1
print(f"[SE] T={T}: mean regret {reg.mean():.1f} (max {reg.max():.0f}) <= gap-dependent bound 8 ln(2dT^2) sum 1/Delta_i + 1 = {bound_dep:.1f}")
print("     mean pulls of suboptimal arms:", P[:, sub].mean(0).round(1), " <= 8 ln(2dT^2)/Delta_i^2 + 1 =", (8 * L / gaps[sub] ** 2 + 1).round(1))
assert reg.mean() <= bound_dep and np.all(P[:, sub].mean(0) <= 8 * L / gaps[sub] ** 2 + 1)
print(f"     the best arm got the remaining pulls: mean {P[:,0].mean():.0f} of {T} (never eliminated in any of the 100 runs: {np.all(P[:,0] > P[:,sub].max(1))})")

# ---------- 4. Simulation of UCB (reward setting, bonus b_i(t) = sqrt(ln(2dT^2) / (2 n_i(t-1)))) ----------
def bandit_index(mu_rew, T, rng, sign=+1):
    """sign=+1: UCB (optimism, mean + b). sign=-1: LCB (pessimism, mean - b) -- the 'bad' alternative from the lecture."""
    d = len(mu_rew); L = np.log(2 * d * T**2); n = np.zeros(d); s = np.zeros(d); pulls = np.zeros(d, int)
    for t in range(T):
        i = t if t < d else int(np.argmax(s / n + sign * np.sqrt(L / (2 * n))))
        s[i] += rng.random() < mu_rew[i]; n[i] += 1
    return n

mu_rew = 1 - mu_loss                                             # same instance, as rewards (best arm 0.7)
T = 20000; L = np.log(2 * d * T**2)
Nu = np.array([bandit_index(mu_rew, T, rng, +1) for _ in range(30)])
reg_u = (Nu * gaps).sum(1); bound_u = 2 * L * np.sum(1 / gaps[sub]) + gaps.sum() + 1
print(f"[UCB] T={T}: mean regret {reg_u.mean():.1f} <= 2 ln(2dT^2) sum 1/Delta_i + sum Delta_i + 1 = {bound_u:.1f}")
print("      mean pulls of suboptimal arms:", Nu[:, sub].mean(0).round(1), " <= 1 + 2 ln(2dT^2)/Delta_i^2 =", (1 + 2 * L / gaps[sub] ** 2).round(1))
assert reg_u.mean() <= bound_u and np.all(Nu[:, sub].mean(0) <= 1 + 2 * L / gaps[sub] ** 2)
print(f"      SE regret {reg.mean():.1f} vs UCB regret {reg_u.mean():.1f}  (UCB's bound has the constant 2 instead of 8; in practice UCB is lower too)")
assert reg_u.mean() < reg.mean()

# ---------- 5. Pessimism in the face of uncertainty fails (lecture's thought experiment) ----------
T2 = 5000
Nl = np.array([bandit_index(mu_rew, T2, rng, -1) for _ in range(60)]); Nu2 = np.array([bandit_index(mu_rew, T2, rng, +1) for _ in range(60)])
print(f"[LCB vs UCB] T={T2}: mean regret LCB = {(Nl*gaps).sum(1).mean():.0f}, UCB = {(Nu2*gaps).sum(1).mean():.0f}; "
      f"fraction of LCB runs that pulled the best arm in < 50% of rounds: {np.mean(Nl[:,0] < 0.5*T2):.2f}")
assert (Nl * gaps).sum(1).mean() > 2 * (Nu2 * gaps).sum(1).mean() and np.mean(Nl[:, 0] < 0.5 * T2) > 0.1

# ---------- 6. Loss <-> reward: UCB on rewards = 'LCB' (argmin of mean - b) on losses  (identical decisions on the same samples) ----------
d6, T6 = 4, 3000; mu6 = np.array([0.2, 0.4, 0.5, 0.7]); U = rng.random((d6, T6)); L6 = np.log(2 * d6 * T6**2)
def run_rewards():
    n = np.zeros(d6, int); s = np.zeros(d6); acts = []
    for t in range(T6):
        i = t if t < d6 else int(np.argmax(s / n + np.sqrt(L6 / (2 * n))))
        s[i] += 1 - (U[i, n[i]] < mu6[i]); n[i] += 1; acts.append(i)      # reward = 1 - loss
    return acts
def run_losses():
    n = np.zeros(d6, int); s = np.zeros(d6); acts = []
    for t in range(T6):
        i = t if t < d6 else int(np.argmin(s / n - np.sqrt(L6 / (2 * n))))
        s[i] += (U[i, n[i]] < mu6[i]); n[i] += 1; acts.append(i)
    return acts
assert run_rewards() == run_losses()
print("[loss vs reward] UCB on rewards (argmax mean + b) = argmin(mean_loss - b) on losses: identical action sequences")

# ---------- 7. Gap-independent bounds: optimise the threshold epsilon ----------
for name, c, dep in [("SE ", 8, 8), ("UCB", 2, 2)]:
    d, T = 10, 10**5; Lg = np.log(2 * d * T**2)
    f = lambda e: T * e + c * d * Lg / e
    r = minimize_scalar(f, bounds=(1e-6, 1), method="bounded", options={"xatol": 1e-12})
    cl = np.sqrt(c * d * Lg / T); val = 2 * np.sqrt(c * d * Lg * T)
    print(f"[gap-independent {name}] d={d} T={T}: eps* numeric {r.x:.5f} closed {cl:.5f}; min value {r.fun:.1f} = 2 sqrt({c} d T ln(2dT^2)) = {val:.1f}")
    assert np.isclose(r.x, cl, rtol=1e-4) and np.isclose(r.fun, val, rtol=1e-6)
print("All checks passed.")

```

**Expected output** (Monte-Carlo numbers vary slightly with the seed/NumPy version; the assertions are what matter)

```text
[union bound] d= 2 T=     100:  P(G^c) <= 1.000e-02  vs 1/T = 1.000e-02
[union bound] d= 5 T=   10000:  P(G^c) <= 1.000e-04  vs 1/T = 1.000e-04
[union bound] d=20 T= 1000000:  P(G^c) <= 1.000e-06  vs 1/T = 1.000e-06
[SE logic] best arm eliminated in 0 of 100000 good-event trials; arms with gap > 4b not eliminated: 0 of 148658
[SE] T=20000: mean regret 772.1 (max 973) <= gap-dependent bound 8 ln(2dT^2) sum 1/Delta_i + 1 = 3096.3
     mean pulls of suboptimal arms: [1972.5 1096.7  492.3  272.9]  <= 8 ln(2dT^2)/Delta_i^2 + 1 = [7862.2 4422.9 1966.3 1106.5]
     the best arm got the remaining pulls: mean 16166 of 20000 (never eliminated in any of the 100 runs: True)
[UCB] T=20000: mean regret 161.7 <= 2 ln(2dT^2) sum 1/Delta_i + sum Delta_i + 1 = 775.9
      mean pulls of suboptimal arms: [407.2 230.2 100.4  61.2]  <= 1 + 2 ln(2dT^2)/Delta_i^2 = [1966.3 1106.5  492.3  277.4]
      SE regret 772.1 vs UCB regret 161.7  (UCB's bound has the constant 2 instead of 8; in practice UCB is lower too)
[LCB vs UCB] T=5000: mean regret LCB = 363, UCB = 116; fraction of LCB runs that pulled the best arm in < 50% of rounds: 0.37
[loss vs reward] UCB on rewards (argmax mean + b) = argmin(mean_loss - b) on losses: identical action sequences
[gap-independent SE ] d=10 T=100000: eps* numeric 0.14428 closed 0.14428; min value 28856.4 = 2 sqrt(8 d T ln(2dT^2)) = 28856.4
[gap-independent UCB] d=10 T=100000: eps* numeric 0.07214 closed 0.07214; min value 14428.2 = 2 sqrt(2 d T ln(2dT^2)) = 14428.2
All checks passed.
```

---
*End of Week 11 notes.*
