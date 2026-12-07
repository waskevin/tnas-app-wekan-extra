# WeKan for TerraMaster TOS

Offline-prepared dual-architecture materials for `linux/amd64` and `linux/arm64`.

- Upstream: https://github.com/wekan/wekan
- Image: `wekanteam/wekan:v13.39`
- Container port: 8080
- Persistent data: `./app-data:/data`
- Topology: this bundle uses the published image's documented bundled FerretDB v1/SQLite mode; the default upstream production Compose remains multi-service and must not be flattened without this explicit mode.
- Security: no privileged mode, host network, Docker Socket, or sensitive host-directory mount is used. Change `ROOT_URL` to the actual NAS URL before using invitation or password-reset links.
- Real NAS evidence: `publish/extra100-wekan-runtime-20261203c.json`
- Submission status: offline_only_not_submitted
- App IDs: `wekan-extra-tnas`, `wekan-extra-tnas-arm64`
- Package version: `1.0.1`
