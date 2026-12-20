# Experts as Evidence: What Stabilising an Overloaded Mixture-of-Experts Reveals (Overdrive)

**Author:** Vincent Mathieu Malet (Cocofraise) · ORCID [0009-0003-9945-7296](https://orcid.org/0009-0003-9945-7296) · Independent Researcher · cocofraise974@gmail.com
**Status:** v1 — standalone paper. Internal results (small-n, same-lot paired panels),
framed as such. Six blocks, in three movements. The stabilisation, an empirical result: the problem and its
mechanism (§1), the method (§2), stability and the benchmarks (§3). The thesis: the native combination
is one of vectors that compensate one another, suboptimal when read as evidence, with its demonstration
and its measurements (§4). The open fields: the retrained router, the fusion of several models, and why
it is possible (§5). Then the discussion and the limitations (§6). The full ablations and the variants
set aside are in Appendix B. Two kinds of statements are kept apart. The **claims** are the stabilisation: the breakage without correction, its mechanism, the law that holds, and its scope, a guarantee of stability and not of quality. The **precursor designs**, under exploration, are the count of the votes, the compensation along the trajectory, the evidence read in the expert, the composition of evidence and the open fields: their figures are given as obtained, on small samples, and are not claimed.
**Implementation:** training-free retrofit on a frozen MoE model — environment variables, zero
gradient. It lives in a research build of llama.cpp that has not been released.

---

## Abstract

Raising a Mixture-of-Experts' active expert count $k$ at inference time beyond its trained value
(the native top-$k$) is an obvious way to spend more compute per token without touching the
weights — but the weighted combination of expert outputs was never calibrated for a larger $k$:
the signal mass either flattens (each expert barely counts) or gets over-corrected into a cliff.
We propose a single-parameter concentration law, $\gamma = \log_{k_{\text{base}}}(k)$, applied to
the combination weights, which **equals exactly 1 at the native $k$** and grows sub-linearly
beyond it. The original result, on four long questions: under extreme load ($k{=}128$ against a
native $k_{\text{base}}{=}8$, a $16\times$ increase), a **flat** concentration ($\gamma{=}1$, no
reconcentration) breaks the output (degeneration), a **square-root** concentration loops, the
**logarithmic** concentration holds — the only one of the three tested laws whose output stays
usable at this load. A replication on a current 35B model with reasoning enabled (§3.1) confirms
the stability claim: at $k{=}128$ the law keeps 20 of 20 exact-answer items and eight of eight
long answers coherent, where uncorrected overload drops to 11 of 20 and falls into a hard
repetition loop.

Measured on the real router weights and expert outputs (§1.2), the damage is dilution: the outputs
of the selected experts are close to orthogonal, the amplitude of the output depends only on the
**effective** number of experts, and the multiple of the native effective number that best preserves
the model's own output itself follows $\log_{k_{\text{base}}}(k)$. The reference setting of this
paper, the **measured law** (§2), follows from it: an exponent solved **per token** for that target,
completed with a gain — the square root of the same logarithm — that brings the output back to the
native amplitude; under the per-token exponent coherence is kept at $k{=}128$, more evenly (the gain
is measured at 64 experts), and because the weights are then known before any expert is computed,
only the experts that carry weight need to be computed. The number of experts is decided first, from
the router, and the law is applied to that number: at the native count it gives back the native
model, and below or above it the exponent and the gain follow. The redundancy-deflation step first paired with the original law is set aside by the same
measurements (§2.3, Appendix B). The complete law reads the outputs of the experts as displacements,
norm and cosine together; its scalar form, read from the router weights alone, is the approximation that can be
computed before the experts, and most of the measurements ran with it. Finally we
count the outputs of the experts as pieces of evidence at their due share, by their independence
and dependence measured on direction and norm together, with the same count applied to the native
reference (§4.1); offline it moves the output where the dependence is, and on a benchmark the native
model does not solve entirely it has so far moved the score within noise only. The claims of this paper stop before this count: from it onwards, what is reported are precursor designs under exploration, whose figures are given as obtained and are not claimed. Read at equal
model on a text the native model wrote, the overloaded model is slightly surer of its choices, by
about 0.01 in probability, and no temperature reproduces its distribution (§3.2). The native combination is one of vectors that
compensate one another: along the trajectory of a token, once its own step is removed, a native expert
goes the way of the rest of the path in only 33 to 41 % of the cases at the middle layers. And the
router weight is not the best evidence of the relevance of an expert: the position of the input
relative to the keys of the expert, read without any training, predicts it better than the router
weight does for the added experts (rank correlation of 0.12 against 0.08, a difference of +0.04
[+0.03 ; +0.06], out of sample, on a single text); for the native experts the difference is not
established (0.18 against 0.15, +0.04 [−0.01 ; +0.07]). Together, the two pieces of evidence do better
than the router weight alone in both cases (0.14 and 0.20). Predicting is not using: no rule that uses this evidence to choose or to reweight the experts has shown a gain so far. We frame honestly what all of this buys: a **stability guarantee**, not a
universal quality law. On a reasoning benchmark the native model saturates, read in full, the
corrected model converges to the native one without breakage, within one or two problems. Whether
it can answer better than native is for a benchmark the native model does not saturate to decide (§3.3). On such a benchmark, at 16 experts and one run per arm, the law alone solves 68 of 90 problems against 74 for native, and the law with the count in canonical form by pair solves 78; neither difference is established. Nearly all the errors of every arm are reasonings cut at the budget: these scores measure success under that budget (§3.3).

**The paper at a glance.**

| | What | Where |
|---|---|---|
| **Claims** | | |
| Established | Under the logarithmic law, a model overloaded to sixteen times its native number of experts stays coherent where no correction breaks it. The damage is dilution, and the amplitude of the output follows from the effective number of experts. | §1, §3.1 |
| The method | **Measured law**: the exponent is solved per token and completed by a gain that corrects for the number of experts without looking at their directions. The number is decided first and the law applied to it. Only the experts that carry weight are computed. The complete law reads the outputs of the experts at the landing point, norm and cosine together; its scalar form is its approximation on the router. The redundancy deflation of the original recipe is set aside. | §2, Appendix B |
| **Precursor designs, under exploration** | Figures given as obtained, on small samples; not claimed. | |
| Added | The votes of the experts are counted at their due share, by their independence and dependence, the same way for the native reference. Offline, the output moves where the dependence is. On AIME at the native count: 75 and 72 of 90 against 74, within the noise a second draw of native gives (75, seven problems changed). At 16 experts, one run per arm: 68 for the law alone, 78 with the count in canonical form by pair; neither difference is established. | §4, §3.3 |
| Measured at equal model | On a text native wrote, the overloaded model is slightly surer of its choices (about +0.01 in probability at 64 experts) and no temperature reproduces its distribution. On texts written by people the direction is not kept.  | §3.2 |
| Measured offline, on one text | Along the trajectory of a token, the native experts compensate one another. The position of the input relative to the keys of an added expert predicts its relevance better than the router weight (0.12 against 0.08). Seventeen pieces of evidence are worth four independent ones, and their combination gives the same result over four levels as when flat. | §4.4, §5.3 |
| Not yet shown | A gain in capability. On MATH-500, which the native model saturates: convergence to native, no breakage, within one or two problems. On AIME: within noise at the native count, no established difference at 16 experts. Beyond: retraining the router as an overlay, so that each piece of evidence is evaluated on its own. | §3.3, §5.1 |

---

**Place in the series.** This work, the one before it and the one after it start from one observation: a frozen model contains more than its original reading draws from it. None of them changes the weights; each changes the way they are read. *Thinking in Place* (DOI [10.5281/zenodo.24507287](https://doi.org/10.5281/zenodo.24507287)) is the simplest demonstration of it: re-reading in place, with the weights unchanged. This one shows it on the experts of a mixture of experts, read as evidence rather than added up as answers. *A Statistical Model of Reality for Machine Learning: Forward World Modeling, Regression, and Prediction* gives the common method, weighing by evidence, and tests it on physical measurements before applying it to a language model.

**What this paper borrows from the web, and what it is not**. The counting of votes at their due share (§4.1) is the deflation operator in its starting form, link ÷ (1 + overlaps), which is the first-order approximation of the generalised least-squares estimator (§4.2). This paper is neither an implementation of the web of the reality model, nor of its exact solution by blocks of three (k3), exact at convergence (The Deflation Operator, §11). It measures the reason itself on its data: exact inversion reaches the same precision as the canonical form but takes two to four times more noise, and has no unique solution when seventeen pieces of evidence are worth four (§4.4); shrunk towards a table of mean dependence, it becomes the best again (§4.2). Exact on a well-posed system, the solution is useful only if the dependence it is given is too: that is the role of the noise threshold in the web, and of shrinkage here.

## 1. The Problem and Its Mechanism

### 1.1 The Problem of an Inflated Top-k

An MoE router selects $k$ experts per token and combines their outputs with weights derived from
a softmax over routing logits — $k$ is a training-time hyperparameter, baked into the model's
weights. Nothing stops selecting more experts at inference ($k > k_{\text{base}}$): more compute
per token, at fixed weights, no retraining. But the weight distribution the model learned to
combine correctly is the $k_{\text{base}}$-expert one — widening it spreads the same total weight
over more experts, and each expert barely counts: the combined signal is diluted. Left
uncorrected, the signal flattens; corrected naively, it is crushed past some $k$ — a cliff, not a
graceful degradation.

![**Figure 1** — Where the output lands as the number of active experts is multiplied. Measured on Ornith-1.5-35B, on the recording of §1.2: displacement of the layer output from the native one, $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$, norm and direction together, token by token (left: median; right: 90th percentile). At eight times the native count: without correction, 0.69; pure law, exponent and gain fixed (log and √log), 0.44;  measured law (exponent solved per token, §2.1), 0.28; measured law with the angles, 0.28 (0.276); votes at their due share with the measured law and the angles (§4.1), 0.31. Horizontal line: adding a ninth expert to the eight native ones, 0.12.](fig/figO2_signal.svg)

### 1.2 The Mechanism: A Dilution, and a Target

To measure what overload does, we recorded, on the model of §3.1 run
with 64 experts and no correction, the router weights and the raw output of every selected expert
at ten layers spread over the depth, for 436 positions of one text (a prompt and 256 tokens of
the model's own reasoning). Every correction can then be recomputed offline on the real
quantities, for any number of experts up to 64 (the first $k$ of the 64 sorted ones).

**The damage is dilution, and it has a closed form.** The outputs of the selected experts are
close to orthogonal: the mean cosine between two of them is +0.003, 0.02 in absolute value (a
little more among the eight first ones, +0.015). For orthogonal outputs the amplitude of a
weighted sum depends only on how concentrated the weights are. With the effective number of
experts $N_{\text{eff}} = 1 / \sum_i w_i^2$ (weights summing to one), the amplitude of the layer
output relative to the native one is $\sqrt{N_{\text{eff}}^{\text{nat}} / N_{\text{eff}}}$. The
prediction matches the measurement at every layer (0.45 predicted against 0.44 measured, 0.40
against 0.39). That is the mechanism. With no assumption at all, the identity is exact: the output
is the sum of the weighted displacements, $y = \sum_i w_i e_i$, so its squared length is
$w^\top G w$, where $G_{ij} = e_i \cdot e_j$ carries the norm and the cosine of each pair together;
for outputs that are orthogonal and of equal norm, the form above is recovered. The recording
separates the readings: at 64 experts without correction, the amplitude of the output is 0.378 of the
native one in median; the weights alone predict 0.399, the weights and the cosines 0.422, the weights
and the norms without the cosines 0.361, and only norm and cosine together give it exactly. The
outputs of the added experts are indeed shorter than those of the first eight: relative to their mean
norm, the median norm is 0.75 for ranks 9 to 16 and 0.63 for ranks 33 to 64. Reading the angle without
the norm, or the norm without the angle, moves away from the measurement. This identity explains the
dilution; it gives back only the length of the output, and it is not on it that the law sets its
exponent (§2.1). Its effect is read on the point where the layer output lands,
norm and direction together: $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$ moves by 0.37, 0.56 and
0.69 without correction at 16, 32 and 64 experts, where adding a ninth expert to the eight native
ones moves it by 0.12 (Figure 1). $P$ is the step of one layer: it compounds over the forty layers
and over every token generated, and only the measures of §3.2 and the benchmarks of §3.3 read the
whole trajectory.

**The target: the multiple that best preserves the model's own output follows a logarithm.** For each number of
active experts we searched the target multiple of the native effective number for which the
landing point moves least, $P$ in median over the tokens and layers, with the gain of §2.1 applied so
that the amplitude does not decide on its own. The best target follows the logarithm:

| Active experts | 12 | 16 | 24 | 32 | 48 | 64 |
|---|---|---|---|---|---|---|
| Best target (multiple of the native effective number) | 1.2 | 1.4 | 1.7 | 1.9 | 2.2 | 2.4 |
| $\log_8$ of the number of active experts | 1.20 | 1.33 | 1.53 | 1.67 | 1.86 | 2.00 |
| $P$ at the best target | 0.186 | 0.218 | 0.244 | 0.256 | 0.267 | 0.273 |
| $P$ at the target of the logarithm | 0.187 | 0.220 | 0.247 | 0.259 | 0.272 | 0.279 |

The optimum is shallow — at 64 experts, targets from 2.0 to 3.0 stay within 0.007 of it — so this
identifies a zone, in which the logarithm runs, rather than a unique curve; the optimum rises above
the logarithm as the count grows, by a fifth at 64 experts. Without the gain the best target stays
between 1.2 and 1.4 whatever the count, with $P$ at 0.31 at 64 experts: the amplitude lost to
dilution then dominates the displacement, and the target cannot be read.

## 2. The Method

### 2.1 The Law, Brick by Brick

The method is built brick by brick; each brick adds to the modelling what the previous one leaves
aside. The first sets the exponent: a logarithm. The second gives back the amplitude: the square root
of the same logarithm. The third solves the exponent for each token: this is the **measured law**,
the reference setting of this paper. The fourth reads the outputs of the experts at the landing
point, norm and cosine together. §4 adds a fifth, the dependence between experts read on norm and direction together, then
raises the question this reading opens on the nature of the combination. Figure 2 puts the bricks on
one diagram.

![**Figure 2** — The law in one diagram. Left: its two terms against the number of active experts, the logarithm in the base of the native count (the exponent, and the target in effective number of experts) and its square root (the gain) — both 1 at the native count, 2 and 1.41 at 64 experts, 2.33 and 1.53 at 128 —, composed with the crushing by averaging: without correction, averaging over more experts crushes the amplitude of the output (0.75, 0.55 and 0.41 of the native amplitude at 16, 32 and 64 experts, from the effective numbers of §1.2); under the exponent it is held at the inverse of the square root of the logarithm (0.71 at 64 experts, 0.65 at 128), and the gain gives it back: it equals 1 at every load. Right: where the layer output lands, displacement from native, norm and direction together, in median on the recording of §1.2. Without correction, 0.689 at 64 experts; the logarithm alone (fixed exponent, no gain), 0.388; the logarithm and its square root, the same for every token (pure law), 0.441; the law read at the landing point, norm and cosine together (resemblance per pair of experts; offline), 0.277; with the cosines alone, 0.276; its scalar form, read from the router weights alone, 0.279; the votes at their due share, which count the dependence between experts on norm and direction together (§4.1), 0.306. Horizontal line: adding a ninth expert to the eight native ones, 0.12.](fig/figO10_loi.svg)

**First brick: the exponent, a logarithm.** The router weights are reweighted by a power:
$$w'_i = \frac{w_i^{\gamma}}{\sum_j w_j^{\gamma}} \cdot \Big(\sum_j w_j\Big)$$
renormalized to preserve the pre-power weight sum (the model's scale is untouched, only the
distribution's shape is). This operation has another name: the router's weights being a softmax of
its logits, raising them to the power $\gamma$ and renormalising amounts to applying a temperature
$T = 1/\gamma$ to the logits of the $k$ retained experts — a temperature on the router, not on the
model's output. The operation is therefore not what this paper contributes; what it contributes is
the law that sets the exponent, the target in effective number of experts and the gain that goes
with it. The single parameter is the exponent $\gamma$, set by a law rather than
hand-tuned:
$$\gamma = \log_{k_{\text{base}}}(k)$$
where $k_{\text{base}}$ is the model's native $k$. Two properties follow directly from the form: at $k = k_{\text{base}}$, $\gamma = 1$ exactly — the power step is a bit-exact no-op. For
$k > k_{\text{base}}$, $\gamma$ grows, but **sub-linearly** — $\log_8(205) \approx 2.56$, far
below a linear factor $205/8 \approx 25.6$ a naive correction would apply. This gentle growth is
what avoids the cliff that steeper laws hit. 

**The base of the logarithm.** The base of the logarithm is not a constant: it is the number of experts the model activates
natively. It is 8 on the models used here because they activate 8 experts, and would be 4 on a
model that activates 4. Each multiplication of $k$ by $k_{\text{base}}$ adds one to the exponent
($8 \to 1$, $64 \to 2$, $512 \to 3$). The earlier measurements that located the law are
consistent with it: an exponent sweep at $k{=}128$ on 20 exact-answer items gave 15/20 without
correction, 11/20 with $\gamma{=}1$, 20/20 for $\gamma = 1.5$, $2$ and $3$, and 10/20 at
$\gamma{=}4$ — a stable window with a cliff, the logarithmic law ($2.33$) falling inside it and
the square-root law ($4$) on the cliff.

![**Figure 3** — Left: three rules for the exponent. The linear rule and the square-root rule leave the stable window as k grows; the logarithm in the base of the native k stays inside it. Right: the exponent sweep at k = 128 on the earlier model, exact-answer items out of 20; the window runs from about 1.5 to 3, with a cliff at 4.](fig/figO1_law.svg)

**The law is a constant multiplier of the effective number of experts.** The native effective
number is 6.9 (out of 8 selected). Without correction it grows almost like the nominal count:
12.3, 22.6 and 41.8 at 16, 32 and 64 experts, about the power 0.93 of $k$. Under the exponent of the law
alone it becomes 1.48, 1.76 and 1.66 times the native value: the law lets the model use somewhat
less than twice its native effective experts, whatever the overload. This is why the logarithm
in the base of the native count needs no measurement to land correctly — it takes almost the same
value whether experts are counted nominally ($\ln 64 / \ln 8 = 2.00$) or effectively (1.96 in
median on the measured weights).

**Second brick: the gain, the square root of the same logarithm.** The exponent concentrates the shape of the weights; it
leaves the amplitude of the layer output below the native one. The gain restores it:
$$g = \sqrt{\log_{k_{\text{base}}}(k)}$$
applied to the weighted output. Exponent and gain depend only on $k$ and on $k_{\text{base}}$, and
both equal 1 at the native $k$: $\gamma = 2$ and $g = 1.41$ at 64 experts, $\gamma = 2.33$ and
$g = 1.53$ at 128.

Applied as they stand, the same for every token, these two terms are the *pure law*. It rests on two
simplifications: that the exponent brings every token to the same multiple of effective experts, and
that the outputs of the experts are orthogonal. The measurements of §1.2 and §2.1 show that the first
does not hold — under the fixed exponent, at 64 experts, that multiple is 0.87 for the third of the
tokens whose router is most concentrated and 3.75 for the third where it is most spread — and that
the second nearly holds. The *measured law*, the next brick, keeps both terms and lifts the first
simplification: the exponent is solved for each token, and the gain in the square root of the
logarithm then gives back what the exponent took away. The pure law stays close to the measured one
up to 16 experts (landing point $P$ of §1.2: 0.238 against 0.220); beyond, its fixed gain over-corrects and it lands farther than the exponent alone (0.441 against 0.388). The original law carried
the exponent only; the gain came from the measurements.

**Third brick: the measured law.** A single exponent gives the right quantity on average and
distributes it unevenly across tokens. The third brick keeps the quantity and solves it for each
token; with the gain of the second, it comes down to three rules.

> **The measured law.**
>
> 1. **An exponent per token.** The router weights are reweighted by a power and renormalised to an unchanged sum. The exponent $\gamma_t \geq 1$ is solved, for each token and each layer, so that the effective number of experts equals $\rho = \log_{k_{\text{base}}}(k)$ times the native effective number of that same token. The outputs of the experts are read as displacements, norm and cosine together; read from the router weights alone, the same rule gives the scalar form, its approximation.
> 2. **A gain.** The weighted output is multiplied by the square root of $\rho$, which gives back the native amplitude.
> 3. **The number first.** The number $k$ of experts is decided from the router, before any expert is computed; the law is applied to that number, and the experts without weight are skipped (§2.2).
>
> Nothing is tuned: the exponent and the gain depend only on $k$, on $k_{\text{base}}$ and on the router weights. At the native $k$, $\rho = 1$, the exponent and the gain equal 1 and the correction is exactly inactive.

Throughout the paper, **measured law** names this setting. It has three readings, from the most complete
to the simplest: at the landing point, norm and cosine together (the fourth brick, below); with the
cosines alone; and scalar, from the router weights alone, which serves to decide which experts to
compute. Unless stated, the figures of
this paper are those of the scalar reading. "Per-token form" names its exponent alone, without the
gain; "pure law" names the first two bricks applied as they stand, exponent and gain fixed, the same
for every token.

**The per-token form.** We solve the target of §1.2 for each token and
each layer: the exponent $\gamma_t \geq 1$ is the one for which the effective number of experts
of the reweighted distribution equals the native one of that same token multiplied by the
logarithm of the law,
$$N_{\text{eff}}(w^{\gamma_t}) = \log_{k_{\text{base}}}(k) \cdot N_{\text{eff}}^{\text{nat}}.$$
The solution exists and is unique (the effective number decreases strictly with the exponent);
closed-form approximations were tried and rejected, the best one missing the target by a factor
of 1.8. Nothing is applied to the output. At the native $k$ the form is exactly inactive. In the
engine, at 64 experts, the exponents actually chosen have a median of 2.05 — the law gives 2.00 —
and range from 1.50 to 3.32 between the first and last deciles; with a fixed target of 2 they go
from 1.64 in the first layer to 3.08 in layer 35, where the router is flattest. The law is the
central value of the per-token form.

| At 64 experts | Effective experts, multiple of native | $P$, median [P90] | With the gain of the next paragraph |
|---|---|---|---|
| no correction | 6.3 | 0.689 [0.798] | — |
| exponent of the law alone | 1.7 | 0.388 [0.632] | 0.441 [0.774] (gain fixed at √2) |
| law with deflation | 2.1 | 0.541 [0.758] | — |
| per token, target of the logarithm ($\log_8 64 = 2$) | 2.0 | 0.355 [0.469] | 0.279 [0.454] |
| per token, target of 3, for comparison | 3.0 | 0.464 [0.534] | 0.280 [0.443] |
| per token, target of 6, for comparison | 6.0 | 0.663 [0.710] | 0.394 [0.598] |

(Effective experts: median, token by token, of the ratio to the native number. $P$: displacement of
the landing point from the native one, token by token over the ten layers.
Adding a ninth expert to the eight native ones: 0.123 [0.218].)

**The gain.** Engaging more effective experts lowers the amplitude of the layer output by the
square root of the multiple: twice as many gives 0.71 of the native amplitude. Under the per-token
form that multiple is the same for every token and every layer, $\rho = \log_{k_{\text{base}}}(k)$,
so the reduction is one known factor, and the law is completed by the gain that cancels it:
$$w'_i = \rho^{1/2} \cdot \Big(\sum_j w_j\Big) \cdot \frac{w_i^{\gamma_t}}{\sum_j w_j^{\gamma_t}}$$
Both terms, the exponent and the gain, depend only on the number of active experts and on the
native one, with nothing to tune; at the native $k$ both equal 1 and the correction is exactly
inactive. Recomputed on the recording of §1.2, at 16, 32 and 64 active experts, the landing point moves by
0.220, 0.259 and 0.279 with the gain, against 0.235, 0.303 and 0.355 without it. The same law in its pure version — exponent fixed at
$\log_{k_{\text{base}}}(k)$ and gain fixed at its square root, the same for every token — moves
the landing point by 0.191, 0.238, 0.331 and 0.441 at 12, 16, 32 and 64 experts, with a 90th
percentile of 0.77 at 64: up to 16 experts it lands close to the per-token form, beyond it farther
than the exponent without any gain (0.388). The fixed gain multiplies every token by the same
factor, while the effective number the fixed exponent reaches differs from token to token; solving
the exponent per token is what makes the square root of $\log_{k_{\text{base}}}(k)$ the right gain for
each token. The gain does not replace the form: on uncorrected weights it
leaves 0.43. Below the native count the logarithm is under 1 and the same expression lowers the
gain instead of raising it; at six experts the landing point moves by 0.256 with it, 0.275 without
it and 0.263 under plain renormalization, a side we have not run in the engine.

**Why this correction and not another.** Nothing tells in advance, for a given token, which part
of what the added experts bring is noise. The correction must therefore depend on the number of
experts weighed and not on their directions: computed from the router weights alone, before any
expert runs, the gain removes the effect of the count and leaves the rest. Each expert's output
is a displacement of the answer: its norm is the distance it moves it, its direction where to. The
gain fixes neither. The final distance comes from how the displacements of the experts compose:
farther when their directions converge, shorter when they part. That variation is part of where the answer lands,
and it is left alone. A normalization by the router
mass of the native experts, which keeps their weights untouched and adds the others on top, does
not have this property: it lengthens the output of every token, whatever the directions. It treats everything that is added as new
signal. Plain renormalization to a fixed sum makes the opposite assumption, that everything added
is redundant, and lets the signal collapse. The gain by the effective number is the neutral point
between the two.

**Fourth brick: the landing point, norm and cosine together.** The output of an expert is
a displacement of the answer: its norm and its direction cannot be read one without the other, and
taking either away is no longer reading a trajectory. The effective number $1 / \sum_i w_i^2$ reads
the router weights only. With the cosines $C_{ij}$ between the outputs it becomes
$N_{\text{geo}} = (\sum_i w_i)^2 / (w^\top C w)$, which reads the angle and ignores the norm. The
complete reading takes, for each pair of experts, the resemblance at the landing point: the cosine
multiplied by the ratio of the smaller norm to the larger, which equals 1 if and only if the two
outputs land at the same point. This is the $s_{ij}$ of the votes at their due share (§4.1). The
effective number then reads $N_s = (\sum_i w_i)^2 / (w^\top S w)$, where $S$ is the matrix of the
$s_{ij}$, with unit diagonal. It gives back the scalar number when the outputs are orthogonal, whatever
their norms, and $N_{\text{geo}}$ when they have the same norm; $S$ is positive semi-definite (§4.2).
The law and the count of the votes thus read the experts on the same quantity. The law reads as under
the other readings: the exponent is solved per token so that $N_s$ equals
$\log_{k_{\text{base}}}(k)$ times its native value, and the gain is the square root of the ratio of
the effective numbers, again the square root of the logarithm when the target is reached. 

**What the measurement gives.** Measured offline on the recording of §1.2, this reading is stable: at 64 experts the target is reached for 99.8 %
of the tokens, and $N_s$ decreases with the exponent on every token measured. The landing point moves
by 0.2766 in median at 64 experts, against 0.2785 under the scalar form: a difference of −0.0019
[−0.0029 ; −0.0010], and of −0.016 [−0.022 ; −0.006] at the 99th percentile (95 % intervals, resampling
blocks of twenty positions). It cannot be told from the reading with the cosines alone (0.2760;
difference +0.0005 [−0.0003 ; +0.0011]): the outputs are close to orthogonal on this text, and the
norm changes the resemblance of a pair only where the two outputs overlap. These intervals say that
the difference is real on this text, a single one, of 436 positions; they say nothing of another text
or another model. 

**The reading set aside: the length alone.** Another way of reading the two quantities was tried and set aside: replacing $S$ by
the full products $e_i \cdot e_j$. The effective number is then the inverse of the squared length of
the output: it reads the displacements of the experts and gives back only the length of their sum, a
norm alone. Its median is lower (0.266 at 64 experts) and its tail wider (0.660 at the 99th percentile
against 0.609), because the target is not reached for 0.8 % of the tokens. The diagnosis is clear-cut:
in every one of those tokens, the router's first expert has an output shorter than the next seven
(0.35 of their norm in median, against 1.22 elsewhere), so that concentrating the weights on it
shortens the output instead of lengthening it; none has a cosine below −0.2 between its first experts.
Weighing much and moving far are two things, and a reading by the length confuses them. A short
displacement is not a defect: it is the weighting that does not account for it, because the router was
trained to weigh vectors that compensate one another and not pieces of evidence. The brick missing
here is missing by construction; it is the training of the router to that format (§5.1). Moving away
from native is in any case expected of a model that engages more experts than native does: native is
the zero of the scale, not a target. It is this reading, norm and cosine together, that opens what
follows: the retrained router of §5.1 would evaluate each piece of evidence on its own. 

**When each reading is used.** The readings that need the outputs of the experts are computed after them and cannot drive the compute guard of
§2.2. The scalar form has one reason to exist: it is computed from the router alone, before any expert
runs, which is what deciding which experts to compute requires. Once the experts are computed, nothing
requires the approximation. Unless stated, the measurements of this paper ran with the scalar form;
the reading with the cosines ran in the engine at 64 experts, and the reading at the landing point was
measured offline only. Offline, on the
recording of §1.2, two things vary from one row to the next: the exponent, fixed or solved per token,
and the way the gain counts the experts — fixed, read per token from the weights, or read with the
angles:

| Experts | 12 | 16 | 32 | 64 |
|---|---|---|---|---|
| pure: exponent and gain fixed (log, √log) | 0.191 | 0.238 | 0.331 | 0.441 |
| exponent fixed (log), gain read per token from the weights ("nominal", Appendix B) | — | 0.221 | — | 0.313 |
| pure with the angles: exponent fixed (log), gain $\sqrt{N_{\text{geo}} / N_{\text{geo}}^{\text{nat}}}$ | 0.187 | 0.220 | 0.268 | 0.314 |
| measured, scalar effective number (the scalar form above) | 0.187 | 0.220 | 0.259 | 0.279 |
| measured, reading with the cosines | 0.186 | 0.219 | 0.257 | 0.276 |
| measured, read at the landing point per pair, norm and cosine together (the complete law) | 0.186 | 0.219 | 0.257 | 0.277 |
| for comparison: full products, the length alone | 0.187 | 0.216 | 0.250 | 0.266 |
| votes at their due share (§4.1) + measured, geometric | 0.201 | 0.236 | 0.280 | 0.306 |
| 99th percentile: scalar / cosines / landing point per pair / length alone | 0.444 / 0.440 / 0.441 / 0.714 | 0.509 / 0.505 / 0.505 / 0.658 | 0.588 / 0.576 / 0.577 / 0.676 | 0.626 / 0.607 / 0.609 / 0.660 |

($P$ in median unless stated. The bisection always converges; the geometric effective number
decreases with the exponent on every token measured.)

Reading the angles in the gain alone, with the exponent fixed, brings the pure law back near the
measured one up to 16 experts; beyond, it stays at the level of the fixed exponent
with a scalar gain read per token (0.314 against 0.313 at 64, 0.800 against 0.844 at the 99th
percentile). The exponent solved per token is what carries the law past 16 experts. Of the two
simplifications of the pure law (above), it is therefore the single exponent that weighs; assuming the
outputs orthogonal costs almost nothing on this text (0.279 against 0.276 at 64 experts). The geometric
count chooses almost the same exponent, 1.85 against 1.86 in median at 64 experts on the recording (2.05 in
the engine, on another text),
since the outputs are close to orthogonal on this text; where they are not, it lands closer, by
0.019 at the 99th percentile at 64 experts. With the full
products $e_i \cdot e_j$, the gain would bring every token back to the native distance: this is the
reading by the length alone, set aside above. The engine has an option for the
geometric count; at 64 experts it keeps 96.5 % of first choices in common with native, divergence
0.045, the level of the scalar count with the gain (§3.2). Combined with the votes
of §4.1, the geometric count lands where the votes with the scalar count land (0.306 at 64 experts in
both cases, 0.789 against 0.778 at the 99th percentile): the votes already take out of each weight
the share that depends on the others, and counting the angles again in the exponent adds nothing in
median, and moves the tail out by 0.011.

![**Figure 4** — Left: the target for which the landing point moves least, as a multiple of the native effective number of experts, against the number of active experts; it follows the logarithm in the base of the native count, and rises above it as the count grows. Right: displacement of the landing point across depth at 64 experts, median by layer; the single exponent of the law moves it from 0.28 to 0.55 depending on the layer, the exponent solved per token from 0.32 to 0.39, and with the gain from 0.19 to 0.37, with or without the angles in the count. Grey: adding a ninth expert to the eight native ones.](fig/figO5_forme.svg)

### 2.2 Computing Only What Is Used

**The cost is proportional to the experts computed.** On a 12 GB card, with the experts of 20 of
the 40 layers in system memory, the model of §3.1 generates 46 tokens per second natively and 9.5 with
64 experts: about 10 ms per token plus 1.5 ms per expert computed. With 128 experts, and four
more layers in system memory to make room, it generates 4.5. The inference
engine computes every selected expert, whatever its weight. (The throughput figures of the first
draft were taken with the card's memory saturated, a regime in which the driver spills into
shared memory, slows everything several-fold and makes two identical runs differ by 20 %; they
are withdrawn.)

**Skipping an expert.** We mark an expert that is not to be used with a negative identifier, and
the matrix products leave it out: its weights are not read, its output is zero. Against the same
selection computed in full and masked afterwards, the generated text is identical character for
character, and generation is 75 to 85 % faster when about half of the 64 experts are skipped.

**A compute guard.** Skipping requires knowing the weights before the experts are computed.
Deflation made that impossible, since it needs their outputs; the per-token form depends on the
router alone. We then keep the experts, in decreasing order of weight, until a given share of the
energy $\sum_i w_i^2$ is covered — the quantity that sets the amplitude of the output when experts
are orthogonal — and skip the rest. The parameter does not tune quality: it sets how much compute
is accepted for each remaining fraction of the output.

The detail of the guard's levels is in Appendix B. Down to 95 % of the energy, ten experts computed
out of 64 leave the divergence from native at 0.070, against 0.083 with all of them, for 37.5 tokens
per second against 50.5 natively in the same series; at an equal guard, skipping and masking give the
same text. The number of experts computed becomes an output of the form: few for a token whose router
is concentrated, many for a flat one.

**The number first.** Solving the exponent on the whole window and cutting afterwards has a flaw at
an equal budget. At the 94 % guard the eight experts computed carry weights sharpened for a window
of 64, and their effective number is 0.72 times the native one: a sharpened native model, not an
overload. The window acts as a hidden reference. The law does not need it, since it is a function
of the number of experts used. We therefore decide the number first and apply the law to that
number. Starting from the window, the form is solved for $k$ experts (target
$\log_{k_{\text{base}}}(k)$), the guard keeps some of them, the form is solved again on those, and
so on until the guard keeps them all. At eight experts the exponent and the gain equal 1 and the
weights are the native ones. In the engine, on the continuous measure of §3.2: with the number
imposed at eight, 98.6 % of first choices in common with native and a divergence of 0.005; at the
fixed point with a 97 % guard (8.9 experts computed per token in generation, 7 to 10), 98.0 % and
0.013; with a 99 % guard (13.5 experts, 11 to 16), 97.4 % and 0.015. Thirteen experts under this
setting stay closer to native than eight under the earlier one (96.5 % and 0.031 with the gain).
The iteration converges in 7 to 11 rounds. This is the concept the re-examination arrives at: the
number of experts is decided from the router, the law gives the exponent and the gain for that
number, and nothing is tuned to a reference window.

### 2.3 What Was Set Aside: The Redundancy Deflation

One element of the original recipe is no longer in the law. The first recipe reduced, before the
power, the weight of experts correlated with one another, in proportion to their net overlap measured
via signed cosine: an expert that duplicates another was not to count twice. The outputs are close to
orthogonal (§1.2): the penalty is mostly noise, it weighs more on the first eight experts, which carry
the answer, than on the others for 91 % of the tokens, and it is not needed for coherence (§3.2). It
also requires the outputs of all the experts before their weights are known, which rules out skipping
an expert (§2.2), and it was not strictly inactive at the native $k$. The detail is in Appendix B. A
weak deflation, measured on directions and norms together, comes back in §4 as the votes at their due
share.

## 3. Stability and Benchmarks

### 3.1 Extreme Load

**The original result.** Three concentration laws were compared under extreme load ($k{=}128$, sixteen times the native
$k_{\text{base}}{=}8$) on the same model, on the same four questions, 300 tokens each (long enough for compounding
degeneration to show, which a short preview hides): **flat** concentration ($\gamma{=}1$,
no reconcentration), **square-root** concentration ($\gamma \propto \sqrt{k}$), and **logarithmic**
concentration ($\gamma = \log_8(k) \approx 2.33$ at $k{=}128$). The result separates the three laws: the flat law **breaks** (all four answers
degraded), the square-root law **loops** (hard repetition on two of the four), the
**logarithmic law holds** (three of the four coherent; the fourth repeats, in a run made without
repetition penalty — a repetition that did not reappear in the replication below, with or
without penalty). This is a binary result (holds/breaks), not a continuous score — exactly the kind of
signal a small sample can cleanly decide, unlike a fine-grained quality delta that would demand
a large $n$.

This result and the replication below were obtained with the original recipe — the fixed exponent
of the law, preceded by the redundancy deflation (§2.3) — and not with the measured law, whose
per-token form is measured at the same load in §3.2.

**Replication on a current model (November 2026).** The original result was obtained on an earlier, pruned model of the same family, without reasoning
and without repetition penalty. We re-ran the law on a current, unpruned model, with reasoning
enabled.

**Setup.** Ornith-1.5-35B-A3B, a Qwen-hybrid MoE with 256 experts per layer and
$k_{\text{base}}{=}8$, 4-bit quantization (GGUF file "APEX-I-Compact", type Q4_K_M with importance
matrix, tensors in q3_K, q4_K and q6_K, 3.81 bits per weight, 15.4 GiB), temperature 0. Four arms: the native model ($k{=}8$),
the corrected model at $k{=}64$ and $k{=}128$ with the exponent given by the law ($\gamma = 2$
and $2.33$), and uncorrected overload at $k{=}128$. Each arm answers 20 short arithmetic items
with a distracting context and an exact expected number, and four long questions (a Python
function, a Rust function, a history question, a physics question). Every output was read in
full.

| Arm | Exact items | Long answers | Most repeated six-word sequence (reasoning / answer) |
|---|---|---|---|
| native, $k{=}8$ | 20/20 | 4/4 clean | 2 / 2 |
| law, $k{=}64$ | 20/20 | 4/4 coherent | 4 / 2 |
| law, $k{=}128$ | 20/20 | 8/8 coherent | 4 / 2 |
| uncorrected, $k{=}128$ | 11/20 | 3/4 broken | 24 / 14 |

The $k{=}128$ arm under the law was run twice, with and without a repetition penalty; neither run
loops.

**Control.** The corrected arms use the serving recipe of the earlier measurements, which also
contains an attention-side setting. Two further arms at $k{=}128$ separate the two on the exact
items: the law without that setting scores 20/20; the setting without the law scores 11/20, with
the same wrong answers as no correction at all. The effect belongs to the correction of the
expert weights.

![**Figure 5** — Replication on Ornith-1.5-35B, reasoning enabled. Left: exact-answer items out of 20; the law holds the native score at eight and sixteen times the native load, with or without the attention-side setting of the serving recipe, while that setting alone does no better than no correction. Right: number of times the most repeated six-word sequence appears in a long answer.](fig/figO4_replication.svg)

**What uncorrected overload looks like.** The Python function no longer reverses the string and
loses its indentation. The Rust function shrinks to three lines that do not type-check. The
history answer repeats the same five-item list, followed by "Let me think about the causes more",
until the token limit. On the exact items the arithmetic itself fails: "6 × 7 = 37",
"4 − 3 = 2", "8 × 9 = 89". The sentence around the number stays clean and the reasoning is set up
correctly; it is the recalled fact that comes out wrong.

**What the law gives at the same load.** Structured, complete answers of the same kind as the
native model's: a documented function with two alternative implementations and usage examples, a
history answer organised by cause, a comparison table for the physics question. Slips
remain (an example comment shows "oellh" for the reverse of "hello", one Rust variant would not
compile); the native model makes a slip of the same kind. The law holds the model at its native
level; it does not raise it.

![**Figure 6** — Same model, same question, k = 128. Left, no correction: the answer loops until the token limit and the arithmetic fails. Right, under the law: a structured answer and correct arithmetic. Excerpts of the actual outputs.](fig/figO3_sidebyside.svg)

**What this replication does and does not add.** It confirms, on a model anyone can download,
that the law keeps a sixteen-fold overload coherent where no correction does not. It did not
re-run the alternative laws of the original result, whose comparison rests on the earlier model. On this same
model, an earlier measurement at $k{=}64$ isolates the exponent: redundancy deflation with
$\gamma{=}1$ scores 11/20 on the exact items, and 20/20 once the exponent follows the law.

### 3.2 Coherence, Measured Rather Than Scored

**A test that everything passes does not discriminate.** On the 20 exact items of §3.1, at
$k{=}128$, the uncorrected model scores 10 (11 in the run of §3.1), and its failures are all recalled facts in an
otherwise clean sentence ("6 × 7 = 47", "12 × 6 = 66", "8 × 6 = 6"). Every corrected
configuration scores 19 or 20: the exponent of the law alone, the law with deflation, the
per-token form without deflation for targets from 1.5 to 8. This says that stabilising the shape
of the weights is enough to avoid the break, and that deflation is not needed for it. It cannot
rank the configurations that pass: twenty items detect a break, not an erosion.

**A passing score is not the same coherence.** We
therefore measure the model at every token instead of at the final answer: the native model
writes a text (the 20 items and three prose answers, 1,660 tokens), each configuration reads
exactly that text, and at each position we record its next-token distribution — how far it has
moved from the native one, and how sure it remains of its own first choice.

| Configuration at $k{=}128$ | Same first choice as native | Divergence from native | Assurance (probability of its own first choice) | Probability given to the native token, on tokens carrying a digit |
|---|---|---|---|---|
| native, replayed (control) | 100 % | 0.000 | 0.920 | 0.985 |
| per token, target of the logarithm ($\log_8 128 = 2.33$) | 93.0 % | 0.101 | 0.924 | 0.992 |
| exponent of the law alone ($2.33$), no deflation | 93.0 % | 0.110 | 0.913 | 0.968 |
| law with deflation | 92.4 % | 0.147 | 0.912 | 0.953 |
| per token, target of 6, for comparison | 89.3 % | 0.268 | 0.898 | 0.982 |
| no correction | 81.5 % | 0.469 | 0.859 | 0.886 |

(Divergence: Kullback–Leibler, native to configuration, over the ten most probable tokens.)

All the corrected configurations of this table pass the 20-item test, and they are not
equivalent. With a target of 6, the distribution has moved almost three times further from the
native one than at the target of the logarithm, and the model is less sure of itself. The law
with deflation sits in between and loses most on tokens carrying a digit (0.953 against 0.992). The exponent of the law alone, without deflation, does better than with it (0.110 and 0.968) and
stays below the per-token form. At the
target given by the logarithm the assurance is that of the native
model, and on tokens carrying a digit — where overload breaks first — the probability given to the
native token exceeds the one native itself gives it (0.992 against 0.985).
This measure quantifies fidelity to the native model and assurance; it does not say whether a
departure from the native model is an improvement.

**With the gain.** The same measure at 64 active experts, with and without the gain of §2.1:

| Configuration at $k{=}64$ | Same first choice as native | Divergence from native | Same first choice, prose only |
|---|---|---|---|
| per token, everything computed | 93.9 % | 0.083 | 89.4 % |
| the same, with the gain | 96.5 % | 0.042 | 92.5 % |
| per token, guard at 94 % of the energy (§2.2) | 93.6 % | 0.071 | 88.8 % |
| the same, with the gain | 96.5 % | 0.031 | 92.3 % |

The gain halves the divergence from the native model and brings the agreement of first choices to
96.5 %; no configuration without it exceeds 94.2 %, the value of
the 94 % guard with a slot cap (Appendix A), which is not in this table. On tokens carrying a digit nothing moves (the
probability given to the native token stays between 0.984 and 0.992).

![**Figure 7** — Coherence at k = 128, measured at every token of a text written by the native model. Left: divergence of the next-token distribution from the native one. Right: probability the configuration gives to its own first choice, all tokens and tokens carrying a digit. The per-token form at the target given by the logarithm stays at the native level; a larger target passes the 20-item test and is already eroded.](fig/figO6_coherence.svg)

![**Figure 8** — The same measure at 64 experts, for the versions of the law that came after Figure 7: the exponent of the law alone, the law with deflation, the per-token form without and with the gain of §2.1, the number decided first (§2.2) and the votes at their due share (§4.1). Left: divergence from the native distribution. Right: share of first choices in common with native, all tokens (solid) and prose only (light). The gain halves the divergence of the per-token form (0.083 to 0.042); the votes move away from native by design (0.064), which this measure cannot judge. The law with the angles (§2.1), not drawn, is at the level of the number decided first: 96.5 % of first choices in common, divergence 0.045.](fig/figO7_coherence64.svg)

**Certainty at equal model.** Fidelity to native cannot judge a departure; the certainty of the
model in its own choices can be read without a reference, and at equal model — same weights, same
tokenizer, same text, only the routing changed — it compares directly from one arm to the next. On
the same replay, over all 1,660 positions:

| Arm | Probability of its own first choice, against native | Own entropy, against native | $T^*$ | Share of the divergence explained by $T^*$ |
|---|---|---|---|---|
| native, other placement | +0.000 [−0.000 ; +0.001] | −0.001 [−0.001 ; +0.000] | 0.999 | 0.0 % |
| 8, votes at their due share | +0.002 [−0.000 ; +0.004] | −0.002 [−0.006 ; +0.002] | 1.014 | 0.3 % |
| 8, the same, with $c_l$ | +0.003 [+0.001 ; +0.005] | −0.005 [−0.009 ; −0.001] | 1.004 | 0.0 % |
| 64, the law | +0.010 [+0.007 ; +0.013] | −0.027 [−0.034 ; −0.021] | 1.013 | 0.1 % |
| 64, the law with the angles | +0.011 [+0.008 ; +0.014] | −0.033 [−0.040 ; −0.026] | 1.001 | 0.0 % |
| 64, votes at their due share | +0.012 [+0.008 ; +0.016] | −0.035 [−0.042 ; −0.027] | 1.042 | 0.4 % |
| 64, votes and the angles | +0.011 [+0.007 ; +0.015] | −0.033 [−0.041 ; −0.025] | 1.060 | 0.8 % |

(Intervals at 95 %, by resampling blocks of twenty neighbouring positions. Entropy over the ten most
probable tokens, in nats; native: 0.920 and 0.222. $T^*$: the temperature which, applied to the
native distribution, brings it closest to the arm's, by Kullback–Leibler over the ten most probable
tokens.)

The overloaded model is slightly surer of its choices: about +0.01 in probability at 64 experts,
+0.002 to +0.003 at eight, with the same sign for every arm. No temperature reproduces it: the best
one is 1.00 to 1.06 and explains at most 0.8 % of the divergence from native. The shift is not located
at the positions where native hesitates: sorted by native's certainty it appears there, sorted by the
arm's it reverses, and sorted by the mean of the two it is absent, which is what sorting alone
produces. The text is native's own. On texts written by people, read the same way over the hundred
most probable tokens, the direction is not kept: at 64 experts the own entropy rises on code (0.075
to 0.088–0.091) and does not move on mathematics solutions (0.389 to 0.371–0.389).

### 3.3 On Reasoning Benchmarks: Stability Is Not Quality

Stability is not quality. Same-lot paired comparisons (same judge, same questions, responses
from several configurations seen side by side — the only method that isolates a level effect
from judge-to-judge contrast noise) give a mixed picture, not a triumph: on code and factual
tasks — near-binary correctness, already close to the ceiling at native $k$ — the extra experts
do not pay off, and a poorly-tuned exponent can actively hurt (an overly aggressive $\gamma$
produces a rigid, instruction-breaking correction that leaves the requested register). On open,
creative generation, an early panel on the earlier model suggested that the extra experts add a
signal — roughly $15\%$ less residual error than a more modest budget under the same law, on five
questions. It has not been replicated and we do not rely on it. An exponent that *stabilizes* the
distribution has no reason to *add information* where there is none to add.

**On a benchmark the native model saturates: convergence, no breakage.** Seventy-five level-5
MATH-500 problems with a numerical answer, reasoning enabled with a budget of 6,000 reasoning
tokens, temperature 0, one run per arm, without the serving engine's reasoning-loop guard, which
cut sound reasoning short and penalised every arm: the 31 problems on which it had fired in at
least one arm were run again with the guard disabled, and on the other 44 it never fired. Every
output was read in full and graded blind as solid, fragile or wrong. The native model answers all
75 correctly (72 / 3 / 0), so this benchmark cannot show a gain: it shows whether a correction
breaks the model. Under the per-token form with the gain of §2.1 — the logarithm and the square root
of the logarithm — and a guard at 94 % of the energy that computes about as many experts as native:
71 / 1 / 3; without the gain, 70 / 2 / 3. The gain brings the output closer to the native one (§3.2),
and the answers stay at the native level within one or two problems; an exact McNemar test gives
p = 0.25, which does not separate them from noise. Nothing breaks — where overload without
correction falls to about half (11 and 10 of 20 exact items at $k{=}128$, §3.1 and §3.2). What remains are slips — a
misread figure, a wrong derivative, a division carried out wrongly — the kind of recalled fact on
which overload breaks first (§3.1). The variants in which the target follows the concentration of the router do not do better (Appendix B). These arms also
predate the correction of §2.2: at the native budget they engage fewer effective experts than native,
so they did not test a real overload. The exponent solved for the effective-number target with
the number decided first (§2.2), which lands closer offline (§4.3), has not run on this benchmark; on
AIME it has run at the native count and at 16 experts (below).

We do not read the native count as a ceiling: the router designates many more relevant experts
than it activates (§1.2), and we have not yet found how to exploit them. Whether the corrected model
can answer better than native is what a benchmark the native model does not saturate has to
decide.

**On a benchmark the native model does not solve entirely.** Ninety AIME problems (2022 to 2024,
integer answers), on the model file of §3.1, reasoning enabled with a budget of 12,000 reasoning tokens, temperature 0, without
the reasoning-loop guard, one run per arm. The native model solves 74 of them. The first arms below run the number-first setting of §2.2 with the number imposed at eight, where the exponent and the gain equal 1: they differ from the native model by the count of §4.1 and by the computation path. The last four run sixteen experts, selected directly by the router: the measured law alone, the law counted with the angles (§2.1), then the law with the count of §4.1 in two of its forms.

| Arm, 90 AIME problems | Correct | Gained / lost | McNemar | Tokens/s |
|---|---|---|---|---|
| native | 74 | — | — | 45.5 |
| votes, $c_l$ | 75 | 5 / 4 | p = 1.0 | 23.3 |
| votes, no $c_l$ | 72 | 4 / 6 | p = 0.75 | 23.2 |
| native, other placement | 75 | 4 / 3 | p = 1.0 | 38.8 |
| 16 experts, the law alone | 68 | 2 / 8 | p = 0.11 | 25.9 |
| 16 experts, the law counted with the angles | 71 | 2 / 5 | p = 0.45 | 25.8 |
| 16 experts, law and votes, positive parts | 71 | 5 / 8 | p = 0.58 | 26.1 |
| 16 experts, law and votes, canonical form by pair | 78 | 4 / 0 | p = 0.12 | 24.8 |

(Votes: counted at their due share. Gained / lost: problems the arm solves and native does not, and
the reverse. McNemar: exact two-sided test on those problems. The arm with the other placement is the native model with
the experts of 21 layers in system memory instead of 20: the same computation in another order of
additions, a second draw of the native model. In the two arms with votes at 16 experts, the redundancy of an expert is the sum of the positive parts of its resemblances with the others, or the sum of their absolute values, pair by pair, which is the canonical form by pair. The arm with the law alone runs the direct path of §2.2, with the gain of the law; the two arms with votes run the count after the experts, with the gain measured on the token: between them and the law alone, more than the count changes. The arm with the angles runs that same operation, with the same gain, without the count.)

One problem more or two fewer is within noise. Seven of the nine problems that change under the
votes with $c_l$ are answers of about 13,000 tokens whose reasoning reached the budget; there, at
temperature 0, a change of one bit in the logits sends a long trajectory elsewhere, and a single run
of the native model is itself one draw. The second draw measures it: moving the experts of one layer
to system memory changes seven problems and gives 75. The votes change nine and ten. At the native
count they sit at the noise floor of the native model itself. Holding quality under this
perturbation is a serious test: the model takes, at every layer and after composition, a change of
reading of a quarter to a third of an expert (§4.3), and the measured quality stays at the native level. 

**What this benchmark measures.** It has to be stated first: success under a budget of 12,000 reasoning tokens. Over the eight arms of the table, 319 of the 720 reasonings reach that budget, 36 to 43 per arm, and they carry 130 of the 136 errors. When the reasoning finishes, every arm is right within one problem (395 of 401 in all). The differences between arms are therefore decided on answers given at the cut, from an unfinished reasoning, and a larger budget would move them. It would not help the reasonings that go round in circles. Counting as such those where at least a tenth of the text is made of twenty-word blocks repeated three times or more, they are 42 of the 319 cut reasonings: 4 and 8 for the two draws of native, 6 and 7 for the votes at the native count, 4 for the law alone, 5 with the angles, 6 with the positive parts and 2 with the canonical form; 8 of them still end on the right answer. The other cut reasonings are long, not circular. 

**At 16 experts.** The picture is not settled. The law alone solves 68, two problems gained and eight lost; counted with the angles, 71, two gained and five lost; with the count by positive parts, 71; with the canonical form by pair, 78, four gained and none lost. None of these differences from native is established (p from 0.11 to 0.58). Each arm is a single run, scored automatically, and its outputs have not been re-read in full. The 78 is also the highest of several arms. Problem by problem, three of its four gains are problems the second draw of native solves too, and it loses none of the 71 problems that both draws of native solve, where the law alone loses seven. From one arm to another rather than against native, the canonical form solves ten problems the law alone does not and loses none (exact McNemar test, p = 0.002), seven and none against the law counted with the angles (p = 0.02), nine and two against the positive parts (p = 0.065). These are the only differences of this table above the noise. They were looked for after the results. The first mixes the count with the computation path and the gain (see the note under the table), and the arm that removes that doubt has not run; the second does not, since those two arms run the same operation with the same gain. It shows an arm that loses nothing, not a gain in capability; a second draw of it, and the same arms at other numbers of experts, would decide. These arms also separate stability from quality: at 16 experts the law alone keeps 97.5 % of first choices in common with native on the replay measure of §3.2, and still solves six problems fewer.

At 64 experts the arms generate at 6.4 tokens per second, most of the added experts in system
memory, against 45 natively, and below the 9.5 of §2.2, recorded without these correction steps; an
AIME run then takes about thirty hours. One run, under the law
with the angles, was stopped at 19 of the 90 problems: 15 correct, against 16 for native on the
same 19 (one gained, two lost). This does not separate it from native.

The re-examination of the law (§1 and §2) does not change this. It shows how to engage more experts without
distorting the model's output, and how to pay only for the ones that count; whether the experts
so engaged improve the answers is a separate question, which the measures of §3.2 are not built to
answer.

## 4. The Thesis: Vectors That Compensate One Another, and Evidence

*Status of this part: a thesis and precursor designs, under exploration. The demonstration rests on pieces established elsewhere; the measurements are first figures, given as obtained and not claimed.*

### 4.1 The Count

Fifth brick: the dependence between experts, read on norm and direction together. The count comes
first, then its demonstration and its measurements; the question it opens on the nature of the
combination — a sum of vectors that compensate one another, or an estimate from pieces of evidence —
closes this block (§4.4).

**What the gain assumes.** The gain of §2.1 counts the experts weighed as independent pieces of
evidence: it reads the router weights alone, which is exact when the outputs are orthogonal. They
are close to orthogonal, not orthogonal. The first experts move the answer partly in the same
direction (mean cosine +0.015, §1.2), and the native combination moves it 5 % farther than
independent experts would (11 % on the squared distance, 46 % at the first layer). The experts were trained together, eight at a time, to compose the
answer with the router's weights; the compensation they learned is fixed in the weights, and is
therefore an average over inputs. If the output of the layer is a statistical estimate, each expert
is a piece of evidence, and should count according to its share of independence and of dependence
on the others. We call this counting the votes at their due share. The statistical justification of this count is derived in §4.2.

**The count.** Resemblance is measured on the output vectors, direction and norm together:
$$s_{ij} = \frac{e_i \cdot e_j}{\max(|e_i|^2, |e_j|^2)}$$
which is the cosine scaled by the ratio of the smaller norm to the larger, so that a short
displacement in the direction of a long one is not counted as a duplicate. The net dependence of
expert $i$ on the experts recruited is $R_i = |\sum_{j \neq i} s_{ij}|$, and its weight becomes
$w_i / (1 + R_i)$. An orthogonal vote ($R_i = 0$) keeps its weight; a redundant vote keeps the share
that is not redundant. The count is applied the same way everywhere: the reference effective number
$N_{\text{ref}}$ is that of the native experts recounted with the same rule, the exponent is solved
so that the effective number equals $\log_{k_{\text{base}}}(k) \cdot N_{\text{ref}}$, and the gain
is $\sqrt{N_{\text{eff}} / N_{\text{ref}}}$. At the native count the exponent and the gain equal 1,
and only the count changes. The count needs the outputs of the experts, so it runs after they are
computed; the number of experts is still decided beforehand, from the router (§2.2).

**What it changes at the native count.** Recounted, the native output moves the answer 1.2 % less
far in median. What the composition of the directions adds to the distance travelled is conserved:
relative to the native one it is 1.000 ± 0.004 at every number of experts, with the count and
without it. A calibrated variant keeps the average compensation the model learned and corrects only
its variation from token to token: a constant per layer, $c_l$, the median ratio of the native
distance to the recounted one, measured once at eight experts (1.051 at the first layer, 1.006 to
1.013 elsewhere). Learned on half of the positions and judged on the other half at
the landing point, norm and direction together, it leaves the output at 0.0405 from the native point
in median at eight experts, against 0.0416 without it, and tightens the tail: 0.074 against 0.078 at
the 90th percentile, 0.117 against 0.126 at the 99th (400 random splits of the positions, judged both
ways; the median and the 99th percentile fall in all of them). Learned and judged on the same half,
it gives the same figures to within 0.0001.

### 4.2 The Demonstration

**The demonstration.** The problem is that of estimating a point from several separate estimates
that are not perfectly independent, taking the confidence of each into account.
No piece of what follows is new: the estimator is that of generalised least squares [10], the
positivity of the loss is the Cauchy–Schwarz inequality, the shrinkage is the best linear predictor of
a quantity measured with noise, and the validity of the dependence matrix is the Schur product
theorem. We write them out for the object of this paper; what the paper adds to them is their
measurement on a MoE. Suppose that at a
layer, for a token, the right output is a vector $t$, and
that each expert brings a piece of evidence for it,
$$e_i = a_i\,t + n_i$$
where $a_i$ is the share of signal it carries and $n_i$ its error. Each expert thus gives an
estimate of the point, $x_i = e_i / a_i$, with error $n_i / a_i$. The errors of the experts depend on
one another; let $S_t$ be the matrix of that dependence for this token, with unit diagonal. The
covariance $V$ of the estimation errors is that of $S_t$, each term divided by $a_i a_j$: its
diagonal carries the confidence of each estimate, $a_i^2$, which is the inverse of its variance, and
the rest their dependence. The minimum-variance linear unbiased estimator of the point is
$$\hat t = \sum_i u_i\,x_i, \qquad u = \frac{V^{-1}\mathbf{1}}{\mathbf{1}^\top V^{-1} \mathbf{1}}, \qquad \operatorname{var}(\hat t) = \frac{1}{\mathbf{1}^\top V^{-1} \mathbf{1}}$$
whose denominator is the total confidence: the sum of the confidences when the estimates are
independent, that of a single one when they are identical. Written on the outputs $e_i$, with
$v_i = u_i / a_i$, it is the combination of weights $v$ whose signal-to-noise ratio is the largest,
$$Q(v) = \frac{(v \cdot a)^2}{v^\top S_t\, v}$$
It is maximal for
$$v^* \propto S_t^{-1} a, \qquad Q^* = a^\top S_t^{-1} a$$
which is the generalised least-squares estimator, and $Q^*$ is the total confidence above. Combining at best estimators whose errors are
correlated is a classical result of ensemble methods: the generalised ensemble method of Perrone and
Cooper [10] gives its optimal weights in closed form. To first order in the
dependence, this optimum reads
$$v^*_i \approx \frac{a_i}{1 + R_i}, \qquad R_i = \sum_{j \neq i} s_{ij}\,\frac{a_j}{a_i}$$
the weight the expert would have if it were alone, divided by one plus its overlap with the others.
Each overlap is scaled by the shares of signal, $a_j / a_i$, the square root of the ratio of the
confidences: repeating an estimate surer than oneself counts for more than repeating a less sure one.
The form is exact, and no longer only to first order, when the overlap $R_i$ is the same for all
experts, $a$ then being an eigenvector of $S_t$. It never returns a negative weight as long as $R_i$
stays above −1, which the exact inversion does not guarantee: on the recording, the exact optimum
gives a negative weight to an expert in 0.5 % of the positions. Taken with the signed overlap, it
loses there 0.02 % of the optimum in median and 1.2 % at the 99th percentile. When the shares of
signal are comparable, the ratio is 1 and $R_i$ is the sum of the $s_{ij}$: this is the form of the
votes at their due share of §4.1, where the router weight stands for the share of signal.

The native router has learned one compensation only, that of the mean dependence $S_m$: its weights
$w$ are at best optimal for it, that is $a = S_m w$. For a token whose dependence is $S_t = S_m + D$,
the loss of these fixed weights against the optimum is, to second order in $D$,
$$1 - \frac{Q(w)}{Q^*} \approx \frac{(w^\top D\, S_m^{-1} D\, w)\,(w^\top S_m w) - (w^\top D\, w)^2}{(w^\top S_m w)^2} \;\geq\; 0, \qquad D = S_t - S_m$$
Positivity is the Cauchy–Schwarz inequality. In this model the reading by evidence therefore does,
token by token, at least as well as the mean compensation, and strictly better as soon as the
dependence of the token departs from the mean otherwise than by a scale factor. **The gain is
proportional to the square of the deviation between the dependence of the token and the mean
dependence.**

**In figures, on the recording.** We take for $S_t$ the resemblance $s_{ij}$ of §4.1 between the eight
native experts, and for $S_m$ its mean over the layer, on the recording of §1.2 (ten layers, 4,360
positions). The loss of the fixed weights is 0.35 % of the optimum in median, 0.57 % in mean, 1.2 % at
the 90th percentile and 4 % at the 99th; 1.6 % in median at the first layer, 0.2 to 0.5 % elsewhere.
The ratio of the exact loss to its
second-order value is 0.99 in median, from 0.90 to 1.06 from the first to the last decile, and the
slope on logarithmic scales is 1.91 for a predicted 2 (Figure 9). This agreement checks that the
second-order expansion holds on these data; it does not test the model of evidence, since the exact
loss and its expansion are computed from the same $S_t$ and $S_m$. What the recording contributes is
the size of the deviations $D$, and the fact that real tokens stay in the regime where the expansion
holds. The votes of §4.1 recover part of it:
quality rises for 87 % of the positions, by 0.16 % of the optimum in median, judged in sample (see below). The predicted gain is
therefore a fraction of a percent per layer: the size of an effect a benchmark does not separate from
noise (§3.3).

![**Figure 9** — The demonstration of §4.2, in figures, on the recording of §1.2 (eight native experts, ten layers, 4,360 positions). Left: loss of quality of the fixed weights against the optimum, one point per token and layer, against the deviation between the dependence of the token and the mean dependence (logarithmic scales); the line is the second-order prediction, loss = deviation squared, and the large dots are the medians of ten equal groups of positions. Right: by layer, in median, what there is to gain (the loss of the fixed weights, in percent of the optimum) and what the votes at their due share recover of it.](fig/figO9_preuve.svg)

**What it establishes, and what it does not.** In the evidence model, the estimate each layer returns
is better under this reading, and the computation gives its size. It does not establish that the
frozen model returns a better answer: it bears on one layer, and that the following layers, trained on
the native combination, make use of a better estimate is the hypothesis of the retrained router. It rests on assumptions, several of which can be tested.

*The confusion between signal and error.* The derivation wants the dependence of the errors $n_i$; we
measure the resemblance of the outputs $e_i$, signal and error together. If two experts resemble each
other because both carry the right signal $t$, counting them as one removes signal. Nothing, at frozen
weights, separates the two: this is the most direct reason to retrain the router so that it evaluates
each piece of evidence alone.

*One realisation is not a covariance.* The derivation wants the covariance of the errors, which is an
expectation; on one token only one realisation of the outputs is observed. The resemblance measured on
one half of the output coordinates, drawn at random, agrees with that of the other half at a
correlation of 0.45 only. Brought back to the whole vector, twice as long, that correlation gives a
reliability of 0.62 (Spearman–Brown correction): on one token, close to 40 % of $s_{ij}$ is measurement
noise. The figures
above judge each count against the very resemblance that set its weights, and so do not penalise that
noise. Judged out of sample — the weights set on one half of the coordinates, the quality read on the
other — the counts rank differently:

| Count of the dependence | In sample: positions improved, mean gain | Out of sample: positions improved, mean gain |
|---|---|---|
| signed sum (the first-order optimum at equal shares of signal) | 90.9 %, +0.39 % | 43.9 %, +0.01 % |
| absolute value of the sum (the count of §4.1) | 83.8 %, +0.29 % | 48.0 %, +0.06 % |
| sum of the positive parts | 92.2 %, +0.35 % | 55.6 %, +0.10 % |
| sum of the absolute values per pair (canonical form) | 74.1 %, +0.22 % | 53.9 %, +0.10 % |
| form of the estimator, overlap scaled by the shares of signal: signed sum | 100.0 %, +0.64 % | 52.2 %, +0.13 % |
| form of the estimator: sum of the positive parts | 99.1 %, +0.55 % | 63.9 %, +0.23 % |
| form of the estimator: canonical form | 72.6 %, +0.33 % | 55.0 %, +0.18 % |

(Gains in percent of the optimum, measured on one half of the coordinates.) The theoretical optimum,
which takes the dependence with its sign, loses almost all its gain as soon as measurement noise
counts; the two counts that never give weight back to an expert, the sum of the positive parts and the
canonical form, end level (+0.10 %) and ahead of the other two. A dependence counted as positive acts
as a regularisation: it keeps noise from inflating a weight. Between these two counts, the
out-of-sample measure does not decide. The last three rows take the form of the estimator: the share
of signal $a_i$ in the numerator and each overlap scaled by the shares of signal, with $a = S_m w$ as
the model assumes. Out of sample, the gain goes from +0.10 % to +0.23 % of the optimum with the
positive parts (difference on the same positions +0.13 % [+0.11 ; +0.15], 95 % interval) and from
+0.10 % to +0.18 % in canonical form (+0.08 % [+0.06 ; +0.10]); the order between those two is not
established. The two halves of the form hold only together: the share of signal in the numerator
without the ratio does worse than the router weight (−0.07 % and −0.05 %), and the ratio taken on the
router weights gives +0.09 % and −0.03 %. These figures come from a single text. The covariance itself is a corpus statistic: a table of mean dependence per
pair of experts, measured before generation, is its proper estimate (below); it filters that noise,
which the measure on a single token undergoes. 

**The rigorous form.** It is a shrinkage estimator between the two: the table, clean but the same for every token, and the measure on the token, adaptive
but noisy. The resemblance measured on a token is the true dependence plus a measurement noise; the
best linear predictor of the true dependence therefore shrinks the measured deviation from the table
by a factor λ equal to its reliability, the share of the variance of that deviation that is not noise,
$$\tilde s_{ij} = \bar s_{ij} + \lambda\,(s_{ij} - \bar s_{ij})$$
and the estimator of the demonstration applies to this shrunk dependence: the exact inversion, of
which the first-order form is the approximation and the sum of the positive parts a variant that
never gives weight back to an expert. λ is measured without the target, from the agreement of the
deviation from the table between two halves of the coordinates, on calibration positions: 0.47 in
median at eight experts, 0.33 at 16 and 0.17 at 64. The noise adds up over the pairs, and the reliable
share falls as the number of experts rises. 

The measurement that follows is out of sample in positions and in coordinates: the table and λ are set on one half of the positions, the weights on three
quarters of the coordinates, and the quality is read on the last quarter, for three draws of the
splits. In percent of the optimum, at 8, 16 and 64 experts, the count without the ratio gains +0.14,
+0.16 and +0.05; the form of the estimator on the raw resemblance +0.28, +0.42 and −0.30; on the
shrunk resemblance, +0.26, +0.39 and +0.38 with the positive parts, +0.26, +0.39 and +0.40 with the
signed sum, +0.31, +0.49 and +0.59 by exact inversion. Shrunk, the form with the positive parts
improves 77 % of the positions at eight experts and 87 % at 64, and does better than the count without
the ratio in the thirty pairs of layer and draw at every number of experts from 8 to 64 (at 64
experts: +0.32 % [+0.27 ; +0.38], 95 % interval). It no longer concentrates the weights: their
effective number is 40.8 at 64 experts, against 41.7 for the router and 33.9 on the raw resemblance.
The exact inversion gives a negative weight to an expert in 0.3 % of the positions at eight experts
and 2.7 % at 64; without shrinkage, in 38 %. With the table alone, λ zero, the gain is zero. Bounding
the ratio of the shares of signal at 1 removes close to half of the gain. Between the signed sum, the positive
parts and the exact inversion, these measurements do not decide: they are judged within the evidence
model, on a single text, with a table by expert rank and not by identity.

*The case of one piece of evidence per part.* The inequality is proven when all the experts estimate
the same target. In the general case of one piece of evidence per part, positivity still holds — an
optimal linear estimator dominates any estimator with fixed weights — but the second-order formula is
not proven again here.

*The diagonal.* Taking $S_t$ with unit diagonal assumes errors of equal variance from one expert to
the next, or a variance already carried by $a_i$. The derivation holds for a general covariance; the
figures make that simplification. Moreover, $s_{ij}$ is not a correlation in the usual sense: it is
the cosine of the two outputs multiplied by the ratio of the smaller norm to the larger, whereas a
correlation is scale-invariant. Two experts of the same direction and different norms therefore count
only partly as dependent; this is intended — only the same landing point means identity (§4.1) — but it
moves $S_t$ away from a correlation matrix. It remains a valid dependence matrix, which the
demonstration assumes: $S_t$ is positive semi-definite, as the entrywise product of the matrix of
cosines, which is a Gram matrix, and of the ratio of the smaller squared norm to the larger, which is
itself a positive kernel; on the recording, its smallest eigenvalue does not fall below 0.51.

*The mean compensation.* We assume the weights of the router optimal for the mean dependence of the
layer. Correcting only the deviation from that mean, instead of the whole dependence, recovers 0.20 %
of the optimum in median, that is 64 % of the loss.

### 4.3 What the Count Moves

**Where the output lands, measured offline.** The norm and the direction of a layer output together
set the point where it lands, and a small change in either moves that point a long way: a cosine of
0.999 is already a displacement of 4.5 %. We therefore measure the displacement of the landing
point, $P = |y - y_{\text{nat}}| / |y_{\text{nat}}|$, token by token and layer by layer, without
separating norm and angle. The native output is the zero of this scale, not a target. As a yardstick
of ordinary deformation, adding the ninth expert to the eight native ones moves the landing point by
0.123 in median, and removing the eighth by 0.147. The recording is that of §1.2: 64 experts
computed without correction, ten layers, one text. $P$ is the step of one layer; it compounds over
the depth and over the tokens generated. The table gives the votes at the native count, then the measured law with and without the votes;
the fourteen rows, fixed exponent included, are in Appendix B.

| Setting | Experts | $P$, median [P90] | P99 | Ratio to the yardstick |
|---|---|---|---|---|
| votes | 8 | 0.042 [0.079] | 0.125 | 0.32 |
| votes, $c_l$ | 8 | 0.041 [0.074] | 0.116 | 0.31 |
| **measured law** (scalar reading) | 16 | 0.220 [0.369] | 0.509 | 1.72 |
| votes, on the measured law | 16 | 0.235 [0.389] | 0.556 | 1.87 |
| **measured law** (scalar reading) | 64 | 0.279 [0.454] | 0.626 | 2.19 |
| votes, on the measured law | 64 | 0.306 [0.503] | 0.778 | 2.45 |

("Votes": counted at their due share. Ratio to the yardstick: median, token by token, of $P$ over
the displacement caused by the ninth expert.)

These figures check the mechanism; they do not judge it. At eight experts the count moves the
landing point by 0.042 in median — 0.32 of what one added expert does, at every layer and every
token, compounded over the trajectory — and it moves it where the dependence is:
0.024 on the tenth of the tokens whose native experts overlap least, 0.087 on the tenth that overlap
most, a rank correlation of +0.70 with the overlap where the two yardsticks give −0.21 and −0.25.
The constant $c_l$ brings the most overlapping tenth from 0.087 to 0.075 and the first layer from
0.079 to 0.070. Under overload without the count, the landing point moves less on tokens whose
experts overlap (rank correlation −0.34 at 16 experts, −0.39 at 64), as redundancy implies; with
the count it moves more there (from 0.175 to 0.240 on the most overlapping tenth at 16 experts).
Solving the exponent per token lands closer than the nominal exponent at 64 experts, 0.279 against
0.313 in median and 0.63 against 0.84 at the 99th percentile, and the same at 16. None of this says
whether a displacement is a gain: the experts added under overload were not trained to compose with
the native eight, and a landing point away from the native one is a departure, not an error. Only a
benchmark judges its direction (§3.3).

The recording has two limits. Its inputs come from a model run with 64 experts and no correction,
not from the native model. And the output it measures is the mixture of the routed experts, without
the shared expert this model adds to it, and without the residual stream to which the layer output
is added: the point where the layer as a whole lands is not in it.

**On the stream.** A second recording runs the native model and computes 64 experts at every layer
without letting them change the trajectory, so that every arm is read on the native stream; it
keeps the residual stream and the shared expert. At layer 0 the engine's output matches the offline
formula, count and $c_l$ included, to within one ten-thousandth. The routed mixture weighs 0.205 of the layer
output $h$ (residual, shared expert and mixture), the shared expert 0.129. Measured on the whole
layer, $|y_{\text{arm}} - y_{\text{nat}}| / |h|$, in median over layers 0, 3, 7, …, 39:

| Arm | Landing point on the mixture | Landing point on the layer | Relative to a ninth expert |
|---|---|---|---|
| ninth expert added (yardstick) | 0.137 | 0.0268 | 1.00 |
| 8, votes at their due share | 0.037 | 0.0074 | 0.26 |
| 8, the same, with $c_l$ | 0.037 | 0.0074 | 0.26 |
| 16, without the count | 0.247 | 0.0482 | 1.75 |
| 16, votes at their due share | 0.261 | 0.0507 | 1.88 |
| 64, without the count | 0.308 | 0.0607 | 2.21 |
| 64, votes at their due share | 0.336 | 0.0659 | 2.44 |

At the native count the votes move the layer a quarter of what one added expert does; at 64 experts
the law moves it a little over twice that, and the votes a little further, as a correction outside
the mean should. These are single-layer displacements; over depth and tokens they compound, and
only a benchmark judges them.

**In the engine.** The forced replay of §3.2, as a guard against breakage and not as a measure of
quality:

| 64 experts selected, number imposed | Same first choice as native | Divergence from native |
|---|---|---|
| 8, without the count | 98.6 % | 0.0049 |
| 8, votes at their due share | 98.0 % | 0.0078 |
| 8, the same, with $c_l$ | 98.2 % | 0.0081 |
| 16, without the count | 97.3 % | 0.023 |
| 16, votes at their due share | 97.0 % | 0.032 |
| 64, without the count | 96.5 % | 0.042 |
| 64, votes at their due share | 95.8 % | 0.064 |

At eight experts without the count, the exponent and the gain equal 1 and the weights are the
native ones; the 1.4 % of first choices that still differ come from the computation path, which a
second setting reaching the native weights by another route confirms (98.7 % and 0.0049). Nothing
breaks. As implemented, the count costs throughput: it runs on the processor, layer by layer, after
the experts. The path that selects 64 experts and keeps eight generates 32 tokens per second in a
short test where native generates 47.5; with the count, 23.3 over the AIME run of §3.3, against 45.5
natively. The engine has not been optimised for it.

### 4.4 The Compensation Measured, and the Evidence Read in the Expert

**Why count the votes.** The router was trained together with the experts,
on eight weighted vectors. Without any correction the model therefore gives an answer that is right
on average: the compensation between experts was learned once, for all inputs, and it is fixed in
the weights. Counting the votes at their due share holds that this compensation is not optimal away
from the average case — where the experts of a token depend on each other more, or less, than
usual, a fixed compensation miscounts them. The step beyond this paper is to retrain the router as
an overlay, with the experts frozen: to go from a router that weighs compensated vectors to one that
evaluates each piece of evidence on its own, the independence between them being measured
afterwards by the count of §4.1. The combination would then be statistically right by construction,
and our hypothesis is that it is this combination that carries the overload best. It has not been
tested. 

**Neighbouring works.** Neighbouring works act on the same dependence through training and leave the aggregation as
it is: [13] penalises the squared cosine between the activations of the experts kept for the same
token, [14] proposes training the expert outputs towards an orthogonal basis, and the survey [12]
reports a correlation penalty added to the error of the mixture of experts. In what we have read of
them, none changes the weighted sum, and none reads the norm together with the cosine. 

**The compensation, measured along the trajectory.** This compensation can be measured along the trajectory of a token. The output of a layer is the entry point of the next
one, and the sum of the steps makes the trajectory; taking as destination the state of the stream at
the last recorded layer, the composed step of a layer covers a positive share of the remaining path at
90 to 99 % of the positions from layer 11 on. But once its own step is removed, a native expert goes
the way of the rest of the path in only 33 to 41 % of the cases at layers 7 to 23, and the less so the
more the router weighs it (rank correlation from −0.09 to −0.29). The added experts, computed without
being written into the stream, go that way in 54 to 66 % of the cases from layer 11 on. These figures
come from a single text.

**What the measurements already say.** Counting the votes at their due share is reading the output of
a layer as an estimate from pieces of evidence that depend more or less on one another, and not as a
sum of weighted vectors. At the native count, this change of reading moves the landing point of each
layer by a quarter to a third of what one added expert does (§4.3), and it compounds over the forty
layers. The measured quality stays at the native level (§3.3). The network therefore tolerates this
reading, which is the condition for a retrained router, experts frozen, to be able to make use of it.
The starting point of such a training is at the native level: on texts written by people, the
prediction loss of the recounted model (votes with $c_l$) cannot be told from the native one — +0.007
nat [−0.019 ; +0.034] on mathematics solutions, +0.003 [−0.004 ; +0.011] on code, 95 % intervals — and
on AIME it solves 75 and 72 problems against 74. The count can therefore be active from the first
step, with no catch-up phase.
That there is a capacity to draw from it is not shown here.

**Three readings, from the sum of vectors to evidence.** The combination of a layer can read its
experts in three ways, from the least to the most informed:

| Reading | What it knows | When |
|---|---|---|
| router of vectors (the native model) | one weight per expert | before the experts |
| pairwise table | the mean dependence of each pair of experts, measured on a corpus | before the experts |
| count on the outputs (§4.1) | the actual dependence of the experts on this token | after the experts |

A router of vectors is a first-order model: the weight of an expert does not depend on those chosen
with it. A table of mean dependence per pair adds the second order,
$$w_i = \frac{q_i}{1 + \sum_{j \in K,\, j \neq i} \bar{s}_{ij}}$$
where $K$ is the set of experts chosen for this token: the same expert weighs differently depending on
its neighbours, which a router alone cannot express. The table depends only on the identity of the
experts chosen; it is therefore read before they are computed, costs one memory lookup and can drive
the guard of §2.2. It captures only the stable part of the dependence, the part that belongs to the
pair; the part that belongs to the token stays with the count on the outputs. In the demonstration
above, it replaces the mean dependence of the layer by that of the chosen set, and the deviation $D$
whose square is the loss is reduced accordingly. Which part of the dependence belongs to the pair, and
which to the token, is not measured here: the recording does not keep the identity of the experts.

**One objection: the router does not see the outputs of the experts.** It computes its weights
before them and so cannot know their dependence on this token, retrained or not. The pairwise table
answers it for the stable part; for the rest, the count remains a step after the experts. 

**The evidence read in the expert.** A piece of evidence can also be read in the expert itself, on its input and before its output. Each hidden unit of an expert reads the input
along one direction, its key; an expert has 512 of them. We replayed the experts offline from the
recorded stream and the weights of the model (outputs reproduced to within 2 %) and measured where
the entry point falls relative to the keys of each expert: angle to the nearest key, number of nearby
keys, share of the input contained in the space of the keys, clustering of the nearby keys, strength
of the nearby keys, sixteen measures in all. The relevance of an expert is the share of the remaining
path that its step covers, without its own step for the native experts. 

**Redundancy, and weighting in two levels.** These measures are highly redundant: with the router weight, the seventeen pieces of evidence are worth 3.3 independent ones for
the eight native experts and 4.0 for the added experts. Deduplicated by the canonical form and then
weighted with the router weight, and judged out of sample over six layers (rank correlation with the
relevance, median of the layers), they give 0.20 for the native experts and 0.14 for the added
experts, against 0.15 and 0.08 for the router weight alone. The evidence read in the expert does
better on its own than that of the router for the added experts (0.12, a difference of +0.04
[+0.03 ; +0.06], 95 % interval by resampling blocks of positions); for the native experts the
difference is not established (0.18, +0.04 [−0.01 ; +0.07]). Together they do better than the router
alone in both cases (+0.06 [+0.05 ; +0.08] and +0.05 [+0.01 ; +0.08]). Predicting is not using: no rule that uses this evidence to choose or to reweight the experts has shown a gain so far. With weights set on the
statement of the problem and judged on the reasoning written by the model, then the reverse, the
order holds for the added experts (0.11 and 0.10 for the evidence of the expert, 0.09 and 0.06 for
the router) and not for the native experts. 

**Why the native form does not carry beyond its frame.** For the native experts, it is not the evidence of the expert that is weaker, it is the router that is stronger: its link with the relevance is 0.15
for the eight experts it has learned to weigh and 0.08 for those it has never written, and the
evidence of the expert adds about as much to it in both cases. The router therefore already does part
of this work for the native experts, but in a form that holds only within the balance of the eight:
trained on the error of the blended output, each expert cancels the residual left by the others, and
what is asked of one changes as soon as another changes [11]. This form does not carry beyond its
frame: adding experts hits a wall [2], removing some requires recalibrating the gain [1], and the
written experts go against the rest of the path at the middle layers. A piece of evidence holds for
the expert alone, and is counted the same way whether some are added or removed. 

**Canonical form or exact inversion.** The evidence of the expert and that of the router overlap little (0.11 to 0.15), and
the weighting gives 62 to 70 % of the weight to the evidence of the expert. Without deduplication, the
mean of the same pieces of evidence gives 0.17 and 0.10. The exact inversion reaches the same
precision as the canonical form (0.20 and 0.15), but it takes 2.6 to 4 times more from the noise, and
its weights bear no relation from one layer to the next (resemblance of 0.00 against 0.76 for the
canonical form, added experts): with seventeen pieces of evidence for four independent ones, it has no
unique solution. For the added experts the function is the same at every layer; for the native
experts it is not, the link of the router weight with the relevance changing sign from one layer to
the next. Reading the keys requires the first of the three products of the expert, not its output.
These measurements come from a single text of 440 positions, the relevance there is a progress along
the trajectory and not a benchmark result, and for the native experts it mixes the rightness of the
expert and the compensation by the others.

## 5. The Open Fields

*Status of this part: open fields. Nothing here is claimed; what has been measured is stated as such.*

### 5.1 Retraining the Router

The native combination does not carry beyond its frame (§4.4). The next step is to retrain the router as an overlay, with the experts frozen, so that it evaluates each piece of evidence on its own. Three objections come first, with the statement of that retraining.

**Three objections to the retraining.** *Asking each expert to estimate the whole target takes its specialisation away.* A MoE composes
complementary pieces: the native combination goes only 5 % farther than independent experts would
(§4.1), so the evidence model describes today only that shared part. The form to aim for is not that
each expert aims at everything, but one piece of evidence per part,
$$e_i = A_i\,t + n_i$$
where $A_i$ is the part of the target the expert sees. Disjoint parts compose as they do today;
overlapping parts are deduplicated on their overlap. Composition and specialisation are kept, and the
case of the demonstration, where all aim at the whole target, is the special case.

*The target is not observed.* The derivation only needs it to exist. A training has to say what each
expert is evidence of; this is the open question of this part. 

**The statement.** Its statement goes back to the original paper on mixtures of experts [11]. Trained on the error of the blended output, each expert has to cancel the residual
left by the others, and this coupling makes them cooperate: this is the format of the MoEs of language
models. Trained on its own error weighted by its probability, or on the likelihood of a mixture of
Gaussians, each expert has to produce the whole output and not a residual, and the router weight
becomes a probability. [11] thereby makes the experts compete until a single one answers; the
statement aimed at here keeps several answers and fuses them. The router has 21 million parameters
(40 layers of 2,048 by 256), against 805 million per layer for the experts. With the experts frozen, the task is to
learn, for each expert, the read-out that makes its output an estimate of the target of the layer, and
for the router the confidence of each estimate; the overlap of the errors is held by the pairwise
table and by the count, and the aggregation is the estimator of the demonstration. 

**End to end: the form aimed at, and what it requires.** Trained layer by layer, this statement needs a target for each layer, which remains to be defined. Trained end to end,
it does not: the router alone, with the experts frozen, is fitted on the prediction loss of the model,
the aggregation of the demonstration being active during training, and the final loss stands for the
target. This is the form aimed at in the end. It requires the model in full precision, about 70 GB,
and the gradient through its forty layers, for 21 million fitted parameters: on the order of one
80 GB card for a few hours. All the measurements of this paper were made on a single 12 GB card with
64 GB of memory, which does not allow it; this training is therefore not done here. The paper
provides its statement, the form of the aggregation and the procedure for calibrating the table and λ.
The experiment is open to whoever has those means, and we would gladly carry it out with them.

*The gain of an ensemble saturates.* Adding evidence lowers the variance of the estimate down to a
floor, the correlation of their errors. It is a bound on the gain, which the optimal count reaches
without crossing it, not an objection to the reading.

The protocol, the data and the result on quality, with the count of §4.1 applied to the retrained router, are a possible follow-up.

### 5.2 Fusing Several Language Models

One step further, the same format applies above the model: several language models fused as the experts are here. It is an online fusion: it happens at inference and leaves the weights of each model untouched, unlike a merging of the weights. Each model plays the part of an expert, with an external piece of evidence, that of a router or a judge that predicts its relevance, an internal one, what it reads of its own situation as the expert reads its keys, and an overlap with the others to deduplicate. Sibling models, coming from the same training, are highly redundant: this is the case where counting the evidence at its due share weighs the most. Two things change at that level. The outputs of two models live in the same space only if they are siblings; otherwise their overlap is measured on their token distributions. And the internal evidence of a whole model remains to be defined. None of this is measured here, and we have not surveyed the existing work on ensembles and routing of language models; it is a possible follow-up, open as well.

### 5.3 Why It Is Possible

What links the three subjects of this paper, the overload of a MoE, the retrained
router and the fusion of several models, is that statistical evidence is a common frame of reference.
A vector has a meaning only in its own space, and two different spaces do not combine. A piece of
evidence comes down to two quantities, its link with the target and its overlap with the others,
whatever the object that carries it: a hidden unit, an expert, a layer, a model. An aggregation of
evidence is itself a piece of evidence, with its link and its overlap, so that the same operator
applies at the level above without any change: the combination is fractal. We have measured it up to
four levels, on the same evidence. Combined in clusters of three, repeated until a single one is left
(three levels), or by families and then with the router weight (four levels), they give the same link
with the relevance as when treated at once, to within 0.008, without taking more from the noise
(0.001 to 0.011), and the result depends little on the partition into clusters (standard deviation of
0.002 to 0.006). 

Three conditions remain to be met for this to hold at every level. First, a common target, against which the link is measured. We took
here the progress along the trajectory, which stands for it. Second, each level must give evidence.
The present experts write vectors that compensate one another. These vectors combine poorly, but
each is already a piece of evidence, which can be read without retraining the model: this is what the
count of the votes and the reading of the keys do. That evidence is imperfect, because it mixes what
the expert brings and what the others compensate. Retraining the router would give clean evidence.
Third, the error added at each level must stay small when levels are chained. We have not measured
it beyond four levels, nor on levels of a different nature.

## 6. Discussion and Limitations

### 6.1 Scope: Combination, Not Selection

A neighboring, more tempting mechanism was tested and removed: applying the same
redundancy-deflation logic not to the combination weights but to the expert **choice** itself
(re-scoring routing logits before the top-k to favor novelty over redundancy). Isolated by
ablation, this mechanism is the only tested component that **broke** the output systematically
(off-topic drift, loops), while combination alone (deflation + logarithmic concentration)
remained coherent under the same conditions. This paper's law applies **exclusively to the
weighting of already-selected experts** — it never touches which experts are chosen.

### 6.2 Related Work, Found Afterwards

We came across the works below only after the measurements of this paper had been made, and
arrived at some of their points independently. We read that convergence as a confirmation of
their findings: two routes, on different questions, that lead to the same diagnosis make it more
likely to be right. On the diagnosis shared with Chen and Yao, the published statement is theirs.

**The combination is calibrated for the trained $k$.** Chen and Yao [1] reach, from the other
direction, the diagnosis of §1.1 and §1.2: the usual renormalization of the selected weights ties the
gain of the expert branch to the $k$ used in training, and the degradation seen when $k$ is changed
at inference mixes two effects, the loss of experts and a miscalibrated gain. They *lower* $k$,
without training, on a model of the same geometry as ours (Qwen3.6-35B-A3B, 256 experts, native
$k{=}8$): they compute $k_1$ experts but normalize their weights by the router mass of the first
$k_2 \geq k_1$, which restores the trained gain and lets them compute four experts instead of eight
for a small loss. Their mechanism is the one the compute guard of §2.2 reaches from the other side:
compute few experts, and take their gain from a larger set than the one computed. What differs is
what fixes that gain. They normalize by the router mass of a reference set chosen for each pair
$(k_1, k_2)$, which moves the output of every token the same way whatever the experts bring; the
first version of our guard had the same kind of hidden reference in its window (§2.2). The
correction of §2.1 takes neither a reference set nor a reference window: it is computed from the
effective number of experts weighed, and leaves the norm free to move with the evidence. Alongside their result, this paper describes the geometry behind the
diagnosis — near-orthogonal
expert outputs, an amplitude set by the effective number of experts, the logarithm as the multiple
that best preserves the native output — and the per-token form with its compute guard.

**Raising $k$ hits a wall.** Elastic MoE [2] names the failure we describe in §1.1 and §3.1, an
"inference-time scaling wall": performance degrades soon after $k$ is raised beyond its trained
value. It attributes it to a lack of learned collaboration between experts and removes it by
post-training, after which performance grows with $k$ up to two or three times the trained value.
The law of this paper lifts that wall for stability without any training, up to sixteen times the
native $k$ on the trials of §3.1: where uncorrected overload falls to 11 exact items of 20 and loops, the
corrected model keeps 20 of 20 and coherent long answers. It attributes the wall to dilution (§1.2). It
does not claim the gain in performance that [2] obtains by post-training (§3.3).

**A number of experts per token.** Varying the count per token was proposed with a trained router
— a threshold on the router mass [3], learned gating [4], experts that compute nothing [5] — and,
without training, to compute *fewer* experts than native: an elbow in the sorted router weights
[6], expert skipping at a global budget [7], a count per layer [8], and pruning combined with the
replacement of the weakest expert, tuned on calibration data [9]. In §2.2 the count is an output of
the per-token form and of the guard; it can fall below the native one or exceed it. The
replacement of [9] improves reasoning while changing which experts are chosen, where the novelty
re-scoring of §6.1 broke the output: the two act on selection in different ways, and the scope of
this paper stays the combination. The training-free methods above keep the usual renormalization
of the kept weights to a fixed sum [6, 7], or a reference mass [1]; in what we have read of them,
none corrects for the number of experts independently of their directions.

### 6.3 Limitations

Small-n, one model, paired internal panels — not a public-benchmark result. The optimal
exponent's peak was precisely located at only one intermediate $k$ ($k{=}24$, $\gamma \approx
1.6$) and does not cleanly separate from $\log_8$ at that scale — it is the extreme-load test
($k{=}128$) that discriminates the logarithmic law from the alternatives, not fine-tuning at
moderate load. The improvement on creative generation (about 15 % less residual error) rests on five
questions and has not been replicated. Stability
under long agentic use (thousands of tokens, reasoning loops) at elevated $k$ has not been
validated as rigorously as short generation — a moderately inflated $k$ proved unstable in real
agentic use despite holding up in short tests, which is why we default back to native $k$ in
production, keeping inflated $k$ as an opt-in mode for open, non-agentic generation.

The replication of §3.1 covers one model and small samples (20 exact items and four long questions
per arm). The reasoning benchmarks of §3.3 are one run per arm on one model, and some reasoning still
reaches the budget (6,000 tokens on MATH-500, 12,000 on AIME); on AIME one or two problems more or less are
within noise. The gain of §2.1 has been run in the engine with 64 selected experts and, on AIME, with 16 (§3.3); for 16 and 32 active experts within a window of 64 it is recomputed offline. The number-first setting of §2.2 has run on AIME
with the number imposed at eight, and at 64 experts on 19 problems; the measured law has run there with sixteen selected experts, alone and with the count, one run per arm; elsewhere it is measured for
coherence only. Several effects reported here are of a few percent; on a frozen
model that is the range in which answers change, and none of them is dismissed as negligible.

The geometry of §1.2 and §2.1 rests on one text of 436 positions, at ten layers of one model, and on
the 64 first experts: nothing beyond 64 active experts was recorded, and the targets quoted for
128 are those of the logarithm, not measured optima. The optimum of §1.2 is shallow. The per-token
form has been run at $k{=}64$ and $k{=}128$; with all 256 experts active it has only been
started, not measured. The 20 items of §3.2 are simple arithmetic and detect a break; the
continuous measure covers 1,660 tokens of one run. The guard of §2.2 is measured at 64 experts, on one
card and one placement (the experts of 20 layers in system memory); its throughputs change by a
few tokens per second from one series to the next (45 to 50.5 natively). The cap on slots assumes that no token keeps more
experts than the cap, and the largest count was recorded on four questions only. In prose, at $k{=}128$, the agreement with the
native model falls to 88 % even at the target given by the logarithm, and the measure cannot tell
an erosion from an equally valid wording.

The count of §4.1 rests on the same recording, one text at ten layers, and
its constant $c_l$ is measured on that text. The measurement of the landing point on the first recording covers the
mixture of the routed experts; the second, a text of 440 tokens, gives it on the whole layer. A displacement measured offline is a
departure from the native model, not a quality.

The demonstration of §4.2 is made in an evidence model, at one layer; its figures come from the eight
native experts of the recording of §1.2.

The certainty of §3.2 is read on one replay of 1,660 tokens written by native, and on 884 positions
per text for the texts written by people.

**What this paper assembles, and what in-depth measurement has to complete.** The building blocks of
the reading by evidence are not new, and we do not prove them again. Combining at best estimators
whose errors are correlated is an established result of ensemble methods [10], where the diversity of
an ensemble is written as the covariance between its members [18]. The optimal linear fusion of two
estimates requires their cross-covariances, and fusing them as if they were independent underestimates
the error; cooperative localisation has drawn conservative fusions from it [15]. Satellite positioning
weights its measurements by the inverse of their covariance matrix, the condition under which weighted
least squares is the minimum-variance linear unbiased estimator, and the geometry of the satellites
sets the precision there [17]. Correlated observations are worth fewer independent ones, their
effective number, which for one and the same correlation ρ between all of them is n / (1 + (n − 1) ρ)
[16]; the canonical form reduces to it when all the overlaps are equal. Training each expert to produce
the whole output rather than a residual goes back to [11]. 

What this paper brings is the place where these blocks are laid, the aggregation of an already trained MoE, and first measurements. The
stability under overload is measured on benchmarks (§3.1 to §3.3). The rest is measured offline, on a text
of 440 positions and ten layers out of forty: the form of the estimator on the shrunk resemblance gains
0.26 to 0.40 % of the optimum from 8 to 64 experts; at the middle layers, only 33 to 41 % of the native
experts go the way of the rest of the trajectory; the evidence read on the keys of an added expert
predicts its relevance at 0.12 against 0.08 for the router weight; seventeen pieces of evidence are
worth four independent ones; and up to four levels of combination give the same result as one to
within 0.008. These figures establish that the effects exist and give their order of magnitude, not their
extent. In-depth measurement comes as a complement: other texts and other models, all the layers, the
relevance read on the final answer rather than on the trajectory, the model actually running under the
weighting by evidence, levels of a different nature, and end-to-end training.

### References

[1] X. Chen, H. Yao. *Training-Free Halving of Activated Experts in Fine-Grained
Mixture-of-Experts Models.* arXiv:2609.04575.
[2] N. Gu, Z. Zhang, Y. Feng, et al. *Elastic MoE: Unlocking the Inference-Time Scalability of
Mixture-of-Experts.* arXiv:2509.21892.
[3] Q. Huang, Z. An, N. Zhuang, et al. *Harder Task Needs More Experts: Dynamic Routing in MoE
Models.* ACL 2024.
[4] Y. Guo, Z. Cheng, X. Tang, Z. Tu, T. Lin. *Dynamic Mixture of Experts: An Auto-Tuning Approach
for Efficient Transformer Models.* arXiv:2405.14297.
[5] Z. Zeng, Y. Miao, H. Gao, H. Zhang, Z. Deng. *AdaMoE: Token-Adaptive Routing with Null Experts
for Mixture-of-Experts Language Models.* arXiv:2406.13233.
[6] R. Pan, R. Liu, D. Fang, A. Andrei, R. Wu. *Elbow-Based MoE Routing: A Training-Free Inference
Time Plugin for Expert Selection.* arXiv:2608.04401.
[7] Z. Xu, Z. Zhao, X. Hu, et al. *ACE: Adaptive Calibration-Free Expert Skipping for MoE-based
LLMs.* arXiv:2609.05228.
[8] K. T. Chitty-Venkata, S. Madireddy, M. Emani, V. Vishwanath. *LExI: Layer-Adaptive Active
Experts for Efficient MoE Model Inference.* arXiv:2509.02753.
[9] Y. Chen, P. Wang, Y. Shao, N. Zeng, C. Xu, J. Cheng. *Ban&Pick: Enhancing Performance and
Efficiency of MoE-LLMs via Smarter Routing.* arXiv:2509.06346.
[10] M. P. Perrone, L. N. Cooper. *When Networks Disagree: Ensemble Methods for Hybrid Neural
Networks.* In R. J. Mammone (ed.), *Neural Networks for Speech and Image Processing*,
Chapman-Hall, 1993.
[11] R. A. Jacobs, M. I. Jordan, S. J. Nowlan, G. E. Hinton. *Adaptive Mixtures of Local Experts.*
Neural Computation 3, 79–87, 1991.
[12] S. Masoudnia, R. Ebrahimpour. *Mixture of experts: a literature survey.* Artificial Intelligence
Review, 2012, doi:10.1007/s10462-012-9338-y.
[13] R. Hu, Y. Cao, B. Kong, M. Sun, K. Yuan. *Synergistic Intra- and Cross-Layer Regularization
Losses for MoE Expert Specialization.* arXiv:2602.14159.
[14] Y. Su, Y. Liu. *Variational Inference, Entropy, and Orthogonality: A Unified Theory of
Mixture-of-Experts.* arXiv:2601.03577.
[15] C. Cros, P.-O. Amblard, C. Prieur, J.-F. Da Rocha. *Optimality of Split Covariance Intersection
Fusion.* arXiv:2307.14741.
[16] S. I. Watson. *Efficient design of geographically-defined clusters with spatial
autocorrelation.* Journal of Applied Statistics 49(13), 3300–3318, 2021.
[17] P.-H. Lee, H. Leib. *A Machine Learning Framework for Weighted Least Squares GNSS Positioning
based on Activation Functions.* arXiv:2605.21461.
[18] G. Brown, J. L. Wyatt, P. Tiňo. *Managing Diversity in Regression Ensembles.* Journal of
Machine Learning Research 6, 1621–1650, 2005.

## Appendix A. Where the Time Goes at an Equal Budget

This appendix details the throughput measurements summarised in §2.2. They were taken with the
earlier setting, in which the exponent is solved on the whole window before the guard.

**Solving the exponent on the card.** The per-token exponent is a bisection on a few hundred
numbers. Run on the processor, it forces a round trip per layer; written as one operation on the
card, it brings the number of processor-card hand-offs per token from 122 to 42 and the throughput
at the 95 % guard from 30 to 37.5 tokens per second. Forty-two is also the count of the native
setting, which pays one hand-off per layer held in system memory: nothing is left to gain on that
side. The two implementations differ in precision (double against single) and the guard is a
threshold, so an expert at the limit can fall on either side: over the 1,660 positions they give
the same first choice at 99.5 % and the same averages.

**At an equal budget, the guard is still slower.** To separate the cost of the experts from the
rest, we tune the guard until it computes as many experts as native.

| Guard | Experts computed per token and per layer | Tokens per second |
|---|---|---|
| native | 8 | 45.8 |
| 90 % | 5.1 | 41.8 |
| 92 % | 6.3 | 40.0 |
| 93 % | 7.1 | 38.3 |
| 94 % | 8.3 | 36.5 |

(A single series, distinct from that of the previous table: native throughput varies by a few
tokens per second from one series to the next, and throughputs compare only within a series.)

At 94 % the guard computes what native computes — 8.0 experts per layer in system memory, 8.7 on
the card — and yet generates a fifth fewer tokens. That cost is therefore not the experts'.

**Where the time goes.** We timed each hand-off, then each operation, for native and for the 94 %
guard. In system memory the computation costs the same on both sides (11.5 and 11.1 ms per
token): an expert is no dearer there under the guard. The whole gap is on the card, 3.7 ms of
computation and 1.4 ms of copies per token. Two causes show. The expert product is launched over
the 64 selected slots even when only eight are filled, and it costs twice as much for nearly the
same number of experts: an empty slot reads no weights, but it is scheduled. And the layer counts
a few more small operations than native, each launched forty times per token. Two other
explanations we had put forward are ruled out by the measurement: the sorting of the experts,
which is the same full sort natively, and the processor-card hand-offs, equal in number. Keeping
the weighted sum in system memory so that a single column crosses loses 7 to 9 % instead of
gaining.

**A cap on slots, placed after the exponent.** The guard keeps experts by rank: those it keeps
are always the first. It is therefore enough to pass only the first $m$ slots on to the experts,
the exponent and the guard having been solved on all 64 weights. We also write the weighted sum
of the outputs as a single matrix-vector product, in place of 63 additions.

| 94 % guard, 64 experts selected | Tokens per second (three alternated passes) |
|---|---|
| native | 45.4 · 45.3 · 45.6 |
| 64 slots | 36.8 · 36.8 · 36.8 |
| cap of 32 slots | 39.6 · 39.6 · 39.6 |
| cap of 24 slots | 40.2 · 40.4 · 40.5 |

With the cap, the generated text is identical character for character and the 1,660 positions of
§3.2 give exactly the same distribution: no token keeps more than 24 experts at this setting (the
largest count recorded is 21). The cap returns a tenth of the throughput and changes nothing in
the output. A tenth remains below native, at an equal budget.

## Appendix B. Full Ablations and Variants Set Aside

This appendix keeps the research notebook: the variants set aside in §2.3 and the full tables the
body of the paper summarises.

### B.1 The Algebra of the Law

**What the algebra does and does not single out.** The composition rule one would like to hold,
$\gamma(a \to c) = \gamma(a \to b)\,\gamma(b \to c)$, is satisfied by every form
$f(k)/f(k_{\text{base}})$, a square root of a logarithm included; it does not single out the
logarithm. What does is the requirement that raising the count to a power multiplies the exponent
by that power, which is not a natural axiom here. The square root of a logarithm suggested by the
maximum of $k$ independent draws does not apply either: the $k$ largest of $N$ logits spread
like $\ln k$, not like its square root. The law does not conserve the effective number of experts
exactly, and under idealised weight profiles it would over-concentrate at very large $k$; on the
measured weights, at the loads tested, it does not. The justification that survives is empirical (§1.2 and §3.1).

### B.2 One Exponent, Read by Layer

**One exponent for every token treats tokens unequally.** At 64 experts, under the law, the
effective number of experts is 3.75 times the native one for the third of the tokens whose router
is flattest, 1.66 times for the middle third, 0.87 times for the most concentrated third; the
landing point moves by 0.56, 0.35 and 0.32 (under the per-token form with its gain: 0.39, 0.28 and
0.19). The same holds across depth, $P$ in median:

| Layer | 0 | 7 | 15 | 23 | 27 | 35 |
|---|---|---|---|---|---|---|
| no correction | 0.61 | 0.69 | 0.67 | 0.67 | 0.72 | 0.78 |
| exponent of the law alone | 0.28 | 0.36 | 0.38 | 0.37 | 0.41 | 0.55 |
| exponent and gain fixed (log, √log) | 0.38 | 0.44 | 0.43 | 0.43 | 0.41 | 0.44 |
| law with deflation | 0.66 | 0.47 | 0.51 | 0.53 | 0.56 | 0.62 |
| exponent solved per token | 0.32 | 0.35 | 0.37 | 0.36 | 0.36 | 0.38 |
| per token, with the gain | 0.19 | 0.27 | 0.28 | 0.28 | 0.30 | 0.37 |
| adding a ninth expert (yardstick) | 0.10 | 0.12 | 0.13 | 0.12 | 0.13 | 0.13 |

(Flattest and most concentrated: thirds of the tokens by the effective number of the 64 router
weights.)

### B.3 The Redundancy Deflation

**The deflation step works against the law.** With cosines of 0.02, the sum of 63 of them that
deflation penalises is mostly noise. Where it is not, it hits the wrong experts: the first ones,
more correlated with each other (+0.015 against +0.003), are the ones that carry the answer. On the
recording, the overlap penalty is larger for the eight first experts than for the others on 91 % of
the tokens (0.012 against 0.004 on average), and true duplicates do not exist: a pair of experts
with a cosine above 0.5 appears for one token in four hundred. The overlap of the
first experts is not zero. The deflation we removed was a strong one, on cosines alone; a
weak one, measured on directions and norms together, is the count of §4.1. In the first layer
the strong deflation brings the weight of the eight first experts from 0.38 to 0.26 and cancels what the exponent
had restored: the landing point moves by 0.66 instead of 0.28. Applied before the power, it is also amplified by it: to first order in the
deflation strength $\kappa$, the two orders of the steps differ by
$-\kappa\,(\gamma - 1)\,p_i\,(c_i - \bar{c})$, where $p_i$ is the weight after the power, $c_i$
the penalty of expert $i$ and $\bar{c}$ its weighted mean — at $k{=}64$ the nominal strength of
2 acts as 4. Deflation is not needed for coherence (§3.2), and it requires the outputs of all the
experts before their weights are known (§2.2). We remove it.

### B.4 The Votes: The Full Offline Table

The full table of §4.3. Each setting is computed twice, with the law's nominal exponent
$\log_{k_{\text{base}}}(k)$ and with the exponent solved per token for the effective-number target,
as the engine does.

| Setting | Experts | $P$, median [P90] | P99 | Ratio to the yardstick | Exponent |
|---|---|---|---|---|---|
| votes | 8 | 0.042 [0.079] | 0.125 | 0.32 | 1 |
| votes, $c_l$ | 8 | 0.041 [0.074] | 0.116 | 0.31 | 1 |
| law, pure | 16 | 0.238 [0.411] | 0.592 | — | 1.33 |
| law, nominal | 16 | 0.221 [0.412] | 0.633 | 1.81 | 1.33 |
| law, solved | 16 | 0.220 [0.369] | 0.509 | 1.72 | 1.48 |
| votes, pure | 16 | 0.261 [0.426] | 0.603 | — | 1.33 |
| votes, nominal | 16 | 0.243 [0.423] | 0.647 | 1.95 | 1.33 |
| votes, solved | 16 | 0.235 [0.389] | 0.556 | 1.87 | 1.56 |
| law, pure | 64 | 0.441 [0.774] | 1.107 | — | 2.00 |
| law, nominal | 64 | 0.313 [0.479] | 0.844 | 2.58 | 2.00 |
| law, solved | 64 | 0.279 [0.454] | 0.626 | 2.19 | 1.86 |
| votes, pure | 64 | 0.440 [0.778] | 1.191 | — | 2.00 |
| votes, nominal | 64 | 0.334 [0.520] | 0.857 | 2.70 | 2.00 |
| votes, solved | 64 | 0.306 [0.503] | 0.778 | 2.45 | 1.93 |

("Votes": counted at their due share. "Pure": exponent fixed at $\log_{k_{\text{base}}}(k)$ and gain
fixed at its square root, the same for every token. "Nominal": the same fixed exponent, with the
gain read per token, $\sqrt{N_{\text{eff}} / N_{\text{ref}}}$. "Solved": the exponent solved per
token for the target, with the gain read per token, which then equals the square root of the
logarithm. Ratio to the yardstick: median, token by token, of $P$ over the displacement caused by the
ninth expert, not computed for the pure rows. Exponent: median; solved per token, it ranges from 1.17 to 2.48 between the first and
last deciles at 16 experts and from 1.36 to 3.11 at 64. Rows with the nominal exponent take the gain
against the native effective number counted without the votes; rows with the exponent solved take
it against the native recounted, as in the engine. With $c_l$, the solved rows give 0.237 at 16
experts and 0.308 at 64.)

### B.5 The Guard on a Window

The levels of the compute guard of §2.2, in the earlier setting in which the exponent is solved on
the whole window before the guard.

| At 64 active experts | Experts computed per token (first to last decile) | Tokens per second | Same first choice as native | Divergence from native |
|---|---|---|---|---|
| native, 8 experts | 8 | 50.5 | 100 % | 0.000 |
| per token, everything computed | 64 | — | 93.9 % | 0.083 |
| guard at 99 % of the energy | 35 (26 to 43) | 17 | 93.9 % | 0.073 |
| guard at 95 % | 10 (7 to 14) | 37.5 | 93.7 % | 0.070 |
| guard at 90 % | 5 (3 to 7) | 45 | 93.4 % | 0.092 |

(Throughputs from a single series, the exponent solved on the card; coherence as in §3.2, at 64
experts. With everything computed, an earlier series gave 9 tokens per second where native gave 46.)

At an equal guard, skipping and masking give the same text. The number of experts computed has
become an output of the form: few for a token whose router is concentrated, many for a flat one.
The guard itself is an approximation, unlike the skip, and the continuous measure of §3.2 says what
it costs: down to 95 % of the energy, ten experts computed out of 64 leave the divergence from
native at 0.070, against 0.083 with all of them; at 90 %, where the model computes five experts per
token — fewer than the eight of the native setting — the divergence is 0.092. Fewer experts than native does not yet mean faster than native: at 90 % the throughput
is nine tenths of the native one. Appendix A looks for where that time goes.

**The gain is set by the window, not by the experts computed.** The experts the guard keeps retain
the weight the law gave them over the whole window of active experts; they are not renormalized
among themselves, and the gain is the one the law fixes for that window, whatever the number of
experts actually computed. Recomputed offline on the recording of §1.2, at 64 active experts, $P$ in
median [P90]:

| Guard | Experts computed per token (median) | Sum of the kept weights, before the gain | $P$, form alone | With the gain |
|---|---|---|---|---|
| 90 % | 5 | 0.50 | 0.407 [0.515] | 0.330 [0.474] |
| 94 % | 8 | 0.59 | 0.360 [0.460] | 0.254 [0.414] |
| 96 % | 11 | 0.65 | 0.351 [0.460] | 0.247 [0.426] |
| 99 % | 32 | 0.85 | 0.353 [0.466] | 0.271 [0.446] |
| everything computed | 64 | 1.00 | 0.355 [0.469] | 0.279 [0.454] |

With the gain, the guards at 94 and 96 % land closer to the native point than everything computed.

### B.6 Earlier Variants on MATH-500

Letting the target vary with the concentration of the router does
not do better: higher where the router is flat, 66 / 6 / 3; higher where it is concentrated,
68 / 5 / 2; earlier variants of the adaptive count, 64 to 68 solid and 3 to 5 wrong.

---

*How this was made: research, code and writing were carried out with AI assistance. The author
designed the mechanism and directed the experiments, and has read the results, the generated
outputs and the conclusions, for which he takes responsibility. Mathematical statements proposed
by AI systems during the re-examination were checked numerically before being kept; several were
found wrong and discarded. The prose was drafted with AI assistance, under the
author's direction.*

*Licence: this text is shared under CC BY-NC 4.0. Any commercial use of the method's
implementation requires a licence from the author.*

