<div align="center">

# HomeSpace Discovery Server

**Eureka registry giúp các service HomeSpace tìm thấy nhau.**

**Tiếng Việt** · [English](README.md)

![Java 21](https://img.shields.io/badge/Java%2021-2563eb?style=flat-square) ![Spring Cloud Netflix Eureka](https://img.shields.io/badge/Spring%20Cloud%20Netflix%20Eureka-2563eb?style=flat-square) ![Last commit](https://img.shields.io/github/last-commit/homespace-platform/hs-discovery-server?style=flat-square&label=last%20commit) ![Commits](https://img.shields.io/github/commit-activity/t/homespace-platform/hs-discovery-server?style=flat-square&label=commits) [![CI](https://img.shields.io/github/actions/workflow/status/homespace-platform/hs-discovery-server/publish-image.yml?style=flat-square&label=build)](https://github.com/homespace-platform/hs-discovery-server/actions)

</div>

---

## Tổng quan

Eureka server tối giản của Spring Cloud (cổng `8761`). Gateway, core, AI, chat, news và notification đăng ký tại đây và gọi nhau theo tên service.

## Tính năng chính

- **Service registry** — đăng ký động và heartbeat.
- **Dashboard** — xem trực tiếp các instance đã đăng ký.
- **Sẵn sàng container** — có Dockerfile và Compose cho Dokploy.

## Vai trò trong hệ thống

| | |
|---|---|
| **Cổng / điểm truy cập** | `8761` |
| **Phụ thuộc** | none |
| **Được dùng bởi** | every HomeSpace backend service |
| **Triển khai** | Docker image → Dokploy Compose |

### Kiến trúc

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

## Công nghệ

| Hạng mục | Công nghệ |
|---|---|
| Language | Java 21 |
| Framework | Spring Boot 4.1, Spring Cloud 2025.1 (Eureka Server) |

## Bắt đầu

**Yêu cầu:** JDK 21.

**Chạy local**

```bash
./mvnw spring-boot:run
# dashboard: http://localhost:8761
```

**Kiểm thử và build**

```bash
./mvnw test
```

## Cấu hình

Giá trị mặc định ở `src/main/resources/application.properties`; production lấy từ `.env.prod`.

## Cấu trúc thư mục

| Đường dẫn | Mô tả |
|---|---|
| `src/` | Ứng dụng Eureka server |
| `deploy/` | Hướng dẫn triển khai Dokploy |
| `compose.production.yml` | Compose production |

## Tài liệu

- [Triển khai Dokploy](deploy/dokploy.md)

## Repo liên quan

[`hs-gateway-server`](https://github.com/homespace-platform/hs-gateway-server) · [`hs-core-api`](https://github.com/homespace-platform/hs-core-api) · [`hs-infra`](https://github.com/homespace-platform/hs-infra)

---

<div align="center">

Thuộc **[Nền tảng HomeSpace](https://github.com/homespace-platform)**

</div>
