# View running and stopped containers

Use this tutorial to find containers, check their state, and review their output.

**Estimated time:** 5–10 minutes.

## Before you begin

Complete [Run your first container](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-5-%E2%80%90-Run-your-first-container).

You need:

- Docker Engine running and accessible.
- A terminal.
- A retained `hello-world` container from the previous exercise.

If necessary, create one:

```console
docker run hello-world
```

This command requires access to Docker Hub if the image is unavailable locally.

> **Note:** The commands below query the selected Docker environment. If expected containers are missing, check `docker context ls`.

## Step 1: Compare running containers with all containers

Run:

```console
docker ps
```

If only your completed `hello-world` containers exist, the result contains column headings without entries.

Now run:

```console
docker ps -a
```

Find a `hello-world` entry. Its status should include `Exited (0)` because its program completed successfully.

| Command | Displays |
|---|---|
| `docker ps` | Running containers by default. |
| `docker ps -a` | All retained containers, including stopped ones. |

`docker ps` is an alias for `docker container ls`. Removed containers do not appear.

## Step 2: Read the output

| Column | Meaning |
|---|---|
| `CONTAINER ID` | Container identifier. |
| `IMAGE` | Image used to create it. |
| `COMMAND` | Configured startup command. |
| `CREATED` | Time since creation, not runtime. |
| `STATUS` | State, duration, and sometimes health information. |
| `PORTS` | Exposed or published ports. |
| `NAMES` | Assigned container name. |

An exposed port alone does not mean it is published to your computer.

Typical status displays include `Up`, `Exited`, `Created`, and `Restarting`. Paused containers can show `Up ... (Paused)`.

> **Important:** `Up` does not prove application readiness. A stopped container is not necessarily a failure.

## Step 3: Filter the results

Find exited containers:

```console
docker ps -a --filter "status=exited"
```

Find containers based on the `hello-world` image:

```console
docker ps -a --filter "ancestor=hello-world"
```

The ancestor filter matches the image or its descendants.

A name filter searches container names, not image names. To try it, copy part of an actual value from the `NAMES` column and replace `NAME_PART`:

```console
docker ps -a --filter "name=NAME_PART"
```

## Step 4: Inspect a container

Choose a name or ID from your listing. In subsequent commands, replace `CONTAINER` with that value.

Run:

```console
docker container inspect CONTAINER
```

**Expected result:** Detailed JSON information.

For a shorter result, request only its state:

```console
docker container inspect --format "{{.State.Status}}" CONTAINER
```

For a completed `hello-world` container:

```text
exited
```

To check its exit code:

```console
docker container inspect --format "{{.State.ExitCode}}" CONTAINER
```

For this exercise, expect `0`.

Interpret an exit code alongside the application’s output. For a running container, do not use this field to predict whether its current execution will succeed.

These inspection commands do not start or stop the container.

## Step 5: Read its output

Run:

```console
docker logs CONTAINER
```

For your `hello-world` container, expect the confirmation message:

```text
Hello from Docker!
```

For applications with longer logs, retrieve only recent entries:

```console
docker logs --tail 50 CONTAINER
```

Logs help explain application behavior, but their availability depends on the application’s output and logging configuration. Empty logs alone don't indicate success or failure.

A retained stopped container can still have logs. Removing the container prevents you from retrieving its logs with this command.

## Troubleshooting

| Problem | What to check |
|---|---|
| No entries appear in `docker ps`. | Use `docker ps -a`; the containers may have exited. |
| Expected containers are missing. | Check the selected context and whether they were removed. |
| A filter returns no results. | Check the filter value and distinguish names from images. |
| Inspection or logs report a missing container. | Copy an existing name or ID from `docker ps -a`. |
| Docker Engine cannot be reached. | Start Docker Desktop or the standalone engine service and check the connection settings. |

If a container has exited unexpectedly, read its logs and inspect its state before changing its configuration.

## Check your progress

- [ ] Compare running containers with all retained containers.
- [ ] Identify a container’s name, ID, and state.
- [ ] Filter by state, image ancestry, or name.
- [ ] Inspect a specific container.
- [ ] Read its available logs.
- [ ] Explain why `hello-world` exits successfully.

## Next steps

Continue to your group’s **Open a containerized website** topic to work with a persistent web application.

## Sources

Adapted and consolidated for this course project from:

- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Inspect containers](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)