# Moneymate Specification

Status: **Draft for review**  
Purpose: define what Moneymate should do and which constraints implementation must follow.

## 1. Product vision

Moneymate is a personal household book for understanding and controlling household
money. It should eventually replace the user's current kMyMoney workflow without
locking the user into a proprietary format.

## 2. Users and primary use cases

The initial user is one household owner. Later iterations may support multiple
household members.

Primary use cases:

1. Create and manage accounts.
2. Record income and expenses with date, amount, currency, category, and description.
3. Organize transactions with categories.
4. Import existing kMyMoney data from OFX, QIF, or CSV.
5. Define budgets per category and period.
6. View spending reports and trends.
7. Export data again in an open format.

## 3. Planning and initial MVP scope

The planned deliverable for the current phase is:

- C4 System Context and Container diagrams as architecture drafts.

A Figma prototype for **Record an expense** is deferred to a later phase. The first
releasable software vertical slice covers that user flow:

- Account creation and listing where required by the transaction flow.
- Transaction creation, listing, editing, and deletion.
- Basic category assignment.
- A working Angular frontend connected through Traefik.
- PostgreSQL persistence and database migrations.
- Automated tests and a reproducible Docker Compose development environment.

Later scope includes kMyMoney import, budgets, reports, export, household members,
and advanced integrations.

## 4. Frontend and design requirements

- Defer the Figma prototype for **Record an expense** until after the first vertical
  slice or before broader UI expansion; do not block the initial implementation.
- Include the transaction list, create/edit form, validation, and loading, error,
  and success states where relevant.
- Consider an empty state and basic navigation needed by the first flow.
- Design for desktop and mobile, keyboard operation, visible labels, and sufficient
  color contrast.
- Define reusable design tokens for colors, typography, spacing, and form states.
- Derive initial Angular routes, components, forms, and API calls from the first
  vertical slice; use the later Figma prototype for broader UI refinement.
- Introduce a larger component library or design system only when later screens need it.
- Treat the Figma prototype as a design artifact; do not represent it as working code.

## 5. Initial domain model

The model is a starting point for review, not a fixed database schema.

- **Account**: id, name, account type, currency, active/archived state.
- **Category**: id, name, optional parent category, income/expense classification.
- **Transaction**: id, account, category, transaction date, amount, currency,
  description, transaction type, optional external import identifier.
- **Budget**: id, category, period, planned amount, currency.

Monetary values must use exact decimal arithmetic or integer minor units; floating
point values must not be used for money. Currencies should use ISO 4217 codes.

## 6. Architecture constraints

- REST is the external API style; OpenAPI is the public API contract.
- gRPC is optional for internal service communication and requires an explicit use case.
- Each eventual service must own its domain data; cross-service queries should not
  bypass service boundaries.
- Docker Compose must support a reproducible local development setup.
- Traefik is the selected edge reverse proxy for REST routing and HTTPS; see ADR 0001.
- Additional microservices and database separation should be introduced incrementally,
  with ADRs explaining the reason.
- C4 diagrams should remain original, project-specific PlantUML artifacts.

## 7. API requirements

- Version public APIs, for example `/api/v1/...`.
- Use resource-oriented URLs and appropriate HTTP methods.
- Return consistent validation and error responses.
- Support pagination, filtering, and sorting for collection endpoints.
- Keep database entities separate from API DTOs.
- Make transaction creation idempotent where retries could create duplicates.
- Document authentication, authorization, and security requirements in OpenAPI.

## 8. Security and privacy requirements

- All external web traffic uses HTTPS/TLS.
- Database connections use TLS; production certificate verification is required.
- Storage and backups are encrypted at rest.
- Private keys, credentials, and secrets are never committed to the repository.
- Backend services enforce authentication and authorization; the frontend is not
  a security boundary.
- Access follows least privilege, and security-relevant actions are auditable.
- Dependencies and container images are scanned in CI.

## 9. Non-functional requirements

- Local setup must be reproducible with Docker Compose.
- CI must run formatting/linting, type checks where applicable, and tests.
- Configuration must be externalized through environment variables or a secret manager.
- Logs and metrics must help diagnose failures without exposing sensitive data.
- Frontend flows must be usable on mobile and desktop and keyboard accessible.
- The system must remain understandable and operable by a small personal-project team.

## 10. Definition of done

A user story is done when:

- its acceptance criteria are met;
- automated tests cover the important success and failure paths;
- linting/type checks pass;
- UI stories include the relevant responsive, accessibility, and design review;
- API, architecture, or prototype documentation is updated where relevant;
- security and privacy implications have been considered.

## 11. Open decisions for review

- Initial number of backend services and exact database-per-service boundaries.
- Authentication mechanism: **Keycloak via OIDC** is a candidate for a central
  identity provider; other options include a managed identity provider, JWT, secure
  cookies, or another approach. No provider is selected yet. If Keycloak is chosen,
  Angular should use authorization code with PKCE and FastAPI should validate tokens
  using Keycloak JWKS; Keycloak requires its own database.
- Which fields require application-level encryption in addition to storage encryption.
- Which reports and import formats belong to the first release.
