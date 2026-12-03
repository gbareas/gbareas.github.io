---
layout: page
permalink: /experiments/
title: experiments
lede: "Short, timeboxed experiments on scientific ML: one question, one result, an honest caveat. Each takes about 30 minutes and has its code."
---
<article class="exp">
  <p class="exp-meta">001 · 15 Nov 2026 · uncertainty · surrogates · OOD</p>
  <h2>Does conformal coverage survive extrapolation?</h2>
  <img src="{{ '/assets/img/exp001.png' | relative_url }}" alt="Coverage of plain and normalized conformal intervals as test inputs move outside the training box" loading="lazy">
  <p>Split conformal intervals for a 5-MLP ensemble surrogate hit 90% coverage in distribution, and fall to about 1% two units outside the training box. Scaling the interval by ensemble spread slows the fall but never gets back to target. The spread itself grows more than 10× outside the box, so it works better as an <b>out-of-distribution flag</b> than as a correction, which is why METIS routes such queries back to the solver.</p>
  <p class="caveat">Caveat: one toy function and one seed. Next: 10 seeds with a band.</p>
</article>
