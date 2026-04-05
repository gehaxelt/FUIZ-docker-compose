# Fuiz Self-Hosted

A Docker Compose setup for self-hosting [Fuiz](https://fuiz.org), an open-source live quizzing platform.

This configuration was generated with the help of [Claude](https://claude.ai), based on the [official self-hosted repository](https://gitlab.com/fuiz/self-hosted) by the Fuiz project.

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) with the [Compose plugin](https://docs.docker.com/compose/install/)

## Quick Start

1. Clone this repository and enter the directory.

2. Copy and edit the environment file:
   ```bash
   cp .env.example .env   # if starting fresh
   ```

3. Start all services:
   ```bash
   docker compose up -d
   ```

4. Open `https://localhost` in your browser (accept the self-signed certificate).

To view logs:
```bash
docker compose logs -f
```

To stop:
```bash
docker compose down
```

## Architecture

The stack consists of four services:

| Service | Description |
|---------|-------------|
| **caddy** | Reverse proxy with automatic HTTPS (Let's Encrypt for public domains, self-signed for localhost) |
| **web** | SvelteKit frontend with SQLite storage |
| **game-server** | Rust/actix-web game backend handling real-time quiz sessions via WebSocket |
| **corkboard** | Image storage server with filesystem-backed storage and in-memory cache |

Caddy routes incoming requests:

| Path | Destination |
|------|-------------|
| `/api/*` | game-server (port 8080) |
| `/corkboard/*` | corkboard (port 5040) |
| everything else | web (port 3000) |

## Configuration

All configuration is done through the `.env` file.

### Domain

| Variable | Description | Default |
|----------|-------------|---------|
| `FUIZ_DOMAIN` | Your domain or `localhost` for local development. When set to a public domain, Caddy automatically provisions HTTPS certificates via Let's Encrypt. | `localhost` |
| `FUIZ_PORT` | HTTP port | `80` |
| `FUIZ_TLS_PORT` | HTTPS port | `443` |

### Frontend URLs

These variables tell the frontend where to reach the backend services. Replace `localhost` with your domain for production.

| Variable | Description | Default |
|----------|-------------|---------|
| `ORIGIN` | The full origin URL of the frontend | `https://localhost` |
| `PUBLIC_DISPLAY_PLAY_URL` | Domain shown to players for joining quizzes | `localhost` |
| `PUBLIC_PLAY_URL` | Full URL for the play page | `https://localhost` |
| `PUBLIC_BACKEND_URL` | URL for the game server API | `https://localhost/api` |
| `PUBLIC_WS_URL` | WebSocket URL for real-time game communication | `wss://localhost/api` |
| `PUBLIC_CORKBOARD_URL` | URL for the image storage service | `https://localhost/corkboard` |

### CORS

| Variable | Description | Default |
|----------|-------------|---------|
| `FUIZ_ALLOWED_ORIGINS` | JSON array of allowed origins for the game server | `["https://localhost"]` |
| `CORKBOARD_ALLOWED_ORIGINS` | JSON array of allowed origins for the corkboard service | `["https://localhost"]` |

### AI (optional)

Fuiz can use an AI model to automatically derive tags for library quizzes. This is disabled by default. Any OpenAI-compatible API works (OpenAI, Ollama, OpenRouter, LiteLLM, etc.).

| Variable | Description | Example |
|----------|-------------|---------|
| `OPENAI_BASE_URL` | API base URL | `http://localhost:11434/v1` (Ollama) |
| `OPENAI_API_KEY` | API key (not needed for Ollama) | |
| `AI_MODEL` | Model name to use | `gpt-4o-mini` |

Uncomment the corresponding lines in `.env` to enable.

## Deploying to a Public Domain

1. Point your domain's A/AAAA DNS records to your server's IP address.

2. Update every occurrence of `localhost` in `.env` with your domain:
   ```
   FUIZ_DOMAIN=fuiz.example.com
   ORIGIN=https://fuiz.example.com
   PUBLIC_DISPLAY_PLAY_URL=fuiz.example.com
   PUBLIC_PLAY_URL=https://fuiz.example.com
   PUBLIC_BACKEND_URL=https://fuiz.example.com/api
   PUBLIC_WS_URL=wss://fuiz.example.com/api
   PUBLIC_CORKBOARD_URL=https://fuiz.example.com/corkboard
   FUIZ_ALLOWED_ORIGINS=["https://fuiz.example.com"]
   CORKBOARD_ALLOWED_ORIGINS=["https://fuiz.example.com"]
   ```

3. Restart the services:
   ```bash
   docker compose up -d
   ```

Caddy will automatically obtain and renew TLS certificates from Let's Encrypt.

## Updating

Pull the latest images and restart:

```bash
docker compose pull
docker compose up -d
```

## Data and Backups

Persistent data is stored in Docker volumes:

| Volume | Contents |
|--------|----------|
| `web-data` | SQLite database, KV store, uploaded media |
| `corkboard-data` | Images stored by the corkboard service |
| `caddy-data` | TLS certificates |
| `caddy-config` | Caddy configuration state |

Back up with `docker compose cp` or by backing up the volume directories directly.

## License

Fuiz is licensed under [GNU AGPLv3](https://www.gnu.org/licenses/agpl-3.0.html). See the [original project](https://gitlab.com/fuiz) for details.
