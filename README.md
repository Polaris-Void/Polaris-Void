<div align="center">

# ✦ Polaris-Void

**Lightweight, native, zero-dependency Windows utilities • Sysadmin automation • Privacy-first tools**

<p>
  <a href="https://github.com/Polaris-Void?tab=repositories">
    <img src="https://img.shields.io/badge/Repositories-21%20Public-58a6ff?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="Public Repositories" />
  </a>
  <a href="https://github.com/Polaris-Void?tab=followers">
    <img src="https://img.shields.io/github/followers/Polaris-Void?style=flat-square&color=79c0ff&labelColor=0d1117" alt="Followers" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows11&logoColor=white&labelColor=0d1117" alt="Windows 10/11" />
  <img src="https://img.shields.io/badge/Telemetry-Zero-2ea043?style=flat-square&labelColor=0d1117" alt="Zero Telemetry" />
  <img src="https://img.shields.io/badge/Dependencies-Native%20First-8b949e?style=flat-square&labelColor=0d1117" alt="Native First" />
</p>

</div>

---

### About

Welcome to **Polaris-Void** — a focused collection of open-source utilities built around practical system administration, Windows optimization, reliable backup workflows, and privacy-respecting browser tooling.

Every tool here follows a simple philosophy: **solve real problems cleanly using native OS capabilities, avoid unnecessary bloat, and never ship hidden telemetry.**

---

### Core Principles

- **Native & Zero-Dependency** — Built directly on proven Windows primitives (`DISM`, `PnPUtil`, `Robocopy`, Registry, `Batch`, `PowerShell`) wherever possible.
- **Privacy & Zero Telemetry** — Offline-first design with no background tracking, analytics, or external data collection.
- **Safe & Predictable** — Emphasis on collision protection, self-elevation where needed, dynamic path resolution, and clear reporting.
- **Unified Experience** — Individual CLI scripts stay portable and standalone, while **[Polaris-Kit-Pro](https://github.com/Polaris-Void/Polaris-Kit-Pro)** brings the toolkit together under one modern GUI.

---

### Flagship Projects

| Project | Stack | Highlights |
| :--- | :---: | :--- |
| **[Polaris-Kit-Pro](https://github.com/Polaris-Void/Polaris-Kit-Pro)** | `Python` | Unified, single-executable Windows administration hub and modern GUI integrating Polaris-Void's native system, backup, network, and auditing tools. |
| **[Rastyar](https://github.com/Polaris-Void/Rastyar)** | `JavaScript` | Chrome & Firefox extension that right-aligns Persian text paragraph by paragraph across the web (including right-anchored Google Search), bundled with **15 offline Persian fonts** and **zero telemetry**. |

---

### Native Windows Utilities

#### Backup & Recovery
| Utility | Stack | Description |
| :--- | :---: | :--- |
| **[Win-Drv-Backup](https://github.com/Polaris-Void/Win-Drv-Backup)** | `Batch` | Zero-dependency utility to back up and restore OEM drivers natively using `DISM` and `PnPUtil`. |
| **[Win-User-Backup](https://github.com/Polaris-Void/Win-User-Backup)** | `Batch` | Automated user shell folder backup using dynamic registry path resolution and optimized `Robocopy`. |

#### System Tweaks & Protection
| Utility | Stack | Description |
| :--- | :---: | :--- |
| **[Explorer-Settings-Tweaker](https://github.com/Polaris-Void/Explorer-Settings-Tweaker)** | `Batch` | Self-elevating script to optimize File Explorer settings for privacy and power users via native registry tweaks. |
| **[USB-Immunizer-Customizer](https://github.com/Polaris-Void/USB-Immunizer-Customizer)** | `Batch` | Immunizes USB flash drives against auto-created junk folders and supports custom drive branding/icons. |
| **[System-Hide](https://github.com/Polaris-Void/System-Hide)** | `Batch` | Zero-dependency interactive utility to hide and unhide files/folders using native System + Hidden (`+s +h` / `-s -h`) attributes. |

#### Network, Files & Reporting
| Utility | Stack | Description |
| :--- | :---: | :--- |
| **[Reset-DNS-Proxy](https://github.com/Polaris-Void/Reset-DNS-Proxy)** | `Batch` | Resets DNS to automatic (DHCP), disables system proxies, and flushes DNS cache to recover connectivity. |
| **[Directory-Tree-Exporter](https://github.com/Polaris-Void/Directory-Tree-Exporter)** | `Batch` / `PowerShell` | Generates and exports recursive visual directory tree reports in clean UTF-8 encoding. |
| **[Image-Video-Renamer](https://github.com/Polaris-Void/Image-Video-Renamer)** | `Batch` | Recursively bulk-renames 50+ image formats to `.jpg` and 40+ video formats to `.mp4` with collision protection. |

> Explore all **21 public repositories** in the [Repositories tab →](https://github.com/Polaris-Void?tab=repositories)

---

### Tech Stack & Windows Internals

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Windows%20Batch-4D4D4D?style=flat-square&logo=windows-terminal&logoColor=white" alt="Windows Batch" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Browser%20Extensions-Chrome%20%7C%20Firefox-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white" alt="Chrome and Firefox Extensions" />
</p>

**Windows Native Tooling:** `DISM` · `PnPUtil` · `Robocopy` · `Windows Registry` · `DHCP / DNS / Proxy Stack` · `NTFS File Attributes`

---

### GitHub Snapshot

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Polaris-Void&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=79c0ff&text_color=c9d1d4&include_all_commits=true" alt="Polaris-Void GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Polaris-Void&layout=compact&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d4" alt="Polaris-Void Top Languages" />
</div>

---

### Security & Authorized Use

All utilities in this profile are provided strictly for **administrative, educational, research, and authorized use** on systems you own or have explicit permission to manage. Please review each repository's license, `README.md`, and security notices prior to execution.

<div align="center">
  <sub>Built with precision under <strong>Polaris-Void</strong> • Open-source, minimal, and free of noise.</sub>
</div>