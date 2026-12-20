# Ideas & Suggestions

A collection of ideas for Moneymate. Each entry is a suggestion to discuss —
nothing here is fixed. Pick what fits, ignore the rest.

## Architecture & Patterns

- **Architecture Decision Records (ADRs)**: document every major decision in
  `docs/adr/` — a great learning artifact and help for future-you.
- **C4 as code**: keep original PlantUML diagrams in `docs/architecture/`, pin the
  C4-PlantUML includes before CI rendering, and generate SVGs for documentation.
- **API Gateway**: **Traefik is the selected edge reverse proxy** for Docker Compose
  routing and HTTPS. KrakenD can be reconsidered through a new ADR if API aggregation,
  transformation, or centralized policies become explicit requirements.
- **Contract tests for gRPC**: verify services honor each other's schemas
  (e.g. with buf or grpcurl in CI), but only after an internal gRPC use case exists.
- **Observability stack**: Prometheus + Grafana for metrics and OpenTelemetry for
  tracing. Valuable to see how microservices behave.
- **Centralized logging**: Loki or structured JSON logs collected by Promtail —
  helps debugging distributed systems.
- **Event-driven later**: once CRUD works, consider RabbitMQ/NATS for events
  like `TransactionCreated` → update budgets, send notifications.
- **Service mesh (Linkerd/Istio)**: probably overkill for this size — note it as a
  later learning option, don't start here.

## Frontend & Design

- **Figma later**: postpone the prototype until after the first vertical slice or
  before broader UI expansion and design-system work.
- **Prototype states**: include list, form, validation, loading, error, success, and
  relevant empty states rather than only a happy-path mockup.
- **Design tokens**: define colors, typography, spacing, and form states once and
  reuse them in Figma and Angular.
- **Accessibility and responsiveness**: include keyboard navigation, labels, contrast,
  and mobile layouts in UI acceptance criteria.
- **Angular feature structure**: derive routes and components from approved user flows;
  avoid building a large component library before it is needed.

## Developer Experience

- **Package/project management**: npm for the Angular frontend and uv for Python
  services; commit `package-lock.json` and `uv.lock` for reproducible builds.
- **Linting & formatting**: Ruff + mypy (Python), ESLint + Prettier (TypeScript),
  as pre-commit hooks and CI checks.
- **Database migrations**: Alembic (SQLAlchemy) per service, versioned in repo.
- **Docker Compose profiles**: `dev`, `test`, `prod` profiles to keep one
  compose file manageable.
- **Secrets handling**: `.env` files gitignored, secrets only via CI for deploy.
- **API versioning**: start with `/api/v1/...` from day one.

## CI/CD

- **GitHub Actions workflow**: lint → test → build images → push to ghcr.io →
  (later) deploy.
- **Image scanning**: Trivy in CI to catch vulnerable base images.
- **Automated dependency updates**: Dependabot or Renovate.

## Domain & Features (Haushaltsbuch)

- **kMyMoney import**: OFX/QIF/CSV parser as a dedicated import service or
  backend endpoint — unlocks real data from day one.
- **Recurring transactions**: detect/plan repeating expenses (rent, subscriptions).
- **Budgets with alerts**: per-category limits, notification on threshold.
- **Multi-user households**: invites, shared accounts, per-user permissions.
- **Reporting**: monthly spending per category, trends, charts in Angular.
- **Export**: OFX/QIF/CSV export so you're never locked in.

## Learning Goals

- **Sequenced learning path**: C4 → first vertical slice → later Figma/UI refinement →
  additional microservices/gRPC → optional Go migration.
- **Go migration path**: keep service boundaries clean so each Python service
  can be rewritten in Go independently, one at a time.
- **Trade-offs journal**: short notes in `docs/` on what you learned and what
  you'd do differently — accelerates growth.
