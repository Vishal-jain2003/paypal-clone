# Copilot Instructions

## Build & Run Commands

### Build all services from root
```bash
./mvnw clean install          # build everything
./mvnw clean install -DskipTests  # skip tests
```

### Build & run a single service
```bash
cd <service-dir>              # e.g., cd user-service
./mvnw clean install
./mvnw spring-boot:run
# or run the JAR directly:
java -jar target/<service>-0.0.1-SNAPSHOT.jar
```

### Run tests for a single service
```bash
cd <service-dir>
./mvnw test
./mvnw test -Dtest=MyTestClass  # single test class
```

### Start all infrastructure (required before running services)
```bash
docker-compose up -d   # starts Postgres (x5), Kafka, Zookeeper, Redis, pgAdmin
docker-compose down    # stop and remove
```

### Start full stack with Docker
```bash
docker-compose up -d --build   # builds all service images and starts everything
```

---

## Architecture Overview

Maven multi-module project (`groupId: com.paypal`, root `pom.xml` aggregates all modules). All services share Java 21 / Spring Boot 3.5.0.

### Services & Ports

| Service              | Port | DB           |
|----------------------|------|--------------|
| api-gateway          | 8080 | —            |
| user-service         | 8081 | postgres:5432 (userdb) |
| transaction-service  | 8082 | postgres:5434 (transactiondb) |
| reward-service       | 8083 | postgres:5435 (rewarddb) |
| notification-service | 8084 | postgres:5436 (notificationdb) |
| wallet-service       | 8088 | postgres:5433 (walletdb) |

### Request Flow
1. All client requests enter through **api-gateway** (Spring Cloud Gateway + WebFlux).
2. The gateway's `JwtAuthFilter` (global filter, order -100) validates the JWT and injects `X-User-Id`, `X-User-Email`, `X-User-Role` headers before forwarding.
3. Public paths `/auth/**` bypass JWT validation.
4. `/api/transactions/**`, `/api/rewards/**`, `/api/notifications/**` are rate-limited via **Redis** (`RequestRateLimiter` filter: 10 req/s, burst 20).

### Transaction Saga (transaction-service → wallet-service)
`TransactionServiceImpl` orchestrates a manual saga via `RestTemplate` to `http://wallet-service:8088/api/v1/wallets`:
1. **PENDING** — save transaction
2. **Hold** sender's available balance (`/wallets/hold`)
3. Check receiver wallet exists (`/wallets/{userId}`)
4. **Capture** hold → debit sender (`/wallets/capture`)
5. **Credit** receiver (`/wallets/credit`)
6. Mark **SUCCESS**, publish to Kafka topic `txn-initiated`
7. On any failure: release hold, attempt compensating credit refund, mark **FAILED**

### Kafka Event Bus
- **Producer**: `transaction-service` publishes `Transaction` objects to topic `txn-initiated` after a successful transaction.
- **Consumers** (both listen on `txn-initiated`):
  - `notification-service` (group `notification-group`) — saves a `Notification` record per transaction.
  - `reward-service` (group `reward-group`) — awards 5% of transaction amount as reward points; deduplicates by `transactionId`.

### Auth Architecture
- **user-service** owns JWT issuance: `POST /auth/signup` creates a user + wallet (via Feign), `POST /auth/login` returns a JWT.
- JWT claims: `userId`, `email` (subject), `role`.
- JWT secret (`my-super-secret-key-that-you-never-share`) is shared between `user-service` and `api-gateway` — both parse tokens with the same JJWT 0.11.5 implementation.
- Individual services (e.g., transaction-service, wallet-service) have their own `SecurityConfig` but the primary auth enforcement is at the gateway.

### Inter-Service Communication
- **user-service → wallet-service**: OpenFeign client (`WalletClient`) at `http://wallet-service:8088/api/v1/wallets`.
- **transaction-service → wallet-service**: `RestTemplate` with raw JSON strings (not Feign).

---

## Key Conventions

### Package Naming
Services use underscored package names: `com.paypal.user_service`, `com.paypal.transaction_service`, `com.paypal.wallet_service`, etc.

### DTO Location
- Most services put DTOs in `dto/` directly.
- `transaction-service` has a nested `dto/dto/` package (e.g., `com.paypal.transaction_service.dto.dto.HoldRequest`) — this is a known inconsistency.

### Lombok
All services use Lombok for boilerplate reduction. Lombok annotation processor is configured in the compiler plugin.

### JPA / DDL
All services use `ddl-auto: update` — schema evolves automatically. No Flyway/Liquibase migrations exist.

### Jackson / LocalDateTime
Services that consume Kafka messages manually configure `ObjectMapper` with `JavaTimeModule` and disable `WRITE_DATES_AS_TIMESTAMPS`. There is also a `JacksonConfig` bean in some services — prefer using the bean over constructing `ObjectMapper` inline.

### Wallet Currency
Wallets are hardcoded to `"INR"` currency throughout. All `findByUserIdAndCurrency` calls pass `"INR"` explicitly.

### Hold Reference Format
Hold references are generated as `"HOLD-" + System.currentTimeMillis()` in `WalletService.placeHold()`.

### Swagger/OpenAPI
`user-service` uses Swagger v3 annotations (`@Tag`, `@Operation`) from `io.swagger.core.v3:swagger-annotations-jakarta`. Add similar annotations when adding new endpoints.

### Docker Networking
All containers run on the `payflow-net` bridge network. Services reference each other by container name (e.g., `kafka:9092`, `wallet-service:8088`, `postgres-user:5432`). Local `application.yml` files already use Docker hostnames — override with env vars when running locally outside Docker.

### Running Locally (outside Docker)
Update `application.yml` datasource URLs to `localhost` and the appropriate port (5432–5436), and set `kafka.bootstrap-servers: localhost:29092` (the host-mapped Kafka listener).
