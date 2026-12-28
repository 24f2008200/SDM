
The learning rate η in EXP3 must be set approximately $\sqrt{d}$ times smaller than in Hedge to control the higher variance introduced by the importance-weighted loss estimator $\hat{\ell}_{t,i} = \frac{\ell_{t,i}}{p_{t,i}} \mathbb{I}(i_t = i)$.
In full-information settings (Hedge), the learner observes all losses directly, meaning the second moment is bounded by a constant. In the bandit setting (EXP3), dividing by $p_{t,i}$ scales up the variance by a factor of d, requiring a smaller step size to prevent the exponential weights from destabilizing.

Mathematical Breakdown of the Regret Bound

1. The Second-Moment Term in Regret Analysis
In both Hedge and EXP3, applying the standard potential function (or mirror descent) analysis yields a regret upper bound of the form:
$\mathbb{E}[\text{Regret}_{T}]\le \frac{\ln d}{\eta }+\frac{\eta }{2}\sum _{t=1}^{T}\mathbb{E}\left[\sum _{i=1}^{d}p_{t,i}\^{\ell }_{t,i}^{2}\right]$
2. Evaluating the Variance Term: Hedge vs. EXP3
	• In Hedge (Full Information): We know the exact loss $\ell_{t,i} \in [0, 1]$ for every arm. Because $\sum_{i=1}^d p_{t,i} = 1$, the second-moment sum at each round is bounded by a constant:
$\sum _{i=1}^{d}p_{t,i}\ell _{t,i}^{2}\le \sum _{i=1}^{d}p_{t,i}(1)^{2}=1$
	• In EXP3 (Bandit Feedback): We substitute the importance-weighted estimator $\hat{\ell}_{t,i} = \frac{\ell_{t,i}}{p_{t,i}} \mathbb{I}(i_t = i)$ and take the expectation over the random draw $i_t \sim p_t$:
$\mathbb{E}_{i_{t}\sim p_{t}}\left[\sum _{i=1}^{d}p_{t,i}\^{\ell }_{t,i}^{2}\right]=\sum _{i=1}^{d}p_{t,i}\left(p_{t,i}\cdot \left(\frac{\ell _{t,i}}{p_{t,i}}\right)^{2}+(1-p_{t,i})\cdot 0\right)=\sum _{i=1}^{d}\ell _{t,i}^{2}\le d$
Dividing by $p_{t,i}$ cancels one $p_{t,i}$ factor inside the squared term, leaving a sum over all d arms instead of a probability-weighted average. This inflates the variance penalty by a factor of d.
3. Solving for the Optimal Learning Rate η
Plugging these per-round bounds back into the regret expression and balancing the two terms ($\frac{\ln d}{\eta} = \frac{\eta}{2} \cdot \text{variance}$):
	• Hedge:
$\text{Regret}_{T}\le \frac{\ln d}{\eta }+\frac{\eta T}{2}\implies \eta _{\text{Hedge}}=\sqrt{\frac{2\ln d}{T}}$
	• EXP3:
$\mathbb{E}[\text{Regret}_{T}]\le \frac{\ln d}{\eta }+\frac{\eta dT}{2}\implies \eta _{\text{EXP3}}=\sqrt{\frac{2\ln d}{dT}}=\frac{\eta _{\text{Hedge}}}{\sqrt{d}}$

Intuitive Summary

• Hedge: Updates are smooth and exact, so you can safely take steps of size $\mathcal{O}\left(\sqrt{\frac{\ln d}{T}}\right)$.
• EXP3: When an arm with a small probability $p_{t,i}$ is pulled and incurs a loss, $\hat{\ell}_{t,i} = \ell_{t,i}/p_{t,i}$ creates a massive spike in its estimated loss. Shrinking η by $\frac{1}{\sqrt{d}}$ dampens these noisy spikes so the algorithm doesn't prematurely abandon good arms based on high-variance estimates.
If you're preparing for an exam or working through proofs, would you like to walk through:
• The potential function proof deriving the $\frac{\eta}{2} \sum p_{t,i}\hat{\ell}_{t,i}^2$ term
• How EXP3.P modifies the estimator to get high-probability (rather than expected) regret bounds
