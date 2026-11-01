# Docker API specification in Swagger

This topic explains our OpenAPI specification, why it is included in the project, and the four Docker Engine API endpoints it documents.

## Specification file

[View docker-container-api.yaml](https://github.com/gannazhyrnova/uni_APIcouse/blob/main/docker-container-api.yaml)

The file documents an educational subset of **Docker Engine API v1.51** using **OpenAPI 3.0.3**.

It does not replace Docker’s complete API reference.

## What is this file?

`docker-container-api.yaml` is a machine-readable description of selected API operations.

It defines:

- Endpoint paths and HTTP methods.
- Parameters and request bodies.
- Response structures and examples.
- Successful and error response codes.

**YAML** is the format used to write the file. **OpenAPI** defines how the API information is structured. **Swagger** tools read the specification and display it as an API reference.

The specification describes requests; it does not run Docker or manage containers by itself.

## Why do we need it?

Our Wiki tutorials explain how to complete tasks. The API specification provides a structured reference for the requests used in those tasks.

It helps readers:

- Understand what each operation does.
- Identify required input.
- See example requests and responses.
- Interpret errors.
- Review the API through Swagger’s documentation interface.

Keeping the specification in GitHub also allows the group to review changes and track its history.

## How to view the documentation

1. Open the specification file using the link above.
2. Download the raw YAML file.
3. Open [Swagger Editor](https://editor.swagger.io/).
4. Import the YAML file using the available import option.
5. Expand an operation to review its parameters, request body, and responses.

The rendered reference is another presentation of the YAML content. Update the YAML when changing the API documentation.

## Understand an endpoint

An API operation combines an HTTP method with a path.

For example:

```http
POST /v1.51/containers/create
```

- `POST` identifies the request method.
- `/v1.51` selects the Docker Engine API version.
- `/containers/create` identifies the operation.

In our YAML file, the server URL includes `/v1.51`, so individual paths don't repeat it.

`{id}` in a path is a placeholder for a container ID or name. Replace it with an actual value, such as `api-demo`.

## Documented endpoints

| Method | Path | Purpose |
|---|---|---|
| `POST` | `/containers/create` | Create a container without starting it. |
| `POST` | `/containers/{id}/start` | Start an existing container. |
| `GET` | `/containers/{id}/json` | Inspect its configuration and runtime state. |
| `POST` | `/containers/{id}/stop` | Stop a container. |

### 1. Create a container

```http
POST /v1.51/containers/create?name=api-demo
Content-Type: application/json
```

Example request body:

```json
{
  "Image": "docker/welcome-to-docker:latest"
}
```

The image must already be available on the target engine. This endpoint does not automatically download it.

The optional `name` query parameter assigns a container name. Existing stopped containers also reserve their names.

The documented body fields are:

- `Image`: the required image reference for this course example.
- `Env`: optional environment-variable assignments.
- `Cmd`: an optional command and its arguments.

**Successful response:** `201 Created`.

The response contains the container’s `Id` and any `Warnings`. Save the ID for subsequent requests.

Creation does not start the container. This example also does not publish a host port.

### 2. Start a container

```http
POST /v1.51/containers/api-demo/start
```

This starts the existing container.

**Successful response:** `204 No Content`.

An empty response body is expected. `304 Not Modified` indicates that the container was already started.

Inspect the container afterward: a successful start request doesn't prove the application remains running or is ready.

### 3. Inspect a container

```http
GET /v1.51/containers/api-demo/json
```

**Successful response:** `200 OK` with container details.

The specification documents the selected fields:

- `Id`: the container identifier.
- `Name`: its name, including a leading slash in the response.
- `State.Status`: its current state.
- `State.Running`: whether it is running.
- `State.ExitCode`: the process exit code, interpreted after termination.
- `State.Error`: an error recorded by Docker.
- `State.OOMKilled`: whether Docker recorded an out-of-memory kill.

Docker’s actual inspection response contains additional fields.

### 4. Stop a container

```http
POST /v1.51/containers/api-demo/stop?t=10
```

The optional `t` query parameter sets the shutdown timeout in seconds.

Docker sends the configured stop signal. If the process does not exit before the timeout, Docker forcibly terminates it.

**Successful response:** `204 No Content`.

`304 Not Modified` indicates that the container was already stopped.

Stopping retains the container. This specification does not include a removal endpoint.

## Understand response codes

| Code | Meaning in the documented operations |
|---|---|
| `200` | Inspection succeeded and returned data. |
| `201` | A container was created. |
| `204` | Start or stop succeeded without a response body. |
| `304` | The container was already in the requested started or stopped condition. |
| `400` | Request parameters are invalid. |
| `404` | The required image or container was not found. |
| `409` | A conflict occurred, such as an occupied container name. |
| `500` | Docker reported a server error. |

Not every endpoint returns every code. Check the responses documented for the specific operation.

Error bodies include a `message` field. Example messages illustrate the format; Docker’s actual wording may differ.

## Suggested workflow

1. Confirm that the engine supports API v1.51.
2. Download the sample image through the CLI or image API.
3. Create the container.
4. Save its returned ID.
5. Start it.
6. Inspect its state.
7. Stop it.
8. Inspect it again to verify shutdown.

Image downloading and container removal are outside this four-endpoint specification.

## Documentation and live testing

The specification uses this placeholder server:

```text
https://docker-api.example.invalid/v1.51
```

It is intentionally nonfunctional. Requests to it will fail.

Swagger can render the documentation without a running API connection. Browser-based Swagger tools cannot directly connect to Docker’s Unix socket.

Live testing requires a separately configured, authorized connection. Do not expose an unauthenticated Docker TCP endpoint for this assignment.

The file contains no invented API key or bearer-token authentication scheme. Access control depends on the actual Docker connection.

## Versions and limitations

- `openapi: 3.0.3` identifies the specification format.
- `info.version: 1.0.0` identifies our documentation release.
- `/v1.51` identifies the Docker Engine API version.

The schemas intentionally document selected fields. They do not fully represent every Docker request or response.

Successfully rendering the specification does not prove that its requests have been tested against a running engine.

## Related documentation

- [Manage containers through the API](https://github.com/gannazhyrnova/uni_APIcouse/wiki/Topic-15.-Manage-containers-through-the-API)
- [Project OpenAPI specification](https://github.com/gannazhyrnova/uni_APIcouse/blob/main/docker-container-api.yaml)
- [Docker Engine API v1.51 reference](https://docs.docker.com/reference/api/engine/version/v1.51/)