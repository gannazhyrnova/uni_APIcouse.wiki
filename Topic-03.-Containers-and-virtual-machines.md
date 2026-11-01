# Containers and virtual machines

Containers and virtual machines (VMs) provide separate environments for running applications. Their main difference is how they use the operating system.

A container shares the kernel of the host machine. A virtual machine runs its own guest operating system and kernel.

## What is a container?

A container runs application processes in an isolated environment created from an image. The image packages application files, libraries, and dependencies.

Containers on the same Linux container host share its kernel. They do not each boot a separate operating system.

Isolation depends on configuration. Containers can communicate over networks and access shared files when those connections are configured.

## What is a virtual machine?

A virtual machine is a software-based computer with virtual CPU, memory, storage, and networking resources.

A hypervisor creates and manages virtual machines. Each VM runs its own guest operating system, including its kernel, and can host multiple applications.

## Key differences

| Aspect | Containers | Virtual machines |
|---|---|---|
| Operating system | Share the container host’s kernel. | Each VM has its own guest OS and kernel. |
| Isolation | Separate processes using operating-system mechanisms. | Separate environments through virtualized hardware. |
| Resource overhead | Avoid running a separate kernel for each container. | Require resources for each guest OS. |
| Management | Manage application images, containers, and runtime settings. | Manage guest operating systems as well as applications. |
| Compatibility | Require a compatible kernel and platform. | Can run a different guest OS from the physical host, where supported. |

Actual resource use depends on the application, configuration, and infrastructure.

## Using containers and VMs together

You can use containers and VMs together.

For example, a cloud application might run inside a Linux VM, with separate containers for:

- A frontend that provides the user interface.
- A backend that processes requests.
- A database that stores application data.

The VM provides the operating system. The containers share its kernel while keeping application components separately managed.

Removing a backend container can still affect the frontend if it depends on that backend.

## Understanding the Docker host

The container host is not always your physical computer’s operating system.

Docker Desktop uses virtualization to provide an environment for Linux containers. For example, Docker Desktop for Linux runs a VM.

Containers inside that environment share its Linux kernel. This means containers can run inside a VM without becoming VMs themselves.

## Choosing an approach

Consider containers when you want to package application components and manage their deployment separately.

Consider VMs when you need separate operating-system kernels or need to manage complete operating-system environments.

Use both when you need VM-based infrastructure and container-based application deployment.

These are starting points for a decision. Compatibility, security requirements, and operational needs also matter.

## Isolation and security

Neither approach guarantees complete security.

For containers, security depends on factors such as kernel protections, privileges, mounted directories, and access to Docker Engine.

For VMs, shared resources and configuration also affect isolation. Review your environment's security requirements before choosing an approach.

## Related topics

- [Containers](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-01.-Containers)
- [Images](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-02.-Images)

## Sources

Adapted and expanded for this course project from:

- Docker: [What is a container?](https://docs.docker.com/get-started/docker-concepts/the-basics/what-is-a-container/)
- Docker: [FAQs for Docker Desktop for Linux](https://docs.docker.com/desktop/troubleshoot-and-support/faqs/linuxfaqs/)
- Docker: [Docker Engine security](https://docs.docker.com/engine/security/)