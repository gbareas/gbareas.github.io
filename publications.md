---
layout: page
permalink: /publications/
title: publications
lede: Peer-reviewed papers on high-pressure transcritical turbulence, newest first. First-author papers are marked.
---
{%- assign papers = site.data.publications.papers -%}
{%- if papers.size == 0 %}
<p class="todo">Paper list goes here, grouped by year: 3 first-author papers (Physical Review Fluids, Physics of Fluids) and 3 co-authored. To be filled from the CV.</p>
{%- else %}
{%- assign byyear = papers | group_by: "year" | sort: "name" | reverse -%}
{%- for g in byyear %}
<h2 class="year">{{ g.name }}</h2>
<ol class="pubs">
  {%- for p in g.items %}
  <li>
    <span class="badge">{{ p.short }}</span>
    <div>
      <p class="pub-title">{{ p.title }}{% if p.lead %} <span class="first">first author</span>{% endif %}</p>
      <p class="pub-authors">{{ p.authors | replace: "G. Barea", "<u>G. Barea</u>" }}</p>
      <p class="pub-venue"><i>{{ p.venue }}</i> ({{ p.year }})
        {% if p.doi %}<a href="https://doi.org/{{ p.doi }}">doi</a>{% endif %}
        {% if p.pdf and p.pdf != "" %}<a href="{{ p.pdf }}">pdf</a>{% endif %}</p>
    </div>
  </li>
  {%- endfor %}
</ol>
{%- endfor %}
{%- endif %}

<h2 class="year">Thesis and open data</h2>
<ol class="pubs">
{%- assign extra = site.data.publications.thesis | concat: site.data.publications.data -%}
{%- for p in extra %}
  <li><span class="badge">{{ p.short }}</span>
    <div><p class="pub-title">{{ p.title }}</p>
    <p class="pub-venue"><i>{{ p.venue }}</i> <a href="https://doi.org/{{ p.doi }}">doi</a></p></div></li>
{%- endfor %}
</ol>
