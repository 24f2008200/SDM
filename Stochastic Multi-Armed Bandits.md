# Stochastic Multi-Armed Bandits: Explore-Then-Commit and Regret Bounds

## 1. Problem setup

We have $d$ arms (or alternatives). Each arm produces a random loss.

Let

$$
L_{t,i}
$$

denote the loss obtained when arm $i$ is played at round $t$.

### Stochastic assumption

Each arm has a fixed probability distribution, with mean:

$$
\mathbb E[L_{t,i}]=\mu_i
$$

Observations from each arm are independent and identically distributed (i.i.d.).

The means are unknown.

Our objective is to identify the arm with the minimum expected loss.

Define the optimal arm:

$$
i^{\ast}=\arg\min_{i\in\{1,\ldots,d\}}\mu_i
$$

and its expected loss:

$$
\mu^{\ast}=\mu_{i^{\ast}}
$$

For every suboptimal arm $i$, define its suboptimality gap:

$$
\boxed{\Delta_i=\mu_i-\mu^{\ast}>0}
$$

The smallest gap is:

$$
\boxed{\Delta=\min_{i\ne i^{\ast}}\Delta_i}
$$

This is the gap between the best and second-best arms.

---

## 2. Regret in stochastic bandits

Suppose an algorithm runs for $T$ rounds.

Let $N_T(i)$ denote the number of times arm $i$ is selected.

The expected cumulative regret is:

$$
R_T=\sum_{i=1}^{d}\Delta_i\mathbb E[N_T(i)]
$$

Since the optimal arm has zero gap, it contributes nothing.

Therefore:

$$
\boxed{
R_T=\sum_{i\ne i^{\ast}}\Delta_i\mathbb E[N_T(i)]
}
$$

**Interpretation:**

Regret depends on two quantities:

1. How suboptimal an arm is: $\Delta_i$.
2. How many times the algorithm selects it: $\mathbb E[N_T(i)]$.

We cannot control the actual gaps between arms. We can, however, design an algorithm to reduce the number of times suboptimal arms are selected.

This is the fundamental idea behind stochastic bandit algorithms.

---

## 3. Explore-Then-Commit (ETC) algorithm

The algorithm has two phases.

### Phase 1: Exploration

Allocate $T_0$ rounds for exploration.

Play each of the $d$ arms exactly

$$
m=\frac{T_0}{d}
$$

times.

For each arm, calculate its empirical mean:

$$
\hat\mu_{i}=
\frac{1}{m}\sum_{j=1}^{m}L_{i,j}
$$

### Phase 2: Selection and commitment

Select the arm with the smallest empirical mean:

$$
\boxed{
\hat i=\arg\min_i\hat\mu_{i}
}
$$

Play this selected arm for the remaining:

$$
T-T_0
$$

rounds.

The challenge is that the empirically best arm need not be the truly best arm.

We must therefore calculate the probability of selecting a suboptimal arm.

---

## 4. The central question: Probability of selecting a wrong arm

Consider a particular suboptimal arm $i$.

We want to bound:

$$
P(\hat i=i)
$$

If arm $i$ is selected, its empirical mean must be smaller than that of the optimal arm.

Therefore:

$$
\{\hat i=i\}
\subseteq
\{\hat\mu_{i}\leq\hat\mu_{i^{\ast}}\}
$$

Consequently:

$$
\boxed{
P(\hat i=i)
\leq
P(\hat\mu_{i}\leq\hat\mu_{i^{\ast}})
}
\tag{1}
$$

Notice the important distinction:

The event on the right does not guarantee that arm $i$ will be selected. Another arm may have an even smaller empirical mean.

But selecting arm $i$ necessarily implies that its empirical mean is no greater than the optimal arm's empirical mean.

Thus, we have replaced a difficult event with a larger, easier-to-analyse event.

This is an application of event inclusion:

$$
A\subseteq B
\implies P(A)\leq P(B)
$$

### Why is this transformation useful?

Both empirical means are random variables.

It is difficult to directly analyse the probability that one random variable is smaller than another.

Instead, we want to express the event in terms of deviations from fixed quantities (their true means).

This is the clever step in the professor's derivation.

---

## 5. The midpoint argument: The most important step

Recall:

$$
\mu_i=\mu^{\ast}+\Delta_i
$$

We are interested in the event:

$$
A=\{\hat\mu_{i}\leq\hat\mu^{\ast}\}
$$

Now introduce another event:

$$
B=
\left\{
\hat\mu_{i}\leq\mu_i-\frac{\Delta_i}{2}
\right\}
$$

$$
B=
\left\{
\hat\mu_{i}\leq\mu_i-\frac{\Delta_i}{2}
\right\}
\cup
\left\{
\hat\mu^*\geq\mu^*+\frac{\Delta_i}{2}
\right\}
$$

In words, event $B$ says that at least one of two things has happened:

1. The suboptimal arm has been underestimated by at least half its gap.
2. The optimal arm has been overestimated by at least half the gap.

### Why does A imply B?

We claim:

$$
\boxed{A\subseteq B}
$$

Let us prove it using the contrapositive.

Suppose $B$ does not happen.

Then neither of the two deviations has occurred:

$$
\hat\mu_{i}>\mu_i-\frac{\Delta_i}{2}
$$

and

$$
\hat\mu^{\ast}<\mu^{\ast}+\frac{\Delta_i}{2}
$$

Adding the inequalities:

$$
\hat\mu_{i}+\hat\mu^{\ast}>\mu_i+\mu^{\ast}-\frac{\Delta_i}{2}
$$

More directly, using the two individual inequalities:

$$
\hat\mu_{i}>\mu_i-\frac{\Delta_i}{2}
$$

$$
\hat\mu^{\ast}
<
\mu^{\ast}+\frac{\Delta_i}{2}
$$

Since $\mu_i=\mu^{\ast}+\Delta_i$,

$$
\hat\mu_{i}
>
\mu^{\ast}+\frac{\Delta_i}{2}
>
\hat\mu^{\ast}
$$

Therefore:

$$
\hat\mu_{i}>\hat\mu^{\ast}
$$

which means event $A$ cannot happen.

Thus:

$$
A\subseteq B
$$

and hence:

$$
P(A)\leq P(B)
$$

### Applying the union bound

Since $B$ is the union of two events:

$$
P(B)\leq P(E_1)+P(E_2)
$$

Therefore:

$$
\boxed{
P(\hat\mu_{i}\leq\hat\mu^{\ast})
\leq
P\left(
\hat\mu_{i}-\mu_i\leq-\frac{\Delta_i}{2}
\right)
+
P\left(
\hat\mu^{\ast}-\mu^{\ast}\geq\frac{\Delta_i}{2}
\right)
}
\tag{2}
$$

This is the crucial transformation.

We have converted a comparison between two random variables into two individual deviation probabilities.

**Intuition:** If two true means are separated by a distance $\Delta_i$, their empirical ordering can reverse only if at least one empirical mean crosses the midpoint between the two true means.

---

## 6. Apply Hoeffding's inequality

Now comes the concentration inequality.

### Assumption

The professor assumes that all losses are bounded:

$$
0\leq L_{i,j}\leq 1
$$

The observations are independent and identically distributed.

For $m$ independent observations of a random variable with mean $\mu$, Hoeffding's inequality states:

$$
P(\hat\mu-\mu\geq\epsilon)
\leq e^{-2m\epsilon^2}
$$

Similarly:

$$
P(\hat\mu-\mu\leq-\epsilon)
\leq e^{-2m\epsilon^2}
$$

These are one-sided concentration bounds.

### Apply it to the first event

We have:

$$
P\left(
\hat\mu_{i}-\mu_i\leq-\frac{\Delta_i}{2}
\right)
$$

Set:

$$
\epsilon=\frac{\Delta_i}{2}
$$

Then:

$$
\begin{aligned}
P\left(
\hat\mu_{i}-\mu_i\leq-\frac{\Delta_i}{2}
\right)
&\leq
e^{-2m(\Delta_i/2)^2}\\
&=
e^{-m\Delta_i^2/2}
\end{aligned}
$$

### Apply it to the second event

Similarly:

$$
P\left(
\hat\mu^{\ast}-\mu^{\ast}\geq\frac{\Delta_i}{2}
\right)
\leq
e^{-m\Delta_i^2/2}
$$

### Combine the two bounds

Substituting into equation (2):

$$
P(\hat\mu_{i}\leq\hat\mu^{\ast})
\leq
e^{-m\Delta_i^2/2}
+
e^{-m\Delta_i^2/2}
$$

Therefore:

$$
\boxed{
P(\hat i=i)
\leq
2e^{-m\Delta_i^2/2}
}
$$

Since:

$$
m=\frac{T_0}{d}
$$

we obtain the professor's first important result:

$$
\boxed{
P(\hat i=i)
\leq
2\exp\left(
-\frac{T_0\Delta_i^2}{2d}
\right)
}
\tag{3}
$$

This is the probability that a particular suboptimal arm is selected.

### Important interpretation

The probability decreases exponentially as the exploration budget increases.

It also decreases faster when the suboptimality gap is larger.

- Large gap: easy to distinguish the arms.
- Small gap: difficult to distinguish the arms.
- More exploration: more reliable empirical estimates.

---

## 7. Probability of selecting ANY suboptimal arm

We have bounded the probability of selecting a particular suboptimal arm.

Now we want the probability that the algorithm selects any wrong arm.

The events corresponding to different selected arms are mutually exclusive.

Therefore:

$$
P(\hat i\ne i^{\ast})
=
\sum_{i\ne i^{\ast}}P(\hat i=i)
$$

Using equation (3):

$$
P(\hat i\ne i^{\ast})
\leq
2\sum_{i\ne i^{\ast}}
\exp\left(
-\frac{T_0\Delta_i^2}{2d}
\right)
$$

Since:

$$
\Delta_i\geq\Delta
$$

we have:

$$
\exp\left(-\frac{T_0\Delta_i^2}{2d}\right)
\leq
\exp\left(-\frac{T_0\Delta^2}{2d}\right)
$$

There are $d-1$ suboptimal arms.

Hence:

$$
P(\hat i\ne i^{\ast})
\leq
2(d-1)
\exp\left(-\frac{T_0\Delta^2}{2d}\right)
$$

Using $d-1\leq d$, we get the simpler bound:

$$
\boxed{
P(\hat i\ne i^{\ast})
\leq
2d\exp\left(
-\frac{T_0\Delta^2}{2d}
\right)
}
\tag{4}
$$

This is a bound on the probability that the exploration phase identifies the wrong arm.

---

## 8. Deriving the regret bound for Explore-Then-Commit

We now use the probability bound to calculate expected regret.

Recall:

$$
R_T=
\sum_{i\ne i^{\ast}}
\Delta_i\mathbb E[N_T(i)]
$$

For a suboptimal arm $i$, the number of times it is played consists of:

1. Exploration: exactly $T_0/d$ times.
2. Exploitation: $T-T_0$ times if it is selected.

Therefore:

$$
\mathbb E[N_T(i)]
=
\frac{T_0}{d}
+
(T-T_0)P(\hat i=i)
$$

Substituting:

$$
R_T=
\sum_{i\ne i^{\ast}}
\Delta_i
\left[
\frac{T_0}{d}
+
(T-T_0)P(\hat i=i)
\right]
$$

Expanding:

$$
R_T=
\frac{T_0}{d}\sum_{i\ne i^{\ast}}\Delta_i
+
(T-T_0)\sum_{i\ne i^{\ast}}
\Delta_iP(\hat i=i)
$$

Using equation (3):

$$
\begin{aligned}
R_T
\leq {}&
\frac{T_0}{d}\sum_{i\ne i^{\ast}}\Delta_i\\
&+
2(T-T_0)\sum_{i\ne i^{\ast}}
\Delta_i
e^{-T_0\Delta_i^2/(2d)}
\end{aligned}
$$

Now use the following simplifications.

Since losses are bounded between zero and one:

$$
0<\Delta_i\leq 1
$$

Therefore:

$$
\sum_{i\ne i^{\ast}}\Delta_i\leq d
$$

Also, since $\Delta_i\geq\Delta$:

$$
e^{-T_0\Delta_i^2/(2d)}
\leq
e^{-T_0\Delta^2/(2d)}
$$

And:

$$
T-T_0\leq T
$$

Consequently:

$$
R_T
\leq
T_0+
2Td\exp\left(-\frac{T_0\Delta^2}{2d}\right)
$$

We have obtained:

$$
\boxed{
R_T(T_0)
\leq
T_0+
2Td e^{-T_0\Delta^2/(2d)}
}
\tag{5}
$$

This is the regret upper bound before choosing the optimal exploration budget.

Notice the trade-off:

- Increasing $T_0$ increases the exploration regret.
- Increasing $T_0$ decreases the probability of selecting the wrong arm, reducing exploitation regret.

We must balance these two terms.

---

## 9. Finding the optimal exploration budget

We now minimize the upper bound:

$$
g(T_0)=
T_0+2Td e^{-T_0\Delta^2/(2d)}
$$

Differentiate with respect to $T_0$:

$$
g'(T_0)
=
1-
T\Delta^2e^{-T_0\Delta^2/(2d)}
$$

Set the derivative to zero:

$$
1-
T\Delta^2e^{-T_0\Delta^2/(2d)}
=0
$$

Rearranging:

$$
e^{-T_0\Delta^2/(2d)}
=
\frac{1}{T\Delta^2}
$$

Taking logarithms:

$$
-\frac{T_0\Delta^2}{2d}
=
-\ln(T\Delta^2)
$$

Therefore:

$$
\boxed{
T_0^{\ast}=
\frac{2d}{\Delta^2}
\ln(T\Delta^2)
}
\tag{6}
$$

This is the optimal exploration budget for the displayed upper bound, provided $T\Delta^2>1$.

In practice, the budget must also satisfy the horizon constraints and the requirement that each arm receives an integer number of samples.

### Substitute the optimal budget

Recall:

$$
R_T(T_0)
\leq
T_0+2Td e^{-T_0\Delta^2/(2d)}
$$

At the optimum:

$$
e^{-T_0^{\ast}\Delta^2/(2d)}
=
\frac{1}{T\Delta^2}
$$

Therefore:

$$
R_T
\leq
\frac{2d}{\Delta^2}\ln(T\Delta^2)
+
2Td\frac{1}{T\Delta^2}
$$

Simplifying:

$$
\boxed{
R_T
\leq
\frac{2d}{\Delta^2}
\left[1+\ln(T\Delta^2)\right]
}
\tag{7}
$$

Thus, for a fixed positive gap:

$$
\boxed{
R_T=O\left(\frac{d\ln T}{\Delta^2}\right)
}
$$

This is a logarithmic, gap-dependent regret bound.

### What does this tell us?

The regret grows only logarithmically with the number of rounds.

The number of arms increases the regret linearly.

The square of the inverse minimum gap determines how difficult the problem is.

If the best and second-best arms are very close, we need substantially more exploration.

---

## 10. Why is this called a gap-dependent bound?

Recall:

$$
\Delta=\min_{i\ne i^{\ast}}(\mu_i-\mu^{\ast})
$$

The optimal exploration budget depends on $\Delta$:

$$
T_0^{\ast}=
\frac{2d}{\Delta^2}\ln(T\Delta^2)
$$

But the algorithm does not know the true means. Therefore, it generally does not know $\Delta$ either.

This creates a practical difficulty.

We have derived a good theoretical bound, but setting the exploration budget requires knowledge of the minimum gap.

This is why the professor calls it a **gap-dependent regret bound**.

The next question is:

Can we design an algorithm with a meaningful regret bound without knowing the gap?

That motivates gap-independent analysis and more sophisticated bandit algorithms.

---

# PART II — CONNECTION WITH THE BOILER PRESSURE PROBLEM

## 11. The common mathematical structure

Consider our original boiler problem.

We have ten transducers measuring pressure at ten locations.

Let the true pressures be:

$$
p_1,p_2,\ldots,p_{10}
$$

We want to identify the location with the maximum actual pressure.

Define:

$$
k=\arg\max_i p_i
$$

Each transducer takes $n$ repeated measurements.

The empirical pressure estimate is:

$$
\hat p_i=
\frac{1}{n}\sum_{j=1}^{n}X_{ij}
$$

Our selection rule must be:

$$
\hat k=\arg\max_i\hat p_i
$$

The objective is to bound:

$$
P(\hat k\ne k)
$$

### Translate the bandit notation

| Bandit problem | Boiler problem |
|---|---|
| Arm | Boiler location |
| Loss | Negative pressure |
| Mean loss $\mu_i$ | Negative true pressure $-p_i$ |
| Optimal arm | Maximum-pressure location |
| Empirical mean loss | Negative empirical pressure |
| Number of arms $d$ | Number of transducers (10) |
| Exploration samples $m$ | Repeated measurements $n$ |
| Suboptimality gap $\Delta_i$ | Pressure difference $p_k-p_i$ |

The minimum-loss bandit problem becomes a maximum-pressure identification problem by defining:

$$
\mu_i=-p_i
$$

The suboptimality gap becomes:

$$
\Delta_i=\mu_i-\mu_k
=p_k-p_i
$$

Thus, the mathematical structure is identical.

**Important:** If we literally select the minimum estimated pressure, as in the original description, we are solving the opposite problem. To identify maximum pressure, we must select the maximum estimate, or equivalently the minimum negative-pressure estimate.

---

## 12. Gaussian measurement errors: An exact pairwise result

Suppose the repeated measurements have independent normal errors:

$$
\hat p_i\sim
N\left(p_i,\frac{\sigma_i^2}{n}\right)
$$

For a suboptimal location $i$, define:

$$
\Delta_i=p_k-p_i>0
$$

A wrong selection of location $i$ implies:

$$
\hat p_i\geq\hat p_k
$$

Therefore:

$$
P(\hat k=i)
\leq
P(\hat p_i\geq\hat p_k)
$$

Since the estimates are independent:

$$
\hat p_k-\hat p_i
\sim
N\left(
\Delta_i,
\frac{\sigma_k^2+\sigma_i^2}{n}
\right)
$$

Hence:

$$
\boxed{
P(\hat k=i)
\leq
\Phi\left(
-\frac{\sqrt n\Delta_i}
{\sqrt{\sigma_k^2+\sigma_i^2}}
\right)
}
$$

Here, $\Phi$ is the standard normal CDF.

Applying the union bound over all nine competing locations:

$$
\boxed{
P(\hat k\ne k)
\leq
\sum_{i\ne k}
\Phi\left(
-\frac{\sqrt n\Delta_i}
{\sqrt{\sigma_k^2+\sigma_i^2}}
\right)
}
$$

This is a Gaussian-specific bound.

It exploits the known normal distributions and their variances.

---

## 13. Using the professor's Hoeffding approach for the boiler

Suppose, instead, that the pressure measurements have been normalized to a known bounded range:

$$
0\leq X_{ij}\leq 1
$$

and are independent and identically distributed for each location.

Define the pressure gap:

$$
\Delta_i=p_k-p_i
$$

The midpoint argument works exactly as before, with the inequalities reversed because we are maximizing rather than minimizing.

For each competing location:

$$
P(\hat p_i\geq\hat p_k)
\leq
P\left(
\hat p_i-p_i\geq\frac{\Delta_i}{2}
\right)
+
P\left(
\hat p_k-p_k\leq-\frac{\Delta_i}{2}
\right)
$$

By Hoeffding's inequality:

$$
P(\hat p_i\geq\hat p_k)
\leq
2e^{-n\Delta_i^2/2}
$$

Let:

$$
\Delta=\min_{i\ne k}\Delta_i
$$

Using the union bound over nine competitors:

$$
\boxed{
P(\hat k\ne k)
\leq
2(10-1)e^{-n\Delta^2/2}
}
$$

Or, more loosely:

$$
\boxed{
P(\hat k\ne k)
\leq
20e^{-n\Delta^2/2}
}
$$

This is the direct counterpart of the professor's bandit bound.

For a measurement range of width $B$, rather than one, the corresponding expression is:

$$
\boxed{
P(\hat k\ne k)
\leq
2(10-1)
\exp\left(
-\frac{n\Delta^2}{2B^2}
\right)
}
$$

This requires bounded independent measurements, not Gaussianity.

---

# PART III — EXAM REVISION

## 14. The complete logical chain to remember

The professor's derivation follows this sequence:

1. Define the suboptimality gap:

   $$
   \Delta_i=\mu_i-\mu^{\ast}
   $$

2. If a suboptimal arm is selected, its empirical mean must be smaller than the optimal arm's empirical mean:

   $$
   P(\hat i=i)
   \leq P(\hat\mu_{i}\leq\hat\mu^{\ast})
   $$

3. Introduce the midpoint between the two true means.

4. Show that the empirical ordering can reverse only if at least one estimate deviates from its true mean by at least half the gap.

5. Apply the union bound:

   $$
   P(A\cup B)\leq P(A)+P(B)
   $$

6. Apply Hoeffding's inequality to each deviation.

7. Obtain the individual-arm selection bound:

   $$
   P(\hat i=i)
   \leq
   2e^{-T_0\Delta_i^2/(2d)}
   $$

8. Use the union bound over all suboptimal arms:

   $$
   P(\hat i\ne i^{\ast})
   \leq
   2d e^{-T_0\Delta^2/(2d)}
   $$

9. Substitute the selection probability into expected regret.

10. Minimize the regret upper bound with respect to $T_0$.

11. Obtain the logarithmic regret bound:

   $$
   R_T=O\left(\frac{d\ln T}{\Delta^2}\right)
   $$

## 15. Important formulas at a glance

| Concept | Formula |
|---|---|
| Suboptimality gap | $\Delta_i=\mu_i-\mu^{\ast}$ |
| Minimum gap | $\Delta=\min_{i\ne i^{\ast}}\Delta_i$ |
| Event inclusion | $P(\hat i=i)\leq P(\hat\mu_{i}\leq\hat\mu^{\ast})$ |
| Individual selection probability | $2e^{-T_0\Delta_i^2/(2d)}$ |
| Probability of any wrong selection | $2d e^{-T_0\Delta^2/(2d)}$ |
| Regret before optimization | $T_0+2Td e^{-T_0\Delta^2/(2d)}$ |
| Optimal exploration budget | $\frac{2d}{\Delta^2}\ln(T\Delta^2)$ |
| Final regret bound | $\frac{2d}{\Delta^2}[1+\ln(T\Delta^2)]$ |

## 16. Common examination pitfalls

**1. Why can we replace the probability of selecting a particular wrong arm by a pairwise comparison?**

Because selecting that arm implies that its empirical mean is at least as good as the optimal arm's empirical mean. The converse need not be true.

**2. Why divide the gap by two?**

Because the midpoint divides the separation between the two true means equally. If neither empirical mean crosses the midpoint, their ordering cannot reverse.

**3. Why do we need the union bound?**

Because either of the two estimates can deviate sufficiently to reverse their empirical ordering. We then also use a union bound across competing arms.

**4. Why is Hoeffding applicable?**

Because the losses are assumed independent and bounded in $[0,1]$. Normality is not required.

**5. Why does the regret depend on $1/\Delta^2$?**

Because the probability of a mistaken selection decreases exponentially in the number of samples multiplied by the square of the gap.

**6. Why is the bound called gap-dependent?**

Because choosing the optimal exploration budget requires knowing the minimum gap $\Delta$.

**7. Is the probability bound the same as the regret bound?**

No. The probability bound measures the chance of selecting a wrong arm. The regret bound also accounts for the cost of exploration and the cost of committing to a wrong arm.

---

## 17. Final conceptual takeaway

The most important insight is not Hoeffding's inequality itself.

It is the transformation:

$$
\boxed{
\text{Wrong selection}
\Longrightarrow
\text{Large deviation from a true mean}
}
$$

Once we make this transformation, concentration inequalities become available.

This is a powerful general technique in statistics, machine learning, experimental design, and decision theory.

It is also precisely what connects the professor's stochastic bandit analysis to our original boiler problem of identifying the maximum-pressure location.
