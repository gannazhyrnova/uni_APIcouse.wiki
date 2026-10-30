## Topic 09: Assigning a Custom Container Name

By default, Docker automatically generates a random, quirky name for your containers (like `zen_lovelace` or `boring_wozniak`). To make your containers much easier to identify and manage, you can assign a custom name using the `--name` flag when you start a container:

```bash

docker run --name my-web-server -d nginx
```

This command starts an Nginx container in detached mode (`-d`) and explicitly assigns it the name `my-web-server`. Instead of dealing with random strings, you can now reference this container by its custom name in subsequent commands like `docker stop my-web-server` or `docker logs my-web-server`.

---
