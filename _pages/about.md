---
layout: home-cedar
permalink: /
title: "Fernando M. Aragon"
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

{% assign s = site.data.scholar %}

<section class="hc-hero">
<div class="hc-wrap hc-hero__grid">
<div class="hc-hero__text">
<p class="hc-kicker">Professor of Economics · Simon Fraser University</p>
<h1 class="hc-name"><span class="hc-name__first">Fernando M.</span> <span class="hc-name__last">Aragón</span></h1>
<p class="hc-motto">I study how natural resources, institutions and policies affect local communities.</p>
<div class="hc-actions">
<a class="hc-btn" href="#research">Explore research <span aria-hidden="true">↓</span></a>
<a class="hc-textlink" href="https://www.dropbox.com/scl/fi/xcvlamjhfrxecysxmligg/CV.docx?rlkey=7kvob0ovk2u2vblvilg70jb1a&amp;dl=1">Download CV <span aria-hidden="true">↗</span></a>
</div>
</div>
<figure class="hc-hero__art">
<img src="{{ site.baseurl }}/images/cedar/hero-vancouver.jpg" alt="View from the North Shore over cedar and fir trees to Stanley Park, downtown Vancouver and the Salish Sea" width="1264" height="843">
</figure>
</div>
</section>

<div class="hc-band" aria-hidden="true"></div>

<section class="hc-about">
<div class="hc-wrap hc-about__grid">
<figure class="hc-about__portrait">
<img src="{{ site.baseurl }}/images/cedar/portrait.jpg" alt="Portrait of Fernando M. Aragón" width="600" height="800">
</figure>
<div class="hc-about__text">
<p class="eyebrow eyebrow--red">About</p>
<h2 class="hc-h2">Background</h2>
<p>I am a Professor of Economics at Simon Fraser University (Canada), where I joined the Department of Economics in 2010. I received my PhD from the London School of Economics.</p>
<p>I am an applied economist working in development economics, environmental and resource economics, and political economy. My research uses data from Peru, Canada, Ghana, India and the United Kingdom to study how natural resources, institutions and public policy shape the lives of local communities. I am an Associate Editor of the <em>Journal of Development Economics</em>.</p>
<p>Outside academia, I have advised the World Bank as a short-term consultant since 2015. Earlier, I worked as a consultant with Oxera in the UK and APOYO Consultoría in Peru, and as an economist in the Secretariat of Public Management of Peru's Office of the Prime Minister.</p>
<p>At SFU I teach Development Economics (undergraduate and graduate), Development Economics and First Nations in Canada, Natural Resource Economics, Political Economy and Intermediate Microeconomics, and I supervise honours research projects. In 2024 I received the department's Lawrence Boland Outstanding Instructor Award.</p>
<p>I am grateful to live and work on the ancestral lands of the Coast Salish peoples.</p>
<p><a href="https://scholar.google.ca/citations?user=PqTDOgUAAAAJ&amp;hl=en">Google Scholar profile →</a></p>
{% if s and s.citations %}
<div class="cites hc-about__cites" aria-label="Google Scholar citation metrics">
<p class="cites__title">Google Scholar citations</p>
<div class="cites__grid">
<div>
<div class="cites__num">{{ s.citations_fmt | default: s.citations }}</div>
<div class="cites__label">Citations</div>
{% if s.citations_since %}<div class="cites__since">{{ s.citations_since_fmt | default: s.citations_since }} since {{ s.since_year }}</div>{% endif %}
</div>
<div>
<div class="cites__num">{{ s.h_index }}</div>
<div class="cites__label">h-index</div>
{% if s.h_index_since %}<div class="cites__since">{{ s.h_index_since }} since {{ s.since_year }}</div>{% endif %}
</div>
<div>
<div class="cites__num">{{ s.i10_index }}</div>
<div class="cites__label">i10-index</div>
{% if s.i10_index_since %}<div class="cites__since">{{ s.i10_index_since }} since {{ s.since_year }}</div>{% endif %}
</div>
</div>
<p class="cites__note">Source: <a href="https://scholar.google.ca/citations?user=PqTDOgUAAAAJ&amp;hl=en">Google Scholar</a>. Updated {{ s.updated | date: "%B %-d, %Y" }}.</p>
</div>
{% endif %}
</div>
</div>
</section>

<section class="hc-areas" id="research">
<div class="hc-wrap">
<p class="eyebrow">Research</p>
<h2 class="hc-h2">Areas of work</h2>
<div class="areas">
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M3 34 L15 14 L21 22 L27 12 L37 34 Z"/><path d="M17 34 V27 H23 V34"/><path d="M27 12 L29 8"/></svg>
<span class="area__n">01</span>
<h3 class="area__title">Natural resources &amp; local development</h3>
<p class="area__text">The role of natural resources and institutions in local development.</p>
<p class="area__label">Related papers</p>
<ul class="area__papers">
<li><a href="http://www.sfu.ca/~faragons/index/Research_files/mining.pdf">Natural resources and local communities: a Peruvian gold mine</a> <span class="area__yr">2013</span></li>
<li><a href="https://doi.org/10.1016/j.resourpol.2023.104305">The long-term impact of the Peruvian mining canon</a> <span class="area__yr">2023</span></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0047272724001038">Job displacement costs of phasing out coal</a> <span class="area__yr">2024</span></li>
<li><a href="https://doi.org/10.1016/j.labeco.2018.03.007">Resource shocks, employment and gender: UK coal</a> <span class="area__yr">2018</span></li>
<li><a href="http://documents.worldbank.org/curated/en/2015/06/24738816/socioeconomic-impact-mining-local-communities-africa">Local impacts of resource abundance (World Bank)</a> <span class="area__yr">2015</span></li>
</ul>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><circle cx="20" cy="20" r="15"/><path d="M5 20 H35"/><path d="M20 5 C13 12 13 28 20 35 C27 28 27 12 20 5"/></svg>
<span class="area__n">02</span>
<h3 class="area__title">Indigenous economies</h3>
<p class="area__text">Economic issues of Indigenous economies and communities.</p>
<p class="area__label">Related papers</p>
<ul class="area__papers">
<li><a href="http://www.sfu.ca/~faragons/index/Research_files/final_JDE.pdf">Do better property rights improve local income? First Nations treaties</a> <span class="area__yr">2015</span></li>
<li><a href="https://www.dropbox.com/s/uruxvw70bvf4ntl/lawful.pdf?dl=0">Property rights on First Nations reserve land</a> <span class="area__yr">2020</span></li>
<li><a href="https://www.aeaweb.org/articles?id=10.1257/pandp.20211100">Custom elections and local policies in First Nations</a> <span class="area__yr">2021</span></li>
</ul>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M4 35 V22 L12 26 V22 L20 26 V14 H26 V35 Z"/><path d="M23 10 C23 7 27 7 27 4"/><path d="M31 11 C31 8 35 8 35 5"/><path d="M10 31 H14 M17 31 H21"/></svg>
<span class="area__n">03</span>
<h3 class="area__title">Pollution</h3>
<p class="area__text">The economic effects of pollution.</p>
<p class="area__label">Related papers</p>
<ul class="area__papers">
<li><a href="https://onlinelibrary.wiley.com/doi/10.1111/ecoj.12244/abstract">Polluting industries and agricultural productivity: mining in Ghana</a> <span class="area__yr">2016</span></li>
<li><a href="https://doi.org/10.1016/j.jeem.2017.02.008">Particulate matter and labour supply</a> <span class="area__yr">2017</span></li>
</ul>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><circle cx="13" cy="12" r="5"/><path d="M13 3 V5 M4 12 H6 M20 12 H22 M6.6 5.6 L8 7 M19.4 5.6 L18 7"/><path d="M4 35 H36"/><path d="M27 35 V22"/><path d="M27 27 C22 27 20 23 20 20 C24 20 27 22 27 27"/><path d="M27 24 C27 19 30 16 35 16 C35 20 32 24 27 24"/></svg>
<span class="area__n">04</span>
<h3 class="area__title">Climate and agriculture</h3>
<p class="area__text">How rural households in less developed countries adapt to climate change, and how productive their farms are.</p>
<p class="area__label">Related papers</p>
<ul class="area__papers">
<li><a href="https://www.aeaweb.org/articles?id=10.1257/pol.20190316">Farmer responses to extreme heat</a> <span class="area__yr">2021</span></li>
<li><a href="https://www.sciencedirect.com/science/article/pii/S0306919221001482">Are small farms really more productive?</a> <span class="area__yr">2022</span></li>
<li><a href="https://doi.org/10.1016/j.foodpol.2024.102678">Misallocation in agriculture: plots vs farms</a> <span class="area__yr">2024</span></li>
</ul>
</div>
</div>
</div>
</section>

<section class="hc-contact">
<div class="hc-wrap hc-contact__grid">
<div>
<h2 class="hc-contact__title">Contact</h2>
<p>WMX 3635<br>Department of Economics<br>Simon Fraser University<br>Burnaby, BC, V5A 1S6<br>Canada</p>
</div>
<div>
<p class="contact__label">Email</p>
<p><a href="mailto:faragons@sfu.ca">faragons@sfu.ca</a></p>
<p class="contact__label">Phone</p>
<p>+1 778 782 9107</p>
</div>
</div>
</section>
