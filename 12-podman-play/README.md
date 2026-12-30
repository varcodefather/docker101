# Run Kubernetes YAML locally with Podman

Start a trail status page, change it from **Open** to **Closed**, then diagnose a second Pod that wants the same host port. No Kubernetes cluster needed.

## Check your lab

Use a clean Linux lab with rootless Podman 6.1, a browser and access to Docker Hub. Open a terminal in the folder containing the three YAML files. Run each block separately. Two failures are intentional.

```bash
podman --version
podman info --format '{{.Host.Security.Rootless}}'
podman pod ps
podman ps -a
ss -ltn 'sport = :8096'
```

Expect `true` and no listener on port 8096. Stop if either Pod name (`trail` or `trail-check`) or any associated container name is already in use. Replacement and cleanup target resources by name.

## Open the trail

```bash
podman kube play web.yaml
podman pod ps
```

Visit [http://127.0.0.1:8096/](http://127.0.0.1:8096/) on the same Linux machine. Expect **Open**. Podman forwards host loopback port 8096 to port 80 in the Pod. The `web` container writes `TRAIL_STATUS` into the page when it starts.

## Change the status

Try the same command again while `trail` is running.

```bash
podman kube play web.yaml
```

Expect a name conflict. Podman creates local resources from supported Kubernetes YAML. No Kubernetes controller watches the file or reconciles later edits.

```bash
podman kube play --replace update.yaml
```

Refresh the page. Expect **Closed**. Both files name the Pod `trail`, so replacement removes the existing Pod before creating its successor. Expect a brief interruption. If creation fails, the old Pod may already be gone.

## Find the port conflict

```bash
podman kube play broken.yaml
```

This Pod has a different name, `trail-check`, but it wants the same host address and port. Look for a bind or port-in-use error. Refresh the original page to confirm it still says **Closed**.

```bash
ss -ltn 'sport = :8096'
podman pod ps
podman ps -a --pod
```

A failed start can leave a Pod or stopped containers behind. Remove only the attempted second deployment.

```bash
podman kube down broken.yaml
podman pod ps
```

If Podman already cleaned up the failed attempt, you may see a missing-resource message. Verify `trail-check` is absent and `trail` is still running.

## Restore and clean up

```bash
podman kube play --replace web.yaml
```

Refresh the page and check for **Open** again. With the supplied restart policy, try stopping the application container. Check its state, start it again and refresh the page.

```bash
podman stop trail-web
podman ps -a --filter name=trail-web --format '{{.Names}}  {{.Status}}'
podman pod ps
podman start trail-web
podman exec trail-web printenv TRAIL_STATUS
```

Expect Exited before restarting, then Open after startup. This lab runs locally without a Deployment controller. Then remove the lab Pod.

```bash
podman kube down web.yaml
podman pod ps
podman ps -a --pod
ss -ltn 'sport = :8096'
```

Both lab Pods should be gone and port 8096 free. If you stopped early, use `podman kube down broken.yaml` for `trail-check` and `podman kube down web.yaml` for `trail`, only for Pods you created. The nginx image stays cached.

[Podman kube play and supported fields](https://docs.podman.io/en/latest/markdown/podman-kube-play.1.html) · [Podman kube down](https://docs.podman.io/en/latest/markdown/podman-kube-down.1.html)
