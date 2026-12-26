# The representation–optimization gap

**Can a model need more dimensions to learn a solution than to represent it?** These notes study that question for attention heads and ask when the difference could change a neural scaling law.

Start with [the identification problem](notes/01-identification.md) or download the [self-contained reader](index.html) and open it in a modern browser. The reader includes searchable text, rendered equations and downloadable Markdown and BibTeX.

## Why separate the rates?

On a common difficulty scale, let $\lambda$ measure decay of unresolved information, $\rho$ growth of permanent capacity, and $\omega$ growth of extra learning capacity. A conditional model predicts

$$
\alpha=\frac{\lambda}{\max(\rho,\omega)}.
$$

| Illustrative case | $\lambda$ | $\rho$ | $\omega$ | Predicted $\alpha$ | Bottleneck |
|---|---:|---:|---:|---:|---|
| C | 0.30 | 1 | 2 | 0.15 | Extra peak capacity |
| D | 0.30 | 2 | 1 | 0.15 | Endpoint capacity |

These two mechanisms make the same prediction for one observable. To distinguish them we need independent evidence about endpoints and admissible learning paths.

## Research notes

| Question | Reading |
|---|---|
| What do representation and optimization cost mean? | [Witnesses, entropy and output rank](notes/01-identification.md) |
| Which costs can affect the exponent? | [Scaling laws and skill scheduling](notes/02-scaling.md) |
| Can a head escape a low-rank trap? | [Lifted gradients and lossless return](notes/03-head.md) |
| What can we certify before a swap? | [Curvature and segment bounds](notes/04-curvature.md) |
| Where do local tests fail? | [Rank barriers and counterexamples](notes/05-rank-barriers.md) |
| Must coupled changes happen together? | [Dependency graphs and reversibility](notes/06-dependencies.md) |
| How could training return borrowed width? | [Historical training proposal](notes/07-training.md) |
| How did the question develop? | [Research decisions](notes/00-decisions.md) |
| What has been measured elsewhere? | [Source notes](notes/08-sources.md) and [BibTeX](notes/references.bib) |

[Research journal](JOURNAL.md) · [Claim map](MAP.md) · [Machine-readable research index](research-index.json)

### Scope

This is a public reading edition of research organized with Pika. It preserves the mathematical arguments, open questions, counterexamples and references. The directory includes summaries of research decisions and notebook entries. Local session files and private transcripts are omitted.

These are working theoretical notes. The examples use explicit restrictions on model class, initialization and allowed trajectories. The results do not establish a scaling mechanism in trained LLMs. No training experiments or independent proof reviews are reported.
