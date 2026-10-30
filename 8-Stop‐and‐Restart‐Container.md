
# How to Stop and Restart a Container


## Overview
This guide explains how to gracefully stop and restart running Docker containers using the command-line interface (CLI).

## Prerequisites
Before starting, ensure you have:
* Docker installed and running.
* The active ID or name of the container you want to stop (you can find this by running `docker ps`).

---


## Step-by-Step Instructions


### Step 1: Find Your Container
Run the following command to see all currently running containers and locate your target container's name or ID:
```bash
docker ps
```

### Step 2: Stop the Container
Send a stop signal to your container so it shuts down safely:

```bash
docker stop <container_name_or_id>
```
> **Tip:** Replace `<container_name_or_id>` with your actual container name or ID (for example, `docker stop web_server_01`).

### Step 3: Restart the Container
If you need to reboot a stopped or running container, execute:
```bash
docker restart <container_name_or_id>
```
---
## Verification
To confirm that your container stopped or restarted successfully:
1. Run `docker ps -a` to view all containers.
2. Check the **STATUS** column to confirm it shows as `Exited` (for stopped containers) or `Up` (for restarted containers).

