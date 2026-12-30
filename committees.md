---
title: Committees
description: The organizers and the tentative program committee of TRACE 2027.
---

## Organizers

<ul class="people organizers">
  {%- for person in site.data.organizers %}
  <li><strong>{{ person.name }}</strong> {{ person.affiliation }} <a href="{{ person.scholar | escape }}" aria-label="{{ person.name }} on Google Scholar">Google Scholar</a></li>
  {%- endfor %}
</ul>

## Program committee

This list is tentative.

<ul class="people">
  {%- for person in site.data.program_committee %}
  <li><strong>{{ person.name }}</strong> {{ person.affiliation }}</li>
  {%- endfor %}
</ul>
