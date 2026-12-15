The reason deep learning gives up convexity is that **we are no longer merely learning the weights of a model with fixed features. We are also learning the features themselves.**

That is the crucial distinction.

Let's derive this step by step, connecting it to linear algebra and optimization.

## **1. Start with a model that has fixed features**

Suppose we want to predict house prices.

We have three input features:

- \$x_1\$: area
- \$x_2\$: number of bedrooms
- \$x_3\$: age of the house

We construct a feature vector:

\$$ \phi(x)= \begin{bmatrix} x_1\\\x_2\\\x_3 \end{bmatrix} \$$

Our prediction is:

\$$ y=\phi(x)^T w \$$

where

\$$ w= \begin{bmatrix} w_1\\\w_2\\\w_3 \end{bmatrix} \$$

Suppose we use squared error:

\$$ L(w)=\sum\_{i=1}^{N} (y_i-\phi(x_i)^Tw)^2 \$$

Here, the features are fixed. Only \$w\$ is unknown.

This is ordinary linear regression.

The loss function is quadratic in \$w\$, and its Hessian is:

\$$ \nabla^2 L(w)=2\Phi^T\Phi \$$

Since \$\Phi^T\Phi\$ is positive semidefinite, the loss is convex.

**Important:** There may be multiple solutions if the matrix is rank deficient, but every local minimum is also a global minimum.

## **2. Now suppose we want the machine to learn the features**

What if area, bedrooms and age are not sufficient?

Perhaps the model needs to discover more useful features, such as:

- Is the house in a desirable neighbourhood?
- Is the layout attractive?
- Is it close to public transport?
- Does it have good resale potential?

We don't want to specify all these features ourselves.

We want the machine to discover them from the data.

This is where the deep learning formulation comes in:

\$$ \boxed{y=f(x;\theta,w)=\phi(x;\theta)^T w} \$$

There are now two sets of parameters.

| Parameter    | Responsibility                                             |
| ------------ | ---------------------------------------------------------- |
| \$\theta\$ | Learns the feature representation \$\phi(x;\theta)\$     |
| \$w\$      | Learns how to combine those features to predict the output |

Think of it as two learning problems:

1. Discover what information is useful.
2. Discover how to use that information.

The catch is that these two problems are coupled.

## **3. Where exactly does convexity disappear?**

Let's consider a ridiculously simple example.

Suppose our feature extractor is:

\$$ \phi(x;\theta)=\theta x \$$

Our prediction becomes:

\$$ \hat y=w\theta x \$$

For simplicity, let \$x=1\$ and the correct answer be \$y=1\$.

Then:

\$$ \hat y=w\theta \$$

Our squared error is:

\$$ \boxed{L(w,\theta)=(1-w\theta)^2} \$$

Now notice what happened.

Earlier, our loss was quadratic in \$w\$.

But now the prediction contains the product \$w\theta\$.

The loss is no longer a quadratic function of the parameters jointly.

Let's actually examine its Hessian.

First derivatives:

\$$ \frac{\partial L}{\partial w} =-2\theta(1-w\theta) \$$

\$$ \frac{\partial L}{\partial\theta} =-2w(1-w\theta) \$$

Second derivatives:

\$$ \frac{\partial^2 L}{\partial w^2}=2\theta^2 \$$

\$$ \frac{\partial^2 L}{\partial\theta^2}=2w^2 \$$

\$$ \frac{\partial^2 L}{\partial w\partial\theta} =-2+4w\theta \$$

Therefore:

\$$ H= \begin{bmatrix} 2\theta^2 & -2+4w\theta\\\ -2+4w\theta & 2w^2 \end{bmatrix} \$$

Now evaluate the Hessian at \$w=0,\theta=0\$:

\$$ H= \begin{bmatrix} 0&-2\\\ -2&0 \end{bmatrix} \$$

Its eigenvalues are:

\$$ \lambda_1=2,\qquad \lambda_2=-2 \$$

One eigenvalue is positive and the other negative.

Not positive semidefinite

Therefore, the loss is not jointly convex in \$w\$ and \$\theta\$.

We have found the precise mathematical reason!

## **4. But here is a subtle observation**

Suppose we fix \$\theta\$.

Then:

\$$ L(w)=(1-\theta w)^2 \$$

This is convex in \$w\$.

Similarly, if we fix \$w\$:

\$$ L(\theta)=(1-w\theta)^2 \$$

This is convex in \$\theta\$.

Yet when we optimize both together, the problem is non-convex.

This is an important distinction:

**A function can be convex in each parameter separately but not convex in all parameters jointly.**

This is called separate (or block-wise) convexity, and it does not guarantee joint convexity.

## **5. How does this extend to a deep neural network?**

Consider a simple neural network:

<img width="764" height="486" alt="image" src="https://github.com/user-attachments/assets/5059de25-288b-4b70-b8c8-d73a9c35e8be" />


[Math behind Artificial Neural Networks | by Sai | Analytics Vidhya | Medium](https://images.openai.com/static-rsc-4/JOvhZGFNAEi76jv7IHnhBUXNd_Xi7FjjV-LwLm_spmO-TTNOjZZy7lu48vf5tsQLZZAu1no5njfdm8X2-6Xb31K-bC8yn2YGSgIbZNkuStUEBnO2JjwsC5Jd-JBW6amg1nTURg4c0J3IMkdn_dDkzkVc58L1B1M8tvzff9u_pPU?purpose=inline)

[medium.com](https://medium.com/analytics-vidhya/math-behind-artificial-neural-networks-42f260fc1b25?utm_source=chatgpt.com)

The hidden layer calculates:

\$$ h_1=\sigma(W_1x+b_1) \$$

The next layer calculates:

\$$ h_2=\sigma(W_2h_1+b_2) \$$

Finally:

\$$ \hat y=W_3h_2+b_3 \$$

Here:

- \$W_1,b_1\$ learn the first representation.
- \$W_2,b_2\$ learn a more abstract representation.
- \$W_3,b_3\$ produce the final prediction.

All these parameters are learned together through backpropagation.

The output depends on nested compositions of functions and products of parameters.

Consequently, the training loss is generally non-convex.

There can be:

- Local minima.
- Saddle points.
- Flat regions.
- Many different parameter configurations giving similar predictions.

Yet gradient-based optimization often works remarkably well in practice.

## **6. Why would we willingly give up convexity?**

This is the real trade-off the author is highlighting.

Consider these two approaches:

| Fixed features                 | Learned features                     |
| ------------------------------ | ------------------------------------ |
| We decide what features matter | Machine discovers useful features    |
| Simpler optimization           | Non-convex optimization              |
| Limited representation         | Rich, adaptable representation       |
| Often needs domain expertise   | Can learn complex patterns from data |

Imagine face recognition.

With a traditional approach, we might manually specify:

- Distance between eyes.
- Width of the nose.
- Shape of the jaw.
- Position of the mouth.

With deep learning, the network can learn useful representations directly from images.

The representation can be much richer than the features we might have thought of ourselves.

We sacrifice the mathematical convenience of convex optimization to gain the ability to learn powerful representations.

## **7. One final connection to your earlier question about manifolds**

There is an interesting connection here.

Remember our discussion about the manifold hypothesis?

Real-world data may occupy a much smaller, structured region within a very high-dimensional input space.

A deep network learns transformations of the input:

\$$ x \longrightarrow \phi(x;\theta) \longrightarrow \hat y \$$

It attempts to construct a representation in which the task becomes easier.

For example, images of cats and dogs may be difficult to separate using raw pixel values.

But after several learned transformations, their representations may become easier to distinguish.

In other words, the network is learning a useful representation of the data, not merely a decision boundary in the original input space.

**The big idea to take away:**

- Fixed features + learned weights → convex optimization for squared-error linear regression.
- Learned features + learned weights → generally non-convex optimization.
- The benefit is that the machine discovers the features instead of requiring us to engineer them.

One particularly beautiful way to remember this:

> In traditional machine learning, we tell the machine what to look at and ask it to learn what to predict.
>
> In deep learning, we also ask the machine to discover what it should look at.

That additional freedom is what makes deep learning powerful — and mathematically more difficult.
