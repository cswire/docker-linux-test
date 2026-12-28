# Docker and Linux troubleshooting lab

Six short drills: break something on purpose, find the cause from the evidence, fix it, and prove it’s fixed. Allow about 90 minutes. If time is short, do drills 1, 3 and 5.

Use your practice VM, not the servers running Fleet, Immich or TAK. Take a VMware snapshot first.

**For every drill:** read the symptom and guess the cause *before* you run the commands under “Find it.” Then fill in the log at the end.

## Setup

```bash
sudo apt install -y docker.io curl
mkdir -p ~/docker-lab && cd ~/docker-lab

# Record everything you type and see. Type exit when the lab is done.
script -a session.log

sudo docker pull nginx:1.27
sudo docker pull nginx:1.28
sudo docker pull alpine:3.20
sudo docker pull postgres:17-alpine
sudo docker images
```

Skip `docker.io` if `docker --version` already works. **Ready when** all four images are listed.

## Drill 1: Missing setting

**Break it**

```bash
sudo docker run -d --name drill1 postgres:17-alpine
```

**Symptom:** Docker prints a container ID as if all is well, but the database isn’t running.

**Find it**

```bash
sudo docker ps
sudo docker ps -a --filter name=drill1
sudo docker logs drill1
sudo docker inspect -f '{{json .Config.Env}}' drill1
```

**Expect:** `docker ps` doesn’t show it, and `docker ps -a` shows `Exited (1)`. The logs say no superuser password was given. The `inspect` output has no `POSTGRES_PASSWORD`.

**Fix it:** settings can’t be added to an existing container, so replace it.

```bash
sudo docker rm drill1
sudo docker run -d --name drill1 -e POSTGRES_PASSWORD=lab-only postgres:17-alpine
```

**Prove it:** wait 10 seconds, then run this. It should say `accepting connections`.

```bash
sudo docker exec drill1 pg_isready
```

**Lesson:** a container ID means Docker *created* it, not that the app is healthy.

## Drill 2: Port already in use

**Break it**

```bash
sudo docker run -d --name drill2a -p 8092:80 nginx:1.27
sudo docker run -d --name drill2b -p 8092:80 nginx:1.27
```

**Symptom:** the second command fails with `port is already allocated`.

**Find it**

```bash
sudo ss -tlnp | grep 8092
sudo docker ps --filter publish=8092
sudo docker ps -a --filter name=drill2
```

**Expect:** `ss` shows `docker-proxy` holding the port, and the next command names the container, `drill2a`. `drill2b` exists with status `Created`, but never started.

**Fix it**

```bash
sudo docker rm drill2b
sudo docker run -d --name drill2b -p 8093:80 nginx:1.27
```

**Prove it:** both should return `200 OK`.

```bash
curl -sI http://localhost:8092 | head -1
curl -sI http://localhost:8093 | head -1
```

**Now try it with a program that isn’t a container**

```bash
python3 -m http.server 8094 >/dev/null 2>&1 &
sudo docker run -d --name drill2c -p 8094:80 nginx:1.27
sudo ss -tlnp | grep 8094
```

The error now says `address already in use`, and `ss` names `python3` with its process ID. Stop it with `kill PID`, then run `sudo docker start drill2c`.

**Lesson:** find out what owns the port before you stop anything. It may be something the customer needs.

## Drill 3: Bad image tag during an upgrade

**Break it:** upgrade the wrong way, removing the old version first.

```bash
sudo docker run -d --name drill3 -p 8095:80 nginx:1.27
curl -sI http://localhost:8095 | head -1

sudo docker rm -f drill3
sudo docker run -d --name drill3 -p 8095:80 nginx:1.28-typo
```

**Symptom:** the image can’t be found, and the site is now down.

**Find it**

```bash
sudo docker ps -a --filter name=drill3
sudo docker images nginx
```

**Expect:** no `drill3` at all, because the image never downloaded and nothing was created. `docker images` still lists `1.27`, your last good version.

**Fix it:** roll back first, then find the right tag.

```bash
sudo docker run -d --name drill3 -p 8095:80 nginx:1.27
curl -sI http://localhost:8095 | head -1
```

**Do the upgrade properly:** download first, and keep the old container until the new one works.

```bash
sudo docker pull nginx:1.28
sudo docker stop drill3
sudo docker rename drill3 drill3-old
sudo docker run -d --name drill3 -p 8095:80 nginx:1.28
curl -sI http://localhost:8095
```

**Prove it:** you should see `200 OK`, and the `Server` line should show version 1.28.

**Practice the rollback too**

```bash
sudo docker rm -f drill3
sudo docker rename drill3-old drill3
sudo docker start drill3
curl -sI http://localhost:8095
```

**Lesson:** download the new version before touching the old one. At a site with poor internet, that prevents an outage.

## Drill 4: Full disk

This fills a 20 MB space inside a container, so your VM’s disk is safe.

**Break it**

```bash
sudo docker run -d --name drill4 --tmpfs /data:size=20m alpine:3.20 sh -c 'while true; do dd if=/dev/zero bs=1M count=5 2>/dev/null >> /data/app.log && echo "write ok" || echo "WRITE FAILED"; sleep 2; done'
sleep 15
```

**Symptom:** the container says `Up`, but the app has stopped saving data.

**Find it**

```bash
sudo docker ps --filter name=drill4
sudo docker logs --tail 8 drill4
sudo docker exec drill4 df -h /data
sudo docker exec drill4 du -h /data/app.log
```

**Expect:** the logs change from `write ok` to `WRITE FAILED`. `/data` is at 100%, and `app.log` is using all of it.

**Fix it, then prove it**

```bash
sudo docker exec drill4 rm /data/app.log
sleep 3
sudo docker logs --tail 2 drill4
sudo docker rm -f drill4
```

The last lines should say `write ok`. It would fill up again, so the real fix is log rotation or a size limit.

**Check a real machine the same way**

```bash
df -h
df -i
sudo docker system df
sudo journalctl --disk-usage
sudo du -xh / --max-depth=1 2>/dev/null | sort -h | tail
```

`df -i` catches a disk that has run out of file slots while still showing free space.

**Lesson:** “running” doesn’t mean “working.” On a real system, save the logs you need before deleting any. Don’t run `docker system prune` until you know what it will remove, because it can take the image you need for a rollback.

## Drill 5: Out of memory

**Break it:** this container may use 64 MB, then tries to use far more.

```bash
sudo docker run -d --name drill5 --memory 64m --memory-swap 64m alpine:3.20 sh -c 'echo starting; sleep 10; tail /dev/zero'
sudo docker stats --no-stream drill5
sleep 15
```

**Symptom:** it starts normally, then disappears from `docker ps`. The logs only say `starting`.

**Find it**

```bash
free -h
sudo docker ps -a --filter name=drill5
sudo docker logs drill5
sudo docker inspect -f 'OOMKilled={{.State.OOMKilled}} ExitCode={{.State.ExitCode}}' drill5
sudo dmesg | grep -i 'killed process' | tail -2
```

**Expect:** `Exited (137)`, `OOMKilled=true`, and a kernel message saying it killed `tail`. `free -h` shows the VM still has plenty of memory, so the *container’s* limit was the problem.

**Fix it:** this test would use up any limit, so just remove it with `sudo docker rm drill5`. For a real app, find out why memory grew. Raise the limit only if the app truly needs more.

**Lesson:** exit code 137 means the process was forcibly killed. Check `OOMKilled` to see whether memory was the reason.

## Drill 6: A service that won’t start

**Break it:** create a service with a typo in it.

```bash
sudo vim /etc/systemd/system/drill6.service
```

```ini
[Unit]
Description=Drill 6 web server

[Service]
ExecStart=/usr/bin/python33 -m http.server 8096 --bind 127.0.0.1
WorkingDirectory=/usr/share
DynamicUser=yes

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start drill6
curl -sI http://localhost:8096 | head -1
```

**Symptom:** `start` may print no error at all, but `curl` returns nothing.

**Find it**

```bash
systemctl status drill6 --no-pager
sudo journalctl -u drill6 -n 50 --no-pager
systemd-analyze verify /etc/systemd/system/drill6.service
ls -l /usr/bin/python3*
```

**Expect:** `failed`, with `status=203/EXEC`. That code means systemd couldn’t run the program. `verify` points to `/usr/bin/python33`, which doesn’t exist.

**Fix it:** change `python33` to `python3`, reload, and restart.

```bash
sudo vim /etc/systemd/system/drill6.service
sudo systemctl daemon-reload
sudo systemctl restart drill6
```

**Prove it:** you should see `active` and `200 OK`.

```bash
systemctl is-active drill6
curl -sI http://localhost:8096 | head -1
```

**Lesson:** always check the status after a start. Run `daemon-reload` after every change to a service file.

## Clean up

```bash
sudo docker rm -f drill1 drill2a drill2b drill2c drill3 drill3-old drill4 drill5
sudo systemctl stop drill6
sudo rm /etc/systemd/system/drill6.service
sudo systemctl daemon-reload
exit
```

`No such container` messages are fine. `exit` ends the recording, which is saved in `~/docker-lab/session.log`.

## Your lab log

Write one short line per box. This is the same information a good field report needs.

| Drill | Minutes | My first guess | Evidence that proved the cause | Fix | How to prevent it |
| --- | --- | --- | --- | --- | --- |
| 1. Missing setting |  |  |  |  |  |
| 2. Port in use |  |  |  |  |  |
| 3. Bad image tag |  |  |  |  |  |
| 4. Full disk |  |  |  |  |  |
| 5. Out of memory |  |  |  |  |  |
| 6. Service won’t start |  |  |  |  |  |

