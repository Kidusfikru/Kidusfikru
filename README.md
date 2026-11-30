<h1 align="center">Kidus Fikru Aychiluhim</h1>

<h3 align="center">Senior Software Engineer · Applied AI &amp; LLM Systems · Full-Stack (TypeScript, React, Python, Node.js)</h3>

<p align="center">Addis Ababa, Ethiopia · Working remotely</p>

<p align="center">
  <a href="https://kidus-fikru.vercel.app/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-kidus--fikru.vercel.app-2B3FD6?style=flat&logo=vercel&logoColor=white"></a>
  <a href="https://www.linkedin.com/in/kidus-fikru/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-kidus--fikru-0A66C2?style=flat&logo=linkedin&logoColor=white"></a>
  <a href="mailto:saintfikru@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-saintfikru%40gmail.com-0E1116?style=flat&logo=gmail&logoColor=white"></a>
</p>

---

## About me

I'm a senior software engineer with 5+ years of experience building and leading production systems across Ethiopia, the UAE, the UK, and the US. Today I build applied AI systems. Before that I delivered enterprise platforms, a national-scale ERP rollout, and real-time tracking systems.

I'm open to remote roles in applied AI, full-stack engineering, and technical recruiting.

## What I'm working on

- **AI candidate-screening engine** at Veretin Group: a Python pipeline that combines hard-filter rules, local embeddings for pre-ranking, structured LLM rubric scoring, and guardrails that verify every claim against the source profile. It has screened 10,000+ profiles.
- **Custom CRM and Applicant Tracking System** (Next.js, Node.js) for international recruitment pipelines.
- **n8n automation workflows** that parse, filter, deduplicate, and sync candidate data across systems.

## ⭐ Featured project: [recruiter-screener](https://github.com/Kidusfikru/recruiter-screener)

A candidate-screening pipeline that ranks profiles cheaply first and spends LLM calls only where they matter.

```mermaid
flowchart LR
    A[Recruiter search results] --> B[Hard-filter rules]
    B --> C[Local embedding pre-rank]
    C --> D[LLM rubric scoring]
    D --> E[Evidence verification]
    E --> F[Ranked shortlist]
```

- **Deterministic rules:** interval-union experience calculation and career-continuity checks.
- **Local embeddings (Ollama)** pre-rank candidates at zero API cost.
- **Structured LLM scoring (Gemini)** against a weighted rubric.
- **Anti-hallucination guardrails:** quotes the model cites as evidence are checked against the raw profile text, and unverified claims are downgraded.
- **Hash-based caching** avoids repeated inference calls.

**Stack:** Python, pydantic v2, SQLite, httpx, Ollama, Gemini API

## Other things I've built

- **ERP platform** for a national construction group, integrating 8+ modules into one data environment (ASP.NET Core, EF Core, SQL Server)
- **Real-time truck-tracking system** handling concurrent data streams
- **Electronic Medical Record system** managing 127,000+ patient records for a community clinic (volunteer project)
- **Live virtual events platform** with transactional consistency across concurrent sessions (Node.js, PostgreSQL)
- **RAG and tool-use system** with embeddings-based retrieval and LLM function calling, built on local models

More at [kidus-fikru.vercel.app](https://kidus-fikru.vercel.app/).

## Tech stack

<p>
  <img alt="TypeScript, JavaScript, React, Next.js, Node.js, Python, C#, .NET, PostgreSQL, MongoDB, Docker, Kubernetes, Git, Google Cloud" src="https://skillicons.dev/icons?i=ts,js,react,nextjs,nodejs,python,cs,dotnet,postgres,mongodb,docker,kubernetes,git,gcp">
</p>

| | |
|---|---|
| **Languages and frameworks** | TypeScript / JavaScript, Python, C# / .NET Core, Node.js, React, Next.js, Angular |
| **AI / LLM** | Embeddings, RAG, LLM function calling, structured-output evaluation, hallucination guardrails, Ollama, Gemini API, n8n |
| **Data and backend** | PostgreSQL, SQL Server, MongoDB, SQLite, REST APIs, OAuth2, JWT, RBAC, Swagger / OpenAPI |
| **Cloud and DevOps** | Docker, Kubernetes, GitLab CI/CD, Google Cloud, Git, Jira |
| **Architecture** | Microservices, DDD, CQRS, event-driven design, high availability |

## Ask me about

- Building LLM features that don't hallucinate: embeddings, rubric scoring, evidence verification
- Full-stack TypeScript with React, Next.js, and Node.js
- Moving a monolith to microservices, ERP integration, and data migration
- Hiring engineers: technical vetting, sourcing, and building recruiting tools

## Get in touch

- Email: [saintfikru@gmail.com](mailto:saintfikru@gmail.com)
- LinkedIn: [linkedin.com/in/kidus-fikru](https://www.linkedin.com/in/kidus-fikru/)
- Portfolio: [kidus-fikru.vercel.app](https://kidus-fikru.vercel.app/)
