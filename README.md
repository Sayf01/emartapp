# eMartApp – Microservices Containerization (DevOps)

Containerization and orchestration of the **eMartApp** microservices stack using **Docker Compose** (multi-stage Dockerfiles + Nginx API Gateway + MongoDB + MySQL).

## Architecture
```

Client -> Nginx Gateway (80)
/       -> client (Angular)
/api    -> api (Node.js, 5000) -> MongoDB (27017, db: epoc)
/webapi -> webapi (Java, 9000) -> MySQL (3306, db: books)

````

## Services
- **nginx** (API Gateway): `80`
- **client** (Angular via Nginx): `4200`
- **api** (Node.js): `5000`
- **webapi** (Java Books API): `9000`
- **emongo** (MongoDB): `27017`
- **emartdb** (MySQL): `3306`

## Prerequisites
- Docker Engine
- Docker Compose v2 (`docker compose version`)

## Run
From repo root (where `docker-compose.yaml` is located):
```bash
docker compose -f docker-compose.yaml config
docker compose -f docker-compose.yaml build
docker compose -f docker-compose.yaml up -d
docker compose -f docker-compose.yaml ps
````

Access:

* `http://localhost` (or `http://<HOST_PUBLIC_IP>`)

## Logs

```bash
docker compose -f docker-compose.yaml logs -f
```

## Stop / Reset

```bash
docker compose -f docker-compose.yaml down
docker compose -f docker-compose.yaml down -v
```

## Notes

* Use **Compose v2** (`docker compose`), not legacy `docker-compose`.
* Java base image updated from deprecated `openjdk:8` to a supported JDK image (e.g., Temurin).

```
```
