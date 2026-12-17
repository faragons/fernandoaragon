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

<section class="hc-questions" id="research">
<div class="hc-wrap">
<p class="eyebrow">Research</p>
<h2 class="hc-h2">Some questions I explore</h2>
<div class="qa-grid">
<div class="qa qa-cedar qa-w4">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">01</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true"><path d="M2 21 L9 9 L13 15 L16 10 L22 21 Z"/></svg>Natural resources</span></p>
<p class="qa__q">Do mines make nearby communities richer?</p>
</div>
<div class="qa qa-clay qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">02</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true"><path d="M2 21 L9 9 L13 15 L16 10 L22 21 Z"/></svg>Natural resources</span></p>
<p class="qa__q">What happens to workers when the coal mines close?</p>
</div>
<div class="qa qa-mist qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">03</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true"><path d="M2 21 L9 9 L13 15 L16 10 L22 21 Z"/></svg>Natural resources</span></p>
<p class="qa__q">Does mining money sent to towns improve local services?</p>
</div>
<div class="qa qa-sea qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">04</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c-3 3-3 15 0 18c3-3 3-15 0-18"/></svg>Indigenous economies</span></p>
<p class="qa__q">Do secure property rights raise incomes in First Nations communities?</p>
</div>
<div class="qa qa-mist qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">05</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c-3 3-3 15 0 18c3-3 3-15 0-18"/></svg>Indigenous economies</span></p>
<p class="qa__q">Does it matter who writes the election rules?</p>
</div>
<div class="qa qa-mist qa-w3">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">06</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M4 18c4-1 6-5 6-10M10 8c3 0 7 2 8 7M3 21h18"/></svg>Environment</span></p>
<p class="qa__q">How does air pollution affect the way people work?</p>
</div>
<div class="qa qa-cedar qa-w3">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">07</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M4 18c4-1 6-5 6-10M10 8c3 0 7 2 8 7M3 21h18"/></svg>Climate and agriculture</span></p>
<p class="qa__q">How do farmers cope with extreme heat?</p>
</div>
<div class="qa qa-sea qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">08</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M4 18c4-1 6-5 6-10M10 8c3 0 7 2 8 7M3 21h18"/></svg>Climate and agriculture</span></p>
<p class="qa__q">Are small farms really more productive?</p>
</div>
<div class="qa qa-clay qa-w4">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">09</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true"><path d="M4 10h16M6 10v8M10 10v8M14 10v8M18 10v8M3 21h18M12 3l9 5H3z"/></svg>Politics and institutions</span></p>
<p class="qa__q">Does electronic voting reduce spoiled ballots?</p>
</div>
<div class="qa qa-cedar qa-w4">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">10</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linejoin="round" aria-hidden="true"><path d="M2 21 L9 9 L13 15 L16 10 L22 21 Z"/></svg>Natural resources</span></p>
<p class="qa__q">How does an oil boom shape a worker&rsquo;s whole life?</p>
</div>
<div class="qa qa-mist qa-w2">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">11</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M4 18c4-1 6-5 6-10M10 8c3 0 7 2 8 7M3 21h18"/></svg>Environment</span></p>
<p class="qa__q">What happens to families after a wildfire forces them to leave?</p>
</div>
<div class="qa qa-sea qa-w3">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">12</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c-3 3-3 15 0 18c3-3 3-15 0-18"/></svg>Indigenous economies</span></p>
<p class="qa__q">Do agreements with resource companies improve life in First Nations?</p>
</div>
<div class="qa qa-clay qa-w3">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">13</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" aria-hidden="true"><circle cx="12" cy="12" r="9"/><path d="M3 12h18M12 3c-3 3-3 15 0 18c3-3 3-15 0-18"/></svg>Indigenous economies</span></p>
<p class="qa__q">Why do people living on reserve earn less?</p>
</div>
<div class="qa qa-cedar qa-w6">
<span class="qa__mark" aria-hidden="true">?</span>
<p class="qa__meta"><span class="qa__n">14</span><span class="qa__theme"><svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" aria-hidden="true"><path d="M4 18c4-1 6-5 6-10M10 8c3 0 7 2 8 7M3 21h18"/></svg>Climate</span></p>
<p class="qa__q">Can athletes adapt to running in extreme heat?</p>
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
