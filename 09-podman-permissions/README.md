# Rootless Podman • Permission denied on a bind mount

Use one Bash session on a disposable Linux machine. This walkthrough uses rootless Podman 6.1.4 on Arch with a local home directory, standard mappings and no SELinux enforcement. The two failed writes are deliberate.

## Before starting

```bash
podman --version
podman info --format '{{.Host.Security.Rootless}}'
id -u && id -g
podman unshare cat /proc/self/uid_map
```

Expect `true`. Each row shows the first namespace ID, the corresponding host ID and the number of IDs mapped. In the recording, row one maps 0 to 1000. Row two starts at 1 inside and 100000 outside, so 10001 maps to 110000. Your numbers can differ. Check that your subordinate user and group ranges cover 10001.

## Reproduce the failed write

```bash
image=docker.io/library/alpine:latest
podman pull "$image"
lab=$(mktemp -d "$HOME/podman-lab.XXXXXXXX") && cd "$lab" && echo created
```

Continue only if you see `created`. Use this new folder for the entire exercise.

```bash
mkdir -m 755 data && ls -ldn data
echo host > data/note && cat data/note
mount="$PWD/data:/work"
app=10001:10001
podman run --rm --user "$app" -v "$mount" "$image" id
podman run --rm --user "$app" -v "$mount" "$image" cat /work/note
podman run --rm --user "$app" -v "$mount" "$image" touch /work/before
ls -ln data
podman run --rm --user "$app" -v "$mount" "$image" ls -ldn /work
podman unshare ls -ldn data
ls -ldn data
```

Reading the note works with a normal 022 umask. If your umask makes it private, use `chmod 644 data/note` on this dummy file. Expect `Permission denied` on touch. Compare owner 0 inside with your own number outside. Mode 755 gives only the owner write access here.

## Map your login to the app

```bash
mapping=keep-id:uid=10001,gid=10001
podman run --rm --userns="$mapping" --user "$app" "$image" id
run_app() {
  podman run --rm --userns="$mapping" --user "$app" \
    -v "$mount:$mode" "$image" "$@"
}
mode=rw
run_app ls -ldn /work
run_app sh -c 'echo hello > /work/result'
run_app ls -ln /work/result
ls -ln data/result
cat data/result
run_app sh -c 'echo again >> /work/result'
cat data/result
```

The process still runs as 10001. The directory now appears to belong to 10001 inside. The host sees your login as the owner of both the directory and the new file. Keep the redirect inside single quotes so the container shell performs the write.

## Compare a read-only mount

```bash
mode=ro
run_app cat /work/result
run_app sh -c 'echo blocked >> /work/result'
run_app ls -ln /work/result
cat data/result
mode=rw && run_app touch /work/result
ls -ldn data && cat data/result
```

Expect `Read-only file system` on the append. Only two lines should remain, `hello` and `again`. Each call starts a new container. Changing the variable does not remount a running container.

If the mapping matches and writes still fail, check file permissions, ACLs and any SELinux denials. Use [Podman’s volume guidance](https://docs.podman.io/en/latest/markdown/podman-run.1.html) before considering labels on a dedicated lab directory.

## Clean up

```bash
ls -A "${lab:?}/data"
```

Confirm only note and result are present in your temporary lab directory.

```bash
cd "$HOME" && rm -- "${lab:?}/data/note" "$lab/data/result" && rmdir "$lab/data" "$lab"
unset -f run_app
unset lab app mapping mode mount image
```

Alpine remains cached. See [keep-id options](https://docs.podman.io/en/latest/markdown/podman-run.1.html#userns-mode) and [podman unshare](https://docs.podman.io/en/latest/markdown/podman-unshare.1.html).
