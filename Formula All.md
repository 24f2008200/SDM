# Sequential Decision Making — MASTER Formula Table (Weeks 1–12)
**Revision list: every regret bound, every tuned parameter, every key inequality**

> **Everything in the course in one place.** §1 = the master table of **all 47 regret bounds / guarantees** (+ a quick finder); §2 = rates ladder; §3 = every tuned learning rate, exploration budget and threshold; §4 = the **complete formula table, week by week** (all 207 formulas from the 12 weekly notes); §5–§8 = key inequalities, lower bounds, proof templates, exam traps; §9 = a runnable calculator. Companion file: *the story of how each technique led to the next* (`sequential_decision_making_evolution_of_techniques.md`). Math is GitHub-flavoured LaTeX.
> Tags: **[L]** = stated/derived in the lecture; **[D]** = my derivation or a known result **beyond the lecture** (check before quoting in an exam); **[R]** = recalled from the literature, constants unverified.

---

## 0. Notation (global)

| Symbol | Meaning |
|---|---|
| $d$ | number of experts / arms / actions |
| $T$ | number of rounds (horizon) |
| $\ln$ | natural log; $\log_2$ only for the Majority bound |
| $m^*$ | mistakes of the best expert in hindsight (binary experts) |
| $\ell_t\in\mathbb R^d_+$ | loss vector; $\ell_{t,i}\in[0,B]$ (Hedge) or $[0,1]$ (bandits) |
| $p_t\in\Delta_d$ | algorithm's distribution; $\Delta_d=\{p\ge0,\ \sum_ip_i=1\}$ |
| $\Phi_t=\sum_iw_{t,i}$ | potential (sum of weights) |
| $\epsilon,\ \eta$ | learning rates (WM/RWM use $\epsilon$; Hedge, FTRL, EXP3 use $\eta$) |
| $f_t,\ w_t,\ S$ | loss function, learner's play, action set (general online learning) |
| $L$ | norm bound on loss vectors/gradients $\lVert z_t\rVert\le L$ (Weeks 5–6); **also** number of experts in bandits-with-advice (Week 8). Context decides |
| $B$ | bound on comparator norm $\lVert u\rVert\le B$ (FTRL/OGD) **or** loss bound $\ell\le B$ (Hedge) |
| $K=\lvert\mathcal F\rvert$ | number of contexts |
| $\Delta_i,\ N_i(T)$ | suboptimality gap and number of pulls of arm $i$ (stochastic bandits) |
| $\mu_i,\ i^*$ | true mean **loss** of arm $i$ (stochastic bandits); best arm $i^*=\arg\min_i\mu_i$; gap $\Delta_i=\mu_i-\mu_{i^*}$ |
| $\Delta$ | minimum gap $\min_{i\ne i^*}\Delta_i$ (best vs second-best arm) |
| $T_0,\ m$ | ETC exploration budget (**total**) and pulls per arm $m=T_0/d$ |
| $\hat\mu_i,\ \hat\imath$ | empirical mean of arm $i$ after exploration; arm chosen for commitment $\arg\min_i\hat\mu_i$ |
| $\varepsilon_t$ | exploration probability of $\varepsilon$-greedy at round $t$ |
| $\beta,\ b(t),\ b_i(t)$ | confidence radius / UCB bonus (SE: $b(t)=\sqrt{\ln(2dT^2)/(2t)}$; UCB: $b_i(t)=\sqrt{\ln(2dT^2)/(2n_i(t-1))}$) |
| $G$ | good event (all empirical means within their confidence radius); $\Pr[G^c]\le1/T$ |
| $S_i,\ F_i$ | Thompson sampling: number of successes / failures of arm $i$ |
| $x,\ \theta^*,\ A_t,\ V_t,\ b_t,\ \lambda$ | LinUCB: feature vector, unknown parameter, $A_t=\sum x_sx_s^\top$, $V_t=\lambda I+A_t$, $b_t=\sum r_sx_s$, ridge parameter |

---

## 1. MASTER TABLE: regret bounds for every setting

| # | Setting | Algorithm | Parameter | Regret / guarantee | Tag |
|---|---|---|---|---|---|
| 1 | Binary experts, **a perfect expert (guru) exists**; count mistakes | Majority (eliminate wrong experts) | none | mistakes $\le\lceil\log_2d\rceil$; **optimal** (adversary forces $\log_2d$) | [L] |
| 2 | Binary experts, no guru, deterministic | Weighted Majority (WM) | $\epsilon\in(0,1)$ | $M\le2(1+\epsilon)m^*+\dfrac{2\ln d}{\epsilon}$ — **not** sublinear regret | [L] |
| 3 | Same, deterministic algorithm vs adaptive adversary | any deterministic algorithm | — | $R_T\ge T/2$ (**Cover**): impossible | [L] |
| 4 | Binary experts, **randomised**, oblivious adversary | Randomized WM (RWM) | general $\epsilon$ | $\mathbb E[R_T]\le\dfrac{\ln d}{\epsilon}+\epsilon\,m^*$ | [L] |
| 5 | ″ (finite horizon, $T$ known) | RWM | $\epsilon^*=\sqrt{\dfrac{\ln d}{T}}$ (needs $T\ge4\ln d$) | $\mathbb E[R_T]\le2\sqrt{T\ln d}$ | [L] |
| 6 | ″ (infinite horizon, $T$ unknown) | RWM + **doubling trick** (blocks $1,2,4,\dots$) | $\epsilon_\ell=\sqrt{\ln d/2^\ell}$ per block | $R_T\le\dfrac{2\sqrt2}{\sqrt2-1}\sqrt{T\ln d}=(4+2\sqrt2)\sqrt{T\ln d}\approx6.83\sqrt{T\ln d}$ | [L] |
| 7 | ″ (equal-size blocks) | RWM, restarted every $K$ rounds | — | $R_T/T\le2\sqrt{\ln d/K}\not\to0$: **fails** | [L] |
| 8 | **Lower bound**, any algorithm (2 experts, coin-flip adversary) | — | — | $\mathbb E[R_T]=\Omega(\sqrt T)$ | [L] |
| 9 | Linear loss on simplex, $\ell_{t,i}\in[0,B]$ | **Hedge** | general $\eta$ | $R_T\le\dfrac{\ln d}{\eta}+\dfrac{\eta\,T\,B^2}{2}$ | [L] |
| 10 | ″ | Hedge | $\eta^*=\dfrac1B\sqrt{\dfrac{2\ln d}{T}}$ | $R_T\le\sqrt{2\,T\,B^2\ln d}=B\sqrt{2T\ln d}=O(\sqrt{T\ln d})$ | [L] |
| 11 | Combinatorial actions ($d=n!$, assignment) | Hedge on permutation matrices + Sinkhorn + matching decomposition | as Hedge | $O(\sqrt{T\ln(n!)})=O(\sqrt{T\,n\ln n})$, poly-time per round | [L] |
| 12 | General online learning, **quadratic** losses $\tfrac12\lVert w-z_t\rVert^2$, $\lVert z_t\rVert\le L$ | **FTL** (running mean) | none | $R_T\le4L^2H_T\le4L^2(1+\ln T)=O(\log T)$ | [L] |
| 13 | General online learning, **linear** losses | FTL | none | $R_T=\Theta(T)$ — **fails** (1-D counter-example: gap $2T-1.5$) | [L] |
| 14 | Linear losses, $\lVert z_t\rVert\le L$, comparator $\lVert u\rVert\le B$ | **FTRL** with $R(w)=\frac1{2\eta}\lVert w\rVert^2$ $=$ **OGD** | general $\eta$ | $R_T\le\dfrac{B^2}{2\eta}+\eta\,L^2\,T$ | [L] |
| 15 | ″ | FTRL-$L_2$ / OGD | $\eta^*=\dfrac{B}{L\sqrt{2T}}$ | $R_T\le\sqrt2\,B\,L\sqrt T=O(\sqrt T)$ | [L] |
| 16 | Simplex, $\ell\in[-1,1]^d$ via $L_2$-FTRL | FTRL-$L_2$ ($B=1,\ L=\sqrt d$) | $\eta^*=\frac{1}{\sqrt{2dT}}$ | $R_T\le\sqrt{2dT}$ — worse than Hedge by $\sqrt{d/\ln d}$ | [L] |
| 17 | Simplex, linear loss | **FTRL with entropy** $R(w)=\frac1\eta\sum w_i\ln w_i$ | as Hedge | $=$ **Hedge** exactly: $O(\sqrt{T\ln d})$ | [L] |
| 18 | **OCO**: convex $f_t$, subgradients $\lVert z_t\rVert\le L$ | online (sub)gradient descent $w_{t+1}=w_t-\eta z_t$ | $\eta^*=\frac{B}{L\sqrt{2T}}$ | $R_T\le\sqrt2\,BL\sqrt T$ | [L] |
| 19 | Strongly convex $f_t$ | (OGD variants) | — | $O(\log T)$ | stated only |
| 20 | **SGD** (convex $f$, unbiased noisy gradients, $\lVert\tilde z_t\rVert\le L$, $\lVert x^*\rVert\le B$) | $x_{t+1}=x_t-\eta\tilde z_t$, output $\bar x_T$ | $\eta^*=\frac{B}{L\sqrt{2T}}$ | $\mathbb E f(\bar x_T)-f(x^*)\le\dfrac{\sqrt2\,BL}{\sqrt T}$ | [L] |
| 21 | **Bandits** (adversarial, oblivious), $\ell\in[0,1]$ | **EXP3** (Hedge on $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}}\mathbf 1[I_t=i]$) | general $\eta$ | $\mathbb E[R_T]\le\dfrac{\ln d}{\eta}+\dfrac{\eta\,T\,d}{2}$ | [L] |
| 22 | ″ | EXP3 | $\eta^*=\sqrt{\dfrac{2\ln d}{Td}}$ | $\mathbb E[R_T]\le\sqrt{2\,T\,d\ln d}=O(\sqrt{Td\ln d})$ | [L] |
| 23 | Bandits, **high probability** | **EXP3-IX** ($\hat\ell=\frac{\ell}{p+\gamma}\mathbf 1[I_t=i]$) | $\gamma\propto\eta$ | w.p. $\ge1-\delta$: $R_T\lesssim4\sqrt{Td\ln d}+\big(2\sqrt{\tfrac{Td}{\ln d}}+1\big)\ln\tfrac2\delta$ | [R] |
| 24 | **Contextual bandits**, $K$ contexts, regret vs best policy | **CMAB-EXP3** (one EXP3 per context) | $\eta_f=\sqrt{2\ln d/(T_fd)}$ | $R_T\le\sum_f\sqrt{2T_fd\ln d}\le\sqrt{2\,T\,K\,d\ln d}$ | [L] (constant 2 mine) |
| 25 | **Bandits with expert advice**, $L$ experts (distributions over arms) — naive | meta-EXP3 over experts | $\eta^*=\sqrt{\frac{2\ln L}{TL}}$ | $\le\sqrt{2\,T\,L\ln L}$ | [D] |
| 26 | ″ — mixing algorithm ($p_t=\sum_lq_{t,l}a_{t,l}$, $\hat y_{t,l}=\langle a_{t,l},\hat\ell_t\rangle$) | EXP4-type | $\eta^*=\sqrt{\frac{2\ln L}{Td}}$ | $\le\sqrt{2\,T\,d\ln L}$ (lecture defers the analysis) | [D] |
| 27 | **Stochastic bandits**, pure exploration (uniform random arm) | — | — | $R_T=\frac Td\sum_i\Delta_i=\Theta(T)$ | [L] |
| 28 | Stochastic, **pure greedy** (pull each once, commit) | — | — | e.g. means $0.4/0.6$: $R_T\ge0.16\cdot0.2\,(T-2)=0.032(T-2)=\Theta(T)$ | [L] |
| 29 | **Stochastic bandits**, ETC($T_0$): each arm $m=T_0/d$ times, then commit to $\hat\imath=\arg\min\hat\mu_i$ for $T-T_0$ rounds; general $T_0$ | ETC | any $T_0$ | $R_T\le\sum_{i\ne i^*}\Delta_i\frac{T_0}{d}+2T\sum_{i\ne i^*}\Delta_i\,e^{-T_0\Delta_i^2/(2d)}\ \le\ T_0+2T\sum_{i\ne i^*}\Delta_i\,e^{-T_0\Delta_i^2/(2d)}$ | [L] |
| 30 | ″ key lemma (event inclusion + midpoint trick + union bound + Hoeffding) | — | — | $\Pr[\hat\imath=i]\le\Pr[\hat\mu_i\le\hat\mu_{i^*}]\le2\exp\!\big(-\tfrac{T_0\Delta_i^2}{2d}\big)$ | [L] |
| 31 | ″ **gap-dependent** ($\Delta$ **known**) | ETC | $T_0^*=\dfrac{2d}{\Delta^2}\ln(T\Delta^2)$ (needs $T\Delta^2>1$) | $R_T\le\dfrac{2d}{\Delta^2}\big(1+\ln(T\Delta^2)\big)=O\!\Big(\dfrac{d\ln T}{\Delta^2}\Big)$ — **logarithmic** | [L] |
| 32 | ″ **gap-independent** ($\Delta$ **unknown**; worst case over all gaps) | ETC | $T_0^*=e^{-1/3}\,d\,T^{2/3}$ ($e^{-1/3}T^{2/3}$ pulls per arm) | $R_T\le3\,e^{-1/3}\,d\,T^{2/3}=O(d\,T^{2/3})$ — **sublinear, worse than $\sqrt T$** | [L] |
| 33 | ″ adversary's best reply to a budget $T_0$ | — | — | $\Delta_i=\sqrt{d/T_0}$ for **every** suboptimal arm (maximises $xe^{-T_0x^2/(2d)}$); worst-case regret $T_0+\frac{2Td^{3/2}}{\sqrt e}T_0^{-1/2}$; at $T_0^*$ the gap is $\Delta^*=e^{1/6}T^{-1/3}$ | [L] |
| 34 | **Known-gap worst case** ($d=2$): adversary picks $\Delta$ first, player tunes $T_0$ | ETC tuned to $\Delta$ | $T_0^*(\Delta)$ | $R_T\le\min\!\big\{\frac{2(1+\ln T\Delta^2)}{\Delta},\,T\Delta\big\}\le\sqrt{x^*}\sqrt T\approx2.3\sqrt T$, where $x^*=2(1+\ln x^*)\approx5.36$ ($\Delta^*\approx2.3/\sqrt T$) | [L] ($d=2$) |
| 35 | **Comparison** (max–min vs min–max) | ETC | — | known gap: $O(\sqrt T)$ worst case; unknown gap: $O(T^{2/3})$ $\Rightarrow$ **price of not knowing the gap**; ETC is **not optimal** | [L] |
| 36 | $\varepsilon$-greedy, **gap-dependent** (schedule tuned to the gap) | $\varepsilon$-greedy: w.p. $1-\varepsilon_t$ play $\arg\min_j\hat\mu_j(t-1)$, w.p. $\varepsilon_t$ a uniform arm | $\varepsilon_t$ schedule | logarithmic-in-$T$ type, like ETC (stated, **not proved**) | stated |
| 37 | $\varepsilon$-greedy, **gap-independent** | same | $\varepsilon_t\propto t^{-1/3}$ ($\sum_t\varepsilon_t\approx\frac32T^{2/3}$) | $\sim T^{2/3}$ type, same as ETC (stated, **not proved**) | stated |
| 38 | ETC gap-independent, sharper analysis | ETC with cutoff $\varepsilon$ on gaps | $T_0\approx\frac{2d\ln T}{\varepsilon^2}$, $\varepsilon\sim(\frac{d\ln T}{T})^{1/3}$ | $O\big(T^{2/3}(d\ln T)^{1/3}\big)$ (Week 9 preview; lecture states $O(dT^{2/3})$) | [D] |
| 39 | **Successive Elimination** (SE; losses; phases; eliminate $j$ iff $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$) | SE | none (parameter-free) | on $G$ ($\Pr[G^c]\le\frac1T$, $b(t)=\sqrt{\frac{\ln(2dT^2)}{2t}}$): best arm never eliminated; suboptimal $k$ eliminated once $\Delta_k>4b(t)$; $N_k\lesssim\frac{8\ln(2dT^2)}{\Delta_k^2}$ | [L] |
| 40 | ″ gap-dependent regret | SE | — | $R_T\le8\ln(2dT^2)\sum_{k\ne i^*}\frac1{\Delta_k}+1=O\big(\sum_k\frac{\ln T}{\Delta_k}\big)$ — **logarithmic, gaps not needed** | [L] |
| 41 | ″ gap-independent regret | SE | threshold $\varepsilon^*=\sqrt{\frac{8d\ln(2dT^2)}{T}}$ (analysis device) | $R_T\le2\sqrt{8dT\ln(2dT^2)}+1=O\big(\sqrt{dT\ln(dT)}\big)$ — **optimal order** | [L] |
| 42 | **UCB** (rewards): $I_t=\arg\max_i\hat\mu_i+b_i(t)$, $b_i(t)=\sqrt{\frac{\ln(2dT^2)}{2n_i(t-1)}}$ | UCB | none | on $G$: $\Delta_i\le2b_i(t)$ $\Rightarrow$ $N_i\le1+\frac{2\ln(2dT^2)}{\Delta_i^2}$ | [L] |
| 43 | ″ gap-dependent regret | UCB | — | $R_T\le2\ln(2dT^2)\sum_{i\ne i^*}\frac1{\Delta_i}+\sum_{i\ne i^*}\Delta_i+1=O\big(\sum_i\frac{\ln T}{\Delta_i}\big)$ | [L] order, [D] constants |
| 44 | ″ gap-independent regret | UCB | $\varepsilon^*=\sqrt{\frac{2d\ln(2dT^2)}{T}}$ | $R_T\le2\sqrt{2dT\ln(2dT^2)}+d+1=O\big(\sqrt{dT\ln(dT)}\big)$ | [L] order, [D] constants |
| 45 | **Thompson sampling** (Bernoulli rewards): $\theta_i\sim\mathrm{Beta}(1+S_i,1+F_i)$, play $\arg\max_i\theta_i$ | TS | none (uniform prior) | optimal order: $O(\sqrt{dT\ln d})$ gap-independent, $O(\sum_i\frac{\ln T}{\Delta_i})$ gap-dependent (**stated, not proved**) | stated |
| 46 | **Linear bandits**: $r_t=x_t^\top\theta^*+\text{noise}$, arbitrary (even infinite) arm sets $\mathcal X_t\subset\mathbb R^d$ | **LinUCB** with ridge $V_t=\lambda I+\sum xx^\top$ | $\lambda>0$, $\beta_t$ | $R_T=O(d\sqrt T\log T)$ — depends on the **feature dimension**, not on the number of arms | stated |
| 47 | Optimality of the stochastic-bandit family | — | — | $\sum_i\frac{\ln T}{\Delta_i}$ (gap-dep.) and $\sqrt{dT}$ (gap-indep.) cannot be beaten up to log factors; SE, UCB, TS **match** | stated / [D] lower bounds |

### 1b. Quick finder: which bound applies to my problem?

| If the problem says... | Use | Regret |
|---|---|---|
| a perfect expert exists, count mistakes | Majority | $\lceil\log_2d\rceil$ mistakes |
| binary experts, adversarial, $T$ known | RWM, $\epsilon^*=\sqrt{\ln d/T}$ | $2\sqrt{T\ln d}$ |
| same, $T$ unknown | RWM + doubling | $\approx6.83\sqrt{T\ln d}$ |
| losses in $[0,B]^d$, full information | Hedge, $\eta^*=\frac1B\sqrt{2\ln d/T}$ | $B\sqrt{2T\ln d}$ |
| convex losses, bounded gradients $\le L$, comparator $\le B$ | online (sub)gradient descent | $\sqrt2BL\sqrt T$ |
| quadratic losses (strong curvature) | FTL | $4L^2(1+\ln T)$ |
| optimise convex $f$ with noisy gradients | SGD, average iterate | $\sqrt2BL/\sqrt T$ (suboptimality) |
| only the played arm's loss is seen, adversarial | EXP3 | $\sqrt{2Td\ln d}$ (expectation) |
| same, **high probability** needed | EXP3-IX | $\approx4\sqrt{Td\ln d}+\dots\ln(2/\delta)$ |
| contexts from a finite set, compete with best policy | CMAB-EXP3 | $\sqrt{2TKd\ln d}$ |
| expert advice are distributions over arms, bandit feedback | mixing algorithm (EXP4-type) | $\sqrt{2Td\ln L}$ [D] |
| arms i.i.d. (stochastic), **gap $\Delta$ known** | ETC, $T_0^*=\frac{2d}{\Delta^2}\ln T\Delta^2$ | $\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$ |
| arms i.i.d., **gap unknown** | ETC, $T_0^*=e^{-1/3}dT^{2/3}$ | $3e^{-1/3}dT^{2/3}$ |
| arms i.i.d., exploration interleaved | $\varepsilon$-greedy | log-type (gap known) / $T^{2/3}$ (unknown), not proved |
| arms i.i.d., gap **unknown**, want $\log T$ **and** $\sqrt T$ | **SE**, **UCB** or **Thompson sampling** | $\sum\frac{\ln T}{\Delta_i}$ / $\sqrt{dT\ln dT}$ |
| Bernoulli rewards, Bayesian / posterior-sampling flavour | Thompson sampling | optimal order (stated) |
| reward is **linear in features**, many or infinitely many arms | LinUCB (ridge + $\sqrt{x^\top V^{-1}x}$ bonus) | $O(d\sqrt T\log T)$ |


---

## 2. Rates ladder (what to remember at a glance)

| Regret order | Where it arises |
|---|---|
| $\lceil\log_2 d\rceil$ (**constant** in $T$) | realizable case (guru), Majority |
| $O(\log T)$ | **curvature** helps: FTL on quadratic losses; strongly convex losses |
| $O(\sqrt{T\ln d})$ | full-information, linear losses on simplex: RWM, Hedge, FTRL-entropy |
| $O(\sqrt T)$ (dimension-free in $d$) | FTRL-$L_2$ / OGD / OCO with bounded $\lVert z\rVert\le L$, $\lVert u\rVert\le B$: $\sqrt2BL\sqrt T$ |
| $O(\sqrt{Td\ln d})$ | **bandit** feedback (EXP3): extra $\sqrt d$ for partial information |
| $O(\sqrt{TKd\ln d})$ | contextual bandits, $K$ independent contexts |
| $O\!\big(\sum_i\frac{\ln T}{\Delta_i}\big)$ | **SE, UCB, TS**: logarithmic **without knowing the gaps** |
| $O\big(\sqrt{dT\ln(dT)}\big)$ | SE / UCB / TS gap-independent: **optimal order** for stochastic bandits |
| $O(d\sqrt T\log T)$ | **LinUCB**: depends on the feature dimension, not on the number of arms |
| $O\!\big(\frac{d\ln T}{\Delta^2}\big)$ | **stochastic** bandits, ETC with the gap known (gap-dependent): logarithmic in $T$, but blows up as $\Delta\to0$ |
| $O(\sqrt T)$ | stochastic bandits, **known-gap worst case** over $\Delta$ ($d=2$): $\approx2.3\sqrt T$ |
| $O(d\,T^{2/3})$ | stochastic bandits, ETC (and $\varepsilon$-greedy) with the gap **unknown**: sublinear but **suboptimal rate** |
| $\Theta(T)$ | deterministic algorithm vs adversary (Cover); FTL on linear losses; pure exploration; pure greedy |
| $\Omega(\sqrt T)$ | **lower bound** for any algorithm with linear/expert losses (no better than $\sqrt T$) |

**One-line intuition for each jump:** curvature $\Rightarrow\log T$; linear/bounded $\Rightarrow\sqrt T$; fewer observations $\Rightarrow$ extra $\sqrt d$; independent contexts $\Rightarrow$ extra $\sqrt K$; i.i.d. arms with a known gap $\Rightarrow\log T$; **not knowing the gap with blind (non-adaptive) exploration $\Rightarrow T^{2/3}$ instead of $\sqrt T$; adaptive exploration (confidence intervals: SE/UCB; posterior sampling: TS) removes the need for the gap and restores $\log T$ / $\sqrt T$; linear structure replaces $d$ arms by $d$ dimensions.**

---

## 3. Tuned learning rates (all in one place)

All come from minimising $\ \dfrac{A}{\eta}+\eta\,C\ $ which gives $\ \eta^*=\sqrt{A/C}\ $ and value $\ 2\sqrt{AC}$ (the two terms are equal at the optimum).

| Algorithm | Bound to minimise | $A$ | $C$ | $\eta^*$ | Value $2\sqrt{AC}$ |
|---|---|---|---|---|---|
| RWM | $\frac{\ln d}{\epsilon}+\epsilon T$ | $\ln d$ | $T$ | $\sqrt{\ln d/T}$ | $2\sqrt{T\ln d}$ |
| Hedge | $\frac{\ln d}{\eta}+\frac{\eta TB^2}{2}$ | $\ln d$ | $TB^2/2$ | $\frac1B\sqrt{\frac{2\ln d}{T}}$ | $B\sqrt{2T\ln d}$ |
| FTRL-$L_2$ / OGD / SGD | $\frac{B^2}{2\eta}+\eta L^2T$ | $B^2/2$ | $L^2T$ | $\frac{B}{L\sqrt{2T}}$ | $\sqrt2BL\sqrt T$ |
| EXP3 | $\frac{\ln d}{\eta}+\frac{\eta Td}{2}$ | $\ln d$ | $Td/2$ | $\sqrt{\frac{2\ln d}{Td}}$ | $\sqrt{2Td\ln d}$ |
| BEA mixing [D] | $\frac{\ln L}{\eta}+\frac{\eta Td}{2}$ | $\ln L$ | $Td/2$ | $\sqrt{\frac{2\ln L}{Td}}$ | $\sqrt{2Td\ln L}$ |
| BEA naive [D] | $\frac{\ln L}{\eta}+\frac{\eta TL}{2}$ | $\ln L$ | $TL/2$ | $\sqrt{\frac{2\ln L}{TL}}$ | $\sqrt{2TL\ln L}$ |

**Memory aid.** $\ \eta_{\text{EXP3}}=\eta_{\text{Hedge}}/\sqrt d$ (for $B=1$): the bandit learner is $\sqrt d$ times more cautious. RWM's $\epsilon^*$ has **no 2** inside the root; Hedge's $\eta^*$ **has** a 2 (and $1/B$).

### 3b. Tuned exploration budgets (stochastic bandits, Weeks 9–10)

Here the tuned quantity is an **exploration budget** $T_0$ (not a learning rate).

| Setting | Quantity to minimise | Stationarity | $T_0^*$ | Value |
|---|---|---|---|---|
| ETC, gap **known** | $\ \frac{T_0}{d}+2T\,e^{-T_0\Delta^2/(2d)}\ $ (then $\times d$) | $1-T\Delta^2e^{-T_0\Delta^2/(2d)}=0$, i.e. $e^{-T_0\Delta^2/(2d)}=\frac1{T\Delta^2}$ | $\dfrac{2d}{\Delta^2}\ln(T\Delta^2)$ | $\dfrac{2d}{\Delta^2}\big(1+\ln T\Delta^2\big)$ |
| ETC, gap **unknown** (after the adversary's best reply) | $\ g(T_0)=T_0+C\,T_0^{-1/2}$, $\ C=\frac{2Td^{3/2}}{\sqrt e}$ | $T_0^{3/2}=C/2=\frac{Td^{3/2}}{\sqrt e}$ | $e^{-1/3}\,d\,T^{2/3}$ | $3\,T_0^*=3e^{-1/3}dT^{2/3}$ |

**Memory aids.**
* For $x+Cx^{-1/2}$: $x^*=(C/2)^{2/3}$ and the minimum is **$3x^*$** (the second term is $2x^*$).
* Nested optimisation order: **gap known** $=$ adversary first, then player ($\max_\Delta\min_{T_0}$); **gap unknown** $=$ player first, then adversary ($\min_{T_0}\max_\Delta$): inner optimisation is the second mover's.
* Adversary's inner step: maximise $h(x)=xe^{-T_0x^2/(2d)}$ $\Rightarrow$ $x^*=\sqrt{d/T_0}$, $h(x^*)=\sqrt{d/(eT_0)}$.
* The gap-dependent tuned bound is only meaningful if $T_0^*\le T$ (otherwise just explore all the time; regret $\approx\frac Td\sum\Delta_i$).

### 3c. Tuned thresholds for SE and UCB (Week 11)

For the gap-independent bound the analysis splits arms at a gap threshold $\varepsilon$ (**an analysis device, not an algorithm parameter**): $R_T\le T\varepsilon+\frac{C\,d\ln(2dT^2)}{\varepsilon}+\dots$, minimised at $\varepsilon^*=\sqrt{\frac{Cd\ln(2dT^2)}{T}}$ with value $2\sqrt{C\,dT\ln(2dT^2)}$.

| Algorithm | $C$ | Pull bound for arm with gap $\Delta_i$ | $\varepsilon^*$ | Gap-independent regret |
|---|---|---|---|---|
| SE | $8$ | $\frac{8\ln(2dT^2)}{\Delta_i^2}$ (+1), from $\Delta_i>4b(t)$ | $\sqrt{8d\ln(2dT^2)/T}$ | $2\sqrt{8dT\ln(2dT^2)}+1$ |
| UCB | $2$ | $1+\frac{2\ln(2dT^2)}{\Delta_i^2}$, from $\Delta_i\le2b_i(t)$ | $\sqrt{2d\ln(2dT^2)/T}$ | $2\sqrt{2dT\ln(2dT^2)}+d+1$ |

**Memory aid.** SE: factor $4b$ $\Rightarrow$ $8\ln$; UCB: factor $2b$ $\Rightarrow$ $2\ln$ (four times smaller bound). Both use the same $b$ and the same good event (probability $\ge1-\frac1T$; bad event costs $\le1$).

---

## 4. COMPLETE FORMULA TABLE, WEEK BY WEEK (all 12 weeks)

Every formula from the weekly notes, renumbered (`W<week>.<n>`). Tags *(beyond lecture)* / [D] mark items that are my derivations or known results, as in the weekly notes.

### Weeks 1–4 — Experts, regret, (Randomized) Weighted Majority, Hedge, combinatorial Hedge

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W1-4.1 | Mistake indicator | $\mathbf 1[\hat y_t\ne y_t]$ | $\hat y_t$ prediction, $y_t$ truth |
| W1-4.2 | Majority mistake bound (guru exists) | $\le\lceil\log_2 d\rceil$ | Optimal; adversary forces $\log_2d$ |
| W1-4.3 | Regret (experts) | $R_T=\sum_t\mathbf 1[\hat y_t\ne y_t]-\min_k\sum_t\mathbf 1[x_{t,k}\ne y_t]$ | vs best expert in hindsight |
| W1-4.4 | No-regret condition | $R_T/T\to0$ (sublinear, $R_T=o(T)$) | Goal |
| W1-4.5 | WM update | $w_{t+1,k}=(1-\epsilon)w_{t,k}$ for wrong experts | $\epsilon=1$: Majority |
| W1-4.6 | WM potential step | $\Phi_{t+1}\le\Phi_t(1-\epsilon/2)$ on a mistake | weighted majority was wrong |
| W1-4.7 | WM bound | $M\le2(1+\epsilon)m^*+\frac{2\ln d}{\epsilon}$ | Not sublinear |
| W1-4.8 | Cover's lower bound (deterministic) | $R_T\ge T/2$ | 2 constant experts, reactive adversary |
| W1-4.9 | Expected mistakes | $\mathbb E[\text{mistakes}]=\sum_t\Pr(\hat y_t\neq y_t)=\sum_t\lvert p_t-y_t\rvert$ | $p_t=\Pr(\hat y_t=1)$ |
| W1-4.10 | RWM prediction | $p_t=\dfrac{\sum_{k:x_{t,k}=1}w_{t,k}}{\sum_kw_{t,k}}$ |  |
| W1-4.11 | RWM potential | $\Phi_{t+1}=\Phi_t\,(1-\epsilon\lvert p_t-y_t\rvert)$ |  |
| W1-4.12 | RWM bound | $\mathbb E[R_T]\le\dfrac{\ln d}{\epsilon}+\epsilon m^*$ |  |
| W1-4.13 | Optimal $\epsilon$ (RWM) | $\epsilon^*=\sqrt{\ln d/T}$ | needs $T$ |
| W1-4.14 | RWM tuned regret | $\mathbb E[R_T]\le2\sqrt{T\ln d}$ |  |
| W1-4.15 | Doubling trick | blocks $2^0,2^1,\dots$; $R_T\le\frac{2\sqrt2}{\sqrt2-1}\sqrt{T\ln d}$ | anytime bound |
| W1-4.16 | Lower bound (any alg.) | $\mathbb E[R_T]=\Omega(\sqrt T)$ | $\mathbb E[\min(N_0,N_1)]=\frac T2-\Theta(\sqrt T)$ |
| W1-4.17 | Simplex | $\Delta_d=\{p\ge0,\ \sum_ip_i=1\}$ |  |
| W1-4.18 | Linear game regret | $R_T=\sum_t\langle p_t,\ell_t\rangle-\min_i\sum_t\ell_{t,i}$ | min over simplex = min over corners |
| W1-4.19 | Hedge update | $w_{t+1,i}=w_{t,i}e^{-\eta\ell_{t,i}}$, $p_t=w_t/\Phi_t$ |  |
| W1-4.20 | Key inequalities | $1+x\le e^x$; $e^x\le1+x+\tfrac{x^2}2$ ($x\le0$); $\ln(1-x)\le-x$; $\ln(1-x)\ge-x-x^2$ ($0\le x\le\tfrac12$) | used in all proofs |
| W1-4.21 | Hedge one-step | $\ln\frac{\Phi_{t+1}}{\Phi_t}\le-\eta\langle p_t,\ell_t\rangle+\frac{\eta^2}2\langle p_t,\ell_t^2\rangle$ |  |
| W1-4.22 | Hedge bound | $R_T\le\dfrac{\ln d}{\eta}+\dfrac{\eta TB^2}{2}$ | $\ell_{t,i}\in[0,B]$ |
| W1-4.23 | Optimal $\eta$ (slide) | $\eta^*=\sqrt{\dfrac{2\ln d}{TB^2}}=\dfrac1B\sqrt{\dfrac{2\ln d}{T}}$ | from $C'(\eta)=0$ |
| W1-4.24 | Hedge tuned regret | $R_T\le\sqrt{2\ln(d)\,TB^2}=O(\sqrt{T\ln d})$ | both terms equal at optimum |
| W1-4.25 | Doubly stochastic | $M_{ij}\in[0,1]$, $\sum_jM_{ij}=1\ \forall i$, $\sum_iM_{ij}=1\ \forall j$ |  |
| W1-4.26 | Birkhoff | $\text{conv}(\text{perm. matrices})=\text{DSP}$ |  |
| W1-4.27 | Carathéodory | point in conv of points in $\mathbb R^D$ $\Rightarrow$ $\le D+1$ points | $D=n^2$: $\le n^2+1$ permutations |
| W1-4.28 | Decomposition cost | $\le n^2$ matching rounds, each poly-time | $\ge1$ entry zeroed per round |
| W1-4.29 | Combinatorial Hedge update | $W_{t+1}[i,j]=W_t[i,j]e^{-\eta L_t[i,j]}$, then Sinkhorn |  |
| W1-4.30 | Combinatorial regret | $O(\sqrt{T\ln(n!)})=O(\sqrt{T\,n\ln n})$ | $\ln n!\le n\ln n$ |

### Week 5 — General online learning: FTL, BTL, quadratic vs linear adversary

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W5.1 | General protocol | play $w_t\in S$; see $f_t:S\to\mathbb R$; suffer $f_t(w_t)$ | full information |
| W5.2 | Hedge as special case | $S=\Delta_d$, $f_t(p)=\langle p,\ell_t\rangle$ | linear |
| W5.3 | Online regression loss | $f_t(w)=(w^\top x_t-y_t)^2$ | quadratic in $w$; params $(x_t,y_t)$ |
| W5.4 | Regret | $R_T=\sum_tf_t(w_t)-\min_{u\in S}\sum_tf_t(u)$ | vs best fixed point |
| W5.5 | FTL | $w_t=\arg\min_{w\in S}\sum_{i<t}f_i(w)$ | $w_1$ arbitrary |
| W5.6 | BTL | $w_t^{\text{BTL}}=\arg\min_{w\in S}\sum_{i\le t}f_i(w)=w_{t+1}^{\text{FTL}}$ | not runnable |
| W5.7 | BTL lemma | $\sum_tf_t(w_{t+1})\le\sum_tf_t(u)\ \forall u$ | induction |
| W5.8 | Reduction | $R_T(\text{FTL})\le\sum_t[f_t(w_t)-f_t(w_{t+1})]$ | sensitivity to one extra function |
| W5.9 | Quadratic adversary | $f_t(w)=\tfrac12\lVert w-z_t\rVert^2$, $\lVert z_t\rVert\le L$ |  |
| W5.10 | FTL (quadratic) | $w_t=\frac1{t-1}\sum_{i<t}z_i$ | running mean |
| W5.11 | BTL via FTL | $w_{t+1}=\frac{t-1}{t}w_t+\frac1tz_t$ | moving average |
| W5.12 | Exact gap | $f_t(w_t)-f_t(w_{t+1})=\tfrac12\lVert w_t-z_t\rVert^2\,\frac{2t-1}{t^2}$ | uses $w_{t+1}-z_t=\frac{t-1}t(w_t-z_t)$ |
| W5.13 | Gap bound | $\le\frac1t\lVert w_t-z_t\rVert^2\le\frac{4L^2}t$ | $\lVert w_t-z_t\rVert\le2L$ |
| W5.14 | Regret (quadratic) | $R_T\le4L^2H_T\le4L^2(1+\ln T)=O(\log T)$ | $H_T=\sum_{t\le T}1/t$ |
| W5.15 | Linear 1-D game | $S=[-1,1]$, $f_t(w)=z_tw$ | FTL plays endpoints |
| W5.16 | FTL–BTL gap (linear) | $=2T-1.5=\Theta(T)$ | per-round gap 2 |
| W5.17 | Regret (linear, FTL) | $\Theta(T)$ | no-regret fails |
| W5.18 | Harmonic bounds | $\ln(T+1)\le H_T\le1+\ln T$ |  |
| W5.19 | Regret rates seen so far | experts/Hedge (linear): $\Theta(\sqrt{T\ln d})$; FTL + quadratic: $O(\log T)$; FTL + linear: $\Theta(T)$ |  |

### Week 6 — FTRL, online gradient descent, entropic regulariser = Hedge, online convex optimisation, SGD

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W6.1 | FTRL | $w_t=\arg\min_{w\in S}\big[\sum_{i<t}f_i(w)+R(w)\big]$ | $=$ FTL with $f_0=R$ |
| W6.2 | Generic bound | $R_T(u)\le R(u)-R(w_1)+\sum_t[f_t(w_t)-f_t(w_{t+1})]$ | $w_1=\arg\min R$, often $R(w_1)=0$ |
| W6.3 | $L_2$ regulariser | $R(w)=\frac1{2\eta}\lVert w\rVert^2$ |  |
| W6.4 | FTRL-$L_2$, linear loss | $w_t=-\eta\sum_{i<t}z_i$, $\ w_{t+1}=w_t-\eta z_t$ | OGD |
| W6.5 | Sensitivity term | $f_t(w_t)-f_t(w_{t+1})=\eta\lVert z_t\rVert^2$ |  |
| W6.6 | Regret ($L_2$) | $R_T\le\frac{\lVert u\rVert^2}{2\eta}+\eta\sum\lVert z_t\rVert^2\le\frac{B^2}{2\eta}+\eta L^2T$ | $\lVert z_t\rVert\le L$, $\lVert u\rVert\le B$ |
| W6.7 | Optimal $\eta$ | $\eta^*=\frac{B}{L\sqrt{2T}}$ | from $-\frac{B^2}{2\eta^2}+L^2T=0$ |
| W6.8 | Tuned regret | $R_T\le\sqrt2\,BL\sqrt T$ | both terms equal $\frac{BL\sqrt T}{\sqrt2}$ |
| W6.9 | Hedge via $L_2$-FTRL | $B=1$, $L=\sqrt d$ $\Rightarrow$ $O(\sqrt{Td})$ | vs Hedge $O(\sqrt{T\ln d})$ |
| W6.10 | Norms on simplex | corners $\lVert e_i\rVert=1$; centre $\lVert\cdot\rVert=1/\sqrt d$ | simplex $\subset$ unit ball |
| W6.11 | Projected OGD | step, then $w\leftarrow B\,w/\lVert w\rVert$ if $\lVert w\rVert>B$ | regret $O(BL\sqrt T)$ |
| W6.12 | Entropic regulariser | $R(w)=\frac1\eta\sum_jw_j\ln w_j$ | on $\Delta_d$ |
| W6.13 | Entropic FTRL solution | $w_{t+1,j}=\frac{e^{-\eta L_{t,j}}}{\sum_ie^{-\eta L_{t,i}}}$ | $L_t=\sum_{i\le t}z_i$ |
| W6.14 | Hedge recursion | $w_{t+1,j}\propto w_{t,j}e^{-\eta z_{t,j}}$ | FTRL(entropy) $=$ Hedge |
| W6.15 | Stationarity (KKT) | $L_{t,j}+\frac1\eta(1+\ln w_j)+\lambda-\beta_j=0$ | $\frac{d}{dw}w\ln w=1+\ln w$ |
| W6.16 | Complementary slackness | $\beta_jw_j=0$ | $w_j>0\Rightarrow\beta_j=0$ |
| W6.17 | Convexity (subgradient form) | $\forall w\,\exists z\,\forall u:\ f(u)\ge f(w)+\langle u-w,z\rangle$ | $z\in\partial f(w)$; $=\nabla f(w)$ if differentiable |
| W6.18 | OCO linearisation | $R_T(u)\le\sum_t\langle w_t-u,z_t\rangle$, $z_t\in\partial f_t(w_t)$ |  |
| W6.19 | Online (sub)gradient descent | $w_{t+1}=w_t-\eta z_t$ | regret $\sqrt2BL\sqrt T$ |
| W6.20 | Jensen | $f\big(\sum\lambda_ix_i\big)\le\sum\lambda_if(x_i)$ | convex $f$, $\lambda\in\Delta$ |
| W6.21 | SGD step | $x_{t+1}=x_t-\eta\tilde z_t$, $\mathbb E[\tilde z_t\mid x_t]=\nabla f(x_t)$ | output $\bar x_T=\frac1T\sum x_t$ |
| W6.22 | SGD guarantee | $\mathbb E f(\bar x_T)-f(x^*)\le\frac{\sqrt2BL}{\sqrt T}$ | $O(1/\sqrt T)$ |
| W6.23 | Rates summary | quadratic/strongly convex $O(\log T)$; linear/convex $O(\sqrt T)$; simplex+entropy $O(\sqrt{T\ln d})$ |  |

### Week 7 — Adversarial bandits: importance weighting, EXP3, EXP3-IX

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W7.1 | Bandit feedback | observe only $\ell_{t,I_t}\in[0,1]$ | vs full vector in Hedge |
| W7.2 | Sampling | $I_t\sim p_t$, $p_t=w_t/\lVert w_t\rVert_1$ | $p_t$ is itself random |
| W7.3 | Bandit regret | $R_T=\mathbb E\sum_t\ell_{t,I_t}-\min_i\sum_t\ell_{t,i}$ | oblivious adversary |
| W7.4 | Expected loss | $\mathbb E[\ell_{t,I_t}\mid p_t]=\langle p_t,\ell_t\rangle$ |  |
| W7.5 | IW estimate | $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}}\mathbf 1[I_t=i]$ | zeros except played arm |
| W7.6 | Unbiasedness | $\mathbb E[\hat\ell_t\mid p_t]=\ell_t$ | $p\cdot\frac\ell p+(1-p)\cdot0$ |
| W7.7 | EXP3 update | $w_{t+1,i}=w_{t,i}e^{-\eta\hat\ell_{t,i}}$ | only played arm changes |
| W7.8 | Hedge inequality | $\sum\langle p_t,\hat\ell_t\rangle-\sum\langle q,\hat\ell_t\rangle\le\frac{\ln d}\eta+\frac\eta2\sum\langle p_t,\hat\ell_t^2\rangle$ | any non-negative $\hat\ell$ |
| W7.9 | Key cancellation | $\mathbb E[\sum_ip_{t,i}\hat\ell_{t,i}^2\mid p_t]=\sum_i\ell_{t,i}^2\le d$ | $p\cdot p\cdot\frac{\ell^2}{p^2}$ |
| W7.10 | EXP3 regret | $R_T\le\frac{\ln d}\eta+\frac{\eta Td}{2}$ |  |
| W7.11 | Optimal $\eta$ | $\eta^*=\sqrt{\frac{2\ln d}{Td}}$ | $=\eta^*_{\text{Hedge}}/\sqrt d$ |
| W7.12 | Tuned regret | $R_T\le\sqrt{2Td\ln d}$ | vs Hedge $\sqrt{2T\ln d}$ |
| W7.13 | Played-arm update | $w_{t+1,I_t}=w_{t,I_t}\exp(-\eta\ell_{t,I_t}/p_{t,I_t})$ | shrinks unless loss $=0$ |
| W7.14 | High-prob. regret | $\Pr[R_T\le\epsilon]\ge1-\delta$ | EXP3 doesn't have it |
| W7.15 | EXP3-IX estimate | $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}+\gamma}\mathbf 1[I_t=i]\le\frac1\gamma$ | implicit exploration |
| W7.16 | EXP3-IX bound (recalled) | $R_T\le4\sqrt{Td\ln d}+(2\sqrt{Td/\ln d}+1)\ln\frac2\delta$ w.p. $\ge1-\delta$ | check Neu (2015) |
| W7.17 | EXP3.P distribution | $p_{t,i}=(1-\gamma)\frac{w_{t,i}}{\sum_jw_{t,j}}+\frac\gamma d\ \ge\frac\gamma d$ | explicit exploration |

### Week 8 — Contextual bandits, bandits with expert advice, why pure exploration / greedy fail

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W8.1 | CMAB protocol | receive $f_t\in\mathcal F$; play $I_t$; see $\ell_{t,I_t}$ | $K=\lvert\mathcal F\rvert<\infty$ |
| W8.2 | Policy | $\pi:\mathcal F\to[d]$; $\lvert\Pi\rvert=d^K$ | constants $\subset\Pi$ |
| W8.3 | CMAB regret | $R_T=\mathbb E\sum_t\ell_{t,I_t}-\min_{\pi\in\Pi}\sum_t\ell_{t,\pi(f_t)}$ | best policy |
| W8.4 | Per-context split | $\min_\pi\sum_t\ell_{t,\pi(f_t)}=\sum_f\min_j\sum_{t:f_t=f}\ell_{t,j}$ | policy picks arms independently |
| W8.5 | Context counts | $T_f=\#\{t:f_t=f\}$, $\sum_fT_f=T$ |  |
| W8.6 | CMAB-EXP3 bound | $R_T\le\sum_f\sqrt{2T_fd\ln d}$ | one EXP3 per context |
| W8.7 | Cauchy–Schwarz step | $\sum_f\sqrt{T_f}=\langle\mathbf 1,v\rangle\le\sqrt K\sqrt T$ | $v_f=\sqrt{T_f}$ |
| W8.8 | CMAB final | $R_T\le\sqrt{2TKd\ln d}=O(\sqrt{T\lvert\mathcal F\rvert d\ln d})$ |  |
| W8.9 | Expert advice | $a_{t,l}\in\Delta_d$, $l\in[L]$ | distributions over arms |
| W8.10 | Expert's expected loss | $\langle a_{t,l},\ell_t\rangle=\sum_ia_{t,l}(i)\ell_{t,i}$ |  |
| W8.11 | BEA regret | $R_T=\mathbb E\sum_t\ell_{t,I_t}-\min_l\sum_t\langle a_{t,l},\ell_t\rangle$ |  |
| W8.12 | Naive: draws | $e_t\sim q_t$, $I_t\sim a_{t,e_t}$ | meta-EXP3 over experts |
| W8.13 | Naive: fake loss | $\hat y_{t,j}=\frac{\ell_{t,I_t}}{q_{t,j}}\mathbf 1[e_t=j]$ | only drawn expert updated |
| W8.14 | Mixing | $p_t=\sum_lq_{t,l}a_{t,l}$, i.e. $p_{t,i}=\sum_lq_{t,l}a_{t,l}(i)$ | belief over arms |
| W8.15 | Arm fake loss | $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}}\mathbf 1[I_t=i]$ | unbiased |
| W8.16 | Expert fake loss | $\hat y_{t,l}=\langle a_{t,l},\hat\ell_t\rangle=a_{t,l}(I_t)\frac{\ell_{t,I_t}}{p_{t,I_t}}$ | all experts updated; $\mathbb E\hat y_{t,l}=\langle a_{t,l},\ell_t\rangle$ |
| W8.17 | Hedge on experts | $q_{t+1}\leftarrow\text{Hedge}(q_t,\hat y_t)$, i.e. $q_{t+1,l}\propto q_{t,l}e^{-\eta\hat y_{t,l}}$ |  |
| W8.18 | Mixing bound *(beyond lecture)* | $R_T\le\frac{\ln L}{\eta}+\frac{\eta Td}2$, $\eta^*=\sqrt{\frac{2\ln L}{Td}}$, $R_T\le\sqrt{2Td\ln L}$ | next lecture's analysis |
| W8.19 | Naive bound *(beyond lecture)* | $R_T\le\sqrt{2TL\ln L}$ | EXP3 over $L$ experts |
| W8.20 | Stochastic gap | $\Delta_i=\mu_i-\mu_{i^*}$ | losses: $\mu_{i^*}=\min_i\mu_i$ |
| W8.21 | Regret decomposition | $R_T=\sum_i\Delta_i\mathbb E[N_i(T)]$ | $N_i$ = # pulls of $i$ |
| W8.22 | Pure exploration | $\mathbb E[N_i]=T/d$; $R_T=\frac Td\sum_i\Delta_i$ | linear |
| W8.23 | Greedy bad event | $\Pr=0.4\cdot0.4=0.16$ | means $0.4$ vs $0.6$ |
| W8.24 | Greedy regret | $R_T\ge0.16\cdot0.2\cdot(T-2)=0.032(T-2)$ | linear |

### Week 9 — Stochastic bandits and Explore-Then-Commit (gap-dependent)

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W9.1 | Stochastic arm | $\mathbb E[\ell_{t,i}]=\mu_i$ for all $t$; i.i.d. in $t$ | losses in $[0,1]$ |
| W9.2 | Best arm, gap | $\mu_{i^*}=\min_i\mu_i$; $\Delta_i=\mu_i-\mu_{i^*}$ | $\Delta_{i^*}=0$ |
| W9.3 | Smallest gap | $\Delta=\min_{i\ne i^*}\Delta_i$ | second-best arm |
| W9.4 | Regret (rounds) | $R_T=\mathbb E\sum_t(\mu_{I_t}-\mu_{i^*})$ |  |
| W9.5 | **Regret decomposition** | $R_T=\sum_i\Delta_i\,\mathbb E[N_i(T)]$ | $N_i=\sum_t\mathbf 1[I_t=i]$ |
| W9.6 | Pure exploration | $\mathbb E[N_i]=T/d$; $R_T=\frac Td\sum_i\Delta_i$ | linear |
| W9.7 | Greedy counter-example | $\Pr[\text{bad}]=0.4\cdot0.4=0.16$; $R_T\ge0.032(T-2)$ | means $0.4$ vs $0.6$ |
| W9.8 | ETC exploration | each arm $m=T_0/d$ times | $T_0=d$: greedy |
| W9.9 | Empirical mean | $\hat\mu_i=\frac1m\sum_{s\le m}\ell_{s,i}$; $\ \mathbb E\hat\mu_i=\mu_i$ |  |
| W9.10 | Selected arm | $\hat\imath=\arg\min_i\hat\mu_i$ | commit for $T-T_0$ rounds |
| W9.11 | Expected pulls | $\mathbb E[N_i]=\frac{T_0}d+(T-T_0)\Pr[\hat\imath=i]$ |  |
| W9.12 | Inclusion | $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^*}\}$ | converse false |
| W9.13 | Midpoint events | $E_1:\hat\mu_i\le\mu_i-\frac{\Delta_i}2$; $E_2:\hat\mu_{i^*}\ge\mu_{i^*}+\frac{\Delta_i}2$ | $A\Rightarrow E_1\cup E_2$ |
| W9.14 | Union bound | $\Pr[E_1\cup E_2]\le\Pr[E_1]+\Pr[E_2]$ |  |
| W9.15 | Hoeffding (one-sided, $[0,1]$) | $\Pr[\bar X\le\mathbb E\bar X-\varepsilon]\le e^{-2m\varepsilon^2}$ | same for $\ge$ |
| W9.16 | **Key lemma** | $\Pr[\hat\imath=i]\le2\exp\!\big(-\frac{T_0\Delta_i^2}{2d}\big)$ | $\varepsilon=\Delta_i/2$, $m=T_0/d$ |
| W9.17 | Regret vs $T_0$ | $R_T\le T_0+2dT\,e^{-T_0\Delta^2/(2d)}$ | uses $\sum\Delta_i\le d$, $\Delta_i\ge\Delta$ |
| W9.18 | Optimal exploration | $T_0^*=\frac{2d}{\Delta^2}\ln(T\Delta^2)$ | needs $T\Delta^2>1$ |
| W9.19 | **ETC regret** | $R_T\le\frac{2d}{\Delta^2}\big(1+\ln(T\Delta^2)\big)=O\big(\frac{d\ln T}{\Delta^2}\big)$ | gap-dependent |
| W9.20 | Pulls per suboptimal arm | $\approx\frac{T_0^*}{d}=\frac2{\Delta^2}\ln(T\Delta^2)$ | $O(\ln T)$ |
| W9.21 | Gap-independent ETC *(beyond lecture)* | $R_T=O\big(T^{2/3}(d\ln T)^{1/3}\big)$ | $T_0\propto T^{2/3}$ |

### Week 10 — Gap-independent ETC, known vs unknown gap, $\varepsilon$-greedy

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W10.1 | ETC gap-dependent | $T_0^*=\frac{2d}{\Delta^2}\ln(T\Delta^2)$; $R_T\le\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$ | Week 9 |
| W10.2 | Pre-tuning regret | $R_T\le\sum_{i\ne i^*}\Delta_i\frac{T_0}d+2T\sum_{i\ne i^*}\Delta_ie^{-T_0\Delta_i^2/(2d)}$ | (1) |
| W10.3 | Simplified | $R_T\le T_0+2T\sum_{i\ne i^*}\Delta_ie^{-T_0\Delta_i^2/(2d)}$ | uses $\sum\Delta_i\le d$ |
| W10.4 | Game values | gap-dep.: $\max_\Delta\min_{T_0}R_T$; gap-indep.: $\min_{T_0}\max_\Delta R_T$ | order of moves |
| W10.5 | Adversary's term | $h(x)=xe^{-T_0x^2/(2d)}$; $h'(x)=e^{-T_0x^2/(2d)}(1-\frac{T_0}dx^2)$ |  |
| W10.6 | Worst gap | $x^*=\Delta^*=\sqrt{d/T_0}$ (all suboptimal arms) | needs $T_0\ge d$ |
| W10.7 | Max of term | $h(x^*)=\sqrt{d/(eT_0)}$ |  |
| W10.8 | Worst-case bound for $T_0$ | $g(T_0)=T_0+\frac{2Td^{3/2}}{\sqrt e}T_0^{-1/2}$ | $(d-1)\le d$ |
| W10.9 | Optimal budget | $T_0^*=e^{-1/3}\,d\,T^{2/3}$ | per arm $e^{-1/3}T^{2/3}$ |
| W10.10 | Two terms at optimum | $T_0^*=e^{-1/3}dT^{2/3}$ and $2e^{-1/3}dT^{2/3}$ | ratio $1:2$ |
| W10.11 | **Gap-independent ETC** | $R_T\le3e^{-1/3}dT^{2/3}=O(dT^{2/3})$ | sublinear; worse than $\sqrt T$ |
| W10.12 | Adversary's resulting gap | $\Delta^*=\sqrt{d/T_0^*}=e^{1/6}T^{-1/3}$ | $\Theta(T^{-1/3})$ |
| W10.13 | Known-gap worst case ($d=2$) | $R_T\le\min\{\frac{2(1+\ln T\Delta^2)}{\Delta},T\Delta\}$ | trivial cap $T\Delta$ |
| W10.14 | Substitution | $x=T\Delta^2$; $R_T\le\sqrt T\min\{\frac{2(1+\ln x)}{\sqrt x},\sqrt x\}$ |  |
| W10.15 | Crossing point | $x^*=2(1+\ln x^*)\approx5.36$ | $\Delta^*\approx\frac{2.3}{\sqrt T}$ |
| W10.16 | Known-gap worst case | $R_T\le\sqrt{x^*}\sqrt T\approx2.3\sqrt T=O(\sqrt T)$ | $d=2$ |
| W10.17 | $T_0$ at the worst gap | $T_0^*=\frac{4T}{x^*}\ln x^*\approx1.25T$ | $\ge T$: explores throughout |
| W10.18 | Rates compared | known gap $O(\sqrt T)$ vs unknown gap $O(T^{2/3})$ | min–max $\ne$ max–min |
| W10.19 | $\varepsilon$-greedy rule | w.p. $1-\varepsilon_t$ play $\arg\min_j\hat\mu_j(t-1)$; w.p. $\varepsilon_t$ play uniform arm |  |
| W10.20 | Exploration budget | $\sum_{t=1}^T\varepsilon_t$ (analogue of $T_0$) | $\varepsilon_t=t^{-1/3}\Rightarrow\approx\frac32T^{2/3}$ |
| W10.21 | $\varepsilon$-greedy, gap-indep. | $\varepsilon_t\propto t^{-1/3}$; regret $\sim T^{2/3}$ | stated only |

### Week 11 — Successive Elimination and UCB

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W11.1 | Hoeffding (two-sided, $[0,1]$) | $\Pr[\lvert\hat\mu-\mu\rvert\ge\varepsilon]\le2e^{-2m\varepsilon^2}$ | $m$ i.i.d. samples |
| W11.2 | SE confidence radius | $b(t)=\sqrt{\frac{\ln(2dT^2)}{2t}}$ | $t$ = pulls per surviving arm |
| W11.3 | UCB bonus | $b_i(t)=\sqrt{\frac{\ln(2dT^2)}{2n_i(t-1)}}$ | $n_i(t-1)$ = own pulls |
| W11.4 | Per-event failure probability | $2e^{-2tb(t)^2}=\frac1{dT^2}$ |  |
| W11.5 | Good event | $G=\bigcap_{i\le d}\bigcap_{t\le T}\{\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)\}$ | $dT$ events |
| W11.6 | Bad event | $\Pr[G^c]\le\sum_i\sum_t2e^{-2tb^2}=\frac1T$ | union bound |
| W11.7 | Bad-event cost | $R_T\le R_T\mid G+T\Pr[G^c]\le R_T\mid G+1$ | per-round regret $\le1$ |
| W11.8 | SE elimination rule | eliminate $j$ iff $\hat\mu_{\hat\imath}+b<\hat\mu_j-b\iff\hat\mu_j-\hat\mu_{\hat\imath}>2b$ | losses; $\hat\imath=\arg\min\hat\mu$ |
| W11.9 | Best arm is safe | $\hat\mu_{i^*}-\hat\mu_{\hat\imath}\le2b(t)$ on $G$ | $\Rightarrow$ never eliminated |
| W11.10 | Elimination of a suboptimal arm | $\hat\mu_k-\hat\mu_{\hat\imath}\ge\Delta_k-2b$; eliminated once $\Delta_k>4b(t)$ |  |
| W11.11 | SE pull bound | $\Delta_k>4b(t)\iff t>\frac{8\ln(2dT^2)}{\Delta_k^2}$; $\ N_k\lesssim\frac{8\ln(2dT^2)}{\Delta_k^2}$ | $+1$ rounding |
| W11.12 | SE gap-dependent regret | $R_T\le8\ln(2dT^2)\sum_{k\ne i^*}\frac1{\Delta_k}+1$ | $O(\sum\frac{\ln T}{\Delta_k})$ |
| W11.13 | Gap-independent split | $R_T\le T\varepsilon+\sum_{\Delta_k>\varepsilon}\frac{C\ln(2dT^2)}{\Delta_k}+1\le T\varepsilon+\frac{C\,d\ln(2dT^2)}{\varepsilon}+1$ | $C=8$ (SE), $C=2$ (UCB) |
| W11.14 | Optimal threshold | $\varepsilon^*=\sqrt{\frac{C\,d\ln(2dT^2)}{T}}$; value $2\sqrt{C\,dT\ln(2dT^2)}$ | $\frac A\varepsilon+\varepsilon C'$ template |
| W11.15 | SE gap-independent regret | $2\sqrt{8dT\ln(2dT^2)}+1=O(\sqrt{dT\ln dT})$ |  |
| W11.16 | UCB index (rewards) | $I_t=\arg\max_i[\hat\mu_i(t-1)+b_i(t)]$ | first $d$ rounds: one pull each |
| W11.17 | UCB chain on $G$ | $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^*}\ge\mu_{i^*}$ |  |
| W11.18 | Key inequality | $\Delta_i\le2b_i(t)$ | when a suboptimal $i$ is played |
| W11.19 | UCB pull bound | $n_i(t-1)\le\frac{2\ln(2dT^2)}{\Delta_i^2}$; $\ N_i(T)\le1+\frac{2\ln(2dT^2)}{\Delta_i^2}$ |  |
| W11.20 | UCB gap-dependent regret | $R_T\le2\ln(2dT^2)\sum_{i\ne i^*}\frac1{\Delta_i}+\sum_{i\ne i^*}\Delta_i+1$ | *(constants: mine)* |
| W11.21 | UCB gap-independent regret | $\le2\sqrt{2dT\ln(2dT^2)}+d+1=O(\sqrt{dT\ln dT})$ | *(constants: mine)* |
| W11.22 | Reward gap | $\Delta_i=\mu_{i^*}-\mu_i$ (rewards) / $\mu_i-\mu_{i^*}$ (losses) |  |
| W11.23 | Loss version of UCB | $I_t=\arg\min_i[\hat\mu_i^{\text{loss}}-b_i(t)]$ | optimism for losses |
| W11.24 | Pessimism (LCB, reward setting) | $\arg\max_i[\hat\mu_i-b_i]$ — **fails** (rich get richer) | thought experiment |
| W11.25 | Regret decomposition | $R_T=\sum_{i\ne i^*}\Delta_i\mathbb E[N_i(T)]$ | all stochastic results |

### Week 12 — Thompson sampling and LinUCB

| ID | Concept | Formula | Notes |
|---|---|---|---|
| W12.1 | Bayes' rule | $p(\theta\mid D)=\frac{p(D\mid\theta)p(\theta)}{p(D)}$ | posterior $\propto$ likelihood $\times$ prior |
| W12.2 | Evidence | $p(D)=\int p(D\mid\theta)p(\theta)\,d\theta$ | normaliser |
| W12.3 | Beta density | $\mathrm{Beta}(\alpha,\beta):\ f(p)\propto p^{\alpha-1}(1-p)^{\beta-1}$ on $[0,1]$ | $\mathrm{Beta}(1,1)$ uniform |
| W12.4 | Beta–Bernoulli conjugacy | prior $\mathrm{Beta}(\alpha,\beta)$, $h$ ones, $t$ zeros $\Rightarrow\mathrm{Beta}(\alpha+h,\beta+t)$ | e.g. $(2,2)+(35,65)=(37,67)$ |
| W12.5 | TS sample | $\theta_i(t)\sim\mathrm{Beta}(1+S_i,1+F_i)$ independently | $S_i,F_i$ start at 0 |
| W12.6 | TS action | $I_t=\arg\max_i\theta_i(t)$ | reward setting |
| W12.7 | TS update | $S_{I_t}\mathrel{+}=\mathbf 1[r=1]$, $F_{I_t}\mathrel{+}=\mathbf 1[r=0]$ | only played arm |
| W12.8 | TS first round | $\Pr[I_1=i]=1/d$ | all Beta(1,1) |
| W12.9 | TS regret (stated) | $O(\sqrt{dT\ln d})$, $O(\sum\frac{\ln T}{\Delta_i})$ | optimal order |
| W12.10 | UCB rule | $I_t=\arg\max_i\hat\mu_i+\frac{\beta}{\sqrt{n_i(t-1)}}$, $\beta=\sqrt{\frac{\ln(2dT^2)}2}$ | Week 11 |
| W12.11 | Representation | arm $i\leftrightarrow e_i$; $\theta^*=(\mu_1..\mu_d)$; $\mu_i=e_i^\top\theta^*$ |  |
| W12.12 | Correlation matrix | $A_t=\sum_{s<t}x_sx_s^\top=\mathrm{diag}(n_1(t-1),\dots,n_d(t-1))$ | basis case |
| W12.13 | Reward vector | $b_t=\sum_{s<t}x_sr_s=(n_1\hat\mu_1,\dots,n_d\hat\mu_d)$ | basis case |
| W12.14 | Estimate | $\hat\theta_t=A_t^{-1}b_t=(\hat\mu_1,\dots,\hat\mu_d)$ | basis case |
| W12.15 | Bonus | $e_i^\top A_t^{-1}e_i=\frac1{n_i(t-1)}$ |  |
| W12.16 | UCB as linear | $\arg\max_{x\in\{e_i\}}x^\top\hat\theta_t+\beta\sqrt{x^\top A_t^{-1}x}$ | exact equivalence |
| W12.17 | Linear bandit | $r_t=x_t^\top\theta^*+\eta_t$, $\mathbb E\eta_t=0$ | arbitrary features |
| W12.18 | OLS | $\hat\theta_t=(XX^\top)^{-1}Xr=\arg\min\sum(x_s^\top\theta-r_s)^2$ | needs rank $d$ |
| W12.19 | Ridge | $\hat\theta_t=\arg\min\sum(x_s^\top\theta-r_s)^2+\lambda\lVert\theta\rVert^2=(XX^\top+\lambda I)^{-1}Xr$ | biased, always defined |
| W12.20 | Regularised matrix | $V_t=\lambda I_d+\sum_{s<t}x_sx_s^\top$, $\ \hat\theta_t=V_t^{-1}b_t$ | $\lambda_{\min}(V_t)\ge\lambda$ |
| W12.21 | Cauchy–Schwarz | $\lvert x^\top(\hat\theta-\theta^*)\rvert\le\sqrt{x^\top V_t^{-1}x}\ \lVert\hat\theta-\theta^*\rVert_{V_t}$ | $\lVert v\rVert_V=\sqrt{v^\top Vv}$ |
| W12.22 | Good event | $\lVert\hat\theta_t-\theta^*\rVert_{V_t}\le\beta_t\ \ \forall t$; $\Pr\ge1-\delta$ | proof not given |
| W12.23 | Confidence interval | $x^\top\theta^*\in x^\top\hat\theta_t\pm\beta_t\sqrt{x^\top V_t^{-1}x}$ | on $G$ |
| W12.24 | LinUCB rule | $x_t=\arg\max_{x\in\mathcal X_t}x^\top\hat\theta_t+\beta_t\sqrt{x^\top V_t^{-1}x}$ |  |
| W12.25 | LinUCB updates | $V_{t+1}=V_t+x_tx_t^\top$, $b_{t+1}=b_t+r_tx_t$ | $V_1=\lambda I$, $b_1=0$ |
| W12.26 | LinUCB regret | $O(d\sqrt T\log T)$ | independent of the number of arms |
| W12.27 | Standard $\beta_t$ *(beyond lecture)* | $\sigma\sqrt{d\ln\frac{1+t/\lambda}\delta}+\sqrt\lambda\lVert\theta^*\rVert$ | sub-Gaussian noise |

*(207 formulas in total.)*

---

## 5. Key inequalities and proof tools

| Tool | Statement | Used in |
|---|---|---|
| (I1) | $1+x\le e^x\ \ \forall x$ | Hedge/RWM upper bound on $\Phi$; $\ln(1-x)\le-x$ |
| (I2) | $e^x\le1+x+\frac{x^2}2$ for $x\le0$ | Hedge, EXP3 (non-negative losses $\Rightarrow$ no boundedness needed) |
| (I3) | $\ln(1-x)\ge-x-x^2$ for $x\in[0,\frac12]$ | WM, RWM lower bound on $\Phi$ (hence $\epsilon\le\frac12$) |
| (I4) | $\ln(1-x)\le-x$ | WM/RWM |
| Potential method | $\Phi_t=\sum_iw_{t,i}$: upper bound via algorithm's loss, lower bound via best expert $w_{i^*}$ | WM, RWM, Hedge, EXP3 |
| Telescoping | $\sum_t[\ln\Phi_{t+1}-\ln\Phi_t]=\ln\Phi_{T+1}-\ln d$ | Hedge, EXP3 |
| Linearity of expectation | $\mathbb E\sum\mathbf 1[\hat y_t\ne y_t]=\sum\lvert p_t-y_t\rvert$ | RWM |
| Importance weighting | divide by the probability of being observed $\Rightarrow$ unbiased | EXP3, mixing BEA |
| Jensen | $f(\frac1T\sum x_t)\le\frac1T\sum f(x_t)$ | SGD; also $\langle a,\hat\ell\rangle^2\le\langle a,\hat\ell^2\rangle$ |
| Cauchy–Schwarz | $\langle a,b\rangle\le\lVert a\rVert\lVert b\rVert$ | CMAB ($\sqrt K$) |
| Tangent below convex $f$ | $f(u)\ge f(w)+\langle u-w,z\rangle$ | OCO, SGD |
| Harmonic sum | $\sum_{t\le T}\frac1t\le1+\ln T$ | FTL quadratic |
| Geometric sum | $\sum_{\ell=0}^kr^\ell=\frac{r^{k+1}-1}{r-1}$ | doubling trick ($r=\sqrt2$) |
| Doubling trick | restart with blocks $2^\ell$; costs a constant factor | RWM, Hedge, FTRL, per-context EXP3 |
| Optimising $\frac A\eta+\eta C$ | $\eta^*=\sqrt{A/C}$, value $2\sqrt{AC}$ | all tuned rates |
| Optimising $x+Cx^{-1/2}$ | $x^*=(C/2)^{2/3}$, value $3x^*$ | gap-independent ETC |
| Hoeffding (one-sided) | $\Pr[\bar X\le\mathbb E\bar X-\varepsilon]\le e^{-2m\varepsilon^2}$ ($X_s\in[0,1]$ independent) | ETC lemma |
| Event inclusion | $A\subseteq B\Rightarrow\Pr[A]\le\Pr[B]$ | ETC lemma |
| Midpoint trick | compare each empirical mean to its **own** mean at distance $\Delta_i/2$ | ETC lemma |
| Union bound | $\Pr[E_1\cup E_2]\le\Pr[E_1]+\Pr[E_2]$ | ETC lemma |
| Trivial regret cap | $R_T\le T\max_i\Delta_i$ | known-gap worst case |
| Maximising $xe^{-ax^2}$ | $x^*=1/\sqrt{2a}$, value $x^*e^{-1/2}$ (here $a=\frac{T_0}{2d}$) | adversary's best gap |
| Two-sided Hoeffding | $\Pr[\lvert\hat\mu-\mu\rvert>b]\le2e^{-2mb^2}$; with $b=\sqrt{\frac{\ln(2dT^2)}{2m}}$ it equals $\frac1{dT^2}$ | SE / UCB good event |
| Good event + union bound | $\Pr[G^c]\le\sum_{i\le d}\sum_{t\le T}2e^{-2tb(t)^2}=\frac1T$; $\ R_T\le R_T\mid G+T\Pr[G^c]\le R_T\mid G+1$ | SE, UCB |
| Optimism chain (UCB) | $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^*}\ge\mu_{i^*}\Rightarrow\Delta_i\le2b_i$ | UCB |
| Bayes / conjugacy | $p(\theta\mid D)\propto p(D\mid\theta)p(\theta)$; $\mathrm{Beta}(\alpha,\beta)+(h,t)\Rightarrow\mathrm{Beta}(\alpha+h,\beta+t)$ | Thompson sampling |
| Ridge closed form | $\hat\theta=(XX^\top+\lambda I)^{-1}Xr=V^{-1}b$ ($\lambda_{\min}(V)\ge\lambda$) | LinUCB |
| Cauchy–Schwarz in the $V$-norm | $\lvert x^\top(\hat\theta-\theta^*)\rvert\le\sqrt{x^\top V^{-1}x}\,\lVert\hat\theta-\theta^*\rVert_V$ | LinUCB confidence interval |

---

## 6. Impossibility results and lower bounds

| Result | Statement |
|---|---|
| Majority is optimal (guru case) | adversary forces $\log_2d$ mistakes on any algorithm |
| Mistakes impossible without a guru | unrestricted adversary can force $T$ mistakes $\Rightarrow$ use regret |
| **Cover** | deterministic algorithm vs reactive/oblivious adversary: $R_T\ge T/2$ $\Rightarrow$ **randomise** |
| $\sqrt T$ lower bound | random $\{0,1\}$ labels, two constant experts: $\mathbb E[R_T]=\Omega(\sqrt T)$ [L] (full minimax rate $\Omega(\sqrt{T\ln d})$ for experts and $\Omega(\sqrt{Td})$ for bandits are known results, [D]) |
| FTL on linear losses | $\Theta(T)$ regret: needs regularisation |
| Equal-size restart blocks | linear regret: use doubling |
| Pure exploration / pure greedy | linear regret in stochastic bandits |
| ETC needs the gap | log-type bound only if $T_0$ is tuned with $\Delta$; without $\Delta$: $O(dT^{2/3})$ (upper bound; lecture shows a $\sqrt T$ vs $T^{2/3}$ gap, not a matching lower bound) |
| Adaptive exploration fixes it | SE / UCB / TS: $\sum\frac{\ln T}{\Delta_i}$ and $\sqrt{dT\ln dT}$ with **no knowledge of the gaps**; matching lower bounds exist (stated, not proved) |
| Pessimism fails | choosing $\arg\max[\hat\mu_i-b_i]$ (LCB, reward setting) is a **rich-get-richer** lock-in (greedy in disguise) |
| Linear structure | LinUCB regret depends on $d$ (dimension) rather than on the number of arms (may be infinite) |
| Uniform exploration is suboptimal in the worst case | ETC and $\varepsilon$-greedy cannot reach $\sqrt T$ **(known result, [D])**; need adaptive algorithms that stop exploring arms that are clearly bad |

---

## 7. Proof templates (outline in 5 lines each)

**Potential-function proof (WM / RWM / Hedge / EXP3).**
1. $\Phi_1=d$.
2. Upper bound: $\frac{\Phi_{t+1}}{\Phi_t}=\sum_ip_{t,i}e^{-\eta\ell_{t,i}}\le1-\eta\langle p_t,\ell_t\rangle+\frac{\eta^2}2\langle p_t,\ell_t^2\rangle\le\exp(\cdots)$.
3. Telescope the logs: $\ln\Phi_{T+1}\le\ln d-\eta\sum\langle p_t,\ell_t\rangle+\frac{\eta^2}2\sum\langle p_t,\ell_t^2\rangle$.
4. Lower bound: $\ln\Phi_{T+1}\ge-\eta\sum_t\ell_{t,i^*}$.
5. Combine, divide by $\eta$, bound $\langle p_t,\ell_t^2\rangle$ ($\le B^2$ for Hedge; $\mathbb E\le d$ for EXP3), tune $\eta$.

**FTRL proof.** Add round-zero $f_0=R$; FTL $\le$ BTL gap; $R_T(u)\le R(u)-R(w_1)+\sum_t[f_t(w_t)-f_t(w_{t+1})]$; compute the sensitivity ($\eta\lVert z_t\rVert^2$ for $L_2$); tune $\eta$.

**BTL lemma.** Induction on $T$; add $f_T(w_{T+1})$; plug $u=w_{T+1}$; use argmin property.

**OCO $\to$ linear.** $z_t\in\partial f_t(w_t)$; $f_t(w_t)-f_t(u)\le\langle w_t-u,z_t\rangle$; run OGD.

**SGD.** Jensen on the average; tangent; unbiasedness of $\tilde z_t$; OGD regret; divide by $T$.

**EXP3.** IW estimate is unbiased; Hedge inequality on $\hat\ell$; take expectations; $\mathbb E\langle p,\hat\ell^2\rangle=\sum\ell^2\le d$; tune $\eta$.

**CMAB-EXP3.** Best policy splits per context; one EXP3 bound per context; Cauchy–Schwarz.

**ETC, gap-dependent.**
1. $R_T=\sum_i\Delta_i\mathbb E[N_i]$; $\ \mathbb E[N_i]=\frac{T_0}d+(T-T_0)\Pr[\hat\imath=i]$.
2. $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^*}\}\subseteq\{\hat\mu_i\le\mu_i-\frac{\Delta_i}2\}\cup\{\hat\mu_{i^*}\ge\mu_{i^*}+\frac{\Delta_i}2\}$ (midpoint, contrapositive).
3. Union bound + Hoeffding ($m=T_0/d$, $\varepsilon=\Delta_i/2$): $\Pr[\hat\imath=i]\le2e^{-T_0\Delta_i^2/(2d)}$.
4. $R_T\le T_0+2dTe^{-T_0\Delta^2/(2d)}$; differentiate: $e^{-T_0\Delta^2/(2d)}=\frac1{T\Delta^2}$; $T_0^*=\frac{2d}{\Delta^2}\ln T\Delta^2$.
5. Substitute back: $R_T\le\frac{2d}{\Delta^2}(1+\ln T\Delta^2)$.

**ETC, gap-independent (game argument).**
1. Start from $R_T\le T_0+2T\sum_i\Delta_ie^{-T_0\Delta_i^2/(2d)}$ (no tuning).
2. **Adversary** (inner max): $h(x)=xe^{-T_0x^2/(2d)}$ is maximal at $x^*=\sqrt{d/T_0}$, value $\sqrt{d/(eT_0)}$.
3. Worst-case regret $g(T_0)=T_0+\frac{2Td^{3/2}}{\sqrt e}T_0^{-1/2}$.
4. **Player** (outer min): $g'(T_0)=0\Rightarrow T_0^*=e^{-1/3}dT^{2/3}$.
5. Substitute: $R_T\le3e^{-1/3}dT^{2/3}$.

**Successive Elimination.**
1. Good event $G$: $\lvert\hat\mu_{i,t}-\mu_i\rvert\le b(t)$ for all $i,t$; two-sided Hoeffding + union bound over $dT$ events $\Rightarrow\Pr[G^c]\le\frac1T$ for $b(t)=\sqrt{\ln(2dT^2)/(2t)}$.
2. On $G$: $\hat\mu_{i^*}-\hat\mu_{\hat\imath}\le2b$ $\Rightarrow$ best arm never eliminated; $\hat\mu_k-\hat\mu_{\hat\imath}\ge\Delta_k-2b>2b$ once $\Delta_k>4b$.
3. $\Delta_k>4b(t)\iff t>8\ln(2dT^2)/\Delta_k^2$ $\Rightarrow$ pull bound; $R_T=\sum\Delta_kN_k\le8\ln(2dT^2)\sum\frac1{\Delta_k}+1$.
4. Gap-independent: arms with $\Delta\le\varepsilon$ cost $\le T\varepsilon$; the rest $\le\frac{8d\ln(2dT^2)}{\varepsilon}$; optimise $\varepsilon$.

**UCB.** Same $G$ (with $n_i(t-1)$ in $b_i(t)$). If a suboptimal $i$ is played: $\mu_i+2b_i\ge\mathrm{UCB}_i\ge\mathrm{UCB}_{i^*}\ge\mu_{i^*}$ $\Rightarrow$ $\Delta_i\le2b_i$ $\Rightarrow$ $n_i\le\frac{2\ln(2dT^2)}{\Delta_i^2}$; sum $\Delta_iN_i$; threshold argument for the gap-independent bound.

**LinUCB confidence interval.** $x^\top(\hat\theta-\theta^*)=(V^{-1/2}x)^\top(V^{1/2}(\hat\theta-\theta^*))$; Cauchy–Schwarz $\Rightarrow\le\sqrt{x^\top V^{-1}x}\,\lVert\hat\theta-\theta^*\rVert_V\le\beta_t\sqrt{x^\top V^{-1}x}$ on the good event (whose probability bound needs self-normalised martingale tools: not proved).

**UCB as linear algebra.** $A_t=\mathrm{diag}(n_i)$, $b_t=(n_i\hat\mu_i)$, $\hat\theta=A_t^{-1}b_t=(\hat\mu_i)$, $e_i^\top A_t^{-1}e_i=\frac1{n_i}$ $\Rightarrow$ UCB $=\arg\max_xx^\top\hat\theta+\beta\sqrt{x^\top A_t^{-1}x}$.

**Known-gap worst case ($d=2$).** $R_T\le\min\{\frac{2(1+\ln T\Delta^2)}\Delta,T\Delta\}$; set $x=T\Delta^2$; the first term decreases and the second increases in $x$, so the maximum of the minimum is at the crossing $x=2(1+\ln x)\approx5.36$; $R_T\le\sqrt{5.36\,T}$.

---

## 8. Exam traps (the ones that cost marks)

1. **Log bases:** Majority uses $\lceil\log_2d\rceil$; everything else uses $\ln d$.
2. **$\epsilon^*$ vs $\eta^*$:** RWM $\sqrt{\ln d/T}$ (no 2) $\to2\sqrt{T\ln d}$; Hedge $\frac1B\sqrt{2\ln d/T}\to B\sqrt{2T\ln d}$; EXP3 $\sqrt{2\ln d/(Td)}\to\sqrt{2Td\ln d}$.
3. **WM vs RWM:** WM has the extra $m^*$ term (not sublinear); RWM bound is $\frac{\ln d}\epsilon+\epsilon m^*$ (sublinear after tuning).
4. **EXP3 extra factor is $\sqrt d$** relative to Hedge (not $d$).
5. **$B$ means two things:** loss bound in Hedge ($\ell\le B$); comparator norm bound in FTRL/OGD ($\lVert u\rVert\le B$). $L$ means gradient/loss-vector norm bound there, but **number of experts** in the expert-advice bandit.
6. **Simplex embedding:** $B=1$ (corners have norm 1), $L=\sqrt d$ (all-ones vector in $[-1,1]^d$) $\Rightarrow$ $\sqrt{2dT}$.
7. **FTL needs curvature:** quadratic $\Rightarrow\log T$, linear $\Rightarrow\Theta(T)$.
8. **FTL uses $i\le t-1$; BTL uses $i\le t$.**
9. **EXP3 is in expectation only;** high probability needs EXP3-IX / EXP3.P.
10. **Contextual regret is vs best policy** ($d^K$ policies), not best arm; bound has $\sqrt{K}$ via Cauchy–Schwarz with $\sum_fT_f=T$.
11. **Doubling trick:** doubling blocks work, equal blocks fail.
12. **SGD returns the average iterate;** rate $O(1/\sqrt T)$.
13. **Regret decomposition (stochastic):** $\sum_i\Delta_i\mathbb E[N_i]$; pure exploration $\mathbb E[N_i]=T/d$.
14. **Randomisation is necessary** (Cover) in every adversarial setting.
15. **Hedge never plays a corner** but the comparator is a corner; normalisation $=$ (KL) projection onto the simplex.
16. **Stochastic loss convention:** best arm has the **smallest** mean; $\Delta_i=\mu_i-\mu_{i^*}\ge0$.
17. **$T_0$ is the *total* budget;** each arm gets $T_0/d$. In the Hoeffding exponent $m=T_0/d$, giving $e^{-T_0\Delta_i^2/(2d)}$ (the $\frac12$ is $2\cdot\frac14$); the leading **2** in the lemma comes from the union bound.
18. **Event inclusion goes one way:** $\{\hat\imath=i\}\subseteq\{\hat\mu_i\le\hat\mu_{i^*}\}$, not the converse. Do not compare two random variables with Hoeffding: use the midpoint events.
19. **Which gap:** $T_0^*$ uses the **minimum** gap $\Delta$ (second-best arm); the answer is $\frac{2d}{\Delta^2}\ln(T\Delta^2)$, with $\ln(T\Delta^2)$, not $\ln T$, and requires $T\Delta^2>1$.
20. **Order of moves:** gap-dependent $=$ adversary first (max–min) $\to O(\ln T/\Delta^2)$ and worst case $O(\sqrt T)$ ($d=2$); gap-independent $=$ player first (min–max) $\to O(dT^{2/3})$.
21. **The worst gap is $\sqrt{d/T_0}$ for *every* suboptimal arm,** not only the second-best; at $T_0^*$ it equals $e^{1/6}T^{-1/3}$.
22. **Gap-independent budget is $\Theta(dT^{2/3})$ in total** $=$ $\Theta(T^{2/3})$ pulls per arm; the minimum value is $3T_0^*$ (terms in ratio $1:2$).
23. **Trivial cap $R_T\le T\Delta$** is what bounds the $1/\Delta$ blow-up in the $d=2$ analysis; the crossing equation uses $\ln$ (natural log): $x^*\approx5.36$.
24. **$\varepsilon$-greedy $\neq$ greedy $\neq$ ETC:** exploration is interleaved with a decaying $\varepsilon_t\propto t^{-1/3}$ (cube **root**), but still **blind** to arm performance; same $T^{2/3}$ as ETC. Its bounds were stated, not proved.
25. **Know the dependence:** ETC logarithmic bound blows up as $\Delta\to0$; $O(dT^{2/3})$ holds for **all** gaps; $\sqrt T$ needs knowledge of $\Delta$ (ETC) or an adaptive algorithm.
26. **Loss vs reward:** the SE notes use **losses** ($\arg\min$, eliminate if $\hat\mu_{\hat\imath}+b<\hat\mu_j-b$); UCB uses **rewards** ($\arg\max\hat\mu+b$). For losses UCB becomes $\arg\min[\hat\mu-b]$ (still *optimistic*). Don't confuse it with the *pessimistic* rule that fails.
27. **Thresholds:** SE eliminates when $\Delta>4b$ ($\Rightarrow8\ln$); UCB's key inequality is $\Delta\le2b$ ($\Rightarrow2\ln$).
28. **$b(t)=\sqrt{\ln(2dT^2)/(2t)}$:** the "2" in $2dT^2$ is Hoeffding's two-sided factor; $d$ and $T$ come from the union bound over $dT$ events and the target $\Pr[G^c]\le1/T$. Capital $T$ inside the log, small $t$ (pulls) in the denominator.
29. **Good/bad event:** everything holds on $G$; the bad event costs $T\cdot\frac1T=1$.
30. **SE/UCB are parameter-free;** the gaps appear only in the *analysis*. $\varepsilon$ in the gap-independent proof is an analysis device, unlike $\varepsilon_t$ in $\varepsilon$-greedy.
31. **Thompson sampling:** sample $\theta_i\sim\mathrm{Beta}(1+S_i,1+F_i)$ per arm and play the **largest sample** (not the largest posterior mean); update only the played arm; Bernoulli rewards; regret **stated, not proved**.
32. **Conjugacy:** $\mathrm{Beta}(\alpha,\beta)\to\mathrm{Beta}(\alpha+h,\beta+t)$; $\mathrm{Beta}(1,1)$ is uniform ($\mathrm{Beta}(0,0)$ is undefined).
33. **UCB as linear algebra:** basis-vector case $A_t=\mathrm{diag}(n_i)$ (counts), $b_t=(n_i\hat\mu_i)$, bonus $=\beta/\sqrt{n_i}$ $=\beta\sqrt{e_i^\top A_t^{-1}e_i}$; exact equivalence needs $\lambda=0$.
34. **LinUCB:** dependent features make $A_t$ singular $\Rightarrow$ ridge $V_t=\lambda I+\sum xx^\top$ (biased, always invertible); bonus $\sqrt{x^\top V_t^{-1}x}$ is large in **unexplored directions**; the good event is in the $V_t$-norm.
35. **LinUCB regret depends on the feature dimension $d$,** not on the number of arms (which can be infinite).
36. **Order-optimal $\ne$ best at moderate $T$:** SE's theoretical radius is conservative; constants matter (try all algorithms in practice).

---

## 9. Quick calculator (check your arithmetic)

Computes every tuned parameter and bound above (**Weeks 1–12**: Majority, RWM, Hedge, FTL, FTRL/OGD, SGD, EXP3, CMAB-EXP3, expert-advice bandits, ETC gap-dependent / independent, known-gap worst case, SE, UCB, TS order, LinUCB) from $(d,T,B,L,K,\text{experts},n,\Delta)$ and verifies numerically that each closed-form $\eta^*$, $T_0^*$ and $\varepsilon^*$ really minimises its bound. Requires `numpy` and `scipy`. Save as `regret_calculator.py`.

```python
"""Regret-bound calculator for the SDM course (weeks 1-12). Edit the parameters at the bottom and run."""
import numpy as np
from scipy.optimize import minimize_scalar, brentq

def bounds(d, T, B=1.0, L=1.0, K=1, n_experts=None, n=None, gap=None):
    ln = np.log
    out = {}
    out["Majority (guru exists): mistakes <= ceil(log2 d)"] = np.ceil(np.log2(d))
    out["RWM: eps* = sqrt(ln d / T)"] = np.sqrt(ln(d) / T)
    out["RWM: E[R_T] <= 2 sqrt(T ln d)"] = 2 * np.sqrt(T * ln(d))
    out["Doubling trick: (4+2sqrt2) sqrt(T ln d)"] = (4 + 2 * np.sqrt(2)) * np.sqrt(T * ln(d))
    out["Hedge: eta* = (1/B) sqrt(2 ln d / T)"] = np.sqrt(2 * ln(d) / T) / B
    out["Hedge: R_T <= B sqrt(2 T ln d)"] = B * np.sqrt(2 * T * ln(d))
    out["FTL, quadratic: R_T <= 4 L^2 (1 + ln T)"] = 4 * L**2 * (1 + ln(T))
    out["FTRL-L2 / OGD: eta* = B / (L sqrt(2T))"] = B / (L * np.sqrt(2 * T))
    out["FTRL-L2 / OGD: R_T <= sqrt(2) B L sqrt(T)"] = np.sqrt(2) * B * L * np.sqrt(T)
    out["L2-FTRL on simplex (B=1, L=sqrt d): sqrt(2 d T)"] = np.sqrt(2 * d * T)
    out["SGD: E f(xbar)-f* <= sqrt(2) B L / sqrt(T)"] = np.sqrt(2) * B * L / np.sqrt(T)
    out["EXP3: eta* = sqrt(2 ln d / (T d))"] = np.sqrt(2 * ln(d) / (T * d))
    out["EXP3: R_T <= sqrt(2 T d ln d)"] = np.sqrt(2 * T * d * ln(d))
    out["CMAB-EXP3: R_T <= sqrt(2 T K d ln d)"] = np.sqrt(2 * T * K * d * ln(d))
    if n_experts:
        Lx = n_experts
        out["BEA mixing (EXP4-type) [my derivation]: sqrt(2 T d ln L)"] = np.sqrt(2 * T * d * ln(Lx))
        out["BEA naive [my derivation]: sqrt(2 T L ln L)"] = np.sqrt(2 * T * Lx * ln(Lx))
    if n:
        out["Combinatorial Hedge (d = n!): B sqrt(2 T ln n!)"] = B * np.sqrt(2 * T * np.sum(np.log(np.arange(1, n + 1))))
    # ---- Weeks 9-10: stochastic bandits, ETC ----
    out["ETC gap-independent: T0* = e^(-1/3) d T^(2/3)"] = np.exp(-1 / 3) * d * T ** (2 / 3)
    out["ETC gap-independent: pulls per arm T0*/d"] = np.exp(-1 / 3) * T ** (2 / 3)
    out["ETC gap-independent: R_T <= 3 e^(-1/3) d T^(2/3)"] = 3 * np.exp(-1 / 3) * d * T ** (2 / 3)
    out["ETC gap-independent: adversary's gap e^(1/6) T^(-1/3)"] = np.exp(1 / 6) * T ** (-1 / 3)
    xstar = brentq(lambda x: x - 2 * (1 + ln(x)), 2, 20)
    out["Known-gap worst case (d=2): x* solving x = 2(1+ln x)"] = xstar
    out["Known-gap worst case (d=2): R_T <= sqrt(x*) sqrt(T)"] = np.sqrt(xstar * T)
    if gap is not None and T * gap ** 2 > 1:
        out[f"ETC gap-dependent (Delta={gap}): T0* = 2d ln(T D^2)/D^2"] = 2 * d / gap ** 2 * ln(T * gap ** 2)
        out[f"ETC gap-dependent (Delta={gap}): R_T <= (2d/D^2)(1+ln(T D^2))"] = 2 * d / gap ** 2 * (1 + ln(T * gap ** 2))
    # ---- Weeks 11-12: successive elimination, UCB, Thompson sampling, LinUCB ----
    Lg = ln(2 * d * T**2)
    out["SE/UCB confidence: ln(2 d T^2)"] = Lg
    out["SE radius b(t) at t = 100 pulls: sqrt(ln(2dT^2)/(2t))"] = np.sqrt(Lg / 200)
    out["SE gap-independent: R_T <= 2 sqrt(8 d T ln(2dT^2)) + 1"] = 2 * np.sqrt(8 * d * T * Lg) + 1
    out["UCB gap-independent: R_T <= 2 sqrt(2 d T ln(2dT^2)) + d + 1"] = 2 * np.sqrt(2 * d * T * Lg) + d + 1
    out["TS gap-independent (stated): order sqrt(d T ln d)"] = np.sqrt(d * T * ln(d))
    if gap is not None:
        out[f"SE pulls of an arm with gap {gap}: <= 8 ln(2dT^2)/D^2 (+1)"] = 8 * Lg / gap**2 + 1
        out[f"UCB pulls of an arm with gap {gap}: <= 1 + 2 ln(2dT^2)/D^2"] = 1 + 2 * Lg / gap**2
        out[f"SE regret, all {d-1} suboptimal arms at gap {gap}: 8 ln(..) sum 1/D + 1"] = 8 * Lg * (d - 1) / gap + 1
        out[f"UCB regret, all {d-1} suboptimal arms at gap {gap}: 2 ln(..) sum 1/D + sum D + 1"] = 2 * Lg * (d - 1) / gap + (d - 1) * gap + 1
    out["LinUCB (feature dim d): order d sqrt(T) ln T"] = d * np.sqrt(T) * ln(T)
    out["LinUCB standard beta_t at t=T (sigma=0.1, lam=1, S=1, delta=1/T)"] = 0.1 * np.sqrt(d * ln((1 + T) * T)) + 1.0
    return out
# ---- sanity: closed-form optimal parameters really minimise the bound ----
d, T, B, L = 20, 5000, 3.0, 2.0
f_rwm = lambda e: np.log(d) / e + e * T
f_hedge = lambda e: np.log(d) / e + e * T * B**2 / 2
f_ogd = lambda e: B**2 / (2 * e) + e * L**2 * T
f_exp3 = lambda e: np.log(d) / e + e * T * d / 2
for name, f, closed in [("RWM", f_rwm, np.sqrt(np.log(d) / T)),
                        ("Hedge", f_hedge, np.sqrt(2 * np.log(d) / (T * B**2))),
                        ("OGD", f_ogd, B / (L * np.sqrt(2 * T))),
                        ("EXP3", f_exp3, np.sqrt(2 * np.log(d) / (T * d)))]:
    r = minimize_scalar(f, bounds=(1e-6, 1), method="bounded", options={"xatol": 1e-12})
    assert abs(r.x - closed) / closed < 1e-3, name
    print(f"{name:6s} numeric argmin = {r.x:.5f}   closed form = {closed:.5f}   min value = {r.fun:.2f}")

# ---- sanity for the ETC budgets (Weeks 9-10) ----
d, T, gap = 5, 100000, 0.15
f_dep = lambda t0: t0 + 2 * d * T * np.exp(-t0 * gap**2 / (2 * d))               # gap-dependent: T0 + 2dT e^{-T0 D^2/(2d)}
r = minimize_scalar(f_dep, bounds=(1, T), method="bounded", options={"xatol": 1e-9})
cl = 2 * d / gap**2 * np.log(T * gap**2)
assert abs(r.x - cl) / cl < 1e-3 and np.isclose(r.fun, 2 * d / gap**2 * (1 + np.log(T * gap**2)), rtol=1e-3)
print(f"ETC gap-dependent    numeric argmin = {r.x:.1f}   closed form = {cl:.1f}   min value = {r.fun:.1f}")
C = 2 * T * d**1.5 / np.sqrt(np.e)
f_ind = lambda t0: t0 + C / np.sqrt(t0)                                          # gap-independent worst case g(T0)
r = minimize_scalar(f_ind, bounds=(1, T), method="bounded", options={"xatol": 1e-9})
cl = np.exp(-1 / 3) * d * T ** (2 / 3)
assert abs(r.x - cl) / cl < 1e-4 and np.isclose(r.fun, 3 * cl, rtol=1e-6)          # note: min value = 3 * T0*
print(f"ETC gap-independent  numeric argmin = {r.x:.1f}   closed form = {cl:.1f}   min value = {r.fun:.1f} = 3*T0*")


# ---- sanity for the SE / UCB gap-independent thresholds (Week 11) ----
d, T = 10, 10**5; Lg = np.log(2 * d * T**2)
for name, c in (("SE", 8), ("UCB", 2)):
    f = lambda e: T * e + c * d * Lg / e
    r = minimize_scalar(f, bounds=(1e-6, 1), method="bounded", options={"xatol": 1e-12})
    cl = np.sqrt(c * d * Lg / T); assert abs(r.x - cl) / cl < 1e-4 and np.isclose(r.fun, 2 * np.sqrt(c * d * Lg * T), rtol=1e-6)
    print(f"{name} gap-independent  numeric eps* = {r.x:.5f}   closed form = {cl:.5f}   min value = {r.fun:.1f}")

# ---- edit these and run ----
print("\nBounds for d=20, T=5000, B=3, L=2, K=8 contexts, 50 experts, n=5 (assignment), gap=0.15:")
for k, v in bounds(d=20, T=5000, B=3.0, L=2.0, K=8, n_experts=50, n=5, gap=0.15).items():
    print(f"  {k:70s} {v:12.4f}")

```

**Example output**

```text
RWM    numeric argmin = 0.02448   closed form = 0.02448   min value = 244.77
Hedge  numeric argmin = 0.01154   closed form = 0.01154   min value = 519.25
OGD    numeric argmin = 0.01500   closed form = 0.01500   min value = 600.00
EXP3   numeric argmin = 0.00774   closed form = 0.00774   min value = 774.05
ETC gap-dependent    numeric argmin = 3430.5   closed form = 3430.5   min value = 3875.0
ETC gap-independent  numeric argmin = 7718.6   closed form = 7718.6   min value = 23155.8 = 3*T0*
SE gap-independent  numeric eps* = 0.14428   closed form = 0.14428   min value = 28856.4
UCB gap-independent  numeric eps* = 0.07214   closed form = 0.07214   min value = 14428.2

Bounds for d=20, T=5000, B=3, L=2, K=8 contexts, 50 experts, n=5 (assignment), gap=0.15:
  Majority (guru exists): mistakes <= ceil(log2 d)                             5.0000
  RWM: eps* = sqrt(ln d / T)                                                   0.0245
  RWM: E[R_T] <= 2 sqrt(T ln d)                                              244.7747
  Doubling trick: (4+2sqrt2) sqrt(T ln d)                                    835.7130
  Hedge: eta* = (1/B) sqrt(2 ln d / T)                                         0.0115
  Hedge: R_T <= B sqrt(2 T ln d)                                             519.2455
  FTL, quadratic: R_T <= 4 L^2 (1 + ln T)                                    152.2751
  FTRL-L2 / OGD: eta* = B / (L sqrt(2T))                                       0.0150
  FTRL-L2 / OGD: R_T <= sqrt(2) B L sqrt(T)                                  600.0000
  L2-FTRL on simplex (B=1, L=sqrt d): sqrt(2 d T)                            447.2136
  SGD: E f(xbar)-f* <= sqrt(2) B L / sqrt(T)                                   0.1200
  EXP3: eta* = sqrt(2 ln d / (T d))                                            0.0077
  EXP3: R_T <= sqrt(2 T d ln d)                                              774.0455
  CMAB-EXP3: R_T <= sqrt(2 T K d ln d)                                      2189.3313
  BEA mixing (EXP4-type) [my derivation]: sqrt(2 T d ln L)                   884.5364
  BEA naive [my derivation]: sqrt(2 T L ln L)                               1398.5748
  Combinatorial Hedge (d = n!): B sqrt(2 T ln n!)                            656.4101
  ETC gap-independent: T0* = e^(-1/3) d T^(2/3)                             4190.3005
  ETC gap-independent: pulls per arm T0*/d                                   209.5150
  ETC gap-independent: R_T <= 3 e^(-1/3) d T^(2/3)                         12570.9016
  ETC gap-independent: adversary's gap e^(1/6) T^(-1/3)                        0.0691
  Known-gap worst case (d=2): x* solving x = 2(1+ln x)                         5.3567
  Known-gap worst case (d=2): R_T <= sqrt(x*) sqrt(T)                        163.6566
  ETC gap-dependent (Delta=0.15): T0* = 2d ln(T D^2)/D^2                    8396.3613
  ETC gap-dependent (Delta=0.15): R_T <= (2d/D^2)(1+ln(T D^2))             10174.1391
  SE/UCB confidence: ln(2 d T^2)                                              20.7233
  SE radius b(t) at t = 100 pulls: sqrt(ln(2dT^2)/(2t))                        0.3219
  SE gap-independent: R_T <= 2 sqrt(8 d T ln(2dT^2)) + 1                    8144.3685
  UCB gap-independent: R_T <= 2 sqrt(2 d T ln(2dT^2)) + d + 1               4092.6843
  TS gap-independent (stated): order sqrt(d T ln d)                          547.3328
  SE pulls of an arm with gap 0.15: <= 8 ln(2dT^2)/D^2 (+1)                 7369.2723
  UCB pulls of an arm with gap 0.15: <= 1 + 2 ln(2dT^2)/D^2                 1843.0681
  SE regret, all 19 suboptimal arms at gap 0.15: 8 ln(..) sum 1/D + 1      21000.5760
  UCB regret, all 19 suboptimal arms at gap 0.15: 2 ln(..) sum 1/D + sum D + 1    5253.7440
  LinUCB (feature dim d): order d sqrt(T) ln T                             12045.1301
  LinUCB standard beta_t at t=T (sigma=0.1, lam=1, S=1, delta=1/T)             2.8458
```

---
*End of the master formula table (Weeks 1–12).*
