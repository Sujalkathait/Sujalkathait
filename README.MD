<div align="center">

# Hi, I'm Sujal Kathait 👋

### Software Engineer · Cybersecurity · Systems Programming · AI

<img src="https://skillicons.dev/icons?i=cpp,py,ts,react,nodejs,graphql,postgres,redis,linux,git,vercel&perline=11" alt="Tech Stack Icons" />

<p align="center">
  <a href="https://getopenpass.dev/@Sujalkathait/badges?badge=merged"><img src="https://getopenpass.dev/badge/Sujalkathait/merged.svg" alt="5 PRs merged" width="180"></a>
  <a href="https://getopenpass.dev/@Sujalkathait/badges?badge=projects"><img src="https://getopenpass.dev/badge/Sujalkathait/projects.svg" alt="5 projects" width="180"></a>
  <a href="https://getopenpass.dev/@Sujalkathait/badges?badge=landmark"><img src="https://getopenpass.dev/badge/Sujalkathait/landmark.svg" alt="4.6k stars in gptme" width="180"></a>
</p>

</div>

I am a software engineer focused on building secure, efficient, and scalable systems. My passion lies at the intersection of low-level systems programming, cybersecurity, and artificial intelligence. I enjoy breaking down complex problems into clean, modular, and production-quality architectures, while valuing clear communication, analytical problem-solving, and adaptability.

---

## 🛠️ About & Skills

**Interests:** Cybersecurity • C++ • Systems Programming • System Design • Software Engineering • AI • Networking

### 🧰 Technologies & Tools

<div align="center">

**Languages** — C++ for systems · Python for AI & automation · TypeScript for web apps

<img src="https://skillicons.dev/icons?i=cpp,py,ts" alt="Languages" />

**Frontend & Backend** — React for UI · Node.js for APIs · GraphQL for data

<img src="https://skillicons.dev/icons?i=react,nodejs,graphql" alt="Frontend and Backend" />

**Database & Deployment** — PostgreSQL for data · Redis for cache · Vercel for hosting

<img src="https://skillicons.dev/icons?i=postgres,redis,vercel" alt="Database and Deployment" />

![DBMS](https://img.shields.io/badge/DBMS-4479A1?style=for-the-badge&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6600?style=for-the-badge&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FF9D00?style=for-the-badge&logo=huggingface&logoColor=white)

DBMS for schema design · Streamlit for AI apps · ChromaDB for vectors · HuggingFace for models

**Tools & OS** — Linux for systems · Git for version control

<img src="https://skillicons.dev/icons?i=linux,git" alt="Tools and OS" />

</div>

---

## 🚀 Projects

### 1. [PortFlow](https://github.com/Sujalkathait/PortFlow)
- **Problem:** Maritime ports suffer from severe operational bottlenecks, high demurrage costs, and scheduling deadlocks when vessel berthing, crane allocation, and container dispatch are handled inefficiently.
- **Approach:** Developed a full-stack maritime operations platform powered by an in-memory OS scheduling simulator (FCFS, SJF, Priority, Round Robin) with concurrency control (Mutex locks for cranes, Counting Semaphores for berths, and Deadlock detection via Wait-For Graphs). Built with a dual API architecture (REST & Apollo GraphQL) and a normalized relational DBMS.
- **Tech Stack:** ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![DBMS](https://img.shields.io/badge/DBMS-4479A1?style=flat-square&logo=database&logoColor=white) ![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
- **Outcome:** A comprehensive port management system that eliminates resource conflicts, minimizes vessel turnaround time, and provides real-time operational visibility.

### 2. [High-Level Design (HLD)](https://github.com/Sujalkathait/high-level-design)
- **Problem:** Distributed systems and scalable architecture topics are frequently explained with dense academic jargon rather than clear, visual, and practical engineering guidance.
- **Approach:** Authored an open-source visual engineering guide breaking down real-world high-level architectures. Covers DNS routing, CDNs, load balancing (L4/L7, consistent hashing), caching strategies (Cache-Aside, Write-Through), stateless server tiers, message queues, and DBMS scaling (replication & sharding) through clear diagrams and case studies.
- **Tech Stack:** ![System Design](https://img.shields.io/badge/System_Design-007ACC?style=flat-square&logo=diagramsdotnet&logoColor=white) ![Distributed Systems](https://img.shields.io/badge/Distributed_Systems-FF6F00?style=flat-square) ![Architecture](https://img.shields.io/badge/Architecture-2ea44f?style=flat-square) ![DBMS](https://img.shields.io/badge/DBMS-4479A1?style=flat-square&logo=database&logoColor=white)
- **Outcome:** A modular, production-focused engineering blueprint for understanding distributed system patterns and acing system design interviews.

### 3. [Shortly](https://github.com/Sujalkathait/shortly) | [Live Demo](https://get-shortly.vercel.app/)
- **Problem:** Long URLs are hard to share and give no visibility into who clicks them, from where, or how often.
- **Approach:** Built a full-stack URL shortener with random codes and custom aliases, real-time click analytics, and Redis-cached redirects for fast resolution. Decoupled architecture: React frontend on Vercel, modular Node.js REST API (SOLID principles) on Render, with scrypt + SHA-256 auth and HMAC-signed webhooks.
- **Tech Stack:** ![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
- **Outcome:** A production-deployed Bitly-style link shortener with live analytics, turning long links into clean, trackable short URLs.

### 4. [DocMind RAG](https://github.com/Sujalkathait/docmind-RaG)
- **Problem:** Students need a private, offline, and cost-free way to query their lecture slides and handwritten notes without dealing with hallucinations from general LLMs.
- **Approach:** Engineered a 100% offline Retrieval-Augmented Generation (RAG) assistant. It uses a strict 30-rule pedagogical system prompt and local GGUF models to generate factual, syllabus-grounded answers and code dry runs.
- **Tech Stack:** ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white) ![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6600?style=flat-square) ![HuggingFace](https://img.shields.io/badge/HuggingFace-FF9D00?style=flat-square&logo=huggingface&logoColor=white) ![Local LLMs](https://img.shields.io/badge/Local_LLMs-6366F1?style=flat-square)
- **Outcome:** A highly efficient learning tool capable of step-by-step code tracing, marks-based exam answers, and memory visualization with zero API costs.

### 5. [Movie Ticket Booking System](https://github.com/Sujalkathait/MovieTicketBookingSystem)
- **Problem:** Understanding and demonstrating core object-oriented and low-level system design principles in a real-world scenario.
- **Approach:** Developed a robust, in-memory C++ console application mimicking a real cinema. Implemented modular architecture with separate services for pricing, polymorphic payments, seating layouts, and booking management.
- **Tech Stack:** ![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=c%2B%2B&logoColor=white)
- **Outcome:** A crash-resistant, cleanly architected system showcasing strong system design principles, robust error handling, and clean code separation.

---

## 🤝 Open Source Contributions

### ✅ Merged Pull Requests (5)

#### [gptme/gptme #7580](https://github.com/gptme/gptme/pull/7580) — Python
- **Problem:** Writing `enabled = "false"` in config was read as true, so the feature stayed on.
- **Fix:** Added validation so boolean settings accept only real `true` or `false` values.
- **Result:** Wrong config now shows a clear error instead of silently doing the opposite.

#### [Arxana04/Morphora #142](https://github.com/Arxana04/Morphora/pull/142) — TypeScript
- **Problem:** The Import "Choose File" button worked only with a mouse, and picking the same file twice did nothing.
- **Fix:** Made it a real keyboard-friendly button and cleared the file input after every pick.
- **Result:** Users can import files with keyboard only, and re-picking the same file works.

#### [moaedsamer/repopulse #138](https://github.com/moaedsamer/repopulse/pull/138) — Python
- **Problem:** The secret scanner could not detect hardcoded Anthropic API keys in code.
- **Fix:** Added a detection pattern for Anthropic keys, with masking like other secrets.
- **Result:** Leaked Anthropic keys are now found and hidden in scan reports.

#### [sjsreehari/zerra #109](https://github.com/sjsreehari/zerra/pull/109) — TypeScript
- **Problem:** The website had no tests, so bugs could pass CI with only lint and build checks.
- **Fix:** Added Vitest with 21 tests for formatting and API helper functions.
- **Result:** CI now runs website tests on every change, catching bugs early.

#### [its-harsh-here/dslab #41](https://github.com/its-harsh-here/dslab/pull/41) — TypeScript
- **Problem:** An import test failed randomly because it checked the tree before the file finished loading.
- **Fix:** Made the test wait until the import appears in history before checking.
- **Result:** The flaky test is now stable and CI results can be trusted.

---

## 📊 GitHub Activity

<div align="center">
  <img src="https://github-readme-stats-eight-theta.vercel.app/api?username=Sujalkathait&show_icons=true&hide_border=true&theme=transparent" alt="Sujal's GitHub Stats" />
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=Sujalkathait&hide_border=true&theme=transparent" alt="Sujal's GitHub Streak" />
  <br/>
  <br/>
  <img src="https://ghchart.rshah.org/3776AB/Sujalkathait" alt="Sujal's Contribution Graph" />
  <br/>
  <br/>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Sujalkathait/Sujalkathait/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Sujalkathait/Sujalkathait/output/github-contribution-grid-snake.svg">
    <img alt="Sujal's GitHub Contribution Grid Snake" src="https://raw.githubusercontent.com/Sujalkathait/Sujalkathait/output/github-contribution-grid-snake.svg">
  </picture>
</div>

---

## 🔗 Connect with me

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Sujalkathait)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/sujal-kathait-283b06322)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/6OvdD6swvO/)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:sujalkathait93@gmail.com)

</div>
