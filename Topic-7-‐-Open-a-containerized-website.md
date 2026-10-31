<html><head></head><body><h1><span>Open a containerized website</span></h1><p><span>You have already learned how to run a Docker container and check its status. Now, you'll use Docker to launch a web application and open it in your browser.</span></p><p><span>In this tutorial, you'll run a ready-made website inside a container, publish its port, and verify that you can access it from your computer.</span></p><p><strong><span>Estimated time:</span></strong><span> 5–10 minutes.</span></p><h2><span>Before you begin</span></h2><p><span>Make sure you have:</span></p><ul><li><p><span>Completed the previous tutorials on running and viewing containers.</span></p></li><li><p><span>Installed Docker Desktop or Docker Engine.</span></p></li><li><p><span>Started Docker Engine.</span></p></li><li><p><span>Opened a terminal.</span></p></li><li><p><span>An internet connection to download the image.</span></p></li></ul><blockquote><p><strong><span>Note:</span></strong><span> You don't need to create a website or write any code. This tutorial uses the </span><code><span>docker/welcome-to-docker</span></code><span> image, which includes a ready-to-run web application.</span></p></blockquote><h2><span>Step 1: Understand how to access a containerized website</span></h2><p><span>Containers run in isolated environments. This means that a web server running inside a container is not automatically accessible through your computer's browser.</span></p><p><span>To access it, you need to </span><strong><span>publish a container port</span></strong><span>.</span></p><p><span>A port is a numbered communication endpoint that applications use to receive network connections.</span></p><p><span>Docker allows you to map a port on your computer (the </span><em><span>host</span></em><span>) to a port inside the container.</span></p><p><span>For example:</span></p><pre><code><span>Your browser
     |
     v
127.0.0.1:8080
     |
     | Port mapping
     v
Docker container
     |
     v
Port 80 (web server)</span></code></pre><p><span>In this example:</span></p><ul><li><p><strong><span>127.0.0.1</span></strong><span> refers to your local computer.</span></p></li><li><p><strong><span>8080</span></strong><span> is the host port used by your browser.</span></p></li><li><p><strong><span>80</span></strong><span> is the port on which the web server listens inside the container.</span></p></li></ul><p><span>Docker forwards requests received on the published host port to the container's web server.</span></p><h2><span>Step 2: Start the web container</span></h2><p><span>Open your terminal and enter:</span></p><pre><code><span>docker run -d --name my-first-website -p 127.0.0.1:8080:80 docker/welcome-to-docker</span></code></pre><p><span>Press </span><strong><span>Enter</span></strong><span> to execute the command.</span></p><p><span>Docker will:</span></p><ol start="1"><li><p><span>Find the </span><code><span>docker/welcome-to-docker</span></code><span> image locally or download it if needed.</span></p></li><li><p><span>Create a container named </span><code><span>my-first-website</span></code><span>.</span></p></li><li><p><span>Start the container in the background.</span></p></li><li><p><span>Publish the container's port </span><code><span>80</span></code><span> on your computer's port </span><code><span>8080</span></code><span>.</span></p></li></ol><p><strong><span>Expected result:</span></strong><span> Docker displays a long container ID.</span></p><p><span>Unlike the </span><code><span>hello-world</span></code><span> example, this container is designed to keep running so that it can respond to requests from your browser.</span></p><h3><span>Understand the command</span></h3>
Command element | Meaning
-- | --
docker run | Creates and starts a new container.
-d | Runs the container in detached mode (in the background).
--name my-first-website | Assigns a recognizable name to the container.
-p 127.0.0.1:8080:80 | Maps port 8080 on your local computer to port 80 inside the container.
docker/welcome-to-docker | Specifies the image containing the website.

<h2><span>Check your progress</span></h2><p><span>Before finishing, confirm that you can:</span></p><ul><li><span><input></span><div><p><span>Explain why a containerized website needs a published port.</span></p></div></li><li><span><input></span><div><p><span>Identify the host port and container port in a Docker command.</span></p></div></li><li><span><input></span><div><p><span>Start a web container using </span><code><span>docker run</span></code><span>.</span></p></div></li><li><span><input></span><div><p><span>Verify the container's status using </span><code><span>docker ps</span></code><span>.</span></p></div></li><li><span><input></span><div><p><span>Open the website at </span><code><span>http://localhost:8080</span></code><span>.</span></p></div></li><li><span><input></span><div><p><span>Stop the container when you're finished.</span></p></div></li></ul><h2><span>What's next?</span></h2><p><span>You've successfully launched a website inside a Docker container and accessed it through your browser.</span></p><p><span>You now know how to prepare a Docker environment, run containers, inspect their status, and access a containerized web application.</span></p><p><span>You can continue exploring Docker by learning how to stop and restart containers, assign names, and configure container settings.</span></p><h2><span>Related documentation</span></h2><ul><li><p><a href="https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/"><span>Publishing and exposing ports</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/run/"><span>Docker run command reference</span></a></p></li><li><p><a href="https://docs.docker.com/engine/network/port-publishing/"><span>Port publishing and mapping</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/ls/"><span>Docker container listing reference</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/container/stop/"><span>Docker container stop</span></a></p></li></ul></body></html># Open a containerized website

You have already learned how to run a Docker container and check its status. Now, you'll use Docker to launch a web application and open it in your browser.

In this tutorial, you'll run a ready-made website inside a container, publish its port, and verify that you can access it from your computer.

**Estimated time:** 5–10 minutes.

## Before you begin

Make sure you have:

- Completed the previous tutorials on running and viewing containers.
- Installed Docker Desktop or Docker Engine.
- Started Docker Engine.
- Opened a terminal.
- An internet connection to download the image.

> **Note:** You don't need to create a website or write any code. This tutorial uses the `docker/welcome-to-docker` image, which includes a ready-to-run web application.

## Step 1: Understand how to access a containerized website

Containers run in isolated environments. This means that a web server running inside a container is not automatically accessible through your computer's browser.

To access it, you need to **publish a container port**.

A port is a numbered communication endpoint that applications use to receive network connections.

Docker allows you to map a port on your computer (the *host*) to a port inside the container.

For example:

```text
Your browser
     |
     v
127.0.0.1:8080
     |
     | Port mapping
     v
Docker container
     |
     v
Port 80 (web server)
```

In this example:

- **127.0.0.1** refers to your local computer.
- **8080** is the host port used by your browser.
- **80** is the port on which the web server listens inside the container.

Docker forwards requests received on the published host port to the container's web server.

## Step 2: Start the web container

Open your terminal and enter:

```bash
docker run -d --name my-first-website -p 127.0.0.1:8080:80 docker/welcome-to-docker
```

Press **Enter** to execute the command.

Docker will:

1. Find the `docker/welcome-to-docker` image locally or download it if needed.
2. Create a container named `my-first-website`.
3. Start the container in the background.
4. Publish the container's port `80` on your computer's port `8080`.

**Expected result:** Docker displays a long container ID.

Unlike the `hello-world` example, this container is designed to keep running so that it can respond to requests from your browser.

### Understand the command

| Command element | Meaning |
|---|---|
| `docker run` | Creates and starts a new container. |
| `-d` | Runs the container in detached mode (in the background). |
| `--name my-first-website` | Assigns a recognizable name to the container. |
| `-p 127.0.0.1:8080:80` | Maps port 8080 on your local computer to port 80 inside the container. |
| `docker/welcome-to-docker` | Specifies the image containing the website. |

> **Security tip:** Specifying `127.0.0.1` limits the published port to your local computer in a standard Docker setup. Without an explicit host address, Docker normally publishes ports on all host interfaces, potentially making the application accessible to other devices.

## Step 3: Verify that the container is running

Before opening your browser, check the container's status.

Enter:

```bash
docker ps
```

**Expected result:**

The output should contain a row similar to this simplified example:

```text
IMAGE                      STATUS        PORTS                      NAMES
docker/welcome-to-docker   Up 10 seconds 127.0.0.1:8080->80/tcp    my-first-website
```

Check that:

- The `STATUS` column begins with `Up`.
- The `PORTS` column shows `127.0.0.1:8080->80/tcp`.
- The `NAMES` column contains `my-first-website`.

These details confirm that the container is running and that Docker has configured the requested port mapping.

> **Tip:** If the container doesn't appear, use `docker ps -a` to check whether it has stopped.

## Step 4: Open the website in your browser

Open your preferred web browser.

In the address bar, enter:

```text
http://localhost:8080
```

Press **Enter**.

**Expected result:** The Docker welcome website appears in your browser.

You've successfully accessed a web application running inside a Docker container!

### Why does localhost work?

`localhost` is a hostname that refers to your own computer.

In this tutorial, your browser connects to port `8080` on your computer. Docker then forwards the request to port `80` inside the container, where the web server responds.

The website runs inside the container, but you access it through your computer's browser.

## Step 5: Stop the web container

When you've finished exploring the website, you can stop the container.

Enter:

```bash
docker stop my-first-website
```

**Expected result:**

Docker displays the container name:

```text
my-first-website
```

Refresh the website in your browser.

The page should no longer load because the container's web server is no longer running.

> **Note:** Stopping a container does not remove it. You can find it using `docker ps -a` and restart it later with `docker start my-first-website`.

## Troubleshooting common issues

| Problem | Possible cause | What to do |
|---|---|---|
| The browser cannot open the website | The container may not be running. | Run `docker ps -a` and check its status. |
| Port 8080 is already in use | Another application or container is using the host port. | Stop the conflicting service or choose another host port, such as `8081`, and update the browser address accordingly. |
| Docker reports that the container name is already in use | A container named `my-first-website` already exists. | Reuse it with `docker start my-first-website`, or choose a different name for a new container. |
| The image cannot be downloaded | Docker cannot reach the image registry. | Check your internet connection and review any network or registry error messages. |
| The container stops unexpectedly | The web server may have encountered an error. | Run `docker logs my-first-website` to review the available output. |

## Check your progress

Before finishing, confirm that you can:

- [ ] Explain why a containerized website needs a published port.
- [ ] Identify the host port and container port in a Docker command.
- [ ] Start a web container using `docker run`.
- [ ] Verify the container's status using `docker ps`.
- [ ] Open the website at `http://localhost:8080`.
- [ ] Stop the container when you're finished.

## What's next?

You've successfully launched a website inside a Docker container and accessed it through your browser.

You now know how to prepare a Docker environment, run containers, inspect their status, and access a containerized web application.

You can continue exploring Docker by learning how to stop and restart containers, assign names, and configure container settings.

## Related documentation

- [[Publishing and exposing ports](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)](https://docs.docker.com/get-started/docker-concepts/running-containers/publishing-ports/)
- [[Docker run command reference](https://docs.docker.com/reference/cli/docker/container/run/)](https://docs.docker.com/reference/cli/docker/container/run/)
- [[Port publishing and mapping](https://docs.docker.com/engine/network/port-publishing/)](https://docs.docker.com/engine/network/port-publishing/)
- [[Docker container listing reference](https://docs.docker.com/reference/cli/docker/container/ls/)](https://docs.docker.com/reference/cli/docker/container/ls/)
- [[Docker container stop](https://docs.docker.com/reference/cli/docker/container/stop/)](https://docs.docker.com/reference/cli/docker/container/stop/)