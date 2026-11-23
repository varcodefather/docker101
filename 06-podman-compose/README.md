# Run Docker Compose on Podman

[Watch the tutorial](https://youtu.be/9_z4y8O7lg4).

Run the same notes app with Docker and rootless Podman on Linux. Check which Compose provider Podman uses, then confirm a note survives replacing the Podman containers.

## Check the tools

```bash
podman --version
podman compose version
podman info --format '{{.Host.Security.Rootless}}'
docker compose version
```

The last Podman command should show `true` for a rootless setup. This walkthrough used the Docker Compose executable as Podman's external provider. If `podman compose version` cannot find a provider, follow the [Compose setup guide](https://podman-desktop.io/docs/compose/setting-up-compose).

## Start with Docker

```bash
git clone https://github.com/varcodefather/docker101.git
cd docker101/02-compose-app-database
cp .env.example .env
APP_PORT=18103 docker --context default compose -p notesdesk-docker up -d --build
```

Use a fresh clone for this lab. The example password is for the local database only. If you run Docker under a different local context, use that context in each Docker command.

Open [localhost:18103](http://127.0.0.1:18103) and save a note. Reload the page to check it persisted. Stop the Docker project and list its volume.

```bash
docker --context default compose -p notesdesk-docker down
docker --context default volume ls --filter name=notesdesk-docker
```

## Run the same project on Podman

```bash
APP_PORT=18104 podman compose -p notesdesk-podman up -d --build
podman ps --filter label=com.docker.compose.project=notesdesk-podman
podman volume ls --filter name=notesdesk-podman
```

Open [localhost:18104](http://127.0.0.1:18104). The list starts empty. The Docker note is still stored in Docker's volume. Save a new note under Podman, then replace the containers.

```bash
podman compose -p notesdesk-podman down
APP_PORT=18104 podman compose -p notesdesk-podman up -d
```

Reload the page. Your new note should still be there. To move real data between engines, export and restore it. The [Compose walkthrough](../02-compose-app-database/#export-a-database-native-backup) shows the PostgreSQL backup commands.

## Clean up

These commands delete both lab projects' database volumes and notes.

```bash
podman compose -p notesdesk-podman down --volumes
docker --context default compose -p notesdesk-docker down --volumes
```
