# What survives with bounded features?

**Companion to the [synthetic language construction](09-synthetic-languages.md).** The first proof uses dense probes whose norms grow. Here each query and key has at most two nonzero coordinates, its norm is bounded uniformly, and the score matrix is a contraction. The same exponent change survives. We also get a counterexample to the claim that every auxiliary address requires an extra dimension.

## Results

Use the same dyadic scales, four equiprobable sentence types, reveal distribution, $\beta=1/32$, contrast $s=256$, answer entropies and matched tolerance as in the first construction. Let $r=\lceil n^\rho\rceil$ and $b=\lceil n^\omega\rceil$. Count score rank with the added constraint $\|M\|_{\mathrm{op}}\le1$. Require continuous nonincreasing loss from zero at a fixed resolution.

| Quantity | Coupled grammar | Uncoupled control |
|---|---|---|
| Minimum exact endpoint rank | $r$ | $r$ |
| Minimum exact peak when $b\ge r$ | Between $r+b/100$ and $r+b$ | $r$ |
| Minimum exact peak when $r-1\ge4b$ | $r$ | $r$ |
| Endpoint exponent in rank | $\lambda/\rho$ | $\lambda/\rho$ |
| Path exponent in rank | $\lambda/\max(\rho,\omega)$ | $\lambda/\rho$ |

For the approximate target, $R_n/r\to1$. In the coupled case $b\ge r$ implies $b/100\le B_n\le 2b$, so $B_n$ has growth exponent $\omega$. When $\rho>\omega$, $B_n/R_n\to0$. The subleading $B_n$ at approximate tolerance need not be resolved by these bounds. These bounds leave open whether C and D have identical curves at every finite budget in this variant.

## The modified grammar and head

Write $P,T$ for the two coordinate sets. Let $p$ be the first coordinate of $P$, let $x=M_{pp}$, and denote the mean diagonals of $P,T$ by $y,z$. Use the same function

$$
f(t)=\log\frac{e^{ct}+e^{-dt}}{2},\qquad c=\log(49/25),\quad d=\log25.
$$

Let $t_*=\log(d/c)/(c+d)$ minimize $f$ and let $a=-f(t_*)$. Then $1/4<t_*<1/2$ because $\sqrt{7}<d/c<7$ and $c+d=\log 49$. Also $1/5<a<1$. Indeed $a\ge\log(5/4)$ and $e^{ct}\ge1$ for $0\le t\le1$.

- **Lookup.** At the marked level $J$, draw a uniform address $i$ in the first $r_J$ coordinates and a fair sign $\xi$. Predict the binary answer with true logit $\beta\xi$. Use query $e_i$ and two-key difference $\beta\xi e_i$. When the clue is hidden, give both keys score zero. At $J=0$ the index is always $p$.
- **Within $P$.** Draw $i$ uniformly in $P$ and an independent fair sign $\epsilon$. Use query $e_p+\epsilon e_i$ and two-key difference $s(\epsilon e_i-e_p)$. The target is fair. The normalized score is $M_{ii}-x+\epsilon(M_{pi}-M_{ip})$.
- **Cross terms.** Draw $j$ uniformly in $T$. Test either $sM_{pj}$ or $sM_{jp}$ with equal probability and a fair answer.
- **Three keys.** Draw $j$ uniformly in $T$. Use query $e_p+e_j$, keys $gc e_p,-gd e_p,a e_j$ and values $0,0,1$. The target is $1/3$. The departure from the target logit is

$$
\Delta_j=a(M_{jj}+M_{pj})-f\big(g(x+M_{jp})\big).
$$

Each random address and sign fits the same record format as before. The sparse features have a bound depending only on fixed numerical constants. One can divide all queries and keys by a common constant to normalize them to the unit ball and multiply the allowed matrix norm by its square, preserving every score and rank.

The entropy law is unchanged. The route $M(t)=t I_r\oplus [f(gt)/a] I_b$ is a contraction, keeps all calibrations correct and learns every visible lookup. It gives the upper bounds $r$ for the endpoint and $r+gb$ for the peak.

## A trace lower bound

As before, $C=\log2-h(\sigma(\beta))$, $A=C/64$ and the initial excess above $H_n$ is at most $1/32768$. A monotone path has mean KL at most $1/8192$ within each type.

For the fair questions the bound on $\log\cosh(sW/2)$ gives $\mathbb E|W|<1/2048$ by the same convexity calculation as in the first construction. Averaging the within-set test over $\epsilon$, then averaging over the address, gives the first bound below. The cross terms give the second.

$$
|y-x|<1/2048,\qquad
\mathbb E_j(|M_{pj}|+|M_{jp}|)<1/1024.
$$

**Endpoint.** For any matrix at excess $E=L_n-H_n\le A$, the level-zero lookup alone forces $x>3/5$. Its mass is $15/64$ and its divergence $D(x)$ exceeds $C/8$ for $x\le3/5$, as shown in the first construction. Thus $y>0.59$. For the tighter tolerance $E\le\eta G(n)=O(n^{-\lambda})$, strict quadratic curvature near the minimizers of $D(x)$ and $\log\cosh(s(y-x)/2)$ gives $1-x=O(n^{-\lambda/2})$ and $|y-x|=O(n^{-\lambda/2})$. Both scalar losses first tend to zero by the level-zero and within-set bounds. At exact Bayes loss $x=y=1$.

A contraction has nuclear norm at most its rank, since every singular value is at most one. For a test matrix of operator norm one, its inner product with $M$ is bounded above by that nuclear norm. This follows by applying the test to each singular direction. By pairing $M$ with the diagonal matrix equal to $1$ on $P$ and zero elsewhere we obtain $\operatorname{rank}M\ge r y$. That proves $R_n/r\to1$ and exact endpoint rank $r$.

**Crossing.** Let $g=1$. At some point $x=t_*$ on any successful monotone path. The KL divergence of the three-key question is a convex function of the logit departure $\Delta_j$. By Jensen's inequality the KL at the mean departure is at most $1/8192$. Pinsker's inequality bounds the resulting probability error by $1/128$. The logit derivative bound $16/3$ on $[1/4,3/4]$ then gives $|\mathbb E_j\Delta_j|\le1/24$. Since $|f'|<4$,

$$
|az-f(t_*)|\le 1/24+4/1024.
$$

It follows that $z\le-1+(1/24+1/256)/a<-0.77$ and $y>0.249$. This time pair $M$ with $I_r\oplus(-I_b)$, which has operator norm one. We get

$$
\operatorname{rank}M\ \ge\ \|M\|_*\ \ge\ r y-bz
\ >\ 0.249r+0.77b.
$$

If $b\ge r$, this exceeds $r+b/100$. The proof works for any endpoint with excess at most $A$ and therefore for both stated targets.

**Exponents.** These bounds sandwich the necessary and sufficient budgets between fixed multiples of $r$ for endpoints and of $r+gb$ for paths. For the lower bound on the loss frontier, any selected scale with $E>A$ already exceeds the first scale's Bayes loss. At every other scale the rank lower bounds apply. For the upper bound, choose the finest affordable explicit route. Inverting as in the first construction gives the table's exponents. The two grammars give these exponents by different arguments and with different finite-size guarantees.

## How much rank can the tolerance hide?

The exact and approximate endpoint ranks in this variant can differ by a growing number of dimensions. Write $\varepsilon_n=\eta G(n)$. For either coupling, the bounds can be sharpened to

$$
\left\lfloor r\sqrt{\varepsilon_n}\right\rfloor
\ \le\ r-R_n\ \le\ 0.30\, r\, n^{-\lambda/2}.
$$

For fixed $\lambda,\eta$, the difference therefore has order $n^{\rho-\lambda/2}$ when $\rho>\lambda/2$ and is zero when $\rho\le\lambda/2$. This is an effect of the target tolerance within the sparse grammar. It is distinct from the transition at $\omega=\rho$. For instance, in case C at large scales the sparse variant permits the deletion of order $n^{0.85}$ directions at the matched tolerance even though the exact rank is $n$.

**Necessary capacity.** We have $\varepsilon_n\le \beta^2 n^{-\lambda}/512$. The level-zero term gives $(15/64)D(x)\le\varepsilon_n$. Since $3/5<x\le1$, the curvature lower bound $D(x)\ge\beta^2(1-x)^2/10$ gives

$$
1-x\le n^{-\lambda/2}/\sqrt{12}.
$$

The within-set test gives $\phi(s(y-x))\le4\varepsilon_n$ by Jensen, where $\phi(u)=\log\cosh(u/2)$. For $|u|\le1$ one has $\phi(u)\ge\log(1+u^2/8)\ge u^2/9$. Here $|s(y-x)|<1/8$ by the earlier bound. Thus $|y-x|\le6\sqrt{\varepsilon_n}/s$. Adding gives $1-y<0.30 n^{-\lambda/2}$. Use $\operatorname{rank}M\ge r y$. When $\rho\le\lambda/2$, the upper bound is less than one because $r\le 2n^\rho$.

**A smaller witness.** Set $m=\lfloor r\sqrt{\varepsilon_n}\rfloor$ and $t=1-m/r$. There is a real orthogonal projector $\Pi$ of rank $r-m$ with every diagonal entry equal to $t$. Start with a diagonal projector of that rank. Whenever two remaining entries straddle $t$, conjugate by a rotation of those two coordinates. A quarter turn interchanges the diagonal values, so some angle puts the first at $t$. Leave that coordinate fixed and repeat. The trace ensures that the last value is correct.

Use $M=\Pi\oplus0$. Symmetry and the constant diagonal make the within-set test exact. The cross terms vanish. Each visible lookup has margin $t$, and the three-key logit error has magnitude at most $c(1-t)$ by the tangent bound at $1$. A Bernoulli divergence as a function of logit has curvature at most $1/4$ and zero derivative at its optimum. The total excess is at most

$$
\frac{\beta^2+c^2}{32}(1-t)^2\le\varepsilon_n.
$$

This witness proves the other inequality. It also shows why counting the rank of an exact optimum as the representation cost at positive tolerance can overstate that cost.

## How spare capacity can disappear

For $r-1\ge4b$ there is a better path than the diagonal one, even when $g=1$. Keep coordinate $p$ isolated with entry $t$. Assign each auxiliary address a disjoint group of four other permanent addresses. Unassigned permanent addresses use entry $t$. The following construction treats one group of four plus one auxiliary coordinate.

Put $w=-f(t)/a$. Then $0\le w\le1$. Convexity and $f(1)=0$ give $w\le f'(1)(1-t)/a<4(1-t)$ for $t<1$, since $f'(1)<c<0.7$ and $a>1/5$. At $t=1$ both sides of the weak inequality are zero. Let

$$
u=\tfrac12(1,1,1,1)^\top,\quad
\ell=\max(0,4t-3),\quad v=(4t-\ell)/3,\quad
h=\begin{pmatrix}\sqrt{\ell}\,u\\ \sqrt{w}\end{pmatrix}
$$

where $h$ denotes the five-entry column formed by stacking the two parts. Set

$$
Q=\big[v(I_4-uu^\top)\oplus0\big]+hh^\top,\qquad
M_{\mathrm{group}}=\operatorname{diag}(1,1,1,1,-1)\,Q.
$$

The two summands of $Q$ have orthogonal ranges. Their positive eigenvalues, when present, are $v$ and $\ell+w$. We have $0\le v\le1$ and $\ell+w\le1$ by the bound on $w$. Hence $Q$ is a contraction of rank at most four. Flipping its final row preserves these properties. The diagonal of the resulting group matrix is $(t,t,t,t,-w)$, since $(3v+\ell)/4=t$.

Every test sees exactly the same scores as on the diagonal route. All off-diagonal entries involving $p$ vanish and every lookup reads a diagonal entry. At $t=0$ the group matrix is zero and at $t=1$ it is $I_4\oplus0$. Stacking groups gives a continuous monotone path of peak rank $r$. The auxiliary diagonal becomes nonzero in the middle, yet its direction can be shared with the four permanent coordinates.

Thus the exact spare cost is zero eventually when $\omega<\rho$. At the approximate tolerance the same route gives $0\le B_n\le r-R_n=O(r n^{-\lambda/2})$ in that regime. The stronger cross-term calibration of the first grammar explicitly detects the off-diagonal entries used for sharing. This is why the two versions need different proofs and why observing transient activity alone cannot identify the extra rank.
