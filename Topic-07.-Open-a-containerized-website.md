# Open a containerized website

Run a sample website in a Docker container and open it in your browser.

This exercise uses `docker/welcome-to-docker`. You don't need any website files or programming.

**Estimated time:** 5–10 minutes.

## Before you begin

You need:

- A local Docker Desktop or Docker Engine installation that is running.
- Linux container support enabled.
- A terminal and web browser on the same computer.
- Internet access if Docker must download the image.
- An available host port, initially `8080`.
- An unused container name, initially `my-first-website`.

Check engine connectivity:

```console
docker info
```

If you use a remote Docker environment, this tutorial’s browser addresses will not work as written: `127.0.0.1` refers to the computer where the browser runs.

## Step 1: Understand the port mapping

For this exercise, Docker forwards browser requests from your computer to the web server inside the container.

| Value | Meaning |
|---|---|
| `127.0.0.1` | Your computer’s IPv4 loopback address. |
| `8080` | Host port used by your browser. |
| `80` | Container port used by the sample web server. |

The mapping has this format:

```text
HOST_IP:HOST_PORT:CONTAINER_PORT
```

Publishing provides a host endpoint for this tutorial. An image’s `EXPOSE` instruction alone does not publish a port.

## Step 2: Create and start the container

Run:

```console
docker run -d --name my-first-website -p 127.0.0.1:8080:80 docker/welcome-to-docker
```

| Element | Purpose |
|---|---|
| `docker run` | Creates and starts a new container. |
| `-d` | Runs it in the background. |
| `--name my-first-website` | Assigns a recognizable name. |
| `-p 127.0.0.1:8080:80` | Publishes TCP port `80` through the local IPv4 address and host port `8080`. |
| `docker/welcome-to-docker` | Selects the image, using the default `latest` tag. |

Docker downloads the image if needed under its default pull policy.

**Expected result:** Docker prints a container ID and returns the terminal prompt.

This does not establish that the application is ready. Continue with verification.

> **Local access:** Binding to `127.0.0.1` limits access to the Docker host under the standard configuration. Omitting the host address normally publishes on all host interfaces. Docker documents a localhost-publishing limitation in Engine versions older than 28.0.0; see the port-publishing source below.

## Step 3: Verify the container and mapping

Run:

```console
docker ps -a --filter "name=^/my-first-website$"
```

Check the row for `my-first-website`. Its status should begin with `Up`.

If it has exited, inspect its output:

```console
docker logs --tail 50 my-first-website
```

Check the published port:

```console
docker port my-first-website 80/tcp
```

**Expected output:**

```text
127.0.0.1:8080
```

## Step 4: Open the website

Enter this address in your browser:

```text
http://127.0.0.1:8080
```

**Expected result:** The Docker welcome website appears.

Use `http`, not `https`. The sample is not configured for HTTPS.

`http://localhost:8080` may also work. Using `127.0.0.1` directly matches this exercise’s IPv4 binding and avoids differences in how `localhost` resolves.

If the application is still starting, wait briefly and reload. If it remains unavailable, use the troubleshooting section.

## Step 5: Stop and verify

Run:

```console
docker stop my-first-website
```

Docker prints the container name when the command succeeds.

Check its state:

```console
docker container inspect --format "{{.State.Status}}" my-first-website
```

**Expected output:**

```text
exited
```

A new browser request should fail while the server is stopped. An already displayed page may remain visible because the browser retains its content.

Stopping does not remove the container.

To use the same container again:

```console
docker start my-first-website
```

Then repeat the browser check.

## Troubleshooting

| Problem | What to do |
|---|---|
| Docker Engine cannot be reached. | Start the local engine and check the selected Docker context. |
| The image download fails. | Review the exact registry error and check network access or authentication as applicable. |
| The container exits. | Read `docker logs --tail 50 my-first-website`. |
| The website cannot be reached. | Check container state, port mapping, and the exact HTTP address. |
| The name already exists. | Inspect that container before reusing it. Confirm its image and mapping match this tutorial. |
| Host port `8080` is occupied. | Create a container using another available host port, as shown below. |

### Use an alternative port

For a new container, use:

```console
docker run -d --name my-first-website-8081 -p 127.0.0.1:8081:80 docker/welcome-to-docker
```

Open:

```text
http://127.0.0.1:8081
```

Use `my-first-website-8081` in subsequent commands. Stop it when finished:

```console
docker stop my-first-website-8081
```

If an earlier failed attempt left a container behind, it remains listed in `docker ps -a`. Do not remove unfamiliar containers.

### Understand existing configuration

`docker start` reuses the existing container configuration. It does not change port bindings.

To use different published ports, create a replacement container with the intended settings. For this exercise, use a different name to avoid deleting the earlier container.

## Check your progress

- [ ] Explain the host address, host port, and container port.
- [ ] Create the sample web container.
- [ ] Check its state and published port.
- [ ] Open the website through HTTP.
- [ ] Stop the container and verify its state.
- [ ] Distinguish creating a container from starting an existing one.

## Next steps

Continue to your group’s topic on stopping and restarting containers.

## Sources

Adapted and consolidated for this course project from:

- [Publishing and exposing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
- [Port publishing and mapping](https://docs.docker.com/engine/network/port-publishing/)
- [Run a container](https://docs.docker.com/reference/cli/docker/container/run/)
- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [View port mappings](https://docs.docker.com/reference/cli/docker/container/port/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Stop a container](https://docs.docker.com/reference/cli/docker/container/stop/)
- [Start a container](https://docs.docker.com/reference/cli/docker/container/start/)