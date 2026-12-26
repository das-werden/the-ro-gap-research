# What the RO gap could explain about scaling

**Status · Conditional arguments and alternative explanations.** The question is when extra dimensions contribute to the observed loss exponent. A nonzero gap at one size does not determine how the gap scales.

## Two inverse curves

For excess loss $E=L-L_\infty$, use $R(\epsilon)$ and $O(\epsilon)$ for minimum capacity at target $E\le\epsilon$ under representation and a specified learning rule. Here the argument is excess loss, so the corresponding absolute target is $L_\infty+\epsilon$. Suppose, in a shared asymptotic regime,

$$
R(\epsilon)\sim A\epsilon^{-1/\alpha_r},\qquad
\kappa(\epsilon)=O(\epsilon)/R(\epsilon)\sim B_0\epsilon^{-\delta}.
$$

Then multiplication followed by inversion gives

$$
\frac{1}{\alpha_o}=\frac{1}{\alpha_r}+\delta.
$$

A bounded multiplier can change the level of the curve while leaving the power exponent unchanged, if the exponents exist. If $1\le\kappa\le K$, monotonicity of the inverse curves yields $E_r(N)\le E_o(N)\le E_r(N/K)$ up to capacity rounding. For a regular power curve $E_r(N)\sim cN^{-\alpha_r}$, the asymptotic upper bound on the fraction $(E_o-E_r)/E_o$ is $1-K^{-\alpha_r}$. This fraction uses **excess** loss. The bound requires a uniform multiplier over the relevant targets. A single construction with peak rank at most twice the endpoint rank cannot supply it for a general model family.

## Three rates on a common difficulty scale

Let $k$ order progressively finer prediction tasks. Use $I(k)$ for the residual predictable loss beyond the learned scale, $R(k)$ for the permanent capacity required at that scale, and $B(k)=O(k)-R(k)$ for overhead. Suppose

$$
I(k)\asymp e^{-\lambda k},\qquad
R(k)\asymp e^{\rho k},\qquad
B(k)\asymp e^{\omega k}.
$$

The notation $\asymp$ allows constant factors. For $\lambda>0$, a positive growth rate and additive costs in the same units, $O(k)=R(k)+B(k)$ grows as $e^{\max(\rho,\omega)k}$. If the largest affordable $k$ controls excess loss, eliminating it gives

$$
E(N)\asymp N^{-\alpha},\qquad
\alpha=\frac{\lambda}{\max(\rho,\omega)}.
$$

The envelope is an assumption. Irregular mixtures of skills, multiple routes to the same targets, changes of architecture, context costs, finite sample sizes and training time can break it. An identically zero overhead drops out entirely. If other resources such as time have an exponential rate, they enter only after the budget rule converts them into comparable constraints.

| Regime | Implication inside this model | What a size curve misses |
|---|---|---|
| $\omega<\rho$ | $B/R$ goes to zero. | Potentially large finite-scale costs |
| $\omega=\rho$ | A comparable overhead affects constants. | Whether attaining a fixed target costs twice as much |
| $\omega>\rho$ | Peak cost sets the exponent. | Whether better learning could change that rate |

A rescaling $k'=ck$ changes all three rates together. Fix a physical or operational scale before estimating any rate. With $k=\ln n$, adjacent doubling ratios give the slopes in the identification note. The entropy difference $G(n)$ is a proxy for $I(k)$ only under a justified tail model.

## Why a fitted exponent cannot identify the cause

These illustrative cases motivated the [synthetic construction](09-synthetic-languages.md), which realizes all four in score-rank units. No parameters were fitted to training data.

| Case | $\lambda$ | $\rho$ | $\omega$ | Predicted $\alpha$ |
|---|---:|---:|---:|---:|
| A · bounded positive overhead | 0.30 | 1 | 0 | 0.30 |
| B · comparable overhead | 0.30 | 1 | 1 | 0.30 |
| C · faster peak growth | 0.30 | 1 | 2 | 0.15 |
| D · faster representation growth | 0.30 | 2 | 1 | 0.15 |

**C and D have the same slope and different bottlenecks.** A and B can also share a slope with very different cost ratios. Observing scale-dependent difficulties in learning does not establish which regime generated a measured curve.

## An independent-skills illustration

Take skills $j=1,2,\ldots$ with gain $1/[j(j+1)]$ each and one permanent slot per learned skill. Assume that learning skill $j$ in isolation uses peak $d_j\ge1$ slots, including the slot it retains, with $d_j$ nondecreasing. Learned skills must be kept. Assume no overlap, sharing, prerequisites or horizon limit. The first $m$ skills leave telescoping residual $1/(m+1)$. They have both highest gains and smallest individual peak costs.

Learn the hardest first. Swapping two adjacent tasks to put the larger peak first never increases the maximum of their peaks plus the number of already occupied slots. Repeating gives

$$
R(m)=m,\qquad O(m)=\max_{1\le j\le m}\{d_j+m-j\}.
$$

- If $d_j=j$, then $O(m)=m$. Large temporary demand for an isolated skill can disappear in the aggregate peak.
- If $d_j=j^2$, then $O(m)=m^2$, so the excess loss has order $N^{-1/2}$ under that rule.
- If $d_j=2^j$, then the excess loss has order $1/\log N$ for these gains.

The gain schedule matters just as much as the peak schedule. Exponentially small residual gains and exponentially growing costs in the same difficulty variable can combine into a power of size. A continuing power law does not rule out exponentially hard individual tasks. An inability to find a smaller equivalent model does not certify that none exists.

## The unresolved link

A convincing explanation needs an independently defined level of information, an endpoint obstruction or witness, and a learning obstruction or witness at matching loss. The [first construction](09-synthetic-languages.md) now gives these ingredients in a fixed-feature model. A [sparse variant](10-bounded-features.md) obtains the same transition with bounded norms. The extension to learned features, actual optimizers and observed LLM scaling remains open.
