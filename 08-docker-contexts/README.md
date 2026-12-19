# Docker contexts: follow along

This Linux lab shows how one Docker CLI can talk to different container engines. A context stores an engine endpoint; `DOCKER_HOST` and `DOCKER_CONTEXT` environment variables can override where a command goes.

## Check your current setup

These commands only inspect Docker client configuration and engine state:

```sh
docker context show
docker context ls
docker context inspect default
```

Look for the `*` in `context ls` and the `Endpoints.docker.Host` value in inspection output. Names and socket paths vary by machine. `default` commonly uses `/var/run/docker.sock`; desktop tools may use sockets under your home directory. You can inspect contexts while their engines are stopped.

Try a context for one command, without changing saved selection:

```sh
docker --context default version
docker --context default ps --filter name=context-web
```

In `version`, check whether a **Server** section appears. A Docker client version alone does not prove it reached an engine. The filtered list helps identify the lab container without exposing unrelated containers.

## Start a disposable web server

Use a local test engine you recognise. Start with a fresh terminal and check for overrides privately. If either variable has a value, use a clean shell before following this lab. Check that port 8080 and the name are free. If the name is taken, stop here and choose a different name throughout.

```sh
printenv DOCKER_HOST DOCKER_CONTEXT
docker --context default ps -a --filter name=context-web
ss -ltn 'sport = :8080'
docker --context default run -d --name context-web \
  -p 127.0.0.1:8080:80 nginx:alpine
```

Continue only if your run succeeded. Open [the test page](http://127.0.0.1:8080/?found-it) and check for `?found-it` in the logs.

```sh
docker --context default logs --tail 4 context-web
```

## Compare terminals safely

A context selection saved with `docker context use` affects later commands using that Docker configuration, potentially in other terminals too. Record your starting selection first:

```sh
docker context show
```

To learn how shell variables override that choice without touching your main shell, start a clean nested shell:

```sh
bash --noprofile --norc
unset DOCKER_CONTEXT
export DOCKER_HOST=unix:///tmp/no-engine.sock
docker context show
docker ps --filter name=context-web
printenv DOCKER_HOST DOCKER_CONTEXT
unset DOCKER_HOST
```

The intentionally nonexistent socket should produce a connection error. `docker context show` may still report the saved context; the command's effective endpoint came from `DOCKER_HOST`. Unsetting it restores normal lookup in this nested shell. To try the other override, set `DOCKER_CONTEXT` to a context name shown by `docker context ls`, then run `docker context show`. Exit nested shell to discard its environment changes:

```sh
exit
```

Inspect environment values privately before sharing terminal output; they can contain internal socket or host details. If values reappear in new terminals, check shell startup files and editor environment settings.

## Compare another engine

If you already have Podman connected, replace `podman-Podman` below with its exact name in `docker context ls`. Skip this step if you only have one engine.

```sh
docker --context podman-Podman ps -a --filter name=context-web
docker --context default ps -a --filter name=context-web
docker --context default images nginx
docker --context podman-Podman images nginx
```

A successful query with no matches means that engine has no matching containers. A connection error means you didn’t get an answer.

## Cleanup

Only remove containers you created for this exercise. Verify the engine and exact name before stopping anything:

```sh
docker --context default ps -a --filter name=context-web
docker --context default stop context-web
docker --context default ps -a --filter name=context-web
docker --context default rm context-web
docker --context default ps -a --filter name=context-web
```

Use the context where your test container actually runs. Restore your original context if you changed it with `docker context use`:

```sh
docker context use YOUR_ORIGINAL_CONTEXT
```

If you only used `--context` and the nested shell, no saved context change needs restoring. Avoid `docker system prune`, broad container removal, or stopping services you did not create.
