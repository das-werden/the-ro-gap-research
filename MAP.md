# Research map

These 22 statements are indexed by their supporting notes. The claims document proposed arguments within their stated models. Only the reported numerical citation was checked against the corresponding published passage. The source summary and the paper describe the same study.

[Return to the overview](README.md) · [Research journal](JOURNAL.md) · [Full index and relations](research-index.json)

## Separating representation from learning with a witness

A feasible same-size model that meets the target proves that the target fits. Its improvement over a trained model lower-bounds that run’s shortfall from the class optimum. A failed search cannot give the converse bound.

**Scope.** Same family, task, weights, loss and capacity. No algorithm-wide conclusion.

[Read the argument](notes/01-identification.md)

## Exact readout rank and equal entropy

For a positive conditional table with free context states and a shared bias-free linear readout, minimum exact width equals the rank of row-centered log probabilities. Equal entropy need not imply equal rank.

**Scope.** Finite table. A KL lower bound additionally requires the stated probability floors.

[Read the argument](notes/01-identification.md)

## Three rates on a shared scale

λ measures decay of unresolved information, ρ growth of permanent capacity and ω growth of positive extra peak cost. Doubling ratios require matched targets and a fixed scale.

**Scope.** Operational definitions only. The cost of an algorithm and a monotone path can differ.

[Read the argument](notes/01-identification.md)

## Scaling law exponent under an additive capacity model

If residual and cost rates are exponential on a shared difficulty axis and the affordable level controls loss, the predicted exponent is λ/max(ρ,ω).

**Scope.** Conditional model, with positive dominant cost growth and fixed units. No universal LLM claim.

[Read the argument](notes/02-scaling.md)

## One exponent can have two causes

The illustrative cases C and D both predict 0.15 but exchange the dominant cost. A loss-versus-size curve alone does not identify all three rates.

**Scope.** The conditional common-scale model. These cases are illustrations, not measured values.

[Read the argument](notes/02-scaling.md)

## A bounded overhead changes the level of a power law

A uniformly bounded peak-to-endpoint cost multiplier preserves an existing power exponent under matched targets. Finite-size costs may still be substantial.

**Scope.** Requires uniform control in the asymptotic regime and common excess-loss floor.

[Read the argument](notes/02-scaling.md)

## Lifted gradient escape in one attention head

For a stationary factorization with nonzero free-matrix gradient, a signed singular-vector column pair gives a local descending perturbation.

**Scope.** Fixed features and masks, bounded second derivative near the start. No general guarantee of convergence or return.

[Read the argument](notes/03-head.md)

## Lossless return needs an endpoint witness

Preserving the score matrix with the correct normalization and the value path preserves the map in real arithmetic. A zero crossing need not remove a signed component at the optimum.

**Scope.** Fixed head, stated feature and bias assumptions. Loss equality is weaker than map equality.

[Read the argument](notes/03-head.md)

## Integrated curvature and the Hessian

Third derivatives can bound the error of a local exchange estimate. A separate KL inequality can certify descent to a specified low-rank endpoint.

**Scope.** Affine readout, fixed keys and values, positive local Hessian for the enclosure, and the other stated conditions.

[Read the argument](notes/04-curvature.md)

## A strict rank-one trap can need rank two

For the two-by-two score loss at τ=1, a rank-one optimum is reachable from a strict rank-one local minimum by a rank-two descending path. At other τ in (0,2) the unique optimum has rank two.

**Scope.** Constructed soft targets and score coordinates. Geometric path definition.

[Read the argument](notes/05-rank-barriers.md)

## Rank barriers can reach the ambient dimension

Two-key common-realizability gives a sum-of-endpoint-ranks upper bound. A three-key construction with rank-one endpoints can require full rank on every allowed path.

**Scope.** Fixed dimension, large finite anchor weights and nonincreasing paths from the specified start.

[Read the argument](notes/05-rank-barriers.md)

## A local Hessian cannot determine the peak in general

Matched loss derivatives to any fixed finite order can coexist with different path-rank requirements in the constructed family.

**Scope.** The number of keys may grow with derivative order. Path certificates can use nonlocal information.

[Read the argument](notes/05-rank-barriers.md)

## When a dependency graph predicts spare width

In the synchronized block replacement model the largest connected component sets the spare width. The critical branching tail scales as the inverse square root of spare budget under the cutoff model.

**Scope.** Exact anchors or sufficiently strong weights for each fixed graph. The tail is for equal gains and a spare budget.

[Read the argument](notes/06-dependencies.md)

## Reversible donor swaps can remove a graph barrier

If total donor reward covers the coupling penalty at all times, one reversible donor plus one coupled swap can suffice in the scheduling model.

**Scope.** Soft bounded penalties, continuous reversible donors, additive total loss and the stated resource accounting.

[Read the argument](notes/06-dependencies.md)

## What the one-third compression estimate assumes

Halving the width of blocks responsible for two thirds of the parameters saves one third under linear width accounting. This is an illustration, not a general upper limit or observed rate.

**Scope.** Parameter budget only. Endpoint deletion does not establish compressibility of an existing LLM.

[Read the argument](notes/07-training.md)

## Reported entropy decay fits in TinyStories and WikiText

Cagnetta et al. v3 report γ of 0.325 ± 0.003 and 0.265 ± 0.016 respectively. The numbers are external fits. Equating γ to our λ requires further assumptions.

**Scope.** ArXiv 2602.07488v3, Figure 2 and equations 11–12. Limited source check only.

[Read the argument](notes/08-sources.md)

## Independent rates in a synthetic language

The entropy tail, endpoint rank and extra rank can vary independently. A geometric reveal level sets the first rate. Uniform calibration bounds force the endpoint rank and the simultaneous rank at a crossing.

**Scope.** Dyadic nested context, fixed-feature single head, binary answer loss, continuous monotone path from zero and score-rank units.

[Read the argument](notes/09-synthetic-languages.md)

## A matched control isolates the effect on the exponent

The coupled frontier has exponent λ / max(ρ, ω). Removing a coupling on three-key examples preserves entropy and the endpoint while changing the exponent to λ / ρ. Cases C and D share the entire coupled frontier for all budgets that afford a first scale.

**Scope.** The exact first construction with resolution fixed along each path. The exponent is asymptotic and the curves are staircases.

[Read the argument](notes/09-synthetic-languages.md)

## Sparse features and a contraction still give the transition

A trace argument separates the endpoint exponent λ / ρ and the coupled path exponent λ / max(ρ, ω) under bounded feature norms.

**Scope.** Modified grammar with a score matrix of operator norm at most one. Exact finite-budget equality of C and D is not asserted here.

[Read the argument](notes/10-bounded-features.md)

## Temporary activity can cost zero additional rank

If r − 1 ≥ 4b, groups of four permanent coordinates can each accommodate one temporary coordinate while remaining at rank four. The minimum exact peak equals the minimum exact endpoint.

**Scope.** Sparse tests with unobserved cross terms. Approximate thresholds have a weaker subleading bound.

[Read the argument](notes/10-bounded-features.md)

## The raw language does not determine the capacity rates

Giving a different parser the index lookup changes both the exact endpoint and peak ranks to one while leaving all conditional entropies unchanged.

**Scope.** A counterexample with a stronger frozen feature rule. Parser cost is outside the rank budget.

[Read the argument](notes/09-synthetic-languages.md)

## Endpoint rank depends on the success tolerance

The difference between exact and matched-tolerance endpoint rank is of order n^(ρ − λ/2) when ρ > λ/2, and zero when ρ ≤ λ/2.

**Scope.** Sparse contraction grammar, fixed positive rates and fixed tolerance fraction. This effect concerns endpoint approximation.

[Read the argument](notes/10-bounded-features.md)

## Open questions and prior approaches

### Borrow and return training for compression

Historical proposal. Interpolate an old and new SwiGLU block and remove the old block at zero gate. The conditional descent test needs a good candidate and a segment smoothness bound. No general candidate-existence result was obtained. The focus shifted to scaling. No training was run.

### Why reading three rates from one loss curve fails

Cases A and B agree on the exponent. Cases C and D agree as well despite opposite bottlenecks. Retain the ambiguity. Reopen when independent capacity bounds are available.

### The three original compression hypotheses

Large exact compression of existing models, limits on such compression, and training with borrowed dimensions were proposed. None is established for present LLMs. The second idea bundled compressibility with indefinite scaling without an implication between them.

### Separating representation from learning with λ, ρ and ω

How can we estimate the information, endpoint and additional optimization rates independently? Which matched witness and lower bounds can distinguish hard to represent from hard to learn?

### Does the RO gap drive neural scaling?

Positive gap examples establish possibility in restricted models. How much of real scaling, if any, comes from overhead growing faster than representation? Distinguish an exponent effect from a finite-size shift.

### Controlled synthetic language families

The first construction realizes the four proposed cases in score-rank units. The bounded-feature version gives the same exponents. The next question is whether an optimizer or curriculum can bypass the geometric obstruction while preserving the endpoint task.
