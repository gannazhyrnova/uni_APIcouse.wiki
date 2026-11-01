# Set environment variables

Environment variables provide named values to processes inside a container. Applications may use them for settings such as a log level or deployment environment.

This tutorial demonstrates three ways to supply variables when creating a container:

- Specify values directly.
- Pass values from your terminal environment.
- Read values from a file.

**Estimated time:** 10–15 minutes.

## Before you begin

You need:

- Docker Engine running and accessible.
- Linux container support enabled.
- A terminal: PowerShell on Windows, or Bash/Zsh on macOS or Linux.
- Internet access if Docker must download the `ubuntu` image.
- A text editor for the environment-file exercise.

The examples use demonstration values, not credentials.

> **Important:** The flags in this tutorial configure new containers. They do not modify the environment of an existing running container.

## Step 1: Specify values directly

Run:

```console
docker run --rm --env APP_MODE=demo --env LOG_LEVEL=info ubuntu printenv APP_MODE LOG_LEVEL
```

**Expected output:**

```text
demo
info
```

Download messages may appear first.

### Understand the command

| Element | Purpose |
|---|---|
| `docker run` | Creates and starts a container. |
| `--rm` | Removes this temporary container when its process exits. |
| `--env APP_MODE=demo` | Sets a variable named `APP_MODE`. |
| `--env LOG_LEVEL=info` | Sets another variable. |
| `ubuntu` | Selects the image. |
| `printenv APP_MODE LOG_LEVEL` | Prints the selected variables inside the container. |

`-e` is the short form of `--env`.

The container exits after printing the values. Because the command includes `--rm`, it will not remain in `docker ps -a`.

> **Note:** These variable names are examples. Setting `APP_MODE` does not change Ubuntu’s behavior by itself. An application must be designed to read a variable for it to affect that application.

### Values containing spaces

Quote the complete assignment:

```console
docker run --rm --env "APP_MESSAGE=Hello from Docker" ubuntu printenv APP_MESSAGE
```

**Expected output:**

```text
Hello from Docker
```

## Step 2: Pass a value from your terminal

First, set a demonstration variable in your current terminal session.

### PowerShell on Windows

```powershell
$env:DEMO_REGION = "training"
```

### Bash or Zsh on macOS or Linux

```bash
export DEMO_REGION=training
```

Then run the same Docker command on either platform:

```console
docker run --rm --env DEMO_REGION ubuntu printenv DEMO_REGION
```

**Expected output:**

```text
training
```

Without `=value`, Docker uses the value from the Docker CLI process environment.

Use the same terminal session in which you set the variable. Host variables are not all copied automatically; this command explicitly passes `DEMO_REGION`.

If the variable isn't present in the CLI environment, Docker doesn't supply a value.

## Step 3: Create an environment file

Create a plain-text file named `env.list` in a folder you can access from your terminal.

Add:

```text
# Demonstration settings
APP_MODE=demo
LOG_LEVEL=info
APP_MESSAGE=Hello from Docker
```

Save the file and open your terminal in that folder.

On Windows, make sure the filename is `env.list`, not `env.list.txt`.

Use:

- One assignment per line.
- The format `NAME=value`.
- Lines beginning with `#` for comments.
- No `export` keyword.
- No unnecessary quotes around values in these examples.

A `#` elsewhere on a line is part of the value, not an inline comment.

## Step 4: Read variables from the file

Run:

```console
docker run --rm --env-file ./env.list ubuntu printenv APP_MODE LOG_LEVEL APP_MESSAGE
```

**Expected output:**

```text
demo
info
Hello from Docker
```

Docker reads `./env.list` from the current directory of the computer running the CLI. You don't need to copy the file into the image.

You can also include a variable name without a value to inherit it from the CLI environment, but explicit assignments make this exercise easier to reproduce.

> **Note:** This example uses the file syntax for `docker run --env-file`. Do not assume it supports all Docker Compose `.env` interpolation features.

## Understand scope and updates

Environment values supplied at container creation can override corresponding image defaults.

They do not modify the image or unrelated containers.

Changing the file or your terminal environment later does not update an existing container’s creation-time settings. Starting or restarting that container reuses its configuration.

To apply different creation-time values, create a replacement container with the intended settings.

## Keep sensitive values out of examples

Environment variables are not a secure secret store. Values can be exposed through inspection, process information, logs, or diagnostic output.

Use demonstration values in this exercise. Do not commit files containing credentials to GitHub.

For applications that support file-based secrets, consider an appropriate secrets mechanism, such as Docker Compose secrets.

## Troubleshooting

| Problem | What to check |
|---|---|
| An inherited value is missing. | Set and pass the variable from the same terminal session. |
| Docker cannot find `env.list`. | Check your current directory, file path, and filename extension. |
| Quotes appear in the output from an environment file. | Remove unnecessary quote characters from the file’s values. |
| The application ignores a variable. | Check whether the application supports that variable and its expected format. |
| An existing container still uses an old value. | Create a replacement container with the updated settings. |
| The demonstration container disappears after completion. | This is expected because the commands use `--rm`. |

## Clean up your terminal session

Remove the demonstration host variable if you no longer need it.

### PowerShell

```powershell
Remove-Item Env:DEMO_REGION
```

### Bash or Zsh

```bash
unset DEMO_REGION
```

You may also delete the demonstration `env.list` file.

## Check your progress

- [ ] Pass explicit values using `--env`.
- [ ] Pass a variable from the CLI environment.
- [ ] Create and use an environment file.
- [ ] Verify values inside the container.
- [ ] Explain why restarting does not apply changed creation-time values.
- [ ] Distinguish configuration values from secrets.

## Sources

Adapted and expanded for this course project from:

- [Set environment variables with docker run](https://docs.docker.com/reference/cli/docker/container/run/#set-environment-variables--e---env---env-file)
- [Container environment variables](https://docs.docker.com/engine/containers/run/#environment-variables)
- [Manage secrets securely in Docker Compose](https://docs.docker.com/compose/how-tos/use-secrets/)