## Topic 11: Setting Environment Variables
To configure environment variables inside your running container or to overwrite variables defined within an image's Dockerfile, you can use the `-e`, `--env`, or `--env-file` flags:

```bash
docker run --env VAR1=value1 --env VAR2=value2 ubuntu env | grep VAR
```

---

```text
VAR1=value1
VAR2=value2
```

---

You can also pass variables directly from your local shell environment without specifying their values inline:
```bash
export VAR1=value1
export VAR2=value2

docker run --env VAR1 --env VAR2 ubuntu env | grep VAR

```

---

```text
VAR1=value1
VAR2=value2

```

---


Alternatively, you can load environment variables in bulk from a file using the `--env-file` flag. The file uses `<variable>=value` syntax or lists variables to inherit from your local environment, with `#` used for comments:
```bash
# This is a comment
VAR1=value1
VAR2=value2
USER

```

---


```bash
docker run --env-file env.list ubuntu env | grep -E 'VAR|USER'
```

---

```text
VAR1=value1
VAR2=value2
USER=jonzeolla

```

---




