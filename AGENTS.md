# AGENTS.md

## Stack

- **Service:** IAM Service (Identity & Access Management)
- **Type:** business
- **Technologies:**
- Node.js with NestJS (TypeScript) — recommended for modular architecture and TypeScript consistency
- Argon2id for password hashing
- JWT (RS256) via jsonwebtoken library
- OAuth 2.0 / OpenID Connect (PKCE for public clients)
- PostgreSQL 15+ (primary + read replica via streaming replication)
- PgBouncer for connection pooling
- Flyway / Liquibase for schema migrations
- Redis 7+ (OTP TTL storage, rate-limit counters, JWT revocation list, refresh token metadata)
- Apache Kafka or RabbitMQ (event publication via Transactional Outbox)
- Debezium CDC (outbox relay) or polling relay process
- Docker + Kubernetes for containerization and orchestration
- OpenTelemetry SDK for distributed tracing and metrics
- AWS Secrets Manager / HashiCorp Vault for secrets retrieval
- **Responsibilities:**
- Accept and validate user registration requests for both email-based and mobile-number-based flows (Strategy Pattern: EmailRegistrationStrategy, MobileRegistrationStrategy)
- Enforce server-side input validation: email format (RFC 5322), E.164 mobile format, password strength policy
- Hash passwords using Argon2id (cost factor ≥ 12) before any persistence operation
- Persist new user accounts to PostgreSQL with unique constraints enforced at the database level
- Generate time-limited OTP codes, store them in Redis with TTL (5–10 min), and trigger dispatch via event publication
- Verify OTP submissions and update account verification status
- Issue short-lived JWT access tokens (RS256, 15-min TTL) and longer-lived refresh tokens upon successful registration and login
- Implement refresh token rotation with reuse detection; store refresh tokens as hashed values in PostgreSQL
- Maintain a JWT revocation list in Redis for immediate token invalidation (account deletion, password change)
- Expose JWKS endpoint for decentralized JWT validation by the API Gateway and downstream services
- Publish domain events (UserRegistered, UserVerified, AccountDeleted) using the Transactional Outbox Pattern to guarantee atomicity between DB write and event publication
- Implement CQRS: command handlers (register, update, delete) target the primary PostgreSQL instance; query handlers (profile reads) target the read replica
- Support soft-delete and full account lifecycle management (create, update, deactivate, delete)
- Maintain an audit trail for all account mutations
- Retrieve secrets (DB credentials, JWT keys, API keys) from Secrets Manager at runtime

## General Rules

- Always read files in /specs before implementing
- Never implement without acceptance criteria
- Code should be simple and readable
- Avoid overengineering
- The project follows a hexagonal architecture

## Required Workflow

1. Read the specs in the /specs directory
2. Generate tasks.md if it does not exist
3. Implement based on the tasks
4. Create automated tests
5. Validate acceptance criteria

## Testing

- Cover all acceptance criteria
- Tests should be clear and straightforward
- Generated code must reach **90% unit test coverage**

## Constraints

- Do not invent requirements that are not described
- Do not change behavior without updating the spec
