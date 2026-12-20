# A-MATRICE

**Re-reading frozen weights: analytical, gradient-free calibration of attention.** A frozen language model is moved toward a stronger teacher by changing only *how* its attention reads its keys. No weight is changed and no gradient is used: the doses of twenty readings are solved analytically from effects measured by real forward passes.

> This repository holds the paper and its plain-language explainer. The inference engine and the calibration code are not published; no weights are involved, since the method changes none.

- **Author:** Vincent Mathieu Malet · ORCID [0009-0003-9945-7296](https://orcid.org/0009-0003-9945-7296) · independent researcher · cocofraise974@gmail.com · [all papers](https://cocofraise.github.io)
- **Paper:** *A-MATRICE: Re-Reading Frozen Weights — Analytical Geometric Calibration of Attention Without Gradient Descent*, v0.1, in [`paper/`](paper/) (English and French), DOI [10.5281/zenodo.25296456](https://doi.org/10.5281/zenodo.25296456)
- **Plain-language explainer:** [Target acquired (EN)](vulgarisation/amatrice_target-acquired_vulgarisation_EN.pdf) · [Target acquired (FR)](vulgarisation/amatrice_target-acquired_vulgarisation_FR.pdf)
- **Licence:** CC BY-NC 4.0 for the paper and the explainer. Commercial use of the method's implementation requires a licence from the author (see [`LICENSE.md`](LICENSE.md)).

## The method in one paragraph

In each full-attention head, the softmax weights are replaced by a dosed mixture of twenty readings of the same queries and keys, softmax being one of them. The effect of each reading on the log-probability of the teacher's token is measured by real forward passes. A prequential solver, built on 3 × 3 blocks solved exactly by Cramer's rule with redundancy deflation, weighs these effects and writes a closed-form rule whose doses depend on the token through instruments read on the model's own state. The layers are calibrated in sequence, each on the state left by the layers already posed, and posed at a tint set by a Kalman-type gain read by a real pass (by analogy: a correction weighted by the share that generalizes out of sample; not a full Kalman filter).

## Setting

One frozen hybrid 9B model (Qwythos-9B-v2), a teacher that is the current flagship of a major AI lab, 578 texts split by groups without leakage. Everything ran on one consumer graphics card (RTX 4070, 12 GB).

## Results (version 0.1, guidance measured by a real pass)

The 578 texts are split into three thirds by conversations. Two thirds alternate between calibrating a layer and checking it; the third, the **confirmation** (194 texts), is never used to decide anything. Each layer is calibrated on the state left by the layers already posed, then posed at the tint t = S / (S + B + N) read by a real pass (S: contribution on texts not used for calibration; B: the share that does not generalize; N: standard error of S). If S ≤ 0 the layer keeps the softmax.

- **Six of the eight full-attention layers are posed.** L23 and L27 are refused (their rule loses on verification); L31 generalizes again and is posed.
- On the confirmation: **+0.1009 nat per token, −9.60 % perplexity, 193 of 194 texts improve.**
- **Hard tokens:** the teacher's token ranks first 6.5 times as often (0.42 → 2.74 %); on medium tokens, +3.8 points (50.7 → 54.5 %).
- **The price:** easy tokens lose probability (+7.6 % perplexity on that slice), with the teacher's token staying first on 98.8 % of them. The tax appears at layer 11.
- The same guidance measured at first order instead of by a real pass (version 0) gained +0.0715 nat per token on validation after five layers, then fell back from the sixth; the real pass sees that fall-back and refuses the layers concerned.

The target is the teacher's tokens. Gains on other tasks are not claimed. The student was already partly tuned toward the teacher, which makes correction easier but leaves less to correct; the measured gains characterize this case. An indicative conversion with the Kaplan et al. (2020) scaling-law exponents puts the perplexity reduction at the order of magnitude of about 1.7 times more parameters; it is not an experimental equivalence between two models.

## Files

| Path | Content |
|---|---|
| `paper/amatrice_working-paper_EN.pdf` | The paper, English |
| `paper/amatrice_document-de-travail_FR.pdf` | The paper, French |
| `vulgarisation/` | The plain-language explainer "Target acquired", English and French |

## Cite

```bibtex
@misc{malet2026amatrice,
  author = {Malet, Vincent Mathieu},
  title  = {A-MATRICE: Re-Reading Frozen Weights — Analytical Geometric Calibration of Attention Without Gradient Descent},
  year   = {2026},
  doi    = {10.5281/zenodo.25296456},
  note   = {v0.1}
}
```

## Related

By the same author: *Statistics as the Language of Physics: a Reality Model* ([10.5281/zenodo.24988365](https://doi.org/10.5281/zenodo.24988365)), which defines the web that A-MATRICE uses; *The Deflation Operator* ([10.5281/zenodo.24988377](https://doi.org/10.5281/zenodo.24988377)), which defines the Cramer blocks; *Thinking in Place* ([10.5281/zenodo.24507287](https://doi.org/10.5281/zenodo.24507287)); *Experts as Evidence (Overdrive)* ([10.5281/zenodo.24713477](https://doi.org/10.5281/zenodo.24713477)).
