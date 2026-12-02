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
      <li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>
    </ul>
  </div>
</section>

<h2 id="news">News</h2>

- **Oct 2026.** Our [paper on uncertainty-aware federated learning for XR systems](https://arxiv.org/abs/2610.21969) is available on arXiv.
- **May 2026.** I defended my PhD dissertation on resilient and efficient wireless networks at Ruhr University Bochum.

<h2 id="publications">Publications</h2>

See all publications on [Google Scholar]({{ site.author.googlescholar }}).

{% assign publications = site.publications | sort: "date" | reverse %}
{% for publication in publications %}
### [{{ publication.title }}]({{ publication.url | relative_url }})

*{{ publication.venue }}*, {{ publication.date | date: "%Y" }}

{{ publication.excerpt }}
{% endfor %}

[Publication archive]({{ '/publications/' | relative_url }})

<h2 id="experience">Experience</h2>

### Research Associate, Ruhr University Bochum

*July 2021–present*

I develop and evaluate signal processing and optimization algorithms for resilient wireless networks. My work includes numerical simulations, experiments with software-defined radios, contributions to funded research projects, and teaching and student supervision.

### Student Research Assistant, Ruhr University Bochum

*May 2018–June 2021*

I worked on optimization, wireless communications, and machine learning at the Chair of Digital Communication Systems.

I co-organized tutorials on AI-native joint communication and computing at IEEE VTC-Spring, ICMLCN, and ICDCS.

<h2 id="education">Education</h2>

- **2026 · Dr.-Ing., Ruhr University Bochum.** Dissertation: *Resilient and Efficient Wireless Networks: Joint Communication, Computing, and AI-Native Architectures*.
- **2021 · M.Sc. in Electrical Engineering and Information Technology, Ruhr University Bochum.** Specialization in communications engineering. Recipient of the [VDE Rhein-Ruhr Graduate Student Award](https://www.vde-rhein-ruhr.de/de/youngnet-regional/studium/preise-fuer-hervorragende-studienabschluesse/preise-studienabschluesse-2021).
- **2019 · B.Sc. in Electrical Engineering and Information Technology, Ruhr University Bochum.**
