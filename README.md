<div align="center">

```
██╗  ██╗ █████╗ ███╗   ██╗██╗  ██╗ █████╗ ██╗██╗   ██╗ █████╗ 
██║ ██╔╝██╔══██╗████╗  ██║██║  ██║██╔══██╗██║╚██╗ ██╔╝██╔══██╗
█████╔╝ ███████║██╔██╗ ██║███████║███████║██║ ╚████╔╝ ███████║
██╔═██╗ ██╔══██║██║╚██╗██║██╔══██║██╔══██║██║  ╚██╔╝  ██╔══██║
██║  ██╗██║  ██║██║ ╚████║██║  ██║██║  ██║██║   ██║   ██║  ██║
╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═══╝╚═╝  ╚═╝╚═╝  ╚═╝╚═╝   ╚═╝   ╚═╝  ╚═╝
```

<h2>Kanhaiya Yadav</h2>
<h3>Backend Developer · AI Engineering · Full Stack</h3>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=2800&pause=700&color=00B4D8&center=true&vCenter=true&width=700&lines=Node.js+%7C+Express.js+%7C+PostgreSQL+%7C+Prisma;Python+%7C+FastAPI+%7C+Qdrant+%7C+RAG;Building+reliable+APIs+and+grounded+AI+systems;React+%7C+Next.js+%7C+TypeScript+%7C+Docker;Always+learning%2C+building%2C+and+shipping)](https://git.io/typing-svg)

**Building reliable APIs, intelligent retrieval systems, and products that handle real-world edge cases.**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kanhaiya-yadav-2426a9330/)
[![X](https://img.shields.io/badge/X-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/Kanhaiya_ya01)
[![Medium](https://img.shields.io/badge/Medium-181717?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@kanhaiyakumar25213)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kanhaiyakumar25213@gmail.com)

</div>

---

## `$ whoami`

```yaml
name: Kanhaiya Yadav
education: B.Tech CSE (AI/ML) · 2023–2027
university: IILM University, Greater Noida
cgpa: 8.27 / 10
location: Greater Noida, India
focus:
  - Backend engineering and REST API design
  - Database consistency, concurrency and reliability
  - Retrieval-augmented generation and semantic search
  - Full stack product development
currently_building: HookRelay
open_to: Software Engineering · Backend · AI Engineering roles
```

I am a final-year computer science student with two software development internships and a growing interest in the engineering behind reliable systems. I enjoy designing APIs, modeling data, making concurrent operations predictable, and integrating AI into products where it solves a real problem.

### Engineering at a glance

| 20+ | 50+ | 126 | 14 |
| :---: | :---: | :---: | :---: |
| REST API endpoints | Reusable UI components | Lecture videos indexed | Relational data models |

---

## Experience

### ASTRAFASH LLP — Full Stack Developer Intern

`Jun 2026 – Aug 2026` · Greater Noida, India

**Stack:** Node.js · Express.js · PostgreSQL · Prisma · Zod · Next.js · React · TypeScript · Docker

- Designed and implemented **20+ REST API endpoints**, with schema-based validation and structured error handling.
- Tested API workflows using Postman and Docker; connected backend services to **12 production Next.js dashboard pages** with URL-driven filtering, loading states and error handling.
- Built **50+ reusable React/TypeScript components** and contributed to a shared UI library used by **two authenticated applications** on a B2B supply-chain platform.

### Kasper Infotech — Frontend Developer Intern

`Jun 2025 – Aug 2025` · Greater Noida, India

**Stack:** React · REST APIs · JavaScript

- Delivered **10+ reusable React components** with REST API integration.
- Used code splitting and `React.memo` to optimize rendering and avoid unnecessary work.

---

## Selected projects

### 01 · Kioku — Video RAG & Semantic Lecture Search

[Repository](https://github.com/Kanhaiyadav01/Kioku)

A lecture search engine that retrieves the relevant moment in a YouTube video and optionally answers questions from the transcript in English or Hinglish.

**Stack:** `Python` `FastAPI` `Qdrant` `Sentence-Transformers` `Faster-Whisper` `yt-dlp` `Groq` `Gemini`

| Dimension | Implementation |
| --- | --- |
| Corpus | 126 lecture videos · 2,933 precomputed transcript chunks |
| Segmentation | 75-second windows with 15-second overlap |
| Retrieval | 384-dimensional all-MiniLM-L6-v2 embeddings, cosine-based search and lexical title re-ranking |
| Grounding | Three layers: retrieval cutoff, model refusal and citation filtering |

**Architecture**

```text
YouTube → Audio → Faster-Whisper → Time-aligned chunks
                                       ↓
                         Embeddings → Qdrant index
                                       ↓
Question → Retrieval + title boost → Timestamp results
                                       ↓
                           Optional grounded LLM answer
```

- Batched VAD transcription, atomic caching and deterministic chunk IDs make ingestion resumable and avoid duplicate indexing.
- A retrieval-only endpoint returns timestamped results without calling an LLM; an embedded YouTube player lets users seek directly to the matched moment.
- The answer pipeline rejects queries without qualifying retrieval hits, prompts the model to refuse unsupported questions, and removes ungrounded citation links instead of presenting them as evidence.

---

### 02 · CareFlow HIMS — Hospital Information Management System

[Repository](https://github.com/Kanhaiyadav01/CareFlow-HIMS) · [Live demo (fictional data)](https://careflow-hims-48h-7cd2.vercel.app) · [Architecture](https://github.com/Kanhaiyadav01/CareFlow-HIMS/blob/main/docs/ARCHITECTURE.md)

A hospital operations MVP covering patient registration, appointments, consultations, admission, billing and discharge.

**Stack:** `Node.js` `Next.js` `TypeScript` `PostgreSQL` `Prisma` `Zod` `JWT` `Supabase`

| Dimension | Implementation |
| --- | --- |
| Data model | 14 relational Prisma models |
| Access control | 3 roles: Admin, Reception and Doctor |
| Consistency | ACID transactions, partial unique indexes and row-level locks |
| Payment replay | Idempotency keys and balance checks |

**Engineering decisions**

- Enforced database-level uniqueness for appointment slots and active bed allocations to protect against concurrency conflicts.
- Locked admission and invoice rows in a consistent order before applying payments or completing discharge, reducing race conditions.
- Used unique request IDs to reject duplicate payment operations and atomic transactions to keep bed, admission and discharge state consistent.

> Evaluation MVP with synthetic records only; not a clinical or production patient-data system.

---

### 03 · HookRelay — Reliable Webhook Infrastructure

[Repository](https://github.com/Kanhaiyadav01/hookrelay) · `In active development`

A backend infrastructure project exploring event ingestion, durable delivery queues and failure recovery from first principles.

**Stack:** `Node.js` `Express.js` `PostgreSQL` `Docker`

- Built an authenticated, tenant-scoped event ingestion API with payload validation and idempotency keys.
- Persisted events and their associated delivery records in a single PostgreSQL transaction, allowing repeated requests to be handled without duplicate events.
- Experimenting with a development-only delivery worker using `FOR UPDATE SKIP LOCKED`, claim tokens, expiring leases, retries with exponential backoff and jitter, and recovery of expired deliveries.

**Current focus:** generalized delivery to external endpoints, testing failure scenarios, observability and deployment.

---

## Certifications & training

### AI-ML Virtual Internship — AICTE · EduSkills

`Jan 2026 – Mar 2026` · 10-week virtual internship

- Completed the AI-ML Virtual Internship supported by Google for Developers' India Edu Program.
- Awarded **Grade O (Outstanding)**.

---

## Technical stack

<div align="center">

### Languages

![Java](https://img.shields.io/badge/Java-B07219?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)

### Backend

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-404040?style=flat-square&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST%20APIs-475569?style=flat-square)
![JWT](https://img.shields.io/badge/JWT-111827?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3068B7?style=flat-square&logo=zod&logoColor=white)

### Databases & Data

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Prisma ORM](https://img.shields.io/badge/Prisma%20ORM-2D3748?style=flat-square&logo=prisma&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=black)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white)

### Frontend

![React.js](https://img.shields.io/badge/React.js-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8)

### AI / LLM Engineering

![RAG](https://img.shields.io/badge/RAG-475569?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings-475569?style=flat-square)
![Vector Search](https://img.shields.io/badge/Vector%20Search-475569?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt%20Engineering-475569?style=flat-square)

### Development & Testing

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![API Testing](https://img.shields.io/badge/API%20Testing-475569?style=flat-square)

</div>

---

## Engineering journal

I write about what I am learning and build projects to test those ideas in practice.

- [Reading list: system design and backend threads by @Harry_The_Nerd](https://github.com/Kanhaiyadav01/Technical-Engineering-Articles) · [Medium](https://medium.com/@kanhaiyakumar25213)
- Completed the **15 Days of Java Code** challenge by ChaiCode Labs.
- Continuing daily DSA practice in Java, alongside backend architecture and AI engineering.

### Principles I try to build with

- **Correctness before complexity** — enforce invariants where failures can actually occur.
- **Design for failure** — consider retries, duplicate requests and partial writes.
- **Grounded AI** — retrieve relevant evidence, communicate uncertainty and avoid fabricated citations.
- **Learn by shipping** — turn concepts into working implementations and document the trade-offs.

---

## GitHub activity

<div align="center">

[![GitHub statistics](https://github-readme-stats.vercel.app/api?username=Kanhaiyadav01&show_icons=true&theme=github_dark&hide_border=true)](https://github.com/Kanhaiyadav01)
[![Top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=Kanhaiyadav01&layout=compact&langs_count=6&theme=github_dark&hide_border=true)](https://github.com/Kanhaiyadav01?tab=repositories)

[![GitHub streak](https://streak-stats.demolab.com?user=Kanhaiyadav01&theme=github-dark-blue&hide_border=true)](https://github.com/Kanhaiyadav01)

[Browse repositories](https://github.com/Kanhaiyadav01?tab=repositories)

</div>

---

<div align="center">

### Open to engineering opportunities and collaboration

Interested in building dependable software with thoughtful architecture and real user impact.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kanhaiya-yadav-2426a9330/)
[![X](https://img.shields.io/badge/X-111827?style=flat-square&logo=x&logoColor=white)](https://x.com/Kanhaiya_ya01)
[![Medium](https://img.shields.io/badge/Medium-181717?style=flat-square&logo=medium&logoColor=white)](https://medium.com/@kanhaiyakumar25213)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kanhaiyakumar25213@gmail.com)

</div>
