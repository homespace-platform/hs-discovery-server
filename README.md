<div align="center">

# HomeSpace Discovery Server

**Netflix Eureka registry that lets HomeSpace services find each other.**

**English** · [Tiếng Việt](README.vi.md)

![Java 21](https://img.shields.io/badge/Java%2021-2563eb?style=flat-square) ![Spring Cloud Netflix Eureka](https://img.shields.io/badge/Spring%20Cloud%20Netflix%20Eureka-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-discovery-server?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-discovery-server?style=flat-square&label=commits) [![CI](https://img.shields.io/github/actions/workflow/status/homespace-platform/hs-discovery-server/publish-image.yml?style=flat-square&label=build)](https://github.com/homespace-platform/hs-discovery-server/actions)

</div>

---

## Overview

A minimal Spring Cloud Eureka server (port `8761`). The gateway, core, AI, chat, news and notification services register here and resolve each other by service name.

## Key features

- **Service registry** — dynamic registration and heartbeat.
- **Dashboard** — live view of registered instances.
- **Container-ready** — Dockerfile and Compose for Dokploy.

## Role in the platform

| | |
|---|---|
| **Port / endpoint** | `8761` |
| **Depends on** | none |
| **Used by** | every HomeSpace backend service |
| **Deployment** | Docker image → Dokploy Compose |

### Architecture

```mermaid
flowchart LR
    web["Web<br/>Next.js"] & mobile["Mobile<br/>Expo"] & admin["Admin<br/>React + Vite"] --> gw["API Gateway<br/>:8080"]
    gw --> core["Core API<br/>:8081"] & ai["AI Service<br/>:8084"] & chat["Chat<br/>:8082"] & news["News<br/>:8083"] & notif["Notification<br/>:8085"]
    gw -. discovery .-> eureka["Discovery<br/>:8761"]
    kc["Keycloak"] -. JWT .-> gw
    core --> pg[("PostgreSQL")] & redis[("Redis")]
    core --> chain["Smart contracts<br/>Sepolia"]
    ai --> pgv[("pgvector")] & mongo[("MongoDB")]
    ai -. price model .- ml["Machine learning lab"]
    chat & news & notif --> mongo
    core & chat & news & kc --> kafka{{"Kafka"}} --> notif
    classDef cur fill:#2563eb,stroke:#1e3a8a,color:#fff,stroke-width:3px
    class eureka cur
```

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1, Spring Cloud 2025.1 (Eureka Server) |

## Getting started

**Prerequisites:** JDK 21.

**Run locally**

```bash
./mvnw spring-boot:run
# dashboard: http://localhost:8761
```

**Test and build**

```bash
./mvnw test
```

## Configuration

Defaults live in `src/main/resources/application.properties`; production values come from `.env.prod`.

## Project structure

| Path | Description |
|---|---|
| `src/` | Eureka server application |
| `deploy/` | Dokploy deployment guide |
| `compose.production.yml` | Production Compose file |

## Documentation

- [Dokploy deployment](deploy/dokploy.md)

## Related repositories

[`hs-gateway-server`](https://github.com/homespace-platform/hs-gateway-server) · [`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-infra`](https://github.com/homespace-platform/hs-infra)

---

<div align="center">

Part of **[HomeSpace Platform](https://github.com/homespace-platform)**

</div>
