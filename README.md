<div align="center">

![Mohit Prakash Jain — AI, data, real-time systems and sustainable technology](assets/profile-banner.svg)

**I like figuring out how things work — then building something that makes them work better.**

[![Explore my projects](https://img.shields.io/badge/Explore_my_projects-0d8563?style=for-the-badge&logo=github&logoColor=white)](#flagship-projects)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mohit-jain-5b7194281)
[![LeetCode](https://img.shields.io/badge/LeetCode-1e293b?style=for-the-badge&logo=leetcode&logoColor=FFA116)](https://leetcode.com/u/mohitprakashchandjain/)

**MCA @ VESIT (2025–27) · Mumbai, India · Open to internships and full-time roles**

![Profile views](https://komarev.com/ghpvc/?username=Mohit-Jain-God&label=Profile%20views&color=0d8563&style=flat-square)

</div>

## Flagship projects

<a href="https://github.com/Mohit-Jain-God/ClaimDesk-AI"><img align="right" width="29%" src="https://raw.githubusercontent.com/Mohit-Jain-God/ClaimDesk-AI/main/docs/assets/reliability/preview.gif" alt="ClaimDesk AI demo showing a bill check and policy review"></a>

### [ClaimDesk AI](https://github.com/Mohit-Jain-God/ClaimDesk-AI) · Health insurance assistant

I built a seven-agent workflow that reads scanned bills, finds relevant policy clauses and estimates how two plans could split a hospital bill. Conflicting records pause the estimate for review.

`Python` `LangGraph` `FastAPI` `React` `SQLite`

**[View repository →](https://github.com/Mohit-Jain-God/ClaimDesk-AI)** · [46-second demo ↗](https://raw.githubusercontent.com/Mohit-Jain-God/ClaimDesk-AI/main/docs/assets/reliability/tour.mp4) · [Evaluation](https://github.com/Mohit-Jain-God/ClaimDesk-AI/blob/main/docs/FINAL_EVALUATION.md)

<details>
<summary>How I built it</summary>

**Example** · The hospital asks for ₹15,000. After insurer payments and a deposit, the bill shows ₹10,000 due. ClaimDesk flags the ₹5,000 difference and drafts a question for the billing desk.

**Engineering** · Each policy quote links to its source page. Python calculates amounts in integer paise, and a separate check reconciles the split before the app generates a PDF and audio summary.

**Validation** · In a 250-case synthetic evaluation, the system withheld estimates in all 40 cases with conflicting evidence or multiple unresolved treatments. The prototype uses public policy wording and simulated benefits.

</details>

<br clear="all" />

<a href="https://github.com/Mohit-Jain-God/Rider-Sync"><img align="right" width="29%" src="assets/ridersync.svg" alt="RiderSync group ride coordination"></a>

### [RiderSync](https://github.com/Mohit-Jain-God/Rider-Sync) · Live group ride coordination

Motorcyclists can follow their group on a shared map, report hazards and share an SOS location. Ride leaders can spot riders who fall behind, even as network conditions change.

`React Native` `Spring Boot` `Redis` `PostgreSQL` `Mapbox`

**[View repository →](https://github.com/Mohit-Jain-God/Rider-Sync)** · [Architecture](https://github.com/Mohit-Jain-God/Rider-Sync/blob/main/docs/ARCHITECTURE.md)

<details>
<summary>How I built it</summary>

**Live tracking** · Spring Boot broadcasts positions over STOMP and WebSockets. The map interpolates rider positions between updates, and each rider can navigate independently.

**Connection recovery** · The mobile client restores subscriptions after reconnecting and uploads queued GPS samples in batches for the correct ride.

</details>

<br clear="all" />

<a href="https://github.com/Mohit-Jain-God/Football-Ai-Scouting-System"><img align="right" width="29%" src="https://raw.githubusercontent.com/Mohit-Jain-God/Football-Ai-Scouting-System/main/docs/screenshots/01-recruitment-board.jpg" alt="Football scouting recruitment board"></a>

### [Football AI Scouting Engine](https://github.com/Mohit-Jain-God/Football-Ai-Scouting-System) · Player recruitment

Scouts can find players with similar playing styles across five European leagues and eight seasons. The dashboard compares players in the same role and helps build a shortlist for each season.

`Python` `pandas` `scikit-learn` `Streamlit`

**[View repository →](https://github.com/Mohit-Jain-God/Football-Ai-Scouting-System)** · [Live demo ↗](https://football-ai-scouting-system.streamlit.app/)

<details>
<summary>How I built it</summary>

**Player matching** · I normalized performance metrics per 90 minutes and used cosine nearest-neighbor search within each role to find similar player-seasons.

**Explaining a match** · Side-by-side percentile charts show which metrics the players share and where they differ. K-means clustering groups players by statistical profile for further scouting.

</details>

<br clear="all" />

**Also built** · [AI IDE Token Tracker](https://github.com/Mohit-Jain-God/AI_IDE_Token_traker) · A local dashboard for monitoring AI coding quotas.

## About me

I'm Mohit, an MCA student with a BSc in Computer Science. I'm interested in building useful software, understanding complex systems, and applying data and AI to real-world problems.

- **Currently building:** RiderSync, a real-time group ride coordination MVP, and Football AI Scouting, a data-driven recruitment system.
- **Currently learning:** agentic AI, RAG, tool calling, MCP and AI/data engineering.
- **Interested in:** sustainable computing, clean energy, environmental conservation, applied mathematics and innovation.

### My engineering mindset

- **Build for real problems:** distributed systems, useful AI applications and data-driven decisions.
- **Understand the internals:** why an architecture works, where bottlenecks happen, and how to improve it.
- **Experiment and innovate:** explore unfamiliar problems, prototype, test and iterate.
- **Care about impact:** green computing, energy-efficient software, climate technology, sustainable mobility and responsible AI.

## Technical stack

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-326690?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

**Backend, databases & real-time systems**

![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket%20%2F%20STOMP-0891B2?style=flat-square)

**Frontend, geospatial & data**

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-111827?style=flat-square&logo=expo&logoColor=white)
![Mapbox](https://img.shields.io/badge/Mapbox-1E293B?style=flat-square&logo=mapbox&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

**Developer tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![JUnit](https://img.shields.io/badge/JUnit_5-25A162?style=flat-square&logo=junit5&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

## Currently exploring: Agentic AI ecosystem

I'm actively learning how to build agentic systems that reason, retrieve context, use tools, execute workflows and evaluate their own outputs.

| Area | Learning roadmap |
| --- | --- |
| Agent frameworks | LangChain, LangGraph, CrewAI, AutoGen, OpenAI Agents SDK, Google ADK, PydanticAI |
| LLM application development | Tool calling, structured outputs, prompt engineering, multimodal AI, model APIs, Ollama |
| Retrieval & knowledge | RAG, LlamaIndex, Haystack, embeddings, reranking, hybrid search, knowledge graphs |
| Agent connectivity | Model Context Protocol (MCP), A2A, custom tools, REST and event-driven integrations |
| Vector search | FAISS, Chroma, Qdrant, Pinecone, pgvector |
| Evaluation & observability | LangSmith, RAGAS, DeepEval, OpenTelemetry, guardrails, human-in-the-loop |
| AI + data engineering | Apache Spark, PySpark, Databricks, Kafka, data pipelines and analytics |

*These are my current learning and exploration areas, not a claim of mastery of every framework.*

## GitHub activity

<div align="center">

<a href="https://github.com/Mohit-Jain-God?tab=overview"><img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Mohit-Jain-God&theme=github_dark" alt="GitHub contribution summary" width="98%" /></a>

<img src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=Mohit-Jain-God&theme=github_dark" alt="GitHub activity statistics" width="48%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Mohit-Jain-God&theme=github_dark" alt="Programming languages across repositories" width="48%" />

<sub>Public activity snapshots; language distribution reflects repository code, not proficiency.</sub>

</div>

## Milestones

- **MCA CET 2025:** rank 359
- **200+ DSA problems** practiced
- **Hackathon participant** — hands-on product exploration and rapid prototyping

## Beyond the keyboard

Football · Science documentaries · Philosophy · Environmental conservation · Sustainable engineering · Innovation

---

<div align="center">

**Let's build useful technology that makes the world a little better.**

[LinkedIn](https://linkedin.com/in/mohit-jain-5b7194281) · [LeetCode](https://leetcode.com/u/mohitprakashchandjain/) · [GitHub activity](https://github.com/Mohit-Jain-God#contribution-activity)

</div>
