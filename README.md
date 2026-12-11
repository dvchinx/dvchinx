<h1 align="center"><code><img src="https://i.imgur.com/6JmNI86.jpeg" height="110px" style="border-radius: 50%; object-fit: cover; transform: scale(1.1);">⠀Welcome!</code></h1>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=24&duration=2800&pause=900&color=4B9FC9&center=true&vCenter=true&width=800&lines=Backend+Developer+%7C+Java+%26+Spring;Backend+%2B+Explainable+AI;Competitive+programming+and+hackathons;Open+Source+contributor" alt="typing animation">
</p>

<p align="center">
  <a href="https://jesusflorez.cloud/portfolio"><img src="https://img.shields.io/badge/Portfolio-4B9FC9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"></a>
  <a href="https://blog.jesusflorez.cloud"><img src="https://img.shields.io/badge/Blog-0A101F?style=for-the-badge&logo=hashnode&logoColor=4B9FC9" alt="Blog"></a>
  <img src="https://img.shields.io/badge/Colombia-0A101F?style=for-the-badge&logo=googlemaps&logoColor=4B9FC9" alt="Colombia">
  <img src="https://img.shields.io/badge/Open_to_opportunities-10B981?style=for-the-badge&logo=handshake&logoColor=white" alt="Open to opportunities">
  <img src="https://komarev.com/ghpvc/?username=dvchinx&style=for-the-badge&color=4B9FC9&label=Views" alt="Profile views">
</p>

<table>
  <tr>
    <td width="60%">

### 📖 About me
I'm a **Software Engineer** focused on **backend with Java and Spring**. I care about software that can be audited and explained: systems that don't just make decisions, but record *why* they made them.

- 🏦 I build **Backend + AI** systems for the financial sector: credit scoring and fraud detection with explainable ML (SHAP).
- 🧱 I like **hexagonal architecture**: a clean, framework-free domain, tested against real infrastructure.
- 🏆 **Top 13 in Colombia on [Kattis](https://open.kattis.com/users/dvchinx)** and **Top 16 in Colombia on [AtCoder](https://atcoder.jp/users/dvchinx)**. I also compete on Codeforces and solve problems on LeetCode.
- 🛰️ **Global Nominee** at the **NASA International Space Apps Challenge 2026**.
- 🌱 I publish **open source** tools and write about what I learn on my tech [blog](https://blog.jesusflorez.cloud).
- 🇨🇴 Based in Colombia, working in Spanish and English.

  </td>
  <td width="40%" align="center">
    <img src="https://user-images.githubusercontent.com/74038190/229223263-cf2e4b07-2615-4f87-9c38-e37600f8381a.gif" width="100%" alt="developer gif" />
  </td>
  </tr>
</table>

### ⬆ What I'm up to

```yaml
working_on:
  - Florez's Suite: listening to the community and adding features
  - Weekly AtCoder and Codeforces contests in C++
learning:
  - Dynamic Programming (DP)
  - Variable-size sliding window
lets_talk_about:
  - Java, Spring Boot, AI
  - Switching to Linux
```

---

## 🚀 Featured projects

> [!TIP]
> Click a category to expand it. The **Backend + AI** projects show best how I work.

<details open>
<summary><b>🏦 Backend + AI (financial sector)</b></summary>

#### [Credit Scoring Engine](https://github.com/dvchinx/credit-scoring)
An **explainable and auditable** credit scoring engine. It decides whether to approve, reject or send an application to manual review, and **explains why** with SHAP. Every decision is tied to the exact model version and the policy in force, so it can be reconstructed months later. It includes a model registry with immutable versions (SHA-256 hash of the artifact, audited activation and rollback) and *what-if* simulation.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![Testcontainers](https://img.shields.io/badge/Testcontainers-291A3F?style=flat-square) ![Hexagonal](https://img.shields.io/badge/Hexagonal_Architecture-444444?style=flat-square)

#### [Fraud Detection Platform](https://github.com/dvchinx/fraud-detection)
**Real-time** fraud detection for transactions. Ingestion is asynchronous with Kafka (`202 Accepted`). Each transaction goes through a configurable rule engine (amount, velocity, geolocation) and an explainable ML model, and ends up approved, blocked or flagged for review. The reasoning behind every decision is recorded.

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</details>

<details>
<summary><b>🏆 Hackathons</b></summary>

#### 1. [Mars God's Eye](https://github.com/jorgefajardom-coder/NASA-GODS-EYE-) · [View](https://jorgefajardom-coder.github.io/NASA-GODS-EYE-/)
**NASA International Space Apps Challenge 2026 · 🌍 Global Nominee.** Mission planner and 3D replay viewer for a small crew (astronaut, rover and drone) at Jezero crater, built on real NASA orbital terrain (CTX, MOLA, HiRISE). It proposes FAST or SAFE routes that check time, energy and oxygen for the way out, the work at each stop and the way back with a reserve. When an observation contradicts the orbital map, it stops the affected crew member and replans from where they actually are with the resources they have left. Every decision is recorded and replayed in the browser.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![ROS 2](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white) ![NASA Data](https://img.shields.io/badge/NASA_open_data-0B3D91?style=flat-square&logo=nasa&logoColor=white)

#### 2. [CiviCO](https://github.com/dvchinx/CiviCO-Hackathon) · [View](https://civic.jesusflorez.cloud)
**Meta Global AI Developer Hackathon 2026.** Citizens of Bogotá report urban damage (potholes, open manholes, street lights, water leaks…) with a photo, a short text and a map pin. **Muse Spark** interprets each report and picks the responsible agency, and **SAM 3.1** segments the damage and blurs faces and plates. Reports of the same spot are grouped into a public issue, which is only marked as repaired when **a new photo proves it**: an agency's word is never enough. A public page ranks agencies by unanswered petitions, evasive replies and repairs confirmed or disproved by photos.

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![PostGIS](https://img.shields.io/badge/PostGIS-316192?style=flat-square&logo=postgresql&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Meta AI](https://img.shields.io/badge/Meta_AI-0467DF?style=flat-square&logo=meta&logoColor=white) ![Hexagonal](https://img.shields.io/badge/Hexagonal_Architecture-444444?style=flat-square)

#### 3. [Trazo](https://github.com/dvchinx/Trazo-Hackathon)
**Croma Hackathon (AI-Hackathon GOV-TECH).** Interactive map of **public procurement in Colombia**. It brings SECOP, RUES, the Comptroller's and the Inspector General's offices together in a single Obsidian-style graph: search for an entity and the graph shows who it contracts with, what sanctions it has and which suppliers it shares with other entities. It has collaborative investigation rooms and lets you share a graph by URL.

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white) ![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white) ![Open Data](https://img.shields.io/badge/Open_data-444444?style=flat-square)

</details>

<details>
<summary><b>🌐 My platform: <a href="https://jesusflorez.cloud">jesusflorez.cloud</a></b></summary>

#### Portfolio · [View](https://jesusflorez.cloud/portfolio) · [Repo](https://github.com/dvchinx/portfolio) · [Docs](https://deepwiki.com/dvchinx/portafolio)
React SPA with GSAP animations (ScrollTrigger, SplitText) and smooth scrolling with Lenis. Written in plain CSS, no styling frameworks.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white) ![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)

#### Collaborative blog · [View](https://blog.jesusflorez.cloud) · [Repo](https://github.com/dvchinx/blog) · [Docs](https://deepwiki.com/dvchinx/blog)
Open source static blog with Markdown posts, dynamic routes, search, categories and containerized deployment with Nginx.

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Markdown](https://img.shields.io/badge/Markdown-000000?style=flat-square&logo=markdown&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)

#### Artificial life simulation · [View](https://simulation.jesusflorez.cloud) · [Repo](https://github.com/dvchinx/simulation) · [Docs](https://deepwiki.com/dvchinx/simulation)
Evolutionary ecosystem on a 200×200 grid where every organism has a **heritable genome** that evolves through natural selection. It simulates a food chain, biomes, seasons, epidemics and migration. The server streams the state over WebSocket to a Canvas client. I cut the tick time from **139 ms to ~21 ms (6.7× faster)** by vectorizing with NumPy.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white) ![WebSocket](https://img.shields.io/badge/WebSocket-010101?style=flat-square&logo=socketdotio&logoColor=white) ![Canvas](https://img.shields.io/badge/Canvas-E34F26?style=flat-square&logo=html5&logoColor=white)

</details>

<details>
<summary><b>🧰 Open source and tools</b></summary>

#### [EazyJava](https://github.com/dvchinx/EazyJava) ⭐
Dependency-free Java library that simplifies common tasks: Python-style `print()`/`println()`, advanced casting, number base conversion and text-to-number conversion.

![Java](https://img.shields.io/badge/Java_8+-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![MIT](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

#### [Easy-Background](https://github.com/dvchinx/Easy-Background)
AI-powered image background remover and replacer.

#### [Fractal-Gallery](https://github.com/dvchinx/Fractal-Gallery)
Fractal art generator for creating images and galleries.

#### [Feelings-Detector](https://github.com/dvchinx/Feelings-Detector) · [Hand-Mesh](https://github.com/dvchinx/Hand-Mesh)
Computer vision: emotion detection through facial geometry analysis, and real-time hand mapping.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) ![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=mediapipe&logoColor=white)

</details>

<details>
<summary><b>📚 Architecture and learning</b></summary>

- [**Hexagonal-Architecture**](https://github.com/dvchinx/Hexagonal-Architecture): REST API with Spring and PostgreSQL following ports and adapters
- [**Oauth2-Spring**](https://github.com/dvchinx/Oauth2-Spring): GitHub and Google authentication with Spring Security
- [**Pizzeria-API**](https://github.com/dvchinx/Pizzeria-API): monolithic RESTful API with Spring, JPA/Hibernate and MySQL
- [**IA_Aplicada-2026**](https://github.com/dvchinx/IA_Aplicada-2026): notes from MinTIC's Applied Artificial Intelligence course, in Obsidian
- [**Java-Exercises**](https://github.com/dvchinx/Java-Exercises): Java exercises from beginner to expert (ES/EN)

</details>

---

## 🏆 Competitive programming

I solve problems in **C++** and publish the solutions, commented and organized by difficulty and source, in [**Competitive-Programming**](https://github.com/dvchinx/Competitive-Programming).

<p align="center">
  <a href="https://open.kattis.com/users/dvchinx"><img src="https://img.shields.io/badge/Kattis-Top_13_Colombia_🇨🇴-FCD116?style=for-the-badge&labelColor=0A101F" alt="Kattis: Top 13 Colombia"></a>
  <a href="https://atcoder.jp/users/dvchinx"><img src="https://img.shields.io/badge/AtCoder-Top_16_Colombia_🇨🇴-4B9FC9?style=for-the-badge&labelColor=0A101F" alt="AtCoder: Top 17 Colombia"></a>
</p>

<p>
  <a href="https://codeforces.com/profile/dvchinx_"><img src="https://img.shields.io/badge/Codeforces-dvchinx_-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces"></a>
  <a href="https://atcoder.jp/users/dvchinx"><img src="https://img.shields.io/badge/AtCoder-dvchinx-222222?style=for-the-badge" alt="AtCoder"></a>
  <a href="https://open.kattis.com/users/dvchinx"><img src="https://img.shields.io/badge/Kattis-dvchinx-0A101F?style=for-the-badge" alt="Kattis"></a>
  <a href="https://github.com/dvchinx/Competitive-Programming#leetcode-solutions"><img src="https://img.shields.io/badge/LeetCode-solutions-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode"></a>
</p>

---

## 📊 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=dvchinx&card_width=900&background=0A101F&ring=4B9FC9&fire=10B981&currStreakNum=E5E7EB&sideNums=E5E7EB&currStreakLabel=4B9FC9&sideLabels=8B95A7&dates=8B95A7&border=4B9FC9&locale=en" alt="Contribution streak" />
</p>

<p align="center">
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=dvchinx&theme=github_dark" width="100%" alt="Contribution summary" />
</p>

<table align="center">
  <tr>
    <td align="center" valign="top">
      <img src="https://github-readme-stats.vercel.app/api?username=dvchinx&locale=en&show_icons=true&hide_rank=true&bg_color=0A101F&title_color=4B9FC9&icon_color=10B981&text_color=E5E7EB&border_color=4B9FC9" alt="GitHub stats" />
    </td>
    <td align="center" valign="top">
      <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=dvchinx&locale=en&layout=compact&langs_count=8&bg_color=0A101F&title_color=4B9FC9&text_color=E5E7EB&border_color=4B9FC9" alt="Most used languages" />
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/dvchinx/dvchinx/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/dvchinx/dvchinx/output/github-contribution-grid-snake.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/dvchinx/dvchinx/output/github-contribution-grid-snake.svg" />
  </picture>
</p>

---

## 📫 Let's connect

> [!TIP]
> I'm open to opportunities as a **Backend Developer (Java/Spring)** or in **Backend + AI** roles, and to collaborating on open source projects or hackathons. If anything I do is useful to you, reach out!

<p align="center">
  <a href="https://jesusflorez.cloud"><img src="https://img.shields.io/badge/jesusflorez.cloud-4B9FC9?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  &nbsp;
  <a href="https://blog.jesusflorez.cloud"><img src="https://img.shields.io/badge/Blog-0A101F?style=for-the-badge&logo=hashnode&logoColor=4B9FC9" alt="Blog"></a>
  &nbsp;
  <a href="https://codeforces.com/profile/dvchinx"><img src="https://img.shields.io/badge/Codeforces-0A101F?style=for-the-badge&logo=codeforces&logoColor=4B9FC9" alt="Codeforces"></a>
  <!-- TODO: add your real links and uncomment
  &nbsp;
  <a href="https://www.linkedin.com/in/YOUR_USERNAME"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge" alt="LinkedIn"></a>
  &nbsp;
  <a href="mailto:YOUR_EMAIL"><img src="https://img.shields.io/badge/Email-0A101F?style=for-the-badge&logo=gmail&logoColor=4B9FC9" alt="Email"></a>
  -->
</p>
