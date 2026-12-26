# Research journal

Three retrospective entries from Pika Research Loop. Each is a synthesis of prior theoretical work with no attached empirical or formal verification. The Pika status for all three is `inconclusive`.

[Overview](README.md) · [Claim map](MAP.md)

## R0001 · When can a single head borrow and return rank without losing its endpoint function?

**Working hypothesis.** Additional score rank can create a descending route even if a minimum-rank solution exists. Returning the rank needs a separate endpoint condition.

**Findings.** In [the single-head note](notes/03-head.md), a nonzero free-matrix gradient gives a descending perturbation even at a stationary factorization. The normalization must be adjusted on refactorization. In [rank barriers](notes/05-rank-barriers.md) the τ = 1 case returns to rank one, while other values in the family have rank-two optima. The same note preserves the high-rank midpoint construction. A local derivative cannot settle arbitrary routes. The separate certificate in [curvature](notes/04-curvature.md) concerns a proposed exchange. All paths use the stated model and start.

**Limits.** A sign change is not a final zero. The equality required by lossless compression must be stated. Matching one scalar loss can hide a changed function.

**Next question.** Retain these examples as geometric checks on claims about learning cost. The next question concerns scaling.

## R0002 · How does a dependency graph change the spare width needed for a monotone path?

**Working hypothesis.** If replacement progress must be synchronized, the largest connected component determines the number of spare dimensions in the disjoint-swap construction.

**Findings.** [The dependency note](notes/06-dependencies.md) keeps two distinct models. With hard component constraints the spare cost is the largest component and the critical branching approximation gives a residual gain tail proportional to b^(-1/2) in spare budget. With bounded disagreement penalties and reversible, divisible donor rewards, a schedule can offset the penalty with one active donor and one coupled swap. In [rank barriers](notes/05-rank-barriers.md) the anchor arguments rely on fixed dimension and sufficiently strong finite weights. The critical tail is not a model-size exponent.

**Limits.** Budget, weights, finite-size limit and allowed regressions all matter. The graph alone cannot determine the learning cost.

**Next question.** Compare overhead growth to endpoint growth at matched loss. Keep the scheduling assumptions explicit if the graph is reused.

## R0003 · Can λ, ρ and ω be estimated independently to separate representational cost from learning difficulty?

**Working hypothesis.** A common-scale model can predict α = λ / max(ρ, ω) while leaving the cause of that slope unidentified.

**Findings.** [The identification note](notes/01-identification.md) fixes k = ln n. Estimate information decay from the ratio of consecutive entropy increments, permanent complexity from ratios of endpoint capacities at matched targets, and overhead growth from positive resolved differences O − R. A same-size witness with lower loss bounds the shortfall of a trained run. A search failure gives no lower bound on representability. [The scaling note](notes/02-scaling.md) shows that cases C and D yield the same illustrative scaling exponent despite opposite dominant costs. The centered-logit rank criterion concerns a restricted readout. [The reading list](notes/08-sources.md) records external γ estimates with their fitting conditions.

**Limits.** A power law by itself cannot distinguish the two costs. A monotone path threshold and the width used by a named optimizer need separate evidence. The cited entropy fits do not identify the three rates.

**Next question.** Can we define theoretical language families whose information tail, required endpoint width and additional peak width can be varied independently? Resume at cases C and D before considering empirical work.
