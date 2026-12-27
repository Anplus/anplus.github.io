---
title: Awards
permalink: /awards/
---

# Awards

## Grants

- [**NSF VINES Track 2: SCOPE-XR — Seeing the Channel: Optimizing Perception-aware Environments for XR**](https://www.nsf.gov/awardsearch/show-award?AWD_ID=2554332)
- **Lambda Research Grant Award** (USD 2,000)
- **UGA EC3 Grant** (USD 10,000)
- **UGA Teaming for Interdisciplinary Research (TIR) Pre-Seed Program Grant** (USD 5,000)
- **University of Georgia Startup Funding**

## Honors and Awards

{% for block in site.data.awards %}
<div class="year-block">
  <div class="year">{{ block.year }}</div>
  <ul>
    {% for item in block.items %}<li>{{ item }}</li>{% endfor %}
  </ul>
</div>
{% endfor %}
