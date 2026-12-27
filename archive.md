---
layout: default
title: Archived projects
description: >-
  LegionForge projects that are on hold while the project focuses on Guardian,
  ConvoBox, Jeli and LFMMS.
permalink: /archive/
---

<section class="hero">
  <div class="hero-inner">
    <div class="badge">ARCHIVE</div>
    <h1>Archived <span>projects</span></h1>
    <p class="tagline">On hold while LegionForge focuses on Guardian, ConvoBox, Jeli and LFMMS.</p>
  </div>
</section>

<section>
  <div class="container">
    <p style="color: var(--dim);">
      These projects are no longer actively maintained. The code stays public, and the
      pages stay up for reference. Open issues and pull requests may not get a response.
    </p>
    <div class="product-grid">
      {% for product in site.products %}
        {% if product.status == "archived" %}
        <a class="product-card" href="/{{ product.id }}/">
          <span class="product-cat">{{ product.category }}</span>
          <h3>{{ product.name }}</h3>
          <p>{{ product.tagline }}</p>
        </a>
        {% endif %}
      {% endfor %}
    </div>
  </div>
</section>
