---
layout: about
title: About
permalink: /
subtitle: ""
profile: false

selected_papers: false # includes a list of papers marked as "selected={true}"
social: false # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<div class="academic-intro">
  <img class="academic-portrait" src="{{ '/assets/img/profile-photo.jpg' | relative_url }}" alt="Anqi Li" width="150" height="150" />
  <div class="academic-identity">
    <h1 class="academic-name">{{ site.first_name }} {{ site.last_name }} <span class="academic-name-cn">(李安琪)</span></h1>
    <p class="intro-links">
      <a href="https://scholar.google.com/citations?user=WLFHu5cAAAAJ&hl=en">Google Scholar</a><span aria-hidden="true">|</span>
      <a href="mailto:anqi.li@sjtu.edu.cn">Email</a><span aria-hidden="true">|</span>
      <a href="https://github.com/lianqi1008">GitHub</a>
    </p>
  </div>
</div>

I am a second-year Ph.D. student at Shanghai Jiao Tong University, advised by Prof. Guo Lu and Prof. Wenjun Zhang.

My research focuses on multimodal models and agentic generation, with an interest in multimodal understanding and agent-driven visual content creation.

{% comment %}

## News

{% include news.liquid %}
{% endcomment %}

## Education

<div class="experience-list">
  <div class="experience-item">
    <img class="experience-logo" src="{{ '/assets/img/logos/sjtu.png' | relative_url }}" alt="Shanghai Jiao Tong University logo" loading="lazy" />
    <div class="experience-body">
      <div class="experience-org"><strong>Shanghai Jiao Tong University</strong></div>
      <div class="experience-role">Ph.D. in Information and Communication Engineering</div>
      <div class="experience-details">Advisors: Prof. Guo Lu and Prof. Wenjun Zhang</div>
    </div>
    <div class="experience-date">Sep 2025 – Present</div>
  </div>
  <div class="experience-item">
    <img class="experience-logo" src="{{ '/assets/img/logos/bjtu.png' | relative_url }}" alt="Beijing Jiaotong University logo" loading="lazy" />
    <div class="experience-body">
      <div class="experience-org"><strong>Beijing Jiaotong University</strong></div>
      <div class="experience-role">M.S. in Information and Communication Engineering</div>
      <div class="experience-details">Advisors: Prof. Huihui Bai and Prof. Yao Zhao</div>
    </div>
    <div class="experience-date">Sep 2022 – Jun 2025</div>
  </div>
  <div class="experience-item">
    <img class="experience-logo" src="{{ '/assets/img/logos/whut.png' | relative_url }}" alt="Wuhan University of Technology logo" loading="lazy" />
    <div class="experience-body">
      <div class="experience-org"><strong>Wuhan University of Technology</strong></div>
      <div class="experience-role">B.S. in Software Engineering</div>
    </div>
    <div class="experience-date">Sep 2018 – Jun 2022</div>
  </div>
</div>

## Experience

<div class="experience-list">
  <div class="experience-item">
    <img class="experience-logo" src="{{ '/assets/img/logos/shanghai-ai-lab.png' | relative_url }}" alt="Shanghai AI Laboratory logo" loading="lazy" />
    <div class="experience-body">
      <div class="experience-org"><strong>Shanghai Artificial Intelligence Laboratory (Shanghai AI Lab)</strong></div>
      <div class="experience-role">Research Intern</div>
      <div class="experience-details">Foundational Research Lab</div>
    </div>
    <div class="experience-date">Aug 2025 – Present</div>
  </div>
  <div class="experience-item">
    <img class="experience-logo" src="{{ '/assets/img/logos/xiaohongshu.png' | relative_url }}" alt="Xiaohongshu logo" loading="lazy" />
    <div class="experience-body">
      <div class="experience-org"><strong>Xiaohongshu</strong></div>
      <div class="experience-role">Research Intern</div>
      <div class="experience-details">Applied Algorithms & Content Understanding Group</div>
    </div>
    <div class="experience-date">Jul 2024 – Jul 2025</div>
  </div>
</div>

## Publications

<p class="publication-note">† Corresponding author.</p>

<div class="publications">

{% bibliography --group_by none --query @*[selected=true]* %}

</div>

## Services

- Reviewer, ECCV 2026

<div class="visitor-map">
  <a class="visitor-map-widget" href="https://mapmyvisitors.com/web/1c7jt" target="_blank" rel="noopener noreferrer" aria-label="View visitor map and statistics">
    <img src="https://mapmyvisitors.com/map.png?d=bAefpmVuRiVpGsSfQjKwQGdUZ9Y8uxzWP_XtyVb97DA&amp;cl=ffffff" alt="Visitor map" width="300" height="150" loading="lazy" />
  </a>
  <a href="https://mapmyvisitors.com/web/1c7jt" target="_blank" rel="noopener noreferrer">Visitor statistics</a>
</div>

<!-- GoatCounter page-view counter (private dashboard at https://YOURCODE.goatcounter.com) -->
<script data-goatcounter="https://lianqi.goatcounter.com/count" async src="https://gc.zgo.at/count.js"></script>

<link rel="stylesheet" href="{{ '/assets/css/academic-home.css' | relative_url }}" />
