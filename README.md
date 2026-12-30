# Bank Showcase

A Java 21 and Spring Boot microservices project demonstrating account, user, and transaction APIs with service discovery, an API gateway, centralized configuration, and Kafka messaging.

> This repository is a backend showcase. It does not include a browser-based banking interface.

## Architecture

| Service | Purpose |
| --- | --- |
| `config-server` | Centralized application configuration |
| `discovery-server` | Eureka service registry |
| `gateway-server` | API gateway, routing, rate limiting, and resilience filters |
| `user-service` | User registration, authentication, and JWT issuance |
| `account-service` | Account operations |
| `transaction-service` | Transaction APIs and Kafka integration |
| `kafka-config` | Kafka producer, consumer, and topic configuration |
| `monitoring` | Service metrics and monitoring endpoints |
| `common`, `shared-service` | Shared application components and contracts |

The repository also contains Docker Compose, Kubernetes, and CI pipeline examples. Some deployment files need environment-specific secrets and infrastructure before they can be used.

## Technology

- Java 21, Maven, Spring Boot 3.3, and Spring Cloud
- Spring WebFlux and Spring Cloud Gateway
- PostgreSQL, Kafka, and Redis
- JUnit, Mockito, and Testcontainers
- Docker Compose and Kubernetes examples
- Prometheus, Grafana, and SonarQube integrations

## Requirements

- JDK 21
- Maven 3.8.1 or later
- Docker Desktop only for container-backed services and integration tests

## Build and test

From the repository root:

```bash
mvn clean verify
```

To run unit tests without the integration-test phase:

```bash
mvn test
```

The integration tests use Testcontainers, so Docker must be running for those tests.

## Running the services

The Compose files are examples and require configuration before startup. In particular, the root `docker-compose.yml` references externally managed database secrets and several placeholder credentials. Provide the required secrets and environment-specific values before running:

```bash
# Generate a signing key, then put it in the untracked .env file:
openssl rand -hex 32
# .env: JWT_SECRET=<the generated value>
docker compose up --build
```

The gateway is configured on port `8080`, the Eureka dashboard on `8761`, and the config server on `8888`. OAuth sign-in also needs valid Google OAuth client credentials and a matching redirect URI.

For local service development, each service has its own `application.yml` and Maven wrapper. Review the active Spring profile and required environment variables before starting an individual service.

## Configuration and security

- Never commit production credentials, OAuth secrets, signing keys, or database passwords.
- Supply `JWT_SECRET` through the environment or a secret manager. The user service and gateway now require the same key and fail startup if it is missing.
- Supply secrets through environment variables or a secret manager. Replace all sample and placeholder credentials before deployment.
- Keep JWT signing configuration identical between the user service and gateway, and use a unique high-entropy key outside local development.
- Restrict management endpoints and database access to trusted networks.

## Project history and credit

The upstream project is [stainley/bank-showcase](https://github.com/stainley/bank-showcase), originally created by Stainley Lebron. This personal copy is customized by [Yash Shinde](https://github.com/Yash-shinde0558). For upstream project inquiries, contact Stainley at [stainley.lebron@gmail.com](mailto:stainley.lebron@gmail.com).

## License

The upstream README describes this project as MIT licensed, but no `LICENSE` file was included in the supplied archive. Review the upstream repository and include the appropriate license text before redistributing this copy.
