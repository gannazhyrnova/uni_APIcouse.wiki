# Assign a container name

Assign a recognizable name to a container so you can identify it and use commands without copying its ID.

In this tutorial, you will name a new container, use its name, and rename it.

**Estimated time:** 5–10 minutes.

## Before you begin

You need:

- Docker Engine running and accessible from your terminal.
- Internet access if the `hello-world` image is unavailable locally.
- Unused container names: `naming-demo` and `naming-demo-renamed`.

The examples use `hello-world` to avoid running another web server or occupying a host port.

## Understand names and IDs

| Identifier | Example | Purpose |
|---|---|---|
| Image reference | `hello-world:latest` | Identifies the image used to create a container. |
| Container name | `naming-demo` | Provides a recognizable name for a particular container. |
| Container ID | A Docker-generated identifier | Identifies the container independently of its name. |

One image can create multiple containers. Each container has its own name and ID.

If you do not specify a name, Docker generates one.

## Step 1: Choose an available name

Use a short name that describes the container’s purpose.

For consistent naming in this course:

- Begin with a lowercase letter.
- Use lowercase letters, digits, and hyphens.
- Avoid spaces.
- Use a purpose or environment suffix when helpful.

Examples include `demo-web`, `test-database`, and `naming-demo`.

These are recommended conventions, not Docker’s complete naming rules.

Check existing containers:

```console
docker ps -a
```

Look in the `NAMES` column.

> **Important:** A name must be unique within the Docker Engine you are using. A stopped container still reserves its name. Separate engines can have containers with the same name.

## Step 2: Assign a name during creation

Run:

```console
docker run --name naming-demo hello-world
```

Place `--name` before the image reference.

| Element | Meaning |
|---|---|
| `docker run` | Creates and starts a new container. |
| `--name naming-demo` | Assigns the container name. |
| `hello-world` | Selects the image. |

**Expected result:** The program prints `Hello from Docker!` and exits.

The stopped container retains its assigned name.

## Step 3: Verify the name

Run:

```console
docker container inspect --format "{{.Name}}" naming-demo
```

**Expected output:**

```text
/naming-demo
```

Docker’s inspection output includes a leading slash. In normal commands, use `naming-demo` without that slash.

You can also find the name in:

```console
docker ps -a
```

## Step 4: Use the name in commands

Read the container’s output:

```console
docker logs naming-demo
```

Start the same stopped container and display its output:

```console
docker start -a naming-demo
```

**Expected result:** The confirmation message appears again, and the container exits.

This starts the existing container. It does not create another one.

Running the original `docker run --name naming-demo hello-world` command again would attempt to create a new container with an occupied name.

## Step 5: Rename the container

Check that `naming-demo-renamed` is not already used, then run:

```console
docker rename naming-demo naming-demo-renamed
```

Renaming normally produces no output on success.

Verify:

```console
docker container inspect --format "{{.Name}}" naming-demo-renamed
```

**Expected output:**

```text
/naming-demo-renamed
```

Use the new name in subsequent commands:

```console
docker logs naming-demo-renamed
```

Renaming changes the name, not the container ID or image. It does not recreate or restart the container.

Update scripts or instructions that refer to the old name.

## Container names and hostnames

A container name is not the same as its internal hostname. Assigning `--name` does not automatically change that hostname.

A recognizable name also does not publish ports or create a browser address. Network access requires appropriate networking configuration.

## Troubleshooting

| Problem | What to do |
|---|---|
| Docker reports that the name is already in use. | Check `docker ps -a`, including stopped containers. Choose another name or reuse the intended existing container. |
| Docker rejects the name. | Try the recommended format, such as `naming-demo-2`. |
| Docker reports `No such container`. | Check the spelling, whether it was renamed or removed, and the Docker context you're using. |
| Commands using the old name fail after renaming. | Use the new name or the unchanged container ID. |
| The example container is absent from `docker ps`. | It has exited normally. Use `docker ps -a`. |

Don't delete an unfamiliar container just to free its name.

## Check your progress

- [ ] Distinguish an image reference, container name, and container ID.
- [ ] Assign a name with `--name`.
- [ ] Verify and use the assigned name.
- [ ] Explain why stopped containers can cause naming conflicts.
- [ ] Rename a container and use its new name.

## Sources

Adapted and expanded for this course project from:

- [Running containers: Container identification](https://docs.docker.com/engine/containers/run/#container-identification)
- [Run a container](https://docs.docker.com/reference/cli/docker/container/run/)
- [Rename a container](https://docs.docker.com/reference/cli/docker/container/rename/)
- [Inspect a container](https://docs.docker.com/reference/cli/docker/container/inspect/)
- [Start a container](https://docs.docker.com/reference/cli/docker/container/start/)