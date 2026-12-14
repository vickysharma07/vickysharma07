
<!-- ═══════════════════════════════════════════════════ -->
<!--                  VICKY SHARMA                       -->
<!--             ENGINEERING PORTFOLIO                   -->
<!-- ═══════════════════════════════════════════════════ -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=venom&height=280&color=0:080b12,50:312e81,100:0891b2&text=VICKY%20SHARMA&fontSize=65&fontColor=ffffff&stroke=818cf8&strokeWidth=1&animation=fadeIn&desc=SOFTWARE%20ENGINEERING%20%7C%20INTELLIGENT%20SYSTEMS&descSize=16&descAlignY=75"/>

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&duration=2800&pause=800&color=A78BFA&center=true&vCenter=true&width=800&lines=Engineering+Solutions%2C+Not+Just+Code.;Backend+Engineering+%7C+System+Design;FinTech+%7C+Algorithms+%7C+Applied+AI;Exploring+High-Performance+Software+Systems;Building.+Learning.+Optimizing." alt="Engineering profile"/>

<br/>

<a href="https://www.linkedin.com/in/vicky-sharma-884513397/">
<img src="https://img.shields.io/badge/LINKEDIN-111827?style=for-the-badge&logo=linkedin&logoColor=38bdf8"/>
</a>
<a href="https://github.com/vickysharma07?tab=repositories">
<img src="https://img.shields.io/badge/PROJECTS-111827?style=for-the-badge&logo=github&logoColor=c4b5fd"/>
</a>

<br/><br/>

<img src="https://img.shields.io/badge/GRADUATION-2028-818cf8?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/LOCATION-INDIA-22d3ee?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/STATUS-OPEN_TO_INTERNSHIPS-22c55e?style=flat-square&labelColor=111827"/>
<img src="https://komarev.com/ghpvc/?username=vickysharma07&style=flat-square&color=818cf8&label=PROFILE+VIEWS"/>

</div>

---

## ◈ 01 / ENGINEERING PROFILE

<table>
<tr>
<td width="65%" valign="top">

### Building at the intersection of software and intelligence.

I am an Information Technology undergraduate at **ABES Institute of Technology**, passionate about building reliable software systems, developing backend applications, and applying artificial intelligence to real-world engineering problems.

My projects span financial technology, payment orchestration, algorithmic trading infrastructure, computer vision, and predictive analytics.

I am currently strengthening my foundations in **Data Structures, Algorithms, Java, Spring Boot, Backend Engineering, and System Design**.

</td>
<td width="35%" valign="top">

### Developer Identity

```yaml
name: Vicky Sharma
username: vickysharma07
role: Aspiring SDE
degree: B.Tech IT
batch: 2024-2028
location: India

focus:
  - Backend Engineering
  - Financial Technology
  - Software Architecture
  - Applied AI
  - High-Performance Systems

status: Open to internships
```

</td>
</tr>
</table>

---

## ◈ 02 / ENGINEERING DOMAINS

<table>
<tr>
<td width="50%" valign="top">

### ⚙️ Backend Engineering

- REST API development
- Application architecture
- Database integration
- Authentication and authorization
- Backend service development

</td>
<td width="50%" valign="top">

### ⚡ Software Systems

- C++ application development
- Algorithmic problem solving
- Performance-oriented programming
- Data structures
- Testing and benchmarking

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🧠 Applied Intelligence

- Computer vision
- Human pose estimation
- Machine learning
- Predictive analytics
- LLM integration

</td>
<td width="50%" valign="top">

### 💳 Financial Technology

- Payment orchestration
- Transaction lifecycle management
- Payment routing
- Fault tolerance
- Financial infrastructure

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🔧 Development Infrastructure

- Git and GitHub
- Docker fundamentals
- Linux environments
- Dependency management
- Build systems

</td>
<td width="50%" valign="top">

### 🏗️ Software Architecture

- System design fundamentals
- Modular architecture
- Database design
- Service communication
- Reliability and scalability

</td>
</tr>
</table>

---

## ◈ 03 / SELECTED ENGINEERING PROJECTS

### `01` — PayGrid | Payment Orchestration Platform

<img src="https://img.shields.io/badge/DOMAIN-FINTECH-22d3ee?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/FOCUS-PAYMENT_ORCHESTRATION-818cf8?style=flat-square"/>
<img src="https://img.shields.io/badge/ARCHITECTURE-BACKEND_SYSTEMS-22c55e?style=flat-square"/>

A payment orchestration platform and simulated payment processing engine designed to explore intelligent transaction routing, multi-gateway integration, transaction reliability, and modern financial infrastructure.

**Conceptual System Architecture**

```mermaid
flowchart TD
    A[Merchant Application] --> B[Payment API]
    B --> C[Transaction Validation]
    C --> D[Payment Orchestration Engine]
    D --> E[Intelligent Routing]
    E --> F[Simulated Gateway A]
    E --> G[Simulated Gateway B]
    E --> H[Simulated Gateway C]
    F --> I[Transaction Result]
    G --> I
    H --> I
    I --> J{Payment Successful?}
    J -->|Yes| K[Transaction Ledger]
    J -->|No| L[Failover and Retry]
    L --> E
    K --> M[Payment Response]
    K --> N[Analytics Dashboard]
```

**Engineering Objectives**

| Component | Purpose |
|-----------|---------|
| Payment API | Centralized payment interface |
| Orchestration Engine | Coordinate payment processing |
| Routing Engine | Select appropriate payment gateway |
| Gateway Simulator | Simulate payment provider responses |
| Failover Mechanism | Handle gateway failures |
| Transaction Ledger | Maintain transaction records |
| Analytics | Monitor transaction outcomes |

**Core Engineering Focus**

- Payment orchestration and transaction processing
- Multi-gateway routing strategies
- Fault tolerance and payment reliability
- Transaction lifecycle management
- Scalable financial infrastructure

> PayGrid is a simulated payment infrastructure project intended for software engineering and system design exploration.

[![Source Code](https://img.shields.io/badge/EXPLORE_SOURCE_CODE-111827?style=for-the-badge&logo=github&logoColor=22d3ee)](https://github.com/vickysharma07/PayGrid)

---

### `02` — High-Performance Matching Engine

<img src="https://img.shields.io/badge/DOMAIN-TRADING_SYSTEMS-818cf8?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/LANGUAGE-C++-00599C?style=flat-square&logo=cplusplus"/>
<img src="https://img.shields.io/badge/BUILD-CMAKE-064F8C?style=flat-square&logo=cmake"/>

A C++ order matching engine exploring the engineering principles behind electronic trading infrastructure.

**Conceptual System Architecture**

```mermaid
flowchart LR
    A[Incoming Orders] --> B[Order Processing]
    B --> C[Matching Engine]
    C <--> D[Order Book]
    C --> E[Trade Execution]
    E --> F[Execution Results]
```

**Engineering Focus**

- Order processing and matching algorithms
- Efficient data structure selection
- Modular C++ architecture
- Performance measurement and benchmarking
- Software testing

[![Source Code](https://img.shields.io/badge/EXPLORE_SOURCE_CODE-111827?style=for-the-badge&logo=github&logoColor=a78bfa)](https://github.com/vickysharma07/Matching-engine)

---

### `03` — AthliX | AI Sports Intelligence

<img src="https://img.shields.io/badge/DOMAIN-COMPUTER_VISION-f97316?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/BACKEND-FASTAPI-009688?style=flat-square&logo=fastapi"/>
<img src="https://img.shields.io/badge/FRONTEND-REACT-61DAFB?style=flat-square&logo=react&logoColor=black"/>

An AI-powered sports talent assessment platform focused on analyzing cricket batting performance through computer vision and intelligent feedback.

**System Architecture**

```mermaid
flowchart TD
    A[Player Video Upload] --> B[FastAPI Backend]
    B --> C[MediaPipe Pose Estimation]
    C --> D[Landmark Extraction]
    D --> E[Biomechanical Metrics]
    E --> F[Performance Scoring]
    F --> G[LLM Feedback Generation]
    F --> H[Performance Report]
    G --> H
    H --> I[React Dashboard]
```

**Engineering Highlights**

| Component | Implementation |
|-----------|----------------|
| Computer Vision | MediaPipe Pose Landmarker |
| Backend | FastAPI and Python |
| Frontend | React and Tailwind CSS |
| Performance Analysis | Joint angles and movement metrics |
| Feedback | LLM-assisted recommendations |
| Data Storage | MongoDB / File-based storage |

The platform separates numerical performance scoring from language-model feedback to keep the assessment grounded in computed metrics.

[![Source Code](https://img.shields.io/badge/EXPLORE_SOURCE_CODE-111827?style=for-the-badge&logo=github&logoColor=f97316)](https://github.com/vickysharma07/AthliX)

---

### `04` — Project FORESIGHT | Predictive Intelligence

<img src="https://img.shields.io/badge/DOMAIN-MACHINE_LEARNING-22c55e?style=flat-square&labelColor=111827"/>
<img src="https://img.shields.io/badge/MODEL-RANDOM_FOREST-818cf8?style=flat-square"/>
<img src="https://img.shields.io/badge/DASHBOARD-STREAMLIT-FF4B4B?style=flat-square&logo=streamlit"/>

A machine learning application for demand forecasting and inventory risk assessment.

**Data Processing Pipeline**

```mermaid
flowchart LR
    A[Historical Sales] --> B[Preprocessing]
    B --> C[Feature Engineering]
    C --> D[Random Forest]
    D --> E[Demand Forecast]
    E --> F[Inventory Risk]
    F --> G[Streamlit Dashboard]
```

**Core Capabilities**

- Historical sales data processing
- Machine learning-based demand forecasting
- Inventory risk classification
- Product-level analytics
- Interactive business intelligence dashboard

[![Source Code](https://img.shields.io/badge/EXPLORE_SOURCE_CODE-111827?style=for-the-badge&logo=github&logoColor=22c55e)](https://github.com/vickysharma07/Project-FORESIGHT)

---

## ◈ 04 / TECHNOLOGY ECOSYSTEM

<div align="center">

### Core Programming

<img src="https://skillicons.dev/icons?i=java,cpp,python,js&theme=dark"/>

### Application Engineering

<img src="https://skillicons.dev/icons?i=fastapi,nodejs,express,react,vite,tailwind,html,css&theme=dark"/>

### Database Technologies

<img src="https://skillicons.dev/icons?i=mongodb,sqlite&theme=dark"/>

### Development Infrastructure

<img src="https://skillicons.dev/icons?i=git,github,docker,linux,ubuntu,cmake,vscode&theme=dark"/>

### Artificial Intelligence & Data Engineering

<img src="https://img.shields.io/badge/NumPy-111827?style=for-the-badge&logo=numpy&logoColor=4dabcf"/>
<img src="https://img.shields.io/badge/Pandas-111827?style=for-the-badge&logo=pandas&logoColor=c4b5fd"/>
<img src="https://img.shields.io/badge/Scikit--Learn-111827?style=for-the-badge&logo=scikitlearn&logoColor=f97316"/>
<img src="https://img.shields.io/badge/MediaPipe-111827?style=for-the-badge&logo=google&logoColor=22d3ee"/>
<img src="https://img.shields.io/badge/Streamlit-111827?style=for-the-badge&logo=streamlit&logoColor=f87171"/>
<img src="https://img.shields.io/badge/DuckDB-111827?style=for-the-badge&logo=duckdb&logoColor=yellow"/>

### Currently Learning

<img src="https://skillicons.dev/icons?i=spring,maven&theme=dark"/>

</div>

---

## ◈ 05 / GITHUB ENGINEERING ANALYTICS

<div align="center">

<img width="49%" src="https://github-readme-stats.vercel.app/api?username=vickysharma07&show_icons=true&hide_border=true&bg_color=0d1117&title_color=a78bfa&text_color=c9d1d9&icon_color=22d3ee&rank_icon=github"/>

<img width="49%" src="https://streak-stats.demolab.com?user=vickysharma07&theme=transparent&hide_border=true&ring=a78bfa&fire=22d3ee&currStreakLabel=a78bfa&sideLabels=a78bfa&dates=94a3b8&currStreakNum=ffffff&sideNums=ffffff"/>

<br/>

<img width="98%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=vickysharma07&theme=tokyonight"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=vickysharma07&theme=tokyonight"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=vickysharma07&theme=tokyonight"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=vickysharma07&theme=tokyonight"/>

<img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/productive-time?username=vickysharma07&theme=tokyonight&utcOffset=5.5"/>

</div>

---

## ◈ 06 / CONTRIBUTION ACTIVITY

<div align="center">

<img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=vickysharma07&bg_color=0d1117&color=a78bfa&line=22d3ee&point=ffffff&area=true&hide_border=true"/>

</div>

<!-- Enable after running the snake workflow successfully.

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/vickysharma07/vickysharma07/output/github-contribution-grid-snake-dark.svg"/>
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/vickysharma07/vickysharma07/output/github-contribution-grid-snake.svg"/>
  <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/vickysharma07/vickysharma07/output/github-contribution-grid-snake.svg"/>
</picture>

</div>

-->

---

## ◈ 07 / ENGINEERING DEVELOPMENT ROADMAP

```mermaid
flowchart TD
    A[Programming Fundamentals] --> B[Data Structures and Algorithms]
    A --> C[Java Backend Engineering]
    C --> D[Spring Boot]
    B --> E[Advanced Algorithms]
    D --> F[Database Engineering]
    D --> G[Software Architecture]
    E --> H[Performance Engineering]
    F --> I[System Design]
    G --> I
    I --> J[Distributed Systems]
    H --> K[Software Engineering]
    J --> K
```

### Current Learning Priorities

| Engineering Area | Focus |
|------------------|-------|
| DSA | Java and algorithmic problem solving |
| Backend | Spring Boot and REST APIs |
| FinTech | Payment systems and transaction processing |
| Systems | C++ and performance optimization |
| Databases | Data modeling and query fundamentals |
| Infrastructure | Docker and deployment workflows |
| System Design | Scalability and reliability fundamentals |

---

## ◈ 08 / EDUCATION

**ABES Institute of Technology, Ghaziabad**

Bachelor of Technology — Information Technology

`2024 — 2028`

---

## ◈ 09 / THE ENGINEERING MINDSET

<div align="center">

### Understand the problem.
### Design the system.
### Engineer the solution.

I am interested in software engineering internships,
technical collaborations, and challenging engineering problems.

<a href="https://www.linkedin.com/in/vicky-sharma-884513397/">
<img src="https://img.shields.io/badge/LET'S_CONNECT-111827?style=for-the-badge&logo=linkedin&logoColor=38bdf8"/>
</a>

<a href="https://github.com/vickysharma07?tab=repositories">
<img src="https://img.shields.io/badge/EXPLORE_MY_WORK-111827?style=for-the-badge&logo=github&logoColor=c4b5fd"/>
</a>

<br/><br/>

**Engineering today. Improving tomorrow.**

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&color=0:080b12,50:312e81,100:0891b2"/>

</div>
