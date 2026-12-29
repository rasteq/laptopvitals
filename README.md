<div align="center">

# L A P T O P &nbsp; V I T A L S &nbsp; P R O
### *The Lightweight, Zero-Dependency Telemetry & Hardware Diagnostics Utility*

[![Live Showcase](https://img.shields.io/badge/LIVE_SHOWCASE-rasteq.github.io%2Flaptopvitals-ED2024?style=for-the-badge&logo=googlechrome&logoColor=white)](https://rasteq.github.io/laptopvitals/)
[![GitHub Repo](https://img.shields.io/badge/REPO-laptopvitals-0ea5e9?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rasteq/laptopvitals)
[![Download](https://img.shields.io/badge/DOWNLOAD-v1.4.0_PORTABLE-2563eb?style=for-the-badge&logo=windows&logoColor=white)](https://github.com/rasteq/laptopvitals/releases/latest/download/LaptopVitals-v1.4.0.exe)
[![License](https://img.shields.io/badge/LICENSE-MIT-10b981?style=for-the-badge)](LICENSE)
[![Privacy](https://img.shields.io/badge/PRIVACY-100%25_OFFLINE-a855f7?style=for-the-badge)](https://rasteq.github.io/laptopvitals/)

<br/>

> **"Engineered for clarity, speed, and accuracy. The single-binary telemetry companion built for Windows laptops and workstations."**

<br/>

[**Launch Web Showcase**](https://rasteq.github.io/laptopvitals/) &nbsp;•&nbsp; [**Download Portable Binary (.exe)**](https://github.com/rasteq/laptopvitals/releases/latest/download/LaptopVitals-v1.4.0.exe)

<br/>

<p align="center">
  <img src="assets/preview_02.png" alt="Laptop Vitals Pro Native Dark Interface" width="100%" style="border-radius: 8px; border: 1px solid #1f2430;">
</p>

</div>

<br/>

### Description

**Laptop Vitals Pro** is an ultra-fast, zero-bloat system health and hardware diagnostics tool engineered specifically for Windows laptops and workstations.

Packaging real-time hardware introspection, event-log-derived screen time analytics, battery degradation forensics, NVMe SMART telemetry, Wi-Fi security audits, installed programs and security risk detection, full responsive 104-key keyboard & 50/50 mouse and trackpad hardware testing, and junk cleaning into a single ~526 KB portable binary, Laptop Vitals Pro runs instantly on vanilla Windows without requiring any runtimes, installers, or third-party packages.

<br/>

### Key Capabilities

- **Keyboard, Mouse & Trackpad Audit Lab:** Responsive 104-key ANSI layout with container queries, hardware Caps/Num LEDs, interactive 50% SVG mouse tester (L/M/R/Side buttons, double-click & wheel counters), and 50% multi-touch gesture trackpad canvas.
- **Installed Apps & Security:** Audit all desktop apps, Store packages, hidden system components, and risk indicators.
- **Battery Forensics:** Wear level, design vs. full capacity, cycle count, and 24h history.
- **Screen Time:** Display-on hours derived from Windows Kernel sleep/wake event logs.
- **Storage SMART:** NVMe & SATA operational health, real-time temps, and volume meters.
- **Live Telemetry:** Real-time SVG polyline graphs for CPU, RAM, Disk, and Network.
- **Network & Wi-Fi:** Radio specs, link speeds, DNS latency ping, and saved Wi-Fi key viewer.
- **Data Usage & Bandwidth Telemetry:** Windows-native 30-day Wi-Fi & adapter telemetry with today, 7-day, and 30-day interactive SVG bar charts, day-by-day download/upload accounting, and zero disk bloat.
- **Security Enclave:** Windows Defender, Secure Boot, TPM 2.0, and 30-day BSOD crash logs.
- **Junk Cleaner:** One-click safe cleanup of Windows temp files and system caches.
- **Diagnostic Export:** 1-page sanitized hardware verification report to Desktop.

<br/>

### Quick Start

1. Download **`LaptopVitals-v1.4.0.exe`** from the latest release or from the **`release/`** folder.
2. Double-click to launch (zero installation or runtime dependencies required).
3. *(Optional)* Click **"Run as Administrator"** for low-level kernel, battery cycle inspection, and storage SMART sensors.

<br/>

### File Verification (SHA-256)

Verify binary integrity in Windows PowerShell:

```powershell
Get-FileHash release\LaptopVitals-v1.4.0.exe
# SHA-256: 0B47C459CD3F57B2FF427E9F48DF77FC91F5B5405514D7CB8FC112D3AA5C04AF
```

> **Windows SmartScreen / "Unknown Publisher"?**  
> This utility does not yet carry a paid EV/OV code-signing certificate, so Windows may show a standard *Unknown publisher* notice on first launch. The app runs strictly offline on localhost (`127.0.0.1`) with zero tracking or hidden network requests. Verify the SHA-256 hash above matches your download, then click **More info → Run anyway** to launch.

<br/>

---

<div align="center">

### Crafted with intention by [Shahariar Ahammed (@rasteq)](https://github.com/rasteq)

*Designed & engineered with precision for Windows laptops and workstations.*

[![Star on GitHub](https://img.shields.io/badge/Star_this_Project-laptopvitals-f59e0b?style=flat-square&logo=github)](https://github.com/rasteq/laptopvitals)

</div>
