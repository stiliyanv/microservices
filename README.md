# Microservices with Spring Boot & Spring Cloud

[![CI](https://github.com/stiliyanv/microservices/actions/workflows/ci.yml/badge.svg)](https://github.com/stiliyanv/microservices/actions/workflows/ci.yml)
![Java 17](https://img.shields.io/badge/Java-17-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-2.5-6DB33F)
![License: MIT](https://img.shields.io/badge/License-MIT-blue)

A customer-registration system split into independent services. It shows the core building blocks of a microservice architecture: service discovery, an API gateway, synchronous calls between services, asynchronous messaging, distributed tracing and containerised deployment.

## Architecture

```mermaid
flowchart LR
    client([Client]) --> apigw[API Gateway<br/>:8083]
    apigw --> customer[Customer<br/>:8080]
    customer -- "Feign (sync)" --> fraud[Fraud<br/>:8081]
    customer -- "publish" --> mq[(RabbitMQ)]
    mq -- "consume" --> notification[Notification<br/>:8082]
    customer --> db[(PostgreSQL)]
    fraud --> db
    notification --> db
    eureka[Eureka<br/>:8761]
    zipkin[Zipkin<br/>:9411]
```

All services register with **Eureka** and send traces to **Zipkin**.

**Flow:** a client registers a customer through the gateway → `customer` saves it and asks `fraud` (via OpenFeign) whether the customer is a fraudster → `customer` publishes a message to RabbitMQ → `notification` consumes it and stores a notification.

## Services

| Module | Port | Role |
|---|---|---|
| `apigw` | 8083 | Spring Cloud Gateway; routes `/api/v1/customers/**` to `customer` |
| `eureka-server` | 8761 | Service discovery |
| `customer` | 8080 | Customer registration (REST + JPA) |
| `fraud` | 8081 | Fraud check, called by `customer` |
| `notification` | 8082 | Consumes messages from RabbitMQ and stores notifications |
| `clients` | – | Shared OpenFeign clients and DTOs |
| `amqp` | – | Shared RabbitMQ configuration and message producer |

## Tech stack

Java 17 · Spring Boot 2.5 · Spring Cloud 2020 (Gateway, Eureka, OpenFeign, Sleuth/Zipkin) · Spring Data JPA · PostgreSQL · RabbitMQ · Maven (multi-module) · Docker / Docker Compose · Jib

## Run it

**Prerequisites:** Java 17, Maven, Docker.

1. Set local credentials (never committed):
   ```bash
   cp .env.example .env   # then edit the values
   ```
2. **Everything in Docker:**
   ```bash
   docker compose up -d
   ```
   Postgres creates the `customer`, `fraud` and `notification` databases on first start (`docker/postgres/init/`).
3. **Or run the services from your IDE** against the infrastructure in Docker:
   ```bash
   docker compose up -d postgres rabbitmq zipkin
   export $(grep -v '^#' .env | xargs)   # services read POSTGRES_USER / POSTGRES_PASSWORD
   ```
   Then start `eureka-server`, `fraud`, `notification`, `customer` and `apigw`.

**Try it:**
```bash
curl -X POST http://localhost:8083/api/v1/customers \
  -H "Content-Type: application/json" \
  -d '{"firstName":"Ada","lastName":"Lovelace","email":"ada@example.com"}'
```

Dashboards: Eureka http://localhost:8761 · Zipkin http://localhost:9411 · RabbitMQ http://localhost:15672 · pgAdmin http://localhost:5050

## Build

```bash
mvn verify                                   # compile and test all modules
mvn package -P build-docker-image            # build and push images with Jib
```

## Configuration

Secrets come from environment variables only: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `PGADMIN_DEFAULT_EMAIL`, `PGADMIN_DEFAULT_PASSWORD`. See `.env.example`.

## About

Built by [Stiliyan Vasilev](https://github.com/stiliyanv) as a learning project on Spring Cloud microservices. Documentation, configuration hardening and CI were added with AI assistance (Claude).

## License

[MIT](LICENSE)
