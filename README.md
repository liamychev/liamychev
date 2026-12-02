# Oleksandr Liamychev

**AI-Native Software Engineer · Founder, [GDE Systems OÜ](https://gde.ee) · Tallinn, Estonia**

> I can launch a working SaaS from my smartphone — by managing a company of virtual colleagues.
> That is not a slogan. It is a literal description of how my product was built and is operated.

## What I do

Solo founder of **[gde.ee](https://gde.ee)** — a live invoicing and CRM SaaS for Estonian small businesses and accounting agencies, in four languages (ET, EN, RU, UA). I designed, built and operate it end-to-end through spec-driven development and agentic swarm coding: a structured team of AI agents working under a written charter, with CI and smoke-test gates, and a human who owns architecture, product decisions, security boundaries and production approvals.

## How I work — AI-native, in production

- **Spec-Driven Development** — every task starts as a written spec with acceptance criteria, stop-points and forbidden zones. No spec, no code.
- **Agentic Swarm Coding** — controller / executor / reviewer roles are separated. An agent never approves its own work; review is capped at two rounds before escalation to the human.
- **Verification discipline** — findings are checked against the live system and primary sources before anything is fixed. A green CI run is not proof: the UI path is clicked and screenshotted.
- **Human gates where they matter** — production data, money, permanent access and process changes stay with the human. Routine merges are automated under green checks.
- **Cost and model engineering** — model-agnostic routing (Claude, GPT/Codex, DeepSeek, Qwen), off-peak scheduling for background agent work, and price-per-solved-task as the metric — not price per token.
- **Mobile-first operation** — tasks are issued, reviewed and released largely from a smartphone. The agent team acknowledges a task in seconds and reports took / done / failed events with a live heartbeat.

The sanitised playbook behind this workflow lives in my public repo **[ai-native-development-playbook](https://github.com/liamychev/ai-native-development-playbook)** — charter and spec templates included.

## Proof, not promises

- **gde.ee in production** — multi-tenant SaaS: invoicing, CRM, expense ingestion with human confirmation, payment matching, overdue tracking
- **Integrations** — LHV Connect banking API, Peppol e-invoicing (EN 16931) via RIK e-arveldaja and access-point partners
- **Security** — row-level security shipped in the same migration as the tables it protects, workspace isolation proven with cross-workspace tests, append-only audit trails
- **gdePedia** — a 170-question public knowledge base on Estonian accounting and tax, every answer verified against primary legal sources

## Stack

TypeScript / JavaScript · Python · SQL / PostgreSQL · Supabase · Cloudflare Workers · REST APIs · Git / GitHub Actions
AI agents and models: Claude, Codex, Cline, custom agent harnesses · Claude, GPT, DeepSeek, Qwen model families

## Background

Two decades of running businesses before software: marketing management for a retail chain, my own advertising agency in Ukraine, and an electrical installation company in Estonia. I think like an owner and treat every engineering hour — human or AI — as a cost that must produce a verified result.

## Contact

[LinkedIn](https://www.linkedin.com/in/olekl) · [gde.ee](https://gde.ee) · Tallinn, Estonia (hybrid)
