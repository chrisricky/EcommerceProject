# E‑Commerce Microservices Solution

## 1. Setup Instructions
### Prerequisites
- .NET 8 SDK installed
- SQL Server (or use EF Core InMemory for quick testing)
- Docker (optional, for containerized setup)

### Running Locally
1. Clone the repository.
2. Navigate into each service folder:
   - IdentityService
   - ProductService
   - OrderService
   - ApiGateway
3. Run `dotnet restore` and `dotnet build` in each project.
4. Update `appsettings.json` with your local SQL Server connection string.
5. Start each service with `dotnet run`:
   - IdentityService → http://localhost:5001
   - ProductService → http://localhost:5002
   - OrderService → http://localhost:5003
   - ApiGateway → http://localhost:5000
6. Access Swagger UI for each service at `/swagger`.
7. Call all APIs through the gateway (`http://localhost:5000/...`).

## 2. Architecture Decisions
- Microservices: Split into Identity, Product, and Order services for clear separation of concerns.
- ApiGateway (Ocelot): Central entry point for routing, authentication, and logging.
- JWT Authentication: IdentityService issues tokens; gateway and downstream services validate them.
- Serilog: Unified logging across services for observability.
- EF Core: Used for persistence with SQL Server; InMemory provider for tests.

## 3. Trade‑offs Made
- Used InMemory EF Core for unit tests instead of a real database to save setup time.
- Simplified JWT claims (only basic issuer/audience validation, no role‑based policies yet).
- Gateway routing is static in `ocelot.json` — no dynamic service discovery.
- Swagger enabled in all services for ease of testing, even though in production you might hide it.

## 4. Known Limitations
- No role‑based authorization yet (e.g., Admin vs User).
- No retries or circuit breakers in the gateway — if a downstream service is down, requests fail.
- No centralized configuration — each service has its own `appsettings.json`.
- No Docker Compose provided yet, so you must run services manually.
- No database migrations automated; you need to apply migrations yourself.

## 5. Improvements with More Time
- Add role‑based policies at gateway and service level.
- Implement service discovery (e.g., Consul or Kubernetes).
- Add Docker Compose for easy multi‑service startup.
- Introduce API versioning and rate limiting at the gateway.
- Add integration tests using `WebApplicationFactory` to simulate real HTTP calls.
- Centralize logs into Seq or ElasticSearch for better monitoring.
