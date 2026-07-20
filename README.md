# Spring Boot Microservices

A practical microservices project built with **Spring Boot, Spring Cloud, Docker, and Kubernetes**. 
Independently deployable services can communicate, discover each other, handle failures, secure APIs, exchange events, and run in containerized environments.

## Key Features

- RESTful microservices with Spring Boot
- Synchronous communication using OpenFeign and WebClient
- Asynchronous messaging with Kafka and RabbitMQ
- Service discovery with Netflix Eureka
- Centralized routing with Spring Cloud Gateway
- OAuth2 and JWT security with Keycloak
- Circuit breakers and retries with Resilience4J
- Centralized configuration with Spring Cloud Config
- Distributed tracing with Zipkin
- Docker and Docker Compose support
- Kubernetes deployment examples

## Architecture

```text
                         Client
                            |
                      API Gateway
                            |
        -----------------------------------------
        |                   |                   |
 Product Service      Order Service      Inventory Service
        |                   |                   |
    Database            Database            Database

Supporting services:
- Eureka Service Registry
- Spring Cloud Config Server
- Keycloak
- Kafka / RabbitMQ
- Zipkin
```

## Technology Stack

| Area | Technologies |
|---|---|
| Backend | Java, Spring Boot, Spring Data JPA, Maven |
| Communication | REST, OpenFeign, WebClient, Kafka, RabbitMQ |
| Cloud Patterns | Eureka, Spring Cloud Gateway, Config Server |
| Security | Keycloak, OAuth2, OpenID Connect, JWT |
| Reliability | Resilience4J, Circuit Breaker, Retry |
| Observability | Zipkin, Distributed Tracing |
| Deployment | Docker, Docker Compose, Kubernetes |

## Project Concepts

### Service Communication

Services communicate synchronously through REST APIs when an immediate response is required. Event-driven workflows use Kafka or RabbitMQ for asynchronous processing.

### Service Discovery

Each service registers with Eureka, allowing other services to locate it without hard-coded hostnames or ports.

### API Gateway

Spring Cloud Gateway provides a single entry point for routing, authentication, filtering, and load balancing.

### Security

Keycloak secures APIs using OAuth2, OpenID Connect, and JWT-based authentication and authorization.

### Fault Tolerance

Resilience4J helps prevent cascading failures through circuit breakers, retries, timeouts, and fallback handling.

### Centralized Configuration

Spring Cloud Config manages shared and environment-specific configuration for multiple services from a central location.

### Distributed Tracing

Zipkin helps trace requests across services and identify latency, errors, and service dependencies.

## Getting Started

### Prerequisites

- Java 11 or later
- Maven
- Docker and Docker Compose
- Kubernetes or Minikube for Kubernetes deployment

### Run with Docker Compose

Build the services:

```bash
mvn clean package -DskipTests
```

Start the complete environment:

```bash
docker-compose up -d
```

Check running containers:

```bash
docker ps
```

Stop the environment:

```bash
docker-compose down
```

### Run Locally

From each service directory:

```bash
mvn clean verify -DskipTests
mvn spring-boot:run
```

Review the following configuration files before starting:

```text
application.properties
application-docker.properties
```

## Kubernetes Deployment

Apply the deployment and service definitions:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Check the deployed resources:

```bash
kubectl get deployments
kubectl get pods
kubectl get services
```

View application logs:

```bash
kubectl logs <pod-name>
```

## Learning Goals

This repository is designed to demonstrate:

- Designing independently deployable services
- Implementing synchronous and asynchronous communication
- Applying common Spring Cloud patterns
- Securing distributed applications
- Improving resilience and observability
- Containerizing and orchestrating Spring Boot services
