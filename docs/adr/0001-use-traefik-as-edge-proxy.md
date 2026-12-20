# ADR 0001: Use Traefik as the edge reverse proxy

Status: **Accepted**

## Context

Moneymate needs a single entry point for the Angular frontend and backend REST APIs.
The local environment uses Docker Compose, and external traffic must use HTTPS.
The project does not initially require API response aggregation or transformation.

## Decision

Use **Traefik** as the edge reverse proxy for REST routing and HTTPS. Traefik fits
Docker Compose through dynamic configuration and Docker labels, and supports TLS
certificate management such as Let's Encrypt.

KrakenD is not selected for the initial architecture. It can be reconsidered through
a new ADR if API aggregation, transformation, or centralized API policies become
requirements.

## Consequences

- Routing, TLS, and service discovery are handled at the edge with Traefik.
- Backend services remain internal and are not exposed directly to users.
- Traefik provides reverse-proxy functionality, not KrakenD-style response aggregation.
- The initial service count and database boundaries remain separate open decisions.

## Alternatives considered

- **KrakenD**: suitable for API aggregation and centralized API policies, but more
  than the initial project requires.
- **Direct backend exposure**: rejected because it bypasses the intended edge security
  and routing layer.
