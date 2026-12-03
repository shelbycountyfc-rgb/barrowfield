# Barrowfield

A top-down action-adventure prototype: one screen per room, real-time 2D
lighting, and painted art cut from photographs by the project's own tools.
A meadow, a barrow cut into the hillside, and the dark under it.

![The field: a stone-kerbed path running up to the barrow's dark doorway, a pond on the left, the player at the foot of the path](screenshot-field.jpg)

Native Windows and Linux builds. Original work, not affiliated with Nintendo and
containing no Nintendo assets.

**The builds are released as [v1.0.0](https://github.com/shelbycountyfc-rgb/barrowfield/releases/tag/v1.0.0).**
This repository holds this page and the checksums; the source code is private.

## Download

| System | Build |
| --- | --- |
| Windows 10/11 (x64) | [`Barrowfield-1.0.0-Windows-x64.zip`](https://github.com/shelbycountyfc-rgb/barrowfield/releases/download/v1.0.0/Barrowfield-1.0.0-Windows-x64.zip) |
| Linux (x64) | [`Barrowfield-1.0.0-Linux-x64.zip`](https://github.com/shelbycountyfc-rgb/barrowfield/releases/download/v1.0.0/Barrowfield-1.0.0-Linux-x64.zip) |
| Checksums (SHA-256) | [`SHA256SUMS.txt`](https://github.com/shelbycountyfc-rgb/barrowfield/raw/main/SHA256SUMS.txt) |

Each zip holds one self-contained program and a short `README.txt`, so there is
nothing to install: unzip, then run `Barrowfield.exe` on Windows or
`./Barrowfield.x86_64` on Linux.

## Verify what you downloaded

`SHA256SUMS.txt` lists the SHA-256 of both zips and is regenerated whenever the
builds are republished.

**Linux / macOS**, in the folder with the zips:

```bash
sha256sum -c SHA256SUMS.txt      # macOS: shasum -a 256 -c SHA256SUMS.txt
```

**Windows (PowerShell)**, in the folder with the zips:

```powershell
Get-FileHash .\Barrowfield-1.0.0-Windows-x64.zip -Algorithm SHA256
```

Compare the printed hash with the matching line in `SHA256SUMS.txt`; both lines
must read `OK`.

## Controls

WASD or the arrow keys (or a gamepad stick) to walk. Walk into the dark opening
at the top of the field to enter the barrow, and back out of its south doorway
to return to the field.

## Notes

- Windows SmartScreen warns on first launch because the build is not code
  signed. Choose **More info → Run anyway**.
- Vulkan is the default renderer and gives the intended look. On a machine with
  no working Vulkan driver the game falls back to OpenGL: the fallback has its
  own linear-light grade, so brightness, contrast and colour are graded to match
  the Vulkan build, but the glow is approximated with a shader bloom and 2D MSAA
  is unavailable, so edges are a little harder. The game says so in the corner.
  Force that path with `--rendering-driver opengl3` if Vulkan misbehaves.
- The Linux zip keeps the executable bit. If your extractor drops it:
  `chmod +x Barrowfield.x86_64`.
- Save data and screenshots go to the Godot user data folder
  (`%APPDATA%\Godot\app_userdata\Barrowfield` on Windows).

## Copyright

Copyright (c) 2026 Johnson Script Design. All rights reserved.
