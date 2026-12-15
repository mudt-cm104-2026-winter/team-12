# Architecture

How the parts of our Room Booking app fit together when it runs with Docker Compose.

## Drawing

```mermaid
flowchart LR
    browser["Browser<br/>http://localhost:8080"]
    subgraph laptop["Laptop (Docker)"]
        subgraph net["Compose network team-12_default"]
            app["app<br/>FastAPI + Uvicorn<br/>listens on 0.0.0.0:8000"]
            db["db<br/>postgres:17-alpine<br/>port 5432"]
        end
        vol[("volume db-data<br/>/var/lib/postgresql/data")]
        env[/".env<br/>user, password, database"/]
    end
    browser -- "port 8080 to 8000" --> app
    app -- "DATABASE_URL<br/>db:5432" --> db
    db --- vol
    env -. "read by Compose" .-> app
    env -. "read by Compose" .-> db
```

The same drawing as text, in case the diagram does not render:

```
  Browser
     |  http://localhost:8080
     v
+----------------------------------------------------------+
| Laptop with Docker                                       |
|                                                          |
|   port 8080 --> +-----------------+   db:5432  +-------+ |
|                 | app             | ---------> | db    | |
|                 | FastAPI/Uvicorn |            | Postgres|
|                 | 0.0.0.0:8000    |            +-------+ |
|                 +-----------------+                |     |
|                        ^                           v     |
|                        |                  +-------------+|
|          .env ---------+------------------| volume      ||
|  (user, password, db name)                | db-data     ||
|                                           +-------------+|
+----------------------------------------------------------+
```

## The parts

**Browser.** The user opens http://localhost:8080. Only the `app` service publishes a port to the laptop (`8080:8000`). The database has no published port, so it cannot be reached from outside the stack.

**`app`.** Our FastAPI app, started by Uvicorn. It is built from our `Dockerfile` and also published on Docker Hub as `0rohan/team-12:stage-2`. It listens on `0.0.0.0:8000`, so that connections from outside the container reach it. `main.py` handles the routes (show the list, add a booking, delete a booking), and `storage.py` saves the bookings in Postgres.

**`db`.** The official Postgres image, pinned to version 17 (`postgres:17-alpine`, the small Alpine variant). It stores every booking as one row in the table `entries`.

**Volume `db-data`.** A named volume, mounted at `/var/lib/postgresql/data`, where Postgres keeps its files. Containers are thrown away by `docker compose down`; the volume is not. This is why bookings survive `down` and `up`. Only `docker compose down -v` removes it.

**`.env`.** Holds `POSTGRES_USER`, `POSTGRES_PASSWORD` and `POSTGRES_DB`. Compose reads it and puts the values into both services: `db` uses them to create the user and database, `app` gets them inside `DATABASE_URL`. The file is not committed and not copied into the image (it is in `.gitignore` and `.dockerignore`). `.env.example` with placeholder values is committed instead.

## How the app finds the database

Compose puts both services into one network and gives each one its service name as a host name. The app connects to `db:5432`, not to `localhost`. Inside the app container, `localhost` is the app container itself, where no database runs.

The address comes from the environment variable `DATABASE_URL`, built in `compose.yaml`:

```
postgresql://${POSTGRES_USER}:${POSTGRES_PASSWORD}@db:5432/${POSTGRES_DB}
```

So the code contains no password and no host name. The same image works with any database we point it to.

## Start order and restarts

`depends_on: db` makes Compose start `db` before `app`. It only waits until the `db` container has started, not until Postgres accepts connections. If the app fails because the database is not ready yet, `restart: on-failure` starts it again.

## What happens on one request

1. The browser sends `POST /add` with room and group to `localhost:8080`.
2. Docker forwards it to port 8000 in the `app` container.
3. `main.py` calls `storage.add_entry(room=..., group=...)`.
4. `storage.py` connects to `db:5432` and inserts a row into `entries`.
5. Postgres writes it to its files in the volume `db-data`.
6. The app redirects the browser to `/`, which reads all entries again and shows the list.
