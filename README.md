# 🚀 Loadr - Universal Media Downloader

**Loadr** is a premium, open-source mobile application built with Flutter designed to redefine media extraction. By bridging the gap between mobile UI and heavy backend scraping tools, Loadr brings a desktop-grade downloading engine right into your pocket.

---

## 🧠 Why Loadr? (The Architecture)

Traditional downloading apps rely on centralized Node.js/Python servers to extract video links. This architecture easily gets crushed by **Server IP Bans** and heavy rate limits. 

Loadr completely eliminates the backend. It runs a fully embedded **Python environment (yt-dlp)** natively on the client-side using Flutter's Native Platform Channels. This means every request goes through your own residential IP, making it completely bulletproof against scraping blocks.

---

## 🏗️ Technical Deep Dive & Engineering Challenges

Building a serverless, client-side media extractor on a mobile OS came with severe technical roadblocks. Here is how those engineering challenges were solved:

### 1. Embedded Python Runtime inside Flutter (The Core Engine)
* **Challenge:** Flutter runs on Dart, while the absolute best media extraction library (`yt-dlp`) is written in Python/C. Running an external server was out of the question due to IP blocking.
* **Solution:** Embedded a lightweight Python runtime environment directly inside the Android/iOS native layer. Communication between Flutter's Dart code and the Python environment is handled via **Asynchronous Native Platform Channels**. Dart serializes extraction requests, passes them over the native bridge, and Python executes the high-performance parsing on a separate thread to keep the UI silky smooth.

### 2. Over-The-Air (OTA) Engine Updates
* **Challenge:** Streaming platforms (like YouTube, TikTok, and streaming sites) change their frontend code almost daily to block scrapers. Forcing users to download a new APK from the app store every time a site breaks is a terrible UX.
* **Solution:** Implemented an autonomous **OTA Updater**. Every time Loadr boots up, it silently performs a handshake with a secure GitHub repository. If a newer bundle of `yt-dlp` extractors is available, the app dynamically downloads and replaces the local Python scripts in the background. The app heals itself without a single app store update!

### 3. Asynchronous DASH Merging via Native FFmpeg
* **Challenge:** High-quality videos (1080p, 2K, 4K) are served via DASH (Dynamic Adaptive Streaming over HTTP), meaning the video stream and audio stream are two separate files. Merging them on a mobile device requires immense computing power and can trigger OS memory crashes.
* **Solution:** Integrated an optimized **Native FFmpeg binary** compiled for ARM architectures. The app streams the separate packets into temporary storage chunks, and invokes FFmpeg as a background sub-process to remux the tracks into a high-fidelity MP4 container seamlessly.

### 4. Headless Cookie Synchronization
* **Challenge:** Private content, age-restricted videos, or authenticated educational course streams block guest scrapers instantly.
* **Solution:** Implemented a secure, headless webview container. When a user authenticates, a custom synchronization manager programmatically extracts the active `Session Cookies` from the secure browser storage layer and injects them directly into the native Python engine environment, bypassing complex OAuth walls.

---

## ✨ Core Features

### 🕵️‍♂️ 1. Stealth Network Extractor
When visiting movie or video streaming sites, Loadr's built-in smart browser sniffs the network layer. It automatically intercepts, cleans, and extracts raw video streams, bypassing pop-up ads and Cloudflare protection. It can automatically pull down whole series episodes sequentially.

### 🌍 2. Universal Video & Audio Extraction
Supports downloading from virtually any modern video/social platform. Choose your exact format, from low data usage up to high-quality **4K DASH streams**, or extract **pure audio tracks** instantly.

### ✂️ 3. Native Post-Download Trimming
No need to waste storage keeping a 2-hour video for a 15-second clip. Loadr embeds native **FFmpeg** to let you precisely clip and trim your downloaded files straight from the local library manager after they finish downloading.

### 📚 4. Intelligent Playlist Management
Parse massive playlists smoothly. Includes a customizable Fetch Limit and a parallel task manager capped strictly to protect your phone's RAM and prevent anti-DDoS blocks from servers.

### ⚙️ 5. Bulletproof Background Queue
Utilizes foreground services and Dart Isolates to ensure your massive downloads finish safely in the background even if you clear the app from your recent history (Swiped away).

---

## 🛠️ Tech Stack & Concepts Covered
- **Cross-Platform UI:** Flutter & Dart
- **Native Interoperability:** Platform Channels (Dart-to-Native-to-Python C-API)
- **Scraping Engine:** On-device Python environment with dynamic `yt-dlp` hooks
- **Media Processing:** Native `FFmpeg` binary compilation
- **Concurrency:** Dart Isolates & Multi-threaded Background Services
- **State Management:** True Stateful Pause/Resume architecture

---

## 📥 Getting Started & Installation

To download and experience Loadr yourself, grab the latest pre-compiled production APK from our Releases section:

👉 **[Download Latest Loadr APK](https://github.com/amrsaeedcse/LoaderApp/releases/latest)**

---

## 🤝 Feedback & Contributions
If you encounter any bugs, issues, or have feature requests, please open an issue in this repository. Feedback and architectural code reviews from fellow Software Engineers are highly appreciated!

---
*Developed with 💙 by Amr Abdelazim*
