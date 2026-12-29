# Recover a Podman site from a named volume

Use a disposable Linux lab with local rootless Podman, Bash, tar and sha256sum. Run from this folder in one shell. Start with unused names shop, blank, copy, bakery and rehearsal. Check ports 8091–8093 are free. Stop if any names, output files or ports are already in use. An existing volume could contain unrelated data.

## Original site

Download the image once if needed.

```bash
podman pull docker.io/library/nginx:alpine
```


```bash
podman --version
podman volume ls
cat index.html
img=docker.io/library/nginx:alpine
podman image inspect "$img" --format '{{.Id}}'
podman volume create bakery
root=/usr/share/nginx/html
podman run -d --name shop -p 127.0.0.1:8091:80 -v bakery:$root "$img"
podman cp index.html shop:$root/index.html
```

Open http://127.0.0.1:8091 and check Saturday pickup and Friday at 4 pm.

```bash
podman inspect shop --format '{{range .Mounts}}{{.Type}} {{.Name}} {{.Destination}}{{end}}'
podman exec shop cat "$root/index.html"
podman exec shop sha256sum "$root/index.html" > original.sha256
cat original.sha256
```

## Test an image-only recovery

```bash
podman save -o image.tar "$img"
ls -lh image.tar
podman load -i image.tar
podman run -d --name blank -p 127.0.0.1:8092:80 "$img"
```

Open http://127.0.0.1:8092 and expect the default welcome page.

```bash
podman ps --format '{{.Names}}  {{.Ports}}'
podman exec blank cat "$root/index.html" | head -n 6
```

## Capture the volume

Stop all writers before export. For a database use its documented backup and recovery process. Keep protected backups off-host alongside trusted checksums and deployment configuration.

```bash
podman stop shop
podman ps -a --format '{{.Names}}  {{.Status}}'
podman volume export bakery -o site.tar
tar -tf site.tar | head
ls -lh image.tar site.tar
sha256sum site.tar > site.sha256
sha256sum -c site.sha256
podman start shop
```

## Restore into an empty volume

Import merges contents. Use a new volume and your own trusted archive. Check the volume name before import.

```bash
podman volume create rehearsal
podman volume import rehearsal site.tar
podman run -d --name copy -p 127.0.0.1:8093:80 -v rehearsal:$root "$img"
podman inspect copy --format '{{range .Mounts}}{{.Name}} {{.Destination}}{{end}}'
podman exec -i copy sha256sum -c - < original.sha256
```

Expect index.html OK. Open http://127.0.0.1:8093 and compare with port 8091. The -i flag forwards standard input to sha256sum.

```bash
podman exec -i blank sha256sum -c - < original.sha256
echo $?
```

Expected failure on purpose. Welcome page should produce a non-zero status. Run interactively without errexit.

```bash
podman exec -i copy sha256sum -c - < original.sha256
echo $?
podman ps --format '{{.Names}}  {{.Ports}}'
```

Expect zero for restored file. This checks one file only.

## Clean up test copies

Run only for resources you created in this lab.

```bash
podman stop blank copy
podman rm blank copy
podman volume ls
podman volume rm rehearsal
podman ps --format '{{.Names}}  {{.Ports}}'
```

Original shop and bakery volume remain. To stop the lab later, run `podman stop shop`. Keep site.tar, site.sha256 and original.sha256 for practice. Do not commit archives.
