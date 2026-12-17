# Chigga Gang Minecraft Server

[English](README.md) | [简体中文](README.zh-CN.md)

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-brightgreen)
![Forge](https://img.shields.io/badge/Forge-47.4.0-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)

Configuration and player setup guide for the **Cursed Walking** Minecraft Forge server, powered by [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server).

---

## Table of Contents

- [Server Details](#server-details)
- [Tailscale Setup & Sign-In](#tailscale-setup--sign-in)
- [Steps to Joining the Server](#steps-to-joining-the-server)
- [Self-Hosting with Docker](#self-hosting-with-docker)
- [Disclaimer](#disclaimer)

---

## Server Details

| Setting | Value |
| :--- | :--- |
| **Minecraft Version** | `1.20.1` |
| **Mod Loader** | Forge `47.4.0` |
| **Server Port** | `25566` |
| **Max Players** | `5` |
| **Memory Allocation** | `8192M` |
| **Whitelist** | Enabled (`ONLINE_MODE=TRUE`) |

---

## Tailscale Setup & Sign-In

This server can be accessed privately through **Tailscale** without exposing it directly to the public internet. Complete these steps before launching Minecraft:

1. **Download & Install Tailscale**
   - Go to [tailscale.com/download](https://tailscale.com/download) and install the client for your operating system (Windows, macOS, or Linux).
2. **Create an Account & Sign In**
   - Launch the Tailscale app and click **Log in** (from the system tray on Windows or menu bar on macOS), or sign in directly at [login.tailscale.com](https://login.tailscale.com).
   - Sign in using Google, Microsoft, GitHub, Apple, or another supported login provider, and approve/connect your device when prompted.
3. **Accept the Server Invite**
   - Send the email/account you used for Tailscale to the server administrator.
   - Open the invite link from the admin (or accept the shared machine invite in your [Tailscale Admin Console](https://login.tailscale.com/admin)) so the server appears in your Tailscale device list.
4. **Verify Connection & Copy Server IP**
   - Make sure the Tailscale client status shows **Connected**.
   - Find the server in your Tailscale device list (or at [login.tailscale.com/admin](https://login.tailscale.com/admin), e.g., `cursedwalking` or the host machine name) and copy its **Tailscale IPv4 address** (`100.x.x.x`) or MagicDNS name.
   - In Minecraft, connect using `<TAILSCALE_IP>:25566`.

---

## Steps to Joining the Server

> **Note:** Whitelist and online mode are enabled. You must own an official Minecraft: Java Edition account, be connected to Tailscale (if required by the host), and ask the server admin to add your username to the whitelist.

1. **Install a Launcher & Modpack**
   - Choose and install one of the supported modpack launchers and sign in:
     - **CurseForge:** Download the app at [curseforge.com/download/app](https://www.curseforge.com/download/app) and sign in via **Login / My Account** on [curseforge.com](https://www.curseforge.com) (and with your Microsoft/Minecraft account inside the launcher when launching the game).
     - **Modrinth:** Download the app at [modrinth.com/app](https://modrinth.com/app) and sign in at [modrinth.com/login](https://modrinth.com/login) (plus your Microsoft/Minecraft account in the app to play).
   - Install **Minecraft `1.20.1`** with **Forge `47.4.0`** and the server's modpack *(add modpack link here)*.
2. **Connect Tailscale & Request Whitelist Access**
   - Complete the [Tailscale Setup & Sign-In](#tailscale-setup--sign-in) steps above and ensure Tailscale is connected.
   - Contact the server administrator with your Minecraft username so you can be added to the whitelist.
3. **Connect to the Server**
   - Launch the game and go to **Multiplayer** -> **Add Server**.
   - Enter the server address: `<TAILSCALE_IP>:25566` *(or `<SERVER_IP>:25566` if connecting directly)*.
   - Click **Done** and join the server.

---

## Self-Hosting with Docker

1. Clone this repository:
   ```bash
   git clone <repository-url>
   cd "Minecraft Server"
   ```
2. Review [`Docker Composeer.txt`](Docker%20Composeer.txt) and update environment variables (such as `RCON_PASSWORD`, `MOTD`, or `MEMORY`) before starting.
3. Start the server:
   ```bash
   docker compose -f "Docker Composeer.txt" up -d
   ```
4. View server logs:
   ```bash
   docker logs -f cursedwalking
   ```

---

## Disclaimer

All third-party websites, tools, services, launchers, modpacks, and external resources mentioned or used in this repository (including but not limited to Minecraft, Forge, CurseForge, Modrinth, Tailscale, Docker, `itzg/docker-minecraft-server`, and any linked external sites) are **not affiliated with, endorsed by, sponsored by, or officially connected to** this repository or server in any way. All trademarks, product names, and logos belong to their respective owners.
