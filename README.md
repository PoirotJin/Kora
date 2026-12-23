# Kora: Program-Conditioned Motion Generation with Selective Contact Editing

**Author:** [Fangcheng Jin](https://poirotjin.github.io) · Institute of Automation, Chinese Academy of Sciences (CASIA / UCAS)  
**Status:** Preprint & Code Releasing Soon (**January 2027**)

---

## Overview

**Kora** decouples **program-conditioned human motion synthesis**, **smooth local contact editing**, and **independent post-edit verification**:

- **Typed Motion Programs & Static STN Compiler** — Expresses 3D support geometry, interval speed corridors, timed holds, and concurrent limb actions as a typed program; a deterministic Simple Temporal Network (STN) compiler validates schedule feasibility and limb exclusivity upfront in **< 0.1 ms**.
- **30 Hz Hybrid ST-DiT Flow-Matching Backbone** — A 450M-parameter feed-forward flow-matching generator that synthesizes 3D world-space SMPL-X motions in ~2 s/clip without test-time trajectory optimization.
- **Selective Sobolev $H^2$ Contact Editing & Independent Rollback** — Applies parameter-free local contact editing under a temporal Sobolev $H^2$ metric to avoid Euclidean impulse spikes, paired with an independent checker that rolls back any edit regressing foot slip or penetration.

<p align="center">
  <img src="assets/teaser.png" alt="Kora Multitask Teaser: Staircase Contact Editing, 3D Chair Rollback, Precision Run, and Long-Horizon Dance" width="100%" />
</p>

## Demo Video

- Watch inline in browser: **[Kora Motion Generation Showcase (poirotjin.github.io)](https://poirotjin.github.io/#kora)**
- Direct video file in repo: [`assets/kora_demo.mp4`](assets/kora_demo.mp4)

---

## Release Roadmap

- [x] Project teaser & qualitative showcase
- [ ] arXiv preprint (`January 2027`)
- [ ] Typed motion program compiler (STN) & independent contact audit suite
- [ ] Inference code & pretrained checkpoints

## Contact

- **Homepage:** https://poirotjin.github.io
- **Email:** `jinfangcheng2023@ia.ac.cn`
