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
<p class="eyebrow">Professor of Economics · Simon Fraser University</p>
<h1 class="hc-hero__title">Resources, institutions and how they shape local communities</h1>
<p class="hc-lead">My research is in development, environmental and political economics. My work is applied and explores the role of natural resources and institutions in local development, the economic effects of pollution, and adaptation to climate change, especially of rural households in less developed countries.</p>
<div class="link-row">
<a class="btn-formal" href="{{ site.baseurl }}/publications/">Read the research</a>
<a class="btn-formal btn-formal--ghost" href="https://www.dropbox.com/s/ej31jr1ilo6gv2x/CV.doc?dl=0">Download CV</a>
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
<img src="{{ site.baseurl }}/images/cedar/portrait-bw.jpg" alt="Portrait of Fernando M. Aragon" width="600" height="800">
</figure>
<div class="hc-about__text">
<p class="eyebrow eyebrow--red">About</p>
<h2 class="hc-h2">Fernando M. Aragon</h2>
<p>I am a Professor of Economics at Simon Fraser University (Canada). I received my PhD from the London School of Economics and joined the Department of Economics at SFU in 2010.</p>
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

<section class="hc-areas">
<div class="hc-wrap">
<p class="eyebrow">Research</p>
<h2 class="hc-h2">Areas of work</h2>
<div class="areas">
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M3 34 L15 14 L21 22 L27 12 L37 34 Z"/><path d="M17 34 V27 H23 V34"/><path d="M27 12 L29 8"/></svg>
<span class="area__n">01</span>
<h3 class="area__title">Natural resources &amp; local development</h3>
<p class="area__text">The role of natural resources and institutions in local development.</p>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><circle cx="20" cy="20" r="15"/><path d="M5 20 H35"/><path d="M20 5 C13 12 13 28 20 35 C27 28 27 12 20 5"/></svg>
<span class="area__n">02</span>
<h3 class="area__title">Indigenous economies</h3>
<p class="area__text">Economic issues of Indigenous economies and communities.</p>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M4 35 V22 L12 26 V22 L20 26 V14 H26 V35 Z"/><path d="M23 10 C23 7 27 7 27 4"/><path d="M31 11 C31 8 35 8 35 5"/><path d="M10 31 H14 M17 31 H21"/></svg>
<span class="area__n">03</span>
<h3 class="area__title">Pollution</h3>
<p class="area__text">The economic effects of pollution.</p>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><circle cx="13" cy="12" r="5"/><path d="M13 3 V5 M4 12 H6 M20 12 H22 M6.6 5.6 L8 7 M19.4 5.6 L18 7"/><path d="M4 35 H36"/><path d="M27 35 V22"/><path d="M27 27 C22 27 20 23 20 20 C24 20 27 22 27 27"/><path d="M27 24 C27 19 30 16 35 16 C35 20 32 24 27 24"/></svg>
<span class="area__n">04</span>
<h3 class="area__title">Climate adaptation</h3>
<p class="area__text">How rural households in less developed countries adapt to climate change.</p>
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
