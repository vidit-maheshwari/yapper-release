# Yapper

Less typing. More you.

Yapper is a local voice-to-text app for **Windows 10/11 (64-bit)**,
developed and published by **Vidit Maheshwari**.

## Download

[**Download Yapper for Windows**](https://github.com/vidit-maheshwari/yapper-release/releases/latest/download/Yapper-Setup.exe)

[All releases and portable downloads](https://github.com/vidit-maheshwari/yapper-release/releases)

Run the installer, let the initial speech setup complete, then click into a text
field, hold **Right Ctrl**, speak and release. Text appears where you type.
After initial setup, dictation works offline. Python and NVIDIA software are not required.

Move and resize the pill, switch between horizontal and vertical layouts, or
right-click to quit. Login and usage tracking are disabled in the current release.

From version 2.1.4, dictation types directly without changing your clipboard.
If insertion stops, the transcript stays available in memory; choose **Copy last
transcript** from the tray only when you want to copy it. Some apps reject direct
input; Qt-editor emoji input is guarded to avoid rearranging the text.

## Signature information

Current releases use a **self-signed** code-signing certificate named Vidit Maheshwari.
This is not a certificate verified by a publicly trusted authority. Windows can
still display unknown-publisher or SmartScreen warnings. A self-signature does
not guarantee a warning-free installation or establish independent publisher trust.

Checksums are supplied in `SHA256SUMS.txt`. Keep Windows security protections enabled.

## Updates

The installed app checks for new releases and downloads updates in the background.
Choose **Restart to install update** from the tray when ready. It does not restart
while you are dictating. Settings and downloaded speech files are retained.

## About this repository

This repository hosts public Windows releases and release information.
It does not host Yapper's application source. Required third-party licenses are
included in the downloads, with separate library source/build materials where required.
Those dependency materials are not the Yapper application source.

Original contributions © 2026 Vidit Maheshwari. Applicable third-party and upstream
copyright notices and license rights remain in effect.

[Website](https://yapper-website.vercel.app/) ·
[Privacy Policy](https://yapper-website.vercel.app/privacy-policy) ·
[Terms of Service](https://yapper-website.vercel.app/terms-of-service)

Support: viditmaheshwariofficial@gmail.com
