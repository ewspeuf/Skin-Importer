# PG3D Skin Importer

Standalone Windows tool for importing custom skins and custom capes into **Pixel Gun 3D PC Edition (`26.19.0`)**.

> This repository hosts **binary releases only** (closed source). Download the latest build from the **[Releases](https://github.com/ewspeuf/Skin-Importer/releases)** page.

## Quick Start

1. Download **`SkinImporter-Windows.zip`** from the [latest release](https://github.com/ewspeuf/Skin-Importer/releases/latest) and extract it to any folder.
2. Launch **Pixel Gun 3D PC Edition (`26.19.0`)** and sign in to the lobby.
3. Double-click **`SkinImporter.exe`** (no Python, Frida, or extra setup required).
4. Your browser opens `http://127.0.0.1:8788/` automatically.
5. Drag and drop a skin `.png` or a PlayerLookup skin pack `.zip`, preview it in 3D, and click **Import skin to PG3D**.

## Supported Formats

- **`64×32` PNG** — native Pixel Gun 3D character skin
- **`64×64` PNG** — modern Minecraft skin (auto-converted to `64×32` with optional overlay flattening)
- **`12×16` PNG** — custom cape (slot `-1`)
- **`.zip` skin packs** — PlayerLookup exported packs or plain PNG archives
- **Raw PNG Base64** — paste directly into the UI

## Requirements & Notes

- Windows 10/11 x64 and **Pixel Gun 3D PC Edition `26.19.0`** (fails safely on unsupported builds).
- Pixel Gun 3D limits server-synced custom skins to **25 slots**; use **My game skins** in the app to view, equip, back up, overwrite, or delete slots.
- Keep the console window open while using the app; close it to stop.

*Independent tool, not affiliated with Cubic Games.*
