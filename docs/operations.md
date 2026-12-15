# Operations

How to start, check, stop and reset our Room Booking stack. The stack has two services, defined in `compose.yaml`:

- `app`: our FastAPI app, built from our `Dockerfile` (image `0rohan/team-12:stage-2`)
- `db`: a PostgreSQL 17 database (image `postgres:17-alpine`)

All commands run in the top folder of the repository.

## Start the stack from a fresh clone

```bash
git clone https://github.com/mudt-cm104-2026-winter/team-12 team-12-fresh
cd team-12-fresh
cp .env.example .env
docker compose up -d
```

Then open http://localhost:8080.

`cp .env.example .env` creates the local file with the database user, password and database name. Compose reads `.env` automatically and puts the values into `compose.yaml`. The `.env` file is never committed, because it holds the password.

We clone into a new folder on purpose. Compose names the project, and with it the volume, after the folder. In a folder with an old name, the stack would pick up the old volume with its old data and old password. This is also why `compose.yaml` has no `name:` line.

## Check that it runs

| Command | What it shows |
|---|---|
| `docker compose ps` | the running services and their ports |
| `docker compose ps -a` | also stopped services (a stopped service only shows with `-a`) |
| `docker compose logs app` | what the app prints, for example database errors |
| `docker compose logs -f app` | the same, live; stop with `Ctrl+C` |
| `docker compose logs db` | what Postgres prints |
| `docker compose exec db psql -U things -d things` | open the database itself; `SELECT * FROM entries;` lists the bookings, `\q` leaves |

## Stop and start again

```bash
docker compose down
docker compose up -d
```

`down` stops and removes the containers, but **not** the volume `db-data`. The bookings are still there after `up -d`.

## Stop one service

```bash
docker compose stop db
```

What we see: the page in the browser shows an error, because the app cannot reach the database. `docker compose ps` no longer lists `db`, `docker compose ps -a` lists it as `exited`. `docker compose logs app` shows a connection error to `db:5432`. The app itself keeps running.

```bash
docker compose start db
```

After a few seconds the page works again, and the bookings are still there, because they are in the volume, not in the container.

## Run the image from Docker Hub

Instead of the image built on this laptop, we can use the one on Docker Hub:

```bash
docker compose down
docker image rm 0rohan/team-12:stage-2
docker compose pull app
docker compose up -d --no-build
```

`--no-build` stops Compose from building the image again from the `Dockerfile`. The page answers, and the bookings are still there, because the volume was not removed.

## After a code change

```bash
docker compose up -d --build
```

`--build` builds a new image, and Compose replaces the old `app` container with a new one. Without it, the old container keeps running and we see the old page.

## Publish a new image

Only from the final state of `main`:

```bash
git switch main
git pull
docker compose build
docker push 0rohan/team-12:stage-2
```

On a Mac with Apple Silicon, build with `docker build --platform linux/amd64 -t 0rohan/team-12:stage-2 .` instead, so the image also runs on other laptops.

## Reset everything

```bash
docker compose down -v
```

`-v` also removes the volume `db-data`. All bookings are gone, and Postgres sets up the user and password from `.env` again at the next start. We use it after practising, so the real run starts empty.

## Common problems

| Problem | Reason and fix |
|---|---|
| `password authentication failed` | Postgres sets the password only when its volume is empty. The volume is old. Clone into a new folder, or `docker compose down -v`. |
| Page does not load right after `up -d` | Postgres needs a few seconds to start. `depends_on` only waits for the `db` container to start, not for Postgres to be ready. `restart: on-failure` restarts the app if it crashes. Wait and reload. |
| Bookings gone after `down` and `up` | Someone used `down -v`, or the volume path is wrong. Postgres keeps its data in `/var/lib/postgresql/data`. |
| `exec format error` | The image was built on a Mac with Apple Silicon. Build again with `--platform linux/amd64` and push. |
| `port is already allocated` | Something else uses port 8080, for example an old `docker run` container. `docker ps`, then `docker stop <name>`. |
