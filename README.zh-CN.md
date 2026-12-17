# Cursed Walking Minecraft 服务器

[English](README.md) | [简体中文](README.zh-CN.md)

![Minecraft](https://img.shields.io/badge/Minecraft-1.20.1-brightgreen)
![Forge](https://img.shields.io/badge/Forge-47.4.0-orange)
![Docker](https://img.shields.io/badge/Docker-Compose-blue)

**Cursed Walking** Minecraft Forge 服务器的配置与玩家加入指南，基于 [`itzg/minecraft-server`](https://github.com/itzg/docker-minecraft-server) 构建。

---

## 目录

- [服务器信息](#服务器信息)
- [Tailscale 安装与登录设置](#tailscale-安装与登录设置)
- [加入服务器步骤](#加入服务器步骤)
- [使用 Docker 自建服务器](#使用-docker-自建服务器)
- [免责声明](#免责声明)

---

## 服务器信息

| 配置项 | 参数 |
| :--- | :--- |
| **Minecraft 版本** | `1.20.1` |
| **模组加载器** | Forge `47.4.0` |
| **服务器端口** | `25566` |
| **最大玩家数** | `5` |
| **内存分配** | `8192M` |
| **白名单** | 已开启（正版验证 `ONLINE_MODE=TRUE`） |

---

## Tailscale 安装与登录设置

本服务器可通过 **Tailscale** 进行内网穿透与私密联机，无需将端口直接暴露在公网。启动 Minecraft 前请先完成以下步骤：

1. **下载并安装 Tailscale**
   - 前往 [tailscale.com/download](https://tailscale.com/download)，下载并安装适用于你操作系统（Windows、macOS 或 Linux）的客户端。
2. **注册并登录账号**
   - 打开 Tailscale 客户端并点击 **Log in**（Windows 在系统托盘图标中，macOS 在顶部菜单栏中），或直接前往 [login.tailscale.com](https://login.tailscale.com) 登录。
   - 使用 Google、Microsoft、GitHub、Apple 或其他支持的账号完成登录，并根据提示确认授权当前设备接入网络。
3. **接受服务器网络邀请**
   - 将你用于登录 Tailscale 的邮箱/账号发送给服务器管理员。
   - 打开管理员发送的邀请链接，或前往 [Tailscale 管理控制台](https://login.tailscale.com/admin) 接受共享设备邀请，确认服务器出现在你的设备列表中。
4. **确认连接状态并获取服务器 IP**
   - 确保 Tailscale 客户端状态显示为 **Connected**（已连接）。
   - 在客户端设备列表（或 [login.tailscale.com/admin](https://login.tailscale.com/admin)）中找到服务器（例如 `cursedwalking` 或宿主机名称），复制其 **Tailscale IPv4 地址**（通常为 `100.x.x.x`）或 MagicDNS 域名。
   - 在 Minecraft 中使用 `<TAILSCALE_IP>:25566` 进行连接。

---

## 加入服务器步骤

> **提示：** 本服务器已开启白名单与正版验证，你需要拥有正版 Minecraft: Java 版账号、已连接 Tailscale（如服主要求），并联系服务器管理员将你的游戏用户名加入白名单。

1. **安装启动器与整合包**
   - 选择以下任意一种整合包启动器下载安装并登录：
     - **CurseForge：** 前往 [curseforge.com/download/app](https://www.curseforge.com/download/app) 下载客户端，并在 [curseforge.com](https://www.curseforge.com) 右上角点击 **Login / My Account** 登录（启动游戏时需在启动器内登录正版 Microsoft / Minecraft 账号）。
     - **Modrinth：** 前往 [modrinth.com/app](https://modrinth.com/app) 下载客户端，并在 [modrinth.com/login](https://modrinth.com/login) 登录（游玩时同样需在客户端内绑定 Microsoft / Minecraft 正版账号）。
   - 安装 **Minecraft `1.20.1`**、**Forge `47.4.0`** 以及服务器使用的整合包 *（在此处添加整合包下载链接）*。
2. **连接 Tailscale 并申请白名单**
   - 完成上方的 [Tailscale 安装与登录设置](#tailscale-安装与登录设置) 并保持 Tailscale 处于已连接状态。
   - 将你的 Minecraft 游戏用户名发送给服务器管理员，以便将你加入白名单。
3. **连接服务器**
   - 启动游戏，进入 **多人游戏（Multiplayer）** -> **添加服务器（Add Server）**。
   - 输入服务器地址：`<TAILSCALE_IP>:25566` *（若直连则替换为实际的 `<服务器IP>:25566`）*。
   - 点击 **完成** 并加入服务器。

---

## 使用 Docker 自建服务器

1. 克隆本仓库：
   ```bash
   git clone <repository-url>
   cd "Minecraft Server"
   ```
2. 启动前请先检查 [`Docker Composeer.txt`](Docker%20Composeer.txt)，并根据需要修改环境变量（如 `RCON_PASSWORD`、`MOTD` 或 `MEMORY`）。
3. 启动服务器：
   ```bash
   docker compose -f "Docker Composeer.txt" up -d
   ```
4. 查看服务器日志：
   ```bash
   docker logs -f cursedwalking
   ```

---

## 免责声明

本仓库中提及、引用或使用的所有第三方网站、工具、服务、启动器、整合包及外部资源（包括但不限于 Minecraft、Forge、CurseForge、Modrinth、Tailscale、Docker、`itzg/docker-minecraft-server` 以及任何外部链接站点）均与本仓库或本服务器**没有任何关联、背书、赞助或官方合作关系**。所有商标、产品名称及徽标均归其各自所有者所有。
