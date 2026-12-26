# One attention head and one spare dimension

**Status · Algebra and a conditional escape argument.** The scope here is a bias-free, fixed-feature dot-product attention head. The loss is differentiable in its score matrix. The masks, hidden vectors and value pathway are fixed when differentiating. This isolates the original lifting idea.

## What the lift does

Use column inputs, key width $d$, $M=W_Q^\top W_K/\sqrt d$ and $B_v=W_O W_V$. For each unmasked key $j$ at query $i$,

$$
z_{ij}=x_i^\top M x_j,\qquad
p_{ij}=\frac{e^{z_{ij}}}{\sum_k e^{z_{ik}}},\qquad
y_i=\sum_j p_{ij}v_j,\qquad v_j=B_v x_j .
$$

The feasible score matrices have rank at most $d$. Conversely any such $M$ has a factorization at width $d$. Write $M=UV^\top$ after absorbing the scale. Treating $M$ as free removes a factorization constraint. Convexity still depends on the loss in $M$.

For prescribed attention targets $t_i$, minimizing $\sum_i w_i\operatorname{KL}(t_i\Vert p_i)$ gives a convex log-sum-exp objective minus a linear term. Its Hessian is a sum of covariances of score features for $w_i\ge0$. A next-token loss on the mixed values has an extra curvature term that can have either sign. Increasing width by itself supplies no general convexification theorem.

## Lifted gradient and escape

Let $F=\sum_i w_i\ell_i(y_i)$ and $G=\nabla_M F$. Differentiating the softmax gives

$$
G=\sum_{i,j}w_i p_{ij}\langle\nabla\ell_i(y_i),v_j-y_i\rangle\, x_i x_j^\top.
$$

The gradients in the factors are $GV$ and $G^\top U$. They can vanish while $G\ne0$. At a stationary factorization, take unit top singular vectors with $u^\top Gv=\|G\|_{\mathrm{op}}>0$. Append columns $\epsilon u$ and $-\epsilon v$. The resulting score matrix is $M-\epsilon^2uv^\top$, so for locally bounded second derivative

$$
F(M-\epsilon^2uv^\top)=F(M)-\epsilon^2\|G\|_{\mathrm{op}}+O(\epsilon^4).
$$

This supplies a local descending perturbation. The new columns initialized **both exactly at zero** have zero first-order gradient. A perturbation or an explicit update is needed. If $G=0$ this argument is silent. The calculation neither predicts a global optimum nor promises a return to the old width.

## Returning the dimension

The following tests answer different questions.

| Equality required | Sufficient witness | Limitation |
|---|---|---|
| Same score matrix on every input | Factor the final $M$ at rank at most the original width and preserve $B_v$. | Stronger than equality on one corpus |
| Same attention on the fixed support | On each unmasked row the two logit vectors differ by a constant. | Hidden states and masks must stay fixed. |
| Same head output on the support | Equal mixtures of the values for every tested query | Attention distributions can differ. |
| Same scalar loss | Equal aggregate loss | Different token probabilities may give that loss. |

If $M=U_s\Sigma V_s^\top$ has rank $s\le d'$, one choice is $W_Q'=d'^{1/4}\Sigma^{1/2}U_s^\top$, $W_K'=d'^{1/4}\Sigma^{1/2}V_s^\top$, padded to $d'$ rows. The factor $d'^{1/4}$ on each side preserves the softmax scale. Real-arithmetic equality of the mapping gives no bitwise guarantee under quantization or finite precision. Position-dependent rotations, learned biases and interactions with other modules need separate treatment.

## A two-coordinate exchange

Write $M=M_{\mathrm{rest}}+\alpha P+\beta Q$, where $\operatorname{rank}(M_{\mathrm{rest}})\le r-1$ and $P,Q$ have rank one. Set $\theta_0=(a,0)$, $a>0$, and $\nabla F(\theta_0)=(0,-g)$ with $g>0$. For the slice Hessian use

$$
H=\begin{pmatrix}A&C\\ C&D\end{pmatrix}.
$$

If a smooth interior minimizing branch $\alpha^*(\beta)$ satisfies $F_\alpha=0$ and $A>0$, implicit differentiation gives

$$
\frac{d\alpha^*}{d\beta}=-C/A,\qquad
\frac{d^2}{d\beta^2}F(\alpha^*(\beta),\beta)=D-C^2/A .
$$

Positive mixed curvature initially pushes the old coefficient downward. Whether it disappears depends on integrated curvature. On a smooth branch with invertible $H$ satisfying $\nabla F(\theta(s))=(0,-g+s)$ for $0\le s\le g$, differentiation gives $\theta'=H^{-1}e_2$. Thus

$$
I=a-\alpha_*=-\int_0^g (H^{-1})_{12}\,ds,\qquad
\widehat{I}=\frac{gC_0}{\det H_0}.
$$

For $H\succeq mI_2$ and a $K$-Lipschitz Hessian along the branch in Euclidean norm, $\|\theta(s)-\theta_0\|\le s/m$. The inverse-difference identity bounds $\|H(s)^{-1}-H_0^{-1}\|\le Ks/m^3$. Integration gives

$$
|I-\widehat{I}|\le Kg^2/(2m^3).
$$

**Equality matters.** $I=a$ removes the old term at this stationary point. $I>a$ forces a zero crossing along the branch while allowing a negative coefficient at the endpoint. A signed negative coefficient can still cost rank. Other cancellations or alternative factorizations may also return rank.

For a candidate $(0,b_*)$ with $F_\beta(0,b_*)=0$ and interior $b_*$, let $\Gamma=F_\alpha(0,b_*)$. On a differentiable convex slice, $\Gamma=0$ certifies a signed optimum there. If $\alpha\ge0$ is a genuine gate, the boundary test becomes $\Gamma\ge0$. Neither certificate covers directions outside the slice. A returned endpoint preserves the borrowed solution exactly only when the relevant mapping or target equality is separately established.
