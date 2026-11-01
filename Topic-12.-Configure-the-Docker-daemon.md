# Configure the Docker daemon

The Docker daemon, `dockerd`, manages containers, images, networks, and volumes. Its configuration controls engine-wide behavior.

This tutorial shows how to enable daemon debug logging temporarily, verify the change, and restore the original configuration.

**Estimated time:** 15–20 minutes.

## Before you begin

You need:

- A working Docker installation.
- Permission to change its configuration.
- A terminal and text editor.
- A development environment where an engine restart is acceptable.

> **Important:** Restarting Docker Engine can interrupt containers and other Docker operations. Finish active work before applying changes.

This tutorial provides two paths:

- **Docker Desktop:** use the Docker Engine settings editor.
- **Standalone Docker Engine on Linux with systemd:** edit the daemon configuration file.

Follow only the path that matches your installation.

## Understand the configuration scope

| Configuration | Purpose |
|---|---|
| Daemon configuration | Controls Docker Engine behavior. |
| Docker CLI configuration | Controls client settings, such as authentication and output preferences. |
| Container configuration | Controls an individual container, such as its environment variables and published ports. |

Changing daemon settings does not automatically rewrite existing container configurations.

## Step 1: Identify the engine you are using

Run:

```console
docker context ls
docker info
```

Confirm that the CLI connects to the engine you intend to configure.

If your CLI targets a remote engine, editing local settings will not configure that remote engine.

Record the current server debug setting from `docker info`. Look in the **Server** section; the client may have a separate debug setting.

## Step 2: Choose your configuration path

### Option A: Docker Desktop

1. Open Docker Desktop.
2. Open **Settings**.
3. Select **Docker Engine**.
4. Copy the complete existing JSON configuration into a backup text file.
5. Add or update the `debug` property:

```json
{
  "debug": true
}
```

This is a minimal example. If other properties already exist, preserve them and add `debug` within the existing object.

Do not create a second JSON object or duplicate an existing `debug` property.

For example:

```json
{
  "debug": true,
  "experimental": false
}
```

Only retain settings appropriate to your existing configuration; the second property is shown to illustrate JSON formatting.

Use double quotes and commas between properties. Do not add comments or a trailing comma.

Apply the settings using Docker Desktop’s apply/restart control, and wait for the engine to finish starting.

Continue to Step 4.

### Option B: Standalone Docker Engine on Linux

The following commands apply to a regular, system-wide installation managed by systemd.

The default configuration file is:

```text
/etc/docker/daemon.json
```

Rootless installations normally use `~/.config/docker/daemon.json`, or a path based on `XDG_CONFIG_HOME`. They require different permissions and service commands. Do not use this system-wide procedure unchanged for rootless Docker.

A daemon started with `--config-file` may use another location.

#### Back up the configuration

If the file exists, copy it to a new backup filename:

```bash
sudo cp /etc/docker/daemon.json /etc/docker/daemon.json.before-debug
```

Don't overwrite an earlier backup you still need. Choose another filename if necessary.

If the file doesn't exist, note that so you can remove the new file during rollback.

#### Edit the configuration

Create the directory if needed:

```bash
sudo mkdir -p /etc/docker
```

Open the file with an available editor, for example:

```bash
sudo nano /etc/docker/daemon.json
```

For a new file, enter:

```json
{
  "debug": true
}
```

For an existing file, add or update `debug` while preserving its other settings.

Save the file.

## Step 3: Validate and apply the Linux configuration

This step applies only to the standalone Linux path.

Validate the file without starting another daemon:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

**Expected result:**

```text
configuration OK
```

If validation fails, correct the reported problem before restarting.

Validation checks the configuration file. It does not guarantee service startup in the full runtime environment.

> **Configuration conflicts:** Do not specify the same daemon option both in the JSON file and in service startup flags. Such duplication can prevent startup.

Restart the service:

```bash
sudo systemctl restart docker
```

Check its status:

```bash
sudo systemctl status docker --no-pager
```

**Expected result:** The service is active and running.

Do not launch a second `dockerd` process alongside the existing service.

## Step 4: Verify the change

Run:

```console
docker info
```

**Expected result:** Server information is available, and the server debug setting is enabled.

If the result differs from your expectation, check that the CLI still targets the intended engine.

Debug logging affects daemon diagnostics. It does not enable application-level debug logging inside every container.

For the standalone systemd installation, review recent daemon messages with:

```bash
sudo journalctl -u docker.service -n 50 --no-pager
```

For Docker Desktop, use its troubleshooting and diagnostic tools.

## Step 5: Restore the original configuration

Debug mode is useful for diagnosis but doesn't need to remain enabled for this exercise.

### Docker Desktop

1. Return to **Settings → Docker Engine**.
2. Restore the complete JSON configuration saved before the exercise.
3. Apply the settings.
4. Verify engine connectivity with `docker info`.

### Standalone Docker Engine on Linux

If the file existed before the exercise, restore your backup:

```bash
sudo cp /etc/docker/daemon.json.before-debug /etc/docker/daemon.json
```

Validate the restored file:

```bash
sudo dockerd --validate --config-file=/etc/docker/daemon.json
```

If no configuration file existed originally, remove only the file created for this exercise:

```bash
sudo rm /etc/docker/daemon.json
```

Then restart Docker:

```bash
sudo systemctl restart docker
```

Run `docker info` and confirm that the server debug setting matches its original value.

## Troubleshooting

| Problem | What to check |
|---|---|
| The configuration is rejected. | Check JSON syntax, supported option names, and duplicate properties. |
| Docker fails after the restart. | Review daemon logs and restore the previous configuration. |
| Logs report an option defined in both flags and the file. | Review service startup settings and remove the duplication from the appropriate location. |
| The expected setting does not change. | Check the selected engine, configuration-file location, and whether changes were applied. |
| `systemctl` is unavailable. | Your installation uses another service manager or Docker Desktop. Follow its platform-specific instructions. |
| The configuration file is missing. | This can be normal when Docker uses its defaults. Confirm the installation type before creating one. |

Avoid changing storage locations, network listeners, or registry security settings merely to complete this exercise. Those changes require their own procedures and verification.

## Check your progress

- [ ] Identify the Docker Engine being configured.
- [ ] Distinguish daemon, CLI, and container settings.
- [ ] Back up the original configuration.
- [ ] Apply one controlled change.
- [ ] Validate the configuration where supported.
- [ ] Verify the effective server setting.
- [ ] Restore the original configuration.

## Sources

Adapted and expanded for this course project from:

- [Docker daemon configuration overview](https://docs.docker.com/engine/daemon/)
- [dockerd command reference](https://docs.docker.com/reference/cli/dockerd/)
- [Change Docker Desktop settings](https://docs.docker.com/desktop/settings-and-maintenance/settings/#docker-engine)
- [Troubleshooting the Docker daemon](https://docs.docker.com/engine/daemon/troubleshoot/)