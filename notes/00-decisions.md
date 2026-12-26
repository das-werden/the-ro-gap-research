# How the research question changed

This history records the scientific decisions behind the notes. The theoretical claims have different scopes. Each technical note states its assumptions.

## From a lifting analogy to a concrete test

Convex lifting sometimes solves a nonconvex problem in a larger space and then recovers a small solution. Could extra parameters in a neural network play a related role? Three questions came out of this analogy.

1. Is the objective convex in a lifted variable?
2. Does a larger search space permit descent from a particular starting point?
3. Can the endpoint be represented at the original capacity?

One answer does not settle the other two. On a fixed corpus the meaning of equality also matters. Equal score matrices, equal attention on the corpus, equal predictions and equal aggregate loss are distinct requirements.

## The original hypotheses

- Current language models might admit substantial exact compression.
- Substantial exact compression might be impossible. Whether an empirical scaling law continues is a separate question.
- Temporary dimensions might let training reach a solution that can be stored at a lower final width.

The third possibility motivated the single-head work. None of the three is established for a general LLM.

## Escape, return and counterexamples

The first model froze features and the value pathway of a dot-product attention head. A nonzero lifted gradient can expose a descending perturbation at a stationary factorization. Conditions for deleting a direction are stronger. The two-coordinate exchange led to an integrated curvature estimate, examples of rank barriers and the question of how many exchanges must make progress together.

The dependency model then compared exact synchronization to soft penalties when partial progress is reversible. This distinction limits what graph structure alone can predict.

## A change of priority

A proposed training procedure replaced additive units and removed old units after their gates reached zero. Its illustrative one-third saving depends on an assumed parameter budget. It is neither a measured result nor a compression limit.

The primary question became whether the gap affects a scaling exponent, a finite-size cost, or both. A positive gap on a constructed task establishes possibility. Its contribution to observed language-model scaling remains unknown.

## Where this collection starts

The key identification problem is to estimate three quantities separately on a common task scale. They are the rate of decay of predictable information, the rate of growth of endpoint capacity, and the rate of growth of additional learning capacity. Cases C and D in the scaling note motivate controlled language families with the same loss exponent and different bottlenecks.

This is a theoretical project. No training results are reported.
