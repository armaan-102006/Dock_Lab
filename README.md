# Dock Lab

Dock Lab is an in-development peer-computing project. It combines a FastAPI coordination backend, host-side Windows tooling, MongoDB, Docker, Cloudflare tunnels, and Socket.IO to let users discover an available host and open a container-backed terminal session.

A host can register its temporary public URL with the central backend. A client can then authenticate, find a registered host, and connect to that host. The host starts an isolated Docker container and forwards terminal input and output over a live socket connection.

> Project status: this repository is a working prototype. Authentication, container lifecycle, networking, resource limits, and production deployment should be treated as in development.

## How it works

1. A user creates an account or logs in through the host desktop UI.
2. The central API issues access and refresh JWTs.
3. The host starts a local FastAPI/Socket.IO service and exposes it with `cloudflared`.
4. The host registers the generated `*.trycloudflare.com` URL with the central API.
5. A client authenticates and requests an available host node.
6. The host verifies the client token, creates a Docker container, and establishes a terminal session.
7. On disconnect, the host stops and removes the container and marks the client session inactive.

## Features

- Account creation and login
- JWT access and refresh tokens
- Secure password hashing with Argon2
- Host registration and discovery
- Docker container creation with GPU support when available
- CPU, memory, shared-memory, workspace, and terminal controls
- Cloudflare tunnel integration
- Socket.IO terminal sessions
- Workspace file downloads as ZIP archives
- Windows host-side keyring token storage

## Technology

- **Backend:** FastAPI, Uvicorn
- **Database:** MongoDB
- **Authentication:** PyJWT, OAuth2 Bearer, Argon2
- **Realtime:** python-socketio
- **Containers:** Docker SDK
- **Tunneling:** Cloudflare `cloudflared`
- **Host UI:** Tkinter
- **Async/database integration:** Motor, PyMongo

## Repository layout

```text
app/
  main.py                         Central FastAPI application
  routes/
    auth_routes.py                Account and token endpoints
    session_routes.py             Host registration and session endpoints
    websocket_routes.py           Placeholder websocket endpoint
    admin_routes.py               robots.txt content
  core/
    config.py                     Environment configuration
    database.py                   MongoDB sync connection
    security.py                   JWT and password helpers
  services/
    auth_service.py               Authentication and token logic
    host_services.py              Host utility placeholder
    server_setup/
      login.py                    Windows login/create-account UI
      button.py                   Windows host connect UI
      session_service.py          Host Socket.IO/FastAPI service
      docker_service.py           Docker container lifecycle helpers
      Dockerfile                  Container image
requirements.txt
.env
```

## Requirements

- Windows 10 or 11
- Python 3.11 or newer
- MongoDB running locally on port `27017`
- Docker Desktop
- NVIDIA Container Toolkit or an equivalent GPU setup if GPU containers are required
- Cloudflare `cloudflared` for public host tunnels
- A frontend allowed by the CORS configuration

The host setup can install `cloudflared` through Windows Package Manager when it is missing.

## Configuration

Create or update `.env` in the project root:

```dotenv
SECRET_KEY=replace-with-a-long-random-secret
```

The central backend expects MongoDB at:

```text
mongodb://127.0.0.1:27017
```

It uses the `docklab` database and the `users` collection.

Do not commit real secrets or reuse the example key in production.

## Install

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Start MongoDB and Docker Desktop before starting either backend.

## Run the central backend

From the repository root:

```powershell
cd app
uvicorn main:fapp --reload --host 127.0.0.1 --port 8000
```

Interactive API documentation is available at:

- Swagger UI: <http://127.0.0.1:8000/docs>
- OpenAPI schema: <http://127.0.0.1:8000/openapi.json>

The central frontend origin is currently allowlisted in the CORS configuration:

```text
https://test-frontend-ashy-zeta.vercel.app
```

## Host desktop workflow

The source-level host applications use Tkinter:

```powershell
python app\services\server_setup\login.py
```

After login or account creation, the login UI launches `button.exe` from the active Python executable directory. The `button.py` host workflow requires the host service dependencies, Docker, and `cloudflared`, and may be more reliable as a packaged executable for now.

The packaged host workflow:

1. Enter the local port for the host service.
2. Click **connect**.
3. Allow the setup to install `cloudflared` if needed.
4. Keep the window open while the tunnel and local service are running.
5. Closing the host application removes the registered host and attempts to stop the local tunnel.

## Central API

Authentication endpoints accept OAuth2 form data. Send `username` and `password` in form fields.

| Method | Endpoint | Purpose |
|---|---|---|
| `POST` | `/auth/create` | Create an account and return tokens |
| `POST` | `/auth/login` | Authenticate and return tokens |
| `POST` | `/auth/renew` | Renew access and refresh tokens |
| `POST` | `/auth/logout` | Log out the active user |
| `POST` | `/auth/user_auth` | Verify a client token and inspect container state |
| `GET` | `/session/node` | List active registered host URLs |
| `POST` | `/session/register` | Register a host URL |
| `POST` | `/session/remove` | Mark a client session inactive |
| `POST` | `/session/remove_host` | Remove a host's URL and active state |

Send protected endpoints a bearer access token:

```http
Authorization: Bearer <access_token>
```

Example login request:

```powershell
$body = @{
  username = "user@example.com"
  password = "your-password"
}
Invoke-RestMethod -Method Post -Uri "http://127.0.0.1:8000/auth/login" -Body $body
```

Access tokens expire after 15 minutes. Refresh tokens expire after 30 days and are rotated when renewed.

## Host session API

The host exposes a Socket.IO service and a file download route:

| Method or protocol | Endpoint | Purpose |
|---|---|---|
| Socket.IO | `/socket.io/` | Interactive terminal connection |
| `GET` | `/download?token=<access_token>` | Download the user's workspace ZIP |

The Socket.IO connection receives an access token during connection authentication. The host uses the central backend to verify it before creating a container.

Socket events:

- `connect`
- `recieve_data` — currently spelled as in the implementation
- `result`
- `disconnect`

## Docker container behavior

Each user directory is stored below:

```text
%LOCALAPPDATA%\DOCK_LAB\<email>
```

It is mounted into the container at `/workspace`. Containers use the local `dock_lab:latest` image, created from `app/services/server_setup/Dockerfile` when it is missing.

Default container settings:

- Base image: `pytorch/pytorch:2.5.1-cuda12.4-cudnn9-runtime`
- Working directory: `/workspace`
- Shell: `/bin/bash`
- Shared memory: `2g`
- Memory limit: `8g`
- GPU: requested when supported
- Terminal size: `80 x 24`

Container settings are currently fixed and should not be considered a security or resource-isolation boundary.

## robots.txt and crawling

The live project endpoint is [`https://testproduct.tech/robots.txt`](https://testproduct.tech/robots.txt). It identifies Dock Lab as a peer-computing project and states that public project information may be crawled.

The crawler policy currently provides:

- General public crawlers: allowed to crawl `/`
- Search indexing: allowed
- AI training: disallowed
- AI consumption: reference use
- `/auth/`, `/session/`, and `/ws/`: disallowed for crawlers
- Numerous named training crawlers: disallowed

The repository also contains a robots.txt route in `app/routes/admin_routes.py`; it disallows the API and live-session path groups. These robots.txt rules are crawler guidance only and do not replace API authentication or authorization.

## Security notes

- Use a strong, private `SECRET_KEY`.
- Replace the committed `.env` values before deployment.
- Keep MongoDB and Docker outside direct public exposure.
- Validate and sanitize Docker, token, URL, and file operations before production use.
- The current token renewal flow, container ownership, CORS list, and session cleanup need production hardening.
- The repository is not designed to provide untrusted users with a secure hosted execution environment.
