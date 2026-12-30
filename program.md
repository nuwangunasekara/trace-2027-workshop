---
title: Program
description: The planned half-day program of TRACE 2027, the full-day option and the invited keynote.
---

## Half-day program

TRACE is planned as a half-day workshop, held in person. The session lengths are tentative.

<ol class="sessions">
  {%- for block in site.data.half_day %}
  <li style="--minutes: {{ block.minutes }}"><strong>{{ block.session }}</strong> {% if block.label %}{{ block.label }}{% else %}{{ block.minutes }} min{% endif %}</li>
  {%- endfor %}
</ol>

## Full-day option

PAKDD's workshop chairs may choose a full day to fit the schedule of the other workshops. A full day adds a second session of talks, which may replace the posters, depending on the number of submissions.

## Discussion panel

We will organize a panel with invited experts and a "hot chair" that lets anyone in the audience join the discussion.

## Keynote speaker

To be announced. The invited keynote will frame a space-data question for a mixed audience of AI researchers and domain scientists.
