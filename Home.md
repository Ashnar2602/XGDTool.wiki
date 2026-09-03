# Welcome to the XGDTool Wiki

<p align="center">
  <img src="images/logo.png" alt="XGDTool Logo" width="260">
</p>

**XGDTool** (High-Performance Fork by **Ashnar2602**) is the comprehensive, unified disc image converter and optimization suite for **Original Xbox** and **Xbox 360** games. It runs natively across **Windows** (GUI & CLI) and **Android** (Material 3 Dark App with Zero-Copy direct storage access).

---

## 🌐 Documentation Languages / Lingue dei Manuali

Select your preferred language for the comprehensive user manual:

| Language | Page Link | Description |
| :--- | :--- | :--- |
| 🇮🇹 **Italiano** | [[Manuale Utente (Italiano)|Guida-Uso-Italiano]] | Guida all'uso completa, formati, RGH/JTAG, Zero-Copy e risoluzione problemi |
| 🇬🇧 **English** | [[User Manual (English)|User-Manual-English]] | Complete user guide, format conversions, RGH, Zero-Copy, and troubleshooting |
| 🇩🇪 **Deutsch** | [[Benutzerhandbuch (Deutsch)|User-Manual-German]] | Ausführliches Benutzerhandbuch, Formate, RGH-Integration und Fehlerbehebung |
| 🇪🇸 **Español** | [[Manual de Usuario (Español)|User-Manual-Spanish]] | Manual de usuario completo, formatos, emuladores, Zero-Copy y solución de problemas |
| 🇫🇷 **Français** | [[Manuel Utilisateur (Français)|User-Manual-French]] | Manuel d'utilisation complet, formats, émulateurs, Zero-Copy et dépannage |
| 🇵🇹 **Português** | [[Manual do Usuário (Português)|User-Manual-Portuguese]] | Manual completo do usuário, formatos, emuladores, Zero-Copy e solução de problemas |
| 🇨🇳 **简体中文** | [[用户手册 (简体中文)|User-Manual-Chinese]] | 完整用户指南、格式转换说明、Zero-Copy 直接存储以及故障排除 |

---

## 🚀 Key Highlights & Architecture

* **High-Throughput 2 MB Sequential I/O**:
  Replaces legacy 2 KB micro-syscall loops with 2 MB sequential batches, reducing OS syscall overhead by over 99.9% and saturating modern NVMe/UFS storage controllers.
* **Zero-Copy Android Storage Engine**:
  Converts directly in place on your device via `MANAGE_EXTERNAL_STORAGE` and real SAF path resolution, eliminating 15–20 GB of duplicate cache writes.
* **Zero-Overhead Streaming Checksums**:
  Calculates CRC32, MD5, and hardware-accelerated SHA-1 (SHA-NI) in RAM on the fly while sectors are written to disk. Re-reading 8 GB discs after creation is eliminated.
* **Lock-Free Multithreaded Compression**:
  Batch coordinator with atomic work-stealing compresses CSO and CCI images across all CPU threads without mutex contention or individual heap allocations.
* **Multi-Core Parallel ZArchive (Zstd)**:
  Compresses 4 MB data block batches concurrently across all CPU threads while preserving Cemu/ZArchive format integrity and ultra-fast (~2 GB/s) emulator decompression speed.
* **100% Bit-for-Bit Verification**:
  Compatible with original Xbox hardware, Xbox 360 RGH/JTAG consoles, disc burning utilities (ImgBurn with `.dvd` LayerBreak), and emulators (Xenia, Cemu).

---

## 📱 Targets & Platforms

1. **XGDTool-GUI (Windows)**:
   Modern desktop interface built with wxWidgets, Dark Mode, Drag & Drop queue manager, and live progress indicators.
2. **XGDTool-CLI (Windows)**:
   Standalone, dependency-free command-line executable for automation scripts, terminal power users, and batch workflows.
3. **XGDTool-Android (Android 8.0+)**:
   Native Kotlin application featuring a Material 3 Xbox Dark interface, foreground service conversion, Zero-Copy direct storage access, and 7-language localization.

---

## 📚 Deep-Dive Articles

* [[Formats Comparison & Technical Specifications|Formats-Comparison-and-Specifications]]
* [[Zero-Copy Android Storage Architecture|Zero-Copy-Storage-Architecture]]
* [[Building from Source Guide|Building-from-Source]]

---

## 📥 Downloads & Releases

Pre-compiled release binaries and APKs are available on the GitHub Releases page:
👉 **[Download XGDTool v1.3.1 Releases](https://github.com/Ashnar2602/XGDTool/releases)**
