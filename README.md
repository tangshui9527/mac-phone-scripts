# Mac ↔ Phone Scripts

ADB-based scripts for Mac mini ↔ Android phone file transfer and clipboard sync.

## Scripts

| Command | Purpose |
|---|---|
| `send` | Push files from Mac to Android phone via ADB |
| `receive` | Pull files from Android phone to Mac via ADB |
| `clip` | Read Android clipboard → copy to macOS clipboard |

## Install

```bash
# Clone and link to PATH
git clone https://github.com/tangshui9527/mac-phone-scripts.git ~/Scripts
ln -sf ~/Scripts/send /usr/local/bin/send
ln -sf ~/Scripts/receive /usr/local/bin/receive
ln -sf ~/Scripts/clip /usr/local/bin/clip
```

## Usage

```bash
# Send a file to phone
send ~/Downloads/photo.jpg

# Send with clean (delete old files first)
send --clean ~/Downloads/photo.jpg

# Send to a specific device (by IP last octet)
send 17 ~/Downloads/photo.jpg   # → 192.168.31.17

# Receive files from phone
receive
receive 17                      # from specific device

# Read phone clipboard → Mac clipboard
clip
clip 17                         # from specific device
```

## Raycast Integration

Bind `clip` to a hotkey (e.g. `Cmd+P`) via Raycast for one-press phone clipboard sync.

## Default Device

All scripts default to `192.168.31.99:1122`. Pass an IP last octet to target a different device.

## Requirements

- ADB (`brew install android-platform-tools`)
- Android device with ADB over TCP enabled
