---
layout: page
permalink: /publications/
title: Publications
description: Publications and preprints.
nav: false
nav_order: 2
---

<!-- _pages/publications.md -->

<!-- Bibsearch Feature -->

{% include bib_search.liquid %}

<div class="publications">

{% bibliography %}

</div>

<p class="publication-note">† Corresponding author.</p>

<!-- Share publication styling with the selected publications on the homepage. -->
<link rel="stylesheet" href="{{ '/assets/css/academic-home.css' | relative_url }}" />
