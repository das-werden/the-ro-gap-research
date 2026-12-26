# The representation–optimization gap

**Can a model need more dimensions to learn a solution than to represent it?** In a synthetic next-token language, two heads can have the same best loss at every affordable peak width, even though only one pays an asymptotic penalty for the extra width.

[Read the construction](notes/09-synthetic-languages.md) · [Check the bounded-feature version](notes/10-bounded-features.md) · [Download the interactive reader](https://raw.githubusercontent.com/das-werden/the-ro-gap-research/main/index.html)

The reader is a single offline HTML file. Save it and open it in a modern browser to vary the three rates, compare the two loss curves, search the notes or retrieve the Markdown and BibTeX. All plotted values follow from the formulas.

## One comparison that distinguishes the mechanisms

Let $\lambda$ govern unresolved information, $\rho$ the growth of endpoint rank $R$, and $\omega$ the growth of additional rank $B$ needed on a continuous nonincreasing loss path from zero. Peak rank is $O=R+B$. For the first language family the three rates can be set independently.

| Case | $\lambda$ | $\rho$ | $\omega$ | Endpoint at scale 64 | Extra rank | Peak | Coupled exponent | Control exponent |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| A | 0.30 | 1 | 0 | 64 | 1 | 65 | 0.30 | 0.30 |
| B | 0.30 | 1 | 1 | 64 | 64 | 128 | 0.30 | 0.30 |
| C | 0.30 | 1 | 2 | 64 | 4,096 | 4,160 | 0.15 | 0.30 |
| D | 0.30 | 2 | 1 | 4,096 | 64 | 4,160 | 0.15 | 0.15 |

In C and D the coupled peak is $n+n^2$ at every dyadic context scale $n$. A matched control changes one symbol on the three-key examples. It preserves the conditional entropy and the optimal endpoint. It removes the need for temporary directions. The predicted exponents in score-rank units are

$$
\alpha_{\mathrm{coupled}}=\frac{\lambda}{\max(\rho,\omega)},\qquad
\alpha_{\mathrm{control}}=\frac{\lambda}{\rho}.
$$

The control makes a difference to the exponent precisely when $\omega>\rho$. At equality the peak doubles without changing that exponent. In the [sparse variant](notes/10-bounded-features.md) a head can sometimes share permanent directions so efficiently that temporary activations require zero extra rank.

## Research notes

| Question | Reading |
|---|---|
| How do we define and estimate the three costs? | [Witnesses, entropy and output rank](notes/01-identification.md) |
| Which costs can affect the exponent? | [Scaling laws and skill scheduling](notes/02-scaling.md) |
| How can a head escape and return? | [Lifted gradients and lossless return](notes/03-head.md) |
| What can we certify before a swap? | [Curvature and segment bounds](notes/04-curvature.md) |
| Where do local tests fail? | [Rank barriers and counterexamples](notes/05-rank-barriers.md) |
| Must coupled changes happen together? | [Dependency graphs and reversibility](notes/06-dependencies.md) |
| How could training return borrowed width? | [Historical training proposal](notes/07-training.md) |
| How can we vary the three rates independently? | [A nested synthetic language and a matched control](notes/09-synthetic-languages.md) |
| Which conclusions survive bounded feature norms? | [Sparse probes, trace bounds and rank sharing](notes/10-bounded-features.md) |
| How did the question develop? | [Research decisions](notes/00-decisions.md) |
| What has been measured elsewhere? | [Source notes](notes/08-sources.md) and [BibTeX](notes/references.bib) |

[Research journal](JOURNAL.md) · [Claim map](MAP.md) · [Machine-readable index](research-index.json) · [Reader file](index.html)

## Scope

These working arguments concern a designated answer position, a fixed feature parser and a geometric path cost. The model selects a context scale before the path begins. The notes distinguish score rank from dense parameter count and optimizer-specific cost. No training experiments or independent proof reviews are reported. Whether the RO gap materially affects observed LLM scaling remains open.

This public reading edition was organized with Pika. It includes research summaries, mathematical arguments, counterexamples and references. Private transcripts, notebook state and session files remain outside the repository.
