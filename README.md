# Docker 101 — varCodeFather

Practical Docker tutorials, from first container to a working local development setup.

| Tutorial | Video | Demo files |
| --- | --- | --- |
| 01 — First containers, nginx, storage, Dockerfile and Compose | [Watch — 21 minutes](https://www.youtube.com/watch?v=g_j--TxlTlI) | [Walkthrough and files](01-first-containers/) |
| 02 — Compose: app, database, backup and restore | Video in production | [Walkthrough and files](02-compose-app-database/) |
| 03 — Smaller images and build caching | Video in production | [Walkthrough and files](03-smaller-faster-builds/) |
| 04 — Container state, ports, mounts and settings | Video in production | [Walkthrough and files](04-debug-containers/) |
| 05 — Build and check an image in GitHub Actions | Video in production | [Walkthrough and files](05-ci-image-build/) |
| 06 — Run Docker Compose on Podman | [Watch — 3:25](https://youtu.be/9_z4y8O7lg4) | [Walkthrough and files](06-podman-compose/) |

## Follow along

Install Git, Docker and Neovim, then clone this repository:

```bash
git clone https://github.com/varcodefather/docker101.git
cd docker101/01-first-containers/docker101
```

Read the [tutorial walkthrough](01-first-containers/README.md) before running commands. It includes installation pointers, expected results, exercises and cleanup. Files are references for the walkthrough; follow its edits in order to match the video.

Tested in a local Arch development VM. No AWS account needed. Browser addresses point to the machine running Docker. Keep the working directory named `docker101` so Compose project and cleanup names match the video.

Each tutorial gets its own numbered folder. New folders appear after their demos are tested.

[YouTube — @varCodeFather](https://www.youtube.com/@varCodeFather)

- [Podman Quadlet](07-podman-quadlet/) — run rootless nginx with systemd and test automatic recovery.

- [Docker contexts](08-docker-contexts/) — find a missing web server and diagnose a broken Docker connection.

- [Podman bind mounts](09-podman-permissions/) — fix rootless permissions and test read-only mounts.

- [Podman pods and localhost](10-podman-pods/) — reproduce a port collision and run two NGINX servers in one pod.

- [Podman volume backup and restore](11-podman-backup/) — restore a bakery site and verify its contents.

- [Run Kubernetes YAML locally with Podman](12-podman-play/) — change a local Pod and troubleshoot an occupied host port.
