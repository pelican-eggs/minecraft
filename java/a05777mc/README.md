# a05777MC

### From their [GitHub](https://github.com/a0571145/a05777MC)

a05777MC is an open-source (AGPL-3.0) standalone Minecraft BedWars server written in Rust on Tokio. It requires no Java/JVM runtime, supports native Java Edition `1.8.9–26.4.1+` cross-version clients without ViaVersion, and ships ready to play with a hub lobby, 18 original procedural arenas (36 mode configs), built-in offline auth, skin restore, and predictive anti-cheat v2.

> **Note**: This is a native Rust BedWars server (`linux-x86_64`), not Paper/Spigot. It does not load traditional Java `.jar` plugins.

### Server Ports

| Port | Default |
| :--- | :--- |
| Game | 25565 |

### Notes
- Runs on the stock `ghcr.io/pelican-eggs/yolks:debian` image with zero Java installation required (`256MB+` RAM recommended).
- Choose `server.en.toml` (English) or `server.toml` (Simplified Chinese) via the `CONFIG_FILE` variable.
- Reinstalling preserves existing `server.toml`, `server.en.toml`, `data/`, and `config/` directories.
- Default `online_mode = false` in prebuilt configs for quick local testing; set `online_mode = true` in `server.en.toml` / `server.toml` for public Mojang authentication.
