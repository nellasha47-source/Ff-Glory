# ARIYAN GLORY PRO — Runner rev 19 deployment package

This package contains the current extracted Python Runner backend. The user's Render instance is already live at:

`https://ff-glory-dl0c.onrender.com`

The reported health response confirms `ok=true`, `ready=true`, Python 3.12.16, and `rev=19`.

## Endpoints

- `GET /health` — public health/readiness probe.
- `POST /test/python` — authenticated fixed Python self-test; it does not accept arbitrary code.
- `POST /setup` and `GET /setup/status` — authenticated runtime setup/status.
- `POST /session/start` — authenticated app-payload session start.
- `GET /session/logs`, `POST /session/stdin`, `POST /session/stop`, `POST /session/route` — session control.
- `GET /tunnel/poll`, `POST /tunnel/io` — device tunnel relay.
- `POST /session/delete-accounts` — workspace account cleanup.

Protected endpoints require:

`Authorization: Bearer <RAILWAY_RUNNER_SHARED_SECRET>`

## Render environment

Set `RAILWAY_RUNNER_SHARED_SECRET` as a private Environment Variable. Never place it in HTML, browser JavaScript, a public Git repository, or an Android app. Do not use the same secret as any Vercel or Firebase credential.

## Important integration limitation

A healthy Runner is only the execution backend. The APK also contains a separate Vercel Gateway protocol, Firebase-backed configuration, and app-native shield material. The `.A9x` files in the APK are opaque encrypted blobs; the APK's native shield library participates in the app's protected workflow. This package does not contain the app-generated gateway credentials, Firebase project configuration, or a complete set of app-generated session payload keys. Therefore it cannot independently authenticate the original Android app or recreate its complete one-tap workflow.

To complete original-app integration, obtain the app-generated `api/v5.js` and `vercel.json` from the APK's built-in Gateway screen (the app offers a Copy action), and deploy them to a Vercel project. Do not publish or share the generated secrets. The Gateway's Runner URL must point to the Render URL above. If the app-generated gateway export is unavailable, a clean-room replacement would require the protocol specification and credentials; it cannot be guessed from the Runner health response.

## Hosting note

Render Free services may sleep and are not guaranteed 24/7. Continuous bot sessions require an always-on host and persistent storage. Never run payloads you do not trust; the session endpoint executes uploaded app payloads.
