# Run your first container

Run the `hello-world` image to check that Docker can create a container and execute its program.

The program prints a confirmation message and exits. You do not need to write code, publish ports, or open a browser.

**Estimated time:** 5–10 minutes, depending on image download speed.

## Before you begin

Complete [Prepare your environment](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-04.-Prepare-your-environment).

Make sure:

- Docker Desktop or standalone Docker Engine is installed.
- Docker Engine is running and accessible from your terminal.
- Your computer can access Docker Hub if the image is not already available locally.
- On Windows, Docker Desktop is using Linux containers for consistency with this course.

Use PowerShell on Windows or a terminal on macOS or Linux. The commands below work in all three environments.

Run:

```console
docker info
```

**Expected result:** The command returns server information without connection errors.

If you use Docker Desktop, keep it running throughout the exercise. If you use standalone Docker Engine on Linux, make sure its service is running.

## Step 1: Understand the image and container

An **image** packages the files and configuration used to create a container.

A **container** is an instance created from an image. Its main process determines how long it runs.

The `hello-world` image contains a small program that prints a message and finishes. Its container is therefore expected to stop automatically.

## Step 2: Run the image

Enter:

```console
docker run hello-world
```

Docker creates and starts a new container. Under the default pull policy, it downloads the image if the required image is not available locally.

Because the command does not specify an image tag, Docker uses `latest`. This means the command uses `hello-world:latest`; it does not mean Docker always checks for and downloads the newest version.

**Expected result:** Your terminal displays:

```text
Hello from Docker!
```

Additional explanatory text follows. Download progress may appear first if Docker needs to retrieve the image.

When the program finishes, your terminal prompt returns.

### Understand the command

| Element | Purpose |
|---|---|
| `docker` | Invokes the Docker CLI. |
| `run` | Creates and starts a new container. |
| `hello-world` | Identifies the image; the default tag is `latest`. |

The command runs in the foreground, so Docker sends the program’s output to your terminal.

### What does this verify?

The message confirms that the CLI can communicate with Docker Engine and that the engine can execute this image.

If Docker downloaded the image during the exercise, it also demonstrates access to that image on Docker Hub. If Docker reused a local image, the exercise does not test registry connectivity.

This is a basic installation check. It does not verify every Docker feature or application requirement.

## Step 3: Find the stopped container

Run:

```console
docker ps -a
```

Look for a row whose `IMAGE` column contains `hello-world`.

**Example output, with only selected columns shown:**

```text
CONTAINER ID   IMAGE         STATUS
a1b2c3d4e5f6   hello-world   Exited (0) 10 seconds ago
```

Your output will include additional columns. IDs, names, and times will differ.

| Column | Meaning |
|---|---|
| `CONTAINER ID` | Identifies the container. |
| `IMAGE` | Identifies the image used to create it. |
| `STATUS` | Shows its state and, for an exited container, its exit code. |
| `NAMES` | Shows its assigned name. Docker generates one when you do not specify a name. |

For this exercise, `Exited (0)` means the program finished with exit code `0`, conventionally indicating success.

> **Note:** `docker ps` shows running containers by default. Use `docker ps -a` to include this stopped container.

Docker retains the stopped container because the command did not request automatic removal.

## Step 4: Create another container from the same image

Run the command again:

```console
docker run hello-world
```

**Expected result:** The confirmation message appears again.

Docker normally reuses the local image, but creates a new container with a different ID and name.

Run:

```console
docker ps -a
```

Find the two containers created during this exercise. If you previously ran the example, additional `hello-world` containers may appear.

This shows that one image can create multiple containers.

### Creating versus restarting

| Command | Result |
|---|---|
| `docker run hello-world` | Creates a new container and runs its program. |
| `docker start -a CONTAINER` | Starts an existing stopped container and displays its output. |

In the second command, replace `CONTAINER` with an actual name or ID from `docker ps -a`. Do not enter the word `CONTAINER` literally.

Restarting the existing `hello-world` container makes it print its message and exit again. You don't need to do this optional step to complete the tutorial.

## Troubleshooting

| Problem | What to check |
|---|---|
| The `docker` command is not recognized. | Reopen your terminal and check the CLI installation. |
| The CLI cannot connect to Docker Engine. | Start Docker Desktop or the standalone engine service. Check that the CLI targets the intended environment. |
| The image cannot be downloaded. | Read the exact error. Check internet access, proxy settings, registry authentication, or download limits as applicable. |
| Docker reports no compatible image or an operating-system mismatch. | Confirm that the engine platform is compatible. On Windows, use Linux containers for this course. |
| Access to the Docker socket is denied on standalone Linux Engine. | Review the Linux post-installation guidance. Do not make the socket publicly writable. |
| The container is missing from `docker ps`. | This is expected after the program finishes. Use `docker ps -a`. |
| The confirmation message does not appear, or the exit code is nonzero. | Review the original error and inspect the container logs if it exists. |

To read logs for an existing container:

```console
docker logs CONTAINER
```

Replace `CONTAINER` with its name or ID.

For the intended Docker environment, you can inspect the available contexts with:

```console
docker context ls
```

The selected context is marked with an asterisk (`*`).

## Check your progress

- [ ] `docker info` returns server information.
- [ ] `docker run hello-world` prints the confirmation message.
- [ ] I can find the stopped container using `docker ps -a`.
- [ ] I understand why this container exits successfully.
- [ ] I understand that repeating `docker run` creates another container.
- [ ] I can distinguish an image from a container.

The stopped containers can remain available for the next tutorial.

## Next steps

Continue to [View running and stopped containers](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-6-%E2%80%90-View-running-and-stopped-containers) to explore container states and listing commands.

## Sources

Adapted and expanded for this course project from:

- [hello-world Docker Official Image](https://hub.docker.com/_/hello-world)
- [Run a container](https://docs.docker.com/reference/cli/docker/container/run/)
- [List containers](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Start a stopped container](https://docs.docker.com/reference/cli/docker/container/start/)
- [Read container logs](https://docs.docker.com/reference/cli/docker/container/logs/)
- [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)