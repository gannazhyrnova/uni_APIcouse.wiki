# Run a container in the background

Run a container in detached mode so your terminal remains available while the application executes.

This tutorial uses the official `nginx` image to run a web server without publishing a host port.

**Estimated time:** 5–10 minutes.

## Before you begin

You need:

- Docker Engine running and accessible.
- A terminal.
- Linux container support enabled.
- Internet access if the image must be downloaded.
- An unused container name: `background-demo`.

Check existing names with:

```console
docker ps -a
```

If `background-demo` already exists, choose another name and substitute it throughout this exercise.

## Understand foreground and detached mode

By default, `docker run` attaches your terminal to the container’s output. The terminal remains occupied while that foreground command runs.

With `-d`, or `--detach`, Docker starts the container and returns control of your terminal.

Detached mode changes how your terminal connects to the container. It does not change the application’s lifetime.

> **Important:** The container stops when its main process exits. Running a short task such as `hello-world` with `-d` does not make it run continuously.

Closing the terminal normally leaves a detached container running, as long as Docker Engine and the application remain running. Detached mode does not configure automatic startup after a computer restart.

## Step 1: Start a detached container

Run:

```console
docker run -d --name background-demo nginx
```

| Element | Purpose |
|---|---|
| `docker run` | Creates and starts a new container. |
| `-d` | Runs it in detached mode. |
| `--name background-demo` | Assigns a recognizable name. |
| `nginx` | Selects the image, using the default `latest` tag. |

Docker downloads the image if needed under its default pull policy.

**Expected result:** Docker prints a container ID and returns your terminal prompt.

The ID confirms the command’s result, but it doesn't prove the application stays running or is ready.

## Step 2: Verify the container state

Run:

```console
docker container inspect --format "{{.State.Status}}" background-demo
```

**Expected output:**

```text
running
```

You can also find the container in:

```console
docker ps
```

If it is absent, check stopped containers:

```console
docker ps -a
```

### Why can’t I open this website in my browser?

The command did not publish a host port.

An entry such as `80/tcp` in the `PORTS` column identifies an exposed container port. It does not provide a host-port mapping.

Browser access is outside this exercise’s scope. See [Open a containerized website](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-7-%E2%80%90-Open-a-containerized-website) for a published-port example.

## Step 3: Read the logs

Run:

```console
docker logs --tail 50 background-demo
```

The command retrieves the latest available log entries and returns to the prompt.

The messages depend on the image version and application activity. Empty logs alone don't prove the application failed.

### Follow new log messages

Run:

```console
docker logs --follow --tail 50 background-demo
```

Docker displays recent entries and waits for new ones.

If no messages appear, the application may simply have nothing new to report.

Press **Ctrl+C** to stop following the logs. This ends the log-viewing command; it does not stop the container.

Verify:

```console
docker container inspect --format "{{.State.Status}}" background-demo
```

The expected state remains `running`.

### Logs versus attaching

`docker logs` reads recorded application output.

`docker attach` connects directly to the running process’s input and output streams. Signals sent from an attached terminal may affect that process.

For this exercise, use `docker logs`; attaching is unnecessary.

## Step 4: Stop the background container

Run:

```console
docker stop background-demo
```

**Expected result:** Docker prints the container name.

Check its state:

```console
docker container inspect --format "{{.State.Status}}" background-demo
```

**Expected output:**

```text
exited
```

Docker requests shutdown and allows a grace period. If the process does not exit in time, Docker may forcibly terminate it.

## Step 5: Start the same container again

Run:

```console
docker start background-demo
```

By default, this starts the existing container without attaching your terminal.

Check its state again. It should return to `running`.

Unlike `docker run`, `docker start` does not create another container.

## Finish the exercise

Stop the demonstration container:

```console
docker stop background-demo
```

You can retain it for later exercises.

If you no longer need this specific container, optionally remove it after stopping:

```console
docker rm background-demo
```

Removal deletes the container and its writable layer. It does not remove the `nginx` image.

## Troubleshooting

| Problem | What to do |
|---|---|
| The name is already in use. | Inspect existing containers. Start the intended one or choose a different name for a new container. |
| The container exits immediately. | Read its logs and check the application’s startup requirements. |
| `docker logs --follow` appears to wait indefinitely. | It is waiting for new output. Press Ctrl+C to return to the prompt. |
| The browser cannot reach Nginx. | This exercise doesn't publish any host ports. |
| The container stops after Docker Engine or the computer stops. | Detached mode is not an automatic restart policy. |
| Docker Engine cannot be reached. | Start Docker Desktop or the standalone engine service and check the selected environment. |

## Check your progress

- [ ] Start a container using `-d`.
- [ ] Verify that it remains running.
- [ ] Read and follow logs.
- [ ] Stop following logs without stopping the container.
- [ ] Stop and start the existing container.
- [ ] Explain why detached mode does not guarantee continuous execution.

## Sources

Adapted and expanded for this course project from:

- [Running containers: Foreground and background](https://docs.docker.com/engine/containers/run/#foreground-and-background)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Attach to a container](https://docs.docker.com/reference/cli/docker/container/attach/)
- [Start containers](https://docs.docker.com/reference/cli/docker/container/start/)
- [Stop containers](https://docs.docker.com/reference/cli/docker/container/stop/)
- [Remove containers](https://docs.docker.com/reference/cli/docker/container/rm/)