# DeskBuddy releases

Release files only: the Doraemon app (Windows installer, Android APK, iPhone .ipa),
Doraemon firmware (`.bin` for each board) and the panda's 3D print file.
No source code lives here. The website is at
https://abhiraj-2706.github.io/DeskBuddy-releases/.

The app and Doraemon check this repo's releases for updates by themselves,
so nobody needs to add a GitHub token.

- App releases are tagged `app-v<version>`.
- Firmware releases are tagged `v<version>`; the newest firmware is the "Latest" release.

## 3D print the panda

[`3d/DeskBuddy-Panda-color.3mf`](3d/DeskBuddy-Panda-color.3mf): the panda in colour, a Bambu Studio
project with the colours already set (it also opens in OrcaSlicer and PrusaSlicer). Three filaments:
white (body), black (ears, arms, eye patch) and navy (cheeks). Use an AMS or another multi-colour
printer, or print each part on its own.
