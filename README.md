<div align="center">

# ✦ Polaris-Void

**Building native Windows tools and offline-first web experiences — engineered in English and Persian.**

<p>
  <a href="https://github.com/Polaris-Void?tab=repositories">
    <img src="https://img.shields.io/badge/Original%20Projects-20-58a6ff?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="20 Original Projects" />
  </a>
  <img src="https://img.shields.io/badge/Forks-0-3fb950?style=flat-square&labelColor=0d1117" alt="Zero Forks" />
  <img src="https://img.shields.io/badge/v5%20Releases-5%20Checksummed-a371f7?style=flat-square&labelColor=0d1117" alt="5 Checksummed v5 Releases" />
  <a href="https://polaris-void.github.io/JahanNama/">
    <img src="https://img.shields.io/badge/Live%20Demos-3-2ea043?style=flat-square&logo=githubpages&logoColor=white&labelColor=0d1117" alt="3 Live GitHub Pages Demos" />
  </a>
  <img src="https://img.shields.io/badge/Docs-EN%20%7C%20FA-d29922?style=flat-square&labelColor=0d1117" alt="Bilingual EN and FA Docs" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-8b949e?style=flat-square&labelColor=0d1117" alt="Apache-2.0 Licensed" />
</p>

<p>
  <a href="#about">About</a> ·
  <a href="#flagship-projects">Flagships</a> ·
  <a href="#interactive-web-apps">Web Apps</a> ·
  <a href="#windows-utility-toolkit">Windows Toolkit</a> ·
  <a href="#tech-stack">Tech Stack</a> ·
  <a href="#github-overview">Overview</a>
</p>

</div>

---

## About

Welcome to **Polaris-Void** — a solo open-source portfolio focused on **lean, self-contained, practical software** built without unnecessary frameworks or hidden bloat.

Every project here belongs to one of three tracks:
1. **Desktop & Browser Engineering** — A unified Python administration hub and a dual-browser Persian typography extension.
2. **Single-File Interactive Web Apps** — Offline-ready simulators, atlases, and games living inside a single `index.html`.
3. **Native Windows Administration** — Portable Batch, PowerShell, and Registry utilities built directly on OS primitives.

> **Core Philosophy:** **Native first** (`DISM`, `PnPUtil`, `Robocopy`, `attrib`, Registry, pure Web APIs) · **Offline & portable** · **Privacy-conscious** (zero telemetry by design) · **Bilingual `EN / FA`** interfaces and documentation.

---

## Flagship Projects

### 1. [Rastyar](https://github.com/Polaris-Void/Rastyar) `راستیار` — *Right-Aligned Persian Reading Companion*

<div align="center">
  <a href="https://github.com/Polaris-Void/Rastyar">
    <img src="https://raw.githubusercontent.com/Polaris-Void/Rastyar/main/preview.png" alt="Rastyar Banner" width="100%" />
  </a>
</div>

<br/>

A dual-browser (**Chrome MV3 + Firefox MV3**) extension that solves Persian readability on LTR websites using an **alignment-only model** — right-aligning Persian text paragraph by paragraph without breaking page layouts or flipping UI direction.

- **Engine:** ~4,500 lines of framework-free JS/CSS/HTML per variant · `MutationObserver` with `requestAnimationFrame` budgeting · `IntersectionObserver` parking · per-ShadowRoot traversal · `@media print` re-assertion
- **Smart Coverage:** Right-anchored Google Search (query + result language voting), browser-translation bridge, iframes, editable inputs, and recordable shortcut (`Alt+R` default)
- **Typography & Privacy:** **15 bundled offline Persian font families** (30 `.woff2` SIL OFL) + Noto Nastaliq Urdu · minimal permissions · Firefox explicit `data_collection_permissions: ["none"]` · zero telemetry

<p>
  <a href="https://github.com/Polaris-Void/Rastyar">
    <img src="https://img.shields.io/badge/Source-GitHub-30363d?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="Rastyar Source" />
  </a>
  <a href="https://github.com/Polaris-Void/Rastyar/releases">
    <img src="https://img.shields.io/badge/Release-v5%20Chrome%20%2B%20Firefox%20Zips-58a6ff?style=flat-square&labelColor=0d1117" alt="Rastyar v5 Release" />
  </a>
  <img src="https://img.shields.io/badge/Privacy-Zero%20Data%20Collection-2ea043?style=flat-square&labelColor=0d1117" alt="Zero Data Collection" />
</p>

---

### 2. [Polaris-Kit-Pro](https://github.com/Polaris-Void/Polaris-Kit-Pro) — *Unified Windows Administration Hub*

The architectural centerpiece of the Windows toolchain: a **1,767-line Python / CustomTkinter** desktop application packaged via PyInstaller into a single UAC-elevated executable (`Polaris-Kit-Pro.exe`, ~20.4 MB) that unifies **11 standalone Polaris-Void system utilities** inside one modern dark GUI.

- **Embedded Payloads:** Base64-bundled native `.bat` / `.reg` / `.ico` modules staged on demand into `%TEMP%` with automatic path patching
- **Desktop Craft:** Real-time stdout/stderr streaming (`CREATE_NO_WINDOW`), clean child-process-tree termination, backup vault inspectors, embedded `Vazirmatn` fonts with `arabic-reshaper` + `python-bidi` RTL shaping
- **Built-in Docs:** Hand-rolled Markdown renderer displaying bilingual `EN / FA` documentation for all bundled modules right inside the app

<p>
  <a href="https://github.com/Polaris-Void/Polaris-Kit-Pro">
    <img src="https://img.shields.io/badge/Source-GitHub-30363d?style=flat-square&logo=github&logoColor=white&labelColor=0d1117" alt="Polaris-Kit-Pro Source" />
  </a>
  <a href="https://github.com/Polaris-Void/Polaris-Kit-Pro/releases">
    <img src="https://img.shields.io/badge/Download-v5%20EXE%20(20.4%20MB)-58a6ff?style=flat-square&labelColor=0d1117" alt="Polaris-Kit-Pro v5 EXE" />
  </a>
  <img src="https://img.shields.io/badge/Stack-Python%20%7C%20CustomTkinter-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117" alt="Python CustomTkinter" />
</p>

---

## Interactive Web Apps

*Four standalone single-file HTML5 projects — three running completely offline with live GitHub Pages demos.*

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://polaris-void.github.io/JahanNama/">
        <img src="https://raw.githubusercontent.com/Polaris-Void/JahanNama/main/preview.png" alt="JahanNama Offline World Globe" width="100%" />
      </a>
      <h3 align="center"><a href="https://github.com/Polaris-Void/JahanNama">JahanNama</a> · <code>جهان‌نما</code></h3>
      <p align="center">
        <strong>Interactive offline world atlas in a single HTML file</strong> (3,113 lines · zero network requests). Hand-rolled orthographic Canvas 2D projection featuring <strong>242 countries</strong> (12,870 vertices), all <strong>31 provinces of Iran</strong>, Admin-1 outlines for 77 countries, a real solar-physics day/night terminator (±12h dial), choropleth density view, and forgiving bilingual <code>EN / FA</code> search.
      </p>
      <p align="center">
        <a href="https://polaris-void.github.io/JahanNama/"><img src="https://img.shields.io/badge/Live%20Demo-Launch-2ea043?style=flat-square&logo=githubpages&logoColor=white&labelColor=0d1117" alt="JahanNama Live Demo" /></a>
        <a href="https://github.com/Polaris-Void/JahanNama/releases"><img src="https://img.shields.io/badge/v5-1.4%20MB%20HTML-58a6ff?style=flat-square&labelColor=0d1117" alt="JahanNama v5" /></a>
      </p>
    </td>
    <td width="50%" valign="top">
      <a href="https://polaris-void.github.io/CyberDeck/">
        <img src="https://raw.githubusercontent.com/Polaris-Void/CyberDeck/main/preview.png" alt="CyberDeck v5 Hacker Desktop Simulator" width="100%" />
      </a>
      <h3 align="center"><a href="https://github.com/Polaris-Void/CyberDeck">CyberDeck v5</a></h3>
      <p align="center">
        <strong>Browser-based hacker desktop environment simulator</strong> (5,100 lines · zero dependencies). Ships <strong>8 built-in apps</strong> (<code>terminal</code>, <code>netmon</code>, <code>netmap</code>, <code>files</code>, <code>crypto</code>, <code>sysmon</code>, <code>radar</code>, <code>war</code>), Windows-style edge/corner snapping, a <code>localStorage</code> virtual file system, WebCrypto lab, WebAudio FX, per-country war AI, and <strong>8 languages</strong> (<code>EN</code> default · <code>FA</code> RTL switch).
      </p>
      <p align="center">
        <a href="https://polaris-void.github.io/CyberDeck/"><img src="https://img.shields.io/badge/Live%20Demo-Launch-2ea043?style=flat-square&logo=githubpages&logoColor=white&labelColor=0d1117" alt="CyberDeck Live Demo" /></a>
        <a href="https://github.com/Polaris-Void/CyberDeck/releases"><img src="https://img.shields.io/badge/v5-370%20KB%20HTML-58a6ff?style=flat-square&labelColor=0d1117" alt="CyberDeck v5" /></a>
      </p>
    </td>
  </tr>
</table>

| Project | Stack | What It's For | Links |
| :--- | :---: | :--- | :---: |
| **[Ant-Colony-Simulator](https://github.com/Polaris-Void/Ant-Colony-Simulator)** | `HTML5` `Canvas` | **Swarm-intelligence sandbox** (2,326 lines · zero network requests) — Pheromone outbound/return trails, 3 ant castes, 6 scenarios, 8 terrains × 12 themes, synthesized WebAudio, and bilingual `FA / EN` UI. | [Live Demo](https://polaris-void.github.io/Ant-Colony-Simulator/) · [v5 HTML](https://github.com/Polaris-Void/Ant-Colony-Simulator/releases) |
| **[MMM](https://github.com/Polaris-Void/MMM)** · `شاهرنگ` | `HTML5` `three.js` | **ShahRang · 3D Ludo** (1,192 lines · newest project) — Persian luxury edition 4-player 3D Ludo with AI bots and bilingual `EN / FA` event log. Uses `three.js r160` & Google Fonts via CDN *(documentation & license in progress)*. | [Source](https://github.com/Polaris-Void/MMM) |

---

## Windows Utility Toolkit

*All 14 standalone Windows utilities — portable, transparent, OS-native, and free of third-party bloat.*

### Backup & Driver Management
| Repository | Stack | What It's For |
| :--- | :---: | :--- |
| **[Win-User-Backup](https://github.com/Polaris-Void/Win-User-Backup)** | `Batch` `Registry` | Automated backup & restore for the 6 user shell folders using **dynamic registry GUID resolution** and optimized `Robocopy` (not hardcoded `%USERPROFILE%`). |
| **[Win-Drv-Backup](https://github.com/Polaris-Void/Win-Drv-Backup)** | `Batch` `DISM` | Zero-dependency backup & restore of third-party OEM drivers using native `DISM /Export-Driver` and recursive `PnPUtil`. |
| **[Win-Display-Drv-Backup](https://github.com/Polaris-Void/Win-Display-Drv-Backup)** | `Batch` `PowerShell` | One-click **GPU driver** backup & restore filtered strictly to the Display class GUID (`NVIDIA / AMD / Intel`) via `Get-WindowsDriver` + `PnPUtil`. |

### Privacy, System & Drive Protection
| Repository | Stack | What It's For |
| :--- | :---: | :--- |
| **[System-Hide](https://github.com/Polaris-Void/System-Hide)** | `Batch` *(783-line TUI)* | Full interactive console attribute manager (`+s +h` / `-s -h`) with hand-drawn ASCII UI, drag-and-drop safe arg stashing, and range multi-select (`1 3-5`) — zero PowerShell. |
| **[Explorer-Settings-Tweaker](https://github.com/Polaris-Void/Explorer-Settings-Tweaker)** | `Batch` `Registry` | Self-elevating File Explorer preset applying 8 documented `HKCU` tweaks for privacy & power users (disables Recent/Frequent/Cloud noise, shows extensions & hidden files). |
| **[Win-Spotlight-Icon-Toggle](https://github.com/Polaris-Void/Win-Spotlight-Icon-Toggle)** | `Registry (.reg)` | Safe, reversible per-user toggle to hide or restore Windows Spotlight's *"Learn about this picture"* desktop icon while keeping rotating wallpapers active. |
| **[USB-Immunizer-Customizer](https://github.com/Polaris-Void/USB-Immunizer-Customizer)** | `Batch` `.ico` | Blocks auto-created junk folders on USB flash drives via `+h +s` decoy folders and brands the drive with a custom icon and `autorun.inf` label. |

### Network & Troubleshooting
| Repository | Stack | What It's For |
| :--- | :---: | :--- |
| **[Reset-DNS-Proxy](https://github.com/Polaris-Void/Reset-DNS-Proxy)** | `Batch` `PowerShell` | One-shot connectivity recovery: resets DNS to automatic (DHCP) across all adapters, disables user/system proxies, and flushes the DNS cache. |
| **[Windows-No-Internet-Fix](https://github.com/Polaris-Void/Windows-No-Internet-Fix)** | `Batch` `Registry` | Fixes false *"No Internet Access"* tray warnings by restarting `NlaSvc` in one click and toggling Windows NCSI active internet probing (`EnableActiveProbing`). |

### Auditing & Reporting
| Repository | Stack | What It's For |
| :--- | :---: | :--- |
| **[Directory-SHA256-Tree-Exporter](https://github.com/Polaris-Void/Directory-SHA256-Tree-Exporter)** | `Batch` `PowerShell` | Forensic directory mapper combining a recursive visual tree, file metadata, and per-file **SHA-256 hashes** (`Get-FileHash`) into a UTF-8 audit log. |
| **[Directory-Tree-Exporter](https://github.com/Polaris-Void/Directory-Tree-Exporter)** | `Batch` `PowerShell` | Exports clean recursive Unicode box-drawing directory trees with sizes, timestamps, and aggregate summary statistics in UTF-8 encoding. |

### File, Media & Console
| Repository | Stack | What It's For |
| :--- | :---: | :--- |
| **[Media-Extension-Standardizer](https://github.com/Polaris-Void/Media-Extension-Standardizer)** | `Batch` | Recursively standardizes **50+ image extensions → `.jpg`** and **40+ video extensions → `.mp4`** (rename only, collision-safe `Name (1).ext`). |
| **[Unpack-Subfolders](https://github.com/Polaris-Void/Unpack-Subfolders)** | `Batch` | Recursively flattens nested subdirectories by moving all files into the parent folder safely with self-skip and collision protection. |
| **[Matrix-Console-Simulator](https://github.com/Polaris-Void/Matrix-Console-Simulator)** | `Batch` | Lightweight 15-line retro green-on-black terminal loop (`color 0a` + `dir /s`) for nostalgia and Matrix-style console fun. |

> 💡 **Want 11 of these native utilities bundled in a single GUI?** Grab the checksummed executable from **[Polaris-Kit-Pro Releases →](https://github.com/Polaris-Void/Polaris-Kit-Pro/releases)**

---

## Tech Stack

<p>
  <img src="https://img.shields.io/badge/Windows%20Batch-4D4D4D?style=flat-square&labelColor=0d1117" alt="Windows Batch" />
  <img src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white&labelColor=0d1117" alt="PowerShell" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white&labelColor=0d1117" alt="Python" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black&labelColor=0d1117" alt="JavaScript" />
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white&labelColor=0d1117" alt="HTML5" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&labelColor=0d1117" alt="CSS3" />
  <img src="https://img.shields.io/badge/Chrome%20MV3-4285F4?style=flat-square&logo=googlechrome&logoColor=white&labelColor=0d1117" alt="Chrome MV3" />
  <img src="https://img.shields.io/badge/Firefox%20MV3-FF7139?style=flat-square&logo=firefoxbrowser&logoColor=white&labelColor=0d1117" alt="Firefox MV3" />
  <img src="https://img.shields.io/badge/three.js-000000?style=flat-square&logo=threedotjs&logoColor=white&labelColor=0d1117" alt="three.js" />
  <img src="https://img.shields.io/badge/GitHub%20Pages-222222?style=flat-square&logo=githubpages&logoColor=white&labelColor=0d1117" alt="GitHub Pages" />
</p>

| Layer | Tools, APIs & Internals |
| :--- | :--- |
| **Desktop & Packaging** | `CustomTkinter` · `Pillow` · `arabic-reshaper` · `python-bidi` · `PyInstaller (--onefile)` · Base64 payload staging |
| **Windows Internals** | `DISM` · `PnPUtil` · `Robocopy` · `Windows Registry (HKCU / HKLM)` · `NlaSvc / NCSI` · `attrib` · `Get-FileHash` · `Get-WindowsDriver` |
| **Browser & Web APIs** | `Manifest V3` · `Canvas 2D` · `WebCrypto` · `WebAudio` · `MutationObserver` · `IntersectionObserver` · `Shadow DOM` · `chrome.storage.sync` · `localStorage VFS` |
| **Typography & i18n** | 15 bundled **SIL OFL** Persian font families (`.woff2`) · `Vazirmatn` · `unicode-bidi: plaintext` · RTL/LTR bilingual UX · 8-language i18n (`CyberDeck`) |

---

## GitHub Overview

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=Polaris-Void&show_icons=true&hide_border=true&bg_color=0d1117&title_color=58a6ff&icon_color=79c0ff&text_color=c9d1d4&include_all_commits=true" alt="Polaris-Void GitHub Stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Polaris-Void&layout=compact&langs_count=6&hide_border=true&bg_color=0d1117&title_color=58a6ff&text_color=c9d1d4" alt="Polaris-Void Top Languages" />
</div>

<p align="center">
  <sub>
    <strong>20 original repositories</strong> · <strong>0 forks</strong> · <strong>5 checksummed v5 releases</strong> · <strong>3 live GitHub Pages apps</strong> · <strong>19 repos</strong> with bilingual <code>EN / FA</code> docs, <code>Apache-2.0</code> &amp; <code>SECURITY.md</code>
  </sub>
</p>

---

<div align="center">
  <sub>
    Please review each repository's <code>README.md</code>, <code>SECURITY.md</code>, and license before running system utilities.<br/>
    <a href="https://github.com/Polaris-Void?tab=repositories">All 21 Repositories</a> ·
    <a href="https://github.com/Polaris-Void/Polaris-Kit-Pro">Polaris-Kit-Pro</a> ·
    <a href="https://github.com/Polaris-Void/Rastyar">Rastyar</a> ·
    <a href="https://github.com/Polaris-Void/Polaris-Void">Profile Source</a>
  </sub>
</div>
