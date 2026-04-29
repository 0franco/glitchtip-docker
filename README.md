# GlitchTip

Self-hosted GlitchTip via Docker Compose.

## Setup

Copy and fill in the environment variables:

```sh
cp .env.example .env
```

## Run

```sh
docker compose up -d
```

Access at `http://localhost:8000`.

## Reverse proxy

For production, put nginx in front of port 8000. Key config points:

- Forward headers: `Host`, `X-Real-IP`, `X-Forwarded-For`, `X-Forwarded-Proto`
- Set `client_max_body_size 40M`
- Use certbot for SSL (strongly recommended)

See the [official install docs](https://glitchtip.com/documentation/install) for a full nginx config example.

## Optional features

Uncomment the `valkey` service in `docker-compose.yaml` to enable caching/queuing. Other features can be toggled via the env vars in `.env.example`.
