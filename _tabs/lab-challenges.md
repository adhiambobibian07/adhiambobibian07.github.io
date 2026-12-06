---
icon: fas fa-flag
order: 3
title: Lab Challenges
---

Write-ups of hands-on security labs. Each one covers the problem statement, approach, tools, evidence and key lessons.

{% assign labs = site.categories['Lab Challenges'] | sort: 'date' %}
{% for post in labs %}
<div class="card mb-3">
  <div class="card-body">
    <h3 class="card-title h5"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
    <p class="text-muted small mb-2">{{ post.lab_tools }}</p>
    <p class="card-text mb-0">{{ post.description }}</p>
  </div>
</div>
{% endfor %}
