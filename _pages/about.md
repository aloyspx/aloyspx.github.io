---
layout: editorial
permalink: /
title: "Aloys Portafaix"
seo_title: "Aloys Portafaix | Medical AI Researcher"
sitemap: true
robots: 'index, follow, max-image-preview:large'
description: "Medical AI research and clinical tools. Aloys Portafaix is a PhD researcher at Polytechnique Montréal and CRCHUM, working on self-supervised learning and medical image analysis."
redirect_from:
  - /about/
  - /about.html
---

<div class="masthead">
  <div>
    <h1>Aloys Portafaix</h1>
    <p class="role">PhD researcher · Polytechnique Montréal &amp; CRCHUM<br>NSERC CGRS D Scholar · Montréal, Canada</p>
  </div>
  <p class="statement">Learning from medical images.<br>Building tools for clinical care.</p>
</div>

<figure class="feature feature--gala">
  <div class="feature-heading">
    <div><h2>GALA-3D</h2><p class="feature-subtitle">Learning 3D anatomy with fewer labels.</p></div>
    <div class="feature-actions"><p class="metadata">Preprint · submitted to Medical Image Analysis</p><a class="text-link" href="https://arxiv.org/abs/2611.37515">Read the preprint{% include editorial-arrow.html %}</a></div>
  </div>
  <div class="feature-image">
    <a href="{{ '/images/research/gala3d-pretraining.png' | relative_url }}" aria-label="Open the GALA-3D pretraining figure at full resolution"><img src="{{ '/images/research/gala3d-pretraining.png' | relative_url }}" alt="Original GALA-3D pretraining figure showing anatomy-aware view generation, a shared encoder, global consistency, and dense masked latent prediction. Only the bottom fine-tuning panel has been removed." width="1893" height="1779" fetchpriority="high"></a>
  </div>
  <figcaption>
    <p>Our latest work combines anatomy-aware global and local views with teacher-free masked latent prediction to make 3D medical image segmentation more label-efficient. Above: the original paper’s overview with only the bottom fine-tuning panel removed. Open the image at full resolution for the details.</p>
    <div class="link-row">
      <a class="text-link" href="{{ '/portfolio/gala3d/' | relative_url }}">Explore GALA-3D{% include editorial-arrow.html %}</a>
      <a class="text-link" href="{{ '/images/research/gala3d-method.png' | relative_url }}">Full methodology figure{% include editorial-arrow.html %}</a>
    </div>
  </figcaption>
</figure>

<details class="research-overview">
  <summary>Earlier work: DeJEPA <span class="metadata">MLMI · MICCAI 2026</span></summary>
  <div class="research-overview-content">
    <a href="{{ '/images/research/dejepa-overview.png' | relative_url }}" aria-label="Open the DeJEPA overview at full resolution"><img src="{{ '/images/research/dejepa-overview.png' | relative_url }}" alt="Simplified DeJEPA overview: overlapping CT crops, shared multi-scale features, corresponding voxel alignment, and SIGReg distribution regularization." width="1774" height="887" loading="lazy"></a>
    <p class="figure-note">Simplified, AI-assisted method overview. DeJEPA learns dense voxel-level features from unlabelled medical volumes.</p>
    <div class="link-row">
      <a class="text-link" href="https://papers.miccai.org/miccai-2026-sat/MLMI_011.html">Read the DeJEPA paper{% include editorial-arrow.html %}</a>
      <a class="text-link" href="https://github.com/aloyspx/De-JEPA">Code{% include editorial-arrow.html %}</a>
      <a class="text-link" href="{{ '/portfolio/dejepa/' | relative_url }}">Explore DeJEPA{% include editorial-arrow.html %}</a>
    </div>
  </div>
</details>

<section class="section about-grid" aria-labelledby="about-heading">
  <h2 id="about-heading" class="section-label">Research<br>with a purpose.</h2>
  <div class="about-copy">
    <p>I'm a PhD researcher in computer engineering at Polytechnique Montréal and CRCHUM, supervised by <a href="https://www.polymtl.ca/expertises/en/kadoury-samuel">Samuel Kadoury</a>. I develop deep learning methods that make better use of medical images, especially when expert annotations are scarce.</p>
    <p>I came to medical AI through movement analysis and clinical prototyping. Developing XAct with radiology collaborators taught me to start from a practical measurement problem. My doctoral work brings that perspective to segmentation: transferring existing annotations between modalities, learning from heterogeneous datasets, and building reusable 3D representations.</p>
    <p>The longer-term direction is to connect these methods to treatment-day imaging in head and neck cancer: studying tumour evolution and investigating how imaging and clinical data could support outcome modelling. Outside the lab, you'll often find me at the rink.</p>
    <div class="link-row"><a class="text-link" href="{{ '/cv/' | relative_url }}">Experience &amp; CV{% include editorial-arrow.html %}</a><a class="text-link" href="{{ site.author.googlescholar }}">Google Scholar{% include editorial-arrow.html %}</a></div>
  </div>
  <figure><img class="portrait" src="{{ '/images/profile_pic.png' | relative_url }}" alt="Portrait of Aloys Portafaix" width="800" height="800" loading="lazy"><figcaption class="portrait-note">Based in Montréal.<br>English &amp; French.</figcaption></figure>
</section>

<section class="section" aria-labelledby="tools-heading">
  <div class="section-heading"><h2 id="tools-heading">From methods to tools.</h2><a class="text-link" href="{{ '/portfolio/' | relative_url }}">All projects{% include editorial-arrow.html %}</a></div>
  <article class="project-spread">
    <figure class="project-media">
      <video controls playsinline preload="none" poster="{{ '/images/research/xact-poster.jpg' | relative_url }}" width="1000" height="538" aria-label="XAct prototype demonstrating real-time hand positioning feedback">
        <source src="{{ '/images/research/xact-demo.mp4' | relative_url }}" type="video/mp4">
        <a href="{{ '/images/research/xact-demo.mp4' | relative_url }}">Watch the XAct demonstration</a>
      </video>
      <figcaption>XAct research prototype · real-time positioning feedback</figcaption>
    </figure>
    <div>
      <h3>XAct: guidance where the image begins.</h3>
      <p class="metadata">Computer vision · Clinical prototyping · SPIE 2024</p>
      <p>A good X-ray starts with patient positioning. I developed a computer vision and depth-sensing prototype to guide hand positioning in real time, and led its evaluation with the radiology team at LMU Klinikum.</p>
      <p>The project grew out of a first-place concept in the Surgical Innovation Program at McGill.</p>
      <div class="link-row"><a class="text-link" href="{{ '/portfolio/portfolio-1/' | relative_url }}">Project story{% include editorial-arrow.html %}</a><a class="text-link" href="https://github.com/aloyspx/XAct">Code{% include editorial-arrow.html %}</a></div>
    </div>
  </article>
  <div class="research-directions">
    <article><h3>Learning across scans and time.</h3><p>My doctoral direction connects reusable 3D features, CT-to-CBCT tumour segmentation, and longitudinal outcome modelling in head and neck cancer. These research objectives build on the segmentation studies below.</p><a class="text-link" href="{{ '/portfolio/doctoral-research/' | relative_url }}">Doctoral research direction{% include editorial-arrow.html %}</a></article>
    <article><h3>From movement research to HurtBlocker.</h3><p>My earlier work on Kinect integration and real-time joint depth estimation and correction contributed to the wider research effort behind HurtBlocker. My role was a focused research contribution within a larger team.</p><a class="text-link" href="{{ '/portfolio/portfolio-2/' | relative_url }}">Movement analysis work{% include editorial-arrow.html %}</a></article>
  </div>
</section>

<section class="section" aria-labelledby="methods-heading">
  <div class="section-heading"><h2 id="methods-heading">Learning with less annotation.</h2></div>
  <p>MoDATTS studies how to transfer existing labels between imaging modalities. Our <a href="{{ '/portfolio/portfolio-3/' | relative_url }}">hemorrhage research programme</a> connects learning across annotation protocols with clinical benchmarking. DeJEPA and the GALA-3D preprint develop the complementary question of how much useful anatomy a model can learn before segmentation labels are provided.</p>
  <div class="research-directions">
    <article><h3>GALA-3D</h3><p class="metadata">Preprint · submitted to Medical Image Analysis</p><p>Global and local anatomical pretraining for label-efficient 3D segmentation. Anatomy-aware views and masked latent prediction help the encoder learn from unlabelled scans before adapting to limited segmentation labels.</p><a class="text-link" href="{{ '/portfolio/gala3d/' | relative_url }}">Explore GALA-3D{% include editorial-arrow.html %}</a></article>
    <article><h3>DeJEPA</h3><p class="metadata">MLMI · MICCAI 2026</p><p>Dense voxel-level representations from unlabelled medical volumes. Joint-embedding learning and distribution regularization align features across overlapping CT crops without contrastive negative pairs.</p><a class="text-link" href="{{ '/portfolio/dejepa/' | relative_url }}">Explore DeJEPA{% include editorial-arrow.html %}</a></article>
    <article><h3>MoDATTS</h3><p class="metadata">Medical Image Analysis · 2024</p><p>Transfer segmentation between imaging modalities by combining image translation, transformer-based models, and self-training. Co-first-authored work on making better use of existing labels.</p><a class="text-link" href="{{ '/portfolio/modatts/' | relative_url }}">Explore MoDATTS{% include editorial-arrow.html %}</a></article>
    <article><h3>SWITCH: learning across annotation protocols</h3><p class="metadata">SWITCH · MICCAI 2025</p><p>A first-author methods paper combining masked autoencoder pretraining with dataset-specific decoding heads. Four hemorrhage datasets contribute supervision while retaining their different annotation protocols.</p><a class="text-link" href="{{ '/portfolio/switch/' | relative_url }}">Explore the SWITCH paper{% include editorial-arrow.html %}</a></article>
  </div>
</section>

<section class="section" aria-labelledby="papers-heading">
  <div class="section-heading"><h2 id="papers-heading">Recent publications.</h2><a class="text-link" href="{{ '/publications/' | relative_url }}">All publications{% include editorial-arrow.html %}</a></div>
  {% assign recent_papers = site.publications | sort: 'date' | reverse %}
  {% for paper in recent_papers limit:3 %}{% include editorial-publication.html paper=paper heading='h3' %}{% endfor %}
</section>

<section class="section" aria-labelledby="news-heading">
  <div class="section-heading"><h2 id="news-heading">A few recent updates.</h2></div>
  <ul class="news-list">
    <li><time datetime="2026-11-27">Nov 2026</time><p><strong>GALA-3D preprint.</strong> Our latest work on label-efficient 3D medical image segmentation is <a href="https://arxiv.org/abs/2611.37515">now on arXiv</a>.</p></li>
    <li><time datetime="2026">2026</time><p><strong>DeJEPA at MLMI.</strong> Our work on dense self-supervised representations is available through <a href="https://papers.miccai.org/miccai-2026-sat/MLMI_011.html">MICCAI's open-access proceedings</a>, with <a href="https://github.com/aloyspx/De-JEPA">reproduction code</a>.</p></li>
    <li><time datetime="2026-08">Aug 2026</time><p><strong>New paper in Radiology Advances.</strong> Our <a href="https://doi.org/10.1093/radadv/umag036">multiclass head CT segmentation study</a> evaluates intracerebral hemorrhage, intraventricular hemorrhage, and perihematomal edema.</p></li>
    <li><time datetime="2026-05">May 2026</time><p><strong>NSERC doctoral scholarship.</strong> My doctoral research is supported by a Canada Graduate Research Scholarship – Doctoral (CGRS D).</p></li>
  </ul>
</section>
