# slobot-game — public binaries

Prebuilt installers for **SLOBOT Robotics Simulation & Teleoperation**.
The application source lives in a separate private repository; this repo holds
release artifacts only.

## Ubuntu

AppImage (any recent Ubuntu, self-contained):

```bash
curl -LO https://github.com/slobot-ai/slobot-game-releases/releases/latest/download/slobot-game_0.1.0_amd64.AppImage
chmod +x slobot-game_0.1.0_amd64.AppImage
./slobot-game_0.1.0_amd64.AppImage
```

Debian package (Ubuntu 24.04+, pulls GTK/WebKit deps from apt):

```bash
curl -LO https://github.com/slobot-ai/slobot-game-releases/releases/latest/download/slobot-game_0.1.0_amd64.deb
sudo apt install ./slobot-game_0.1.0_amd64.deb
slobot-game
```

## Notes

- These builds are unsigned; verify integrity against `SHA256SUMS.txt` when present.
- Bug reports are welcome as issues here, but source changes are not accepted in this repo.