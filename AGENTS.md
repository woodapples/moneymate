# Moneymate — AI Agent Context

## Project purpose

Moneymate is a personal household book (Haushaltsbuch) for tracking accounts,
transactions, categories, budgets, imports, and spending reports. It is also a
learning project for C4 architecture, Figma prototyping, frontend design,
microservices, Docker, CI/CD, secure APIs, and eventually Go.

## Sources of truth

- `README.md`: project vision, target stack, repository strategy, and roadmap.
- `SPECS.md`: functional, frontend/design, API, security, and non-functional requirements.
- `Ideen.md`: optional ideas; not commitments.
- `docs/architecture/system-context.puml`: current C4 System Context draft.
- `docs/architecture/container.puml`: current C4 Container draft.
- `docs/adr/0001-use-traefik-as-edge-proxy.md`: selected Traefik edge proxy decision.

## Current planning sequence

1. Review the C4 System Context and Container diagrams.
2. Implement **“Record an expense”** as the first Angular + FastAPI + PostgreSQL
   vertical slice without requiring a Figma prototype.
3. Add platform/CI capabilities and expand services only when justified.
4. Create the Figma prototype later, before broader UI expansion or a design system.

The Figma prototype is a later design artifact, not an implemented frontend. Do not
claim that it exists until it has actually been created.

## Target architecture

- Public mono-repo for source code, CI/CD, and container images.
- Private planning repository for tasks, Kanban, and private planning material.
- Angular + TypeScript frontend, managed with npm; Figma prototype scheduled for later UI/design-system work.
- Python + FastAPI backend services, managed with uv.
- REST/OpenAPI for frontend-to-backend communication.
- gRPC only for internal service-to-service communication where it provides value.
- PostgreSQL with clear ownership of data by each eventual service.
- Traefik is the selected edge reverse proxy for REST routing and HTTPS; see ADR 0001.
- Docker Compose for local orchestration.
- GitHub Actions for CI/CD and GitHub Container Registry for images.
- Go is a later, optional learning goal; do not rewrite working services without
  an explicit decision and an ADR.

## Architecture decisions still open

- **Initial service count and database layout:** start with the smallest vertical
  slice; do not create all planned services up front. Record the chosen service
  and database boundaries in an ADR before implementation.
- **Authentication mechanism:** **Keycloak via OIDC** is a candidate for a central
  identity provider, but no provider is selected yet. If chosen, use authorization
  code with PKCE in Angular and validate tokens in FastAPI via Keycloak JWKS.
- **Encryption scope:** define this in SPECS.md/ADRs before implementing
  security-critical flows.

## Working agreements for agents

- Follow the planning sequence: **C4 → first vertical slice; Figma later before broader UI expansion**.
- Implement small, testable vertical slices rather than a large upfront system.
- Include frontend/design requirements when planning UI stories; do not block the
  first vertical slice on Figma, and use the later prototype for broader UI refinement.
- Keep domain logic independent from transport and infrastructure where practical.
- Add or update tests, linting, and documentation with each change.
- Use ADRs for significant architecture choices.
- Keep diagrams simple and use **vanilla PlantUML only**: no external includes,
  C4-PlantUML macros, or other diagram libraries.
- Do not commit secrets, private keys, private planning details, or copied book content
  to the public repo.
- Do not publish, deploy, or change shared external systems without authorization.
- **Never create a git commit** (`git commit`), not even when asked indirectly.
  Show the changes to the user and leave committing entirely to them.

## Security baseline

- HTTPS/TLS for external HTTP traffic and TLS for database connections.
- Encrypt storage and backups at rest; keep secrets outside source control.
- Apply least privilege, dependency scanning, and audit logging where appropriate.
- REST APIs must have consistent errors, validation, pagination, and versioning.
- Frontend accessibility and responsive behavior are part of UI acceptance criteria.
