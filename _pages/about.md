---
title: "Wireless Networks Research"
permalink: /
author_profile: true
---

I study how wireless networks can stay reliable under disruptions and manage communication and computing resources under uncertainty. I completed my PhD at the Chair of Digital Communication Systems at Ruhr University Bochum.

<h2 id="research">Research</h2>

- **Network resilience.** Designing wireless networks that can recover from disruptions while prioritizing critical services.
- **Communication and computing.** Allocating radio and computing resources jointly to meet latency and energy goals under uncertainty.
- **AI-native 6G.** Using federated learning and agentic AI to optimize networks under changing conditions.

<h2 id="news">News</h2>

- **Oct 2026.** Our [paper on uncertainty-aware federated learning for XR systems](https://arxiv.org/abs/2610.21969) is available on arXiv.
- **May 2026.** I defended my PhD dissertation on resilient and efficient wireless networks at Ruhr University Bochum.

<h2 id="publications">Selected publications</h2>

{% assign publications = site.publications | sort: "date" | reverse %}
{% for publication in publications %}
### [{{ publication.title }}]({{ publication.url | relative_url }})

*{{ publication.venue }}*, {{ publication.date | date: "%Y" }}

{{ publication.excerpt }}
{% endfor %}

[Publication archive]({{ '/publications/' | relative_url }})

<h2 id="experience">Experience &amp; education</h2>

- **2026 · PhD, Ruhr University Bochum.** Dissertation: *Resilient and Efficient Wireless Networks: Joint Communication, Computing, and AI-Native Architectures*.
- **2024–2025 · Conference tutorials on AI-native 6G.** Co-organized tutorials on joint communication and computing at IEEE VTC-Spring, ICMLCN, and ICDCS.
- **2019, 2021 · B.Sc. and M.Sc., Ruhr University Bochum.** Electrical Engineering and Information Technology.
