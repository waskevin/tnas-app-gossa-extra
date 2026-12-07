# Gossa for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/pldubouilh/gossa
- Image: `pldubouilh/gossa:v1.1.2`
- Container port: 8001
- Persistent data: `./app-data:/shared`
- Security: upstream intentionally leaves authentication and HTTPS to a reverse proxy; keep this service private or place it behind an authenticated proxy. No privileged mode, host network, Docker Socket, or sensitive host mount is used.
- Real NAS evidence: `publish/extra100-gossa-runtime-x86-20261206.json` and `publish/extra100-gossa-runtime-arm64-20261206-r2.json`
- Screenshots: `publish/precheck-screenshots/gossa/x86_64/runtime-20261206.png` and `publish/precheck-screenshots/gossa/aarch64/runtime-20261206-r2.png`
- Submission status: offline_only_not_submitted
- App IDs: `gossa-extra-tnas`, `gossa-extra-tnas-arm64`
- Package version: `1.0.1`
