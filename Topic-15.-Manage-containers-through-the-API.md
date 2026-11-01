# Manage containers through the API

Use the Docker Engine API to list, create, start, inspect, stop, and remove a container.

This tutorial uses the `docker/welcome-to-docker` image. It demonstrates that creating a container and starting it are separate API operations.

**Estimated time:** 20–30 minutes.

## Before you begin

You need:

- Docker Engine running with Linux container support.
- Bash or Zsh on Linux or macOS.
- cURL with Unix-socket support.
- Permission to access the Docker socket.
- Internet access to download the sample image.
- An API version supported by your engine.
- An unused container name: `api-demo`.

> **Windows users:** These commands use Unix sockets and Bash/Zsh syntax. They are not directly portable to PowerShell. Use an appropriately configured Linux environment or a Docker SDK that supports your Windows connection.

> **Security:** Access to the Docker socket provides powerful control over the engine and potentially its host. Do not expose an unauthenticated TCP API to complete this exercise.

## Step 1: Identify the connection

Check the Docker CLI’s current connection:

```console
docker context inspect
```

Find the Docker endpoint.

For a local Unix socket, it resembles:

```text
unix:///var/run/docker.sock
```

Other installations, including Docker Desktop and rootless Engine, may use another path.

Set `DOCKER_SOCKET` to the path for your installation, without the `unix://` prefix:

```bash
DOCKER_SOCKET=/var/run/docker.sock
```

Replace that example path if necessary.

The cURL commands below connect directly to this socket. They do not automatically follow Docker CLI context settings.

If your endpoint uses SSH, TLS, or a Windows named pipe, use the appropriate connection procedure instead of these Unix-socket commands.

## Step 2: Select the API version

Run:

```console
docker version
```

Check the target engine’s supported API range and follow the course topic **Choose a Docker Engine API version**.

Set the selected version:

```bash
API_VERSION=1.51
```

`1.51` is an example. Use it only if your engine supports it.

Create a reusable request prefix:

```bash
API_BASE="http://localhost/v${API_VERSION}"
```

With `--unix-socket`, cURL connects through the socket. The URL hostname does not mean Docker is listening on a local TCP port.

## Step 3: List existing containers

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  "$API_BASE/containers/json?all=true"
```

**Expected result:** HTTP `200 OK` and a JSON array.

`all=true` includes stopped containers. An empty array means that this request found no containers.

Check that `api-demo` is not already present. Choose another name throughout the exercise if it is occupied.

### Read the response

- The HTTP status indicates the request result.
- The response body contains returned data or an error message.
- `--include` displays response headers.
- `--silent --show-error` hides the progress meter while retaining connection errors.

cURL can complete a transfer even when the server returns an HTTP error. Always check the HTTP status and response body.

## Step 4: Download the image

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  --request POST \
  "$API_BASE/images/create?fromImage=docker%2Fwelcome-to-docker&tag=latest"
```

**Expected result:** HTTP `200 OK` followed by streamed JSON progress messages.

Wait for the request to finish. Inspect the complete output for errors; a successful initial HTTP status alone does not prove a streamed operation finished successfully.

The example uses `latest` for convenience. Use an appropriate explicit version or digest when reproducibility is required.

> **Important:** The container-creation endpoint does not automatically download a missing image. Pull the image first.

## Step 5: Create the container

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  --request POST \
  --header "Content-Type: application/json" \
  --data '{"Image":"docker/welcome-to-docker:latest"}' \
  "$API_BASE/containers/create?name=api-demo"
```

**Expected result:** HTTP `201 Created` and JSON containing `Id` and `Warnings`.

The `Id` identifies the newly created container. Review any warnings.

The container exists but isn't running yet.

This example does not publish a host port. Browser access is outside the exercise’s scope.

## Step 6: Start the container

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  --request POST \
  "$API_BASE/containers/api-demo/start"
```

**Expected result:** HTTP `204 No Content`.

An empty response body is normal for this successful operation.

HTTP `304 Not Modified` means the container was already started.

Unlike the CLI’s `docker run`, this workflow uses separate create and start requests.

## Step 7: Inspect its state

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  "$API_BASE/containers/api-demo/json"
```

**Expected result:** HTTP `200 OK` and detailed JSON.

Find the `State` object and check:

- `Status`: expected to be `running`.
- `Running`: expected to be `true`.
- `Error`: inspect if startup failed.

A running state doesn't prove an application is ready to serve requests.

The requests use the container name for readability. Supported container endpoints also accept its ID.

## Step 8: Stop the container

Run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  --request POST \
  "$API_BASE/containers/api-demo/stop?t=10"
```

**Expected result:** HTTP `204 No Content`.

The `t=10` parameter allows a 10-second shutdown grace period before forced termination, if needed.

HTTP `304 Not Modified` means it was already stopped.

Repeat the inspection request. The expected state is now `exited`.

Stopping does not remove the container.

## Step 9: Remove the demonstration container

After confirming it is stopped, run:

```bash
curl --silent --show-error --include \
  --unix-socket "$DOCKER_SOCKET" \
  --request DELETE \
  "$API_BASE/containers/api-demo"
```

**Expected result:** HTTP `204 No Content`.

This removes the container and its writable layer. It does not remove the downloaded image.

Repeat the inspection request.

**Expected result:** HTTP `404 Not Found`, confirming that the container no longer exists.

Only remove the demonstration container you created for this exercise.

## Troubleshooting

| Result or problem | What to check |
|---|---|
| Socket connection fails. | Docker Engine availability and the actual socket path. |
| Socket access is denied. | Account permissions for the intended engine. Do not make the socket publicly writable. |
| API version error. | The selected version must be within the engine’s supported range. |
| `400 Bad Request` | Read the response message and check request syntax and parameters. |
| `404 Not Found` during creation | Confirm that the requested image is available locally. |
| `404 Not Found` for a container | Check its name or ID, whether it was removed, and the target engine. |
| `409 Conflict` during creation | Another container already reserves the requested name. |
| `409 Conflict` during removal | Check whether the container is still running. Stop it first. |
| `500 Internal Server Error` | Read the returned message and inspect daemon diagnostics. |

Status codes vary by endpoint. Consult the matching versioned reference rather than assuming every endpoint returns the same errors.

## Check your progress

- [ ] Identify the API connection and version.
- [ ] List containers through an HTTP request.
- [ ] Download an image and inspect the streamed result.
- [ ] Create and start a container separately.
- [ ] Inspect its state.
- [ ] Stop and remove the demonstration container.
- [ ] Interpret successful and error responses.

## Next steps

Use the selected version’s specification to document these operations in your group’s Swagger API reference.

Keep the connection instructions, schemas, and examples consistent with that version.

## Sources

Adapted and expanded for this course project from:

- [Docker Engine API examples](https://docs.docker.com/reference/api/engine/sdk/examples/)
- [Docker Engine API overview](https://docs.docker.com/reference/api/engine/)
- [Docker Engine API v1.51 reference](https://docs.docker.com/reference/api/engine/version/v1.51/)
- [Protect the Docker daemon socket](https://docs.docker.com/engine/security/protect-access/)