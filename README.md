# rebuildv

Builds a patched `v2fly/v2ray-core` linux/amd64 binary and publishes it as `server.zip` on the `latest` release.

The workflow removes the startup version banner printed by `v2ray run`, removes the default startup log line, and packages:

- `server`
- `geoip.dat`
- `geosite.dat`

Run the `Build & Release (latest) v2ray linux amd64` workflow manually from GitHub Actions to refresh the release asset.
