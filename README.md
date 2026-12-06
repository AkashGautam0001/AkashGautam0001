<h1 align="center">Akash Gautam</h1>

<p align="center">
  <b>Backend &amp; Applied AI Engineer</b><br>
  I build billing, payment, and real-time systems that stay correct under failure,<br>
  and LLM applications I can measure.
</p>

<p align="center">
  <a href="https://akashgautam.in"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-akashgautam.in-0F766E?style=flat-square"></a>
  <a href="https://linkedin.com/in/akashgautam01"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-akashgautam01-0A66C2?style=flat-square"></a>
  <a href="mailto:akashgautam01584@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-get%20in%20touch-555555?style=flat-square"></a>
</p>

---

## At a glance

- Software Engineer at **JPR Technosoft LLP** (joined as an intern, now owning core backend systems)
- Backend for **Feelzy**, a consultation platform with roughly **200K users** and **3K daily active users**
- Shipped **AI features in production**: a subscription AI chat and an AI assistant for platform admins
- Building **evaluated, measurable AI systems** in public: RAG, agents, and an LLM gateway
- Open to **backend and applied AI engineering roles** (Noida, remote, or hybrid)

---

## What I focus on

| Area | What it means in practice |
|---|---|
| **Correctness under failure** | Call billing, wallet deductions, and payment webhooks that stay accurate through disconnects, retries, and duplicate events |
| **Real-time systems** | Socket.IO communication for live call state, chat, and wallet updates |
| **Applied AI** | RAG pipelines, agent workflows, prompt evaluation, and guardrails such as injection detection and output QA |
| **Reliability and operations** | Queues and background jobs, Redis caching, MongoDB aggregation tuning, and production debugging on AWS |

---

## Featured work

### AI and LLM

| Project | What it is | Stack |
|---|---|---|
| [**QueryMind-Backend**](https://github.com/AkashGautam0001/QueryMind-Backend) | RAG backend with retrieval over a document store and LLM answers via Claude and OpenAI APIs <!-- Add: evaluation results, chunking and retrieval approach, architecture diagram --> | Python, PostgreSQL |
| [**Smart-Support-AI-Agent**](https://github.com/AkashGautam0001/Smart-Support-AI-Agent) | Multi-agent support-ticket pipeline: prompt-injection guard, ticket analyzer (intent, sentiment, routing), response generator, automated QA, and a prompt-optimization loop <!-- Add: measured routing accuracy and injection-catch rate --> | Python, Streamlit, Claude |
| [**AI-Coding-Agent-Backend**](https://github.com/AkashGautam0001/AI-Coding-Agent-Backend) | Backend for an AI coding agent <!-- Add: what it does, permissions and sandboxing, demo --> | Python |
| [**Autonomous-Code-Reviewer-AI-Agent**](https://github.com/AkashGautam0001/Autonomous-Code-Reviewer-AI-Agent) | Agent that reviews code and reports findings | Python |
| [**Learning-RAGAS-Engine**](https://github.com/AkashGautam0001/Learning-RAGAS-Engine) | RAG evaluation experiments with RAGAS metrics | Python |
| [**Prompt-A-B-Harness-Learning-Project**](https://github.com/AkashGautam0001/Prompt-A-B-Harness-Learning-Project) | Harness for comparing prompt versions side by side | Python |

### Backend and systems

| Project | What it is | Stack |
|---|---|---|
| [**airbnb-microservices**](https://github.com/AkashGautam0001/airbnb-microservices) | Hotel-booking backend as microservices: hotel, booking, notification, and a Go auth service <!-- Add: architecture diagram, booking request flow, how to run --> | TypeScript, Go |
| [**Leetcode-Microservices**](https://github.com/AkashGautam0001/Leetcode-Microservices-SubmissionService) | Code-judge style system split into problem, submission, and evaluation services | TypeScript |
| [**Url-Shortner-Backend**](https://github.com/AkashGautam0001/Url-Shortner-Backend) | URL shortener backend | TypeScript |
| [**Learning-Terraform**](https://github.com/AkashGautam0001/Learning-Terraform) | Terraform practice on AWS | HCL |

### In progress

- **AI Gateway & Reliability Layer.** One API across LLM providers, with fallback, circuit breakers, rate limits, budgets, caching, and cost tracking, tested with a fault-injecting provider and published load results. <!-- Add the repo link when it exists -->
- **Interview Forge.** Evidence-cited company and job reports with claim verification and an "Unknown" category, backed by an evaluation harness with a CI gate. <!-- Add the repo link when it exists -->

---

<details>
<summary><b>Professional work: JPR Technosoft LLP</b></summary>

<br>

**Software Engineer** (Mar 2025 – present) · **Software Engineer Intern** (Dec 2024 – Feb 2025)
Product: **Feelzy**, a consultation platform (about 200K users, about 3K daily active users)

| Area | What I built or improved |
|---|---|
| **Call billing** | Raised billing accuracy from about **70% to 99%** by finding and fixing edge cases across call lifecycle, connection states, disconnections, and duration tracking <!-- Verify the baseline figure and how accuracy was measured --> |
| **Payments** | Re-engineered the payment engine into a modular design with multiple payment gateways, payment verification, and webhook processing <!-- Add: number of gateways, idempotency approach --> |
| **Billing engine and payouts** | Built the consultation billing engine (usage calculation, wallet deductions, transaction workflows) and the professional payout system |
| **Real-time layer** | Designed the Socket.IO communication layer for call and chat events |
| **Applied AI** | Built a subscription-based AI chat experience, and an AI assistant in the admin panel that answers questions and suggests actions from platform data |
| **Messaging** | Integrated the WhatsApp Business API for campaigns and support, with admin management |
| **Scoring** | Built the professional scoring system for platform-level evaluation |
| **Production engineering** | MongoDB aggregation tuning, Redis caching, BullMQ background jobs, analytics, and production debugging on AWS, Nginx, and PM2 |
| **Intern period** | Built the real-time chat engine and a centralized notification system supporting 200+ notification events and user segments |

*Employer code is private. Descriptions are high-level and exclude company data.*

</details>

<details>
<summary><b>How I build</b></summary>

<br>

- **Correctness first.** For anything involving money or state, I design for the failure cases first: duplicates, retries, partial failures, and reconciliation.
- **Measure before claiming.** I use golden datasets, ablations, and cost and latency numbers to justify AI design choices instead of relying on demos.
- **Security before generation.** In AI workflows I place input guards and output checks around the model, treat retrieved content as untrusted, and keep secrets out of code and logs.
- **Simple until proven otherwise.** I add a tool or abstraction only when I can name the problem it solves.
- **Document the decisions.** Architecture diagrams, trade-offs, and limitations belong in the README.

</details>

<details>
<summary><b>Tech stack</b></summary>

<br>

**Backend**
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Socket.IO](https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white)

**Data and queues**
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![BullMQ](https://img.shields.io/badge/BullMQ-queues-555555?style=flat-square)

**AI and LLM**
![LLM APIs](https://img.shields.io/badge/LLM%20APIs-OpenAI%20%7C%20Claude-555555?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-retrieval%20%26%20evaluation-555555?style=flat-square)
![Agents](https://img.shields.io/badge/Agents-workflows%20%26%20tool%20use-555555?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-GraphRAG-4581C3?style=flat-square&logo=neo4j&logoColor=white)

**Cloud and DevOps**
![AWS](https://img.shields.io/badge/AWS-EC2%20%7C%20S3-232F3E?style=flat-square)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat-square&logo=terraform&logoColor=white)

**Frontend**
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)

<!-- Only keep badges for tools you can discuss in an interview. Add LangGraph, vector databases, etc. once you have built with them. -->

</details>

<details>
<summary><b>Certifications</b></summary>

<br>

- **Neo4j & Generative AI** (Neo4j, 2026)
- **Claude with Amazon Bedrock** (Anthropic, Claude Academy, 2026)

Additional coursework: GenAI and agentic AI with Python and JavaScript, FastAPI with GenAI, and system design (Chai Aur Code, Udemy, Design Gurus).

</details>

<details>
<summary><b>Writing</b></summary>

<br>

I write about what I build and learn on [LinkedIn](https://linkedin.com/in/akashgautam01). Recent topics:

- RAG chunking strategies and why measuring retrieval separately from generation matters
- Agent memory: working, semantic, episodic, and procedural, and why memory is an attack surface
- How LLM weights are stored in memory: FP32, FP16, and quantization
- Graph databases and GraphRAG with Neo4j
- Distributed systems and database fundamentals: CAP theorem, normalization

</details>

---

## Currently

- Building the **AI Gateway** and **Interview Forge** with published evaluation and reliability results
- Deepening **system design**, **cloud and DevOps**, and **applied AI** skills
- Looking for a **backend or applied AI engineering role** where correctness, reliability, and measurement matter

---

## Contact

**Portfolio:** [akashgautam.in](https://akashgautam.in) &nbsp;·&nbsp; **LinkedIn:** [linkedin.com/in/akashgautam01](https://linkedin.com/in/akashgautam01) &nbsp;·&nbsp; **Email:** [akashgautam01584@gmail.com](mailto:akashgautam01584@gmail.com)

<!--
Optional: add GitHub activity cards later. Third-party stats images can break or be rate-limited, so the profile's own
contribution graph below already shows your activity. Add cards only if you want them and check that they load.
-->
