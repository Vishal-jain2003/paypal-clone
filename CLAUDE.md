# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Run Commands

```bash
# Build all modules from root
./mvnw clean install
./mvnw clean install -DskipTests

# Run a single service
cd <service-dir>
./mvnw spring-boot:run

# Run tests for a single service
cd <service-dir>
./mvnw test
./mvnw test -Dtest=MyTestClass    # single test class

# Start all infrastructure (Postgres x5, Kafka, Zookeeper, Redis, pgAdmin)
docker-compose up -d
docker-compose up -d --build      # also builds service images
docker-compose down
```

## Architecture

Maven multi-module project (`groupId: com.paypal`). Six Spring Boot 3.5.0 services:

| Service              | Port | Database         |
|----------------------|------|------------------|
| api-gateway          | 8080 | —                |
| user-service         | 8081 | userdb (5432)    |
| transaction-service  | 8082 | transactiondb (5434) |
| reward-service       | 8083 | rewarddb (5435)  |
| notification-service | 8084 | notificationdb (5436) |
| wallet-service       | 8088 | walletdb (5433)  |

### Request Flow

All traffic enters via **api-gateway** (Spring Cloud Gateway + WebFlux). The `JwtAuthFilter` (global, order -100) validates Bearer JWT tokens and injects `X-User-Id`, `X-User-Email`, `X-User-Role` headers before routing downstream. `/auth/**` is public. `/api/transactions/**`, `/api/rewards/**`, and `/api/notifications/**` are Redis-rate-limited (10 req/s replenish, burst 20, key by `X-User-Id`).

### Auth

`user-service` owns JWT issuance (`POST /auth/signup`, `POST /auth/login`). JWT claims: `userId`, `email` (subject), `role`. The same JJWT 0.11.5 secret is shared between `user-service` and `api-gateway`. Downstream services have `SecurityConfig` but primary enforcement is at the gateway.

On signup, `user-service` calls `wallet-service` via **OpenFeign** (`WalletClient`) to auto-create a wallet; failure rolls back the user save.

### Transaction Saga

`TransactionServiceImpl` in `transaction-service` orchestrates a manual saga via `RestTemplate` to `wallet-service`:

1. Save transaction as **PENDING**
2. Place hold on sender's available balance (`POST /api/v1/wallets/hold`)
3. Verify receiver wallet exists (`GET /api/v1/wallets/{userId}`)
4. Capture hold → debit sender (`POST /api/v1/wallets/capture`)
5. Credit receiver (`POST /api/v1/wallets/credit`)
6. Mark **SUCCESS**, publish `Transaction` to Kafka topic `txn-initiated`
7. On failure: release hold, attempt compensating credit to sender, mark **FAILED**

### Kafka Bus

- **Producer**: `transaction-service` publishes to `txn-initiated` after a successful transaction.
- **Consumers** (both on `txn-initiated`):
  - `notification-service` (group `notification-group`) — persists a `Notification` record.
  - `reward-service` (group `reward-group`) — awards 5% of transaction amount as reward points; deduplicates by `transactionId`.

### Inter-Service Communication

- `user-service → wallet-service`: OpenFeign at `http://wallet-service:8088/api/v1/wallets`
- `transaction-service → wallet-service`: `RestTemplate` with raw JSON (not Feign)

## Key Conventions

**Package naming**: Services use underscored names — `com.paypal.user_service`, `com.paypal.transaction_service`, etc.

**DTOs**: Most services place DTOs in `dto/`. `transaction-service` has a known nested `dto/dto/` package (`com.paypal.transaction_service.dto.dto.*`) — match this when adding DTOs to that service.

**JPA / DDL**: All services use `ddl-auto: update`. No Flyway/Liquibase — schema evolves automatically.

**Wallet currency**: Hardcoded to `"INR"` throughout. All `findByUserIdAndCurrency` calls pass `"INR"` explicitly.

**Hold references**: Generated as `"HOLD-" + System.currentTimeMillis()` in `WalletService.placeHold()`.

**ObjectMapper**: Services consuming Kafka configure `ObjectMapper` with `JavaTimeModule` and `WRITE_DATES_AS_TIMESTAMPS=false`. Use the `JacksonConfig` bean where present rather than constructing inline.

**Swagger**: `user-service` uses Swagger v3 annotations (`@Tag`, `@Operation`). Add similar annotations to new endpoints.

**Lombok**: Used across all services for boilerplate reduction.

## Local Development (outside Docker)

`application.yml` files default to Docker container hostnames. Override for local runs:
- Datasource URLs: replace container hostname with `localhost` and the mapped port (5432–5436).
- Kafka: `kafka.bootstrap-servers: localhost:29092` (the host-mapped listener).

## Known Inconsistencies

- `api-gateway` and `wallet-service` declare `spring-boot-starter-parent` as their Maven parent instead of the root `paypal-clone` pom — they are partially decoupled from root dependency management.
- Wallet balances are `Long` but `Transaction.amount` is `Double` — currency precision mismatch between services.
- `reward-service` config has `app.rewards.points-per-transaction` and `minimum-amount-for-rewards` values that are not wired into `RewardConsumer` (which uses hardcoded 5%).
- All current tests are context-load only — no business logic coverage exists.
