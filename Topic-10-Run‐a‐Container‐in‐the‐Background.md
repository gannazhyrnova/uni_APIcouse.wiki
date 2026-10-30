# Run a Container in the Background

## Overview

This guide explains how to run Docker containers in detached mode using the `-d` flag, allowing them to execute in the background.

---
## Prerequisites
Before starting, ensure you have:

* Docker installed and running on your system.
* A Docker image available locally or on Docker Hub (for example, `nginx`).
---
## Step-by-Step Instructions
### Step 1: Run a Container in Detached Mode
Use the `-d` flag with the `run` command to start a container in the background (detached mode):

```bash
docker run -d nginx
```
---

 ### Step 2: Verify the Running Container 

To check that your container is running in the background, use the `docker ps` command:

```bash

docker ps 

``` 
This will display a table showing active containers, 
including their Container ID, Image, Command, Created time, Status, Ports, and Names.


---
### Step 3: View Container Logs
Even though the container is running in the background, you can still view its standard output by using the `docker logs` command followed by your container's ID or name:
```bash
docker logs <container_id_or_name>
```
This displays the container's logs (such as Nginx access and error logs), which is helpful for debugging when the container runs in the background.

---

### Step 4: Stop the Background Container
To stop a running container, use the `docker stop` command followed by your container's ID or name: 
```bash
docker stop <container_id_or_name>
```
This will normally stop the running container and output its ID or name once it has successfully shut down.

---

## Topic 10: Removing and Cleaning Up Containers
Once a container is stopped, it still exists on your system unless you explicitly remove it. Cleaning up unused containers saves storage space and keeps your environment organized.

### Step 1: Remove a Stopped Container
To remove a stopped container, use the `docker rm` command followed by the container's ID or name:
```bash
docker rm <container_id_or_name>
```
This deletes the stopped container from your system. Note that you cannot remove a running container with this command unless you stop it first or use the force flag.

---

### Step 2: Remove All Stopped Containers at Once
If you have multiple stopped containers accumulating on your system, you can remove all of them at once using the container prune command:

```bash
docker container prune
```

Docker will ask you to confirm this action (y/N). Once confirmed, it deletes all stopped containers and displays a list of the removed container IDs along with the total disk space reclaimed.

---
### Step 3: Force Remove a Running Container

If a container is currently running and you need to remove it immediately without stopping it first, you can use the force flag with the remove command:

```bash
docker rm -f <container_id_or_name>
```

This command stops the container (if it is running) and immediately removes it from your system in one step. Use with caution, as it gives running processes no chance to shut down gracefully.

---

## Summary & Conclusion

In this module, you learned the foundational commands for managing Docker containers throughout their life cycle:

* **Stopping Containers:** Safely halt execution with `docker stop`.
* **Removing Individual Containers:** Clean up specific stopped containers using `docker rm`.
* **Bulk Cleanup:** Reclaim disk space by purging all stopped containers with `docker container prune`.
* **Forced Removal:** Immediately terminate and delete running containers when necessary using `docker rm -f`.

With these core commands, you have full control over container creation, execution, and cleanup, ensuring an efficient and organized local environment.






