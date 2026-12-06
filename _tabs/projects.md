---
icon: fas fa-diagram-project
order: 2
title: Projects
---

Selected infrastructure and IoT projects I have delivered at Kenya Revenue Authority.

{% assign projects = site.categories['Projects'] | sort: 'date' %}
{% for post in projects %}
<div class="card mb-3">
  <div class="card-body">
    <h3 class="card-title h5"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    <p class="text-muted small mb-2">{{ post.project_period }}</p>
    <p class="card-text mb-0">{{ post.description }}</p>
  </div>
</div>
{% endfor %}
