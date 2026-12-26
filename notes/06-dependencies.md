# Dependency structure and the cost of synchronized swaps

**Status · Toy model and random-graph benchmarks.** The transition belongs to a specified dependency model. No dependency graph has been recovered from a trained transformer.

## When the largest component is the answer

Take $n$ disjoint replacements and $D\ge 2n$ score coordinates. Swap an old diagonal entry $x_i=a$ for a new entry $y_i=a$, starting at $y_i=0$ and maintaining $x_i+y_i=a$. Every swap keeps one dimension at completion but uses two when both entries are nonzero. Edges impose the additional constraints $x_i+y_j=a$. Together these imply $y_i=y_j$ on every edge. Independent fixed coordinates can pad the ambient model.

The constraints can be realized with strong two-key anchors as in the rank examples. Suppress off-diagonal entries. A score with both query and key difference the sum of the old $i$ and new $j$ basis vectors measures $x_i+y_j$ on a diagonal matrix. Weak targets prefer each $y_i=a$.

Let $s_{\max}$ denote the largest connected component size. Exact anchors force a common progress variable within each component. When it passes halfway, every member has two nonzero entries and each other swap still needs at least one. Processing components one at a time matches the lower bound. Thus for this block construction

$$
r_{\mathrm{rep}}=n,\qquad r_{\mathrm{opt}}=n+s_{\max},\qquad \Delta r=s_{\max}.
$$

For fixed finite $n$, take sufficiently large anchor weights. On the starting sublevel set, all off-diagonal entries are then uniformly small, the sums are close to $a$, and differences of neighboring progress variables are small. Along any fixed finite component path those errors add. At one member's halfway crossing every member is close to halfway. The principal submatrix selecting both entries there and the larger-magnitude entry elsewhere is strictly diagonally dominant. Its rank gives the same lower bound. The exact component schedule remains feasible. The required weights may grow with graph size. Near-synchrony at fixed $n$ cannot be exchanged freely with a large-$n$ limit.

## A random-graph reference case

For an Erdős–Rényi graph $G(n,p)$ use $c=(n-1)p$. The following are standard random-graph asymptotics applied to the synchronized construction. They need independent source checks before citation.

| Regime | Typical largest component and hence spare budget |
|---|---|
| Fixed $0<c<1$ | Leading scale $\log n/(c-1-\log c)$ |
| $c=1+O(n^{-1/3})$ | Order $n^{2/3}$ in probability, with nontrivial fluctuations |
| Fixed $c>1$ | $\zeta n+o_{\mathbb{P}}(n)$ with $\zeta=1-e^{-c\zeta}$ the positive root |

The onset of a giant component is near $p=1/n$. A different threshold governs a fixed fractional spare budget $b=\beta n$, $0<\beta<1$. Equating $\zeta$ and $\beta$ gives $c_\beta=-\log(1-\beta)/\beta$. These are asymptotic statements away from the finite-size uncertainty of an exact threshold. Under independent uniformly placed bounded-size hyperedges with size $K$ and count $m$, the analogous branching factor is $mE[K(K-1)]/n$. The size bias arises because a random incidence samples an edge proportionally to its size. Correlations, hubs or a different coupling rule change this comparison.

## A critical tail for unresolved gains

Assume equal gain per swap, no partial gain and that components larger than the spare budget $b$ cannot be learned. Let $N_s$ count components of size $s$. The fraction left unresolved is

$$
\mathcal E_b=\frac{1}{n}\sum_{s>b}sN_s .
$$

A uniformly sampled vertex sees size-biased component sizes. The Poisson branching approximation gives the finite-tree mass

$$
P_s=\frac{(cs)^{s-1}e^{-cs}}{s!}.
$$

For $c>1$ its missing mass corresponds to the giant component. At $c=1$, Stirling's formula gives $P_s\sim(2\pi)^{-1/2}s^{-3/2}$. Summing the tail yields the critical prediction $\mathcal E_b\sim\sqrt{2/\pi}\,b^{-1/2}$ in the branching limit. The finite-graph interpretation uses $1\ll b\ll n^{2/3}$ and needs uniform control for the precise finite-size claim. More generally a component-count density proportional to $s^{-\tau_s}$ and component gain $s^\gamma$ gives a tail exponent $\tau_s-\gamma-1$ when positive, subject to cutoff and normalization.

**What scales here is residual gain versus spare budget.** Converting that exponent to excess next-token loss versus total parameters would require a mapping from model size to budget, graph and gains. Even a linear spare requirement in this particular model keeps total peak rank within twice the permanent rank.

## Where the argument breaks with soft penalties

Consider a separate scheduling model. Each completed swap is worth $g>0$. Disagreement across an edge costs at most $w$, and identical progress costs zero. Suppose an order processes one coupled vertex at a time, its weak rewards are nondecreasing, and the total coupling penalty along this schedule is $P(t)$. There are $I$ isolated, reversible donor swaps with continuously attainable total reward in $[0,Ig]$.

If $\max_t P(t)\le Ig$, set donor reward to $P(t)$ as the coupled schedule runs. Put the integral number of fully earned donor rewards in completed donors and the remainder in one partial donor. The donor reward cancels the penalty pointwise. Finish the donors at the end. Total loss is nonincreasing with at most one partial coupled swap and one partial donor. Individual donors can regress. The construction fails if reversibility, fungible total loss, divisibility of rewards or the assumed capacity accounting fails.

For the earlier random-graph heuristic, a forest can be ordered recursively by centroid separation. A logarithmic recursion depth and a logarithmic bound on maximum degree give order $\log^2 n$ potentially disagreeing tree edges, counting the active vertex. Add all surplus edges as a conservative bound. Near criticality, isolated vertices are of order $n/e$ and the surplus is sublinear. This gives the two-spare conclusion within the reversible scheduling model for fixed $w/g$ with high probability, assuming the stated graph estimates.

For fixed $c>1$, the leading surplus per vertex is
$\xi=c(\zeta-\zeta^2/2)-\zeta$, with $\xi\sim 2(c-1)^3/3$ just above one. Counting the non-giant surplus as lower order and using the isolated fraction $e^{-c}$ gives the sufficient comparison $w\xi<g e^{-c}$. Its failure is inconclusive. This comparison explains why a percolation transition in the graph alone need not force a transition in optimization width.
