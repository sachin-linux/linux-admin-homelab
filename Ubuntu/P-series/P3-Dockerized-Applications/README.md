# P3-Dockerized-Applications

## What is Docker?
Docker packages an application with everything it needs (OS libraries, runtime, code) into an **image**. Running an image gives you a **container**: an isolagted process that behaves the same on any machine with Docker installed.

## Why It Matters
- "Works on my machine" stope being a problem: the image is the machine
- Deployments become `docker.run` instead of a checklist of installs
- Containers are disposable by design, so state and config must be handled deliberately
- Smaller images are read-only mounts reduce attack surface, a foundation for DevSecOps

## Key Concepts
|Concept|What it is|
|---|---|
|Image|Read-only template: base OS + runtime + code|
|Container|A running (or stopped) instance of an image|
|Writable layer|Thin layer a container writes to; deleted with `docker rm`|
|Named volume|Docker-managed host folder that outlives containers|
|Bind mount|A host folder you chose, mounted live into the container|
|Multi-stage build|Dockerfile with several `FROM`s; only the final stage ships|
|Environment variable|Run-time config passed with `-e`, not baked into the image|
|Exit code|0=clean finish, non-zero = failure|

## Core Commands
```bash
docker build -t name .		# build image Dockerfile in current folder
docker run -d --name x image 		# run in background with a name
docker run --rm image		# auto-delete container on exit
docker run -e KEY=value image 		# pass an environment varibale
docker run -p 8080:80 image		# map host port 8080 to container port 80
docker run -v vol:/path image		#named volume 
docker run -v /host:/path:ro image	 # bind mount, read-only
docker exec container cmd 		# run a command inside a running container
docker logs container 			# see what the main process printed
docker ps / docker ps -a 		# running / all containers
docker volume create|ls|inspect|rm		# manage volumes
docker rm -f / docker rmi 		# remove container / image
```

## Scenarios Practised 

**Scenario 1 - Data lost when a container is removed**
- **Problem:** data written inside a container disappears after redeploying
- **Investigate:** wrote a file in a container, tested `stop`+`start`, then `rm -f` and a fresh container
- **Fix:** understand the writable layer: `stop` keeps it, `rm` deletes it
- **Key Lesson:** containers are disposable; anything worth keeping lives outside the container layer

**Scenario 2 - Persisting data with a named volume**
- **Problem:** data must survive container deletion
- **Investigate:** wrote `/data/hello.txt` into a mounted volume, deleted the container, mounted the volume in a new one
- **Fix:** `docker run -v mydata:/data`; confirmed the file on the host at `/var/lib/docker/volumes/mydata/_data`
- **Key Lesson:** only the mounted path is protected; the container is a windows onto a host folder. A volume can't be removed while any container (even stopped) reference it

**Scenario 3 - Live-editing files with a bind mount**
- **Problem:** rebulding an image for every HTML change is slow
- **Investigate:** served `~/bindtest` through nginx, edited the file on the host, curiede twice
- **Fix:** `-v ~/bindtest:/usr/share/nginx/html:ro`; the change appeared with noi restart
- **Key Lesson:** `:ro` limits the container, not the host user. The write attempt from inside failed with "Read-only file system"

**Scenario 4 - Oversized images (multi-stage build)**
- **Problem:** a Go app shipped with its whole compiler toolchain
- **Investigate:** built the same app single-stage and multi-stage, comapred sizes
- **Fix:** `FROM golang:apline AS build` then `FROM alpine` with `COPY --from=build /app/app /app`, plus `CGO_ENABLED=0` for a static binary
- **Key Lesson:** 348MB became 17.1MB. Build tools never reach production, so faster pulls and smaller attack surface

**Scenario 5 - Dockerizing a script and debugging a crash**
- **Problem:** hand a Python script to anyone with no python install 
- **Investigate:** wrote a 4-line Dockerfile, built, ran; `docker ps` showed nothing but `docker ps -a` showed `Exited (0)`
- **Fix:** Understood a container lives as long as its main process; passed config with `-e`; a second version crashed with `Exited (1)` and `KeyError: 'DB_HOST'`, fixed with `-e DB_HOST=...` without touching the image
- **Key Lesson:** read tracebacks bottom-up; `os.environ["X"]` fails loudly when missing while `.get("X", default)` hides it; layer caching made rebuilds 6s instead of 25s

## Verification Chain
1. `docker --version` and `docker run --rm alpine echo ok`: engine and registery work
2. `docker ps a`: state and exit code of every container
3. `docker logs <name>`: what the process actually said
4. `docker volume inspect` + `ls` on the Mountpoint: where persistent data really lives
5. `curl localhost:<port>`: service responds(CLI check, no browser)
6. `docker images`: confirm sizes and dangling images

## Key Commands Table
|Command|Purpose|
|---|---|
|`docker build -f Dockerfile.x -t tag.`|Build from a specific Dockerfile|
|`docker tag old new`|Add a second name to an image|
|`docker image prune -f`|Delete dangling (unlabelled) images|
|`docker volume inspect name`|Show the volume's host path|
|`docker exec c sh -c"..."`|Run a command inside a running container|

## Golden Rules
1. A container lives a long as its main process
2. `stop` keeps data, `rm` destroys it; persistent data goes in volumes
3. Only the mounted path is persisted, not the whole container
4. Mount host files `:ro` unless the container truly needs to write
5. Config goes in environment variables, never baked into the image
6. Read logs first, bottom up, then the exit code
7. Multi-stage builds: build with the heavy image, ship the light one
8. Put rarely-changing Dockerfile lines first to use layer caching
9. Tags move, image IDs don't

## Skills Gained
- Writing Dockerfiles and building images (single and multi-stage)
- Persisting and sharing data with volumes and build mounts
- Passing run-time config with environment variables
- Debudding containers via `ps -a`, exit codes and `logs`
- Reducing image size and attack surface
- Cleaning up containers, volumes and images

## Environment Usedd
|Item|Value|
|---|---|
|OS|Kali Linux|
|Shell|zsh|
|Docker|28.5.2|
|Images|apline, nginx, golang:alpine, python:3.12-slim|
|Verification|CLI only (`curl`, `docker logs`|
