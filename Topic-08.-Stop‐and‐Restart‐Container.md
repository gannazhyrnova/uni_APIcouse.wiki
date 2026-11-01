# Stop and restart a container

Use this tutorial to stop a container, start it again, and restart it while it is running.

The examples use `my-first-website`, created in the previous tutorial.

**Estimated time:** 5–10 minutes.

## Before you begin

You need:

- Docker Engine running and accessible from your terminal.
- The container created in [Open a containerized website](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-7-%E2%80%90-Open-a-containerized-website).
- A browser on the same computer as your local Docker environment.

If you used another container name or host port in that tutorial, substitute those values throughout this exercise.

> **Note:** These commands interrupt the application running inside the selected container. Use the course’s sample container.

## Understand the commands

| Command | Purpose |
|---|---|
| `docker stop` | Requests shutdown of a running container. |
| `docker start` | Starts an existing stopped container. |
| `docker restart` | Stops and starts an existing container. |
| `docker run` | Creates and starts a new container from an image. |

Starting or restarting does not create a replacement container.

## Step 1: Find your container

Run:

```console
docker ps -a
```

Find `my-first-website` in the `NAMES` column.

The `-a` option includes stopped containers, so it will appear even if you stopped it at the end of Topic 7.

If it is stopped, start it:

```console
docker start my-first-website
```

Open:

```text
http://127.0.0.1:8080
```

**Expected result:** The sample website loads.

If the container is missing, return to Topic 7 to create it. Starting requires an existing container.

## Step 2: Stop the container

Run:

```console
docker stop my-first-website
```

**Expected result:** Docker prints the container name when the command succeeds.

Docker sends the configured stop signal to the main process. The default is `SIGTERM` unless overridden.

The application has time to shut down. If it does not exit before the timeout, Docker forcibly terminates it. Graceful shutdown therefore depends on the application’s behavior.

### Allow more shutdown time

For an application that needs longer, you can specify a timeout in seconds:

```console
docker stop --timeout 30 my-first-website
```

This is an alternative to the preceding stop command, not an additional required step.

Choose a timeout appropriate for the application.

## Step 3: Verify that it stopped

Run:

```console
docker container inspect --format "{{.State.Status}}" my-first-website
```

**Expected output:**

```text
exited
```

A fresh browser request should no longer reach the sample web server. An already displayed page may remain visible because the browser retains its content.

Stopping the container does not remove it.

## Step 4: Start the same container again

Run:

```console
docker start my-first-website
```

**Expected result:** Docker prints the container name.

Check its state:

```console
docker container inspect --format "{{.State.Status}}" my-first-website
```

For this web server, expect:

```text
running
```

Reload:

```text
http://127.0.0.1:8080
```

The website should become available again. Allow a brief startup period if necessary.

> **Important:** A running state does not prove that the application is ready. Check the website as well.

## Step 5: Restart the running container

Run:

```console
docker restart my-first-website
```

This stops and starts the existing container. The website may be briefly unavailable.

When the command completes:

1. Check the container state again.
2. Reload the website.
3. Review logs if the website does not return.

```console
docker logs --tail 50 my-first-website
```

Do not repeatedly restart a failing application without investigating its error messages.

## What stays the same?

Stopping, starting, or restarting preserves the container’s identity and existing configuration, including its name and port bindings.

Files in its writable layer remain, but application data held only in memory does not survive process termination. Use appropriate storage for persistent application data.

A restart does not:

- Download a newer image.
- Apply changes to a Dockerfile.
- Change published ports or environment variables.

Changes to image content or creation-time settings generally require a replacement container.

## Troubleshooting

| Problem | What to check |
|---|---|
| Docker reports `No such container`. | Confirm the name using `docker ps -a` and check the selected Docker context. |
| The container starts and immediately exits. | Review its logs and expected behavior. Short tasks such as `hello-world` normally exit. |
| The state is running, but the website is unavailable. | Allow startup time, verify the original port mapping, and inspect logs. |
| Shutdown takes longer than expected. | The application may be completing work or waiting for the shutdown timeout. |
| A restart does not apply new settings. | Starting and restarting reuse existing configuration. Create a replacement when required. |

If Docker Engine cannot be reached, start Docker Desktop or the standalone engine service and verify your connection settings.

## Finish the exercise

If you no longer need the sample website, stop it:

```console
docker stop my-first-website
```

Leave the stopped container available for later exercises.

## Check your progress

- [ ] Find running and stopped containers.
- [ ] Stop the sample container.
- [ ] Verify its stopped state.
- [ ] Start the same container again.
- [ ] Restart it and check application availability.
- [ ] Distinguish `start`, `restart`, and `run`.

## Sources

Adapted and expanded for this course project from:

- [Stop containers](https://docs.docker.com/reference/cli/docker/container/stop/)
- [Start stopped containers](https://docs.docker.com/reference/cli/docker/container/start/)
- [Restart containers](https://docs.docker.com/reference/cli/docker/container/restart/)
- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Inspect containers](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)