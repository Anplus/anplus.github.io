---
title: Awards
permalink: /awards/
---

# Awards

## Grants

<div class="year-block" markdown="1">
<div class="year">2026</div>

- [**NSF VINES Track 2: SCOPE-XR — Seeing the Channel: Optimizing Perception-aware Environments for XR**](https://www.nsf.gov/awardsearch/show-award?AWD_ID=2554332) (Co-PI)
- **Lambda Research Grant Award** (PI)
- **UGA Engineering and Computing Convergence Collaboration (EC3) Grant** (PI, USD 10,000)
- **UGA Teaming for Interdisciplinary Research (TIR) Pre-Seed Program Grant** (PI, USD 5,000)

</div>

<div class="year-block" markdown="1">
<div class="year">2025</div>

- **University of Georgia Startup Funding** (PI)

</div>

## Honors and Awards

{% for block in site.data.awards %}
<div class="year-block">
  <div class="year">{{ block.year }}</div>
  <ul>
    {% for item in block.items %}<li>{{ item }}</li>{% endfor %}
  </ul>
</div>
{% endfor %}
