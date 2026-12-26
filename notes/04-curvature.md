# What curvature can certify in advance

**Status · Conditional derivation for a frozen head.** The proposed bounds concern the two-coordinate exchange in the single-head note. All sums over keys are restricted to a fixed, finite mask. Weights are nonnegative. A certificate may be inconclusive even when the swap works.

## A covariance that can be controlled

Let $u_{ij}=(x_i^\top P x_j,x_i^\top Q x_j)^\top$ be the score features. In this note $d,h$ are directions in the two-dimensional slice. Define $\operatorname{osc}(f)=\max f-\min f$ over the designated index and

$$
R_i(d)=\operatorname{osc}_j(u_{ij}^\top d),\qquad
K_i(\theta)=\operatorname{Cov}_{p_i(\theta)}(u_{ij}).
$$

Exponential tilting changes each probability by a factor between $e^{-R_i(d)}$ and $e^{R_i(d)}$. Express the variance of every projected score as a minimum over offsets. Multiplying the squared deviations by the probability bounds and minimizing gives

$$
e^{-R_i(d)}K_i(\theta)\preceq K_i(\theta+d)
\preceq e^{R_i(d)}K_i(\theta).
$$

These covariance comparisons apply directly to attention matching. For a downstream loss define $\widetilde{u}=u-E_pu$ and $J_i=\operatorname{Cov}_{p_i}(v,u)$. The exact Hessian contribution before weighting is

$$
H_i=J_i^\top \nabla^2\ell_i(y_i)J_i+
E_{p_i}\!\left[\langle\nabla\ell_i(y_i),v_j-y_i\rangle
\widetilde{u}\widetilde{u}^\top\right].
$$

The second term comes from differentiating the mixture twice. It explains why a convex loss in $y_i$ does not suffice for convexity in $\theta$.

## A bound for next-token cross-entropy

Assume affine vocabulary logits $l_i=Wy_i+b_i$ with frozen $W,b_i$ and a fixed target distribution. Set

$$
S_i=\max_{j,k}\operatorname{osc}_{\mathrm{vocab}}\!\big(W(v_j-v_k)\big),\qquad
C_i=\frac{7S_i}{4}+\frac{3S_i^2}{16}+\frac{S_i^3}{64}.
$$

The proposed bound is

$$
|D^3F(\theta)[d,h,h]|
\le\sum_i w_i C_i R_i(d)\operatorname{Var}_{p_i}(u^\top h).
$$

**Derivation.** Suppress $i$, let $X=h^\top\widetilde{u}$, $Z=d^\top\widetilde{u}$, $\sigma^2=E X^2$, $R=\operatorname{osc}Z$, and $L_j=Wv_j+b_i$. Derivatives of the mixture in one direction use $\partial_h p_j=p_j X_j$. Thus $l_h=E[(L_j-l)X]$, $l_{hh}=E[(L_j-l)X^2]$, and $l_{hd}=E[(L_j-l)XZ]$. Differentiating the centered expression gives

$$
l_{hhd}=E[(L_j-l)X^2 Z]-l_d E X^2-2l_h E[XZ].
$$

For any two vocabulary coordinates the difference of their key logits has range at most $S$. Apply the range bound on variance, Cauchy–Schwarz and $|Z|\le R$. The vocabulary oscillations of $l_h,l_d,l_{hh},l_{hd}$ are bounded by $S\sigma/2, SR/4, S\sigma^2, SR\sigma/2$ respectively. The last display then gives $(1+1/4+1/2)SR\sigma^2$ for $l_{hhd}$.

The first differential of cross-entropy in logit space is a difference of expectations. The second and third are a covariance and a third centered moment under the output softmax. Their absolute values are bounded by the product of input oscillations times $1,1/4,1/4$ respectively. For the third, bound one centered term by its range and the other two by their standard deviations. The chain rule uses $l_{hhd}$, the two pairings of $l_{hd}$ with $l_h$, the pairing of $l_{hh}$ with $l_d$, and the triple $l_h,l_h,l_d$. Substitution gives the stated $C_i$.

## A local enclosure for the stationary point

Assume $H_0\succ0$ and use the local norm $\|v\|_0^2=v^\top H_0v$. Put

$$
\chi_i=\max_{j,k}\|u_{ij}-u_{ik}\|_{H_0^{-1}},\qquad
K=\tfrac14\sum_i w_i C_i\chi_i^3 .
$$

Since $R_i(d)\le\chi_i\|d\|_0$ and variance is at most a quarter of squared range, the third derivative controls the Hessian difference in the whitened coordinates by $K$ times distance. This $K$ is a local-metric bound, distinct from the generic Euclidean constant. Define

$$
\lambda_N=g\sqrt{(H_0^{-1})_{22}},\qquad
\eta_N=K\lambda_N,\qquad
r_c=\frac{2\lambda_N}{1+\sqrt{1-2\eta_N}}.
$$

If $\eta_N<1/2$ and the assumptions hold throughout the closed ball of radius $r_c$, then $r_c=\lambda_N+Kr_c^2/2$ and $Kr_c<1$. The fixed-Hessian map $\theta\mapsto\theta-H_0^{-1}\nabla F(\theta)$ maps the ball into itself by Taylor's formula. Its derivative norm is at most $Kr_c$. Contraction gives a unique stationary point **in that ball**. Its distance from the one-step Newton prediction is bounded by $r_c-\lambda_N$. Consequently,

$$
|I-\widehat{I}|\le (r_c-\lambda_N)\sqrt{(H_0^{-1})_{11}} .
$$

An interval missing $a$ rules out $\alpha_*=0$ for that specific stationary point. An interval containing $a$ cannot establish exact equality. The symbol $\lambda_N$ here is a Newton decrement, unrelated to the information exponent.

## A proposed endpoint and a whole-path test

Take $\Delta=(-a,b)$ with $b>0$ and $\phi(t)=F(\theta_0+t\Delta)$. Let $p_i^t$ denote the attention distribution there and $R_i=R_i(\Delta)$. The log-normalizer of the exponential tilt has second derivative equal to the variance of the tilted score. Integrating by parts gives

$$
\int_0^1 t\operatorname{Var}_{p_i^t}(u^\top\Delta)\,dt
=\operatorname{KL}(p_i^1\Vert p_i^0)\le R_i^2/8 .
$$

Here the KL direction matters. A sufficient condition for the whole straight exchange to be nonincreasing is

$$
\phi'(1)\le0,\qquad
gb\ \ge\ \sum_i w_i C_i R_i\operatorname{KL}(p_i^1\Vert p_i^0).
$$

Indeed $\phi'(0)=-gb$. The deviation of $\phi'(t)$ from its endpoint chord is bounded by integrating $|\phi'''(s)|$ against $\min(t,s)(1-\max(t,s))\le(1-t)s$. Insert the third-derivative bound and the KL identity. This cancels at most the negative initial contribution $(1-t)(-gb)$. Replacing each KL by $R_i^2/8$ gives a looser test.

This certifies a feasible descent to a rank-at-most-$r$ endpoint under the stated structure. Compare that endpoint separately with the intended optimum or learned function. The argument assumes a proposed replacement and endpoint. It provides no guarantee that a good candidate can be found cheaply. For $T$ tokens of dimension $D$, fixed rank-one score directions require order $TD$ projection work and up to order $T^2$ pair statistics per candidate, excluding readout and candidate search.
