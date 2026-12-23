<div align="center">

# 🎮 Chigga Gang Minecraft Server

[English](README.md) | [简体中文](README.zh-CN.md)

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-brightgreen)
![Forge](https://img.shields.io/badge/Forge-47.4.0-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)

Configuration and player setup guide for the **Chigga Gang** Minecraft server, powered by [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server).

<sub><strong>Modpack &amp; Website</strong></sub>

<a href="https://github.com/itszybird/Minecraft-Server/releases/download/Release/Curseforge-Pack.0.0.1.zip" target="_blank"><img src="./curseforge.svg" alt="Download CurseForge" width="180"></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/itszybird/Minecraft-Server/releases/download/Release/Modrinth-Pack.0.0.1.mrpack" target="_blank"><img src="./modrinth.svg" alt="Download Modrinth" width="180"></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://itszybird.github.io/Minecraft-Server/" target="_blank"><img src="./website.svg" alt="Visit Website" width="180"></a>

</div>

<div align="center">

<img src="./preview.png" alt="Minecraft server preview" width="900">

</div>

---

## 📚 Table of Contents

- [📋 Server Details](#server-details)
- [🔒 Tailscale Setup & Sign-In — Required Before Joining](#tailscale-setup--sign-in)
- [🎮 Steps to Joining the Server](#steps-to-joining-the-server)
- [⚠️ Disclaimer](#disclaimer)

---

## 📋 Server Details

| Setting | Value |
| :--- | :--- |
| **Minecraft Version** | `1.20.1` |
| **Mod Loader** | Forge `47.4.0` |
| **Server Port** | `25566` |
| **Memory Allocation** | `8192M` |
| **Whitelist** | Enabled (`ONLINE_MODE=TRUE`) |

---

## 🔒 Tailscale Setup & Sign-In — Required Before Joining

This server can be accessed privately through **Tailscale** without exposing it directly to the public internet.

Complete these steps before launching Minecraft:

1. **⬇️ Download & Install Tailscale**

   - Go to [tailscale.com/download](https://tailscale.com/download).
   - Download and install the client for your operating system (Windows, macOS, or Linux).

2. **🔑 Create an Account & Sign In**

   - Open the Tailscale app and click **Log in** (system tray on Windows, menu bar on macOS), or sign in directly at [login.tailscale.com](https://login.tailscale.com).
   - Sign in with Google, Microsoft, GitHub, Apple, or another supported provider.
   - Approve and connect your device when prompted.

3. **✅ Accept the Server Invite**

   - Send the email/account you used for Tailscale to the server administrator.
   - Open the invite link from the admin, or accept the shared machine invite in your [Tailscale Admin Console](https://login.tailscale.com/admin).
   - Confirm the server appears in your Tailscale device list.

4. **🌐 Verify Connection & Copy Server IP**

   - Make sure your Tailscale client status shows **Connected**.
   - Find the server in your Tailscale device list (or at [login.tailscale.com/admin](https://login.tailscale.com/admin)) and copy its **Tailscale IPv4 address** (`100.x.x.x`).

   <div align="center">

   <img src="./tailscale.png" alt="Tailscale Machines page showing the Copy Address Here button" width="900">

   </div>

   - Use `<TAILSCALE_IP>:25566` when connecting in Minecraft.

---

## 🎮 Steps to Joining the Server — Only After Tailscale Setup

> **📝 Note:** Whitelist and online mode are enabled. You must own an official Minecraft: Java Edition account, be connected to Tailscale (if required by the host), and ask the server admin to add your username to the whitelist.

1. **🚀 Install a Launcher & Sign In**

   Choose one of the supported modpack launchers below:

   - Send your Minecraft username to the server owner before joining the server.

   - **CurseForge**
     - Sign in via **Login / My Account** at [curseforge.com](https://www.curseforge.com)
     - Sign in with your Microsoft/Minecraft account inside the launcher when starting the game

   - **Modrinth**
     - Sign in at [modrinth.com/login](https://modrinth.com/login)
     - Sign in with your Microsoft/Minecraft account inside the app to play

2. **📦 Install the Modpack**

   - Download the modpack from the [Release Page](https://github.com/itszybird/Minecraft-Server/releases/tag/Release).

   - **CurseForge**
     - Download `Curseforge-Pack.0.0.1.zip`.
     - Open the CurseForge launcher and go to **Minecraft**.
     - Click **Create Custom Profile**, select **Import**, and choose the downloaded ZIP file.

   - **Modrinth**
     - Download `Modrinth-Pack.0.0.1.mrpack`.
     - Open the Modrinth app and click **Create profile** or **Import profile**.
     - Select **From file** and choose the downloaded MRPACK file.

   - Launchers will set up the required Minecraft and mod loader versions automatically.

3. **🛡️ Connect Tailscale & Request Whitelist Access**

   - Complete [Tailscale Setup & Sign-In](#tailscale-setup--sign-in) and confirm Tailscale is connected.
   - Send your Minecraft username to the server administrator so you can be added to the whitelist.

4. **🎨 Enable Resource Packs**

   - Launch Minecraft and go to **Options** -> **Resource Packs**.
   - Enable all available resource packs (move them from **Available** to **Selected**), then click **Done**.

## 🕹️ 5. Connect to the Server

> **📌 Before connecting:** Send your Minecraft username to the server owner so they can add you to the whitelist.

- From the main menu, go to **Multiplayer** -> **Add Server**.
- Enter the server address by replacing `<TAILSCALE_IP>` with the Tailscale IPv4 address copied from Tailscale: `<TAILSCALE_IP>:25566`.
  - ## **Example:** `100.64.0.10:25566`
- Click **Done** and join the server.

---

## ⚠️ Disclaimer

All third-party websites, tools, services, launchers, modpacks, and external resources mentioned or used in this repository—including, but not limited to, Minecraft, Forge, CurseForge, Modrinth, Tailscale, Docker, `itzg/docker-minecraft-server`, and any linked external sites—are **not affiliated with, endorsed by, sponsored by, or officially connected to** this repository or server in any way.

All trademarks, product names, and logos belong to their respective owners.
