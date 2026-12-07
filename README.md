# Hummee (Humi Skybound, web test build)

A **password-protected test build** of Hummee, a one-finger hummingbird flight game, for invited
testers. This repository holds only the static files GitHub Pages serves: a generic, unmodified
Godot 4.7.2 Web engine, a small password page, and the game pack in encrypted form
(`index.pck.enc`). The game's source code is in a private repository and is not here.

- **Play:** https://swarnjitsgill.github.io/humi-play/ (ask the owner for the password)
- **Build:** source commit `aaeec3826d3d` (also shown on the game screen once unlocked).
- **Requirements:** WebGL 2. iPhone / iPad: iOS or iPadOS 15 or newer (Safari 15+). Android:
  recent Chrome. The build is single-threaded, so it needs no special server headers.
- **Controls:** hold anywhere in the play field to climb, release to glide, slide your finger
  left or right to steer. Tap **Course** to switch courses (D7.1, D7.2, P1, Random) and **New
  run** on Random for a new layout.
- **About the protection:** the pack is only decrypted in your browser, after you type the
  password (AES-256-GCM, key from PBKDF2-SHA256). It keeps casual visitors out; it is not DRM, and
  anyone who has the password can extract the game's logic.

This is an unfinished test build: progress is not saved and nothing is collected from you. The
Godot Engine is MIT-licensed (https://godotengine.org/license).
