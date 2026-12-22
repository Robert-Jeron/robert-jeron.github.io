---
layout: home
title: "Robert-Jeron Reifert"
permalink: /
author_profile: false
---

<section class="home__intro" aria-labelledby="profile-name">
  <header class="home__heading">
    <h1 id="profile-name">{{ page.title | escape }}</h1>
    <p class="home__role">Research Associate at Ruhr University Bochum</p>
  </header>

  <p class="home__opening">I am a research associate at the <a href="https://www.dks.ruhr-uni-bochum.de/">Chair of Digital Communication Systems</a> at <a href="https://www.ruhr-uni-bochum.de/en">Ruhr University Bochum</a>, Germany. I completed my doctorate (Dr.-Ing.) there in 2026 under the supervision of <a href="https://www.dks.ruhr-uni-bochum.de/en/profiles/aydin-sezgin/">Prof. Aydin Sezgin</a>.</p>
  <figure class="home__photo">
    <img src="{{ site.author.avatar | prepend: '/images/' | relative_url }}" alt="Portrait of Robert-Jeron Reifert" width="8256" height="5504" fetchpriority="high">
    <figcaption>© RUB, Marquard</figcaption>
  </figure>

  <div class="home__details">
    <p>My research focuses on <strong>resilient wireless networks</strong>, <strong>joint communication and computing</strong>, and <strong>AI-native 6G systems</strong>. I develop optimization and learning methods for cloud and edge networks, with an emphasis on resource allocation under uncertainty, federated learning, and agentic AI.</p>

    <p>I received my B.Sc. in 2019 and M.Sc. in 2021 in Electrical Engineering and Information Technology from Ruhr University Bochum.</p>

    <ul class="home__links" aria-label="Professional profiles">
      <li><a href="{{ site.author.uri }}">University profile</a></li>
      <li><a href="{{ site.author.googlescholar }}">Google Scholar</a></li>
      <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
    </ul>
  </div>
</section>

<h2 id="news">News</h2>

<div class="home__panel home__panel--news" role="region" aria-labelledby="news" tabindex="0" markdown="1">

- **Dec 7, 2026.** Currently attending the [IEEE Global Communications Conference (GLOBECOM)](https://globecom2026.ieee-globecom.org/) in Macao. 
- **Dec 3, 2026.** I presented “Agentic AI-Based Joint Computing and Networking via Mixture of Experts and Large Language Models” at the 45th meeting of the [ITG Specialist Group on Applied Information Theory](https://www.ant.uni-bremen.de/ait/) at TU Dortmund University. The meeting focused on *Next Generation Computing and Communications*. [Program](https://www.ant.uni-bremen.de/ait/programm/Programm_Oktober%202026_Dortmund.pdf)
- **Nov 2026.** Our [paper on resilient cell-free MIMO ISAC under uncertainties](https://arxiv.org/abs/2611.03054) is available on arXiv.
- **Oct 2026.** Our [paper on uncertainty-aware federated learning for XR systems](https://arxiv.org/abs/2610.21969) is available on arXiv.
- **May 2026.** I defended my PhD dissertation on resilient and efficient wireless networks at Ruhr University Bochum.
- **May 2026.** Our [paper on agentic AI for joint computing and networking](https://arxiv.org/abs/2605.02911) is available on arXiv.
- **Feb 2026.** Our [paper on deep unfolded fractional optimization for robust throughput](https://arxiv.org/abs/2602.06062) is available on arXiv.
- **Sep 2025.** Our [6G resilience white paper](https://arxiv.org/abs/2509.09005) is available on arXiv.
- **Apr 2025.** Our [paper on accelerating wireless network recovery with RIS](https://arxiv.org/abs/2504.11589) is available on arXiv.
- **Dec 2024.** Our [tutorial paper on resilience and criticality in 6G](https://arxiv.org/abs/2412.03661) is available on arXiv.
- **Jun 2024.** Our [paper on joint uncertainty injection for robust communication and computation](https://arxiv.org/abs/2406.03548) is available on arXiv.
- **Oct 2023.** Our [paper on extended reality via cooperative NOMA in hybrid cloud and edge networks](https://arxiv.org/abs/2310.06874) is available on arXiv.
- **Nov 2022.** Our [paper on optimizing the age of information in mixed-critical wireless networks](https://arxiv.org/abs/2211.05797) is available on arXiv.
- **Nov 2022.** Our [paper on RIS-enhanced resilience in cell-free MIMO](https://arxiv.org/abs/2211.00094) is available on arXiv.
- **Oct 2022.** Our [paper on joint communication and computation in hybrid cloud and edge networks](https://arxiv.org/abs/2210.02090) is available on arXiv.
- **Apr 2022.** Our [paper on resilience for mixed-critical wireless network resource management](https://arxiv.org/abs/2204.11878) is available on arXiv.
- **Feb 2022.** Our [paper on energy efficiency in rate-splitting multiple access with mixed criticality](https://arxiv.org/abs/2202.07951) is available on arXiv.
- **Jun 2021.** Our [paper on rate-splitting multiple access in cache-aided cloud radio access networks](https://arxiv.org/abs/2106.00369) is available on arXiv.
- **Apr 2021.** Our [paper on distributed resource management in cache-enabled multi-cloud radio access networks](https://arxiv.org/abs/2104.03664) is available on arXiv.

</div>

<h2 id="publications">Publications</h2>

{% assign featured_publications = site.publications | where_exp: "paper", "paper.featured_order != nil" | sort: "featured_order" %}
<section class="home__featured-publications" aria-labelledby="selected-publications">
  <h3 id="selected-publications">Selected publications</h3>
  {% for publication in featured_publications %}
    {% include home-publication.html publication=publication show_summary=true %}
  {% endfor %}
</section>

<h3 id="all-publications">Full list</h3>

See all publications on [Google Scholar]({{ site.author.googlescholar }}).

<div class="home__panel home__panel--publications" role="region" aria-labelledby="all-publications" tabindex="0">
  {% assign publications = site.publications | sort: "date" | reverse %}
  {% for publication in publications %}
    {% include home-publication.html publication=publication %}
  {% endfor %}
</div>

<h2 id="tutorials">Tutorials</h2>

- **IEEE VTC2027-Spring** · \[accepted for presentation\] [Joint Computing and Networking in 6G Networks in the Age of Agentic AI](https://events.vtsociety.org/vtc2027-spring/current-tutorials/t10/)
- **IEEE ICDCS 2025** · [AI-Native Joint Communication and Computation in 6G Networks and Beyond](https://icdcs2025.icdcs.org/tutorial-ai-native-joint-communication-and-computation-in-6g-networks-and-beyond/) · [IEEE Xplore](https://ieeexplore.ieee.org/abstract/document/11262672)
- **IEEE ICMLCN 2025** · [AI-Native Joint Communication and Computation in 6G Networks and Beyond](https://icmlcn2025.ieee-icmlcn.org/program/tutorials#A2)
- **IEEE VTC2024-Spring** · [Multi-Tier Computing in Decentralized 6G Communication Networks](https://events.vtsociety.org/vtc2024-spring/conference-sessions/tutorials-available/t5-multi-tier-computing-in-decentralized-6g-communication-networks/)

<h2 id="experience">Experience</h2>

### Research Associate, Ruhr University Bochum

*July 2021–present*

At the Chair of Digital Communication Systems at Ruhr University Bochum, I research resilient and efficient wireless networks that integrate computing across cloud, edge, and hybrid architectures. I develop signal processing and optimization algorithms and explore methods based on agentic AI, large language models, mixtures of experts, and deep and federated learning. I validate these methods through simulations in Python and MATLAB and experiments with software-defined radios. I also coordinate work in publicly funded projects such as ReMiX, 6G-ANNA, and 6GEM/6GEM+, contribute to funding proposals and reports, publish and present research internationally, deliver tutorials, and supervise student theses and seminars.

### Student Research Assistant, Ruhr University Bochum

*May 2018–June 2021*

I worked on optimization, wireless communications, and machine learning at the Chair of Digital Communication Systems.


<h2 id="education">Education</h2>

- **2026 · Dr.-Ing., Ruhr University Bochum.** Dissertation: *Resilient and Efficient Wireless Networks: Joint Communication, Computing, and AI-Native Architectures* · [Published version](https://doi.org/10.13154/294-14776).
- **2021 · M.Sc. in Electrical Engineering and Information Technology, Ruhr University Bochum.** Specialization in communications engineering. Master's thesis: *Energy Efficiency Optimization in Downlink Multi-Cloud Radio Access Networks*. Recipient of the [VDE Rhein-Ruhr Graduate Student Award](https://www.vde-rhein-ruhr.de/de/youngnet-regional/studium/preise-fuer-hervorragende-studienabschluesse/preise-studienabschluesse-2021).
- **2019 · B.Sc. in Electrical Engineering and Information Technology, Ruhr University Bochum.** Specialization in information technology. Bachelor's thesis: *Rate Splitting with UAV-Assisted Cloud-Radio Access Networks (C-RAN)*.
