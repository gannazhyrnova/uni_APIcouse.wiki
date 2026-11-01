# Choose a Docker Engine API version

The Docker Engine API lets tools communicate with Docker Engine to manage containers, images, and other resources.

Use this guide to identify a compatible API version and select the matching documentation.

**Estimated time:** 10–15 minutes.

## Before you begin

You need:

- Docker Engine running and accessible.
- A terminal with the Docker CLI.
- Access to Docker’s API documentation.
- A list of the operations your integration needs.

This guide covers version selection. It does not configure remote API access or create containers.

## Understand the version numbers

| Version | Identifies |
|---|---|
| Docker CLI version | The command-line client. |
| Docker Engine version | The server software. |
| Engine API version | The interface used for client-server requests. |
| SDK version | A language-specific client library. |

These numbers are not interchangeable.

An image tag, such as `ubuntu:24.04`, does not identify the Engine API version.

## Step 1: Identify the target engine

Run:

```console
docker context ls
docker version
```

Confirm that the server information belongs to the environment your integration will use.

`docker --version` only reports the CLI version. Use `docker version` to obtain client and server information.

If you can't reach the server, resolve the connection issue before continuing.

## Step 2: Record supported versions

In the server section, find:

- The Engine version.
- The maximum API version.
- The minimum API version, when displayed.

For example:

```text
Server:
 Engine:
  API version: 1.51 (minimum version 1.24)
```

This is an illustrative excerpt, not a recommendation to select either version.

You can inspect the API version currently used by the CLI with:

```console
docker version --format "{{.Client.APIVersion}}"
```

Do not assume this value describes the maximum capability of a separate SDK or HTTP client.

## Step 3: Choose the appropriate method

### Docker CLI

Normally, leave automatic API version negotiation enabled.

The CLI and engine select a mutually supported version. An explicit `DOCKER_API_VERSION` override disables negotiation.

### Go or Python SDK

Check the installed SDK’s documentation for its supported versions and negotiation behavior.

Do not assume that every SDK constructor enables negotiation automatically.

### Direct HTTP requests

Select an API version supported by the target engine and use its versioned endpoint paths.

Unlike the Docker CLI, a basic HTTP client does not automatically perform Docker’s negotiation process.

## Step 4: Check the features you need

Open the [API version matrix](https://docs.docker.com/reference/api/engine/#api-version-matrix), then follow the reference for a candidate version.

Check each of the following:

- Endpoint and HTTP method.
- Request parameter or body field.
- Response schema.
- Documented version requirement.

For multiple target engines, choose a version supported across them and compatible with your client.

If the required feature is unavailable in that shared range, upgrade the relevant components or redesign the integration.

Don't assume an engine accepts every historical API version.

## Step 5: Use matching reference documentation

For a selected version such as `1.51`, a versioned request path could be:

```http
GET /v1.51/containers/json
```

Replace the example version with the version selected for your environment.

Use the corresponding reference when writing requests and interpreting responses. Examples from the latest reference may describe fields unavailable in an older version.

A versioned path identifies the API contract; it does not specify the connection transport or authentication.

## Step 6: Check for an unintended override

If version negotiation behaves unexpectedly, check `DOCKER_API_VERSION` in the terminal running the CLI.

### PowerShell

```powershell
$env:DOCKER_API_VERSION
```

### Bash or Zsh

```bash
printenv DOCKER_API_VERSION
```

If you didn't set the override, remove it from the current session.

### PowerShell

```powershell
Remove-Item Env:DOCKER_API_VERSION
```

### Bash or Zsh

```bash
unset DOCKER_API_VERSION
```

Run the removal command only if the variable is set.

If it returns in new sessions, review the relevant shell profile or launch configuration.

Removing an override restores negotiation; it does not add features missing from the client or engine.

## Step 7: Record and verify your choice

Record:

| Item | Project value |
|---|---|
| Target engine or context | Your environment |
| Engine version | Observed version |
| Server API range | Observed minimum and maximum |
| Client or SDK | Tool and release |
| Selection method | Negotiated or explicitly selected |
| Required operations | Endpoints and fields |
| Verification date | Date checked |

For an integration, test a read-only operation using its actual client and configured connection.

A successful Docker CLI command alone does not prove that a separate SDK or HTTP integration is compatible.

## Troubleshooting

| Problem | What to check |
|---|---|
| Client API is too new. | The client requests a version above the server’s supported range. |
| Client API is too old. | The requested version is below the server’s minimum. |
| A field or operation is unavailable. | Its version requirement and the selected API reference. |
| Negotiation is disabled. | `DOCKER_API_VERSION` and client-specific settings. |
| CLI works, but the integration fails. | The integration’s SDK, version selection, endpoint, and connection settings. |
| Server details are unavailable. | Engine availability, permissions, and the target environment. |

## Check your progress

- [ ] Distinguish Engine, CLI, API, and SDK versions.
- [ ] Identify the target engine.
- [ ] Record its supported API range.
- [ ] Select an appropriate negotiation or versioning method.
- [ ] Check required features against the matching reference.
- [ ] Verify the actual integration.

## Sources

Adapted and expanded for this course project from:

- [Docker Engine API overview](https://docs.docker.com/reference/api/engine/)
- [API version matrix](https://docs.docker.com/reference/api/engine/#api-version-matrix)
- [docker version reference](https://docs.docker.com/reference/cli/docker/version/)
- [Docker CLI environment variables](https://docs.docker.com/reference/cli/docker/#environment-variables)