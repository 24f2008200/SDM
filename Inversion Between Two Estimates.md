# Probability of Order Inversion Between Two Estimates

## 0. Problem

Two unknown parameters $m_1 < m_2$ in $[0,1]$, with gap $\Delta = m_2 - m_1 > 0$.
From $n$ measurements each, we form estimates $\hat m_1, \hat m_2$.
Goal: derive $P(\hat m_2 < \hat m_1)$.

## 1. Reduce to one random variable

Define the estimation difference

$$
D = \hat m_2 - \hat m_1 .
$$

The inversion event is $\{\hat m_2 < \hat m_1\} = \{D < 0\}$, so

$$
p_{\text{inv}} = P(D<0).
$$

Everything now depends only on the distribution of $D$, specifically on its mean and spread relative to $\Delta$.

## 2. Exact expression (independent estimators)

Let $\hat m_1,\hat m_2$ be independent with densities $f_1, f_2$ and CDFs $F_1, F_2$.
Condition on $\hat m_1 = x$ and integrate:

$$
P(\hat m_2 < \hat m_1)
= \int P(\hat m_2 < x \mid \hat m_1 = x)\, f_1(x)\,dx
= \int F_2(x)\, f_1(x)\,dx .
$$

For discrete estimators, replace the integral by $\sum_x F_2(x^-)\,P(\hat m_1 = x)$.
This is exact for any model. The remaining sections get closed forms.

## 3. Moments of the estimators

Assume each $\hat m_k$ is the sample mean of $n$ i.i.d. observations $X_{k,i}$ with
$\mathbb E[X_k] = m_k$ and $\operatorname{Var}(X_k) = v_k$:

$$
\hat m_k = \frac1n\sum_{i=1}^n X_{k,i}.
$$

**Unbiasedness** (linearity of expectation):

$$
\mathbb E[\hat m_k] = \frac1n\sum_{i=1}^n \mathbb E[X_{k,i}] = m_k .
$$

**Variance** (independence across $i$):
$$
\operatorname{Var}(\hat m_k) = \frac1{n^2}\sum_{i=1}^n \operatorname{Var}(X_{k,i}) = \frac{v_k}{n}.
$$

**Mean and variance of $D$:**

$$
\mathbb E[D] = m_2 - m_1 = \Delta,
$$

$$
\operatorname{Var}(D) = \operatorname{Var}(\hat m_2) + \operatorname{Var}(\hat m_1) - 2\operatorname{Cov}(\hat m_1,\hat m_2).
$$

For independent samples the covariance is $0$:

$$
\sigma_D^2 = \frac{v_1 + v_2}{n}.
$$

(For paired measurements with correlation $\rho$: $\sigma_D^2 = \frac{v_1+v_2-2\rho\sqrt{v_1v_2}}{n}$.)

**Bernoulli model** (the natural choice when $m_k\in[0,1]$): $X_k\sim\text{Bernoulli}(m_k)$ gives $v_k = m_k(1-m_k)$.

## 4. Gaussian approximation (CLT)

By the Central Limit Theorem, $\hat m_k$ is approximately normal for large $n$, and a difference of independent normals is normal:

$$
D \approx \mathcal N(\Delta,\ \sigma_D^2).
$$

Standardize. Let $Z = \dfrac{D-\Delta}{\sigma_D}\sim\mathcal N(0,1)$. Then

$$
P(D<0) = P\!\left(Z < -\frac{\Delta}{\sigma_D}\right) = \Phi\!\left(-\frac{\Delta}{\sigma_D}\right).
$$

Substituting $\sigma_D$:

$$
\boxed{\,p_{\text{inv}} \approx \Phi\!\left(-\frac{(m_2-m_1)\sqrt n}{\sqrt{v_1+v_2}}\right)\,}
$$

Bernoulli case: $v_1+v_2 = m_1(1-m_1)+m_2(1-m_2)$.

**Interpretation.** The inversion probability depends only on the signal-to-noise ratio

$$
\mathrm{SNR} = \frac{\Delta}{\sigma_D} = \frac{\Delta\sqrt n}{\sqrt{v_1+v_2}},
$$

and decreases as $\Phi(-\mathrm{SNR})$. Doubling $n$ multiplies SNR by $\sqrt2$.

## 5. Distribution-free bound (Chernoff, then Hoeffding)

**Chernoff step.** For any $t>0$, Markov's inequality applied to $e^{-tD}$ gives

$$
P(D\le 0) = P\big(e^{-tD}\ge 1\big) \le \mathbb E\big[e^{-tD}\big].
$$

Write $nD = \sum_{i=1}^n (X_{2,i} - X_{1,i})$. Writing $Y_i = X_{2,i}-X_{1,i}$ with mean $\Delta$, independence factorizes the MGF:

$$
\mathbb E\big[e^{-tD}\big] = \prod_{i=1}^n \mathbb E\big[e^{-(t/n)Y_i}\big].
$$

**Hoeffding's lemma.** If $Y\in[a,b]$ a.s., then $\mathbb E[e^{s(Y-\mathbb E Y)}] \le e^{s^2(b-a)^2/8}$.
Here $X_{k}\in[0,1]$ so $Y_i\in[-1,1]$, an interval of length $2$, hence

$$
\mathbb E\big[e^{-(t/n)Y_i}\big] \le \exp\!\left(-\frac{t\Delta}{n} + \frac{t^2}{2n^2}\right).
$$

Multiplying $n$ factors:

$$
P(D\le0) \le \exp\!\left(-t\Delta + \frac{t^2}{2n}\right).
$$

**Optimize over $t$.** The exponent is minimized at $t^\* = n\Delta$, giving

$$
\boxed{\,P(D\le 0)\le e^{-n\Delta^2/2}\,}
$$

Setting the bound equal to a target $\delta$ gives a guaranteed sample size:

$$
n \ge \frac{2\ln(1/\delta)}{\Delta^2}.
$$

## 6. Sample size from the Gaussian approximation

Require $\Phi(-\mathrm{SNR})\le\delta$, i.e. $\mathrm{SNR}\ge z_\delta := \Phi^{-1}(1-\delta)$:

$$
\frac{\Delta\sqrt n}{\sqrt{v_1+v_2}} \ge z_\delta
\quad\Longrightarrow\quad
n \ge z_\delta^2\,\frac{v_1+v_2}{\Delta^2}.
$$

## 7. General estimators (beyond sample means)

For any asymptotically normal estimator, $\sqrt n(\hat m_k - m_k)\to\mathcal N(0, v_k)$, the same derivation holds with $v_k$ the asymptotic variance. For a regular MLE, $v_k = 1/I(m_k)$ where $I$ is the Fisher information per observation (for Bernoulli, $I(m)=1/(m(1-m))$, recovering $v_k=m_k(1-m_k)$).

## Summary

| Step | Result |
|---|---|
| Event | $\{\hat m_2<\hat m_1\}=\{D<0\}$ |
| Exact | $\int F_2(x)f_1(x)\,dx$ |
| Moments | $\mathbb E D=\Delta,\ \sigma_D^2=(v_1+v_2)/n$ |
| CLT | $p_{\text{inv}}\approx\Phi(-\Delta\sqrt n/\sqrt{v_1+v_2})$ |
| Bound | $p_{\text{inv}}\le e^{-n\Delta^2/2}$ |
