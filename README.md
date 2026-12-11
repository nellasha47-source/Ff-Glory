# ARIYAN GLORY PRO runner — extracted research package

This package contains the decoded Python runner payload supplied as `ARIYAN_BOOT_PY`.

## Important limitations

- This is the runner backend, not the original Android app or its missing Vercel/Firebase control panel.
- The APK's encrypted A9X archive payloads, app-specific keys, and complete bot payload archives are not included here.
- Therefore this package can start the runner API, but it cannot recreate the full one-tap app workflow or recover the user's bot files by itself.
- The source exposes endpoints that install packages and execute uploaded Python payloads. Run it only on infrastructure you control, keep it behind HTTPS, set a strong `RAILWAY_RUNNER_SHARED_SECRET`, and do not publish the secret.
- `runner.py` is a minimally hardened copy that refuses all protected requests if the shared secret is unset. `runner-original-extracted.py` is the exact decoded payload for comparison; do not deploy that copy as-is because it accepts any sufficiently long bearer token when the secret is unset.

## Run locally with Docker

1. Install Docker.
2. Copy `.env.example` to `.env` and replace the placeholder with a long random secret.
3. Build: `docker build -t ariyan-runner .`
4. Run (persistent workspace):

   `docker run -d --name ariyan-runner --restart unless-stopped --env-file .env -p 8080:8080 -v ariyan-data:/data ariyan-runner`

5. Health check: open `http://localhost:8080/health`.

Protected endpoints require this header:

   `Authorization: Bearer YOUR_RAILWAY_RUNNER_SHARED_SECRET`

## Deploy elsewhere

Use any Docker host that allows a persistent volume and inbound HTTP service. Set `PORT` to the platform-provided port and set `RAILWAY_RUNNER_SHARED_SECRET` as a secret environment variable. Free tiers may sleep, restrict long-running processes, or remove persistent storage; do not assume 24/7 availability.

## Extracted functionality

- Flask health endpoints: `/`, `/health`, `/healthcheck`
- Setup: `/setup`, `/setup/status`
- Python sessions: `/session/start`, `/session/logs`, `/session/stdin`, `/session/stop`, `/session/route`
- Device tunnel relay: `/tunnel/poll`, `/tunnel/io`
- Workspace cleanup: `/session/delete-accounts`
- Persistent workspace selection uses `/data/runner/workspace` when `/data` is mounted.

## Environment variables from the Railway screenshots

The original image used `APP_PORT=8080`, `PORT=7681`, `TZ=Asia/Dhaka`, `PIP_NO_CACHE_DIR=1`, `PYTHONUNBUFFERED=1`, `RAILWAY_HEALTHCHECK_TIMEOUT=600`, `WEB_USER=admin`, `WEB_PASSWORD`, `ARIYAN_SERVER_IMAGE`, and `ARIYAN_BOOT_PY`.

This extracted Flask runner itself does not use `WEB_USER` or `WEB_PASSWORD` for its API authentication; it uses `RAILWAY_RUNNER_SHARED_SECRET`. The web terminal/UI and original app orchestration are separate/missing pieces. `APP_PORT` and the image variable were consumed by the app's deployment/orchestration layer, not needed by this Dockerfile.
