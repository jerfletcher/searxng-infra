# SearXNG

A metasearch engine that aggregates results from numerous search engines.

## Quick Start

```bash
docker compose up -d
```

## Configuration

The SearXNG entrypoint generates its own `settings.yml` at startup. Set the required environment variables when deploying:

- `SEARXNG_SETTINGS_USE_DEFAULT=true` - Load default engines
- `GRANIAN_WORKERS=2` - Worker count
- `SEARXNG_SERVER_LIMITER_ENABLED=false` - Disable rate limiting
- `SEARXNG_SECRET_KEY` - Generate a strong secret key
- `SEARXNG_BASE_URL` - Set the base URL
