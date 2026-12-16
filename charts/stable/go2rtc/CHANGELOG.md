# Changelog

## 0.0.3

- WebUI-editable config: `/config/go2rtc.yaml` is the first `-config` (optional hostPath `persistence.data`); the
  chart's secret config moves to `/etc/go2rtc/go2rtc.yaml`, loaded second so its keys win.

## 0.0.2

- Run `go2rtc` as the command (args alone replaced the image CMD; tini tried to exec `-config`).

## 0.0.1

- go2rtc 1.9.15: ClusterIP API, LoadBalancer WebRTC, secret config, optional read-only HA config mount.
