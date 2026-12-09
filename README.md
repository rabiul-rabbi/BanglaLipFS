# BanglaLipFS

### A Speaker-Disjoint Few-Shot Benchmark for Bangla Lip-Reading

This repository accompanies the manuscript **"BanglaLipFS: A Speaker-Disjoint Few-Shot Benchmark for Bangla Lip-Reading with Identity-Suppressed Representation Learning"**, currently **under peer review at
*Wiley Computational Intelligence***.

**Authors:** Shadman Shahriar, Md Rabiul Islam Rabbi, and Riasat Khan
Department of Electrical and Computer Engineering, North South University,
Dhaka, Bangladesh.

---

## Overview

BanglaLipFS is a public, **speaker-disjoint few-shot benchmark** for word-level
Bangla (Standard Colloquial Bengali) lip-reading. Each video is converted into a
fixed-length sequence of **lip-only grayscale frames** through a landmark-based
mouth-localization, motion-based trimming, and lip-masking pipeline. A lightweight
per-frame CNN with a Conformer encoder, pre-trained with supervised contrastive
(SupCon) episodic learning, is used as the embedding backbone, and several
few-shot learning methods (ProtoNet, MatchingNet, RelationNet, and Meta-Baseline)
are benchmarked under strict speaker-disjoint evaluation.

---

## 📦 Code and Data Availability

> **The BanglaLipFS dataset and the complete training, preprocessing, and
> evaluation code will be made publicly available in this repository upon
> acceptance of the paper.**

Both the dataset and the codebase are being prepared for public release and will
be published here once the manuscript is accepted. This includes:

- the **BanglaLipFS dataset** (lip-only frame sequences),
- the full **preprocessing pipeline** (landmark-based mouth localization,
  motion-based trimming, and lip masking),
- the **training and evaluation code** for all benchmarked few-shot methods.

For any questions regarding access in the interim, please contact the
corresponding authors (see [Contact](#contact) below).

---

## Repository Structure (to be populated upon release)

---

## Citation

If you find this benchmark useful, please cite the paper (details to be updated
upon publication):

```bibtex
@article{banglalipfs2026,
  title   = {BanglaLipFS: A Speaker-Disjoint Few-Shot Benchmark for Bangla Lip-Reading with Identity-Suppressed Representation Learning},
  author  = {Shahriar, Shadman and Rabbi, Md Rabiul Islam and Khan, Riasat},
  journal = {Wiley Computational Intelligenc},
  year    = {2026},
  note    = {Manuscript under review}
}
```

---

## Contact

- Shadman Shahriar — `shadman.shahriar1@northsouth.edu`
- Md Rabiul Islam Rabbi — `rabiul.rabbi3@northsouth.edu`
- Riasat Khan (corresponding supervisor) — North South University

---

## License

Licensing terms for the code and dataset will accompany the public release.
