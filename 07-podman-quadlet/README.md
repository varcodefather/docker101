# Podman Quadlet companion

Offline example for a rootless nginx container managed by user systemd.

`nginx.container` maps host loopback port 8080 to nginx port 80, restarts service after failure, and requests startup through `default.target`. Quadlet generates `nginx.service` from this filename.

## Check and run

Use a disposable Linux lab with systemd, Podman and cgroups v2. Stop if nginx.service, systemd-nginx, port 8080 or the destination file is already in use. Run from this directory. The first LoadState check should show not-found on a clean machine. The inactive check before startup returns a nonzero exit code as expected.

```sh
podman info --format '{{.Host.Security.Rootless}} {{.Host.CgroupsVersion}}'
ss -ltn 'sport = :8080'
podman pull docker.io/library/nginx:alpine
mkdir -p ~/.config/containers/systemd
cp -n nginx.container ~/.config/containers/systemd/
systemctl --user show nginx.service -p LoadState
systemctl --user daemon-reload
systemctl --user show nginx.service -p FragmentPath
systemctl --user is-active nginx.service
systemctl --user start nginx.service
systemctl --user status nginx.service --no-pager
podman ps --format '{{.Names}}  {{.Ports}}'
curl http://127.0.0.1:8080
```

Rootless user services start during normal login session. For service startup at system boot without user login, optionally enable lingering. This is an account-wide change. Check current setting first; enabling linger persists user services and resources across logout:

```sh
loginctl show-user "$USER" -p Linger
# Optional, only for boot without login
# loginctl enable-linger "$USER"
# Undo only if you changed it from no
# loginctl disable-linger "$USER"
```

Optional restart test: only in disposable lab, because it deliberately kills demo container. Start service first, then check restart count and logs:

```sh
podman kill systemd-nginx
podman ps --filter name=systemd-nginx --format '{{.ID}}  {{.Names}}'
systemctl --user show nginx.service -p NRestarts
journalctl --user -u nginx.service -n 6 --no-pager
```

Stop and remove Quadlet file. These commands mirror episode cleanup; they do not remove pulled image:

```sh
systemctl --user stop nginx.service
rm ~/.config/containers/systemd/nginx.container
systemctl --user daemon-reload
systemctl --user show nginx.service -p LoadState
```

Podman may need network access to pull `docker.io/library/nginx:alpine`; pull image before going offline. Quadlet rootless search path and `[Install]` behavior documented in [podman-systemd.unit](https://docs.podman.io/en/latest/markdown/podman-systemd.unit.5.html). PublishPort syntax documented there too.
