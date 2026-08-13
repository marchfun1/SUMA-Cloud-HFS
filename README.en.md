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
- Windows desktop graphical interface.
- Share entire folders, specific files, or URLs, with multi-select batch add support.
- Multi-level virtual directory management for flexible sharing structure.
- Enable, disable, delete, and drag-sort upload folders alongside other share items.
- Supports import and export of settings and share items.

### 📤 Guest Uploads
- Create separate upload folders and public upload links for different purposes.
- Set an upload password, per-file limit, total quota, expiration, and allowed formats.
- Select multiple files at once and view per-file and overall transfer progress.
- Duplicate filenames receive numbered suffixes instead of overwriting existing files.
- Optionally let guests browse and download completed uploads.

### 🌐 Remote Sharing
- Displays LAN access URL and QR Code.
- Service binds to LAN IP by default, with Windows offline environment fallback detection.
- Create temporary remote sharing URLs via Cloudflare Tunnel (**free, no registration, no Cloudflare account needed**).
- On-demand short URL generation (`suma.tw`).

### 📥 Download Experience
- Supports download speed limits (global / per-user dynamic allocation) and HTTP Range resumable downloads.
- Download password protection to secure shared content.
- Customizable HTTP sharing service logo on download page.
- Responsive download page for desktop, tablet, and mobile.
- "Back to top" floating button on download page for long list navigation.

### ⚙️ System and Settings
- Sidebar displays real-time connection count and download traffic.
- Review download and upload results, refresh the list, export CSV, or clear records.
- Supports Traditional Chinese, Simplified Chinese, and English interface; auto-detects system language on first launch.
- Automatic update check on startup: daily, weekly, or monthly frequency.

### 🔒 Security and Management Protection
- Separate admin, download, and upload passwords protect different entry points.
- Remote administration is LAN-only by default and requires an admin password before external access can be enabled.
- Common system and sensitive paths are blocked when you add shares, reducing accidental exposure.
- The sharing service can keep running after you close the Windows management window.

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
