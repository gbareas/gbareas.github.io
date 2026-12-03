---
layout: page
permalink: /cv/
title: cv
---

<h2 class="section-title">Experience</h2>
{%- for e in site.data.cv.experience %}
<div class="cv-row"><div class="cv-when">{{ e.when }}</div><div><p class="cv-role">{{ e.role }}</p><p class="cv-where">{{ e.where }}</p>
<ul>{% for x in e.points %}<li>{{ x }}</li>{% endfor %}</ul></div></div>
{%- endfor %}

<h2 class="section-title">Education</h2>
{%- for e in site.data.cv.education %}
<div class="cv-row"><div class="cv-when">{{ e.when }}</div><div><p class="cv-role">{{ e.role }}</p><p class="cv-where">{{ e.where }}</p>
{% if e.points %}<ul>{% for x in e.points %}<li>{{ x }}</li>{% endfor %}</ul>{% endif %}</div></div>
{%- endfor %}

<h2 class="section-title">Skills</h2>
{%- for s in site.data.cv.skills %}
<div class="cv-row"><div class="cv-when">{{ s.area }}</div><div><p>{{ s.items }}</p></div></div>
{%- endfor %}
