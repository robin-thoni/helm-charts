# Moonfire NVR

Helm chart for [Moonfire NVR](https://github.com/scottlamb/moonfire-nvr), a network video recorder for IP cameras.

The chart defaults to the latest upstream release at chart publication time (`v0.7.33`) and the official multi-architecture image `ghcr.io/scottlamb/moonfire-nvr`.

## Configuration and storage

Moonfire requires a TOML config file at `/etc/moonfire-nvr.toml` and an initialized database. The chart always creates a ConfigMap containing this file. Set its contents through the mandatory `config` value:

```yaml
config:
  [[binds]]
  ipv4 = "0.0.0.0:8080"
```

The upstream installation guide includes further configuration examples. Review its security guidance before exposing the web interface.

The chart creates a 100Gi PVC mounted at `/var/lib/moonfire-nvr` by default. This holds the database and recordings. Configure Moonfire's sample file directory paths in the UI to point into that volume, and adjust the claim size and storage class for your installation. For large recording workloads, a dedicated mounted volume or additional PVC may be preferable; use `extraVolumes` and `extraVolumeMounts` for additional sample directories.

An init container runs `moonfire-nvr init` before the recorder starts. Moonfire detects an existing initialized database and leaves it unchanged, so this also works on restarts and upgrades. When persistence is disabled, the chart uses an `emptyDir` shared by the init container and recorder for the lifetime of the Pod.

Both containers mount the node's `/etc/localtime` and `/usr/share/zoneinfo` read-only so Moonfire can use the node's local time zone.
You'll also need to set the `TZ` variable:
```
extraEnv:
  - name: TZ
    value: "Europe/Paris"
```

Moonfire binds its HTTP interface on port 8080. Use the chart's Service, Ingress, or HTTPRoute settings to expose it. The HTTP server itself does not provide HTTPS; terminate TLS at a trusted proxy or gateway.
