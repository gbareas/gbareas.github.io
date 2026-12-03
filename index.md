---
layout: default
title: about
---
{%- assign a = site.author -%}
<section class="hero">
  <div class="hero-text">
    <h1 class="name">{{ a.name }}</h1>
    <p class="subtitle">Research engineer in scientific ML for physics simulation · PhD, UPC BarcelonaTech</p>
    <p>My background is in fluid mechanics, where I work with large simulation datasets, develop machine-learning models, and build reproducible analysis tools. My work spans generating data on high-performance computers, extracting useful structure, and evaluating how models behave beyond their training conditions.</p>
    <p>I hold a PhD from <a href="https://www.upc.edu/en">UPC BarcelonaTech</a> and currently lead the technical work of an ERC-funded Proof of Concept developing propulsion technology for small satellites, managing a team of seven: predoctoral and postdoctoral researchers, and bachelor's and master's students. Alongside hands-on development, I coordinate numerical and experimental work, mentor researchers, and help decide what to build and validate next.</p>
    <p class="open-to"><strong>Open to</strong> Applied Scientist, Research Scientist and Scientific ML Engineer roles where physics meets machine learning: simulation surrogates, engineering design, energy, aerospace and climate. Based in Barcelona, hybrid or remote.</p>
    {% include links.html %}
  </div>
  <figure class="portrait">
    <img src="{{ '/assets/img/portrait.svg' | relative_url }}" alt="Portrait of Guillem Barea" width="220" height="220">
  </figure>
</section>

<section class="stats" aria-label="At a glance">
  <div><b>20×</b><span>speed-up from porting an in-house C++ flow solver to GPUs</span></div>
  <a href="{{ '/publications/' | relative_url }}"><b>6</b><span>peer-reviewed papers, 3 as first author →</span></a>
  <a href="{{ '/projects/#erc-proof-of-concept' | relative_url }}"><b>Team of 7</b><span>Technical leadership of an ERC Proof of Concept →</span></a>
</section>

<section>
  <h2 class="section-title">Selected work <a class="more" href="{{ '/projects/' | relative_url }}">all projects →</a></h2>
  <div class="mini-cards">
  {%- for p in site.data.projects.featured %}
    <a class="mini-card" href="https://github.com/{{ p.repo }}">
      <img src="{{ '/assets/img/' | append: p.image | relative_url }}" alt="" loading="lazy" style="background:{{ p.bg }}">
      <span class="mc-name">{{ p.name }}</span>
      <span class="mc-tag">{{ p.tagline }}</span>
    </a>
  {%- endfor %}
  </div>
</section>

<section>
  <h2 class="section-title">News</h2>
  <table class="news">
  {%- for n in site.data.news %}
    <tr><th scope="row">{{ n.date }}</th><td>{{ n.text | markdownify | remove: '<p>' | remove: '</p>' }}</td></tr>
  {%- endfor %}
  </table>
</section>
