# Architecture

## Status

This document describes an initial architectural direction, not a final system design.

## Architecture goals

- modularity;
- privacy;
- security;
- portability;
- observability;
- accessibility;
- low operational complexity;
- ability to replace components;
- support for gradual growth.

## Initial system concept

```text
Web / Mobile Clients
        |
        v
Application API
        |
        +--> Identity and Access
        +--> Community and Collaboration
        +--> Map and Location Services
        +--> Notifications
        +--> Moderation and Safety
        +--> AI Services
        |
        v
Primary Database + Object Storage
```

## Likely early technology direction

These are working assumptions:

- **Web:** React-based framework
- **Mobile:** responsive web first; native mobile later if justified
- **Backend:** TypeScript or Python services
- **Database:** PostgreSQL
- **Authentication:** managed identity provider or Supabase Auth
- **Storage:** managed object storage
- **Maps:** OpenStreetMap-compatible provider
- **Hosting:** managed cloud platform during MVP
- **CI/CD:** GitHub Actions
- **Observability:** structured logs, error tracking, uptime monitoring

No technology is selected permanently until the MVP requirements are clearer.

## Architectural principles

### Start as a modular monolith
A modular monolith is preferred for the MVP because it is simpler to build, test, deploy, and understand than microservices.

### Separate domains clearly
Code should be organised by business capability rather than only by technical layer.

### Minimise personal data
Store only what is required. Sensitive data needs explicit justification.

### Keep AI isolated
AI providers should be accessed through a defined service boundary so models and vendors can be replaced.

### Document decisions
Important decisions should be recorded in `docs/decisions/` as Architecture Decision Records.

## Proposed top-level modules

- Identity
- Profiles
- Communities
- Initiatives
- Discovery
- Maps
- Messaging
- Moderation
- Notifications
- AI assistance
- Administration
- Analytics with privacy safeguards

## Security baseline

- least-privilege access;
- encrypted transport;
- secure secret management;
- dependency scanning;
- audit logs for sensitive actions;
- rate limiting;
- abuse reporting;
- backups and recovery testing;
- no secrets committed to Git.

## Open questions

- What is the first user group?
- What exact problem does the MVP solve?
- Is real-time communication required?
- Is precise location required, or only approximate location?
- Which data must be public, private, or community-only?
- Which AI features are genuinely useful?
- What moderation model is appropriate?
