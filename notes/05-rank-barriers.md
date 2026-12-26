# Rank barriers and counterexamples

**Status · Reconstructed examples for the monotone-path definition.** These examples separate endpoint rank, the initial local geometry and the peak rank of a path. They use deliberately structured corpora with frozen features and realizable soft targets. The claims concern real-valued score matrices. No behavior of an actual optimizer is inferred.

## What counts as borrowing

For a loss $F$ with an attained minimum in $D\times D$ score space, set

$$
r_{\mathrm{rep}}=\min_{M\in\arg\min F}\operatorname{rank}M,\qquad
r_{\mathrm{opt}}(M_0)=\min_\gamma\max_{t\in[0,1]}\operatorname{rank}\gamma(t).
$$

Here $\gamma$ starts at $M_0$, is continuous, has nonincreasing $F$, and ends at a minimum-rank optimum. Use $+\infty$ when there is no admissible path. The gap is $\Delta r=r_{\mathrm{opt}}-r_{\mathrm{rep}}$. If the start has rank $r_{\mathrm{rep}}$, this also counts spare dimensions beyond the starting width.

## A two-key upper bound

With two keys each attention probability is a sigmoid of an affine score difference. Along a straight line between score matrices each such probability changes monotonically. Suppose there is a common endpoint $M_*$ minimizing every token loss, and each loss is convex in its scalar attention probability. Moving toward a minimizer on a scalar interval never increases the loss. Hence the straight line is admissible and

$$
r_{\mathrm{opt}}\le\min\{D,\operatorname{rank}M_0+\operatorname{rank}M_*\}
$$

if $M_*$ is a minimum-rank optimum. The dimensions of the combined column spans and of the combined row spans give further upper bounds. Two rank-$r$ endpoints therefore cost at most $2r$ on this path. The common-realizability and two-key assumptions are substantive.

## A strict rank-one trap

Let $E_{ij}$ be a matrix unit, $\sigma$ the logistic function, $q(s)=\sigma(\sigma(s)-1/2)$ and $f_c(s)=\operatorname{CE}(q(c),q(s))$ the binary cross-entropy with the first argument fixed. The inner sigmoid is a two-key attention probability and the outer sigmoid a fixed binary readout. For $a>0$ and $0<\tau<2$, take

$$
F(M)=f_a\!\left(\sum_{i,j=1}^2 m_{ij}\right)+f_{\tau a}(m_{22})
     +2f_0(m_{12})+2f_0(m_{21}).
$$

Score differences can be realized by query and key-difference vectors selecting the row and column, or their sums. For the common scalar mixture $q$ one may use an extra fixed value coordinate on which the score projections vanish.

At $M_0=aE_{11}$ the only nonzero lifted gradient entry is $-g$ at $(2,2)$, with $g=(q(\tau a)-1/2)/4$ and $0<g/a<\tau/64$. The strict inequality follows from the sigmoid derivative bound and $\tau a>0$. In a nearby rank-one chart write $m_{11}=a+h,m_{12}=u,m_{21}=v,m_{22}=uv/(a+h)$. Since $f_0''(0)=1/64$, the quadratic part is

$$
\tfrac12 f_a''(a)(h+u+v)^2+\tfrac1{64}(u^2+v^2)-(g/a)uv .
$$

It is positive definite because $g/a<2/64$ and $f_a''(a)>0$. Thus the start is a strict rank-one local minimum. Every scalar term has a unique minimizing score. Simultaneously meeting them gives the unique solution

$$
M_*=\operatorname{diag}((1-\tau)a,\tau a).
$$

For $\tau=1$ the first coordinate vanishes exactly. The start is trapped at rank one, the diagonal exchange descends at peak rank two, and the endpoint again has rank one. For $\tau\ne1$ the optimum has rank two. When $\tau>1$ the old coordinate crosses zero and returns with a negative sign. The same local *mechanism* therefore permits both temporary and permanent dimensions. This family alone does not claim identical derivatives across $\tau$.

## Three keys can force the full ambient rank

Here is the stronger construction for $D\ge3$. Write the diagonal as $x,y,z_3,\dots,z_D$, with start $aE_{11}$ and goal $aE_{22}$. Use strong anchors of weight $W$ and a weak loss preferring $y=a$. Subtract the irreducible value of each cross-entropy so all terms are nonnegative. Choose frozen scalar values by summing key coordinates and an injective binary sigmoid readout of the mixture. Set targets to its outputs at the prescribed scores.

1. Use two-key anchors to force every off-diagonal entry toward zero, e.g. query $e_i$ and keys $e_j,0$. Another anchor with query $e_1+e_2$ and keys $e_1+e_2,0$ forces $x+y=a$ on the diagonal. The weak term uses query $e_2$ and keys $e_2,0$.
2. For each $j\ge3$, set $q=e_1+e_2+e_j$. Use query $q$ and keys $q+(e_1-e_2)-e_j$, $q-(e_1-e_2)-e_j$, $q$. Their values are $2,2,3$. On diagonal matrices the probability of the last key is
   $p_j=e^{z_j}/(e^{z_j}+2\cosh(x-y))$.
   The mixture is $2+p_j$. Set the target at $p_j=1/(1+2\cosh a)$.
3. Holding these anchors exactly imposes
   $z_j=\log(\cosh(x-y)/\cosh a)$.
   Follow $x=a(1-t)$ and $y=at$ with these $z_j$. The anchors stay optimal and the weak loss decreases. The optimum is unique since the weak target and anchors determine all entries.

**Why finite weights suffice.** Along any path staying below its starting loss, each anchor's excess is at most the initial weak excess divided by $W$. For fixed $D,a$, strictness of each scalar target and continuity of the inverse near its interior target force all off-diagonal entries uniformly close to zero and $x+y$ close to $a$ as $W$ grows. Every connecting path crosses $x=y$. There the first two entries are close to $a/2$. The three-key log odds then force every other diagonal entry close to $-\log\cosh a$, since off-diagonal errors enter scores linearly. All these limiting entries are nonzero. For sufficiently large finite $W$ strict diagonal dominance forces rank $D$ at the crossing. The explicit path attains that peak, so the gap is $D-1$. The weight threshold need not be uniform in $D$.

**Why the start matters.** On $vE_{22}$ for $0\le v\le a$, each anchor and the weak term move toward their targets as $v$ increases. For large enough $W$ the loss at zero exceeds that at $aE_{11}$ and at $aE_{22}$ it is smaller. Continuity gives an equal-loss start $vE_{22}$ with a rank-one descending path. The corpus and starting loss alone fail to specify the gap.

## A local-derivative obstruction

The stronger indistinguishability example compares two corpora. Fix a finite derivative order $k$ and $a=\log 2$. Retain the off-diagonal, sum and weak constraints. For each extra coordinate use $u=e_1-e_2$, $q=e_1+e_2+e_j$, $X=q^\top Mu$ and $Z=q^\top Me_j$. Use groups of keys $q+mu+e_j$ and $q+mu$ with integer multiplicities from coefficients of polynomials $P_+$ and $P_-$. Their values are four and three. The attention mass on the first group is

$$
p=\sigma\!\left(Z+\log\frac{P_+(e^X)}{P_-(e^X)}\right).
$$

Target $p=1/2$ through the same fixed readout. Compare $P_+=P_-=1$ with the split into positive and negative coefficient parts of

$$
P_+(v)-P_-(v)=-[(v-2)(2v-1)]^{k+1}.
$$

Both parts are positive on positive arguments. At $X=\pm\log2$ the ratio equals one and its deviation vanishes to order at least $k+1$. Composition preserves equality of the loss derivatives through order $k$ at both endpoints, for the same example weights. At $X=0$ the ratio differs from one. The anchoring equation now forces $Z=-\log(P_+/P_-)$ at the crossing. In the baseline case the extras remain zero and the peak is two. In the modified case the preceding diagonal-dominance argument forces peak $D$ for sufficiently large common weights. Setting the extra diagonal entries to this negative log ratio supplies an admissible path.

Thus no fixed finite collection of local derivatives through order $k$ determines the peak rank over this class. Key multiplicities and context lengths can grow with $k$. This does not rule out a certificate using information elsewhere on a specified route.
