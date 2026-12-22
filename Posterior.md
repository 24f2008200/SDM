The key idea is that **every new observation updates our belief about&#x20;**\\(\theta\\). We start with a prior belief, incorporate the new evidence, and obtain a posterior belief.

In this case, the beauty is that the posterior remains Normal after every observation. We only need to update two numbers: the mean and variance.

## **1. Start with our prior belief**

We are given:

$$ \theta\sim N(0,1) $$

This means:

- Prior mean = 0
- Prior variance = 1
- Prior precision = \\(1/1=1\\)

**What does this mean intuitively?**

Before seeing any observations, our best estimate of \\(\theta\\) is 0, with uncertainty represented by variance 1.

## **2. Understand the observation model**

Each reward follows:

$$ X_j\mid\theta\sim N(\theta,1) $$

This tells us that each observation is centred around the unknown \\(\theta\\), with variance 1.

For example, if the true \\(\theta\\) were 3, observations would fluctuate around 3.

Each observation provides additional information about \\(\theta\\).

## **3. How does the update happen?**

Suppose our current belief is:

$$ \theta\sim N(\mu_n,\sigma_n^2) $$

We receive a new observation \\(x\_{n+1}\\).

The updated posterior is:

$$ \boxed{ \sigma\_{n+1}^2= \frac{1}{\frac{1}{\sigma_n^2}+1} } $$

$$ \boxed{ \mu\_{n+1}= \sigma\_{n+1}^2 \left( \frac{\mu_n}{\sigma_n^2}+x\_{n+1} \right) } $$

Let's understand these two equations.

### **A. Variance update**

Notice:

$$ \underbrace{\frac{1}{\sigma_n^2}}\_{\text{Existing precision}} + \underbrace{1}\_{\text{New observation precision}} $$

Precision is the inverse of variance.

Every new observation adds information (precision).

Consequently, posterior variance decreases.

### **B. Mean update**

The new mean is a weighted average of:

- Our previous mean.
- The new observation.

The weights are their respective precisions.

This is important: **more reliable information gets more weight.**

## **4. Apply it to our observations**

Initially:

$$ \mu_0=0,\quad \sigma_0^2=1 $$

**After observing X₁ = 2**

Variance:

$$ \sigma_1^2=\frac{1}{1+1}=\frac12 $$

Mean:

$$ \mu_1=\frac12(0+2)=1 $$

Our posterior is:

$$ \theta\mid X_1\sim N(1,1/2) $$

**After observing X₂ = 4**

Existing precision is now 2, not 1.

Variance:

$$ \sigma_2^2=\frac{1}{2+1}=\frac13 $$

Mean:

$$ \mu_2=\frac13(2\times1+4) =2 $$

Our new posterior is:

$$ \boxed{\theta\mid X_1,X_2\sim N(2,1/3)} $$

## **5. See the evolution**

| Stage    | New observation | Posterior mean | Posterior variance |
| -------- | --------------- | -------------- | ------------------ |
| Prior    | —               | 0              | 1                  |
| Update 1 | 2               | 1              | 0.5                |
| Update 2 | 4               | 2              | 0.333              |

## **6. The connection to Lin-UCB**

This updating mechanism is central to Bayesian linear regression and Lin-UCB.

In the simple case here, we are estimating one unknown scalar, \\(\theta\\).

In disjoint Lin-UCB, we estimate a parameter vector:

$$ \theta\in\mathbb R^d $$

Instead of a scalar precision, we maintain a **precision matrix**.

The conceptual correspondence is:

| Scalar Gaussian model      | Linear Gaussian model               |
| -------------------------- | ----------------------------------- |
| Mean \\(\mu\\)             | Parameter estimate \\(\hat\theta\\) |
| Variance \\(\sigma^2\\)    | Covariance matrix                   |
| Precision \\(1/\sigma^2\\) | Inverse covariance                  |
| New observation            | New feature/reward pair             |

The fundamental principle remains the same:

**Each observation adds information, updates our estimate, and reduces uncertainty.**

That reduction in uncertainty is particularly important in Lin-UCB: it helps determine how much exploration bonus should be given to an arm.

One important distinction: in Lin-UCB, uncertainty is not necessarily reduced equally in every direction. Observations provide information about the parameter directions represented by their feature vectors.
