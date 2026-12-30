# Bandit Games Tic-Tac-Toe Backend

A FastAPI service for starting Tic-Tac-Toe games, submitting moves and retrieving game state.

## Overview

The backend contains game rules, a game service and HTTP routes. It also includes messaging and data collection components for integration with the wider Bandit Games platform.

## Technology stack

- Python 3.11 in the Docker image
- FastAPI, Pydantic and Uvicorn
- PostgreSQL integration
- RabbitMQ integration
- Docker and Docker Compose
- pytest

## Key features

- Start a game with a player mark and CPU-play options
- Submit a move and retrieve the current board
- Check legal moves, wins and ties
- Handle game-start messages
- Collect and export game data

## Architecture

The API routes call game and domain logic. The core module contains board rules, while data modules handle persistence and dataset workflows. RabbitMQ consumers support integration with other services.

## Local setup

Create a Python virtual environment from the repository root

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install uvicorn pika
```

On Windows, activate the environment using `.venv\Scripts\activate`.

Review the service configuration and provide the database and messaging settings for your environment. Keep credentials outside version control.

## Run

```bash
python -m uvicorn backend.tictactoe_api:app --host 0.0.0.0 --port 8000
```

The Dockerfile builds the API image. Compose configurations under `docker/` include supporting services and platform integrations. Review their environment settings and network dependencies before starting them.

## API

| Endpoint | Purpose |
| --- | --- |
| `POST /start` | Start a game |
| `GET /state/{game_id}` | Retrieve game state |
| `POST /move` | Submit a move |

FastAPI exposes interactive API documentation at `/docs` when the service is running.

## Testing

```bash
python -m pytest backend/tests
```

Tests cover game rules, domain objects, service behavior and API routes.

## Project structure

```text
backend/
  api/       Routes, schemas and application setup
  core/      Tic-Tac-Toe rules
  domain/    Domain objects
  services/  Game service
  data/      Persistence and dataset utilities
  rabbitMQ/  Messaging integration
  tests/     Automated tests
docker/      Compose configurations
```
