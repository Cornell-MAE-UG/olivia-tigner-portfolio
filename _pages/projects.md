---
layout: default
title: Olivia Tigner - Portfolio
permalink: /projects/
---

<div class="gallery-container">
<div class="project-gallery">
    {% for project in site.projects %}
      <div class="gallery-item">
        <a href="{{ project.url | relative_url }}">
          {% assign cover = project.image | default: '' | strip %}
          {% if cover != '' %}
            <img src="{{ cover | relative_url }}" alt="{{ project.title }}" />
          {% endif %}
          <p>{{ project.title}}</p>
        </a>
      </div>
    {% endfor %}
</div>
</div>