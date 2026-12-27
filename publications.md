---
title: Publications
permalink: /publications/
---

# Publications

<div class="pub-note">
The full list is also available on <a href="{{ site.scholar_url }}">Google Scholar</a>.
An asterisk (*) denotes co-first authors with equal contribution.
</div>

{% assign preprints = site.data.publications | where: "venue", "arXiv" %}
{% if preprints.size > 0 %}
{% include publication-group.html heading="arXiv Preprints" papers=preprints %}
{% endif %}

{% assign published = site.data.publications | where_exp: "p", "p.venue != 'arXiv'" %}
{% assign years = published | group_by: "year" | sort: "name" | reverse %}
{% for year in years %}
{% include publication-group.html heading=year.name papers=year.items %}
{% endfor %}
