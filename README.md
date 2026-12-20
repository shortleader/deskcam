# Deskcam

Use your Android phone as a webcam for your Windows 11 PC — in Zoom, Microsoft Teams, Google Meet, OBS and any other app that lets you pick a camera.

- Free, up to 1080p, no watermark, no account
- Wi-Fi or USB
- Only PCs you paired can connect; video is encrypted and never goes to a server

**[Download Deskcam for Windows 11](https://github.com/shortleader/deskcam/releases/latest/download/Deskcam-Windows.zip)** · [Phone app on Google Play](https://play.google.com/store/apps/details?id=cloud.losthub.deskcam) · [Help](https://losthub.cloud/deskcam/) · [Privacy policy](https://losthub.cloud/deskcam/privacy/)

## How to start

1. Unzip the download anywhere and run `Deskcam.exe`. Windows may say "Windows protected your PC" the first time: choose "More info", then "Run anyway".
2. Press "Set up camera". Windows asks for administrator approval once. No driver is installed.
3. Open Deskcam on your phone and tap "Pair a PC".
4. On the PC, press "Add a phone" and type the 6-digit number.
5. In your video app, choose the camera "Deskcam".

Wi-Fi: the phone and the PC must be on the same network. USB: turn on USB debugging on the phone and connect the cable.

## Good to know

- Windows 11 is required. Windows 10 is not supported.
- Video only: the microphone is not sent.
- Keep the phone app open on the screen while you use it.
- To remove the virtual camera, run `Deskcam.exe --remove-camera` from an administrator prompt and delete the folder.

This repository hosts the downloads. `adb.exe`, `AdbWinApi.dll` and `AdbWinUsbApi.dll` in the package are part of the Android SDK Platform-Tools (Apache License 2.0).
