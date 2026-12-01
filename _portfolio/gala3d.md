---
title: "GALA-3D"
collection: portfolio
excerpt: "Global and local anatomical pretraining for label-efficient 3D segmentation."
---

## Learning with fewer annotated scans

GALA-3D combines anatomy-aware multi-view sampling and masked latent prediction to learn from unlabelled medical volumes. It builds on teacher-free joint-embedding learning for 3D segmentation.

**Aloys Portafaix, Laurent Létourneau-Guillon, and Samuel Kadoury** · arXiv preprint, November 2026 · submitted to *Medical Image Analysis*

![Simplified GALA-3D methodology: anatomy-aware global and local views and a masked global view pass through a shared 3D ViT; the two objectives combine global consistency and masked latent prediction with SIGReg regularization.](/images/research/gala3d-overview-source.png)

*Simplified overview assembled from the original paper’s figure assets. [Open at full resolution](/images/research/gala3d-overview-source.png) · [Editable SVG](/images/research/gala3d-overview-source.svg) · [Original Figure 1 from the paper](/images/research/gala3d-method.png).*

[Publication details](/publications/2026-gala3d/) · [Read the preprint](https://arxiv.org/abs/2611.37515)

Code and weights are forthcoming. The [project repository](https://github.com/aloyspx/GALA-3D) is currently a placeholder.
