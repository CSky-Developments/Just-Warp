# JustWarp

A lightweight, highly customizable warp management plugin for Minecraft (Spigot/Paper) created by _arsh.io.

## Features
- **Warp Management:** Easily set, delete, list, and teleport to custom server locations.
- **Customizable Experience:** Fully configure chat messages, on-screen titles, and sound effects to trigger when players warp.
- **Warp Delays:** Built-in teleportation warmup times with bypass permissions for staff or VIPs.
- **Metrics Integration:** Includes built-in bStats tracking.

## Commands

| Command | Aliases | Description |
|---|---|---|
| `/warp <name>` | `/w`, `/warps` | Teleport to a specified warp. |
| `/justwarp addwarp <name>` | | Create a new warp point at your location. |
| `/justwarp delwarp <name>` | | Delete an existing warp point. |
| `/justwarp list` | | List all available warps. |
| `/justwarp` | `/jw`, `/jwarp` | Main plugin administrative command. |

## Permissions

| Permission | Default | Description |
|---|---|---|
| `justwarp.warp.*` | OP | Access to warp commands. |
| `justwarp.admin` | OP | Admin access to set/delete/manage warps. |
| `justwarp.bypass.delay` | None | Bypass teleportation delays/warmups. |

## Installation
1. Compile the project or download the `.jar` release.
2. Place it into your server's `plugins` folder.
3. Restart your server.
4. Configure `config.yml`, `messages.yml`, `titles.yml`, and `sounds.yml` to your preference!
