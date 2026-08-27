# API Gateway

Centralized API gateway for the enterprise cloud microservice ecosystem. The gateway is built with Spring Cloud Gateway and acts as the single entry point for client traffic, reverse-proxying requests to downstream services discovered through Eureka.

## Project Information

| Field | Details |
| :--- | :--- |
| Student Name | Nethmi Nanayakkara |
| Student ID | 241722047 |
| GCP Project ID | `nethmi-project` |
| Module | ITS 2130 - Enterprise Cloud Architecture |
| Component Role | Unified Entry Point & Reverse Proxy |

## Overview

This gateway sits in front of the microservice ecosystem and is responsible for:

- dynamic request routing through Spring Cloud Gateway
- service discovery integration with Eureka
- centralized CORS policy for the React frontend
- externalized configuration through Spring Cloud Config
- health-check exposure for load balancer probes

## Architecture

The intended deployment model is:

1. Google Cloud External HTTP(S) Load Balancer receives client traffic.
2. Requests are forwarded to the API Gateway running on Google Compute Engine instances in a Regional Managed Instance Group.
3. The gateway resolves downstream services through Eureka using `lb://SERVICE-NAME` routes.
4. Configuration values can be supplied by Spring Cloud Config Server.

## Route Mapping

The gateway is designed to support the following route patterns:

| Path Pattern | Target Microservice | Route Type | Description |
| :--- | :--- | :--- | :--- |
| `/api/users/**` | `lb://USER-SERVICE` | Load-Balanced | User and profile requests |
| `/api/events/**` | `lb://EVENT-SERVICE` | Load-Balanced | Destination and travel event requests |
| `/api/media/**` | `lb://MEDIA-SERVICE` | Load-Balanced | Binary upload and media metadata requests |
| `/actuator/health` | Local Actuator | Diagnostic | Health check endpoint for load balancer probes |

## Technology Stack

- Java 21
- Spring Boot 3.4.3
- Spring Cloud Gateway
- Spring Cloud Netflix Eureka Client
- Spring Cloud Config Client
- Maven

## Configuration

The application uses `src/main/resources/application.yml` for bootstrap configuration.

Current settings:

```yaml
spring:
  application:
    name: api-gateway
  config:
    import: optional:configserver:http://localhost:8888
```

This configuration:

- names the application `api-gateway`
- attempts to load runtime settings from `http://localhost:8888`
- continues startup even when the config server is unavailable because the import is optional

## Prerequisites

Before running the project locally, ensure you have:

- JDK 21 or later
- Apache Maven 3.8+ or the included Maven wrapper
- Eureka Registry Server available on `localhost:8761`
- Optional Spring Cloud Config Server on `localhost:8888`

## Run Locally

### Windows

```powershell
mvnw.cmd spring-boot:run
```

### macOS / Linux

```bash
./mvnw spring-boot:run
```

## Build

```bash
./mvnw clean package
```

## Test

```bash
./mvnw test
```

## Project Structure

```text
api-gateway/
├── src/
│   ├── main/
│   │   ├── java/com/example/apigateway/ApiGatewayApplication.java
│   │   └── resources/application.yml
│   └── test/
│       └── java/com/example/apigateway/ApiGatewayApplicationTests.java
├── pom.xml
├── mvnw
├── mvnw.cmd
├── HELP.md
└── README.md
```

## Notes

The current codebase contains the gateway bootstrap application, Eureka client enablement, and config-server bootstrap wiring. Route predicates, CORS policy, and advanced gateway filters can be added as the next implementation step.
