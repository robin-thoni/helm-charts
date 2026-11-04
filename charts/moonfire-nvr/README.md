# Moonfire NVR

Helm chart for [Moonfire NVR](https://github.com/scottlamb/moonfire-nvr), a network video recorder for IP cameras.

The chart defaults to the latest upstream release at chart publication time (`v0.7.33`) and the official multi-architecture image `ghcr.io/scottlamb/moonfire-nvr`.

## Configuration and storage

Moonfire requires a TOML config file at `/etc/moonfire-nvr.toml` and an initialized database. The chart always creates a ConfigMap containing this file. Set its contents through the mandatory `config` value:

```yaml
config: |
  [[binds]]
  ipv4 = "0.0.0.0:8080"
```

The upstream installation guide includes further configuration examples. Review its security guidance before exposing the web interface.

The chart stores the SQLite database on a 10Gi PVC mounted at `/var/lib/moonfire-nvr/db` and recording media on a separate 100Gi PVC mounted at `/var/lib/moonfire-nvr/media`. Configure Moonfire's sample file directory as `/var/lib/moonfire-nvr/media`. Adjust each claim's size and storage class under `persistence.database` and `persistence.media`. Both claims use Helm's `keep` resource policy by default, so Helm leaves them in place when the release is uninstalled. Set `persistence.retain: false` to let Helm delete chart-managed claims on uninstall.

An init container runs `moonfire-nvr init` before the recorder starts. Moonfire detects an existing initialized database and leaves it unchanged, so this also works on restarts and upgrades. When persistence is disabled, the chart uses an `emptyDir` shared by the init container and recorder for the lifetime of the Pod.

Both containers mount the node's `/etc/localtime` and `/usr/share/zoneinfo` read-only so Moonfire can use the node's local time zone.
You'll also need to set the `TZ` variable:
```
extraEnv:
  - name: TZ
    value: "Europe/Paris"
```

Moonfire binds its HTTP interface on port 8080. Use the chart's Service, Ingress, or HTTPRoute settings to expose it. The HTTP server itself does not provide HTTPS; terminate TLS at a trusted proxy or gateway.

## Run interactive configuration

Moonfire's `config` command updates the database interactively. Stop the recorder first so it does not hold the database open, then start a temporary Pod with the same database and media PVCs:

```sh
NAMESPACE=default
RELEASE=moonfire
APP="$RELEASE-moonfire-nvr" # If the release name contains "moonfire-nvr", APP is just RELEASE.
IMAGE=ghcr.io/scottlamb/moonfire-nvr:v0.7.33

kubectl scale statefulset "$APP" -n "$NAMESPACE" --replicas=0

kubectl apply -n "$NAMESPACE" -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: moonfire-config
spec:
  restartPolicy: Never
  containers:
    - name: moonfire-config
      image: $IMAGE
      command: ["moonfire-nvr", "config"]
      stdin: true
      tty: true
      volumeMounts:
        - name: database
          mountPath: /var/lib/moonfire-nvr/db
        - name: media
          mountPath: /var/lib/moonfire-nvr/media
        - name: config
          mountPath: /etc/moonfire-nvr.toml
          subPath: moonfire-nvr.toml
          readOnly: true
        - name: localtime
          mountPath: /etc/localtime
          readOnly: true
        - name: zoneinfo
          mountPath: /usr/share/zoneinfo
          readOnly: true
  volumes:
    - name: database
      persistentVolumeClaim:
        claimName: ${APP}-database
    - name: media
      persistentVolumeClaim:
        claimName: ${APP}-media
    - name: config
      configMap:
        name: ${APP}-config
        items:
          - key: moonfire-nvr.toml
            path: moonfire-nvr.toml
    - name: localtime
      hostPath:
        path: /etc/localtime
        type: File
    - name: zoneinfo
      hostPath:
        path: /usr/share/zoneinfo
        type: Directory
EOF

kubectl attach -it moonfire-config -n "$NAMESPACE"
kubectl delete pod moonfire-config -n "$NAMESPACE"
kubectl scale statefulset "$APP" -n "$NAMESPACE" --replicas=1
```

Set `NAMESPACE` and `RELEASE` to your Helm release. If you use `fullnameOverride`, existing PVCs, or a non-default image tag, update the corresponding names and image above. After the interactive command exits, delete the temporary Pod and scale the StatefulSet back to one replica.
