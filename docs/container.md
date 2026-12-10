# Container

This page explains why our Room Booking app runs in a Docker container and why our `Dockerfile` is built the way it is. The commands themselves are in the `Dockerfile`; here we explain the reasons behind them.

## Why does the app run in a container at all?

Without a container, everyone who wants to run the app has to install the right Python version, create a virtual environment and install the dependencies by hand. On different laptops (Windows, Mac, Linux) this often goes wrong in different ways, and then the app works for one person but not for another.

A container packs the app together with everything it needs: the Python version, the libraries and our code. The result is an image that runs the same way on every computer that has Docker. Anyone can start the app with one command, and we can share the image through Docker Hub. It is also the first step towards stage 2, where the app runs next to a database, started together with Docker Compose.

## Which base image, and why that one?

We use `python:3.12-slim`.

- **Official Python image:** it is maintained by the Docker and Python communities and gets security updates, so we can trust it.
- **Python 3.12:** our app needs Python 3.10 or newer, and 3.12 is a current, stable version.
- **Pinned version, not `latest`:** if we wrote `python:latest`, the image could change without us noticing, and a build that works today might break tomorrow. With a fixed version, every team member builds the same image.
- **`slim`:** this variant leaves out tools that our app does not need. The image is smaller, so it downloads faster and contains fewer things that could have security problems.

## What does each step in the Dockerfile achieve?

**`FROM python:3.12-slim`** chooses the starting point: a small Linux system with Python 3.12 already installed. Everything else is built on top of it.

**`WORKDIR /app`** creates a folder `/app` inside the image and makes it the current folder. All following commands run there, so our files have one clear place and do not mix with system files.

**`COPY requirements.txt .`** copies only the list of dependencies into the image, not the whole app yet. The reason is the next step.

**`RUN pip install --no-cache-dir -r requirements.txt`** installs FastAPI, Uvicorn and the other libraries. Docker saves the result of each step as a layer and reuses it if nothing changed. Because we copy `requirements.txt` first and our code later, changing the code does not install all dependencies again. Builds are much faster. `--no-cache-dir` stops pip from keeping its download cache, which would only make the image bigger.

**`COPY app/ ./app/`** copies our code (the `app` folder with `main.py`, `storage.py`, the templates and the stylesheet) into the image. It comes after the dependencies because the code changes most often.

**`EXPOSE 8000`** documents that the app inside the container listens on port 8000. It does not open the port by itself; that happens when we start the container with `-p 8080:8000`, which connects port 8080 on our laptop to port 8000 in the container.

**`CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`** is the command that runs when the container starts: Uvicorn starts our FastAPI app. `--host 0.0.0.0` is important. Without it, Uvicorn only listens on `localhost` inside the container, and the browser on our laptop cannot reach the page. With `0.0.0.0`, it accepts connections from outside the container.
