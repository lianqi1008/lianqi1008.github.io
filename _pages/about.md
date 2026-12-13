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
  <img class="academic-portrait" src="{{ '/assets/img/profile-photo.jpg' | relative_url }}" alt="Anqi Li" width="120" height="120" />
  <div>
    <p><strong>Ph.D. Student<br />Shanghai Jiao Tong University</strong></p>
    <p class="intro-links">
      <a href="https://github.com/lianqi1008">[GitHub]</a>
      <a href="https://scholar.google.com/citations?user=WLFHu5cAAAAJ&hl=en">[Google Scholar]</a>
      <a href="mailto:anqi.li@sjtu.edu.cn">[Email]</a>
    </p>
  </div>
</div>

## About Me

I am a Ph.D. student in Information and Communication Engineering at **[Shanghai Jiao Tong University (SJTU)](https://www.sjtu.edu.cn/)**, advised by **<u>Prof. Guo Lu</u>** and **<u>Prof. Wenjun Zhang</u>**. I received my M.S. degree from Beijing Jiaotong University and my B.S. degree from Wuhan University of Technology.

My research focuses on <span class="research-highlight">LLM post-training</span> and <span class="research-highlight">AIGC</span> — aligning and enhancing large models after pre-training, and building generative models for visual and multimodal content.

<div class="intro-spacer"></div>

## News

{% include news.liquid %}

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
  <!-- MapMyVisitors globe sizes itself to its parent element, so the
       inner wrapper fixes the rendered globe at 150px.
       perf: the widget is injected after window load so a slow
       mapmyvisitors.com connection never delays page rendering. -->
  <div class="visitor-globe" id="visitor-globe-slot"></div>
</div>

<script>
  /* dynamically inserted scripts load async and never block page parsing,
     so inject right away instead of waiting for the window load event */
  (function () {
    var s = document.createElement("script");
    s.type = "text/javascript";
    s.id = "mmvst_globe";
    s.src = "https://mapmyvisitors.com/globe.js?d=bAefpmVuRiVpGsSfQjKwQGdUZ9Y8uxzWP_XtyVb97DA";
    document.getElementById("visitor-globe-slot").appendChild(s);
  })();
</script>

<!-- GoatCounter page-view counter (private dashboard at https://YOURCODE.goatcounter.com) -->
<script data-goatcounter="https://lianqi.goatcounter.com/count" async src="https://gc.zgo.at/count.js"></script>

<link rel="stylesheet" href="{{ '/assets/css/academic-home.css' | relative_url }}" />
