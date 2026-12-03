---
layout: default
title: about
---
{%- assign a = site.author -%}
<section class="hero">
  <div class="hero-text">
    <h1 class="name">{{ a.name }}</h1>
    <p class="subtitle">Research engineer in scientific ML for physics simulation · PhD, UPC BarcelonaTech</p>
    <p>I build ML surrogates for expensive physics simulations, and the tests that say when to trust them. I also generate the multi-terabyte simulation data they are checked against. I hold a PhD (cum laude) in data-driven fluid mechanics from <a href="https://www.upc.edu/en">UPC BarcelonaTech</a>, and I currently lead the technical work of an ERC-funded Proof of Concept with a team of seven.</p>
    <p class="open-to"><strong>Open to</strong> Applied Scientist, Research Scientist and Scientific ML Engineer roles where physics meets machine learning: simulation surrogates, engineering design, energy, aerospace and climate. Based in Barcelona, hybrid or remote.</p>
    {% include links.html %}
  </div>
  <figure class="portrait">
    <img src="{{ '/assets/img/portrait.svg' | relative_url }}" alt="Portrait of Guillem Barea" width="220" height="220">
  </figure>
</section>

<section class="stats" aria-label="At a glance">
  <div><b>20×</b><span>speed-up from porting an in-house C++ flow solver to GPUs</span></div>
  <div><b>3</b><span>first-author papers in Physical Review Fluids and Physics of Fluids</span></div>
  <div><b>7</b><span>people on the ERC Proof of Concept I lead</span></div>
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
