---
title: "Intracranial hemorrhage: from challenges to clinical benchmarks"
collection: portfolio
excerpt: "A research programme connecting the MBH-Seg challenge, learning across annotation protocols, and clinical evaluation of multiclass head CT segmentation."
---

## Building methods around a clinical problem

My early doctoral work with neuroradiologist Laurent Létourneau-Guillon and Samuel Kadoury uses intracranial hemorrhage segmentation to study a recurring problem in medical AI: how to learn from scans when expert annotations are scarce, datasets label findings differently, and performance must hold beyond the training cohort.

This programme connects challenge participation, a first-author methods paper, and a collaborative clinical benchmark. Each addresses a different part of that problem.

## Starting with the MBH-Seg challenge · 2024

I developed our submission to the MICCAI 2024 MBH-Seg challenge, which placed seventh overall and led to an invited solution presentation. The work provided a concrete setting for investigating dataset heterogeneity, annotation quality, and generalization in head CT segmentation.

<video controls playsinline preload="none" aria-label="Intracranial hemorrhage segmentation demonstration"><source src="{{ '/images/mbh_seg.m4v' | relative_url }}" type="video/mp4"><a href="{{ '/images/mbh_seg.m4v' | relative_url }}">Watch the segmentation demonstration</a></video>

## Learning across annotation protocols · SWITCH 2025

In our first-author SWITCH paper, the question is how to use both unlabelled scans and heterogeneous segmentation datasets. We combine masked autoencoder pretraining with dataset-specific decoding heads, enabling joint learning from four datasets without forcing their annotation protocols into a single label scheme.

This is the methodological strand of the programme: learning useful features and making better use of the supervision already available.

[Explore the SWITCH project](/portfolio/switch/) · [Read the paper](https://doi.org/10.1007/978-3-032-07945-9_9)

## Establishing a clinical benchmark · Radiology Advances 2026

The collaborative study led by An Ni Wu addresses a complementary question: how reliably can a model delineate intracerebral hemorrhage, intraventricular hemorrhage, and the surrounding perihematomal edema on head CT? It pairs expert annotations with an nnU-Net benchmark, independent clinical testing, and comparison with annotator variability.

My contribution was developing and validating baseline segmentation models and helping prepare the manuscript. The paper was published in *Radiology Advances* in 2026. Its emphasis on external evaluation and uncertain edema boundaries grounds the methods work in the difficulty of clinical measurement.

[Read the Radiology Advances article](https://doi.org/10.1093/radadv/umag036)

The article describes plans for public release of the data and model; refer to the publisher's page for current availability.

## Returning to hemorrhage with GALA-3D

Our [GALA-3D preprint](/publications/2026-gala3d/) returns to this clinical setting as a test of label-efficient pretraining. It evaluates the MSICH dataset introduced by the benchmark study, including a separate experiment with head-CT pretraining. Hemorrhage segmentation connects the development of reusable representations to a specific, clinically motivated evaluation.
