---
layout: page
title: Blog
permalink: /blog/
nav: true
nav_order: 7
description: Research notes on language models, learning, and evaluation.
---

<ul class="post-list">
  {% for post in site.posts %}
    {% assign minutes = post.content | strip_html | number_of_words | divided_by: 200.0 | ceil | at_least: 1 %}
    <li>
      <h2 class="h3">
        <a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a>
      </h2>
      <p>{{ post.description | default: post.excerpt | strip_html | escape }}</p>
      <p class="post-meta">
        <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: '%B %-d, %Y' }}</time>
        &middot; {{ minutes }} min read
      </p>
    </li>
  {% endfor %}
</ul>
