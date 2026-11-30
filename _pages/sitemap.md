---
title: "Sitemap"
permalink: /sitemap/
---

- [About me]({{ '/' | relative_url }})
- [Publications]({{ '/publications/' | relative_url }})
- [Projects]({{ '/projects/' | relative_url }})
- [Curriculum vitae]({{ '/cv/' | relative_url }})

## Publication pages

{% assign papers = site.publications | sort: "date" | reverse %}
{% for paper in papers %}- [{{ paper.title }}]({{ paper.url | relative_url }})
{% endfor %}
