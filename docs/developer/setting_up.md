---
title: Setting up
slug: /developer/setting_up
sidebar_position: 2
---

# Set up the development environment

## Install dependencies

Install Node.js 24 and npm. If you have not cloned the application repository, run `git clone https://github.com/BevyOnYourTV/Main_app.git`.

From the `Main_app` checkout, install the dependencies for all npm workspaces:

```bash
npm ci
```

Create your local configuration if `.env` does not already exist:

```bash
cp .env.example .env
```

For desktop-only testing, set `CONTROLLER_HOST=localhost` in `.env`. For phone testing, use the configuration below before starting the stack. Keep `PORT=3000` for this workflow because the desktop console connects to NestJS on that port.

## Configure the controller for a phone

Connect your phone and desktop to the same local network. In `Main_app/.env`, set `CONTROLLER_HOST` to the desktop's current LAN IP. Set both TLS paths to your certificate and its private key. Relative paths start in `Main_app`.

```dotenv
CONTROLLER_HOST=192.168.1.22
CONTROLLER_PORT=5174
CONTROLLER_TLS_CERT=certificates/local-cert.pem
CONTROLLER_TLS_KEY=certificates/local-key.pem
```

Use the IP and PEM filenames for your machine. The certificate must cover the IP you open on the phone, and the phone must trust the certificate issuer. Keep the private key on the desktop.

## Start the development stack

Run this from `Main_app`:

```bash
npm run dev
```

This builds the shared SDK, then starts NestJS in watch mode and both React apps with Vite. With the settings above, use these addresses:

| Service | Address |
| --- | --- |
| Desktop console | `http://localhost:5173/lobby` |
| Controller on the desktop with `CONTROLLER_HOST=localhost` | `http://localhost:5174/join` |
| Controller on the phone with the example LAN IP and TLS settings | `https://192.168.1.22:5174/join` |
| NestJS server on the desktop | `http://localhost:3000` |

Open the console lobby and enter its room code on the controller. During development, the controller sends its Socket.IO traffic through Vite to NestJS. Press `Ctrl+C` in the terminal to stop all three services.

For game development, see [Creating a game](../creating-a-game/index.md).
