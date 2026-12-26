# The shelved training proposal

**Status · Historical proposal.** The aim was to separate transient optimization width from the final model width. The active research question has since shifted toward scaling. No training algorithm was implemented or benchmarked.

## Replacement instead of permanent expansion

An additive SwiGLU unit contributes $\phi_i(x)=v_i\,\operatorname{SiLU}(g_i^\top x)(u_i^\top x)$. Hold the kept units fixed and interpolate a selected old block and candidate new block as $(1-s)A+s\widetilde{A}$, $0\le s\le1$. This can be implemented by scaling their output vectors. In the interior both blocks are present. At $s=1$ the old block contributes exactly zero and may be deleted.

Deleting the zero block preserves the endpoint mapping. The training trajectory may have changed that mapping deliberately. There is no implication that an arbitrary pre-existing wide model admits an exact small equivalent.

## A sufficient descent check

On a fixed set of activations $Y=Y_{\mathrm{keep}}+A$, take $G=\nabla_Y L$, $T=A-\eta G$. Given a candidate feature matrix $\widetilde\Phi$, minimize squared error in its output weights using $\widehat{V}=\widetilde\Phi^\dagger T$ and $\widetilde{A}=\widetilde\Phi\widehat{V}$. Define $D=\widetilde{A}-A$ and

$$
\delta=\|A-T\|_F^2-\|\widetilde{A}-T\|_F^2
=-2\eta\langle G,D\rangle-\|D\|_F^2 .
$$

If $L$ has $L_s$-Lipschitz gradient along the entire segment, then

$$
\frac{d}{ds}L(Y+sD)
\le-\frac{\delta}{2\eta}+
\left(sL_s-\frac1{2\eta}\right)\|D\|_F^2.
$$

For $\delta>0$ and $0<\eta\le1/(2L_s)$ this is strictly negative throughout. This is a sufficient test for a **given** candidate. Finding good replacement features remains the hard step.

A conditional convergence argument also required $\delta\ge\alpha_c\eta^2\|G\|_F^2$ at each exchange and a Polyak–Łojasiewicz-type bound $\|G\|_F^2\ge2\mu(L-L_{\mathrm{wide}})$ with the same reference and $\mu>0$. Integrating gives a contraction factor at most $1-\alpha_c\eta\mu$ when the constants give a valid nonnegative factor. Neither uniform candidate quality nor this gradient inequality has been shown for LLM training. The short argument does not account for changing batches, other layers or generalization.

## A dependency diagnostic

Let $P_i$ denote proposed changes on protected outputs, in one common inner-product space. For coefficients $s_i$, the squared change is $s^\top K s$ with $K_{ij}=\langle P_i,P_j\rangle$. If $\sum_i P_i=0$ then $K\mathbf{1}=0$. If in addition all off-diagonal entries are nonpositive, $K$ is a graph Laplacian and

$$
s^\top K s=\sum_{i<j}(-K_{ij})(s_i-s_j)^2.
$$

Zero penalty then forces equality within each connected component. A general Gram matrix need not have this sign pattern. Protecting a linearized observable also need not protect the full nonlinear model.

## Accounting for the 33% illustration

If the feed-forward blocks contain two thirds of the original parameters, their width is halved, their parameter count is proportional to width, and other blocks are unchanged, the fraction removed is $(2/3)(1-1/2)=1/3$. The baseline matters. Removing transient units from a training peak and compressing an existing trained network compare different objects.

This arithmetic supplies an example under a width allocation. It supplies no theoretical ceiling, no latency estimate and no measured lossless compression for any current LLM. The proposal was deprioritized on expected value. Its feasibility and the other two original hypotheses remain open.
