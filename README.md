# API Gateway

A Spring Boot application that acts as an API gateway using Spring Cloud Gateway. It is configured to register with a Eureka discovery server and optionally load external configuration from a Spring Cloud Config Server.

## Project Overview

This service is the entry point for routing client requests to backend microservices. It provides:

- API routing through Spring Cloud Gateway
- Service discovery integration with Eureka
- Externalized configuration via Spring Cloud Config
- Spring Boot 3.4 / Java 21 baseline

## Technology Stack

- Java 21
- Spring Boot 3.4.3
- Spring Cloud Gateway
- Spring Cloud Netflix Eureka Client
- Spring Cloud Config Client
- Maven

## Project Structure

```text
api-gateway/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   └── com/example/apigateway/
│   │   │       └── ApiGatewayApplication.java
│   │   └── resources/
│   │       └── application.yml
│   └── test/
│       └── java/
│           └── com/example/apigateway/
│               └── ApiGatewayApplicationTests.java
├── pom.xml
├── mvnw
├── mvnw.cmd
├── HELP.md
└── README.md
```

## Configuration

The application configuration is defined in `src/main/resources/application.yml`.

Current settings:

```yaml
spring:
  application:
    name: api-gateway
  config:
    import: optional:configserver:http://localhost:8888
```

This means the app will:

- register itself as `api-gateway`
- try to connect to a Spring Cloud Config Server at `http://localhost:8888`
- continue running even if the config server is not available, because the import is marked as optional

## Prerequisites

Before running the project, ensure you have:

- Java 21 or later
- Maven 3.9+
- A running Eureka server
- An optional Spring Cloud Config server at `http://localhost:8888`

## Run the Application

### Using Maven

```bash
./mvnw spring-boot:run
```

On Windows:

```powershell
mvnw.cmd spring-boot:run
```

### Build the project

```bash
./mvnw clean package
```

## Run Tests

```bash
./mvnw test
```

## Notes

This project is a minimal gateway starter and is ready to be extended with:

- route definitions for downstream services
- filters for authentication, logging, and rate limiting
- resilience and circuit-breaker policies
- service-specific route configuration

## License

This project does not currently include a license file. Add one if you plan to distribute the project publicly.
