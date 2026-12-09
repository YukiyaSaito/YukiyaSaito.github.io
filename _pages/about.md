---
layout: minimal
title: Home
permalink: /
nav: true
nav_order: 1
description: Yukiya Saito is a computational scientist and nuclear physicist who develops models of nuclear structure and β-decay and simulations of heavy element formation.
---

{% assign preprint = site.data.featured_preprint %}

<section class="hero" aria-labelledby="home-title">
  <div class="hero-copy">
    <p class="eyebrow"><a href="https://np3m.org/fellows/Saito.html">NP3M Fellow</a> · FRIB, Notre Dame &amp; UT Knoxville</p>
    <h1 id="home-title">Yukiya Saito</h1>
    <p class="hero-role">Scientific ML &amp; AI&nbsp;· High-performance computing&nbsp;· Nuclear physics</p>
    <p class="hero-description">I develop computational models of nuclear structure and β-decay and build simulations of how heavy elements form. I write scientific software for high-performance computing and develop machine learning methods to accelerate expensive calculations. I use Bayesian inference to calibrate models and trace how uncertainty in nuclear inputs affects predictions.</p>
    <div class="hero-actions">
      <a class="button-link" href="#selected-work">Selected work</a>
      <a class="button-link is-secondary" href="{{ '/assets/pdf/Yukiya_Saito_CV_2026.pdf' | relative_url }}">CV PDF</a>
      <a class="text-link" href="mailto:{{ site.email }}">Get in touch</a>
    </div>
  </div>
  <figure class="hero-figure">
    <video controls playsinline preload="none" width="1920" height="1080"
      poster="{{ '/assets/img/rprocess-video-poster.jpg' | relative_url }}"
      aria-labelledby="rprocess-video-title" aria-describedby="rprocess-video-description">
      <source src="{{ '/assets/video/rprocess-visualization.mp4' | relative_url }}" type="video/mp4">
      <a href="{{ '/assets/video/rprocess-visualization.mp4' | relative_url }}">Open the r-process video</a>
    </video>
    <p class="visually-hidden" id="rprocess-video-description">A chart of nuclei tracks neutron capture, radioactive decay, and fission from milliseconds to millions of years of simulated time. An inset shows how the abundance pattern changes as a function of mass number.</p>
    <figcaption><span id="rprocess-video-title">The r-process in motion</span><span>30 sec · silent</span></figcaption>
  </figure>
</section>

<section class="featured-paper" aria-labelledby="preprint-highlight">
  <div>
    <p class="eyebrow"><span class="preprint-label">Latest preprint</span><time datetime="{{ preprint.date | date: '%Y-%m-%d' }}">{{ preprint.date | date: '%b %-d, %Y' }}</time></p>
    <h2 id="preprint-highlight"><a href="#latest-preprint">Calibrating nuclear β-decay models with emulators</a></h2>
  </div>
  <a class="button-link is-secondary" href="{{ preprint.url }}">Read on arXiv</a>
</section>

<div class="focus-grid" id="research">
  <section aria-labelledby="research-title">
    <h2 id="research-title">Research</h2>
    <ul class="focus-list">
      <li>
        <h3>Nuclear structure, β-decay, and fission</h3>
        <p>I use nuclear density functional theory to calculate the properties and decay rates of neutron-rich nuclei.</p>
      </li>
      <li>
        <h3>Heavy element formation</h3>
        <p>I study how nuclear reactions, decay, and heating shape the r-process in neutron star mergers and some supernovae.</p>
      </li>
      <li>
        <h3>Theory and experiment</h3>
        <p>I use measurements to constrain and test predictions. My experimental background includes radioactive beam experiments and decay spectroscopy.</p>
      </li>
    </ul>
  </section>
  <section aria-labelledby="methods-title">
    <h2 id="methods-title">Methods &amp; skills</h2>
    <ul class="focus-list methods-list">
      <li>
        <span class="method-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linejoin="round"><path d="m16 5 11 6-11 6-11-6 11-6Zm-11 6v10l11 6 11-6V11m-11 6v10M5 16l11 6 11-6m-16.5-8 11 6v10"/></svg></span>
        <div><h3>Scientific computing &amp; simulation development</h3><p>Numerical methods and scientific software for nuclear calculations and reaction networks, with high-performance computing and GPU work in JAX.</p></div>
      </li>
      <li>
        <span class="method-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6"><path d="m8 8 8 8-8 8m8-8 8-8m-8 8 8 8"/><circle cx="8" cy="8" r="2.7"/><circle cx="8" cy="24" r="2.7"/><circle cx="16" cy="16" r="2.7"/><circle cx="24" cy="8" r="2.7"/><circle cx="24" cy="24" r="2.7"/></svg></span>
        <div><h3>Applied machine learning</h3><p>Neural network surrogates for expensive simulations, with cross-validation and deep ensembles to assess predictive performance.</p></div>
      </li>
      <li>
        <span class="method-icon" aria-hidden="true"><svg viewBox="0 0 32 32" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><path d="M4 25h24M5 22c6 0 6-13 12-13s5 13 10 13M11 25v-5m11 5v-5"/><path d="M17 9v16" stroke-dasharray="1 3"/></svg></span>
        <div><h3>Data science &amp; statistical modeling</h3><p>Bayesian calibration, model averaging, uncertainty quantification, and experimental design to identify the most informative measurements.</p></div>
      </li>
    </ul>
  </section>
</div>

<section class="selected-work" id="selected-work" aria-labelledby="selected-title">
  <div class="section-heading">
    <h2 id="selected-title">Selected work</h2>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">All publications</a>
  </div>
  <article class="work-row" id="genesis-rprocess-heating">
    <p class="work-category">Current project <span>Genesis Mission</span></p>
    <div>
      <h3>LLM-assisted modeling of r-process heating</h3>
      <p>As part of the U.S. Department of Energy’s Genesis Mission, I’m using large language models to help develop reduced-order models of nuclear heating. The goal is to approximate heating rates from detailed reaction networks at a cost practical for hydrodynamic simulations of binary neutron star mergers.</p>
    </div>
  </article>
  <article class="work-row" id="jax-pnfam">
    <p class="work-category">Current project <span>In progress</span></p>
    <div>
      <h3>Developing pnFAM in JAX</h3>
      <p>I’m developing a JAX implementation of the proton–neutron finite-amplitude method (pnFAM) for nuclear response and β-decay. I use automatic differentiation to compute the induced fields that capture the effect of the residual interaction. The project targets GPU execution and an extension to the Fayans energy density functional.</p>
    </div>
  </article>
  <article class="work-row" id="latest-preprint">
    <p class="work-category">Preprint <span><time datetime="{{ preprint.date | date: '%Y-%m-%d' }}">{{ preprint.date | date: '%b %Y' }}</time></span></p>
    <div>
      <h3><a href="{{ preprint.url }}">{{ preprint.title }}</a></h3>
      <p>{{ preprint.summary }} <a href="{{ preprint.code_url }}">View the code on GitHub</a>.</p>
    </div>
  </article>
  <article class="work-row">
    <p class="work-category">Scientific computing <span>Apr 2026</span></p>
    <div>
      <h3><a href="https://link.aps.org/doi/10.1103/pm1t-9qlb">Large-scale β-decay calculations and r-process simulations</a></h3>
      <p>Used NSF ACCESS computing resources in a collaborative study of β-decay rates and compared how different sets of rates change the predicted abundances of heavy elements. <a href="https://github.com/YukiyaSaito/beta_decay_RSN_2025">View the data and figures on GitHub</a>.</p>
    </div>
  </article>
  <article class="work-row">
    <p class="work-category">Applied ML <span><time datetime="2025-07-25">Jul 2025</time></span></p>
    <div>
      <h3><a href="https://link.springer.com/article/10.1007/JHEP07(2025)250">ALPHA-g vertex reconstruction with deep learning</a></h3>
      <p>Mentored an undergraduate researcher on the project and co-authored the study. Our PointNet ensemble estimated antihydrogen annihilation heights from detector point clouds more accurately than conventional track fitting in simulated events.</p>
    </div>
  </article>
  <article class="work-row">
    <p class="work-category">Applied ML <span><time datetime="2025-05">May 2025</time></span></p>
    <div>
      <h3><a href="https://arxiv.org/abs/2412.17918">Neural network emulation of r-process abundances</a></h3>
      <p>Built a neural network surrogate with uncertainty estimates from a deep ensemble. In the study’s benchmark, it predicted rare-earth abundances about 20,000 times faster than the full simulation.</p>
    </div>
  </article>
  <article class="work-row">
    <p class="work-category">Data science <span>2024</span></p>
    <div>
      <h3><a href="https://link.aps.org/doi/10.1103/PhysRevC.109.054301">Bayesian model averaging for nuclear masses</a></h3>
      <p>Fit a Bayesian ensemble of competing nuclear mass models to earlier measurements. Tested how well its predictive intervals covered new measurements of neutron separation energies.</p>
    </div>
  </article>
  <article class="work-row">
    <p class="work-category">Sensitivity analysis <span><time datetime="2022-09">Sep 2022</time></span></p>
    <div>
      <h3><a href="https://doi.org/10.3847/1538-4357/ac80fc">Sensitivity analysis for rare-earth β-decay experiments</a></h3>
      <p>Used BRIKEN measurements in a variance-based sensitivity analysis to identify which β-decay half-lives and delayed neutron emission probabilities contributed most to uncertainty in predicted rare-earth abundances. <a href="https://indico.triumf.ca/event/286/contributions/3619/attachments/2683/3199/ACOT_poster-YukiyaSaito.pdf">View my research poster</a>.</p>
    </div>
  </article>
</section>
