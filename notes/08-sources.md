# Sources and how to use them

**Status · Seven related papers.** Titles, authors and arXiv identifiers were checked on the public abstract pages. Only the specific numerical citation below was checked against the full text. This is a reading list for the arguments in the notes. Independent verification of the derivations and a comprehensive literature review remain open.

## Entropy and representation

**Francesco Cagnetta, Allan Raventós, Surya Ganguli and Matthieu Wyart.** [Deriving Neural Scaling Laws from the statistics of natural language](https://arxiv.org/abs/2602.07488v3) (2026). A data-limited scaling analysis involving conditional entropy and token correlations. [Figure 2](https://arxiv.org/html/2602.07488v3#S4.F2) illustrates the procedure. [Equation 11](https://arxiv.org/html/2602.07488v3#S4.E11) gives TinyStories $\gamma=0.325\pm0.003$ and [Equation 12](https://arxiv.org/html/2602.07488v3#S4.E12) gives WikiText $\gamma=0.265\pm0.016$. The authors fit the initial decay of the context-dependent loss for the largest training sample available and report bootstrap uncertainties. These are published fitted estimates for their $\gamma$. Identifying them with our $\lambda$ requires a shared observable, asymptotic regime and error analysis. Neither value is an estimate of $\rho$ or $\omega$.

**Zhilin Yang, Zihang Dai, Ruslan Salakhutdinov and William W. Cohen.** [Breaking the Softmax Bottleneck: A High-Rank RNN Language Model](https://arxiv.org/abs/1711.03953) (2017). Background on rank constraints on a shared softmax readout. The centered-logit calculation in the identification note specifies its own free-hidden-state assumptions. The output bottleneck alone cannot certify the internal width needed for learning.

## Alternative accounts of scaling

**Yasaman Bahri, Ethan Dyer, Jared Kaplan, Jaehoon Lee and Utkarsh Sharma.** [Explaining Neural Scaling Laws](https://arxiv.org/abs/2102.06701) (2021). Compare variance-limited and resolution-limited regimes. Their mechanisms give a reason to separate data scaling and parameter scaling.

**Eric J. Michaud, Ziming Liu, Uzay Girit and Max Tegmark.** [The Quantization Model of Neural Scaling](https://arxiv.org/abs/2303.13506) (2023). A discrete-skill interpretation of a smooth loss curve. The peak-slot scheduling example adds a particular resource assumption.

**Blake Bordelon, Alexander Atanasov and Cengiz Pehlevan.** [How Feature Learning Can Improve Neural Scaling Laws](https://arxiv.org/abs/2409.17858) (2024). A solvable setting where feature learning, difficulty, data and training time can be distinguished. Its task difficulty is model-specific.

**Alexandra Volkova, Mher Safaryan, Christoph H. Lampert and Dan Alistarh.** [Towards Robust Scaling Laws for Optimizers](https://arxiv.org/abs/2602.07712) (2026). Motivation for fixing the optimizer and training budget when interpreting a measured scaling law. Optimizer comparisons alone cannot identify the best representable loss.

**Pingjie Wang, Zechen Hu, Peiru Yang, Fu Guo and Debing Zhang.** [Smooth Scaling Laws Hide Stepwise Token Learning](https://arxiv.org/abs/2606.29858) (2026). A token-level view of aggregated loss trajectories. Localized learning events need separate evidence before assigning them to a rank barrier.

## Evidence boundaries

- The mathematical notes preserve reconstructed arguments, conditions, dead ends and open questions. The numerical examples for cases A–D are illustrative. The collection contains no trained checkpoints or empirical measurements of its own.
- The graph asymptotics and auxiliary inequalities in the notes are retained with their assumptions. Dedicated primary citations for those results were outside the retained list.
- Bibliographic records use arXiv submission years. The project includes a companion BibTeX file. Public papers are linked externally.
