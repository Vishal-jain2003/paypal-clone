# PayPal Clone — Spring Boot Microservices

A production-style **PayPal-like payment platform** built with Java 21, Spring Boot 3.5, and a microservices architecture. This project demonstrates real-world patterns including JWT authentication, event-driven communication via Kafka, distributed transactions (Saga pattern), and API gateway routing with rate limiting.

---

## 🏗️ Architecture

```
Client
  └──▶ API Gateway (8080)  ← JWT validation, rate limiting (Redis)
         ├──▶ User Service (8081)        ← Auth, user management
         ├──▶ Wallet Service (8088)      ← Balance, hold/capture/credit
         ├──▶ Transaction Service (8082) ← Saga orchestration
         ├──▶ Reward Service (8083)      ← Points via Kafka
         └──▶ Notification Service (8084) ← Alerts via Kafka
```

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 3.5.0 |
| Gateway | Spring Cloud Gateway (WebFlux) |
| Auth | JWT (JJWT 0.11.5) |
| Messaging | Apache Kafka |
| Database | PostgreSQL (separate DB per service) |
| Caching / Rate Limiting | Redis |
| Inter-service calls | OpenFeign + RestTemplate |
| Build | Maven (multi-module) |
| Containerization | Docker + Docker Compose |

---

## 🚀 Services

| Service | Port | Responsibility |
|---|---|---|
| `api-gateway` | 8080 | JWT auth filter, routing, Redis rate limiting |
| `user-service` | 8081 | Signup/login, JWT issuance, wallet auto-creation |
| `wallet-service` | 8088 | Hold, capture, credit, debit operations |
| `transaction-service` | 8082 | Saga: orchestrates wallet operations |
| `reward-service` | 8083 | Kafka consumer — awards 5% reward points |
| `notification-service` | 8084 | Kafka consumer — persists notifications |

---

## 🔐 Authentication Flow

1. `POST /auth/signup` — Creates user + auto-creates wallet (via Feign to wallet-service)
2. `POST /auth/login` — Returns JWT with `userId`, `email`, `role` claims
3. All requests pass `Authorization: Bearer <token>` to the gateway
4. Gateway's `JwtAuthFilter` validates token and injects `X-User-Id`, `X-User-Email`, `X-User-Role` headers
5. Downstream services trust these headers

---

## 💸 Transaction Saga

`TransactionService` orchestrates a **manual saga** to ensure consistency:

```
1. Save transaction → PENDING
2. Place hold on sender balance
3. Verify receiver wallet exists
4. Capture hold → debit sender
5. Credit receiver
6. Mark SUCCESS → publish to Kafka (txn-initiated)
7. On failure → release hold, refund sender, mark FAILED
```

---

## 📨 Kafka Event Flow

```
transaction-service  ──publishes──▶  txn-initiated topic
                                         ├──▶ reward-service (awards 5% points)
                                         └──▶ notification-service (saves notification)
```

---

## ⚡ Rate Limiting

`/api/transactions/**`, `/api/rewards/**`, `/api/notifications/**` are rate-limited via Redis:
- **10 requests/second** replenish rate, **burst of 20**
- Keyed by `X-User-Id`

---

## 👤 Author

**Vishal Kumar Jain**
- GitHub: [@Vishal-jain2003](https://github.com/Vishal-jain2003)
- Email: vishalvj221@gmail.com

---

🚀 Prerequisites

Before running the application, ensure you have the following installed:

Java 17+

IntelliJ IDEA (for running locally)

Docker & Docker Compose

Kafka & Zookeeper (via Docker Compose)

Redis

🛠️ Running the Application
Step 1: Start Kafka & Zookeeper

Kafka and Zookeeper are configured using Docker Compose. Navigate to the directory containing your docker-compose.yml file:

docker-compose up -d


This will start:

Zookeeper

Kafka broker(s)

Verify running containers:

docker ps

Step 2: Start Other Microservices

You can start each microservice individually using IntelliJ or the command line.

Option 1: Run in IntelliJ

Open the service module in IntelliJ (e.g., user-service, transaction-service).

Click the Run icon or press Shift + F10.

Option 2: Run via Command Line (macOS/Linux)

Navigate to the service folder:

cd user-service


Build and run the service:

./mvnw clean install
./mvnw spring-boot:run


Or run the packaged JAR:

java -jar target/user-service-0.0.1-SNAPSHOT.jar


Repeat for all microservices (transaction-service, reward-service, notification-service).

Step 3: Start Redis (for API Gateway Rate Limiting)

Run Redis using Docker:

docker run -d --name redis -p 6379:6379 redis:alpine


Check running containers:

docker ps


Test Redis connection:

redis-cli ping


✅ Output should be:

PONG

Step 4: Start API Gateway

Important: Redis must be running before starting the API Gateway.

In IntelliJ: Open api-gateway-service module and click Run.

Via Command Line:

cd api-gateway-service
./mvnw clean install
./mvnw spring-boot:run


Or with JAR:

java -jar target/api-gateway-service-0.0.1-SNAPSHOT.jar

⚡ Technologies Used

Spring Boot

Spring Security (JWT Authentication)

Kafka (Messaging)

Redis (Caching & Rate Limiting)

Docker & Docker Compose

Maven

Optional: Stop Docker Containers
docker-compose down
docker stop redis
docker rm redis
