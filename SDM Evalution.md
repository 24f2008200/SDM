# Sequential Decision Making — The Story of the Course
**How every technique was introduced, what it solved, how it failed, and which next technique repaired it**

> A narrative companion to the weekly notes and the master formula table (`sequential_decision_making_MASTER_formula_table_weeks1-12.md`).
> Each stage follows one template: **Problem $\to$ Idea $\to$ What it achieves (the bound) $\to$ Where it breaks $\to$ The fix that follows.**
> Numbers marked *(measured)* come from the runnable demo at the end (Section 11). Tags: **[L]** from the lecture, **[D]** my derivation/known result beyond the lecture.

---

## Table of Contents
1. [The whole course on one page](#1-the-whole-course-on-one-page)
2. [Lineage diagram](#2-lineage-diagram)
3. [The chain table: technique $\to$ drawback $\to$ fix](#3-the-chain-table-technique--drawback--fix)
4. [Part I — Full information: experts and online learning](#4-part-i--full-information-experts-and-online-learning)
5. [Part II — Partial information: adversarial bandits](#5-part-ii--partial-information-adversarial-bandits)
6. [Part III — Stochastic bandits: from blind to adaptive exploration](#6-part-iii--stochastic-bandits-from-blind-to-adaptive-exploration)
7. [Part IV — Using structure: LinUCB](#7-part-iv--using-structure-linucb)
8. [The recurring moves (what every "fix" actually was)](#8-the-recurring-moves-what-every-fix-actually-was)
9. [The arc of the regret rates](#9-the-arc-of-the-regret-rates)
10. [Proof-tool lineage and the failure gallery](#10-proof-tool-lineage-and-the-failure-gallery)
11. [Runnable demo: see each failure and each fix](#11-runnable-demo-see-each-failure-and-each-fix)
12. [Twelve sentences to remember the whole story](#12-twelve-sentences-to-remember-the-whole-story)
13. [Decision guide: if you see X, think Y](#13-decision-guide-if-you-see-x-think-y)
14. [Caveats](#14-caveats)

---

## 1. The whole course on one page

The course asks one question again and again: **how do you make a sequence of decisions, learning as you go, and still be nearly as good as the best fixed choice in hindsight?** The measure is **regret**:
$$R_T=\text{(your total loss)}-\min_{\text{fixed choice}}(\text{its total loss}).$$

The development has **four movements**, and in each movement the next technique exists *because* the previous one broke:

| Movement | Weeks | Feedback | The thread |
|---|---|---|---|
| **I. Full information** | 1–6 | you see the loss of every action | Majority $\to$ Weighted Majority $\to$ Randomized WM $\to$ **Hedge**; then FTL $\to$ **FTRL** $\to$ OGD / Hedge again |
| **II. Adversarial bandits** | 7–8 | you see only the loss of the action you took | Hedge $+$ importance weighting $=$ **EXP3**; contexts; expert advice |
| **III. Stochastic bandits** | 8–12 | i.i.d. rewards: the past predicts the future | greedy / uniform $\to$ ETC $\to$ $\varepsilon$-greedy $\to$ **Successive Elimination** $\to$ **UCB** $\to$ **Thompson sampling** |
| **IV. Structure across arms** | 12 | reward is linear in features | UCB $\to$ **LinUCB** (ridge regression) |

(The fourth paradigm, *partial information with state change* = reinforcement learning, is the next course.)

---

## 2. Lineage diagram

```mermaid
flowchart TD
    A["Majority<br/>guru exists: log2 d mistakes"] -->|"no guru; one error kills the best expert"| B["Weighted Majority<br/>soft elimination"]
    B -->|"deterministic: Cover forces T/2 regret"| C["Randomized WM<br/>sqrt(T ln d)"]
    C -->|"only 0/1 losses; needs T"| D["Hedge<br/>general losses in [0,B]"]
    C -->|"needs T"| C2["Doubling trick"]
    D -->|"n! actions: too many weights"| E["Combinatorial Hedge<br/>Birkhoff, Caratheodory, Sinkhorn"]
    D -->|"linear loss on simplex only"| F["FTL<br/>general functions"]
    F -->|"linear losses: unstable, linear regret"| G["FTRL<br/>regularise"]
    G -->|"L2 on simplex: sqrt(dT) is too big"| H["entropy regulariser = Hedge"]
    G -->|"convex losses"| I["OGD / OCO / SGD"]
    D -->|"only one coordinate of loss seen"| J["EXP3<br/>importance weighting"]
    J -->|"expectation only"| K["EXP3-IX / EXP3.P"]
    J -->|"contexts"| L["CMAB-EXP3"]
    J -->|"expert advice"| M["naive -> mixing (EXP4-type)"]
    J -->|"i.i.d. rewards: expect log T"| N["greedy / uniform: fail"]
    N -->|"explore enough first"| O["ETC<br/>needs the gap"]
    O -->|"interleave"| P["epsilon-greedy<br/>still blind, T^(2/3)"]
    P -->|"explore adaptively"| Q["Successive Elimination"]
    Q -->|"treats survivors equally"| R["UCB<br/>optimism"]
    R -->|"another route"| S["Thompson sampling<br/>posterior sampling"]
    R -->|"independent arms share nothing"| T2["LinUCB<br/>ridge + V-norm bonus"]
```

*(If the diagram does not render, read the chain table in Section 3; it carries the same information.)*

---

## 3. The chain table: technique $\to$ drawback $\to$ fix

| # | Technique | Introduced to fix | What it achieves | The drawback it exposes | Fixed by |
|---|---|---|---|---|---|
| 1 | **Majority** (eliminate wrong experts, vote) | starting point: one expert is perfect | $\le\lceil\log_2d\rceil$ mistakes, **optimal** | needs a perfect expert; one slip eliminates the best expert; without a guru, mistakes can be forced to $T$ | regret as the goal; *soft* elimination (2) |
| 2 | **Regret** (compare with best expert) | mistakes are an impossible target | sensible yardstick; "no-regret" $=R_T/T\to0$ | — | the algorithms below |
| 3 | **Weighted Majority** (shrink wrong experts by $1-\epsilon$) | Majority's hard elimination | $M\le2(1+\epsilon)m^*+\frac{2\ln d}{\epsilon}$ | the $m^*$ term: **not sublinear**; being **deterministic**, Cover's adversary forces regret $\ge T/2$ | randomisation (4) |
| 4 | **Cover's example + oblivious adversary** | is no-regret possible at all? | deterministic is hopeless; **randomisation is essential** | — | **Randomized WM** (5) |
| 5 | **Randomized WM** (play expert $k$ w.p. $\propto w_k$) | WM's determinism | $\mathbb E[R_T]\le\frac{\ln d}{\epsilon}+\epsilon m^*$; tuned $2\sqrt{T\ln d}$ | $\epsilon^*$ needs $T$; restarting in equal blocks fails; only 0/1 mistakes | doubling trick (6); Hedge (8) |
| 6 | **Doubling trick** (blocks $1,2,4,\dots$, restart) | unknown horizon | $\le(4+2\sqrt2)\sqrt{T\ln d}\approx6.83\sqrt{T\ln d}$ | a constant factor lost | accepted |
| 7 | **Lower bound $\Omega(\sqrt T)$** (coin-flip adversary) | can $\sqrt T$ be improved? | RWM is optimal in $T$ | — | — |
| 8 | **Hedge** ($w\leftarrow we^{-\eta\ell}$) | RWM only handles 0/1 losses | any loss vector in $[0,B]^d$: $B\sqrt{2T\ln d}$ | exponentially many actions; linear loss on the simplex only; needs $B,T$ | combinatorial Hedge (9); FTL/FTRL (10–11) |
| 9 | **Combinatorial Hedge** (permutation matrices, Birkhoff, Carathéodory, Sinkhorn) | $d=n!$ makes Hedge infeasible | poly-time per round, $\sqrt{T\ln n!}$ | still linear losses on a special polytope | general online learning (10) |
| 10 | **FTL** (follow the leader) / **BTL** (analysis tool) | arbitrary action sets and loss *functions* | $O(\log T)$ for quadratic losses | **linear losses: $\Theta(T)$** (leader flips between extremes: unstable) | regularisation: FTRL (11) |
| 11 | **FTRL** (FTL + regulariser $R$) | FTL's instability | generic bound $R(u)-R(w_1)+\sum[f_t(w_t)-f_t(w_{t+1})]$; $L_2\Rightarrow$ **OGD**, $\sqrt2BL\sqrt T$ | on the simplex $L_2$ gives $\sqrt{2dT}$, far worse than Hedge's $\sqrt{2T\ln d}$ | **entropy** regulariser $=$ Hedge (12) |
| 12 | **Entropic FTRL $=$ Hedge** | geometry mismatch | recovers $\sqrt{T\ln d}$; Hedge is now *derived* | — | (the same idea powers EXP3) |
| 13 | **OCO / OGD / SGD** | convex (not just linear) losses; offline optimisation | linearise: $\sqrt2BL\sqrt T$; SGD: $O(1/\sqrt T)$ | $\sqrt T$ cannot beat linear losses; (strong convexity $\Rightarrow\log T$) | — |
| 14 | **EXP3** (Hedge on an importance-weighted estimate) | only $\ell_{t,I_t}$ is observed | $\sqrt{2Td\ln d}$ ($\sqrt d$ price for partial feedback) | expectation only; high variance | EXP3-IX (15) |
| 15 | **EXP3-IX / EXP3.P** | EXP3's variance | high-probability regret, same order | — | — |
| 16 | **CMAB-EXP3** (one EXP3 per context) | contexts | $\sqrt{2TKd\ln d}$ vs the best *policy* | $K$ huge; contexts unrelated, nothing shared | structure: LinUCB (24) |
| 17 | **Bandits with expert advice**: naive $\to$ mixing | experts give distributions over arms | naive $\sqrt{2TL\ln L}$; mixing $\sqrt{2Td\ln L}$ [D] | the naive version updates only one expert per round | mixing: every expert updated |
| 18 | **Greedy** and **uniform exploration** | stochastic bandits: first baselines | — | greedy locks in (constant-probability bad commitment); uniform ignores the data: both **linear** | ETC (19) |
| 19 | **ETC** (explore $T_0/d$ each, commit) | enough exploration before committing | known gap: $\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$ | **needs the gap**; unknown gap: $O(dT^{2/3})$; blind one-shot | $\varepsilon$-greedy (20)... then adaptivity (21) |
| 20 | **$\varepsilon$-greedy** (interleaved exploration) | ETC's rigid phases | same $T^{2/3}$ without the gap (stated) | still **blind**: exploration ignores how arms perform | adaptive exploration (21) |
| 21 | **Successive Elimination** (confidence intervals; drop provably bad arms) | blind exploration | $\sum\frac{\ln T}{\Delta_i}$ and $\sqrt{dT\ln dT}$ with **no gap needed** | survivors treated alike; big constants | UCB (22) |
| 22 | **UCB** ($\hat\mu_i+$ bonus: optimism) | SE's rigidity | same order, constant $2$ not $8$; no phases | independent arms; needs Hoeffding radii | TS (23); LinUCB (24) |
| 23 | **Thompson sampling** (sample from posteriors) | an alternative to confidence radii | optimal order (stated), no radii or tuning | Bernoulli/priors; proofs hard | — |
| 24 | **LinUCB** (ridge + $\sqrt{x^\top V^{-1}x}$) | arms share structure; infinite arm sets | $O(d\sqrt T\log T)$: depends on dimension, not on number of arms | $A_t$ singular $\to$ ridge (bias); confidence proof needs heavy tools | reinforcement learning (next course) |

---

## 4. Part I — Full information: experts and online learning

### 4.1 Majority — the clean starting point
* **Problem.** $d$ experts give $0/1$ advice each day; **one of them is a guru** (never wrong). Minimise *mistakes*.
* **Idea.** Keep the experts that have never been wrong; predict by majority vote. Every mistake removes at least half of the survivors.
* **Achieves.** $\le\lceil\log_2d\rceil$ mistakes, independent of $T$, and an adversary argument shows **no algorithm can do better**.
* **Where it breaks.** (i) There is no guru in real life. (ii) Elimination is **irreversible**: the best expert, after one error, is gone forever. (iii) Without a guru, an unrestricted adversary can make *any* algorithm err in *every* round — **mistakes are the wrong target**.
* **The fix.** Change the target to **regret against the best expert**, and replace deletion with *down-weighting*.

### 4.2 Weighted Majority — soft elimination, and the wall it hits
* **Idea.** Instead of deleting a wrong expert, multiply its weight by $(1-\epsilon)$. Predict the weighted majority. $\epsilon=1$ gives back Majority.
* **Analysis (the template that returns all course long).** Track $\Phi_t=\sum_kw_{t,k}$. A mistake shrinks $\Phi$ by a factor $\le1-\epsilon/2$ (the weighted majority was wrong); $\Phi$ never drops below the best expert's weight $(1-\epsilon)^{m^*}$. Take logs.
* **Achieves.** $M\le2(1+\epsilon)m^*+\frac{2\ln d}{\epsilon}$.
* **Where it breaks.** The bound contains $m^*$ with a constant $\ge1$ in front: if even the best expert errs linearly, **regret is linear**. Worse, **Cover's example** (two constant experts; the adversary reads the prediction and flips it) forces regret $\ge T/2$ on *every deterministic algorithm* — so this is not WM's fault in the analysis; it is **determinism**. *(measured: regret $/T=0.50$ — Section 11.)*
* **The fix.** **Randomise**, and restrict the adversary to an **oblivious** one (it fixes the whole sequence in advance and sees the algorithm's code but not its coin flips).

### 4.3 Randomized Weighted Majority — randomisation is the key ingredient
* **Idea.** Same weights and same update, but **predict $1$ with probability $p_t$ = fraction of weight on experts saying $1$**. Then $\Pr[\text{mistake}]=\lvert p_t-y_t\rvert$, and $\Phi_{t+1}=\Phi_t(1-\epsilon\lvert p_t-y_t\rvert)$: the "2" from "majority" disappears.
* **Achieves.** $\mathbb E[R_T]\le\frac{\ln d}{\epsilon}+\epsilon m^*$; with $\epsilon^*=\sqrt{\ln d/T}$: $\ \mathbf{2\sqrt{T\ln d}}$ — **sublinear, finally no-regret**. *(measured: regret$/\sqrt T\approx0.4$.)*
* **Why it works (intuition).** Randomness *enlarges the algorithm's decision space* from $\{0,1\}$ to $[0,1]$ ($p_t$); the adversary stays binary.
* **Where it breaks.** (i) $\epsilon^*$ depends on $T$; restarting in **equal-size blocks** leaves regret linear. (ii) Only $0/1$ mistakes.
* **The fixes.**
  * **Doubling trick** (blocks $1,2,4,8,\dots$, restart): geometric block costs, dominated by the last block, $\le(4+2\sqrt2)\sqrt{T\ln d}$. A *generic* recipe for turning a finite-horizon algorithm into an anytime one.
  * **Lower bound.** With two constant experts and coin-flip labels, *any* algorithm has $\mathbb E[R_T]=\Omega(\sqrt T)$: RWM's rate in $T$ **cannot be improved**.
  * **Hedge** for general losses (next).

### 4.4 Hedge — RWM for arbitrary losses
* **Problem.** Real losses are numbers, not $0/1$ errors (money lost, distance travelled).
* **Idea.** Replace the "wrong expert" shrink by a smooth, loss-proportional shrink: $w_{t+1,i}=w_{t,i}e^{-\eta\ell_{t,i}}$, $p_t=w_t/\Phi_t$. RWM is the special case $\ell\in\{0,1\}$. The **linear game on the simplex** ($\langle p_t,\ell_t\rangle$ vs the best corner) is the new, general frame.
* **Achieves.** Same potential proof with $e^x\le1+x+\frac{x^2}2$: $R_T\le\frac{\ln d}{\eta}+\frac{\eta TB^2}{2}$, tuned $\eta^*=\frac1B\sqrt{\frac{2\ln d}{T}}$: $\ B\sqrt{2T\ln d}$.
* **Where it breaks.** (i) **Exponentially many actions** (e.g. $n!$ assignments): one weight per action is infeasible. (ii) Only **linear** losses on the **simplex**. (iii) Needs $B$ and $T$.
* **The fixes.** (i) Combinatorial Hedge. (ii) Re-think everything as *general online learning* (FTL/FTRL).

### 4.5 Combinatorial Hedge — Hedge without the exponential
* **Problem.** Assignment of $n$ vehicles to $n$ routes: $d=n!$ actions.
* **Idea (three representation moves).** (1) Represent each action by a **permutation matrix** (loss stays linear, dimension $n^2$). (2) A distribution over actions is a point of the convex hull $=$ **doubly stochastic matrices** (**Birkhoff**): maintain *one matrix*, not $n!$ weights. (3) To *play*, decompose the matrix into $\le n^2$ permutation matrices (**Carathéodory**, made algorithmic by repeated bipartite **matching**); to *update*, multiply entries by $e^{-\eta L}$ and re-balance with **Sinkhorn** (alternating row/column normalisation: the analogue of "divide by $\Phi$").
* **Achieves.** Hedge's $O(\sqrt{T\ln n!})=O(\sqrt{Tn\ln n})$ with polynomial work per round.
* **Where it breaks / what it taught.** It is still linear losses and one specific polytope — but it left the **recipe**: represent actions so the loss is linear, then be able to **project** and **decompose**.

### 4.6 FTL and BTL — the simplest idea for *general* losses
* **Problem.** Handle arbitrary loss **functions** $f_t$ on an arbitrary action set.
* **Idea.** **Follow the Leader:** play the minimiser of the total loss so far. *Analysis trick:* **Be the Leader** (which peeks at $f_t$) beats every fixed point (induction), so $R_T(\text{FTL})\le\sum_t[f_t(w_t)-f_t(w_{t+1})]$ — regret is controlled by **how much one extra function moves the leader**.
* **Achieves.** For quadratic losses $\frac12\lVert w-z_t\rVert^2$ the leader is the **running mean**; one new point moves it by $\frac1t$, so $R_T\le4L^2(1+\ln T)=O(\log T)$.
* **Where it breaks.** For **linear** losses the leader is an extreme point and **flips every round**: gap $2$ per round, $R_T=\Theta(T)$ (*measured: regret$/T=0.50$*). FTL is **unstable** exactly where curvature is absent.
* **The fix.** Make the leader stable: **regularise**.

### 4.7 FTRL — stability by regularisation, and the geometry lesson
* **Idea.** $w_t=\arg\min_w[\sum_{i<t}f_i(w)+R(w)]$ — FTL with a "round zero" whose function *we* choose. Generic bound: $R_T(u)\le R(u)-R(w_1)+\sum_t[f_t(w_t)-f_t(w_{t+1})]$ ("price of the regulariser" + "sensitivity").
* **Choice 1: $R(w)=\frac1{2\eta}\lVert w\rVert^2$.** The iterates are $w_{t+1}=w_t-\eta z_t$: **online gradient descent**, regret $\sqrt2BL\sqrt T$ — sublinear for linear losses.
* **Where it breaks.** Put Hedge's game (simplex, losses in $[-1,1]^d$) into this frame: $B=1$, $L=\sqrt d$ gives $\sqrt{2dT}$, **exponentially worse in $d$** than Hedge's $\sqrt{2T\ln d}$. The $L_2$ ball does not match the geometry of probability vectors.
* **Choice 2: negative entropy $R(w)=\frac1\eta\sum w_i\ln w_i$.** Solving the KKT conditions gives $w_{t+1,j}\propto e^{-\eta L_{t,j}}$: **exactly Hedge**. So **Hedge is FTRL with the geometry-matched regulariser** — it is now *derived*, not pulled from a hat.
* **Beyond linear (OCO).** For convex $f_t$, the **tangent** $f_t(u)\ge f_t(w_t)+\langle u-w_t,z_t\rangle$ lets us linearise: regret $\le$ the linear game's. Online (sub)gradient descent therefore handles all convex losses with $\sqrt2BL\sqrt T$; curvature (strong convexity) would give $\log T$, linear losses show $\sqrt T$ cannot be beaten in general.
* **A bonus.** Averaging the iterates and using Jensen turns $O(\sqrt T)$ regret into $O(1/\sqrt T)$ optimisation error: **SGD** is justified by online learning.

---

## 5. Part II — Partial information: adversarial bandits

### 5.1 EXP3 — Hedge with a manufactured loss vector
* **Problem.** Now only $\ell_{t,I_t}$ is observed; Hedge needs the whole vector.
* **Idea.** Build an **importance-weighted estimate** $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}}\mathbf 1[I_t=i]$: zero except the played arm, divided by the probability of having observed it. It is **unbiased**: $\mathbb E[\hat\ell_t\mid p_t]=\ell_t$. Feed it to Hedge (**EXP3**: exponentiation, exploration, exploitation).
* **The obstacle (and the elegant fix).** $\hat\ell$ is unbounded ($1/p$ can be huge), so Hedge's step "$\langle p,\ell^2\rangle\le d$" fails. But the inequality only needs $\hat\ell\ge0$, and **in expectation the probabilities cancel**: $\mathbb E\sum_ip_{t,i}\hat\ell_{t,i}^2=\sum_i\ell_{t,i}^2\le d$.
* **Achieves.** $R_T\le\frac{\ln d}{\eta}+\frac{\eta Td}{2}$, $\eta^*=\sqrt{2\ln d/(Td)}$: $\ \sqrt{2Td\ln d}$ — Hedge's rate **times $\sqrt d$**, the price of seeing one coordinate. EXP3 *learns $\sqrt d$ times slower* because its estimate is less trustworthy.
* **Where it breaks.** Only an **expected** regret; the estimates have high variance, so single runs can deviate.
* **The fix.** **EXP3-IX** divides by $p_{t,i}+\gamma$ (estimates $\le1/\gamma$: bounded, slightly optimistic: "implicit exploration") and **EXP3.P** mixes in uniform exploration: both give **high-probability** regret of the same order.

### 5.2 Contexts and expert advice — EXP3 as a building block
* **Contexts (finite set).** Compete with the best **policy** (a map context $\to$ arm). Since a policy chooses each context's arm independently, run **one EXP3 per context**: $R_T\le\sqrt{2d\ln d}\sum_f\sqrt{T_f}\le\sqrt{2TKd\ln d}$ (**Cauchy–Schwarz**). *Breaks* when $K$ is huge: contexts are treated as unrelated — nothing learned for one user informs another. (The cure, structure across contexts, is LinUCB.)
* **Expert advice (distributions over arms).** *Naive:* run EXP3 over the experts — only the drawn expert learns each round, regret $\sqrt{2TL\ln L}$. *Mixing (EXP4-type):* first blend $p_t=\sum_lq_{t,l}a_{t,l}$, play an arm, build the arm estimate $\hat\ell$, then pass $\hat y_{t,l}=\langle a_{t,l},\hat\ell_t\rangle$ to Hedge: **every expert** is updated each round, giving $\sqrt{2Td\ln L}$ [D].

---

## 6. Part III — Stochastic bandits: from blind to adaptive exploration

### 6.1 A new world, and two baselines that fail
* **New structure.** Arm $i$ is an i.i.d. source with mean $\mu_i$: the past **is informative** about the future. Regret **decomposes over arms**: $R_T=\sum_i\Delta_i\mathbb E[N_i(T)]$ — control how often each bad arm is pulled. We now hope for $\log T$ instead of $\sqrt T$.
* **Greedy** (pull each arm once, then commit): with constant probability the first samples mislead (two Bernoulli arms $0.4/0.6$: probability $0.16$) and it **locks onto a bad arm forever**: linear regret. *(measured: regret grows $\times10.9$ when $T$ grows $\times10$.)*
* **Uniform exploration** (random arm each round): ignores all data; regret $\frac Td\sum\Delta_i$ exactly: linear.
* **Lesson.** Both extremes fail; we must **balance exploration and exploitation**.

### 6.2 ETC — explore enough, then commit
* **Idea.** Pull each arm $T_0/d$ times, then commit to the empirical best. ($T_0=d$ is greedy; $T_0=T$ is uniform.)
* **Analysis.** $\Pr[\hat\imath=i]\le2e^{-T_0\Delta_i^2/(2d)}$, via event inclusion, the **midpoint trick** (compare each empirical mean with *its own* mean; Hoeffding), and a union bound. Regret $\le T_0+2dTe^{-T_0\Delta^2/(2d)}$.
* **Achieves.** Tuning $T_0^*=\frac{2d}{\Delta^2}\ln(T\Delta^2)$: $\ \frac{2d}{\Delta^2}(1+\ln T\Delta^2)$ — **logarithmic**.
* **Where it breaks.** $T_0^*$ needs the **gap $\Delta$** (unknown in practice).

### 6.3 The game view: what not knowing the gap costs
* **Gap-independent ETC.** Let the adversary move *after* seeing $T_0$: its best reply is the gap $\sqrt{d/T_0}$ on every suboptimal arm; the player then minimises the resulting bound: $T_0^*=e^{-1/3}dT^{2/3}$, regret $3e^{-1/3}dT^{2/3}=O(dT^{2/3})$ — **sublinear but worse than $\sqrt T$**. *(measured: growth $\times4.65\approx10^{2/3}$.)*
* **Known-gap worst case ($d=2$).** $\min\{\frac{2(1+\ln T\Delta^2)}{\Delta},T\Delta\}\le2.3\sqrt T$.
* **Lesson.** **max–min $\ne$ min–max**: *knowing* the gap gives $\sqrt T$ in the worst case; *not knowing* it, with blind exploration, costs $T^{2/3}$. ETC is **not optimal**.

### 6.4 $\varepsilon$-greedy — interleaving is not enough
* **Idea.** Each round: with probability $\varepsilon_t$ play a uniformly random arm, else the empirical best; $\sum_t\varepsilon_t$ plays the role of $T_0$.
* **Achieves.** The same story as ETC (log-type with the gap, $\varepsilon_t\propto t^{-1/3}$ and $T^{2/3}$ without) — stated, not proved.
* **Where it breaks.** The exploration coin **ignores how arms are performing**: a hopeless arm is explored as often as a promising one.
* **The fix.** Make exploration depend on **what the data say**.

### 6.5 Successive Elimination — don't explore what cannot be best
* **Idea.** Keep an active set. Each phase pulls every active arm once and forms confidence intervals of radius $b(t)=\sqrt{\frac{\ln(2dT^2)}{2t}}$. Compare the **worst case of the empirically best arm** with the **best case of every other arm**; if the former is still better, eliminate (loss setting: $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$).
* **Analysis.** On the **good event** $G$ ($\Pr[G^c]\le\frac1T$; a bad event costs $\le1$): the best arm is **never eliminated** ($\hat\mu_{i^*}-\hat\mu_{\hat\imath}\le2b$), and a suboptimal arm leaves once $\Delta_k>4b(t)$, i.e. after $\le\frac{8\ln(2dT^2)}{\Delta_k^2}$ pulls.
* **Achieves.** $8\ln(2dT^2)\sum\frac1{\Delta_k}+1$ and $2\sqrt{8dT\ln(2dT^2)}+1$ — **$\log T$ and $\sqrt T$ together, with no gap knowledge**: the algorithm has no parameter; the gaps appear only in the analysis. *(measured: growth $\times1.30$.)*
* **Where it breaks.** All survivors are pulled equally even when some look clearly better; large constants (the factor $4b$, hence $8\ln$).

### 6.6 UCB — optimism instead of elimination
* **Idea.** Play $\arg\max_i[\hat\mu_i+b_i(t)]$ with $b_i(t)=\sqrt{\frac{\ln(2dT^2)}{2n_i(t-1)}}$: the optimistic estimate. An under-explored arm has a wide bonus and gets the benefit of the doubt; a bad, well-explored arm's bonus shrinks and it is starved. No phases, no active set.
* **Analysis (same good event).** If a suboptimal $i$ is played: $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^*}\ge\mu_{i^*}$, so $\Delta_i\le2b_i$, so $N_i\le1+\frac{2\ln(2dT^2)}{\Delta_i^2}$.
* **Achieves.** Same orders as SE (constant $2$ instead of $8$; *measured: regret $\approx5\times$ lower than SE at $T=2\times10^4$*).
* **The principle.** *Optimism in the face of uncertainty.* **Pessimism fails:** $\arg\max[\hat\mu-b]$ favours well-explored arms ("rich get richer") — greedy in disguise.
* **Where it breaks.** Needs Hoeffding-type radii; treats arms as **independent**.

### 6.7 Thompson sampling — the Bayesian route to the same destination
* **Idea (Bernoulli).** Keep $\mathrm{Beta}(1+S_i,1+F_i)$ for each arm (conjugate prior: the update is two counters); **sample** one value per arm and play the largest sample.
* **Why it balances exploration.** Well-explored arms have narrow posteriors (a bad one almost never wins); under-explored arms have wide posteriors and sometimes win.
* **Achieves.** The same optimal order (stated, not proved); no radii, no elimination, no tuning — and typically the best constants in practice. *(measured: growth $\times1.12$ and lowest regret in the table.)*
* **Where it breaks.** Needs a likelihood/prior model (here Bernoulli); proofs are hard (the algorithm is from the 1930s; optimality came in the 2000s).

---

## 7. Part IV — Using structure: LinUCB

* **Problem.** UCB/TS treat arms as unrelated: with a million movies you need a million estimates. In practice arms have features and **rewards are (approximately) linear in the features**.
* **Key re-reading of UCB.** With arm $i\leftrightarrow e_i$ and $\theta^*=(\mu_1,\dots,\mu_d)$: $A_t=\sum x_sx_s^\top=\mathrm{diag}(n_i)$, $b_t=\sum x_sr_s=(n_i\hat\mu_i)$, $\hat\theta_t=A_t^{-1}b_t=(\hat\mu_i)$, and $e_i^\top A_t^{-1}e_i=1/n_i$. UCB is *exactly* $\arg\max_xx^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$ — a formula that makes sense for **any** vector $x$.
* **The obstacle.** With dependent features (e.g. $(1,1)$ and $(2,2)$) $A_t$ is **singular**.
* **The fix: ridge regression.** $V_t=\lambda I+\sum xx^\top$ is always invertible: $\hat\theta_t=V_t^{-1}b_t$. *Costs:* the estimate is **biased**, and the bonus becomes $\sqrt{x^\top V_t^{-1}x}$ (no longer $1/\sqrt n$). **Cauchy–Schwarz** in the $V_t$-norm gives the confidence interval $x^\top\theta^*\in x^\top\hat\theta_t\pm\beta_t\sqrt{x^\top V_t^{-1}x}$ on the good event $\lVert\hat\theta_t-\theta^*\rVert_{V_t}\le\beta_t$ (whose probability bound needs self-normalised martingales: not proved).
* **Achieves (LinUCB).** $O(d\sqrt T\log T)$: depends on the **feature dimension**, not on the number of arms, which may be **infinite**. A reward observed for one vector informs all correlated vectors. *(measured: with 200 arms in $\mathbb R^5$, LinUCB's regret was about one third of UCB's.)*
* **What it leaves.** **State changes** (the next action affects future situations): **reinforcement learning**.

---

## 8. The recurring moves (what every "fix" actually was)

| Move | Where it appeared | Problem it removed |
|---|---|---|
| **Soften hard decisions** | Majority $\to$ WM (delete $\to$ shrink); Hedge $e^{-\eta\ell}$ | one error destroys the best expert |
| **Randomise** | WM $\to$ RWM; all bandit algorithms | deterministic algorithms are mirrored by the adversary (Cover) |
| **Generalise the loss** | $0/1$ mistake $\to$ vector (Hedge) $\to$ function (FTL, FTRL, OCO) | RWM handles only $0/1$ |
| **Balance two opposing terms** | $\epsilon^*$, $\eta^*$, $T_0^*$, $\varepsilon^*$, $\lambda$ | any single-sided choice is wasteful or unsafe; always $\frac A\eta+\eta C\Rightarrow2\sqrt{AC}$ |
| **Regularise for stability** | FTL $\to$ FTRL | leaders that flip (linear losses) |
| **Match the geometry** | $L_2$ ball vs simplex $\to$ entropy $\Rightarrow$ Hedge | $\sqrt{dT}$ instead of $\sqrt{T\ln d}$ |
| **Estimate what you cannot see** | importance weighting (EXP3, mixing) | partial feedback |
| **Doubling / restart** | RWM, any finite-horizon bound | unknown $T$ |
| **Use the structure of the environment** | i.i.d. $\Rightarrow\log T$; linear $\Rightarrow$ share across arms | treating the world as adversarial or unstructured |
| **Make exploration adaptive** | blind $\to$ SE $\to$ UCB $\to$ TS | exploring hopeless arms; needing the gap |
| **Condition on a good event** | ETC lemma $\to$ SE/UCB $\to$ LinUCB | randomness: prove things on a high-probability event, pay $\le1$ for the rest |

---

## 9. The arc of the regret rates

| Stage | Rate | What changed |
|---|---|---|
| Majority (guru) | $\lceil\log_2d\rceil$ — **constant** in $T$ | a perfect expert exists |
| Weighted Majority | $\ge m^*$ — not sublinear | deterministic |
| Deterministic vs adversary | $T/2$ — **linear** | Cover |
| RWM / Hedge | $\sqrt{T\ln d}$ | **randomisation** |
| FTL on quadratics | $\log T$ | curvature |
| FTL on linear | $\Theta(T)$ | no stability |
| FTRL / OGD | $\sqrt T$ | regularisation |
| EXP3 | $\sqrt{Td\ln d}$ | $\times\sqrt d$ for partial information |
| CMAB-EXP3 | $\sqrt{TKd\ln d}$ | $\times\sqrt K$ for independent contexts |
| Greedy / uniform | $T$ — **linear** | no / blind exploration |
| ETC, $\varepsilon$-greedy | $T^{2/3}$ (gap unknown), $\log T$ (gap known) | enough exploration |
| SE / UCB / TS | $\log T$ **and** $\sqrt{dT\ln dT}$, no gap needed | adaptive exploration |
| LinUCB | $d\sqrt T\log T$ | linear structure replaces $d$ arms by $d$ dimensions |

The arc: **linear $\to$ $\sqrt T$ (randomise) $\to$ $\sqrt d$-more for partial feedback $\to$ $\log T$ when the world is i.i.d. $\to$ $T^{2/3}$ when exploration is blind $\to$ back to $\log T$/$\sqrt T$ with adaptive exploration $\to$ $d$-dimensional when arms share structure.**

---

## 10. Proof-tool lineage and the failure gallery

### 10.1 Which analysis reused which
| Tool | Born in | Reused in |
|---|---|---|
| **Potential function** $\Phi_t=\sum w$ (upper bound by the algorithm's loss, lower bound by the best expert, take logs) | WM | RWM $\to$ Hedge $\to$ EXP3 $\to$ mixing algorithm |
| **BTL lemma / FTL gap** | FTL | FTRL (round-zero trick) $\to$ OGD $\to$ SGD |
| **Tune $\frac A\eta+\eta C$** | RWM | Hedge, FTRL, EXP3, SE/UCB threshold $\varepsilon$ |
| **Hoeffding + union bound + good event** | ETC lemma | SE and UCB (good event) $\to$ LinUCB (good event in the $V$-norm) |
| **Importance weighting + cancellation** $\mathbb E\langle p,\hat\ell^2\rangle=\sum\ell^2$ | EXP3 | mixing algorithm, EXP3-IX |
| **Game view (adversary inside, player outside)** | gap-independent ETC | known-gap vs unknown-gap comparison |
| **Linearisation by the tangent** | OCO | OGD for convex losses, SGD |

### 10.2 The failure gallery (one line each; numbers measured in Section 11)
* **Weighted Majority** vs Cover's adversary: regret$/T=0.50$ — determinism is fatal.
* **FTL on linear losses:** regret$/T=0.50$; **Hedge** on the same sequence: regret$/\sqrt T\approx0.15$.
* **Greedy:** regret grows $\times10.9$ when $T\to10T$ (linear).
* **Uniform exploration:** regret$/T=0.21$ exactly.
* **ETC without the gap:** growth $\times4.65$ ($\approx T^{2/3}$).
* **EXP3 on stochastic data** (using an adversarial algorithm where the world is i.i.d.): growth $\times3.0$ ($\approx\sqrt T$), versus $\times1.3$ for UCB.
* **$L_2$-FTRL on the simplex:** $\sqrt{2dT}$ vs Hedge $\sqrt{2T\ln d}$ (e.g. $d=1000$: $4472$ vs $372$ at $T=10^4$).
* **UCB with 200 related arms** vs LinUCB: regret $\approx213$ vs $\approx72$.

---

## 11. Runnable demo: see each failure and each fix

The script reproduces, in about half a minute, the empirical signature of each stage: WM vs RWM; FTL vs Hedge; the stochastic-bandit ladder (levels at two horizons **and** growth factors when $T$ is multiplied by 10, the robust fingerprint of each rate); and UCB vs LinUCB with shared structure. Requires `numpy`. Save as `evolution_demo.py` and run `python evolution_demo.py`.

---

## 12. Twelve sentences to remember the whole story

1. With a **perfect expert**, eliminate the wrong ones and vote: $\log_2d$ mistakes, optimal.
2. Without one, mistakes are unwinnable, so we measure **regret** against the best expert.
3. Hard elimination is replaced by **down-weighting** (WM), but a **deterministic** algorithm loses $T/2$ to Cover's adversary.
4. **Randomising** (RWM) gives $\sqrt{T\ln d}$; the **doubling trick** removes the need to know $T$; $\sqrt T$ is a lower bound.
5. **Hedge** extends RWM from 0/1 mistakes to any loss vector; **combinatorial Hedge** tames $n!$ actions.
6. For arbitrary loss functions, **FTL** works on quadratics ($\log T$) but is unstable on linear losses ($T$).
7. **FTRL** adds a regulariser: $L_2$ gives **gradient descent** ($\sqrt T$), **entropy** gives **Hedge**; convex losses reduce to linear by tangents; SGD follows.
8. With **bandit feedback**, **importance-weighted estimates** plus Hedge give **EXP3** ($\sqrt d$ more); IX/P versions give high probability; contexts and experts reuse it.
9. In the **stochastic** world greedy and uniform exploration fail; **ETC** works if you know the gap ($\log T$) and gives $T^{2/3}$ if you don't; **$\varepsilon$-greedy** is no better because it is blind.
10. **Successive elimination** uses confidence intervals to drop provably bad arms: $\log T$ and $\sqrt T$ without the gap.
11. **UCB** replaces elimination by optimism (better constants); **Thompson sampling** reaches the same order by sampling posteriors.
12. **LinUCB** rewrites UCB as linear algebra and adds ridge regression, so arms with shared structure (even infinitely many) cost only the feature dimension $d$.

---

## 13. Decision guide: if you see X, think Y

| If the problem has... | Think... |
|---|---|
| a guru among the experts | Majority |
| binary expert advice, adversarial | RWM (+ doubling) |
| real-valued losses on a probability simplex, all losses visible | Hedge |
| exponentially many structured actions | combinatorial Hedge (represent linearly; project and decompose) |
| general / convex losses | FTRL / OGD; stochastic gradients $\to$ SGD |
| only the chosen arm's loss visible, adversarial | EXP3 (IX for high probability) |
| contexts from a small finite set | one EXP3 per context |
| experts that give distributions over arms | mixing (EXP4-type) |
| i.i.d. arms, gaps unknown | SE, UCB or Thompson sampling |
| i.i.d. arms, you *do* know the gap | ETC works too (but UCB/TS need no gap) |
| rewards linear in features, many arms | LinUCB |
| actions change the state of the world | reinforcement learning (next course) |

---

## 14. Caveats

* **Order-optimal does not mean best at moderate $T$.** In the demo, at $T=2\times10^4$ the theoretical SE radius is conservative (SE explores a lot early and is not yet ahead of ETC or even EXP3 in level), while UCB and especially TS are far ahead. The *growth rates*, not the levels, are the robust signature of each method; the lecturer's advice, *try all the algorithms*, is sound.
* Tags **[D]** mark my derivations or known results (e.g. the expert-advice bounds, matching lower bounds, the $\beta_t$ formula for LinUCB); the lectures state but do not prove several results (TS regret, $\varepsilon$-greedy regret, LinUCB regret, optimality).
* The demo uses small instances and few runs; use it as an illustration, not as evidence of constants.
