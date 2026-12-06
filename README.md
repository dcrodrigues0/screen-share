# screen-kei

[Leia em português](README.pt-BR.md)

Share your screen with another person through a session ID. **screen-kei** is a desktop screen-sharing app designed to make connecting simple: the host starts a session, and the viewer joins with the ID.

> A showcase project for a real-time screen-sharing experience, with a Rust desktop app and media transport over WebRTC.

## Product overview

![screen-kei home screen with options to share a screen or join a session](docs/images/screen-kei-home.png)

The home screen puts the two main actions side by side: start sharing or join with an ID. It also provides a local capture preview and an option to show diagnostic logs.

## How to use

1. Open screen-kei and select **Share My Screen**.
2. Choose a window, tab, or display in the system capture picker. The browser/WebView will ask for capture permission.
3. Share the generated session ID with the viewer.
4. The viewer opens the app, pastes the ID into **Join a session**, and selects **Join Screen**.
5. The host can end the session from the app.

Screen capture requires a secure context and system permissions. Audio availability depends on the selected source and browser/WebView support.

## How it works

- The desktop app is built with **Tauri** and **Leptos** (Rust compiled to WebAssembly).
- When sharing starts, the app requests screen/audio capture, creates a session ID, and sets up a **WebRTC** connection.
- A Rust **WebSocket** signaling server (Axum) coordinates the exchange of offers, answers, and ICE candidates between host and viewer. Active sessions are held in server memory.
- After negotiation, media flows directly between peers over WebRTC; the signaling server does not relay the video. WebRTC protects media in transit.
- The app uses a public STUN server to help peers find a connection route. Connectivity can depend on network and firewall settings.

```text
Sharer's app ──────────────┐                 ┌────────────── Viewer's app
                           ├─ WebSocket ─────┤  signaling (SDP/ICE)
                           └════ WebRTC ═════┘  screen/audio media
                                peer to peer
```

## Run locally

Install Rust, `trunk`, and the Tauri CLI. Set the signaling server URL in `frontend/.env`:

```env
SIGNALING_WS_URL=ws://127.0.0.1:9001
```

Start the server in one terminal:

```sh
cd backend
cargo run
```

Start the desktop app in another terminal:

```sh
cd frontend
trunk serve
cargo tauri dev
```

## CI/CD and Google Cloud deployment

The signaling server deploys automatically through **GitHub Actions**. When changes are pushed to `backend/` on the `main` branch, the workflow builds a Docker image, pushes it to **Artifact Registry**, and applies the **Terraform** infrastructure to update the service on **Cloud Run**. The workflow can also be run manually. Authentication to Google Cloud uses **Workload Identity Federation**, without storing a long-lived service account key in GitHub.

The original plan was to build and publish the desktop frontend through the pipeline as well. Building the Windows app requires cross-compilation and more runner time and resources; within this project's available GitHub Actions free-plan limits, that approach was not practical. The frontend therefore follows a separate path: [`deploy-frontend.sh`](deploy-frontend.sh) builds the Windows app locally and uploads the package to a Google Cloud Storage bucket. The backend has continuous deployment to Cloud Run, while the frontend build and publication are run locally.

See the [backend deployment guide](backend/README.md) for pipeline and infrastructure setup, and the [frontend guide](frontend/README.md) for desktop build requirements and steps.

## Technologies

**Rust · Tauri · Leptos · WebAssembly · WebRTC · WebSocket · Axum**

## Project structure

- [`frontend/`](frontend/): UI, Tauri integration, and WebRTC client.
- [`backend/`](backend/): WebSocket signaling server and infrastructure configuration.
- [`docs/images/`](docs/images/): images used in this overview.
