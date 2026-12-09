# PeriodiCool

This chart runs the upstream `ghcr.io/electrichobo/periodicool` image. It
tracks magazine issues, searches configured indexers, sends releases to a
download client, and organizes the library.

The web UI listens on port `8383`. On first visit, create the admin login,
then configure an indexer and download client in Settings.

Persistent paths:

- `/config` for the database and app data
- `/library` for magazine files
- `/downloads` for the completed download folder; mount it at the same path
  the download client uses
- `/import` for an optional drop-in import folder (disabled by default)

The container defaults to UID `99` and GID `100`, matching upstream's
Unraid defaults. Set `config.puid` and `config.pgid` to the IDs that can access
your mounted folders. `config.downloadsDir` should match the container path
used by the `downloads` persistence entry.

Example configuration:

```yaml
config:
  puid: 568
  pgid: 568
  timezone: America/Chicago
  downloadsDir: /downloads
```

The chart uses the upstream `latest` image tag. The initial upstream version
documented for this chart is `0.4.0`.
