# MyTracker — личен дневник

Spring Boot (Maven) + PostgreSQL backend, React (Vite) frontend.

## Run with Docker

Three Dockerfiles: `database/Dockerfile`, `Dockerfile` (backend), `frontend/Dockerfile`.

```
docker build -t mytracker-postgres ./database
docker build -t mytracker-backend .
docker build -t mytracker-frontend ./frontend

docker network create mytracker-net

docker run -d --name mytracker-postgres --network mytracker-net -e POSTGRES_PASSWORD=mytracker -v mytracker-docker-data:/var/lib/postgresql/data mytracker-postgres
docker run -d --name mytracker-backend --network mytracker-net --restart on-failure -e DB_URL=jdbc:postgresql://mytracker-postgres:5432/mytracker -e DB_USER=mytracker -e DB_PASSWORD=mytracker mytracker-backend
docker run -d --name mytracker-frontend --network mytracker-net -p 3000:80 mytracker-frontend
```

Open http://localhost:3000

## Run without Docker (development)

1. Database (PostgreSQL 17 on port 5432, db/user/password `mytracker`):
   `docker build -t mytracker-postgres ./database`, then
   `docker run -d --name mytracker-db -p 5432:5432 -e POSTGRES_PASSWORD=mytracker -v mytracker_mytracker-data:/var/lib/postgresql/data mytracker-postgres`
   (if the container already exists: `docker start mytracker-db`).
   Other database: set `DB_URL`, `DB_USER`, `DB_PASSWORD`.
2. Backend: run `MyTrackerApplication` in IntelliJ (JDK 21), or `mvnw spring-boot:run`. Runs on http://localhost:8080
3. Frontend while developing: `cd frontend`, `npm install`, `npm run dev`, then open http://localhost:5173
   (calls to `/api` go to the backend).
   `npm run build` writes the app into `src/main/resources/static`, so the backend serves it on :8080 as well.

## Backend layers

- `domain`: entities with their business rules (`model`), repositories (`repository`), business exceptions (`exception`).
- `application`: services with the use cases and transactions (`service`), records for input and output (`dto`).
- `web`: thin REST controllers (`controller`), session check (`security`), exception → HTTP mapping (`ErrorHandler`).

## API

| | |
|---|---|
| `POST /api/auth/register`, `/login`, `/logout`, `GET /api/auth/me` | session in an HttpOnly cookie |
| `GET /api/days` | dates that have content, newest first |
| `GET/PUT /api/days/{yyyy-mm-dd}` | notes, meals, supplements of a day |
| `GET /api/days/summary?year=&month=` | month summary, built fresh on every call |
| `POST /api/images` (multipart `files`, `date` / `folderId` / `notebook`) | upload pictures |
| `GET /api/images?date=`, `GET /api/images/notebook`, `GET /api/images/{id}/raw` | list / load pictures |
| `PUT /api/images/{id}/move`, `DELETE /api/images/{id}` | move to a folder / delete |
| `GET/POST /api/nodes`, `GET/PUT/DELETE /api/nodes/{id}` | notebook folders and files |
