# Podman pods • Whose localhost is it?

Run two nginx servers and an Alpine client in one pod. Find out why the client can reach both servers on localhost while only one is published to your laptop.

## Before you start

Use rootless Podman on Linux with default networking, Bash, curl, grep and access to Docker Hub. Open an interactive shell in the folder containing [second.conf](second.conf). Run the blocks in order, one at a time. Several checks fail on purpose.

Check `podman ps -a` and `podman pod ps` first. Stop if you already have containers named `solo`, `front`, `probe` or `second`, or a pod named `cafe`. Host TCP port 8181 must be free.

```bash
podman --version
podman info --format '{{.Host.Security.Rootless}}'
web=docker.io/library/nginx:alpine
client=docker.io/library/alpine:latest
```

Expect `true` for rootless mode. Keep this shell open so both image variables stay set.

## Compare two standalone containers

```bash
podman run -d --name solo "$web"
```

Give nginx a moment to start.

```bash
podman exec solo wget -qO- http://127.0.0.1 | grep title
podman run --rm "$client" wget -O- http://127.0.0.1
podman exec solo readlink /proc/self/ns/net
podman run --rm "$client" readlink /proc/self/ns/net
```

The first request returns `<title>Welcome to nginx!</title>`. The Alpine client gets a connection refusal. Each container has its own loopback interface. Compare the two `net:[…]` values. The numbers should differ.

## Put both containers in one pod

```bash
podman rm -f solo
podman pod create --name cafe -p 127.0.0.1:8181:80
podman pod ps
podman run -d --pod cafe --name front "$web"
podman run -d --pod cafe --init --name probe "$client" sleep 3600
podman ps --pod --format '{{.Names}}  {{.PodName}}  {{.Status}}'
```

The host forwards `127.0.0.1:8181` to port 80 in `cafe`. Look for `front` and `probe` in the same pod. An infra container may also appear. The probe stays up for one hour.

```bash
podman exec front readlink /proc/self/ns/net
podman exec probe readlink /proc/self/ns/net
podman exec probe wget -qO- http://127.0.0.1 | grep title
curl -fsS http://127.0.0.1:8181 | grep title
```

This time the namespace IDs match. Both requests return the nginx title. Inside the pod, the client uses port 80. On the host, open [http://127.0.0.1:8181](http://127.0.0.1:8181) to see the same page.

```bash
podman exec probe wget -O- http://127.0.0.1:8181
podman exec probe ls /usr/share/nginx/html
podman exec front ls /usr/share/nginx/html
```

Expect a refusal on port 8181 inside the pod. The forwarding rule listens on the host. The probe also lacks the nginx directory, while `front` lists `index.html`. Sharing the network leaves each container with its own root filesystem.

## Reproduce a port collision

```bash
podman run -d --pod cafe --name second "$web"
```

Wait a few seconds for nginx to finish retrying the bind before checking its status.

```bash
podman ps -a --filter name=second --format '{{.Names}} {{.Status}}'
podman logs second 2>&1 | tail -6
podman exec probe wget -qO- http://127.0.0.1 | grep title
```

Expect `second` to exit with an address-in-use error. Both servers tried to listen on port 80 in the same network namespace. The first still serves the welcome page. If `second` still shows as running, repeat the status and log checks before continuing.

## Move the second listener to port 8080

```bash
podman rm second
cat second.conf
podman create --pod cafe --name second "$web"
podman cp second.conf second:/etc/nginx/conf.d/default.conf
podman start second
```

Creating the container separately lets you replace its default server configuration before nginx starts. The file sets `listen 8080` and returns a short message so you can identify the responder.

```bash
podman exec second nginx -t
podman exec probe wget -qO- http://127.0.0.1:8080
curl -fsS http://127.0.0.1:8181 | grep title
```

Expect a successful configuration test and `Hello from server two` from the probe. Host port 8181 still reaches the original welcome page. There’s no host port mapping for the second server.

## Check what survives

```bash
podman stop front
podman exec probe wget -O- http://127.0.0.1
podman exec probe wget -qO- http://127.0.0.1:8080
```

Port 80 should refuse the connection while port 8080 still returns the second server’s message.

```bash
podman start front
curl -fsS http://127.0.0.1:8181 | grep title
```

If nginx is still starting, repeat the final request. The welcome page should be back.

## Clean up

```bash
podman pod stop cafe
podman pod ps
podman pod rm cafe
podman pod ps
```

Check that `cafe` stops and then disappears. Removing this pod removes its member containers. Images stay cached. If you stopped during the standalone test, remove only the `solo` container you created with `podman rm -f solo`.

## Official references

[Pod creation, shared namespaces and published ports](https://docs.podman.io/en/latest/markdown/podman-pod-create.1.html) · [Copying files into containers](https://docs.podman.io/en/latest/markdown/podman-cp.1.html) · [Removing pods](https://docs.podman.io/en/latest/markdown/podman-pod-rm.1.html)
