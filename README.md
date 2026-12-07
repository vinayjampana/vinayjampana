<div align="center">

# Vinay Jampana, Senior Software Engineer (AI and Full-Stack)

I build production LLM systems and the platform around them: agent orchestration, retrieval and ranking, evals and tracing, multi-tenant data and auth. Python, Node.js, React and AWS.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/vinay-jampana)
[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:vinayvarma541@gmail.com)
[![Website](https://img.shields.io/badge/Website-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://vinayjampana.dev)
[![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)](https://www.npmjs.com/package/vite-plugin-bundle-size-tracker)

</div>

---

## What I work on

At [Zotok.ai](https://zotok.ai) (Hyderabad, since May 2023) I design and build LLM agents and the platform under them, on a multi-tenant B2B SaaS. Write-ups are on [vinayjampana.dev](https://vinayjampana.dev); customer names and internal details are removed.

- **Workflow engine for LLM agents.** Config-driven engine (NestJS, LangGraph): one opaque agent became typed steps with declared outcomes and an error edge. 159 functions and flows across 9 tenants, changed from a visual editor with no code change or redeploy. [Case study](https://vinayjampana.dev/work/agent-workflow-engine) · [Runnable example](https://github.com/vinayjampana/zoflow-pipeline-example)
- **Retrieval and ranking.** A deterministic ranker over 15,000+ aliases that weights rare tokens: correct first match on real messages rose from 81% to 95%; end-to-end accuracy is 96-98% in daily evals. [Case study](https://vinayjampana.dev/work/alias-ranker)
- **Vision extraction.** Model chosen by eval: line accuracy from 84% to 93% at 35% lower cost, a fallback model on errors, and a readability check in the same call that catches 93% of unreadable images. [Case study](https://vinayjampana.dev/work/vision-extraction-pipeline)
- **Agent answers from Google Sheets.** A customer's sheet is copied to an Iceberg table (S3 Tables); the model writes a structured query that the server turns into parameterised Athena SQL, with a filter on the sender's own rows the model cannot remove, and readers pinned to the last good snapshot. [Case study](https://vinayjampana.dev/work/sheet-query-tool)
- **Matching that learns from people.** A fix by a seller or sales rep becomes a global alias; a strict mode maps only on an exact past line, an exact alias or a single result, and leaves unclear fuzzy matches for a person instead of the model.
- **Evals and monitoring in CI.** Per-tenant eval suites run twice a day against production with a breach rule and alerts, plus synthetic monitoring every 10 minutes. [Case study](https://vinayjampana.dev/work/llm-eval-pipeline)
- **Multi-agent routing and RAG.** Routing with a guardrail check, per-tenant RAG on OpenSearch behind an LLM gateway (LiteLLM) with per-tenant keys and cost tracking, Langfuse tracing, and human handover that keeps message order.
- **Multi-tenant backend.** Event-driven workflow service (3,800+ records, 200+ projects), a MySQL database per tenant migrated off Hasura with live parity checks, 38 end-to-end tests, and a gateway-token auth layer. Search 4x faster (875 ms to 228 ms). [Case study](https://vinayjampana.dev/work/event-driven-workflow-service)
- **Frontend performance.** First load from 15-30 seconds to 1.5 seconds across an Nx monorepo with Module Federation. [Case study](https://vinayjampana.dev/work/frontend-load-time)

---

## Side projects

### vite-plugin-bundle-size-tracker — Published npm Package
> Tracks and compares Vite bundle sizes across builds — warns before regressions ship

Born from tuning the bundle of a large monorepo: I needed a way to make sure it never crept back. Built this so any Vite project can enforce bundle budgets without writing custom CI scripts.

**What it does:**
- Tracks bundle size history across N builds
- Compares current build against rolling average
- Configurable threshold alerts (default: warn at +10%)
- JSON report output for CI/CD pipelines
- Zero config — works out of the box

**Stack:** TypeScript · Vite Plugin API · Node.js

[npm Package](https://www.npmjs.com/package/vite-plugin-bundle-size-tracker) | [Repo](https://github.com/vinayjampana/vite-plugin-bundle-size-tracker)

---

### Tiny Tracker — Live Habit & Routine Tracker
> [tinytracker.in](https://tinytracker.in) — minimalist daily accountability app

Built the app I wanted but couldn't find: a clean Today view, habit streaks, visual progress heatmap, and no bloat. PWA — installs on any device, works offline.

**Architecture:**
- Next.js 16 App Router + React 19
- Firebase Auth (Email + Google) + Firestore
- Firebase Security Rules for per-user data isolation
- PWA support — installable, offline-capable
- IST timezone — built for Indian users
- Deployed on Vercel with custom domain

**Stack:** Next.js · TypeScript · Firebase · Tailwind CSS · Shadcn/ui · Vercel

[Live App](https://tinytracker.in) | [Repo](https://github.com/vinayjampana/habit-and-routine-tracker)

---

### RoleMiner — Personal Job Discovery Pipeline
> India-first job scraper that scores roles against your profile using a single LLM call

Tired of manually checking 9 job boards. Built an automated pipeline that scrapes Greenhouse, Lever, Ashby, Cutshort, and Workday tenants, filters by freshness/location/salary/role type, pre-ranks with TF-IDF, then sends the top 50 to an LLM (any OpenAI-compatible API) for structured scoring. Full React dashboard with live pipeline logs via SSE — so you can watch every scraper fire in real time and see exactly why each job was filtered or ranked where it was.

**Architecture:**
- Python 3.11 + FastAPI + SQLite (companies, runs, run_events)
- Async HTTPX scrapers for 5 ATS types + per-run structured event logging
- Pipeline: rule filter → role keyword filter → TF-IDF cosine rank → LLM batch score
- SSE `/stream/{run_id}` — live events while running, DB replay for finished runs
- React 18 + Vite + TypeScript + React Query + Recharts dashboard
- Docker Compose for local + VPS deploy
- Cost: < $0.002 per run (< ₹0.17)

**Stack:** Python · FastAPI · SQLite · scikit-learn · React · TypeScript · Tailwind · Docker

[Repo](https://github.com/vinayjampana/role-miner)

---

## Stack

**AI / LLM:** LLM agents, LangGraph, multi-agent, tool calling, RAG, vector search (OpenSearch kNN), structured outputs, prompt engineering, guardrails, vision LLMs  
**Evals and observability:** LLM evals, Langfuse, OpenTelemetry, LiteLLM gateway, cost tracking  
**Backend:** Python (FastAPI), Node.js, TypeScript, NestJS, PostgreSQL, MySQL, Kysely, GraphQL  
**Frontend:** React, Next.js, TypeScript, Redux Toolkit, Module Federation, Vite, Nx  
**Cloud:** AWS (ECS, Lambda, S3, Amplify), Docker, GitHub Actions

---

**Open to senior AI full-stack and applied AI roles. Hyderabad, Bengaluru or remote.**

vinayvarma541@gmail.com · [linkedin.com/in/vinay-jampana](https://linkedin.com/in/vinay-jampana) · [vinayjampana.dev](https://vinayjampana.dev)
