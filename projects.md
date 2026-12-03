---
layout: page
permalink: /projects/
title: projects
lede: Open-source work, each with the evidence behind it. Code, tests and results are public.
---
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
