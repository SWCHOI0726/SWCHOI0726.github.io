---
permalink: /
title: "About Me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


I am a graduate researcher at Korea University Green School
(KU-KIST Graduate School of Energy and Environment), pursuing
a master's degree with a primary major in Energy and
Environmental Policy and a convergence major in Carbon
Neutral Climate Technology.

My research lies at the intersection of energy systems,
technology, economics, and regulatory policy. With an
academic background in Earth and Environmental Sciences,
I integrate scientific knowledge, quantitative methods,
and policy analysis to address challenges in the clean
energy transition.

My current primary research examines solar PV capacity
bunching around the 1 MW regulatory threshold in South
Korea, focusing on the relationship between regulatory
design and renewable energy investment decisions.

## Research Interests

- Energy Economics and Regulatory Policy
- Renewable Energy Deployment and Investment
- Electricity Markets and Power System Flexibility
- Geospatial Analysis and Energy Modeling
- Energy Transition and Carbon Neutrality
- Energy Resilience and Disaster Risk Reduction
- Sustainable Aviation Fuels (SAF)

## Education

**Korea University** (2026–2028, Expected)

## Contact

I welcome inquiries regarding research collaboration,
academic exchange, and energy-related research opportunities.

- **Academic Email:** [hnsn9716@korea.ac.kr](mailto:hnsn9716@korea.ac.kr)
- **Personal Email:** [hnsn9716@naver.com](mailto:hnsn9716@naver.com)
## Recent Activities
## Broader Interests

Beyond my primary academic and professional focus on energy policy, I have a strong interest in sustainable development and the Sustainable Development Goals (SDGs), particularly accessibility, barrier-free environments, and social inclusion.

Since 2023, I have been working with the Korea University Institute for Sustainability on campus accessibility initiatives aimed at creating a more inclusive and barrier-free university environment.

My experience as a KOICA Young Professional (YP) intern at the Asia Pacific Disaster Resilience Centre (APDRC) of the Korean Red Cross has also deepened my interest in humanitarian action and disaster resilience.

Through my research and social engagement, I hope to contribute to a more sustainable, inclusive, and resilient society.

[Learn more about my engagement and initiatives](/engagement/)

## 한국어 소개 (Korean Profile)

**최성웅 (SeongWoong Choi)**

고려대학교 에너지환경대학원(KU-KIST 그린스쿨) 석사과정

- 주전공: 에너지환경정책
- 융합전공: 탄소중립기후기술
- 주요 연구 분야: 에너지정책, 에너지경제, 규제정책, 에너지 시스템 및 기술, 재생에너지, 전력시장
- 관심 분야: 지속가능발전, SDGs, 접근성, 배리어프리, 사회적 포용, 인도주의, 재난복원력

에너지정책을 학술적·직업적 전문 분야로 삼고 있으며, 현재 국내 태양광 발전사업의 규제 문턱과 허가용량 집중 현상(Bunching)을 중심으로 연구하고 있습니다.

2023년부터 고려대학교 지속가능원과 함께 보다 포용적이고 접근성 높은 대학 환경을 조성하기 위한 캠퍼스 배리어프리 프로젝트를 진행하고 있습니다.

또한 대한적십자사 아시아태평양재난복원력센터(APDRC)에서의 KOICA 영프로페셔널(YP) 인턴 경험을 계기로 인도주의와 재난복원력에도 관심을 가지고 있습니다.

<style>
.recent-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 18px;
  margin: 20px 0 25px;
}

.recent-card {
  border: 1px solid var(--global-border-color);
  border-radius: 10px;
  overflow: hidden;
  background: var(--global-bg-color);
  transition: transform 0.2s, box-shadow 0.2s;
}

.recent-card:hover {
  transform: translateY(-3px);
  box-shadow: 0 5px 15px rgba(0,0,0,0.1);
}

.recent-image {
  width: 100%;
  height: 160px;
  object-fit: cover;
  display: block;
}

.recent-content {
  padding: 15px;
}

.recent-date {
  font-size: 12px;
  opacity: 0.75;
}

.recent-title {
  font-size: 16px;
  line-height: 1.4;
  margin: 10px 0;
  font-weight: 600;
}

.recent-title a {
  color: var(--global-masthead-link-color);
  text-decoration: none;
}

.recent-excerpt {
  font-size: 13px;
  line-height: 1.6;
  margin-bottom: 10px;
}

.recent-all {
  display: inline-block;
  border: 1px solid var(--global-link-color);
  border-radius: 6px;
  padding: 8px 18px;
  font-size: 14px;
  text-decoration: none !important;
  color: var(--global-link-color);
}

@media (max-width: 900px) {
  .recent-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 600px) {
  .recent-grid {
    grid-template-columns: 1fr;
  }
}
</style>

<div class="recent-grid">
{% for post in site.posts limit:3 %}
<article class="recent-card">
  {% if post.header.teaser %}
  <a href="{{ post.url | relative_url }}">
    <img class="recent-image"
         src="{{ post.header.teaser | relative_url }}"
         alt="{{ post.title | escape }}"
         loading="lazy">
  </a>
  {% endif %}
  <div class="recent-content">
    <div class="recent-date">
      {{ post.date | date: "%B %d, %Y" }}
    </div>
    <div class="recent-title">
      <a href="{{ post.url | relative_url }}">
        {{ post.title }}
      </a>
    </div>
    <div class="recent-excerpt">
      {{ post.excerpt | strip_html | truncate: 110 }}
    </div>
  </div>
</article>
{% endfor %}
</div>

<a class="recent-all" href="/year-archive/">
  View All Activities →
</a>
- Graduate School of Energy and Environment (Green School)
- Primary Major: Energy and Environmental Policy
- Convergence Major: Carbon Neutral Climate Technology

**Korea University** (2015–2025)

- B.S. in Earth and Environmental Sciences
