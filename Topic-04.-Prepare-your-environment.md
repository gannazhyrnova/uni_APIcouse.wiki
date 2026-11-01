# Prepare your environment

Before running your first Docker container, install Docker and verify that Docker Engine is accessible from your terminal.

This guide uses **Docker Desktop** on Windows, macOS, or Linux. It prepares you to run the **Linux containers** used in the following tutorials.

Linux users who choose standalone Docker Engine should follow its separate installation guide. The CLI verification commands below apply to both options.

**Estimated time:** 10–20 minutes if your system already meets the requirements. Additional configuration, downloads, or restarts may take longer.

## Before you begin

You will need:

- A computer that meets Docker’s current system requirements.
- An internet connection to download Docker and container images.
- Permission to install software and make any required system changes.
- Access to a terminal.
- Basic familiarity with entering commands.

No programming knowledge or project folder is required.

### Docker Desktop and Docker Engine

**Docker Engine** builds and runs containers. Its background service, the Docker daemon, manages images, containers, networks, and volumes.

**Docker Desktop** provides a local Docker environment, including Docker Engine, the Docker CLI, and a graphical interface.

On Linux, you can install Docker Engine without Docker Desktop. This alternative does not provide the Docker Desktop interface.

> **Important:** Docker Desktop for Linux and standalone Docker Engine use separate environments. Images and containers created in one are not automatically available in the other.

## Step 1: Check your system requirements

Open the installation guide for your operating system and review its current requirements.

| Operating system | What to check | Installation guide |
|---|---|---|
| Windows | Supported Windows version, processor architecture, memory, and virtualization requirements for your chosen backend. | [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/) |
| macOS | Supported macOS version, memory, and the correct installer for Apple silicon or Intel. | [Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/) |
| Linux | Supported distributions and architectures, memory, and KVM virtualization requirements for Docker Desktop. | [Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/) |

System requirements can change. Use the linked installation guides as the authoritative source.

### Windows: Check WSL when using the WSL 2 backend

Windows Subsystem for Linux 2 (WSL 2) provides a Linux environment on Windows. Docker Desktop can use it to run Linux containers without requiring you to manage a separate Linux VM yourself.

To check the installed WSL software version, open PowerShell and run:

```powershell
wsl --version
```

This command reports the WSL software version. It doesn't indicate whether each installed Linux distribution uses WSL 1 or WSL 2.

If WSL is missing, outdated, or the command is unavailable, follow the [Docker Desktop WSL 2 setup instructions](https://docs.docker.com/desktop/features/wsl/).

> **Note:** These WSL instructions apply when you use the WSL 2 backend. Requirements for other backends are described in the Windows installation guide.

You may need to enable hardware virtualization in your computer’s BIOS or UEFI settings.

## Step 2: Install and start Docker

### Recommended path: Docker Desktop

1. Open the installation guide for your operating system from Step 1.
2. Download the installer or package for your platform and processor.
3. Follow the platform-specific installation instructions.
4. Complete any required configuration and restart your computer if prompted.
5. Start Docker Desktop.
6. Wait until Docker Desktop indicates that Docker Engine is running.

On Windows, open Docker Desktop from the Start menu. On macOS, open it from Applications. On Linux, follow your distribution's startup instructions.

**Expected result:** Docker Desktop opens and its engine finishes starting.

> **Windows users:** Use Linux container mode for the following tutorials. If Docker Desktop is using Windows containers, switch to Linux containers.

### Alternative path: Standalone Docker Engine on Linux

If you choose Docker Engine without Docker Desktop:

1. Follow the [Docker Engine installation instructions](https://docs.docker.com/engine/install/) for your distribution.
2. Start the Docker service as directed by that guide.
3. Review the applicable user-access instructions.

You don't need to install or run Docker Desktop for this alternative.

> **Security note:** Adding a user to the `docker` group grants root-level privileges. Review the [Linux post-installation guidance](https://docs.docker.com/engine/install/linux-postinstall/) before changing access permissions.

## Step 3: Open your terminal

| Operating system | Terminal |
|---|---|
| Windows | PowerShell, directly or through Windows Terminal |
| macOS | Terminal |
| Linux | Your distribution’s terminal application |

If you installed Docker Desktop, keep it running during the following steps.

If you installed standalone Docker Engine on Linux, make sure its service is running.

## Step 4: Verify the Docker CLI installation

Run:

```console
docker --version
```

**Expected result:** The command displays the Docker CLI version and build identifier.

This confirms that your terminal can find the CLI. It does not confirm that Docker Engine is running or accessible.

If the command is not recognized, reopen your terminal and check the installation instructions for your platform.

## Step 5: Verify the connection to Docker Engine

Run:

```console
docker info
```

**Expected result:** The command returns server information without a connection error.

Look for the `Server` section. Client information alone doesn't confirm a successful connection to the Docker Engine.

If you receive an error such as:

```text
Cannot connect to the Docker daemon
```

Check the following:

1. Docker Desktop or the standalone Docker Engine service is running.
2. The engine has finished starting.
3. The CLI is configured to connect to the intended Docker environment.

To view the available Docker contexts and identify the selected one, run:

```console
docker context ls
```

The selected context is marked with an asterisk (`*`). Check its endpoint if the CLI appears to be connecting to the wrong environment.

> **Tip:** `docker version` also reports client and server version information. Unlike `docker --version`, it attempts to contact the server.

## Step 6: Confirm that your environment is ready

- [ ] My computer meets the requirements for the installation option I selected.
- [ ] Docker Desktop or standalone Docker Engine is installed.
- [ ] Docker Engine is running.
- [ ] On Windows, Docker Desktop is using Linux containers.
- [ ] `docker --version` displays the CLI version.
- [ ] `docker info` returns server information without connection errors.
- [ ] The CLI connects to the Docker environment I intend to use.

These checks confirm CLI access and engine connectivity. The next tutorial will verify that you can download an image and run a container.

## Troubleshooting common setup issues

| Problem | Possible cause | What to do |
|---|---|---|
| The `docker` command is not recognized. | The CLI is missing or unavailable through the terminal’s PATH. | Reopen the terminal and review your installation. |
| The CLI cannot connect to Docker Engine. | The engine is stopped, still starting, or the CLI targets another environment. | Start the appropriate engine and check `docker context ls`. |
| Docker Desktop reports a virtualization error. | Required virtualization features are unavailable or disabled. | Review your platform and backend requirements. |
| Docker Desktop reports a WSL error on Windows. | WSL may be missing, outdated, or incorrectly configured. | Follow the official WSL 2 setup guidance. |
| Permission is denied when accessing standalone Docker Engine on Linux. | Your account cannot access its Docker socket. | Review the Linux post-installation instructions. Do not change socket permissions indiscriminately. |
| Expected images or containers are missing on Linux. | The CLI may target a different engine. | Check whether you are using Docker Desktop or standalone Docker Engine. |
| Docker Desktop reports insufficient resources. | Available resources may not meet its requirements. | Review the platform requirements and resource settings. |

For more help, see [Docker Desktop troubleshooting](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/).

## Next steps

Continue to **Run your first container** to download an image, start a container, and verify the result.

## Sources

This article consolidates and adapts Docker’s official installation and troubleshooting guidance for this course project:

- [Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)
- [Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)
- [Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/)
- [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/features/wsl/)
- [Docker Engine installation](https://docs.docker.com/engine/install/)
- [Linux post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/)
- [Troubleshooting the Docker daemon](https://docs.docker.com/engine/daemon/troubleshoot/)