# Troubleshoot a container that will not start

A container may fail to start because Docker Engine is unavailable, its configuration is invalid, or its application encounters an error.

A container can also start successfully and then exit. This is normal for short tasks such as `hello-world`.

Use this tutorial to identify the cause, apply an appropriate solution, and verify the result.

**Estimated time:** 10–20 minutes for initial diagnosis. Resolution time depends on the problem.

## Before you begin

You need:

- Docker Desktop or Docker Engine installed.
- A terminal with access to the Docker CLI.
- The original startup command and any error messages.
- The affected container’s name or ID, if it was created.

In the examples, replace `CONTAINER` with the actual container name or ID. Do not type the placeholder literally.

For example:

```console
docker logs --tail 50 my-first-website
```

> **Important:** Collect diagnostic information before removing or replacing a container. Its writable layer may contain data you need.

## Step 1: Check the connection to Docker Engine

Run:

```console
docker info
```

**Expected result:** Docker returns server information without a connection error.

If the command fails:

- **Docker Desktop:** Open the application and wait until its engine is running.
- **Standalone Docker Engine:** Check that its service is running.
- **Remote Docker Engine:** Check the remote engine and your connection settings.

Review the available contexts:

```console
docker context ls
```

The selected context is marked with an asterisk (`*`). Confirm that it identifies the intended environment.

Resolve connection errors before continuing.

## Step 2: Find the container

Run:

```console
docker ps -a
```

Look for the affected container in the `NAMES` or `CONTAINER ID` column.

Unlike `docker ps`, this command includes stopped containers.

| Status or result | Meaning | Next action |
|---|---|---|
| `Created` | The container exists but has not successfully started. | Review the original error and inspect its state. |
| `Exited` | Its main process ended or the container was stopped. | Read logs and check its exit code. |
| `Restarting` | Docker is attempting to restart it under a restart policy. | Investigate the underlying failure. |
| `Up` | The container is running. | Check application readiness and connectivity. |
| Container not listed | It may not have been created, may have been removed, or may belong to another environment. | Check the original error and selected context. |

If the container was created with `--rm`, Docker removes it after it exits.

> **If no container exists:** Skip container-specific logs and inspection. Investigate the original creation or image-download error instead.

## Step 3: Read the application logs

For an existing container, run:

```console
docker logs --tail 50 CONTAINER
```

**Expected result:** Docker displays recent available application output.

Look for messages about:

- Missing environment variables.
- Invalid configuration.
- Unavailable databases or other dependencies.
- File access or permission errors.
- Application startup failures.

Logs may be empty if the application never started or does not send output to Docker’s logging system. Empty logs do not establish the cause.

## Step 4: Inspect the container state

Run:

```console
docker container inspect --format "{{json .State}}" CONTAINER
```

**Expected result:** Docker displays state information in JSON format.

| Field | What to examine |
|---|---|
| `Status` | The current container state. |
| `ExitCode` | The main process’s exit status after it terminates. |
| `Error` | An error recorded by Docker. |
| `OOMKilled` | Whether Docker recorded an out-of-memory kill. |

For an exited container, code `0` normally indicates successful completion. A nonzero code requires investigation using the logs and application documentation.

Do not interpret an exit code alone as proof of a particular cause. For a running container, it does not predict the result of its current execution.

## Step 5: Apply a solution based on the evidence

| Symptom | What to check | Possible action |
|---|---|---|
| Host port is already allocated. | Another application or container may use that port. | Choose an available host port when creating a replacement container. |
| Container name is already in use. | A running or stopped container reserves the name. | Inspect it before reusing it, or choose another name. |
| Image download fails. | Image reference, network access, authentication, and registry error. | Correct the reference or resolve the access problem. |
| Required environment variables are missing. | Application configuration requirements. | Supply the correct values when creating a replacement container. |
| Logs report permission errors. | Mounted paths, ownership, and the application’s user. | Grant only the access required for those resources. |
| `OOMKilled` is `true`. | Memory limits, available memory, and application usage. | Adjust resources or reduce consumption. |
| The process exits with code `0`. | Whether the application is intended to complete a short task. | Take no corrective action if this is expected. |
| The application cannot reach a dependency. | Dependency availability, network configuration, and connection settings. | Correct the connection or restore the dependency. |

Change one relevant setting at a time so you can evaluate its effect.

### When is a replacement container needed?

Changes to published ports, creation-time environment variables, or the startup command generally require a replacement container.

`docker start` reuses the existing configuration. It does not apply a revised `docker run` command.

Before replacing a container:

1. Record its required settings and mounts.
2. Preserve any needed data from its writable layer.
3. Prepare the corrected creation command.
4. Retain useful diagnostic information.

Do not remove volumes or unrelated containers as a troubleshooting shortcut.

## Step 6: Start and verify

If the existing configuration is correct and the cause has been resolved, run:

```console
docker start CONTAINER
```

**Expected result:** Docker prints the container name or ID when the start request succeeds.

Then run:

```console
docker ps -a
docker logs --tail 50 CONTAINER
```

Verify the result according to the application:

- **Persistent service:** Confirm that it remains running and responds to a real request.
- **Short task:** Confirm that it produces the intended result and completes successfully.

For a replacement container, use its new name or ID during verification.

> **Important:** A running state alone does not prove application readiness.

## If the problem continues

Collect:

- The original command and exact error.
- Container name, image, and status.
- Relevant logs.
- State information from inspection.
- Docker version and operating system.
- Changes attempted and their results.

Remove passwords, tokens, and other sensitive values before sharing diagnostic information.

## Check your progress

- [ ] Confirm CLI connectivity to the intended engine.
- [ ] Determine whether the container exists.
- [ ] Identify its state.
- [ ] Review available logs and state information.
- [ ] Distinguish normal completion from unexpected failure.
- [ ] Apply a solution supported by the evidence.
- [ ] Verify the application’s expected behavior.

## Next steps

Return to the tutorial or application task that was blocked.

Keep a brief record of the cause and solution for future troubleshooting.

## Sources

Adapted and consolidated for this course project from:

- [Troubleshooting the Docker daemon](https://docs.docker.com/engine/daemon/troubleshoot/)
- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Inspect a container](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Start a container](https://docs.docker.com/reference/cli/docker/container/start/)
- [Run a container](https://docs.docker.com/reference/cli/docker/container/run/)