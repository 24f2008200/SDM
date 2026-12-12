# From Markov to Hoeffding

All four bounds come from one idea: **a tail probability is controlled by an expectation**. Each step below applies the previous one to a cleverly chosen transformation of the random variable.

---

## 1. Markov's inequality (the base case)

**Statement.** If $X \ge 0$ and $a > 0$, then

$$
\boxed{P(X \ge a) \le \frac{\mathbb{E}[X]}{a}}
$$

**Derivation.** Since $X \ge 0$, for every outcome

$$
a \cdot \mathbf{1}\{X \ge a\} \le X .
$$

(If $X \ge a$, the left side is $a \le X$. If $X < a$, the left side is $0 \le X$.) Taking expectations of both sides:

$$
a \, P(X \ge a) \le \mathbb{E}[X] \quad\Longrightarrow\quad P(X \ge a) \le \frac{\mathbb{E}[X]}{a}. \qquad\blacksquare
$$

**Intuition.** It uses only the mean, so it is weak (the decay is only $1/a$), but it needs almost no assumptions. Everything below makes it sharper by assuming more.

**Key trick.** Markov applies to *any* nonnegative quantity. If $\phi$ is nonnegative and increasing, then

$$
P(X \ge a) = P(\phi(X) \ge \phi(a)) \le \frac{\mathbb{E}[\phi(X)]}{\phi(a)}.
$$

Choosing $\phi$ well is the whole game.

---

## 2. Chebyshev's inequality (a bridge, $\phi(x)=x^2$)

Apply Markov to the nonnegative variable $(X-\mu)^2$ with threshold $k^2$, where $\mu = \mathbb{E}[X]$ and $\sigma^2 = \mathrm{Var}(X)$:

$$
P(|X-\mu| \ge k) = P\big((X-\mu)^2 \ge k^2\big) \le \frac{\mathbb{E}[(X-\mu)^2]}{k^2} = \boxed{\frac{\sigma^2}{k^2}}
$$

Using the variance gives a $1/k^2$ decay instead of $1/k$. Using **higher moments** would give faster decay still. The extreme version uses *all* moments at once through the exponential, which is Chernoff.

---

## 3. Chernoff bound ($\phi(x)=e^{\lambda x}$)

For any $\lambda > 0$, the map $x \mapsto e^{\lambda x}$ is positive and increasing. Applying Markov:

$$
P(X \ge a) = P\big(e^{\lambda X} \ge e^{\lambda a}\big) \le \frac{\mathbb{E}[e^{\lambda X}]}{e^{\lambda a}} = e^{-\lambda a}\, M_X(\lambda),
$$

where $M_X(\lambda) = \mathbb{E}[e^{\lambda X}]$ is the moment generating function (MGF). This holds for every $\lambda>0$, so we take the tightest one:

$$
\boxed{P(X \ge a) \le \inf_{\lambda > 0} \; e^{-\lambda a}\, \mathbb{E}\!\left[e^{\lambda X}\right]}
$$

**Why it is powerful for sums.** If $S_n = \sum_{i=1}^n X_i$ with $X_i$ **independent**, the MGF factorizes:

$$
\mathbb{E}\big[e^{\lambda S_n}\big] = \prod_{i=1}^n \mathbb{E}\big[e^{\lambda X_i}\big].
$$

So the bound becomes $e^{-\lambda a}\prod_i M_{X_i}(\lambda)$, and the problem reduces to bounding each single MGF.

### Worked example: Bernoulli sums

Let $X_i \sim \text{Bernoulli}(p_i)$ be independent, $S=\sum X_i$, $\mu=\mathbb{E}[S]=\sum p_i$. Then

$$
\mathbb{E}[e^{\lambda X_i}] = 1 + p_i(e^\lambda - 1) \le \exp\!\big(p_i(e^\lambda-1)\big) \quad (\text{using } 1+x\le e^x),
$$

so $\mathbb{E}[e^{\lambda S}] \le \exp\!\big(\mu(e^\lambda-1)\big)$. For $a=(1+\delta)\mu$:

$$
P(S \ge (1+\delta)\mu) \le \exp\!\big(\mu(e^\lambda - 1) - \lambda(1+\delta)\mu\big).
$$

Minimizing over $\lambda$ gives $\lambda = \ln(1+\delta)$, hence

$$
\boxed{P\big(S \ge (1+\delta)\mu\big) \le \left(\frac{e^{\delta}}{(1+\delta)^{1+\delta}}\right)^{\mu}}
$$

This is the classic multiplicative Chernoff bound, with *exponentially* small tails in $\mu$.

---

## 4. Hoeffding's inequality (Chernoff for bounded variables)

Chernoff needs a bound on the MGF. If the only thing we know is that each $X_i \in [a_i, b_i]$, **Hoeffding's lemma** supplies it.

### Hoeffding's lemma

If $\mathbb{E}[X]=0$ and $X \in [a,b]$ almost surely, then for all $\lambda \in \mathbb{R}$

$$
\mathbb{E}\big[e^{\lambda X}\big] \le \exp\!\left(\frac{\lambda^2 (b-a)^2}{8}\right).
$$

**Proof.**

*Step 1: convexity.* Since $x\mapsto e^{\lambda x}$ is convex, on $[a,b]$ it lies below its chord:

$$
e^{\lambda x} \le \frac{b-x}{b-a}\,e^{\lambda a} + \frac{x-a}{b-a}\,e^{\lambda b}.
$$

*Step 2: take expectations*, using $\mathbb{E}[X]=0$:

$$
\mathbb{E}[e^{\lambda X}] \le \frac{b}{b-a}e^{\lambda a} - \frac{a}{b-a}e^{\lambda b}.
$$

*Step 3: reparametrize.* Let $p = \frac{-a}{b-a}\in[0,1]$ (note $a\le 0\le b$ since the mean is $0$) and $h=\lambda(b-a)$. Then $\lambda a = -ph$ and the right side equals

$$
e^{-ph}\big(1-p+pe^{h}\big) = e^{\varphi(h)}, \qquad \varphi(h) := -ph + \ln\!\big(1-p+pe^h\big).
$$

*Step 4: Taylor expand $\varphi$.* We have $\varphi(0)=0$ and

$$
\varphi'(h) = -p + \frac{pe^h}{1-p+pe^h}, \qquad \varphi'(0)=0,
$$

$$
\varphi''(h) = q(1-q), \quad \text{where } q=\frac{pe^h}{1-p+pe^h}\in[0,1].
$$

Since $q(1-q)\le \tfrac14$ for all $q$, Taylor's theorem gives, for some $\xi$ between $0$ and $h$,

$$
\varphi(h) = \underbrace{\varphi(0)}_{0} + \underbrace{\varphi'(0)}_{0}h + \tfrac12\varphi''(\xi)h^2 \le \frac{h^2}{8} = \frac{\lambda^2(b-a)^2}{8}. \qquad\blacksquare
$$

### The inequality

Let $X_1,\dots,X_n$ be independent with $X_i\in[a_i,b_i]$, and $S_n=\sum X_i$. For $t>0$:

$$
\boxed{P\big(S_n - \mathbb{E}[S_n] \ge t\big) \le \exp\!\left(-\frac{2t^2}{\sum_{i=1}^n (b_i-a_i)^2}\right)}
$$

**Derivation.** Write $D=\sum_i (b_i-a_i)^2$. Apply Chernoff to the centered sum (each $X_i-\mathbb{E}X_i$ has mean $0$ and range of width $b_i-a_i$), then the lemma to each factor:

$$
P(S_n-\mathbb{E}S_n \ge t) \le e^{-\lambda t}\prod_{i=1}^n \mathbb{E}\big[e^{\lambda(X_i-\mathbb{E}X_i)}\big] \le \exp\!\left(-\lambda t + \frac{\lambda^2 D}{8}\right).
$$

The exponent is a quadratic in $\lambda$, minimized at $\lambda^\ast = \dfrac{4t}{D}$:

$$
-\frac{4t^2}{D} + \frac{16t^2}{8D} = -\frac{2t^2}{D}. \qquad\blacksquare
$$

### Common form (sample mean)

If all $X_i\in[a,b]$ are i.i.d. with mean $\mu$, and $\bar X=\frac1n S_n$, then taking $t=n\varepsilon$ and $D=n(b-a)^2$:

$$
P(\bar X - \mu \ge \varepsilon) \le \exp\!\left(-\frac{2n\varepsilon^2}{(b-a)^2}\right), \qquad
P(|\bar X-\mu|\ge\varepsilon) \le 2\exp\!\left(-\frac{2n\varepsilon^2}{(b-a)^2}\right).
$$

The two-sided version follows by applying the one-sided bound to $-X_i$ as well and using the union bound. Solving for $n$ gives a sample-size guarantee: $n \ge \dfrac{(b-a)^2}{2\varepsilon^2}\ln\dfrac{2}{\delta}$ ensures error $\le\varepsilon$ with probability $\ge 1-\delta$.

---

## The dependency chain

| Bound | Choice of $\phi$ | Extra assumption | Tail decay |
|---|---|---|---|
| **Markov** | $\phi(x)=x$ | $X\ge 0$ | $\sim 1/a$ |
| **Chebyshev** | $\phi(x)=(x-\mu)^2$ | finite variance | $\sim 1/k^2$ |
| **Chernoff** | $\phi(x)=e^{\lambda x}$ | MGF exists (independence for sums) | exponential |
| **Hoeffding** | Chernoff + Hoeffding's lemma | independent, bounded | $e^{-2t^2/D}$ (sub-Gaussian) |

Each bound is Markov applied to a better-chosen function, and each extra assumption buys a faster-decaying tail.
