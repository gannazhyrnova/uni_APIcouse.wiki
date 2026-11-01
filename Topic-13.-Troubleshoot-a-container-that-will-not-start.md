# Troubleshoot a container that will not start

A container may fail to start because Docker Engine is unavailable, its configuration is invalid, or the application errors out. A container can also start successfully and then exit.

Use this workflow to identify the cause before changing the configuration.

## Prerequisites

Before you begin:

- Install Docker Desktop or Docker Engine.
- Open a terminal with access to the Docker CLI.
- Keep the original startup command and any error messages available.
- Identify the affected container’s name or ID, if it was created.

In the commands below, replace `CONTAINER` with your container’s name or ID.

## 1. Check your connection to Docker Engine

Run:

```console
docker info
```

**Expected result:** Docker displays information about the server.

If you cannot connect:

- For Docker Desktop, open the application and wait until the engine is running.
- For a standalone installation, check that the Docker service is running.
- If you use a remote engine, check its availability and your connection settings.

Check the selected Docker context:

```console
docker context show
```

Confirm that it identifies the environment you intend to use.

## 2. Find the container and check its status

Run:

```console
docker ps -a
```

Unlike `docker ps`, this command includes stopped containers.

| Status or result | Meaning | Next action |
|---|---|---|
| `Created` | The container exists but has not successfully started. | Check the startup error and inspect its state. |
| `Exited` | The main process has ended. | Read the logs and check the exit code. |
| `Restarting` | Docker is repeatedly attempting to restart the container. | Investigate the underlying failure. |
| `Up` | The container is running. | Check application readiness and connectivity. |
| Container not listed | Creation may have failed, the container may have been removed, or you may be using another context. | Review the original error and selected context. |

If you ran the container with `--rm`, Docker removes it after it exits, so it may no longer appear.

## 3. Read the application logs

For an existing container, run:

```console
docker logs --tail 50 CONTAINER
```

Look for messages about missing settings, unavailable dependencies, invalid configuration, or file access failures.

Logs may be empty if the application never started or doesn't send output to Docker’s logging system.

## 4. Inspect the container state

Run:

```console
docker inspect --format "{{json .State}}" CONTAINER
```

Review these fields:

- `Status`: the container’s current state.
- `ExitCode`: the exit status of its main process.
- `Error`: an error recorded by Docker.
- `OOMKilled`: whether Docker recorded an out-of-memory kill.

An exit code of `0` normally means the process completed successfully. This can be expected for a short task. A nonzero code requires investigation using the application’s documentation and logs.

Don't assume a particular exit code alone proves the cause.

## 5. Match the problem to a possible solution

| Symptom | What to check | Possible solution |
|---|---|---|
| Docker reports that a host port is already allocated. | Another application or container may be using it. | Choose an available host port when creating the container. |
| Docker reports a container-name conflict. | A container with that name already exists. | Start the existing container or choose a different name. |
| Image download fails. | Image name, tag, registry access, and internet connection. | Correct the reference or resolve the access problem. |
| Logs report missing environment variables. | The application’s required settings. | Supply the required values when creating the container. |
| Logs report permission errors. | Mounted paths, ownership, and the application’s user. | Grant the required access to the specific resources. |
| `OOMKilled` is `true`. | Memory limits, available memory, and application usage. | Adjust resources or reduce memory consumption. |
| The container exits immediately with code `0`. | Whether its command is a short task or a persistent service. | Use the intended application startup command. |

Changing a container’s port bindings, environment variables, or startup command generally requires creating a replacement container. Running `docker start` reuses the existing configuration.

Before replacing a container, preserve any required data stored in its writable layer. Do not remove volumes as a troubleshooting shortcut.

## 6. Start the container again

If the existing configuration is correct and the cause has been resolved, run:

```console
docker start CONTAINER
```

Then check its status and recent logs:

```console
docker ps -a
docker logs --tail 50 CONTAINER
```

For a persistent service, confirm that it remains running and responds as expected. For a short task, confirm that it completes with the intended result.

A running container doesn't necessarily mean its application is ready.

## If the problem continues

Record:

- The original command and exact error.
- The container status.
- Relevant logs.
- State information from `docker inspect`.
- Docker version and operating system.

Remove passwords, tokens, and other sensitive values before sharing diagnostic information.

## Sources

Adapted and consolidated for this course project from Docker documentation:

- [Troubleshooting the Docker daemon](https://docs.docker.com/engine/daemon/troubleshoot/)
- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Inspect a container](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Start a container](https://docs.docker.com/reference/cli/docker/container/start/)
- [Run a container](https://docs.docker.com/reference/cli/docker/container/run/)