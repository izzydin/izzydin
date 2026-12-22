# Hi, I'm Javier Stambuk 👋

### AI Engineer | RAG Systems | Full-Stack Software Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?style=flat&logo=linkedin)](https://www.linkedin.com/in/javier-stambuk-yampara-1ab11b117/)
[![Email](https://img.shields.io/badge/Email-Contact-red?style=flat&logo=gmail&logoColor=white)](mailto:javier.stambuk.dev@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-izzydin-black?style=flat&logo=github)](https://github.com/izzydin)

📍 Cochabamba, Bolivia · 🌎 Open to Remote Opportunities

---

## 👨‍💻 About Me

I'm a Software Engineer with **9+ years of experience** building, maintaining, and occasionally questioning the architectural decisions behind software systems.

Over the years, I've worked across frontend and backend engineering, enterprise platforms, and software architecture. More recently, I've been focusing on **AI Engineering**, particularly RAG systems and LLM-powered applications.

I've learned that getting an LLM to generate an answer is relatively easy. Getting it to retrieve the right information, provide evidence, respect permissions, and occasionally admit that it doesn't know something is a much more interesting engineering challenge.

I enjoy understanding how things work under the hood, designing systems that remain maintainable as they grow, and finding the right balance between solid architecture and actually shipping software.

Currently building **Kinergy Intelligence**, experimenting with local LLMs, and exploring how to make AI applications more reliable, secure, and genuinely useful.

Still learning, still building, and trying not to introduce unnecessary abstractions along the way (the codebase has suffered enough).

---

## 🧠 Technical Expertise

### AI Engineering & LLMs

![RAG](https://img.shields.io/badge/RAG-Systems-68CE39?style=flat)
![LLMs](https://img.shields.io/badge/LLM-Integration-68CE39?style=flat)
![Ollama](https://img.shields.io/badge/Ollama-Local%20LLMs-black?style=flat&logo=ollama)
![Qwen](https://img.shields.io/badge/Qwen3-Model-6E9FCE?style=flat)
![PostgreSQL](https://img.shields.io/badge/pgvector-Vector%20Search-4169E1?style=flat&logo=postgresql)
![MCP](https://img.shields.io/badge/Model%20Context%20Protocol-MCP-8A2BE2?style=flat)

- Retrieval-Augmented Generation (RAG)
- Document ingestion, parsing, and chunking
- Embeddings and vector similarity search
- Hybrid retrieval (semantic + lexical search)
- Reciprocal Rank Fusion (RRF)
- Grounded generation, citations, and abstention
- Local LLM integration with Ollama
- Prompt engineering and LLM application design
- Model Context Protocol (MCP)
- LangGraph

### Backend & Software Architecture

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat&logo=nestjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat&logo=prisma&logoColor=white)

- TypeScript, Node.js, NestJS
- REST API design and development
- PostgreSQL, Prisma, and database modeling
- Clean Architecture and Hexagonal Architecture
- Domain-Driven Design (DDD)
- Modular monoliths and domain boundaries
- Authentication, JWT, and Role-Based Access Control (RBAC)
- Dependency inversion and maintainable system design

### Frontend Development

![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB)
![Angular](https://img.shields.io/badge/Angular-DD0031?style=flat&logo=angular&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat&logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

- React, Angular, TypeScript
- Vite and modern frontend tooling
- TanStack Query
- React Hook Form and Zod
- Tailwind CSS and component-driven UI development

### Quality Engineering & Infrastructure

![Jest](https://img.shields.io/badge/Jest-C21325?style=flat&logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Nx](https://img.shields.io/badge/Nx-143055?style=flat&logo=nx&logoColor=white)

- Unit, integration, and end-to-end testing
- Test-Driven Development (TDD)
- Jest, Supertest, MSW, Selenium
- CI/CD pipelines and automated quality gates
- Docker, Nx, and pnpm workspaces
- Code quality and architecture boundary testing

---

## 🚀 Featured Projects

### 1. Kinergy Platform & Kinergy Intelligence

**A modular business management platform with an integrated, locally hosted RAG assistant.**

[![Repository](https://img.shields.io/badge/GitHub-Repository-black?style=flat&logo=github)](https://github.com/izzydin/kinergy-platform)

**Technologies:** TypeScript · React · NestJS · PostgreSQL · Prisma · pgvector · Ollama · Qwen3 · BGE-M3 · Nx · LangGraph

Kinergy is a business platform designed around the operational needs of a health and wellness business. It brings together client management, scheduling, services, gym operations, resource management, and sales workflows.

Its AI component, **Kinergy Intelligence**, explores how to build a reliable document-grounded assistant without depending on external LLM APIs.

**RAG architecture highlights:**

- Document ingestion with explicit processing and indexing lifecycle states.
- Revision-aware indexing and staged activation to avoid exposing incomplete document versions.
- Structure-aware chunking and deterministic chunk identity.
- BGE-M3 embeddings with PostgreSQL and pgvector for semantic retrieval.
- PostgreSQL full-text search for lexical retrieval.
- Reciprocal Rank Fusion (RRF) to combine retrieval results.
- Qwen3 4B for local answer generation through Ollama.
- Backend-controlled citations and source metadata.
- Grounded responses with abstention when retrieved evidence is insufficient.
- Tenant-scoped retrieval and server-side authorization.

**Simplified architecture:**

```mermaid
flowchart TD
    A[Knowledge Documents] --> B[Ingestion Pipeline]
    B --> C[Parsing and Chunking]
    C --> D[Embedding Generation]
    D --> E[(PostgreSQL + pgvector)]

    F[User Question] --> G[Query Embedding]
    F --> H[Lexical Search]
    G --> I[Semantic Search]
    E --> I
    E --> H

    I --> J[Hybrid Retrieval]
    H --> J
    J --> K[RRF Ranking]
    K --> L[Context Construction]
    L --> M[Qwen3 via Ollama]
    M --> N[Grounded Answer + Citations]
```

**Project status:** Local development and testing.

---

### 2. MCP Legacy Analyzer

**Exploring AI-assisted legacy code analysis through the Model Context Protocol.**

[![Repository](https://img.shields.io/badge/GitHub-Repository-black?style=flat&logo=github)](https://github.com/izzydin/mcp-legacy-analyzer)

**Technologies:** TypeScript · Model Context Protocol · Vitest

A project exploring how MCP can expose structured tools and resources that help AI applications interact with and analyze existing codebases.

Focus areas include:

- MCP server development.
- Tool and resource design.
- TypeScript implementation.
- Automated testing with Vitest.

---

### 3. React Todo List — TDD

**A practical exercise in building frontend functionality with testing as part of the development process.**

[![Repository](https://img.shields.io/badge/GitHub-Repository-black?style=flat&logo=github)](https://github.com/izzydin/todo-list-react-tdd)

**Technologies:** React · TypeScript · Vite · Vitest · React Testing Library

A small project focused on applying Test-Driven Development to React applications.

The goal is straightforward: make behavior predictable, keep components maintainable, and let tests catch regressions before users do.

---

## 💼 Professional Experience

### Full-Stack Software Engineer | AI Engineer

**Kinergy** · July 2026 – Present

Designing and developing a modular health and wellness business management platform while building its AI capabilities, including a locally hosted RAG system and a stateful scheduling agent.

**Platform Engineering**
- Architecting and developing a modular business management platform using React, TypeScript, NestJS, PostgreSQL, and Prisma.
- Applying Clean Architecture, Hexagonal Architecture, and Domain-Driven Design to maintain clear domain boundaries and separation of concerns.
- Implementing core business capabilities including client management, appointment scheduling, kinesiology workflows, gym operations, inventory, and sales.
- Establishing authentication, authorization, tenant isolation, automated testing, and application security foundations.

**AI Engineering & Agentic Systems**
- Designing and implementing Kinergy Intelligence, a locally hosted RAG system using Ollama, Qwen3 4B, BGE-M3, PostgreSQL, and pgvector.
- Building document ingestion and indexing workflows, combining semantic and lexical retrieval through hybrid search and Reciprocal Rank Fusion (RRF).
- Implementing grounded LLM generation with backend-controlled citations, evidence validation, and abstention when retrieved information is insufficient.
- Developing a stateful appointment scheduling agent using **LangGraph.js**, integrating graph-based orchestration into the NestJS backend.
- Designing typed agent state and conversation continuity to support multi-turn scheduling workflows while preserving the platform's existing conversation and authorization boundaries.
- Structuring scheduling operations around application-level services and controlled tools, keeping business rules and data access within the platform's domain architecture.

**Product Development**
- Iterating on product workflows through local demonstrations and feedback from the business owner and staff.
- Developing and testing the platform and AI capabilities locally, with production deployment and operational acceptance remaining separate milestones.

### Software Engineer
**Encora** · 2017 – 2026

Worked across enterprise web platforms, marketing technology, content management systems, and quality engineering. Client names are omitted for confidentiality.

**Enterprise Email CMS | 2023 – 2026**

- Contributed to a greenfield enterprise email content management platform.
- Developed reusable email templates and dynamic content workflows.
- Worked with Node.js, PostgreSQL, Braze, React Email, Cloudinary, and Litmus API.
- Applied Domain-Driven Design and Test-Driven Development.
- Experimented with Claude-based workflows to extract implementation specifications from Figma designs.

**Marketing CMS Platform | 2021 – 2023**

- Developed and maintained reusable CMS components and platform capabilities.
- Contributed to social integrations, metrics, mapping, and self-storage workflows.
- Participated in a Google Maps to Mapbox migration that helped reduce mapping API costs by approximately **50%**.

**CMS Quality Engineering & Release | 2019 – 2021**

- Developed and maintained Selenium end-to-end test automation.
- Reduced test validation and reporting time from approximately one working day to 30 minutes.
- Supported smoke, regression, and release validation processes.

**Web Development & Migration | 2017 – 2019**

- Developed and maintained web pages and internal marketing CMS functionality.
- Created Node.js migration scripts for more than **200 websites/pages**.
- Supported accessibility and analytics validation, including WCAG-related checks.

---

## 🧭 Engineering Philosophy

A few principles guide how I approach software development:

- **Architecture should solve business problems.** Complexity is not a feature.
- **Readable code beats clever code.** The next developer should not need a detective license.
- **Tests should protect behavior.** Passing a test suite is useful; knowing what it protects is better.
- **Security and reliability belong from the beginning.** They are not features to add after the incident.
- **AI should enhance engineering productivity, not replace engineering judgment.** A generated answer is not automatically a correct answer.

---

## 🎓 Education & Continuous Learning

**Systems Engineering**  
Universidad Mayor de San Simón · 2009 – 2015

**Selected Certifications & Professional Development**

- Anthropic — Model Context Protocol: Advanced Topics (2026)
- Anthropic — Introduction to Model Context Protocol (2026)
- Anthropic — Claude with Claude API (2026)
- AWS — SimuLearn AI Practitioner training badge (2026)
- DeepLearning.AI & AWS — Generative AI with Large Language Models (2025)
- DeepLearning.AI — AI-Powered Software and System Design (2025)
- DeepLearning.AI — Team Software Engineering with AI (2025)
- Vanderbilt University — Advanced Prompt Engineering for Everyone (2025)
- IBM — Generative AI: Introduction and Applications (2025)

---

## 🌎 Languages

- **Spanish:** Native
- **English:** C1 — Professional working proficiency

---

## 🤝 Let's Connect

I'm interested in opportunities involving **AI Engineering, RAG systems, LLM-powered applications, and senior full-stack development**.

If you're building something interesting in these areas, I'd be happy to connect.

- 💼 [LinkedIn](https://www.linkedin.com/in/javier-stambuk-yampara-1ab11b117/)
- 📧 [javier.stambuk.dev@gmail.com](mailto:javier.stambuk.dev@gmail.com)
- 💻 [GitHub](https://github.com/izzydin)

---

<sub>Building useful things, learning how they work, and trying to keep the abstractions under control.</sub>
