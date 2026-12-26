# A synthetic language that separates three scaling rates

**Theoretical construction.** A fixed-feature attention head predicts a binary answer. We can change how much information remains outside its context, how much score rank is needed to predict the answer, and how much extra rank is needed along a low-loss route. Each rate has its own control. The proof covers approximate targets, arbitrary real score matrices and one nested population per language. It makes no claim about SGD or natural text.

## The result in one example

At context scale $n=2^k$, consider two languages with unresolved entropy proportional to $n^{-0.30}$. They have the following exact rank requirements.

| Language | Endpoint $R_n$ | Extra $B_n$ | Peak $O_n$ | Endpoint exponent | Path exponent |
|---|---:|---:|---:|---:|---:|
| C | $n$ | $n^2$ | $n+n^2$ | 0.30 | 0.15 |
| D | $n^2$ | $n$ | $n+n^2$ | 0.15 | 0.15 |

At $n=64$ both routes need 4,160 dimensions. The finished heads need 64 and 4,096. Even the **entire best path loss curve** is identical at every rank budget where a first scale is affordable. Observing more points on that curve cannot distinguish the two mechanisms.

There is a matched control. Change one context symbol on the three-key examples. Keep the answer law, entropy at every resolution, feature parser, initialization, ambient size and best endpoint fixed. The extra cost disappears. C's exponent rises to 0.30 and D's stays at 0.15. This comparison isolates the contribution of the path restriction inside the model. At the same peak budget of 4,160, C can now use context scale 4,096. D still tops out at 64.

## The theorem and the resource being counted

Choose any $\lambda>0$, $\rho>0$ and $\omega\ge 0$. Write

$$
n=2^k,\quad k=0,1,\ldots,\qquad
r_k=\lceil n^\rho\rceil,\qquad b_k=\lceil n^\omega\rceil.
$$

At a fixed resolution $k$ the head receives frozen query, key and value features of the visible suffix. Its trainable score matrix $M$ is unrestricted apart from rank. The score of key $a$ at query $u$ is $u^\top M a$. Each key has fixed value zero or one. The attention mass on value-one keys is the probability of answer one. Values are supplied separately. The score projections see only the specified query and key coordinates. Thus two keys $(a,0)$ with values $(1,0)$ give logit $u^\top M a$. We count the least possible query/key width, equivalently the rank of $M$ after absorbing the usual attention scale.

Let $L_n$ be population cross-entropy in nats and $H_n=H(Y\mid X_n)$ the conditional entropy of the answer given the suffix. For any fixed $0<\eta<1$, use the same target throughout

$$
G(n)=H_n-H_{2n},\qquad \ell_n=H_n+\eta G(n).
$$

- $R_n$ is the least rank of any matrix meeting $\ell_n$.
- $O_n$ is the least peak rank of a continuous path from $M=0$ with nonincreasing $L_n$ that reaches any matrix meeting $\ell_n$.
- $B_n=O_n-R_n$. The resolution is selected before the path and held fixed.

**Claim.** There is a family of finite-alphabet conditional languages with a common deterministic feature rule and a binary coupling symbol $g$. For a single constant $A>0$ independent of the rates, at every scale,

$$
H_n-H_\infty=A n^{-\lambda},\qquad
R_n=r_k,\qquad O_n=r_k+g b_k,\qquad B_n=g b_k.
$$

The same ranks suffice and are necessary if exact Bayes prediction is required, or if the path must end at minimum rank. For $g=1$ the three doubling estimates in the identification note recover $\lambda$ exactly and $\rho,\omega$ in the limit. For $g=0$ the overhead vanishes and its log slope is undefined. For $\omega=0$ and $g=1$ there is one extra dimension at every scale.

## The grammar

Each example is a left-infinite string of records followed by one binary answer. We score the answer position. The visible suffix contains records $0$ through $k$, with record zero nearest the answer. Further records extend the same example on the left. A fixed finite alphabet and the suffix lengths are specified below.

Choose one of four equally likely sentence types. Three are calibration questions with answers drawn independently at their indicated probabilities. They test how the head uses a shared score matrix. The fourth asks the model to look up a sign at an address. All random choices described as signs take values $+1,-1$ with equal probabilities.

**Lookup.** Put $\beta=1/32$, $q=2^{-\lambda}$ and choose a reveal level $J$ with

$$
\Pr(J=0)=15/16,\qquad
\Pr(J=j)=(1-q)q^{j-1}/16\quad (j\ge1).
$$

Only record $J$ contains the clue. It has a uniform index $i$ in $\{1,\ldots,r_J\}$ and a sign vector $v$ of length $r_J$ independent of $i$, with pairwise independent entries. The probability of answer one is $\sigma(\beta v_i)$, where $\sigma$ is the logistic function. All unmarked fields are independent of this sign. Before seeing the clue, the correct probability is $1/2$. The known short-range mass makes a poor lookup prediction cost more than the allowed error even at the first scale.

**Calibration.** At resolution $k$, record $k$ provides two address sets of respective sizes $r=r_k$ and $b=b_k$, together with fresh sign seeds when needed. Call the sets $P$ and $T$. The first contains the nested lookup coordinates. The second will carry the temporary coordinates. One calibration type checks cross terms, one checks differences within each set, and one uses three keys. The first two have answer probability $1/2$, the last has answer probability $1/3$. Only the three-key type reads $g$.

The grammar deliberately varies the sizes of the two address sets. Why would their sizes equal the costs? In principle the head could reuse one direction for several addresses. We must rule out that possibility. Every entry of the full $(r+b)$-square matrix, including interactions across the sets, is available to the learner.

**Entropy calculation.** Write $h$ for binary entropy and put

$$
C=\log 2-h(\sigma(\beta)),\qquad A=C/64.
$$

A hidden clue costs $C$ nats relative to seeing it. The lookup mass is $1/4$ and $\Pr(J>k)=q^k/16$. The calibration entropies are constant. Hence

$$
H_\infty=\frac{h(\sigma(\beta))+2\log 2+h(1/3)}4,\qquad
H_n-H_\infty=Aq^k,\qquad G(n)=A(1-q)q^k.
$$

Neither the address counts nor the coupling enter these expressions. Varying $\lambda$ changes the depth distribution alone.

## How the head reads a sentence

The following rule works for all the languages. The parser uses only the visible records. It has no adjustable parameters and runs unchanged across choices of the rates. Let $e_i$ denote coordinate $i$ and let $s=256$ be a fixed contrast scale. The context fields are generated by the rules below. Random vectors on different draws use independent seeds. Sign vectors within a draw can use four-wise independence.

**1. Lookup.** A missing clue gives two zero keys and thus probability $1/2$. For a visible clue, zero-pad $v$ into the first $r_J$ positions of $P$, use query $e_i$, and give the head the two keys $\beta v,0$. The predicted logit is $\beta(Mv)_i$. The parser never reads out $v_i$ for the learner.

**2. Cross terms.** Split the active coordinates into $I$ and its complement by fair pairwise independent bits. Let $u$ and $v$ be independent sign vectors supported on $I$ and $I^c$ respectively, with zeros elsewhere. Use the two-key logit $s u^\top Mv$. Disjoint support makes this logit zero for any diagonal matrix.

**3. Within-set differences.** Draw independent sign vectors $u$ and $w$ on all active coordinates. Subtract the mean of $w$ separately on each set to obtain $w^\circ$. With $\odot$ denoting entrywise multiplication, use the two-key logit

$$
s u^\top M(u\odot w^\circ).
$$

This vanishes for matrices of the form $xI_r\oplus zI_b$.

**4. The three-key question.** Use the first coordinate $p$ of $P$ and the first coordinate $a$ of $T$. Take query $u=e_p+e_a$ and keys

$$
g c e_p,\quad -g d e_p,\quad e_a,\qquad
c=\log(49/25),\quad d=\log 25,
$$

with values $0,0,1$. Set $X=u^\top M e_p$ and $Z=u^\top M e_a$. The last attention weight and its logit are

$$
p_3=\frac{e^Z}{e^{gcX}+e^{-gdX}+e^Z},\qquad
\operatorname{logit}p_3=Z-\log 2-f(gX),\qquad
f(t)=\log\frac{e^{ct}+e^{-dt}}2.
$$

The target is $1/3$, so exact calibration means $Z=f(gX)$. The constants give

$$
f(0)=f(1)=0,\qquad
f(1/2)=\log(4/5),\qquad |f'(t)|<4.
$$

This is the mechanism. Both endpoints allow a zero second block. When $g=1$, progress through the middle forces a nonzero response. When $g=0$, the three-key question asks only for $Z=0$. This changes the training landscape while preserving the entire set of Bayes solutions. Exact cross and within-set calibration force the two scalar blocks, exact lookup forces $x=1$, and either three-key condition then forces $z=0$.

## A route that returns all borrowed dimensions

For $0\le t\le1$ follow

$$
M(t)=t I_r\oplus f(gt) I_b.
$$

All three calibration types stay exactly correct. The loss of each visible lookup decreases toward its optimum. Hidden lookups stay at their conditional optimum. This path begins at zero and ends at $I_r\oplus 0_b$, which gives the Bayes probabilities for every visible context.

Strict convexity of $f$ makes $f(t)<0$ on $(0,1)$. The peak is $r+b$ when coupled and $r$ in the control. The factors can be chosen continuously by splitting the absolute diagonal entries into square roots and putting the signs on one side. At the end, deleting the zero block preserves the full score matrix under zero padding. This gives the upper bounds and an exact return.

One route by itself says little about necessity. A low-rank matrix could try to share directions between sets, or a path could sacrifice accuracy on rare contexts. The next two arguments rule out both strategies for the stated loss budget.

## Why mixing coordinates cannot evade the barrier

Write $E=L_n(M)-H_n$ for excess loss at the chosen scale. It is an average of nonnegative conditional KL divergences. Let $x$ and $z$ be the mean diagonals of $M$ on $P$ and $T$. The key uniform estimate is

$$
E\le 1/8192
\quad\Longrightarrow\quad
\|M-(xI_r\oplus zI_b)\|_F<1/160.
$$

The bound has no dependence on $r$ or $b$. Here and below $M$ in a norm estimate means its active principal submatrix if the ambient space has padding.

**Turning loss into a bound on a random score.** Each type contributes conditional mean KL at most $4E\le1/2048$. For a fair binary target and logit $sW$, the divergence is $\phi(sW)=\log\cosh(sW/2)$. By convexity, evenness and monotonicity on nonnegative arguments,

$$
\phi(s\,\mathbb E|W|)\le \mathbb E\phi(sW)\le 1/2048.
$$

Since $\phi(1/8)\ge\log(1+1/512)\ge1/513$, each fair calibration has $\mathbb E|W|<1/(8s)$.

**Cross terms.** Let $F$ be $M$ with its diagonal set to zero. For any fixed rectangular matrix $D$ and two independent sign vectors $u,v$ whose entries within each vector are four-wise independent,

$$
\mathbb E|u^\top Dv|\ \ge\ \|D\|_F/3.
$$

Indeed, the second moment is $\|D\|_F^2$. A linear sign form with coefficients $a$ has fourth moment at most $3\|a\|_2^4$ by expansion. Conditioning on $v$ gives a bound $3\mathbb E\|Dv\|_2^4$ for the bilinear fourth moment. Expanding the squared sum of row squares and applying Cauchy–Schwarz to each pair gives at most $9\|D\|_F^4$ in total. The inequality follows from $\mathbb E|W|\ge(\mathbb EW^2)^{3/2}/(\mathbb EW^4)^{1/2}$ for a nonzero form. For a linear form the analogous factor is $1/\sqrt{3}$.

Apply this to $D=F_{I,I^c}$ conditional on the split. Each ordered off-diagonal pair is selected with probability $1/4$. Therefore $\mathbb E\|D\|_F^2=\|F\|_F^2/4$ and $\mathbb E\|D\|_F\ge\|F\|_F/4$, using $\|D\|_F\le\|F\|_F$. The cross question gives

$$
\|F\|_F\le12\mathbb E|u^\top Mv|<12/(8s).
$$

**Diagonal differences.** Let $a_i=M_{ii}-x$ on $P$ and $a_i=M_{ii}-z$ on $T$. Conditioning on $w$ and averaging over $u$ kills all cross terms and leaves

$$
\mathbb E_u[u^\top M(u\odot w^\circ)\mid w]=a^\top w.
$$

Jensen's inequality and the linear sign bound give $\|a\|_2<\sqrt{3}/(8s)$. Combining the two orthogonal errors gives the asserted Frobenius bound since $\sqrt{144+3}/(8s)<1/160$.

This estimate uses a fixed number of sentence types and fixed weights across all scales. The dense sign features test many coordinates per example. Their individual entries are bounded, while their Euclidean norms can grow.

## The two rank lower bounds

Define the lookup divergence for normalized signed margin $t$ by

$$
D(t)=\operatorname{KL}\big(\operatorname{Ber}(\sigma(\beta))\ \|\ \operatorname{Ber}(\sigma(\beta t))\big).
$$

It is convex, decreases up to $1$ and satisfies $D(0)=C$. On $[0,1]$ its second derivative is between $\beta^2/5$ and $\beta^2/4$, since $\sigma(\beta t)$ lies between $1/2$ and $2/3$. Taylor's formula about $1$ gives

$$
C\le\beta^2/8,\qquad
D(3/5)\ge\frac{\beta^2}{10}(2/5)^2>C/8.
$$

In particular, the starting excess is $(1-q^k/16)C/4\le 1/32768$. Every nonincreasing path stays within the previous estimate.

**An accurate endpoint needs the whole first set.** We prove a stronger statement. Any matrix with $E\le A=C/64$ must have $x>0.51$. Indeed, $A<1/8192$, so if $x\le0.51$, every diagonal entry in $P$ is less than $3/5$. For a visible clue at level $j$, the conditional expected signed margin satisfies

$$
\mathbb E_{i,v}[v_i(Mv)_i\mid J=j]
=\frac{1}{r_j}\sum_{i=1}^{r_j} M_{ii}<3/5.
$$

Here the visible lookup uses the first $r_j$ coordinates. Pairwise independence gives the equality. For either target sign the divergence equals $D(v_i(Mv)_i)$ by symmetry. By Jensen's inequality the mean divergence at each such level is at least $D(3/5)$. Visible lookups have total mass at least $15/64$, so $E>15C/512>A$, a contradiction.

Since $\eta G(n)<A$, every successful endpoint has $x>0.51$. The $P$ submatrix is within operator norm $1/160$ of $xI_r$ and hence invertible. Thus $R_n\ge r$. This lower bound also applies to the uncoupled control.

**An accurate route needs the whole second set simultaneously.** Take $g=1$. At any point with $E\le1/8192$, the three-key divergence is at most $1/2048$. Pinsker's inequality gives $|p_3-1/3|\le1/64$. On $[1/4,3/4]$ the logit derivative is at most $16/3$, so

$$
|Z-f(X)|\le1/12.
$$

The Frobenius estimate gives $|X-x|,|Z-z|\le\sqrt2/160<0.01$. Whenever $|x-1/2|\le0.01$ we have $|X-1/2|<0.02$. Consequently

$$
z\le-\log(5/4)+4(0.02)+1/12+0.01<-1/160.
$$

The smallest singular value of $xI_r\oplus zI_b$ is now greater than $1/160$. Its perturbation $M$ has full active rank $r+b$. Every continuous path from $x=0$ to an endpoint with $x>0.51$ crosses this interval.

This proves necessity even if loss can rise along the way, provided the whole route stays below $H_n+1/8192$. It also covers discrete sequences in that sublevel with successive changes in $x$ of at most $0.02$. Neither a large jump nor an unrestricted restart obeys this argument. In the control, the rank-$r$ route already attains the endpoint lower bound.

## From rank thresholds to a scaling law

A threshold at one loss need not control the best attainable loss at a fixed budget. In this family the stronger estimate above closes that gap. Take a rank budget $N$. Select one resolution before fitting. Minimize loss over all such choices and either all endpoints of rank at most $N$ or all admissible paths of peak rank at most $N$. Denote the respective excesses above $H_\infty$ by $\mathcal E_R(N)$ and $\mathcal E_O(N)$.

For $S=R$ or $O$ define $K_S(N)=\max\{k:S_{2^k}\le N\}$ whenever this set is nonempty. Then

$$
\mathcal E_S(N)=A\,2^{-\lambda K_S(N)}.
$$

Every affordable resolution attains its Bayes loss. At an unaffordable resolution every candidate under the relevant rule has $E>A$, since $E\le A$ would already force the required rank. Such a candidate loses to the first resolution, whose excess over $H_\infty$ is exactly $A$. The largest affordable resolution is optimal. This proves the formula even with approximate fitting allowed.

For $g=1$, inversion gives

$$
\mathcal E_R(N)\asymp N^{-\lambda/\rho},\qquad
\mathcal E_O(N)\asymp N^{-\lambda/\max(\rho,\omega)}.
$$

Here the exponent means $\lim_{N\to\infty}-\log(\mathcal E(N))/\log N$. Dyadic resolution produces staircases. The result does not require a pure power with a convergent prefactor or a smooth local slope.

**Isolating the gap.** The control $g=0$ has exactly the endpoint curve. The change in inverse exponent on turning the coupling on is

$$
\frac{1}{\alpha_{\mathrm{on}}}-\frac{1}{\alpha_{\mathrm{off}}}
=\frac{(\omega-\rho)_+}{\lambda}.
$$

At a fixed budget the exact excess-loss ratio is $2^{\lambda(K_R(N)-K_O(N))}$. This distinguishes a finite-scale penalty from a changed exponent. If $\omega<\rho$, the additional fraction of rank vanishes at matched resolution. At equality the peak is twice the endpoint. Only $\omega>\rho$ changes the exponent. For C and D the entire sequence $r_k+b_k$ is identical, including rounding, while their $r_k$ sequences differ.

## Encoding as one nested language

The generator needs logarithmically many bits per level. For a comparison with any finite upper bound on the exponents, fix a common integer $p\ge\max(1,\rho,\omega)$ across the family. Record $j$ can encode $r_j,b_j$, an optional lookup index and flag, and a constant number of random seeds using $O(p(j+1))$ bits. Record zero also encodes the sentence type and, on three-key sentences, the coupling symbol. These sizes specify the sets of valid addresses. They are data fields read by a common parser. They do not restrict the rank of the candidate matrix.

Here is a finite seed construction. For $m$ signs, select $m$ binary vectors of length $h=\lceil\log_2(2(m+1)^3)\rceil$ in a fixed order, always avoiding all modulo-two sums of at most three previous vectors, including the empty sum. Fewer than $2^h$ choices are forbidden at each step. No set of at most four selected vectors is linearly dependent over the two-element field. Take their dot products modulo two with a uniform $h$-bit seed and map the bits to signs. Each selection of up to four output bits is uniform. Independent calls use independent seeds. This also supplies the split and the lookup signs.

Choose a fixed number $n_0$ of bits large enough for record zero. Allocate $n_0 2^{j-1}$ bits to each record $j\ge1$, increasing the common $n_0$ once so that all fields fit and padding unused positions. The last $n_0 2^k$ bits then contain precisely records $0,\ldots,k$. Packing $n_0$ bits into one token gives the stated $n=2^k$ suffix over a fixed finite alphabet. Equivalently, keep binary tokens and measure context in multiples of $n_0$. The answer is binary. Changing the coupling bit changes just one symbol in record zero. The dyadic parser ignores incomplete outer records.

This defines a single probability law on nested contexts for every fixed choice of the rates and coupling. It is a conditional language with a designated answer position. Stationarity and per-token scoring of the entire prefix are outside the construction.

## A check on the meaning of difficulty

The rates describe a language together with a feature rule and a path class. A change to the parser gives a simple counterexample to interpreting the gap as an intrinsic property of a corpus. Allow a parser to compute the indexed sign $v_i$ itself. Feed a scalar query $1$ and key difference $\beta v_i$ on visible lookups, and use two zero keys when the clue is hidden. Give both fair calibration types two zero keys and the last type three zero keys with one value-one key. The scalar score weight can increase from zero to one monotonically. This gives the same conditional entropy and a Bayes solution at rank one at every resolution. Rank zero misses the matched target already on level-zero lookups.

Thus a parser that implements the lookup internally changes both capacity laws while leaving the information law untouched. This is why the comparison in the theorem keeps the parser fixed. It is also a test for extrapolating the mechanism to an architecture that can learn its own features.

## What is identified

- **Information.** Only the reveal distribution changes when $\lambda$ varies. The conditional entropy is known without training a predictor.
- **Representation.** Varying the number of lookup addresses changes $r_k$. The endpoint and the lower bound work at the same tolerance. A different feature representation could make the task easier.
- **Optimization.** With coupling on, varying the number of auxiliary addresses changes $b_k$ without changing the entropy or minimum endpoint rank. With coupling off, the same auxiliary addresses remain available and no extra rank is required.
- **Training rule.** The result is geometric. The exhibited paths can be followed by a teacher that knows the construction. Gradient descent need not find them. In particular, both factors initialized to zero have zero first derivative in a bilinear factorization. Direct initialization at the optimum or a jump there collapses the gap.
- **Model size.** Rank has a precise interpretation as query/key width here. For a common padded ambient dimension $m_k=2n^p$, allocating two dense $m_k$-by-width factors costs $2m_k$ parameters per unit of width. Unused coordinates cannot defeat a lower bound on the active principal submatrix. For the coupled language the endpoint and path exponents in this accounting become $\lambda/(p+\rho)$ and $\lambda/(p+\max(\rho,\omega))$. For example, with $p=2$ both C and D have a coupled dense-parameter exponent of $0.075$. Turning the coupling off gives $0.10$ for C and $0.075$ for D. The descriptor length, feature computation, other layers, data and optimizer memory are separate costs.

A [second construction](10-bounded-features.md) gives the same exponent transition with sparse, bounded features. It also explains how sharing can eliminate the exact gap in one regime.

The grammar deliberately supplies structure through the contexts. Its purpose is to separate mechanisms with exact controls. Whether an analogous obstruction survives learned features, different initializations and realistic training budgets is an open question.
