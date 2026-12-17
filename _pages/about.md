---
layout: single
permalink: /
title: "Fernando M. Aragon"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% assign s = site.data.scholar %}

<figure class="hero-art">
<img src="{{ site.baseurl }}/images/cedar/hero.svg" alt="Illustration of coastal mountains, a cedar forest and a river meeting the Pacific, with a reed boat from Huanchaco on the waves">
</figure>

<p class="eyebrow">Professor of Economics · Simon Fraser University</p>

<p class="intro-lead">I am a Professor of Economics at Simon Fraser University (Canada). I received my PhD from the London School of Economics and joined the Department of Economics at SFU in 2010.</p>

My research relates to the fields of Development, Environmental, and Political Economics. My work is applied and explores:

<div class="areas">
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M3 34 L15 14 L21 22 L27 12 L37 34 Z"/><path d="M17 34 V27 H23 V34"/><path d="M27 12 L29 8"/></svg>
<span class="area__n">01</span>
<p class="area__title">Natural resources and institutions in local development</p>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><path d="M4 35 V22 L12 26 V22 L20 26 V14 H26 V35 Z"/><path d="M23 10 C23 7 27 7 27 4"/><path d="M31 11 C31 8 35 8 35 5"/><path d="M10 31 H14 M17 31 H21"/></svg>
<span class="area__n">02</span>
<p class="area__title">Economic effects of pollution</p>
</div>
<div class="area">
<svg viewBox="0 0 40 40" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linejoin="round" stroke-linecap="round" aria-hidden="true"><circle cx="13" cy="12" r="5"/><path d="M13 3 V5 M4 12 H6 M20 12 H22 M6.6 5.6 L8 7 M19.4 5.6 L18 7"/><path d="M4 35 H36"/><path d="M27 35 V22"/><path d="M27 27 C22 27 20 23 20 20 C24 20 27 22 27 27"/><path d="M27 24 C27 19 30 16 35 16 C35 20 32 24 27 24"/></svg>
<span class="area__n">03</span>
<p class="area__title">Adaptation to climate change, especially of rural households in less developed countries</p>
</div>
</div>

<div class="link-row">
  <a class="btn-formal" href="https://www.dropbox.com/s/ej31jr1ilo6gv2x/CV.doc?dl=0">CV</a>
  <a class="btn-formal btn-formal--ghost" href="https://scholar.google.ca/citations?user=PqTDOgUAAAAJ&amp;hl=en">Google Scholar</a>
</div>

{% if s and s.citations %}
<div class="cites" aria-label="Google Scholar citation metrics">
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

<div class="contact">
  <div>
    <p class="contact__label">Mailing address</p>
    <p>WMX 3635<br>Department of Economics<br>Simon Fraser University<br>Burnaby, BC, V5A 1S6<br>Canada</p>
  </div>
  <div>
    <p class="contact__label">Contact</p>
    <p>Phone: +1 778 782 9107<br>Email: <a href="mailto:faragons@sfu.ca">faragons@sfu.ca</a></p>
  </div>
</div>
