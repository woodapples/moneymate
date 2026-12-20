# Moneymate

A personal household book (Haushaltsbuch) to track expenses, income, and budgets —
inspired by my current tool, **kMyMoney**.

This is a **learning project**: I want to build it with clean architecture and
proven patterns, and grow my skills in microservices, cloud-native tooling,
frontend design, secure APIs, and eventually Go.

## Goals

- Track accounts, transactions, categories, and budgets
- Import existing data from kMyMoney (OFX/QIF/CSV)
- Provide a usable, responsive Angular frontend
- Create reports and insights over spending
- **Learn** by doing: C4 architecture, Figma prototyping, microservices, Docker,
  CI/CD, and later Go

## Current planning sequence

1. **C4 architecture:** review the System Context and Container drafts in
   `docs/architecture/`.
2. **First vertical slice:** implement “Record an expense” with Angular, FastAPI,
   and PostgreSQL.
3. **Platform and growth:** add CI/CD, then introduce more services, gRPC, and Go only
   where they provide a clear learning or architectural benefit.
4. **Later UI design:** create the Figma prototype before expanding the frontend or
   introducing a design system.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Angular + TypeScript, **npm**; Figma prototype later |
| API Gateway | **Traefik** (edge reverse proxy for REST routing and HTTPS) |
| Backend services | Python + FastAPI, **uv** initially; **Go later, optional** |
| Frontend ↔ Backend | REST with OpenAPI |
| Inter-service communication | gRPC only when an internal use case justifies it |
| Database | PostgreSQL; initial layout and later database-per-service split via ADR |
| Orchestration | Docker Compose |
| CI/CD | GitHub Actions |
| Container registry | GitHub Container Registry (ghcr.io) |

## Repository Strategy

- **Public mono-repo** (this repo): all source code, CI/CD pipelines, and container images.
- **Private repo**: tasks, Kanban board (GitHub Projects), and private planning.
- Public issues are public too; keep private planning material in the private repo.

## Planned Structure (mono-repo)

```text
moneymate/
├── frontend/            # Angular app; Figma prototype later for broader UI work
├── gateway/             # Traefik edge reverse proxy/API gateway
├── backend/             # initial FastAPI service; split into services later
├── docs/
│   ├── architecture/    # C4 PlantUML diagrams
│   ├── adr/             # Architecture Decision Records
│   └── api/             # OpenAPI specs and gRPC protos
├── docker-compose.yml   # Local orchestration
└── .github/workflows/   # CI/CD pipelines
```

The initial backend should be the smallest useful vertical slice. Do not create all
planned microservices up front.

## Design Principles

- **C4 for architecture now, Figma for interaction design later:** use each tool at
  the appropriate point in the project.
- **Vertical slices:** implement one complete user flow before expanding scope.
- **Bounded contexts:** each eventual service owns its data; introduce database
  separation incrementally with ADRs.
- **API-first:** REST/OpenAPI externally; gRPC internally only when justified.
- **Security by default:** HTTPS/TLS, encrypted storage/backups, and external secrets.
- **Learn in public:** ADRs for significant decisions and original project-specific diagrams.
- **Pragmatic learning path:** TypeScript and Python first; Go later, per service.

## Documentation

- `AGENTS.md`: project context and working agreements for AI agents.
- `SPECS.md`: functional, frontend/design, API, security, and non-functional requirements.
- `Ideen.md`: optional ideas, not commitments.
- `docs/architecture/`: current C4 PlantUML drafts.
- `docs/adr/0001-use-traefik-as-edge-proxy.md`: accepted Traefik gateway decision.

## Roadmap

1. **Done:** project vision, repository strategy, initial C4 drafts, and Traefik decision.
2. **Next:** review/render the C4 diagrams and implement the first Angular + FastAPI +
   PostgreSQL vertical slice.
3. Add Docker Compose, CI, and image publishing.
4. Add kMyMoney import, budgets, and reports.
5. **Later:** create the Figma prototype before broader UI expansion or a design system.
6. **Later/optional:** introduce additional services, gRPC, and Go where beneficial.
