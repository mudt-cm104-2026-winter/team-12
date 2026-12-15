# Room Booking

## What this is

Room Booking is a web application designed to help students and teams manage room reservations and avoid double bookings.

## How to run it

### With Docker

You need Docker (Docker Desktop on Windows and Mac). The app and its PostgreSQL database start together with Docker Compose:

```bash
cp .env.example .env
docker compose up -d
```

Then open http://localhost:8080. Stop it with `docker compose down`; the bookings are kept in the volume `db-data` and are still there after the next `docker compose up -d`.

Our image is on Docker Hub as **`0rohan/team-12:stage-2`**. To use it instead of building on your laptop:

```bash
docker compose pull app
docker compose up -d --no-build
```

Or build it yourself: `docker build -t things:dev .`

`.env` holds the database settings and is never committed. `.env.example`, with example values, is committed. Configure in `.env`:

- `POSTGRES_USER`: PostgreSQL username.
- `POSTGRES_PASSWORD`: PostgreSQL password.
- `POSTGRES_DB`: PostgreSQL database name.

More commands: [docs/operations.md](docs/operations.md). How the parts fit together: [docs/architecture.md](docs/architecture.md). Why the `Dockerfile` looks like it does: [docs/container.md](docs/container.md).

### Without Docker

You need Python 3.10 or newer, and a running PostgreSQL database.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export DATABASE_URL=postgresql://<user>:<password>@localhost:5432/<database>   # Windows: set DATABASE_URL=...
uvicorn app.main:app --reload
```

Then open http://127.0.0.1:8000 in your browser. Stop it with `Ctrl+C`.

## Team

<!-- One row per person: GitHub username and what you mainly take care of.
No real names: this repository is public. -->

| GitHub | Role |
|---|---|
| teolfen | Reviewing (Seat 1) |
| 36rohan | Issues and Project Board (Seat 2) |
| antipacekelvin |Branch Protection and PR Template (Seat 3) |


## How we work

- We create a separate branch for each issue.
- Each pull request is linked to its related issue.
- Every pull request requires approval from another team member.
- Reviewers leave comments on specific lines when reviewing changes.
- The author merges the pull request after approval.
- We update CHANGELOG.md to document project changes.

## Sources

- 2026-11-25: CM104 Assessment 1 instructions and Expert Sheet A, used for understanding the project requirements and review process.

## Use of AI

- 2026-12-15: 36rohan, ChatGPT, used for environment variable configuration, creating `.env.example`, and documenting the setup in README.md, checked against the team's compose.yaml in PR #41.
- 2026-11-25: ChatGPT, used for drafting the pull request review guide and room booking requirements, checked by reading the documentation and reviewing the changes on GitHub.
- 2026-11-25: ChatGPT, used for drafting README sections and providing GitHub workflow guidance, checked against the assignment instructions and GitHub preview.
- 2026-11-26: ChatGPT, used to assist with implementing the booking deletion feature and updating project documentation. The feature was verified locally by adding and deleting room bookings.
- 2026-12-10: teolfen, ChatGPT, used for drafting Stage 2 issues and organizing tasks, checked against the assessment instructions and GitHub.
- 2026-12-10: teolfen, ChatGPT, used for creating the Dockerfile, checked by successfully building the image, running the container and opening localhost:8080.
- 2026-12-15: teolfen, ChatGPT, used to assist with Docker Compose configuration, PostgreSQL integration and persistent storage testing. Verified locally by creating a room booking, restarting and recreating containers, and confirming that the booking remained available.
- 2026-12-15: antipacekelvin, Claude, used for drafting docs/operations.md, docs/architecture.md and the "How to run it" section in README.md, checked by comparing every command and name with our compose.yaml, Dockerfile and app/storage.py.
