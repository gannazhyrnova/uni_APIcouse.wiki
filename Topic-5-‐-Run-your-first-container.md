# Run your first container

Now that Docker is installed and running, you're ready to launch your first container.

In this tutorial, you'll use the Docker command-line interface (CLI) to run a simple container and understand what happens when Docker executes it.

You don't need to write any code or configure an application. Docker provides a lightweight image called `hello-world` specifically designed to test your installation.

**Estimated time:** 5–10 minutes.

## Before you begin

Make sure you have:

- Completed the [Prepare your environment](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-4-%E2%80%90-Prepare-your-environment) tutorial.
- Installed Docker Desktop or Docker Engine.
- Started Docker Engine.
- Opened a terminal.
- An internet connection to download the container image if it is not already available locally.

To confirm that Docker Engine is accessible, run:

```bash
docker info
```

**Expected result:** The command displays information about your Docker environment, including a `Server` section.

If you receive a connection error, return to the [Prepare your environment](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-4-%E2%80%90-Prepare-your-environment) tutorial before continuing.

## Step 1: Understand what you're about to run

Before entering your first command, it's helpful to understand two essential Docker concepts:

- **Image:** A packaged set of files, software, and instructions used to create containers.
- **Container:** An instance of an image that can execute a process in an isolated environment.

Think of an image as a reusable template and a container as an instance created from that template.

For this tutorial, you'll use the `hello-world` image.

Unlike a web server or database, the `hello-world` container performs only one task: it displays a confirmation message and then exits.

> **Good to know:** A container does not need to run continuously to be successful. Some containers execute a task and stop as soon as that task is complete.

## Step 2: Run your first container

Open your terminal and enter:

```bash
docker run hello-world
```

Press **Enter** to execute the command.

Docker will automatically:

1. Look for the `hello-world` image on your computer.
2. Download the image from Docker Hub if it is not available locally.
3. Create a new container from the image.
4. Start the container and execute its program.
5. Display the program's output in your terminal.

**Expected result:**

Your terminal displays a message beginning with:

```text
Hello from Docker!
```

The message confirms that your Docker installation can successfully run a container.

If this is your first time using the image, you may also see download messages before the confirmation appears.

> **Note:** Docker downloads the image only when needed under the default pull policy. If the image is already available locally, Docker can reuse it.

### What does `docker run hello-world` mean?

Let's break down the command:

| Command element | Meaning |
|---|---|
| `docker` | Invokes the Docker command-line interface. |
| `run` | Creates and starts a new container from an image. |
| `hello-world` | Specifies the image used to create the container. |

The general command structure is:

```bash
docker run IMAGE
```

You can add options to customize how a container runs, but they are not necessary for this first example.

For more details, see the [Docker run command reference](https://docs.docker.com/reference/cli/docker/container/run/).

## Step 3: Understand the result

If you see `Hello from Docker!`, your first container has executed successfully.

But what happened behind the scenes?

The Docker CLI sent a request to Docker Engine, which created and started a container from the `hello-world` image.

The container then executed its program and sent the confirmation message to your terminal.

Once the program finished, the container stopped automatically.

The process can be summarized as follows:

```text
Docker CLI
    |
    | docker run hello-world
    v
Docker Engine
    |
    | Finds or downloads the image
    v
hello-world image
    |
    | Creates and starts a container
    v
Container executes its program
    |
    | Prints "Hello from Docker!"
    v
Container exits
```

**Important:** The container stopping after displaying its message is expected behavior. It does not indicate an error.

This happens because the container's main process has completed its task.

## Step 4: Verify that your container was created

Now that the command has finished, you can check whether Docker recorded the container.

Enter:

```bash
docker ps -a
```

This command lists all containers, including those that have stopped.

Look for a row containing the `hello-world` image.

**Example output (simplified):**

```text
CONTAINER ID   IMAGE         STATUS
a1b2c3d4e5f6   hello-world   Exited (0)
```

Your container ID and other output details will differ.

### How to read the result

| Column | What it tells you |
|---|---|
| `CONTAINER ID` | A unique identifier assigned to the container. |
| `IMAGE` | The image used to create the container. |
| `STATUS` | Whether the container is running, stopped, or in another state. |

For this example, `Exited (0)` indicates that the container's main process completed with exit code `0`, which conventionally means success.

> **Tip:** The command `docker ps` displays running containers by default. Since `hello-world` stops immediately after printing its message, you generally won't see it in that list. Use `docker ps -a` to include stopped containers.

You'll explore these commands in more detail in the next tutorial, **View running and stopped containers**.

## Step 5: Run the container again

Let's repeat the process to see how Docker behaves when the image is already available locally.

Enter:

```bash
docker run hello-world
```

**Expected result:** The confirmation message appears again.

This time, Docker should not need to download the image if it is already stored locally.

Notice that Docker creates a **new container** each time you execute `docker run`.

The previous container is not restarted or replaced.

This illustrates an important distinction:

- An image can be reused to create multiple containers.
- Each container has its own identifier and lifecycle.

You have now created two separate containers from the same `hello-world` image.

## Troubleshooting common issues

If your container doesn't run as expected, check the following problems and solutions.

| Problem | Possible cause | What to do |
|---|---|---|
| `docker: command not found` | The Docker CLI is not installed or is not accessible from your terminal. | Check the Docker installation and restart your terminal. |
| Cannot connect to the Docker daemon | Docker Engine is not running or the CLI cannot access it. | Start Docker Desktop or Docker Engine, then retry the command. |
| Image download fails | Your internet connection, network configuration, or access to Docker Hub may be preventing the download. | Check your connection and review any proxy, firewall, or registry error messages. |
| Permission denied when connecting to the Docker daemon | Your user account may not have permission to access Docker Engine. | On Linux, review the [post-installation instructions](https://docs.docker.com/engine/install/linux-postinstall/). |
| The container disappears from the running container list | The `hello-world` program has finished executing. | This is expected. Use `docker ps -a` to find the stopped container. |

### What if the container exits immediately?

For this tutorial, that's normal.

The `hello-world` image is designed to display a message and exit.

Other containers, such as those running web servers, usually continue running while their main process remains active.

You'll learn how to work with a running web application in **Open a containerized website**.

## Check your progress

Before moving to the next tutorial, confirm that you can complete the following tasks:

- [ ] Run `docker run hello-world` successfully.
- [ ] Identify the `Hello from Docker!` confirmation message.
- [ ] Explain the difference between an image and a container.
- [ ] Understand why the `hello-world` container stops automatically.
- [ ] Use `docker ps -a` to locate your stopped container.
- [ ] Understand that running `docker run` again creates a new container.

If you completed these steps, congratulations! You've successfully run your first Docker container.

## What's next?

You've learned how to create and execute a container using the Docker CLI.

Next, you'll explore how to identify running and stopped containers and understand the information Docker provides about their state.

**Next:** [Topic 6 - View running and stopped containers](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-6-%E2%80%90-View-running-and-stopped-containers)

## Related documentation

- [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
- [Run your first container – Docker Learn](https://docs.docker.com/learn/content/run-your-first-container/)
- [Docker run command reference](https://docs.docker.com/reference/cli/docker/container/run/)
- [Docker container listing reference](https://docs.docker.com/reference/cli/docker/container/ls/)
- [Docker Hub](https://hub.docker.com/)
