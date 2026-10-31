<html><head></head><body><h1><span>Prepare your environment</span></h1><p><span>Before running your first Docker container, you need to install Docker, check that your system meets the requirements, and verify that the Docker Engine is running.</span></p><p><span>This guide walks you through preparing your environment on Windows, macOS, or Linux. By the end, you should be able to use Docker commands from your terminal and confirm that your system is ready to run containers.</span></p><p><strong><span>Estimated time:</span></strong><span> 10–20 minutes, depending on your operating system and system configuration.</span></p><h2><span>Before you begin</span></h2><p><span>You will need:</span></p><ul><li><p><span>A computer running a supported version of Windows, macOS, or Linux.</span></p></li><li><p><span>An internet connection to download Docker and container images.</span></p></li><li><p><span>Permission to install software on your computer.</span></p></li><li><p><span>Access to a terminal, such as PowerShell on Windows or Terminal on macOS and Linux.</span></p></li><li><p><span>Basic familiarity with entering commands in a terminal.</span></p></li></ul><blockquote><p><strong><span>Note:</span></strong><span> This guide uses Docker Desktop, which provides Docker Engine, the Docker command-line interface (CLI), and a graphical interface for managing containers. Linux users can also install Docker Engine separately.</span></p></blockquote><h3><span>What are Docker Engine and Docker Desktop?</span></h3><p><span>Docker Engine is the technology responsible for building and running containers. It includes a background service, called the </span><em><span>Docker daemon</span></em><span>, that manages Docker objects such as images and containers.</span></p><p><span>Docker Desktop is an application that provides a local Docker environment, including Docker Engine and tools for interacting with it.</span></p><p><span>You can manage containers using either the Docker Desktop interface or commands entered in your terminal.</span></p><p><span>For the following tutorials, you will primarily use the Docker CLI.</span></p><h2><span>Step 1: Check your system requirements</span></h2><p><span>Before downloading Docker, identify your operating system and check that your computer supports Docker Desktop.</span></p>
Operating system | What to check | Installation guide
-- | -- | --
Windows | Supported Windows version, compatible processor, sufficient memory, and virtualization support. WSL 2 is recommended for most users. | Install Docker Desktop on Windows
macOS | Supported macOS version and a compatible Apple silicon or Intel processor. | Install Docker Desktop on Mac
Linux | Supported distribution, 64-bit architecture, and virtualization support for Docker Desktop. | Install Docker Desktop on Linux

<blockquote><p><strong><span>Security note:</span></strong><span> On Linux, adding a user to the </span><code><span>docker</span></code><span> group grants elevated privileges equivalent to root-level access. Review the security implications before changing user permissions.</span></p></blockquote><p><span>For additional help, consult the </span><a href="https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/"><span>Docker Desktop troubleshooting documentation</span></a><span>.</span></p><h2><span>What's next?</span></h2><p><span>Your Docker environment is now ready.</span></p><p><span>In the next tutorial, </span><strong><span>Run your first container</span></strong><span>, you will learn how to:</span></p><ol start="1"><li><p><span>Download a container image.</span></p></li><li><p><span>Create and start a container.</span></p></li><li><p><span>Understand the output of your first Docker command.</span></p></li><li><p><span>Confirm that the container ran successfully.</span></p></li></ol><p><strong><span>Next:</span></strong><span> </span><a href="https://chatgpt.com/c/Run-your-first-container"><span>Run your first container</span></a></p><h2><span>Related documentation</span></h2><ul><li><p><a href="https://docs.docker.com/desktop/"><span>Docker Desktop overview</span></a></p></li><li><p><a href="https://docs.docker.com/desktop/setup/install/windows-install/"><span>Install Docker Desktop on Windows</span></a></p></li><li><p><a href="https://docs.docker.com/desktop/setup/install/mac-install/"><span>Install Docker Desktop on Mac</span></a></p></li><li><p><a href="https://docs.docker.com/desktop/setup/install/linux/"><span>Install Docker Desktop on Linux</span></a></p></li><li><p><a href="https://docs.docker.com/engine/install/"><span>Docker Engine installation</span></a></p></li><li><p><a href="https://docs.docker.com/reference/cli/docker/"><span>Docker CLI reference</span></a></p></li></ul></body></html># Prepare your environment

Before running your first Docker container, you need to install Docker, check that your system meets the requirements, and verify that the Docker Engine is running.

This guide walks you through preparing your environment on Windows, macOS, or Linux. By the end, you should be able to use Docker commands from your terminal and confirm that your system is ready to run containers.

**Estimated time:** 10–20 minutes, depending on your operating system and system configuration.

## Before you begin

You will need:

- A computer running a supported version of Windows, macOS, or Linux.
- An internet connection to download Docker and container images.
- Permission to install software on your computer.
- Access to a terminal, such as PowerShell on Windows or Terminal on macOS and Linux.
- Basic familiarity with entering commands in a terminal.

> **Note:** This guide uses Docker Desktop, which provides Docker Engine, the Docker command-line interface (CLI), and a graphical interface for managing containers. Linux users can also install Docker Engine separately.

### What are Docker Engine and Docker Desktop?

Docker Engine is the technology responsible for building and running containers. It includes a background service, called the *Docker daemon*, that manages Docker objects such as images and containers.

Docker Desktop is an application that provides a local Docker environment, including Docker Engine and tools for interacting with it.

You can manage containers using either the Docker Desktop interface or commands entered in your terminal.

For the following tutorials, you will primarily use the Docker CLI.

## Step 1: Check your system requirements

Before downloading Docker, identify your operating system and check that your computer supports Docker Desktop.

| Operating system | What to check | Installation guide |
|---|---|---|
| Windows | Supported Windows version, compatible processor, sufficient memory, and virtualization support. WSL 2 is recommended for most users. | [[Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)](https://docs.docker.com/desktop/setup/install/windows-install/) |
| macOS | Supported macOS version and a compatible Apple silicon or Intel processor. | [[Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)](https://docs.docker.com/desktop/setup/install/mac-install/) |
| Linux | Supported distribution, 64-bit architecture, and virtualization support for Docker Desktop. | [[Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/)](https://docs.docker.com/desktop/setup/install/linux/) |

> **Important:** System requirements can change between Docker Desktop releases. Always consult the installation guide for your operating system before proceeding.

### Windows users: What is WSL 2?

Windows Subsystem for Linux 2 (WSL 2) allows Linux environments to run on Windows.

Docker Desktop can use WSL 2 to run Linux containers without requiring you to manage a separate Linux virtual machine.

To check your installed WSL version, open PowerShell and enter:

```powershell
wsl --version
```

If WSL is installed, the command displays version information.

If WSL is missing or outdated, follow the [[official Docker WSL 2 setup instructions](https://docs.docker.com/desktop/features/wsl/)](https://docs.docker.com/desktop/features/wsl/).

> **Tip:** Hardware virtualization may need to be enabled in your computer's BIOS or UEFI settings. If Docker reports a virtualization error, check your system configuration before continuing.

## Step 2: Install Docker Desktop

Once you have confirmed that your system meets the requirements, install Docker Desktop.

1. Open the official [[Docker Desktop installation documentation](https://docs.docker.com/desktop/)](https://docs.docker.com/desktop/).
2. Select the installation guide for your operating system.
3. Download the appropriate installer or package.
4. Follow the installation instructions for your platform.
5. Complete any required system configuration, such as enabling WSL 2 on Windows.
6. Start Docker Desktop.

On macOS, Docker Desktop is normally installed in the Applications folder.

On Windows, you can launch Docker Desktop from the Start menu.

On Linux, the installation and startup process depends on your distribution.

**Expected result:** Docker Desktop opens successfully and indicates that the Docker Engine is running.

> **Note for Linux users:** Docker Desktop and Docker Engine are separate installation options. If you prefer to install Docker Engine without Docker Desktop, follow the [[Docker Engine installation instructions](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/).

## Step 3: Open your terminal

Docker provides a command-line interface (CLI) that allows you to interact with Docker Engine by entering commands.

Open the terminal appropriate for your operating system:

| Operating system | Recommended terminal |
|---|---|
| Windows | PowerShell or Windows Terminal |
| macOS | Terminal |
| Linux | Your distribution's terminal application |

You do not need to create a project folder or write any code at this stage.

For the next steps, make sure Docker Desktop is running in the background.

## Step 4: Verify the Docker CLI installation

In your terminal, enter:

```bash
docker --version
```

This command displays the installed Docker CLI version.

**Example output:**

```text
Docker version 28.x.x, build xxxxxxx
```

Your version number and build identifier may differ.

**What does this result mean?**

If a version number appears, your terminal can find the Docker CLI.

However, this command only confirms that the CLI is installed. It does not guarantee that Docker Engine is running.

To verify the connection to Docker Engine, continue to the next step.

## Step 5: Verify that Docker Engine is running

Enter:

```bash
docker info
```

This command displays information about your Docker environment, including the client, server, storage configuration, and available resources.

**Expected result:**

The command returns information about both the Docker client and the Docker server.

Look for the `Server` section in the output.

If Docker Engine is running and accessible, this section contains information about the server configuration.

If the command returns an error such as:

```text
Cannot connect to the Docker daemon
```

the Docker CLI cannot communicate with the Docker Engine.

Check that Docker Desktop is running, wait for the engine to finish starting, and try the command again.

> **Tip:** You can also use `docker version` to display version information for both the client and server. Unlike `docker --version`, it can help you identify whether the server is accessible.

## Step 6: Confirm that your environment is ready

Before continuing to the next tutorial, use this checklist to confirm that your Docker environment is correctly configured.

- [ ] My operating system meets Docker's installation requirements.
- [ ] Docker Desktop or Docker Engine is installed.
- [ ] Docker Engine is running.
- [ ] I can open a terminal.
- [ ] The `docker --version` command displays the CLI version.
- [ ] The `docker info` command returns server information without connection errors.

If all checks pass, your environment is ready for the next tutorial.

## Troubleshooting common setup issues

If Docker is not working as expected, use the following table to identify possible causes.

| Problem | Possible cause | What to do |
|---|---|---|
| `docker: command not found` | Docker CLI is not installed or is not available in your terminal's PATH. | Confirm the installation, restart your terminal, and check the installation guide for your operating system. |
| Cannot connect to the Docker daemon | Docker Engine is not running, or the CLI cannot access the configured daemon. | Start Docker Desktop, wait for the engine to initialize, and retry `docker info`. |
| Docker Desktop does not start on Windows | WSL 2 or virtualization may not be configured correctly. | Check the WSL 2 installation and confirm that virtualization is enabled. |
| Permission denied when accessing the Docker daemon on Linux | Your user account may not have permission to access the Docker socket. | Review the [[Linux post-installation instructions](https://docs.docker.com/engine/install/linux-postinstall/)](https://docs.docker.com/engine/install/linux-postinstall/). |
| Docker Desktop reports insufficient resources | Your computer may not meet the system requirements or have enough resources available. | Review the requirements for your operating system and close unnecessary applications. |

> **Security note:** On Linux, adding a user to the `docker` group grants elevated privileges equivalent to root-level access. Review the security implications before changing user permissions.

For additional help, consult the [[Docker Desktop troubleshooting documentation](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/)](https://docs.docker.com/desktop/troubleshoot-and-support/troubleshoot/).

## What's next?

Your Docker environment is now ready.

In the next tutorial, **Run your first container**, you will learn how to:

1. Download a container image.
2. Create and start a container.
3. Understand the output of your first Docker command.
4. Confirm that the container ran successfully.

**Next:** [[Run your first container](https://chatgpt.com/c/Run-your-first-container)](Run-your-first-container)

## Related documentation

- [[Docker Desktop overview](https://docs.docker.com/desktop/)](https://docs.docker.com/desktop/)
- [[Install Docker Desktop on Windows](https://docs.docker.com/desktop/setup/install/windows-install/)](https://docs.docker.com/desktop/setup/install/windows-install/)
- [[Install Docker Desktop on Mac](https://docs.docker.com/desktop/setup/install/mac-install/)](https://docs.docker.com/desktop/setup/install/mac-install/)
- [[Install Docker Desktop on Linux](https://docs.docker.com/desktop/setup/install/linux/)](https://docs.docker.com/desktop/setup/install/linux/)
- [[Docker Engine installation](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/)
- [[Docker CLI reference](https://docs.docker.com/reference/cli/docker/)](https://docs.docker.com/reference/cli/docker/)