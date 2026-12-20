# Experts as Evidence (Overdrive)

**What stabilising an overloaded Mixture-of-Experts reveals.** A frozen MoE model is asked to use many more experts per token than it was trained with. One logarithmic law keeps it coherent. Measuring why it works shows that the native combination adds up vectors that compensate one another, and that each expert can instead be read as a piece of evidence.

> **The code is coming.** For now this repository holds the paper, its figures and a plain-language explainer. The engine, a build of llama.cpp, will be added here. No weights: the method changes none.

- **Author:** Vincent Mathieu Malet · ORCID [0009-0003-9945-7296](https://orcid.org/0009-0003-9945-7296) · independent researcher · cocofraise974@gmail.com · [all papers](https://cocofraise.github.io)
- **Paper:** *Experts as Evidence: What Stabilising an Overloaded Mixture-of-Experts Reveals (Overdrive)*, v1, in [`paper/`](paper/) (English and French), DOI [10.5281/zenodo.24713477](https://doi.org/10.5281/zenodo.24713477)
- **Plain-language explainer:** [Forty maps, one treasure](vulgarisation/Forty-maps-one-treasure_EN.pdf) · [Quarante cartes, un trésor](vulgarisation/Quarante-cartes-un-tresor_FR.pdf)
- **Licence:** CC BY-NC 4.0 for the paper, the figures and the explainer. Commercial use of the method's implementation requires a licence from the author (see [`LICENSE.md`](LICENSE.md)).

## The law in one line

```
gamma = log_kbase(k)        applied to the router's combination weights
```

`k` is the number of experts used per token, `kbase` the number the model was trained with. At the native count the exponent equals 1 and the model is unchanged. Beyond it the exponent grows sub-linearly.

## Setting

One model, Ornith-1.5-35B: 40 layers, 256 experts per layer, 8 used per token. No training and no weight change. Everything ran on one consumer graphics card (RTX 4070, 12 GB) with 64 GB of system memory.

The paper keeps two kinds of statements apart: what it claims, and precursor designs it explores.

## Claims

- **The overload holds under the law.** With 128 experts per token, sixteen times the native count, the law keeps 20 of 20 exact-answer items and 8 of 8 long answers coherent. Without correction the same overload gives 11 of 20 and a hard repetition loop.
- **The damage is dilution.** For one layer, the landing point of the output moves by 0.69 of the native step at 64 experts without correction, and by 0.28 under the measured law (median values). Adding a single ninth expert moves it by 0.12.
- **A guarantee of stability, not of quality.** On a reasoning benchmark the native model saturates, the corrected model converges to the native one without breakage.

## Precursor designs, under exploration

Their figures are given as obtained, on small samples. They are not claimed.

- **The native experts compensate one another.** From layer 11 on, the combined step of a layer covers a positive share of the remaining path at 90 to 99 % of positions. Taken alone, once its own step is removed, a native expert goes the way of the rest of the path in only 33 to 41 % of cases at the middle layers.
- **An expert can be read as evidence, with no training.** Seventeen measurements taken on one expert are worth 3.3 to 4.0 independent pieces of evidence. The position of the input relative to the expert's keys predicts its relevance better than the router weight does for the added experts (rank correlation 0.12 against 0.08). For the native experts that difference is not established (0.18 against 0.15). The two together do better than the router weight alone in both cases (0.14 and 0.20). Measured offline, on a single text.

## What is not measured yet

- **A capability gain.** On 90 AIME problems, under a budget of 12,000 reasoning tokens that nearly all the errors come from reaching: at the native count, counting the experts as evidence gives 75 and 72 correct answers against 74 for the native model, whose second run gives 75. At 16 experts, one run per arm: 68 for the law alone and 78 with the count in canonical form by pair. No difference from the native model is established.
- **Using the evidence.** Predicting is not using: no rule that uses the key reading to choose or to reweight the experts has shown a gain so far.
- **The key reading applied live.** It exists in the offline measurements only. The engine does not apply it while generating.
- **A retrained router.** Retraining it end to end is estimated to need a card of the order of 80 GB, nearly seven times the one used here. The experiment is open to whoever has those means.

## Files

| Path | Content |
|---|---|
| `paper/overdrive_EN.pdf`, `paper/overdrive_FR.pdf` | The reference paper, English and French |
| `paper/overdrive_EN_long.pdf`, `paper/overdrive_FR_long.pdf` | The same content in the order the work was done |
| `paper/*.md`, `paper/fig/` | Sources of the four documents and the nine figures |
| `vulgarisation/` | The plain-language explainer, PDF and HTML, English and French |

## Cite

```bibtex
@misc{malet2026overdrive,
  author = {Malet, Vincent Mathieu},
  title  = {Experts as Evidence: What Stabilising an Overloaded Mixture-of-Experts Reveals (Overdrive)},
  year   = {2026},
  doi    = {10.5281/zenodo.24713477},
  note   = {v1}
}
```

## Related

*Thinking in Place: Anchored Recurrent Depth and the Convergence of Modeling*, by the same author: [10.5281/zenodo.24507287](https://doi.org/10.5281/zenodo.24507287).
