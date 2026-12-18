---
layout: page
title: Articles
permalink: /articles/
---

Everything I've written, grouped by topic.

{% for category in site.categories %}
### {% if category[0] == "mlops" %}MLOps &amp; ML Platforms{% elsif category[0] == "agents" %}Agentic AI &amp; Harnesses{% elsif category[0] == "aml" %}AI for Finance &amp; Compliance{% else %}{{ category[0] | capitalize }}{% endif %}
{% for post in category[1] %}
<div style="display:flex;gap:16px;align-items:center;margin:18px 0;">
  <a href="{{ post.url | relative_url }}"><img src="{{ post.thumbnail | relative_url }}" alt="{{ post.title }}" style="width:160px;border-radius:8px;flex-shrink:0;"></a>
  <div>
    <a href="{{ post.url | relative_url }}"><strong>{{ post.title }}</strong></a><br>
    <small>{{ post.date | date: "%b %-d, %Y" }}</small><br>
    {{ post.excerpt | strip_html | truncatewords: 28 }}
  </div>
</div>
{% endfor %}
{% endfor %}
