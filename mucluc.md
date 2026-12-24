---
layout: page
title: Mục lục
permalink: /mucluc/
---

{% assign authors = site.posts | group_by: "author" %}

{% for group in authors %}
  <h3>{% if group.name != "" %}{{ group.name }}{% else %}Tác giả khác{% endif %}</h3>
  <ul>
    {% for post in group.items %}
      <li>
        <a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a>
        <span style="color: #888; font-size: 0.9em;"> - {{ post.date | date: "%d/%m/%Y" }}</span>
      </li>
    {% endfor %}
  </ul>
{% endfor %}
