---
title: "Doctoral research: learning from scans, modalities, and time"
collection: portfolio
excerpt: "A research direction connecting self-supervised 3D representations, CT-to-CBCT tumour segmentation, and longitudinal outcome modelling in head and neck cancer."
---

## Making better use of the images already acquired

My doctoral research at Polytechnique Montréal and CRCHUM asks how medical image analysis can learn from abundant scans when expert annotations are scarce. My March 2025 research proposal connects three objectives, with a longer-term application to HPV-associated oropharyngeal cancer.

During radiotherapy, planning CT and treatment-day cone beam CT (CBCT) provide different views of a patient's anatomy. The proposed research asks whether these images can help measure tumour evolution and, together with clinical information, improve outcome modelling.

## Learn reusable 3D representations

The first objective is to learn transferable features from unlabelled medical volumes and evaluate them on downstream tasks. My [hemorrhage research](/portfolio/portfolio-3/) provides an early clinical testbed. [DeJEPA](/portfolio/dejepa/) studies dense voxel-level representations, and the [GALA-3D preprint](/portfolio/gala3d/) investigates global and local anatomical pretraining for label-efficient segmentation.

These studies contribute to the representation-learning strand of the thesis. Their reported segmentation experiments establish evidence for their specific tasks and evaluation settings.

## Transfer tumour segmentation from CT to CBCT

The second objective is to use annotations available on planning CT to support tumour segmentation on CBCT, where image appearance and anatomy change during treatment. The proposal explores shared representations, modality translation, and adaptation over successive treatment scans.

My co-first-authored [MoDATTS work](/portfolio/modatts/) provides a methodological foundation in cross-modality segmentation. Its published MRI experiments motivate this direction; CT-to-CBCT tumour tracking remains a separate research objective.

## Study treatment response over time

The third objective is to investigate whether longitudinal imaging features, tumour measurements, and clinical data can improve modelling of overall survival, loco-regional recurrence, and distant metastasis. The longer-term motivation is to inform research on selecting patients for radiotherapy de-escalation.

This overview presents these components as research objectives; completed findings and their evaluation settings are described in the linked publications.

## An earlier exploratory study

A separate [CBCT course project](/portfolio/portfolio-4/) compared VAE-based representations and documented difficulties with reconstruction and disentanglement. It is one exploratory study within my interest in longitudinal imaging.
