<div align="center">

# 🎮 Chigga Gang Minecraft 服务器

[English](README.md) | [简体中文](README.zh-CN.md)

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-brightgreen)
![Forge](https://img.shields.io/badge/Forge-47.4.0-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)

**Chigga Gang** Minecraft Forge 服务器的配置与玩家加入指南，基于 [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server) 构建。

<sub><strong>整合包与网站</strong></sub>

<a href="https://github.com/itszybird/Minecraft-Server/releases/download/Release/Curseforge-Pack.0.0.1.zip" target="_blank"><img src="./curseforge.svg" alt="下载 CurseForge" width="180"></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://github.com/itszybird/Minecraft-Server/releases/download/Release/Modrinth-Pack.0.0.1.mrpack" target="_blank"><img src="./modrinth.svg" alt="下载 Modrinth" width="180"></a>
&nbsp;&nbsp;&nbsp;&nbsp;
<a href="https://itszybird.github.io/Minecraft-Server/" target="_blank"><img src="./website.svg" alt="访问网站" width="180"></a>

</div>

<div align="center">

<img src="./preview.png" alt="Minecraft 服务器预览" width="900">

</div>

---

## 📚 目录

- [📋 服务器信息](#服务器信息)
- [🔒 Tailscale 安装与登录设置 — 加入服务器前必须完成](#tailscale-安装与登录设置)
- [🎮 加入服务器步骤](#加入服务器步骤)
- [⚠️ 免责声明](#免责声明)

---

## 📋 服务器信息

| 配置项 | 参数 |
| :--- | :--- |
| **Minecraft 版本** | `1.20.1` |
| **模组加载器** | Forge `47.4.0` |
| **服务器端口** | `25566` |
| **内存分配** | `8192M` |
| **白名单** | 已开启（正版验证 `ONLINE_MODE=TRUE`） |

---

## 🔒 Tailscale 安装与登录设置 — 加入服务器前必须完成

本服务器可通过 **Tailscale** 进行内网穿透与私密联机，无需将端口直接暴露在公网。

启动 Minecraft 前，请先完成以下步骤：

1. **⬇️ 下载并安装 Tailscale**

   - 前往 [tailscale.com/download](https://tailscale.com/download)。
   - 下载并安装适用于你操作系统（Windows、macOS 或 Linux）的客户端。

2. **🔑 注册并登录账号**

   - 打开 Tailscale 客户端并点击 **Log in**（Windows 在系统托盘图标中，macOS 在顶部菜单栏中），或直接前往 [login.tailscale.com](https://login.tailscale.com) 登录。
   - 使用 Google、Microsoft、GitHub、Apple 或其他支持的账号完成登录。
   - 根据提示确认并授权当前设备接入网络。

3. **✅ 接受服务器网络邀请**

   - 将你用于登录 Tailscale 的邮箱/账号发送给服务器管理员。
   - 打开管理员发送的邀请链接，或前往 [Tailscale 管理控制台](https://login.tailscale.com/admin) 接受共享设备邀请。
   - 确认服务器已出现在你的 Tailscale 设备列表中。

4. **🌐 确认连接状态并获取服务器 IP**

   - 确保 Tailscale 客户端状态显示为 **Connected**（已连接）。
   - 在客户端设备列表（或 [login.tailscale.com/admin](https://login.tailscale.com/admin)）中找到服务器，复制其 **Tailscale IPv4 地址**（`100.x.x.x`）。

   <div align="center">

   <img src="./tailscale.png" alt="Tailscale 设备列表页面，展示 Copy Address Here 按钮" width="900">

   </div>

   - 在 Minecraft 中使用 `<TAILSCALE_IP>:25566` 进行连接。

---

## 🎮 加入服务器步骤 — 完成 Tailscale 设置后方可进行

> **📝 提示：** 本服务器已开启白名单与正版验证。你需要拥有正版 Minecraft: Java 版账号、已连接 Tailscale（如服主要求），并联系服务器管理员将你的游戏用户名加入白名单。

1. **🚀 安装启动器并登录**

   选择以下任意一种整合包启动器：

   - 加入服务器前，请将你的 Minecraft 用户名发送给服务器服主。

   - **CurseForge**
     - 前往 [curseforge.com](https://www.curseforge.com) 右上角点击 **Login / My Account** 登录
     - 启动游戏时，在启动器内登录正版 Microsoft / Minecraft 账号

   - **Modrinth**
     - 登录页面：[modrinth.com/login](https://modrinth.com/login)
     - 游玩时同样需在客户端内登录 Microsoft / Minecraft 正版账号

2. **📦 安装整合包**

   - 从 [Release 页面](https://github.com/itszybird/Minecraft-Server/releases/tag/Release) 下载整合包。

   - **CurseForge**
     - 下载 `Curseforge-Pack.0.0.1.zip`。
     - 打开 CurseForge 启动器并进入 **Minecraft**。
     - 点击 **Create Custom Profile**，选择 **Import**，然后选择已下载的 ZIP 文件。

   - **Modrinth**
     - 下载 `Modrinth-Pack.0.0.1.mrpack`。
     - 打开 Modrinth 客户端并点击 **Create profile** 或 **Import profile**。
     - 选择 **From file**，然后选择已下载的 MRPACK 文件。

   - 启动器会自动配置所需的 Minecraft 和模组加载器版本。

3. **🛡️ 连接 Tailscale 并申请白名单**

   - 完成上方的 [Tailscale 安装与登录设置](#tailscale-安装与登录设置) 并保持 Tailscale 处于已连接状态。
   - 将你的 Minecraft 游戏用户名发送给服务器管理员，以便将你加入白名单。

4. **🎨 启用资源包**

   - 启动 Minecraft，进入 **选项（Options）** -> **资源包（Resource Packs）**。
   - 启用所有可用的资源包（将它们从 **可用** 移至 **已选**），然后点击 **完成（Done）**。

## 🕹️ 5. 连接服务器

> **📌 连接前：** 请将你的 Minecraft 用户名发送给服务器服主，以便服主将你添加到白名单。

- 返回主菜单，进入 **多人游戏（Multiplayer）** -> **添加服务器（Add Server）**。
- 输入服务器地址，将 `<TAILSCALE_IP>` 替换为你从 Tailscale 复制的 IPv4 地址：`<TAILSCALE_IP>:25566`。
  - ## **例如：** `100.64.0.10:25566`
- 点击 **完成** 并加入服务器。

---

## ⚠️ 免责声明

本仓库中提及、引用或使用的所有第三方网站、工具、服务、启动器、整合包及外部资源（包括但不限于 Minecraft、Forge、CurseForge、Modrinth、Tailscale、Docker、`itzg/docker-minecraft-server` 以及任何外部链接站点）均与本仓库或本服务器**没有任何关联、背书、赞助或官方合作关系**。

所有商标、产品名称及徽标均归其各自所有者所有。
