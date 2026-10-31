<html><head></head><body><h1><span>View running and stopped containers</span></h1><p><span>After running your first Docker container, you may want to check whether it is still running, identify containers that have stopped, or find information about a specific container.</span></p><p><span>Docker provides commands to list containers and inspect their current state.</span></p><p><span>In this tutorial, you'll learn how to view running and stopped containers, understand their status, and find additional information when needed.</span></p><p><strong><span>Estimated time:</span></strong><span> 5–10 minutes.</span></p><h2><span>Before you begin</span></h2><p><span>Make sure you have:</span></p><ul><li><p><span>Completed the </span><em><span>Run your first container</span></em><span> tutorial.</span></p></li><li><p><span>Installed Docker Desktop or Docker Engine.</span></p></li><li><p><span>Started Docker Engine.</span></p></li><li><p><span>Opened a terminal.</span></p></li><li><p><span>Successfully executed </span><code><span>docker run hello-world</span></code><span> at least once.</span></p></li></ul><blockquote><p><strong><span>Note:</span></strong><span> This tutorial uses the </span><code><span>hello-world</span></code><span> container created in the previous lesson. If you haven't created one yet, run </span><code><span>docker run hello-world</span></code><span> before continuing.</span></p></blockquote><h2><span>Step 1: View running containers</span></h2><p><span>To see which containers are currently running, open your terminal and enter:</span></p><pre><code><span>docker ps</span></code></pre><p><span>This command lists containers that are currently running.</span></p><p><strong><span>Expected result:</span></strong></p><p><span>Docker displays a table with information about your running containers.</span></p><p><span>If no containers are running, you'll see the column headings without any container entries:</span></p><pre><code><span>CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES</span></code></pre><p><span>This is normal if you've only run the </span><code><span>hello-world</span></code><span> container.</span></p><p><strong><span>Why isn't </span></strong><code><strong><span>hello-world</span></strong></code><strong><span> listed?</span></strong></p><p><span>The </span><code><span>hello-world</span></code><span> container executes a short program, displays a confirmation message, and then stops automatically.</span></p><p><span>Since </span><code><span>docker ps</span></code><span> only displays running containers by default, the stopped container does not appear.</span></p><blockquote><p><strong><span>Tip:</span></strong><span> </span><code><span>docker ps</span></code><span> is an alias for </span><code><span>docker container ls</span></code><span>. Both commands produce the same results.</span></p></blockquote><h2><span>Step 2: View all containers</span></h2><p><span>To display both running and stopped containers, add the </span><code><span>-a</span></code><span> option:</span></p><pre><code><span>docker ps -a</span></code></pre><p><span>The </span><code><span>-a</span></code><span> flag stands for </span><code><span>--all</span></code><span>.</span></p><p><strong><span>Expected result:</span></strong></p><p><span>Docker displays all containers that have not been removed, including your previous </span><code><span>hello-world</span></code><span> container.</span></p><p><span>Example output:</span></p><pre><code><span>CONTAINER ID   IMAGE         STATUS                     NAMES
a1b2c3d4e5f6   hello-world   Exited (0) 5 minutes ago   hopeful_morse</span></code></pre><p><em><span>Example output simplified for readability. Your container ID, name, and timestamps will differ.</span></em></p><p><span>Notice the </span><code><span>STATUS</span></code><span> column.</span></p><p><span>The value </span><code><span>Exited (0)</span></code><span> means that the container's main process finished with exit code </span><code><span>0</span></code><span>, which normally indicates successful execution.</span></p><p><span>The container still exists in Docker, even though it is no longer running.</span></p><h3><span>What's the difference between </span><code><span>docker ps</span></code><span> and </span><code><span>docker ps -a</span></code><span>?</span></h3>
Command | What it displays | When to use it
-- | -- | --
docker ps | Running containers only | Check which containers are currently active.
docker ps -a | All containers, including stopped ones | Find containers that have finished or stopped.

<h2><span>Check your progress</span></h2><p><span>Before moving to the next tutorial, confirm that you can:</span></p><ul><li><span><input></span><div><p><span>Use </span><code><span>docker ps</span></code><span> to list running containers.</span></p></div></li><li><span><input></span><div><p><span>Use </span><code><span>docker ps -a</span></code><span> to display all containers.</span></p></div></li><li><span><input></span><div><p><span>Identify a container's name, ID, and status.</span></p></div></li><li><span><input></span><div><p><span>Explain the difference between </span><code><span>Up</span></code><span> and </span><code><span>Exited</span></code><span>.</span></p></div></li><li><span><input></span><div><p><span>Filter containers by status.</span></p></div></li><li><span><input></span><div><p><span>Use </span><code><span>docker inspect</span></code><span> to check a container's state.</span></p></div></li><li><span><input></span><div><p><span>Use </span><code><span>docker logs</span></code><span> to view a container's output.</span></p></div></li></ul><h2><span>What's next?</span></h2><p><span>You now know how to identify containers, understand their status, and retrieve information about them.</span></p><p><span>In the next tutorial, </span><strong><span>Open a containerized website</span></strong><span>, you'll learn how to run a web server inside a Docker container and access it through your browser.</span></p><p><strong><span>Next:</span></strong><span> Open a containerized website</span></p><h2><span>Related documentation</span></h2><ul><li><p><a href="https://docs.docker.com/reference/cli/docker/container/ls/"><span>Docker container ls</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/inspect/"><span>Docker container inspect</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/logs/"><span>Docker container logs</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/run/"><span>Docker container run</span></a></p></li></ul></body></html># View running and stopped containers

After running your first Docker container, you may want to check whether it is still running, identify containers that have stopped, or find information about a specific container.

Docker provides commands to list containers and inspect their current state.

In this tutorial, you'll learn how to view running and stopped containers, understand their status, and find additional information when needed.

**Estimated time:** 5–10 minutes.

## Before you begin

Make sure you have:

- Completed the *Run your first container* tutorial.
- Installed Docker Desktop or Docker Engine.
- Started Docker Engine.
- Opened a terminal.
- Successfully executed `docker run hello-world` at least once.

> **Note:** This tutorial uses the `hello-world` container created in the previous lesson. If you haven't created one yet, run `docker run hello-world` before continuing.

## Step 1: View running containers

To see which containers are currently running, open your terminal and enter:

```bash
docker ps
```

This command lists containers that are currently running.

**Expected result:**

Docker displays a table with information about your running containers.

If no containers are running, you'll see the column headings without any container entries:

```text
CONTAINER ID   IMAGE   COMMAND   CREATED   STATUS   PORTS   NAMES
```

This is normal if you've only run the `hello-world` container.

**Why isn't `hello-world` listed?**

The `hello-world` container executes a short program, displays a confirmation message, and then stops automatically.

Since `docker ps` only displays running containers by default, the stopped container does not appear.

> **Tip:** `docker ps` is an alias for `docker container ls`. Both commands produce the same results.

## Step 2: View all containers

To display both running and stopped containers, add the `-a` option:

```bash
docker ps -a
```

The `-a` flag stands for `--all`.

**Expected result:**

Docker displays all containers that have not been removed, including your previous `hello-world` container.

Example output:

```text
CONTAINER ID   IMAGE         STATUS                     NAMES
a1b2c3d4e5f6   hello-world   Exited (0) 5 minutes ago   hopeful_morse
```

*Example output simplified for readability. Your container ID, name, and timestamps will differ.*

Notice the `STATUS` column.

The value `Exited (0)` means that the container's main process finished with exit code `0`, which normally indicates successful execution.

The container still exists in Docker, even though it is no longer running.

### What's the difference between `docker ps` and `docker ps -a`?

| Command | What it displays | When to use it |
|---|---|---|
| `docker ps` | Running containers only | Check which containers are currently active. |
| `docker ps -a` | All containers, including stopped ones | Find containers that have finished or stopped. |

## Step 3: Understand the container information

By default, Docker displays several columns describing each container.

| Column | Description |
|---|---|
| `CONTAINER ID` | A unique identifier assigned to the container. |
| `IMAGE` | The image used to create the container. |
| `COMMAND` | The command configured to run inside the container. |
| `CREATED` | How long ago the container was created. |
| `STATUS` | The container's current state and additional status information. |
| `PORTS` | Port information, including published host ports when configured. |
| `NAMES` | The container's assigned name, which can be used instead of its ID. |

### Understand common container states

A container's status tells you what is happening to it.

| Status | Meaning |
|---|---|
| `Created` | The container has been created but has not started. |
| `Up` | The container is running. |
| `Exited` | The container's main process has finished or the container has been stopped. |
| `Paused` | The container's processes are temporarily paused. |
| `Restarting` | Docker is attempting to restart the container according to its restart policy. |

Other states, such as `Removing` and `Dead`, may also appear.

> **Important:** A stopped container is not necessarily a failed container. For example, `hello-world` is expected to exit after completing its task.

## Step 4: Filter containers by status

If you have many containers, filtering helps you find the ones you're interested in.

To display only stopped containers with an `exited` state, enter:

```bash
docker ps -a --filter "status=exited"
```

**Expected result:** Docker displays containers whose current state is `exited`.

Your `hello-world` container should appear in the results, provided it has not been removed.

To display only running containers, enter:

```bash
docker ps --filter "status=running"
```

You can also search for containers using part of their name:

```bash
docker ps -a --filter "name=hello"
```

This example only returns containers whose names match `hello`. It does not search their image names.

For additional filtering options, see the [[Docker container listing reference](https://docs.docker.com/reference/cli/docker/container/ls/)](https://docs.docker.com/reference/cli/docker/container/ls/).

## Step 5: Inspect a specific container

Sometimes, the information displayed by `docker ps -a` isn't enough.

For example, you may want to check a container's exact state, configuration, or exit code.

Use the following command:

```bash
docker inspect CONTAINER
```

Replace `CONTAINER` with the container's actual name or ID.

For example:

```bash
docker inspect a1b2c3d4e5f6
```

**Expected result:** Docker displays detailed information in JSON format.

To display only the container's current state, you can use:

```bash
docker inspect --format '{{.State.Status}}' CONTAINER
```

For a stopped `hello-world` container, the expected output is:

```text
exited
```

> **Tip:** The `docker inspect` command provides more detailed information than `docker ps`, but its full output can be extensive. Use the `--format` option when you only need a specific value.

## Step 6: Check the container's output

If a container has stopped and you want to understand what happened, you can review its available logs.

Enter:

```bash
docker logs CONTAINER
```

Replace `CONTAINER` with the name or ID of your `hello-world` container.

**Expected result:**

Docker displays the messages produced by the container, including:

```text
Hello from Docker!
```

This helps confirm that the container executed its program successfully.

For other applications, logs may contain startup messages, warnings, or errors that help explain unexpected behavior.

> **Note:** The availability and content of container logs depend on how the application produces output and how Docker logging is configured.

## Troubleshooting common issues

| Problem | Possible cause | What to do |
|---|---|---|
| `docker ps` shows no containers | No containers are currently running. | Use `docker ps -a` to include stopped containers. |
| `hello-world` is not listed | The container may have been removed or was never created. | Run `docker run hello-world` and check again. |
| `docker inspect` returns `No such object` | The container name or ID may be incorrect, or the container no longer exists. | Use `docker ps -a` to confirm its identifier. |
| `docker logs` returns `No such container` | The specified container cannot be found. | Check the container name or ID using `docker ps -a`. |
| Cannot connect to the Docker daemon | Docker Engine is not running or cannot be accessed. | Start Docker Desktop or Docker Engine and retry the command. |

## Check your progress

Before moving to the next tutorial, confirm that you can:

- [ ] Use `docker ps` to list running containers.
- [ ] Use `docker ps -a` to display all containers.
- [ ] Identify a container's name, ID, and status.
- [ ] Explain the difference between `Up` and `Exited`.
- [ ] Filter containers by status.
- [ ] Use `docker inspect` to check a container's state.
- [ ] Use `docker logs` to view a container's output.

## What's next?

You now know how to identify containers, understand their status, and retrieve information about them.

In the next tutorial, **Open a containerized website**, you'll learn how to run a web server inside a Docker container and access it through your browser.

**Next:** Open a containerized website

## Related documentation

- [[Docker container ls](https://docs.docker.com/reference/cli/docker/container/ls/)](https://docs.docker.com/reference/cli/docker/container/ls/)
- [[Docker container inspect](https://docs.docker.com/reference/cli/docker/container/inspect/)](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [[Docker container logs](https://docs.docker.com/reference/cli/docker/container/logs/)](https://docs.docker.com/reference/cli/docker/container/logs/)
- [[Docker container run](https://docs.docker.com/reference/cli/docker/container/run/)](https://docs.docker.com/reference/cli/docker/container/run/)