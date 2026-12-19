# MetaMapa

**A decentralized, geo-referenced platform for collaborative mapping of events** such as natural disasters, fires or protests. Each institution (an NGO, a university, a government agency) hosts its own instance and combines data from static datasets, citizen contributions and external APIs, including other MetaMapa instances.

Year-long team project for the *Information Systems Design* course at UTN FRBA (Universidad Tecnológica Nacional, Buenos Aires), March 2025 – February 2026.

## Architecture

```mermaid
flowchart LR
    browser(["Browser"])

    subgraph client["Web client (server-side rendering)"]
        web["Web server<br/>Spring MVC + Thymeleaf<br/>:8085"]
    end

    subgraph edge["Edge"]
        gw["API Gateway<br/>Spring Cloud Gateway<br/>:8086"]
        reg["Service registry<br/>Eureka<br/>:8761"]
    end

    subgraph services["Back-end services"]
        usr["User service<br/>:8087"]
        agg["Aggregation service<br/>:8080"]
        stats["Statistics service<br/>:8084"]
        sta["Static source<br/>:8083"]
        dyn["Dynamic source<br/>:8081"]
        prx["Proxy source<br/>:8082"]
    end

    db[("MySQL<br/>one schema per service")]
    s3[("MinIO<br/>S3 API")]
    georef[("GeoRef API")]
    ext[("External APIs and<br/>other MetaMapa instances")]

    browser -- "session cookie" --> web
    web -- "REST + Bearer JWT" --> gw
    gw -. "service discovery" .-> reg
    gw --> usr & agg & stats & sta & dyn
    sta & dyn & prx -- "push new and updated events" --> agg
    stats -- "scheduled pull" --> agg
    agg -- "normalize locations" --> georef
    prx -- "import" --> ext
    dyn -- "media files" --> s3
    usr & agg & stats & sta & dyn --> db
```

- The **web client** never talks to the services directly: every call goes through the **API Gateway**, which verifies the JWT, checks the roles declared for the route and forwards the request to the right service, resolved through Eureka.
- **Sources push data** to the aggregator. The aggregator subscribes to each source once; from then on the source notifies it of new and updated events, so nothing is polled.
- Each service owns its own database schema; the proxy source keeps its state in memory.

More detail in [docs/architecture.md](docs/architecture.md).

## Features

- **Three kinds of sources**
  - *Static*: admins upload CSV datasets, which are imported by a scheduled job. Sample datasets are included in the repository.
  - *Dynamic*: citizens submit events, anonymously or registered, with images and videos. Admins review every submission, and registered authors can request edits for 7 days.
  - *Proxy*: imports from the course's natural-disasters API (pages fetched in parallel) and from other MetaMapa instances.
- **Aggregation**: collections defined by membership criteria (title, category, date range), filters and pagination, curated navigation backed by three consensus algorithms re-evaluated every night, and deletion requests with automatic spam rejection.
- **Location normalization**: coordinates are turned into province, department and municipality through Argentina's GeoRef API, in parallel batches of up to 1,000 points, with deduplicated persistence.
- **Security**: RS256-signed JWTs, BCrypt password hashing, role-based access control (two roles) enforced per route at the gateway, and user-identity headers that only the gateway can set.
- **Statistics**: top categories, top provinces by category or collection, and busiest hours by category, recomputed on a schedule from aggregator data.
- **Multimedia**: files stored in MinIO through the S3 API, restricted by a MIME-type whitelist and a maximum number of files per event, and served through the gateway.

## Tech stack

Java 17 · Spring Boot 3.4 · Spring Cloud 2024.0 (Gateway, Netflix Eureka) · Spring Data JPA / Hibernate · MySQL 8 · Spring Security · jjwt (RS256) · Spring WebClient · AWS SDK v2 + MinIO · Thymeleaf + Bootstrap · Maven (multi-module, wrapper included) · Postman / Newman

## Quick start

There is no Docker setup on `main`; every service runs as a regular Spring Boot application.

**Requirements:** JDK 17+, MySQL 8 on `localhost:3306` and MinIO on `localhost:9000` with a bucket named `metamapa-media`. Maven is not needed because the Maven wrapper is included.

1. In every service, copy `src/main/resources/application.properties.example` to `application.properties` and fill in the `<PLACEHOLDERS>`: database user and password, the RS256 key pair, MinIO keys and the credentials for the course API. The databases are created on startup.
2. Start the services in this order (from `backend/<service>`, run `../mvnw spring-boot:run`):
   1. `server-registry`
   2. `user-service`, `static-source`, `dynamic-source`, `proxy-source`, `aggregation-service`, `statistics-service`
   3. `api-gateway`
   4. the web client (`frontend/`, run `./mvnw spring-boot:run`)
3. Register the sources in the aggregator (`POST /source-clients`) to start the data flow. The `Seed` collection in [`postman/`](postman/) does it.
4. Open <http://localhost:8085>.

| Service | Port | | Service | Port |
|---|---|---|---|---|
| server-registry (Eureka) | 8761 | | dynamic-source | 8081 |
| api-gateway | 8086 | | proxy-source | 8082 |
| user-service | 8087 | | static-source | 8083 |
| aggregation-service | 8080 | | statistics-service | 8084 |
| web client | 8085 | | MinIO / MySQL | 9000 / 3306 |

Step-by-step guide, including how to generate the JWT keys and create an admin user: [docs/running-locally.md](docs/running-locally.md).

## Screenshots

Taken from a local run with the static source's sample dataset (1,000 events, normalized through GeoRef) and a few citizen submissions. The UI is in Spanish.

| Map view with filters | Events feed with normalized locations |
|---|---|
| ![Map view](docs/images/map.png) | ![Events feed](docs/images/explore.png) |

More: [admin panel, moderation queue](docs/images/admin-pending.png) · [collections](docs/images/collections.png) · [landing page](docs/images/landing.png)

## Testing

The API is tested with **Postman collections organized by service and feature** (in [`postman/`](postman/)):

- **3 collections with 86 requests**: the main collection (69 requests covering every service and the gateway), a data-seeding flow (6) and an end-to-end moderation scenario for the dynamic source (11).
- **53 automated assertions** (`pm.test`):
  - *Authentication*: register, login and refresh, plus the error cases (existing username, wrong password, access token sent to the refresh endpoint).
  - *Route security*: one request per gateway rule with the expected `200`, `401` or `403`, including a missing, malformed or refresh token and the wrong role, and a regression test that forged `X-User-Id` headers never reach a service.
  - *Moderation*: every step of the dynamic-source scenario, from submission to approved edit.
- One environment file holds every base URL. Login and register store the returned tokens, and protected requests reuse them as `Bearer {{AccessToken}}`.
- The other folders are checked by hand. There is no CI pipeline.
- **Last run (2026-11-24, local stack, Newman):** gateway folder 19 requests and **36/36 assertions**; moderation scenario 11 requests and **17/17 assertions**.

To run the gateway security tests from the command line:

```bash
npx newman run postman/MetaMapa.postman_collection.json -e postman/MetaMapa.local.postman_environment.example.json --folder "API Gateway"
```

Details, coverage and how to run the collections in Postman's Collection Runner: [docs/testing.md](docs/testing.md).

## Documentation

| Document | Contents |
|---|---|
| [Architecture](docs/architecture.md) | Services, responsibilities, communication (push, gateway, Eureka) |
| [Authentication](docs/authentication.md) | Token design, gateway route rules, session + JWT scheme |
| [Design decisions](docs/design-decisions.md) | Short ADRs: context, decision, alternatives, consequences |
| [Evolution](docs/evolution.md) | What each of the six deliveries asked for and what was built |
| [Running locally](docs/running-locally.md) | Configuration, keys, start-up order, seeding data |
| [Testing](docs/testing.md) | Postman collections, coverage and how to run them |

## Team

Built by a team of five at UTN FRBA:
[@FacundoDiezF](https://github.com/FacundoDiezF), [@valenosa](https://github.com/valenosa), [@mateonhernandez](https://github.com/mateonhernandez), [@Cicalalautaro](https://github.com/Cicalalautaro) and [@lDevecchi](https://github.com/lDevecchi).
