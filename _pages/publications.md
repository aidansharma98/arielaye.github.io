---
layout: page
permalink: /papersandpresentations/
title: Papers & Presentations
description:
nav: true
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

<div class="publications">
  † indicates co-first authors.
  <h1>Journal Papers</h1>
    {% bibliography -f papers --group_by year --group_order descending %}
    <h2 class="bibliography">Accepted</h2>
      {% bibliography -f accepted --sort_by none --group_by none %}
    <h2 class="bibliography">In Revision</h2>
      {% bibliography -f inrevision --sort_by none --group_by none %}
    <h2 class="bibliography">Under Review</h2>
      {% bibliography -f underreview --sort_by none --group_by none %}
    <h2 class="bibliography">In Prep</h2>
      {% bibliography -f inprep --sort_by none --group_by none %}
  
  <h1>Conference Proceedings</h1>
    {% bibliography -f proceedings --group_by year --group_order descending %}

  <h1>Conference Presentations</h1>
    {% bibliography -f presentations --group_by year --group_order descending %}

  <h1>Other Presentations</h1>
    {% bibliography -f other --group_by year --group_order descending %}
    
  </div>
