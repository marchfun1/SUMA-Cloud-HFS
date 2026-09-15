# SUMA Cloud-HFS

### Cloud HTTP File Sharing / Cloud-based HTTP File Sharing Tool

SUMA Cloud-HFS (Cloud HTTP File Sharing) is a free, no-account-required cross-platform service for sending and receiving files. You can share files on a local network, create guest upload folders, or use Cloudflare Tunnel for temporary remote download and upload access. Developed by [LOCALSOFT Digital Studio](https://suma.tw).

Cloudflare Tunnel creates temporary public links **without registration or a Cloudflare account**. Remote guests can download shared files or upload files to a folder you select, without a static public IP or router port forwarding.

---

## Quick Start

1. Launch Cloud-HFS.
2. Add folders or files in the "Share Management" panel.
3. Return to the dashboard and start the sharing service.
4. Share the displayed URL or QR Code with the recipient.

*For cross-network sharing, enable "Cloudflare Sharing" and start remote sharing.*

*To receive files, enable uploads under "System Settings > Upload," create an upload folder, and give its upload link to your guests.*

> 💡 **Linux CLI Server Version**: If you are running on a Linux server, NAS, or headless environment, see the [Linux Build and CLI Usage Guide](COMPILE_LINUX.md).

---

## Overview

Cloud-HFS provides a graphical interface for HTTP file sharing and guest uploads. You can configure the site name, port, speed limits, resumable downloads, and share passwords. Each upload folder can also define a password, per-file limit, total quota, expiration, and allowed formats. Download and upload records appear together so you can track transfer results.

---

## Features

### 📂 Share Management
- Windows desktop graphical interface that stays resident in the system tray upon closing for instant reopening.
- Share entire folders, specific files, or URLs, with multi-select batch add support.
- Real-time path existence verification: automatically checks local paths upon enabling shares or starting the service; displays alerts and marks items as "Lost" if moved or deleted to prevent publishing broken links.
- Multi-level virtual directory management with recursive sub-item checks and cascading disable protection.
- Enable, disable, delete, and drag-sort upload folders alongside other share items.
- Supports import and export of settings and share items (with native file save dialogs).

### 📤 Guest Uploads
- Create separate upload folders and public upload links for different purposes.
- Set an upload password, per-file limit, total quota, expiration, and allowed formats.
- Select multiple files at once and view per-file and overall transfer progress.
- Duplicate filenames receive numbered suffixes instead of overwriting existing files.
- Optionally let guests browse and download completed uploads.
- Public upload pages fully support trilingual localization and dark/light theme switching.

### 🎬 Media Streaming (Plus)
- Supports audio and high-definition video playback in a new browser tab via HTTP Range streaming with seamless progress seeking.
- Distinct action buttons (purple for Play, blue for Download, green for View) clearly separate online preview from local downloading.
- Automatic loading for same-directory `.srt` and `.vtt` video subtitles, with customizable font size, position, text color, and background opacity.
- Smart video codec compatibility detection (H.264 and HEVC/H.265).
- Media streaming strictly respects global bandwidth limits, per-user rate limiting, and concurrent connection caps.

### 🌐 Remote Sharing
- Displays LAN access URL and QR Code.
- Service binds to LAN IP by default, with Windows offline environment fallback detection.
- Create temporary remote sharing URLs via Cloudflare Tunnel (**free, no registration, no Cloudflare account needed**).
- Cloudflare component download features official SHA-256 Checksum integrity verification and secure updates.
- On-demand short URL generation (`suma.tw`), automatically cleaned up when remote sharing is stopped.

### 📥 Download & Browsing Experience
- **Dual List & Thumbnail View Modes**: The public download page supports toggling between list and thumbnail views, automatically saving visitor preferences in browser storage.
- **Smart Thumbnail Generation & Caching**: Image and video thumbnails are generated on-demand as WebP caches by the server, while other file types display pure vector SVG icons; supports one-click cache clearing from the admin console.
- **Batch ZIP Packaging Download**: Check multiple files and folders to download as a real-time streamed ZIP64 archive (with file count and total size safeguards).
- **Intuitive Pagination Navigation**: Page navigation supports clickable numbered buttons (`1 2 3...`), ellipsis collapse, active theme highlighting, and responsive mobile layout.
- **Dark/Light Theme Toggle**: Public download and upload pages provide an instant dark/light mode toggle (☀️ / 🌙), remembering visual preferences via cookies.
- Supports download speed limits (global / per-user dynamic allocation) and HTTP Range resumable downloads.
- Customizable HTTP sharing service logo on download page and "Back to Top" floating button.

### ⚙️ System & Desktop Integration
- System tray menu supports dynamic toggling between "Start Sharing Service" and "Stop Sharing Service", keeping in sync with the background daemon.
- Safe exit confirmation prompt when quitting while file sharing is active to prevent accidental interruptions.
- Sidebar displays real-time connection count and download traffic.
- Review download and upload audit records, manual refresh, export UTF-8 BOM CSV, or clear records.
- Supports Traditional Chinese, Simplified Chinese, and English interface; auto-detects system language on first launch.
- Automatic update check on startup: daily, weekly, or monthly frequency.

### 🔒 Security and Access Protection
- **Argon2id Password Hashing**: Admin passwords are saved using the Argon2id slow hashing algorithm with random salts for strong protection against brute-force attacks.
- **HMAC-Signed Secure Cookies**: Public download and folder password authentications issue time-limited HMAC-signed cookies (with HttpOnly, SameSite, and Secure flags), preventing plaintext leakage and script access.
- **SSRF & Injection Protection**: URL metadata endpoints strictly filter private IP ranges and loopback; admin outputs are thoroughly HTML-escaped against XSS.
- **Path & Hierarchy Protection**: Sensitive system directories (Windows, Linux, macOS) are strictly blocked; disabling a parent folder automatically cascades to disable all sub-items.
- Remote administration is LAN-only by default and requires an admin password before external access can be enabled.

---

## Beta Test Version

Beta test versions may have a usage expiry date. This is not a paywall — the purpose is to keep testers on a recent version so they can report issues and help improve stability, security, and overall experience. When the expiry approaches, the program preserves the ability to export settings, so users can save their configuration before updating to the latest version.

---

## Version Check

Go to "Basic Settings" > "Check for Updates" and choose daily, weekly, or monthly. The default is weekly. The program checks the official SUMA version list on startup according to your frequency; when a new version is found, it shows the update details and a download button.

After changing and saving the check frequency, Cloud-HFS immediately runs a version check. A failed check does not affect file sharing services.

---

## License and Terms of Use

Detailed license and copyright information has been moved to:
* [LICENSE_zh-TW.md](LICENSE_zh-TW.md) (繁體中文)
* [LICENSE_zh-CN.md](LICENSE_zh-CN.md) (简体中文)
* [LICENSE_en.md](LICENSE_en.md) (English)

---

## About the Author

- **Author:** LOCALSOFT Digital Studio
- **Website:** [https://suma.tw](https://suma.tw)

---

Copyright 2026 [LOCALSOFT Digital Studio](https://suma.tw). All rights reserved.
