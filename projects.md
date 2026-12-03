---
layout: page
permalink: /projects/
title: projects
lede: Research I lead and open-source tools I build, each with the evidence behind it.
---
<article class="project erc" id="erc-proof-of-concept">
  <div class="project-body">
    <h2>ERC Proof of Concept · propulsion for small satellites</h2>
    <p class="tagline">Technical lead · team of seven · UPC BarcelonaTech · 2026–now</p>
    <p>An ERC-funded Proof of Concept that takes supercritical-CO₂ flow research towards propulsion technology for small satellites in low Earth orbit. I lead the technical and scientific work: a team of seven predoctoral and postdoctoral researchers and bachelor's and master's students, the coordination of numerical and experimental work, and the decisions on what to build and validate next.</p>
    <ul class="proof">
      <li>Parametric CFD design studies of the nozzles, from Python and SU2 to large runs on the in-house GPU solver RHEA.</li>
      <li>Budget, equipment procurement and supplier evaluation for the experimental side.</li>
      <li>Mentoring the team's researchers and students alongside hands-on development.</li>
    </ul>
    <p class="stack"><span>CFD</span><span>SU2</span><span>RHEA (GPU)</span><span>Python</span><span>Project leadership</span></p>
  </div>
</article>

{%- for p in site.data.projects.featured %}
<article class="project" id="{{ p.name | slugify }}">
  <a class="project-img" href="https://github.com/{{ p.repo }}"><img src="{{ '/assets/img/' | append: p.image | relative_url }}" alt="{{ p.name }}: {{ p.tagline }}" loading="lazy" style="background:{{ p.bg }}"></a>
  <div class="project-body">
    <h2><a href="https://github.com/{{ p.repo }}">{{ p.name }}</a></h2>
    <p class="tagline">{{ p.tagline }}</p>
    <p>{{ p.summary }}</p>
    {%- if p.proof %}
    <ul class="proof">{% for x in p.proof %}<li>{{ x }}</li>{% endfor %}</ul>
    {%- endif %}
    <p class="stack">{% for s in p.stack %}<span>{{ s }}</span>{% endfor %}</p>
  </div>
</article>
{%- endfor %}

<h2 class="section-title">Tools and data</h2>
<ul class="plain-list">
{%- for t in site.data.projects.tools %}
  <li><a href="{% if t.repo %}https://github.com/{{ t.repo }}{% else %}{{ t.url }}{% endif %}">{{ t.name }}</a> · {{ t.summary }}</li>
{%- endfor %}
</ul>

<h2 class="section-title">Building now</h2>
<ul class="plain-list">
{%- for t in site.data.projects.building %}
  <li><b>{{ t.name }}</b> · {{ t.summary }}</li>
{%- endfor %}
</ul>
