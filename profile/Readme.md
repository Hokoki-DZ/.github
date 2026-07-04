<div align="center">

# ⚖️ HOKOKI — حقوقي

### AI-Powered Legal Rights Platform for Algeria

**Instant legal guidance, contract analysis, procedure tracking, and lawyer access — in one platform.**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![React](https://img.shields.io/badge/React_19-61DAFB?style=flat&logo=react&logoColor=black)](https://react.dev/)
[![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)](https://nestjs.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)](https://www.langchain.com/)
[![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=flat)](https://www.trychroma.com/)
[![Groq](https://img.shields.io/badge/Groq_Llama_3.3_70B-F55036?style=flat)](https://groq.com/)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](#license)

[Live Demo](#) · [Backend Repo](#-repositories) · [Frontend Repo](#-repositories) · [AI Service Repo](#-repositories) · [Report a Bug](#)

</div>

---

## 📖 Overview

**HOKOKI** (Arabic: _حقوقي_, "my rights") is a full-stack, AI-native legal platform built to make Algerian law understandable and actionable for everyday citizens. It was originally built for the **NCS Hackathon** and evolved into a three-service system spanning a mobile-first frontend, a production-style REST backend, and a dedicated legal AI microservice.

Instead of citizens navigating dense legal codes, scattered government portals, or paying for basic legal advice, HOKOKI puts an AI legal assistant, a contract compliance checker, a procedures tracker, and a verified lawyer marketplace behind one login.

This repository (and its two companions) are the record of that build: a realistic multi-service architecture, a retrieval-augmented legal AI agent grounded in real Algerian legal texts, and a fully designed mobile UI — the kind of end-to-end system design and delivery I look for opportunities to keep building on.

## 🧩 The Problem

| Pain point                                                                   | Impact                                         |
| ---------------------------------------------------------------------------- | ---------------------------------------------- |
| Legal knowledge is scattered across dense, hard-to-search government sources | Citizens don't know their rights               |
| No reliable everyday-language (Arabic) source for common legal questions     | Legal anxiety, bad decisions                   |
| Government procedures have no clear step-by-step guidance                    | Wasted trips, missed documents, delays         |
| Contracts are written in language non-lawyers can't evaluate                 | People sign unfair or non-compliant agreements |
| Finding a trustworthy, affordable local lawyer is hard                       | People go without legal help entirely          |

HOKOKI addresses all five in a single, mobile-first product.

## 🏗️ Repositories

This is a **multi-repository system**. Each service is independently deployable and has its own detailed README.

| Repository                                                        | Role                  | Stack                                                | Key Responsibility                                                                      |
| ----------------------------------------------------------------- | --------------------- | ---------------------------------------------------- | --------------------------------------------------------------------------------------- |
| [`HOKOKI-FrontEnd`](https://github.com/Hokoki-DZ/HOKOKI-FrontEnd) | Client application    | React 19 · Vite · TypeScript · Tailwind CSS v4       | Mobile-first UI: chat, laws browser, procedures, lawyer marketplace, document generator |
| [`HOKOKI-Backend`](https://github.com/Hokoki-DZ/HOKOKI-Backend)   | Core API & data       | NestJS 11 · PostgreSQL · TypeORM · JWT               | Auth, laws/procedures CMS, conversations, expert sessions, notifications, uploads       |
| [`hokoki-ai`](https://github.com/Hokoki-DZ/hokoki-ai)             | Legal AI microservice | Elysia · LangChain · Groq (Llama 3.3 70B) · ChromaDB | RAG-based legal Q&A, contract compliance analysis, procedure guidance                   |

## 🖇️ System Architecture

```mermaid
flowchart LR
    subgraph Client["📱 Client"]
        FE["HOKOKI-FrontEnd<br/>React 19 + Vite + Tailwind"]
    end

    subgraph Core["🗄️ Core API"]
        BE["HOKOKI-Backend<br/>NestJS + TypeORM"]
        DB[("PostgreSQL")]
    end

    subgraph AI["🧠 AI Microservice"]
        SVC["hokoki-ai<br/>Elysia + LangChain agent"]
        VDB[("ChromaDB Cloud<br/>vector store")]
        LLM["Groq · Llama 3.3 70B"]
        EMB["HuggingFace<br/>bge-base-en-v1.5"]
    end

    FE -- "REST + JWT<br/>(auth, laws, procedures, sessions)" --> BE
    FE -- "REST<br/>(chat, contract, procedure guidance)" --> SVC
    BE -- TypeORM --> DB
    SVC -- "similarity search" --> VDB
    SVC -- embeddings --> EMB
    SVC -- inference --> LLM
```

**How it fits together:**

- The **frontend** is fully explorable with local mock data — no backend required to demo the UI.
- The **backend** owns persistent state: accounts, laws catalog, procedures, conversations, expert-session bookings, notifications.
- The **AI service** is a stateless, specialized microservice: it runs a tool-calling legal agent over a Chroma vector store indexed from official Algerian legal texts (Journal Officiel, civil/commercial/penal codes, family code) and returns structured, citation-backed answers.

## ✨ Feature Highlights

<table>
<tr>
<td width="50%" valign="top">

**🤖 Legal AI Assistant**

- Multi-domain, tool-calling LangChain agent (6 specialized legal-domain search tools: commercial, civil, penal, family, personal-protection, land-conflict law)
- Retrieval-augmented answers with exact article citations, grounded in indexed Algerian legal codes
- Per-session conversational memory
- OCR + multilingual pipeline (Tesseract, PDF-to-image, language detection, translation) for scanned or non-French contract input

**📄 Contract Compliance Analyzer**

- Structured, schema-validated compliance reports (Zod)
- Per-clause severity scoring (`critical` / `warning` / `info`)
- Cites the exact contract clause **and** the exact law article it violates
- Flags legally required clauses that are missing
- Accepts raw text or uploaded PDF contracts

**🧭 Procedure Guidance**

- Classifies a citizen's situation into the right administrative procedure
- Produces step-by-step guides with required documents & offices
- Tracks per-user completion progress in the backend

</td>
<td width="50%" valign="top">

**🔐 Accounts & Access**

- JWT auth with bcrypt password hashing
- Role-based access control (citizen / expert / admin)
- Rate limiting (10 req/s burst, 200 req/min sustained)

**⚖️ Laws Browser**

- 10 legal categories, 200+ articles, full-text search
- Recent amendments tracking, bookmarking, term lookup

**👩‍⚖️ Lawyer Marketplace**

- Search/filter verified lawyers by specialty and region
- Booking, reviews, free-consultation flow
- Lawyer-side dashboard: availability, incoming requests, profile

**📝 Document Generator & Notifications**

- Guided form → generated document → download
- In-app notification feed with read/unread state and reminders

</td>
</tr>
</table>

## 🧰 Tech Stack

| Layer               | Technology                                                                                                                                                                                     |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Frontend**        | React 19, TypeScript, Vite 8, Tailwind CSS v4, React Router 7, Framer Motion, Axios, Socket.IO client                                                                                          |
| **Backend API**     | NestJS 11, TypeORM 0.3, PostgreSQL, Passport-JWT + bcrypt, class-validator, Swagger/OpenAPI, Jest + Supertest                                                                                  |
| **AI Microservice** | Elysia, LangChain + LangChain Community, Groq (`llama-3.3-70b-versatile`), ChromaDB (cloud vector store), HuggingFace Inference embeddings (`bge-base-en-v1.5`), Zod, Tesseract.js/OCR, Vitest |
| **Infra / Tooling** | Docker, ESLint/oxlint, Prettier, GitHub Actions-ready test suites                                                                                                                              |

## 🚀 Running the Full Stack Locally

Each service can run independently, but for the full experience:

```bash
# 1. Clone all three repositories
git clone https://github.com/Hokoki-DZ/HOKOKI-Backend.git
git clone https://github.com/Hokoki-DZ/HOKOKI-FrontEnd.git
git clone https://github.com/Hokoki-DZ/hokoki-ai.git

# 2. Start the core API (PostgreSQL required)
cd HOKOKI-Backend && npm install
cp .env.example .env        # fill in DB + JWT_SECRET
npm run migration:run
npm run start:dev           # → http://localhost:3000/api

# 3. Start the AI microservice
cd ../hokoki-ai && npm install
# create .env with GROQ_API_KEY, HF_TOKEN, CHROMADB_* keys
npm run dev                 # → http://localhost:8000

# 4. Start the frontend
cd ../HOKOKI-FrontEnd && npm install
npm run dev                 # → http://localhost:5173
```

See each repository's own README for full environment variable references, API documentation, and test commands.

## 📂 Repository Structure at a Glance

```
HOKOKI/
├── HOKOKI-FrontEnd/     # React 19 mobile-first client — chat, laws, procedures, lawyers, docs
├── HOKOKI-Backend/      # NestJS REST API — auth, data model, business logic, Swagger docs
└── hokoki-ai/           # Elysia + LangChain microservice — RAG legal Q&A, contract & procedure AI
```

## 🗺️ Roadmap

- [ ] Unify authentication between the AI microservice and the core backend
- [ ] Replace frontend mock data with live backend/AI integration end-to-end
- [ ] Persistent, DB-backed conversation history for the AI service (currently in-memory)
- [ ] Expand the legal corpus (full civil, commercial, and penal codes) with richer metadata indexing
- [ ] Arabic-language prompt handling and UI parity across all legal responses
- [ ] CI/CD pipelines and containerized deployment for all three services
- [ ] Real-time lawyer availability and appointment booking

## 🏆 Project Context

HOKOKI was built as a submission for the **NCS Hackathon**, designed end-to-end — architecture, data model, AI agent design, and mobile UI — to demonstrate a realistic, production-shaped approach to an AI-powered civic-tech product rather than a single-file demo.

## 📄 License

Distributed under the MIT License unless noted otherwise in an individual repository. See each repo's `LICENSE` file for details.

## 👤 Author

**Adel MERAD**
[LinkedIn](https://www.linkedin.com/in/adel-merad-57b5a4301/) · [Portfolio](#) · [Email](hliimoussa2020@gmail.com)

**Moussa HL**
[LinkedIn](https://www.linkedin.com/in/moussa-haloui-a19720247/) · [Portfolio](#) · [Email](#)

**Ramy Abdeldjalil Foul**
[LinkedIn](https://www.linkedin.com/in/ramy-abdeldjalil-foul-1aa14b296/) · [Portfolio](#) · [Email](#)

**Ramzy KEMMOUN**
[LinkedIn](https://www.linkedin.com/in/ramzy-kemmoun-1a3725237/) · [Portfolio](#) · [Email](#)

---

<div align="center">
<sub>Built with ❤️ to make legal knowledge accessible to every Algerian citizen.</sub>
</div>
