# Separating representation from learning

**Status · Working definitions and conditional diagnostics.** The open question is whether three slopes can be measured separately. A loss-versus-size curve gives one slope. It leaves multiple explanations compatible with the same data.

## Three quantities that are easy to conflate

Fix a population or an explicitly weighted finite corpus, a prediction loss, a nested model family $\mathcal F_d$, a capacity unit $d$, and the same target loss $\ell$ for every comparison. Use rank, width or parameter count consistently within a comparison. Fix how smaller models embed into larger ones.

- **Representation** $R(\ell)$ is the least $d$ for which some model in $\mathcal F_d$ attains loss at most $\ell$. This is an existence question.
- **Path capacity** $O_{\mathrm{path}}(\ell)$ is the least peak capacity of an admissible trajectory from the specified start to any model meeting the target. The geometric examples require continuous, nonincreasing loss. An empty feasible set has cost $+\infty$.
- **Training capacity** $O_{\mathcal{A}}(\ell)$ restricts the trajectories further or replaces them with a named algorithm, initialization law, budget and success probability. State whether uphill steps, restarts and access to teachers are allowed. Stochastic training need not be monotone, so its cost has no automatic ordering relative to the monotone-path cost.

Any successfully attained endpoint gives $R\le O$ in matched units. Write $B=O-R$ for the extra peak cost, $\kappa=O/R$ for its multiplier when $R>0$, and name the route defining $O$. In a return problem, additionally require a minimal-capacity terminal model. That restriction can raise the peak. The examples in *Rank barriers* impose it.

An overlarge starting model can account for part of $B$. A separate quantity is the **additional capacity above the start**, $O-\max(R,d_{\mathrm{start}})$. Comparing paths requires a fixed start or a stated rule for picking it.

## How to tell what the evidence says

At capacity $d$, let $L_d^*$ be the infimum over the whole class. A certified lower bound $L_{\mathrm{lb}}$ and any feasible witness of loss $L_{\mathrm{wit}}$ give

$$
L_{\mathrm{lb}}\le L_d^*\le L_{\mathrm{wit}},\qquad
[L_{\mathrm{trained}}-L_{\mathrm{wit}}]_+
\le L_{\mathrm{trained}}-L_d^*
\le L_{\mathrm{trained}}-L_{\mathrm{lb}}.
$$

The left inequality uses both feasibility of the trained model and existence of the witness. The right one needs a lower bound that covers the entire class.

| Observation under matched conditions | What follows | What remains open |
|---|---|---|
| A same-size witness meets the target and the training run misses it | The target fits. The run has a certified shortfall. | Whether all allowed training runs need more capacity |
| Every size-$d$ model has loss strictly above the target | At least $d+1$ units are needed for an integer, nested capacity family. | The least sufficient size |
| A successful wider route returns a small witness | An upper bound on peak cost and a separate upper bound on endpoint cost | Whether the extra dimensions were necessary |
| Several small-model optimizers or compressors fail | Those procedures failed under those budgets. | Any lower bound on representability |
| A geometric bottleneck forces every admissible path above $d$ | A lower bound for that start and path class | The cost of an optimizer allowed to increase loss |

A path barrier can be written as the infimum, over paths of peak size at most $d$ with the required endpoints, of $\max_{s\le t}[L(\gamma(t))-L(\gamma(s))]$. A positive infimum certifies an unavoidable increase. A zero infimum may describe arbitrarily small increases. It gives a monotone path only if attained. A sublevel-set path can still rise after an earlier drop.

## Measuring the three slopes on one scale

Choose observable scale $n$ and $k=\ln n$. One proposal takes $X_n$ to be the last $n$ tokens, nested in $X_{2n}$, and $Y$ the next token. Hold the prediction population and tokenization fixed. Use natural-log cross-entropy.

**Information available.** Define $H_n=H(Y\mid X_n)$ and

$$
G(n)=H_n-H_{2n}=I(Y;X_{2n}\mid X_n),\qquad
\widehat\lambda(n)=\log_2\!\frac{G(n)}{G(2n)}.
$$

For $H_n-H_\infty\sim Cn^{-\lambda}$ with $C,\lambda>0$, the difference is asymptotic to $C(1-2^{-\lambda})n^{-\lambda}$. The ratio cancels both the unknown floor and the amplitude. It needs three adjacent context scales. A fitted predictor with excess error $e_n$ instead yields $\widehat{G}(n)=G(n)+e_n-e_{2n}$. Width-dependent approximation and optimization errors can therefore contaminate an estimate of information. A known generator or a trustworthy entropy bound supplies a separate reference. A corpus of unique contexts can give spuriously small plug-in entropy.

**Capacity needed to represent.** For a fixed $\eta\in(0,1)$, one proposed reference loss is $\ell_n=H_n+\eta G(n)$, using only $X_n$. Let $R_n$ be the representation threshold at this loss. Compare oracle constructions to obstruction bounds and distinguish exact equality from tolerance. Estimate

$$
\widehat\rho(n)=\log_2\!\frac{R_{2n}}{R_n}.
$$

**Additional capacity needed to learn.** Under the same task, loss and success criterion, obtain a peak threshold $O_n$ for the specified path or procedure. Set $B_n=O_n-R_n$. For positive, resolved margins use

$$
\widehat\omega(n)=\log_2\!\frac{B_{2n}}{B_n}.
$$

If $B_n=0$, report zero overhead at that scale. A constant positive overhead has slope zero, a different statement. If uncertainty includes zero, the log slope may be unidentified. In particular, separate intervals imply the conservative bounds
$\max(0,O^-_n-R^+_n)\le B_n\le O^+_n-R^-_n$.
A ratio of trained model sizes estimates a slope for $O$, which can conceal a smaller slope for $B$. Finite data, optimization time and statistical success are other constraints that require their own conventions.

## A representation test with a calculable answer

Consider $m$ fixed contexts and a vocabulary of size $V$. Give each context a free hidden vector and use one shared, bias-free linear softmax readout of dimension $d$. For a strictly positive row-stochastic target $P$, set

$$
C=I_V-\mathbf{1}\mathbf{1}^\top/V,\qquad Z=(\log P)C .
$$

The logarithm is entrywise. Any logits producing $P$ differ from $\log P$ by row constants. If logits have form $HW^\top$, then $Z=HW^\top C$ has rank at most $d$. Conversely, factoring $Z$ produces the target. The exact minimal hidden dimension in this model is $\operatorname{rank} Z$. Free hidden vectors and a shared linear output are essential. How a network computes the rows of $H$ is a further problem.

For equal context weights let $T_d=m^{-1}\sum_{j>d}\sigma_j(Z)^2$. Truncating the singular value decomposition gives centered logits and average KL loss at most $T_d/4$. The log-sum-exp Hessian is a categorical covariance of operator norm at most $1/2$, and the Taylor remainder integrates a factor of $1/2$. For a matching lower bound, assume **both** target and candidate probabilities have a common positive floor $p_{\min}$. The interpolated softmax is a normalized geometric mixture. Its normalization is at most one by Hölder's inequality, so the floor persists. On centered directions $u$ the Hessian satisfies

$$
\operatorname{Var}_p(u)=\min_a\sum_jp_j(u_j-a)^2\ge p_{\min}\|u\|_2^2.
$$

Integrate and minimize squared error over rank-$d$ matrices to get average KL at least $p_{\min}T_d/2$ for those candidates. The upper construction need not satisfy a prescribed floor constraint. A floor shrinking with task size weakens the lower bound.

**Same entropy, different rank.** With even $V$ and $0<\beta<1$, let $P_{ij}=(1+\beta S_{ij})/V$ for balanced sign rows. All rows have the same entropy. Centered log probabilities are a nonzero scalar multiple of $S$. Repeating one balanced row gives rank one. Using the $V-1$ balanced rows of a normalized Hadamard matrix when $V$ is a power of two gives rank $V-1$ with the same number of contexts. Thus entropy alone cannot determine even this restricted representation cost.

**Boundary.** This test concerns a table of conditional distributions. Zeros, biases, tied embeddings, constrained hidden states, context frequencies and approximation tolerances change the problem. It gives no general parameter count for a transformer. The three proposed slopes have no measured values in this project.
