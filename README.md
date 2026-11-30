# LOOP — Offline Video Library (PWA)

A private, offline-first short-video library with a full-screen vertical feed.

## Features
- Vertical swipe/scroll feed
- Randomized order on launch and Shuffle
- Local IndexedDB storage
- Import video files from your device
- Add direct MP4/WebM links when the host permits browser access
- Manage and delete saved videos
- Offline app shell after the first successful load

## Add videos
1. Import video files with **Choose video files**, or
2. Paste a direct MP4/WebM URL and press **Add**.
3. Android share-target support may work with compatible browsers.

**Important:** TikTok/social share URLs are usually web pages, not direct media files. This app does not bypass DRM or platform access controls. Browser CORS restrictions may also prevent fetching some direct URLs.

## Install on Android
Host this folder over HTTPS, open it in Chrome, then use **⋮ → Install app / Add to Home screen**.

## Storage and privacy
Videos are stored in this app's browser-origin IndexedDB storage, not the shared gallery. Clearing site data, uninstalling, or browser storage eviction may delete them. Backup/export is not included.

## Build status
This repository contains the Progressive Web App source. It is **not** a signed native Android APK.
