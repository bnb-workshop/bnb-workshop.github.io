---
title: Tentative Schedule
---
Below is our tentative schedule for this workshop. For those unable to attend, we will do our best to provide live access to talks via Zoom.

All times are local to San Francisco (Pacific Daylight Time, UTC−7).

<table class="schedule">
<thead><tr><th>Time</th><th>Activity</th></tr></thead>
<tbody>
{%- for row in site.data.schedule %}
{%- assign speaker_profile = site.data.speakers | where: 'name', row.speaker | first %}
<tr{% if row.type %} class="event-{{ row.type | escape }}"{% endif %}><td>{{ row.time }}</td><td>{% if row.speaker %}<strong>{{ row.activity }}:</strong> {% if speaker_profile %}<a href="{{ speaker_profile.website }}" target="_blank" rel="noopener noreferrer" aria-label="{{ row.speaker | escape }} (opens in a new tab)">{{ row.speaker }}</a>{% else %}{{ row.speaker }}{% endif %}{% else %}{{ row.activity }}{% endif %}{% if row.title %}<br><em>{{ row.title }}</em>{% endif %}{% if row.abstract %}<details><summary>Abstract</summary>{{ row.abstract }}</details>{% endif %}</td></tr>
{%- endfor %}
</tbody>
</table>
