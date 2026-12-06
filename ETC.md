# Explore-then-Commit (ETC) and Pure Exploitation: Regret Bounds

Notation: loss convention (smaller mean is better). Arm 1 is optimal, $\Delta = \mu_2 - \mu_1 > 0$, horizon $T$.

---

## 1. Upper bound for Explore-then-Commit

### Setup

- Two arms, gap $\Delta$, losses 1-sub-Gaussian (e.g. bounded in $[0,1]$).
- Play each arm $m$ times, so $T_0 = 2m$.
- Commit to the arm with the smaller empirical mean for the remaining $T - 2m$ rounds.

### Derivation

**Step 1: exploration cost.** The sub-optimal arm is played $m$ times:

$$
\text{Regret}_{\text{explore}} = m\Delta .
$$

**Step 2: probability of committing to the wrong arm.** The algorithm errs when $\hat\mu_2 \le \hat\mu_1$:

$$
P(\text{wrong}) = P\big((\hat\mu_2 - \mu_2) - (\hat\mu_1 - \mu_1) \le -\Delta\big).
$$

The difference of the two centered empirical means is sub-Gaussian with variance proxy $2/m$. By the Hoeffding / sub-Gaussian tail bound:

$$
P(\text{wrong}) \le \exp\!\left(-\frac{\Delta^2}{2\cdot(2/m)}\right) = \exp\!\left(-\frac{m\Delta^2}{4}\right).
$$

**Step 3: commit cost.** If wrong, each of at most $T$ remaining rounds costs $\Delta$:

$$
\text{Regret}_{\text{commit}} \le T\Delta \, \exp\!\left(-\frac{m\Delta^2}{4}\right).
$$

**Step 4: combine.**

$$
\boxed{R_T \le m\Delta + T\Delta\, e^{-m\Delta^2/4}}
$$

### $d$ arms

$$
R_T \le m\sum_{i}\Delta_i + T\sum_{i:\Delta_i>0}\Delta_i\, e^{-m\Delta_i^2/4}.
$$

### Optimizing $m$ (known $\Delta$)

Set the derivative of the bound with respect to $m$ to zero:

$$
\Delta - T\Delta\cdot\frac{\Delta^2}{4}e^{-m\Delta^2/4} = 0
\;\Rightarrow\;
e^{-m\Delta^2/4} = \frac{4}{T\Delta^2}
\;\Rightarrow\;
m^* = \frac{4}{\Delta^2}\ln\!\left(\frac{T\Delta^2}{4}\right).
$$

Substituting back, the exploration term is $\frac{4}{\Delta}\ln\!\left(\frac{T\Delta^2}{4}\right)$ and the commit term is $\frac{4}{\Delta}$, so

$$
\boxed{R_T \le \frac{4}{\Delta}\left(1 + \ln\!\left(\frac{T\Delta^2}{4}\right)\right)}
$$

This is logarithmic in $T$, but requires knowing $\Delta$.

### Unknown gap

Choosing $m \approx T^{2/3}$ gives the gap-independent bound

$$
R_T = O\!\left(T^{2/3}\right)
$$

(up to log factors and constants depending on the number of arms $d$).

---

## 2. Lower bound for Pure Exploitation

Pure exploitation plays each arm once, then commits to the arm with the smaller observed loss (ties go to Arm 1). The idea is that with positive probability it commits to the wrong arm and never recovers.

### Derivation (Bernoulli losses)

**Step 1: bad event.** Let $E = \{\text{Arm 1 shows loss } 1,\ \text{Arm 2 shows loss } 0\}$. By independence:

$$
P(E) = \mu_1(1-\mu_2).
$$

**Step 2: behavior under $E$.** Arm 2 has the smaller observed loss, so the algorithm commits to Arm 2 (sub-optimal) for the remaining $T-2$ rounds, each costing $\Delta$.

**Step 3: restrict the expectation to $E$.** Every outcome contributes non-negative regret, so dropping the other events only decreases the expectation:

$$
\boxed{R_T \ge P(E)\,(T-2)\,\Delta = \mu_1(1-\mu_2)\,(T-2)\,(\mu_2-\mu_1)}
$$

### Worked example

$\mu_1 = 0.25$, $\mu_2 = 0.65$, $T = 52$:

$$
R_T \ge 0.25 \times 0.35 \times 50 \times 0.4 = 0.0875 \times 20 = 1.75 .
$$

Since the bound grows linearly in $T$, pure exploitation has linear worst-case regret.

---

## 3. General lower bound (any algorithm)

For any consistent algorithm, the Lai–Robbins bound states

$$
R_T = \Omega\!\left(\sum_{i:\Delta_i>0}\frac{\ln T}{\Delta_i}\right)
$$

(up to a KL-divergence constant), so ETC's $\ln T$ dependence is the correct order.

---

## 4. Summary table

| Strategy | Regret | Notes |
|---|---|---|
| Pure exploration | $\frac{T}{d}\sum_i \Delta_i$ | linear in $T$ |
| Pure exploitation | $\ge \mu_1(1-\mu_2)(T-2)\Delta$ | linear in $T$ |
| ETC (tuned, known $\Delta$) | $\le \frac{4}{\Delta}\left(1+\ln\frac{T\Delta^2}{4}\right)$ | logarithmic |
| ETC (unknown $\Delta$) | $O(T^{2/3})$ | gap-independent |
| Any consistent algorithm | $\Omega\!\left(\sum_i \frac{\ln T}{\Delta_i}\right)$ | Lai–Robbins |
