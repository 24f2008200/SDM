# Sequential Decision Making — Formula Sheet (Weeks 1–8)
**Revision list: every regret bound, every tuned parameter, every key inequality**

> Compiled from the Week 1–8 notes. Math is GitHub-flavoured LaTeX.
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
| $\Theta(T)$ | deterministic algorithm vs adversary (Cover); FTL on linear losses; pure exploration; pure greedy |
| $\Omega(\sqrt T)$ | **lower bound** for any algorithm with linear/expert losses (no better than $\sqrt T$) |

**One-line intuition for each jump:** curvature $\Rightarrow\log T$; linear/bounded $\Rightarrow\sqrt T$; fewer observations $\Rightarrow$ extra $\sqrt d$; independent contexts $\Rightarrow$ extra $\sqrt K$.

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

---

## 4. Per-setting formula tables

### 4.1 Realizable case and Weighted Majority (Weeks 1–4)

| Item | Formula |
|---|---|
| Mistake indicator | $\mathbf 1[\hat y_t\ne y_t]$ |
| Majority halving | wrong majority $\Rightarrow\lvert C_{t+1}\rvert\le\lvert C_t\rvert/2$ |
| Regret (experts) | $R_T=\sum_t\mathbf 1[\hat y_t\ne y_t]-\min_k\sum_t\mathbf 1[x_{t,k}\ne y_t]$ |
| No-regret | $R_T/T\to0$ ($R_T=o(T)$) |
| WM update | $w_{t+1,k}=(1-\epsilon)\,w_{t,k}$ for wrong experts |
| WM potential | $\Phi_{t+1}\le\Phi_t(1-\epsilon/2)$ on an algorithm mistake; $\Phi_{T+1}\ge(1-\epsilon)^{m^*}$ |
| WM result | $M\le2(1+\epsilon)m^*+\frac{2\ln d}{\epsilon}$ |
| Expected mistake probability | $\Pr(\hat y_t\ne y_t)=\lvert p_t-y_t\rvert$, $\ p_t=\Pr(\hat y_t=1)$ |
| RWM prediction | $p_t=\dfrac{\sum_{k:x_{t,k}=1}w_{t,k}}{\sum_kw_{t,k}}$ |
| RWM potential | $\Phi_{t+1}=\Phi_t\,(1-\epsilon\lvert p_t-y_t\rvert)$ |
| Cover's example | experts "always 1", "always 0"; $y_t=1-\hat y_t$; $R_T\ge T/2$ |
| Lower bound | $\mathbb E[\min(N_0,N_1)]=\frac T2-\Theta(\sqrt T)\Rightarrow\mathbb E[R_T]=\Omega(\sqrt T)$ |
| Doubling sum | $\sum_{\ell=0}^k2\sqrt{2^\ell\ln d}=2\sqrt{\ln d}\,\frac{(\sqrt2)^{k+1}-1}{\sqrt2-1}\le\frac{2\sqrt2}{\sqrt2-1}\sqrt{T\ln d}$ |

### 4.2 Linear game and Hedge

| Item | Formula |
|---|---|
| Simplex | $\Delta_d=\{p\in\mathbb R^d:\ p_i\ge0,\ \sum_ip_i=1\}$ |
| Linear-game regret | $R_T=\sum_t\langle p_t,\ell_t\rangle-\min_{i\in[d]}\sum_t\ell_{t,i}$ (min over simplex $=$ min over corners) |
| Hedge update | $w_{t+1,i}=w_{t,i}e^{-\eta\ell_{t,i}}$, $\ p_t=w_t/\Phi_t$ |
| One-step | $\ln\frac{\Phi_{t+1}}{\Phi_t}\le-\eta\langle p_t,\ell_t\rangle+\frac{\eta^2}{2}\langle p_t,\ell_t^2\rangle$ |
| Telescoping | $\ln\Phi_{T+1}\le\ln d-\eta\sum\langle p_t,\ell_t\rangle+\frac{\eta^2}2\sum\langle p_t,\ell_t^2\rangle$; $\ \ln\Phi_{T+1}\ge-\eta\sum_t\ell_{t,i^*}$ |
| Hedge regret (general $\eta$) | $R_T\le\frac{\ln d}{\eta}+\frac\eta2\sum_t\langle p_t,\ell_t^2\rangle\le\frac{\ln d}\eta+\frac{\eta TB^2}2$ |
| Combinatorial | action $=$ permutation matrix; loss $\langle A,L_t\rangle$; maintain doubly stochastic $P_t$; update $W_{t+1}[i,j]=W_t[i,j]e^{-\eta L_t[i,j]}$ then **Sinkhorn** (alternate row/column normalisation) |
| Birkhoff | $\text{conv}\{\text{permutation matrices}\}=\{\text{doubly stochastic matrices}\}$ |
| Carathéodory | point in $\text{conv}$ of points in $\mathbb R^D$ is a combination of $\le D+1$ of them ($D=n^2$) |
| Decomposition cost | $\le n^2$ matching rounds, each poly-time; each zeroes $\ge1$ entry |

### 4.3 General online learning, FTL/BTL, FTRL, OCO, SGD (Weeks 5–6)

| Item | Formula |
|---|---|
| Protocol | play $w_t\in S$; see $f_t:S\to\mathbb R$; suffer $f_t(w_t)$ |
| Regret | $R_T=\sum_tf_t(w_t)-\min_{u\in S}\sum_tf_t(u)$ |
| FTL | $w_t=\arg\min_{w}\sum_{i<t}f_i(w)$ |
| BTL | $w_t^{\text{BTL}}=\arg\min_w\sum_{i\le t}f_i(w)=w_{t+1}^{\text{FTL}}$ |
| BTL lemma | $\sum_tf_t(w_{t+1})\le\sum_tf_t(u)\ \forall u$ |
| FTL reduction | $R_T(\text{FTL})\le\sum_t[f_t(w_t)-f_t(w_{t+1})]$ |
| Quadratic FTL | $w_t=\frac1{t-1}\sum_{i<t}z_i$; $w_{t+1}=\frac{t-1}tw_t+\frac1tz_t$ |
| Quadratic gap | $f_t(w_t)-f_t(w_{t+1})=\tfrac12\lVert w_t-z_t\rVert^2\frac{2t-1}{t^2}\le\frac{4L^2}t$ |
| Harmonic | $\ln(T+1)\le H_T\le1+\ln T$ |
| Linear 1-D counter-example | $S=[-1,1]$, $z_1=0.5$, then $z_t=w_t^{\text{FTL}}$; FTL loss $T-1$, BTL loss $-T+0.5$, gap $2T-1.5$ |
| FTRL | $w_t=\arg\min_w[\sum_{i<t}f_i(w)+R(w)]$ (FTL with $f_0=R$) |
| FTRL generic bound | $R_T(u)\le R(u)-R(w_1)+\sum_t[f_t(w_t)-f_t(w_{t+1})]$ |
| $L_2$ FTRL on linear | $w_t=-\eta\sum_{i<t}z_i$; $w_{t+1}=w_t-\eta z_t$; sensitivity $=\eta\lVert z_t\rVert^2$ |
| $L_2$ bound | $R_T\le\frac{\lVert u\rVert^2}{2\eta}+\eta\sum\lVert z_t\rVert^2\le\frac{B^2}{2\eta}+\eta L^2T$ |
| Entropic FTRL | $w_{t+1,j}=\frac{e^{-\eta L_{t,j}}}{\sum_ie^{-\eta L_{t,i}}}$, $L_t=\sum_{i\le t}z_i$ $\Rightarrow$ Hedge |
| KKT stationarity | $L_{t,j}+\frac1\eta(1+\ln w_j)+\lambda-\beta_j=0$; $\ \beta_jw_j=0$ |
| Convexity | $\forall w\,\exists z\,\forall u:\ f(u)\ge f(w)+\langle u-w,z\rangle$ ($z\in\partial f(w)$) |
| OCO linearisation | $R_T(u)\le\sum_t\langle w_t-u,z_t\rangle$, $z_t\in\partial f_t(w_t)$ |
| Online subgradient descent | $w_{t+1}=w_t-\eta z_t$ |
| SGD chain | $\mathbb Ef(\bar x_T)-f(x^*)\le\frac1T\mathbb E\sum_t\langle\tilde z_t,x_t-x^*\rangle\le\frac{\sqrt2BL\sqrt T}{T}$ (Jensen, tangent, unbiasedness, OGD regret) |

### 4.4 Bandits (Weeks 7–8)

| Item | Formula |
|---|---|
| Bandit regret | $R_T=\mathbb E\sum_t\ell_{t,I_t}-\min_i\sum_t\ell_{t,i}$; $\ \mathbb E[\ell_{t,I_t}]=\mathbb E\langle p_t,\ell_t\rangle$ |
| IW estimate | $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}}\mathbf 1[I_t=i]$; $\ \mathbb E[\hat\ell_t\mid p_t]=\ell_t$ |
| EXP3 update | $w_{t+1,i}=w_{t,i}e^{-\eta\hat\ell_{t,i}}$ (only the played arm changes) |
| **Key cancellation** | $\mathbb E[\sum_ip_{t,i}\hat\ell_{t,i}^2\mid p_t]=\sum_i\ell_{t,i}^2\le d$ |
| Hedge inequality (any non-negative $\hat\ell$) | $\sum\langle p_t,\hat\ell_t\rangle-\sum\langle q,\hat\ell_t\rangle\le\frac{\ln d}\eta+\frac\eta2\sum\langle p_t,\hat\ell_t^2\rangle$ |
| EXP3-IX estimate | $\hat\ell_{t,i}=\frac{\ell_{t,i}}{p_{t,i}+\gamma}\mathbf 1[I_t=i]\le1/\gamma$ |
| EXP3.P distribution | $p_{t,i}=(1-\gamma)\frac{w_{t,i}}{\sum_jw_{t,j}}+\frac\gamma d\ge\frac\gamma d$ |
| Policy class | $\pi:\mathcal F\to[d]$; $\lvert\Pi\rvert=d^K$ |
| CMAB regret | $\mathbb E\sum_t\ell_{t,I_t}-\min_\pi\sum_t\ell_{t,\pi(f_t)}$; $\ \min_\pi=\sum_f\min_j\sum_{t:f_t=f}\ell_{t,j}$ |
| Cauchy–Schwarz | $\sum_f\sqrt{T_f}\le\sqrt K\sqrt{\sum_fT_f}=\sqrt{KT}$ |
| Expert advice | $a_{t,l}\in\Delta_d$; expert loss $\langle a_{t,l},\ell_t\rangle$; $R_T=\mathbb E\sum\ell_{t,I_t}-\min_l\sum\langle a_{t,l},\ell_t\rangle$ |
| Naive BEA | $e_t\sim q_t$, $I_t\sim a_{t,e_t}$, $\hat y_{t,j}=\frac{\ell_{t,I_t}}{q_{t,j}}\mathbf 1[e_t=j]$ |
| Mixing BEA | $p_t=\sum_lq_{t,l}a_{t,l}$; $\hat y_{t,l}=\langle a_{t,l},\hat\ell_t\rangle=a_{t,l}(I_t)\frac{\ell_{t,I_t}}{p_{t,I_t}}$; $\mathbb E\hat y_{t,l}=\langle a_{t,l},\ell_t\rangle$ |
| Stochastic regret decomposition | $R_T=\sum_i\Delta_i\,\mathbb E[N_i(T)]$, $\ \Delta_i=\mu_i-\mu_{i^*}$ |
| Pure exploration | $\mathbb E[N_i]=T/d$; $R_T=\frac Td\sum_i\Delta_i$ |
| Greedy counter-example | $\Pr[\text{bad}]=0.4\times0.4=0.16$; $R_T\ge0.16\times0.2\times(T-2)$ |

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

---

## 9. Quick calculator (check your arithmetic)

Computes every tuned parameter and bound above from $(d,T,B,L,K,\text{experts},n)$ and also verifies numerically that each closed-form $\eta^*$ really minimises its bound. Requires `numpy` and `scipy`. Save as `regret_calculator.py`.

```python
"""Regret-bound calculator for the SDM course (weeks 1-8). Edit the parameters at the bottom and run."""
import numpy as np
from scipy.optimize import minimize_scalar

def bounds(d, T, B=1.0, L=1.0, K=1, n_experts=None, n=None):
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

# ---- edit these and run ----
print("\nBounds for d=20, T=5000, B=3, L=2, K=8 contexts, 50 experts, n=5 (assignment):")
for k, v in bounds(d=20, T=5000, B=3.0, L=2.0, K=8, n_experts=50, n=5).items():
    print(f"  {k:62s} {v:12.4f}")

```

**Example output**

```text
RWM    numeric argmin = 0.02448   closed form = 0.02448   min value = 244.77
Hedge  numeric argmin = 0.01154   closed form = 0.01154   min value = 519.25
OGD    numeric argmin = 0.01500   closed form = 0.01500   min value = 600.00
EXP3   numeric argmin = 0.00774   closed form = 0.00774   min value = 774.05

Bounds for d=20, T=5000, B=3, L=2, K=8 contexts, 50 experts, n=5 (assignment):
  Majority (guru exists): mistakes <= ceil(log2 d)                     5.0000
  RWM: eps* = sqrt(ln d / T)                                           0.0245
  RWM: E[R_T] <= 2 sqrt(T ln d)                                      244.7747
  Doubling trick: (4+2sqrt2) sqrt(T ln d)                            835.7130
  Hedge: eta* = (1/B) sqrt(2 ln d / T)                                 0.0115
  Hedge: R_T <= B sqrt(2 T ln d)                                     519.2455
  FTL, quadratic: R_T <= 4 L^2 (1 + ln T)                            152.2751
  FTRL-L2 / OGD: eta* = B / (L sqrt(2T))                               0.0150
  FTRL-L2 / OGD: R_T <= sqrt(2) B L sqrt(T)                          600.0000
  L2-FTRL on simplex (B=1, L=sqrt d): sqrt(2 d T)                    447.2136
  SGD: E f(xbar)-f* <= sqrt(2) B L / sqrt(T)                           0.1200
  EXP3: eta* = sqrt(2 ln d / (T d))                                    0.0077
  EXP3: R_T <= sqrt(2 T d ln d)                                      774.0455
  CMAB-EXP3: R_T <= sqrt(2 T K d ln d)                              2189.3313
  BEA mixing (EXP4-type) [my derivation]: sqrt(2 T d ln L)           884.5364
  BEA naive [my derivation]: sqrt(2 T L ln L)                       1398.5748
  Combinatorial Hedge (d = n!): B sqrt(2 T ln n!)                    656.4101
```

---
*End of formula sheet.*
