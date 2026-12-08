<a id="top"></a>

<div align="center">

<img src="docs/assets/en/01-cover.png" alt="Porsche Font Module" width="100%">

# Porsche Font Module

**718 Clean · 911 Classic · GT3 Track**  
Three themes built in. Flash, reboot, done. Self-mounted, no system partition writes.

Magisk · KernelSU · SukiSU · APatch  
Google support · FontBridge Hook · App profiles · OTA updates

<br>

<a href="README.md"><img src="https://img.shields.io/badge/简体中文-Read-dc2626?style=flat-square" alt="简体中文"></a>
<a href="README_en.md"><img src="https://img.shields.io/badge/English-Current-111827?style=flat-square" alt="English"></a>

<br><br>

<a href="https://github.com/ayss2188/porsche-font/releases/latest"><img src="https://img.shields.io/github/v/release/ayss2188/porsche-font?style=flat-square&label=Release&color=dc2626&logo=github&logoColor=white" alt="Release"></a>
<a href="https://github.com/ayss2188/porsche-font/stargazers"><img src="https://img.shields.io/github/stars/ayss2188/porsche-font?style=flat-square&label=Stars&color=0ea5e9&logo=github&logoColor=white" alt="Stars"></a>
<a href="https://github.com/ayss2188/porsche-font/releases"><img src="https://img.shields.io/github/downloads/ayss2188/porsche-font/total?style=flat-square&label=Downloads&color=22c55e&logo=github&logoColor=white" alt="Downloads"></a>
<img src="https://img.shields.io/badge/Magisk%20%7C%20KernelSU%20%7C%20APatch-✓-22c55e?style=flat-square&logo=android&logoColor=white" alt="Platform">
<img src="https://img.shields.io/badge/fonts--v9-64%2C780%20glyphs-dc2626?style=flat-square" alt="Fonts">
<img src="https://img.shields.io/badge/FontBridge%20Hook-LSPosed-0ea5e9?style=flat-square" alt="Hook">

<br><br>

<a href="#themes"><img src="https://img.shields.io/badge/🎨_Themes-0f172a?style=for-the-badge" alt="Themes"></a>
<a href="#quickstart"><img src="https://img.shields.io/badge/🚀_Quick_Start-0f172a?style=for-the-badge" alt="Quick Start"></a>
<a href="#core"><img src="https://img.shields.io/badge/🧩_How_It_Works-0f172a?style=for-the-badge" alt="How It Works"></a>
<a href="#packages"><img src="https://img.shields.io/badge/📦_Full_/_Lite-0f172a?style=for-the-badge" alt="Full / Lite"></a>
<a href="#compatibility"><img src="https://img.shields.io/badge/📱_Compatibility-0f172a?style=for-the-badge" alt="Compatibility"></a>
<a href="#mainproject"><img src="https://img.shields.io/badge/🧭_Main_Project-0f172a?style=for-the-badge" alt="Main Project"></a>
<a href="#faq"><img src="https://img.shields.io/badge/❓_FAQ-0f172a?style=for-the-badge" alt="FAQ"></a>
<a href="#donate"><img src="https://img.shields.io/badge/❤️_Support-0f172a?style=for-the-badge" alt="Support"></a>
<a href="#download"><img src="https://img.shields.io/badge/⬇️_Download-0f172a?style=for-the-badge" alt="Download"></a>

</div>

---

> [!TIP]
> This is a “flash and use” module: the Porsche-themed fonts are already inside.  
> If you want to import your own fonts, use the main project [Custom Font Switcher](https://github.com/ayss2188/custom-font-switcher).  
> **The main project and this sub-project cannot be installed together.**

<a id="themes"></a>

## 🎨 Three Themes

<p align="center">
<img src="docs/assets/en/02-themes.png" alt="718 / 911 / GT3 themes" width="100%">
</p>

| Theme | Visual focus | Best for |
|---|---|---|
| 🤍 **718 Clean** | Glyphs only; punctuation and symbols follow the system | Clean and subtle |
| ❤️ **911 Classic** | Only the clock colon becomes Guards Red `#D5001C` | Instant Porsche recognition |
| 🔥 **GT3 Track** | Colon plus `@ ! ? ! … ★` accent punctuation | Strongest impact |

All three share one variable-font skeleton. Only **digits, colon and accent punctuation** change color.  
It is a real variable font (`wght` 150–700), not fake bold/light copies.

> On flash, choose with volume keys: **[Down]** cycle, **[Up]** confirm.  
> Single-theme packages are selected automatically.

<a id="quickstart"></a>

## 🚀 Quick Start

### 1. Before flashing

```text
Disable other font modules
Disable "Default unmount modules" on KSU / APatch
Install KsuWebUI / WebUI X on Magisk
Do not install the main project and this sub-project together
```

### 2. KernelSU / SukiSU / APatch

```text
Manager → Modules → Install from storage
→ select porsche-font-*.zip
→ pick a theme with volume keys
→ reboot
→ open WebUI from the module card
```

### 3. Magisk

```text
Magisk → Modules → Install from storage
→ select the ZIP
→ pick a theme with volume keys
→ reboot
→ module card → Action → open the theme UI
```

### 4. Xiaomi / HyperOS users: do this once

If some UI parts did not change:

```text
Settings → Personalization → Font
→ switch to MiSans / Mi Lan Ting Pro once
```

This is not a module failure. The stock font has no weight axis; switching once makes the system reload the full font chain.

### 5. WebUI

```text
Currently active
Pending reboot
Replaced slots / actual mounts
Effective (per-slot verification)
```

Changing a theme needs a reboot before it becomes effective.

<a id="core"></a>

## 🧩 How It Works

### 1. Dynamic generation + hardlinks

A single Porsche variable font is 40MB+. The module cannot package a copy for every system slot.

```text
ZIP contains one core font + slot lists
→ detect the current ROM at install time
→ hardlink the target files locally
→ all slots share the same data block
```

Results:

- Download size stays around 20–83MB depending on theme count;
- 1 slot and 100 slots use the same amount of space;
- Cover install only replaces module code; theme choice and fonts are kept;
- Only uninstall removes the shared font library.

<p align="center">
<img src="docs/assets/en/03-hardlink.png" alt="Hardlinks and package size" width="100%">
</p>

### 2. Self mount: bind mount

```text
Font library file
→ bind-mounted onto a real font slot
→ /system/fonts/xxx.ttf reads the library file
→ no physical partition write
```

- Mounted with `remount,bind,ro`;
- Every slot shares one file;
- Mounts disappear on reboot;
- Includes `skip_mount`;
- Covers vendor partitions such as `my_product`, `mi_ext`, `oplus_product`, `vivo`, `prism`.

<p align="center">
<img src="docs/assets/en/04-mount.png" alt="Self mount / meta-module mount" width="100%">
</p>

For apps sensitive to the mount environment, switch to meta-module mount:

```text
Install and enable Hybrid Mount
→ Module UI → meta-module mount
→ re-apply the current theme
→ reboot
→ check actual mounted / hybrid mount
```

### 3. Slot discovery: don't assume /system/fonts

```text
Read fonts.xml main families
+ built-in verified lists for HyperOS / ColorOS / OriginOS / Flyme / AOSP
+ vendor naming rules
+ scan 20+ font directories
+ discover unknown vendor partitions
```

Keep only files that actually exist on the device.

By default it keeps:

```text
CJK / Emoji / symbols / serif / mono / clock / display / italic
```

To replace everything, disable the keep switches in **Replacement scope (advanced)**.

<p align="center">
<img src="docs/assets/en/05-slots.png" alt="Slot discovery" width="100%">
</p>

### 4. Atomic switching

```text
Generate → Verify → Commit
```

If any step fails:

```text
Keep the old font
Explain the reason
No half-applied files
```

Fonts get `644` permissions and the SELinux `system_file` context.

<p align="center">
<img src="docs/assets/en/06-atomic.png" alt="Atomic switching" width="100%">
</p>

### 5. Effective means verified

Not just a UI state:

- Self mount: compare device ID + inode;
- Manager mount: compare file size;
- **Effective** shows the real replaced ratio;
- **Mounted** reports success / failure / ready / skipped;
- When nothing was mounted this boot, it shows “no action this boot (ready N)”.

<p align="center">
<img src="docs/assets/en/07-actual.png" alt="Verified per inode" width="100%">
</p>

### 6. Boot guard

The first reboot after selecting a theme is the riskiest.

```text
Write .booting sentinel
→ next boot: still there?
→ roll back fonts, clear mapping
→ restore "No font"
→ leave a rescued flag
```

Only active after a theme was selected; zero overhead otherwise.

### 7. Google font support + FontBridge Hook

A normal module can change system slots only.  
Chrome, Gmail and Play Store can restore their own fonts via GMS `FontsProvider` or in-app caches.

Three layers:

```text
Module → system font slots
Google support → GMS FontsProvider / cache
FontBridge Hook → in-process Typeface takeover
```

The Hook intercepts:

```text
Typeface.create
Typeface.Builder
FontsContract
ContentResolver.query
Resources.getFont
WebView CSS
```

<p align="center">
<img src="docs/assets/en/08-google-hook.png" alt="Google Play in-app fonts" width="100%">
</p>

LSPosed scope:

```text
Play Store
Google Play services
Target third-party apps when adapting
```

Limits:

- Play Store needs Hook + LSPosed;
- Gemini etc. may break; disable support and reboot;
- Flutter / native custom rendering is out of scope;
- Work profiles / cloned users may not work.

### 8. App font profiles

```text
Official / Community / Local / Unadapted
```

- **Official**: suggestions only; cannot be overwritten by community;
- **Community**: agree / correct / vote, one vote per device;
- **Local**: delete the config only, never the app;
- Upload success moves to Community; failure stays Local;
- Icons cached locally at 160×160; search only refreshes the list.

<p align="center">
<img src="docs/assets/en/09-adaptation.png" alt="App font profiles" width="100%">
</p>

### 9. Lock-screen clock font

The Font Toolbox generates the clock font; the module mounts it and manages cache / cleanup.

- Only crops `0-9` and `:`;
- Keeps family, UPEM, width and vertical metrics;
- Scales and centers to the target digit bounds;
- Supports AndroidClock, MiClock, MiClockMono, MitypeClock and more;
- First generation is slow, then reused;
- ColorOS keeps the clock font by default; RedMagic / Nubia can follow.

<p align="center">
<img src="docs/assets/en/12-clock.png" alt="Clock font" width="100%">
</p>

### 10. Server: China first, overseas fallback

Core font features stay local. Network is used only for:

```text
Check updates / download
Community sync / upload / vote / suggestions
Diagnostics
```

China first:

```text
Aliyun OSS: module mirror, manifest
Aliyun Function Compute: diagnostics receiver
Community services: upload, vote, suggestions
```

Overseas fallback:

```text
Cloudflare Worker / D1: community API
Cloudflare R2: backup report upload
GitHub: source / releases
```

<p align="center">
<img src="docs/assets/en/10-server.png" alt="Server architecture" width="100%">
</p>

<a id="packages"></a>

## 📦 Full Package / Lite

<p align="center">
<img src="docs/assets/en/13-packages.png" alt="Full package / lite" width="100%">
</p>

| Package | Purpose | Size |
|---|---|---:|
| **Full** | First install / upgrade from 4.5.x | ~30–87MB |
| **Lite** | Module code update for 4.6.0+ users | ~1.1MB |

Rules:

```text
Install only one of the four variants
Full package includes signed font pack v1.2
Lite updates module code only; it does not overwrite the font pack
```

- New users / from 4.5.x: use the full package;
- Already on 4.6.0+: Lite saves bandwidth;
- Installing multiple variants marks the extras for uninstall after reboot.

**Font pack v1.2**:

```text
fonts-v9
64,780 glyphs
Emoji characters removed
System can fall back to color emoji
```

The font pack is independent of the module version and can be updated / rolled back separately.

<a id="lite"></a>

### ⚡ Lite Updates (new repository)

Lite is an OTA package for **existing users**, not a full package.

```text
First install: must use the full package
Already on 4.6.0+: Lite is enough
Size: about 1.1MB
```

Repository:

[porsche-font-lite](https://github.com/ayss2188/porsche-font-lite)

| Lite package | Download |
|---|---|
| Multi | [porsche-font-multi-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-multi-v4.7.3-lite.zip) |
| 718 | [porsche-font-718-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-718-v4.7.3-lite.zip) |
| 911 | [porsche-font-911-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-911-v4.7.3-lite.zip) |
| GT3 | [porsche-font-gt3-v4.7.3-lite.zip](https://github.com/ayss2188/porsche-font-lite/releases/download/v4.7.3/porsche-font-gt3-v4.7.3-lite.zip) |

<a id="mainproject"></a>

## 🧭 Main Project: Custom Font Switcher

<p align="center">
<a href="https://github.com/ayss2188/custom-font-switcher">
<img src="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/en/01-cover.png" alt="Custom Font Switcher" width="100%">
</a>
</p>

This project is about **Porsche themes, ready to use**.  
If you want to **import your own fonts and switch freely**, use the main project:

- No built-in fonts; import your TTF / OTF / WOFF;
- Variable fonts, multiple weights, font library;
- Self mount, real slots, atomic switching, boot guard;
- Google support, FontBridge Hook, app profiles;
- Font Toolbox: local selection, merge, instance, subset and more.

<p align="center">
<a href="https://github.com/ayss2188/custom-font-switcher">
<img src="https://img.shields.io/badge/Main_Project-README-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Main Project">
</a>
<a href="https://github.com/ayss2188/custom-font-switcher/releases/latest">
<img src="https://img.shields.io/badge/Main_Project-Download-181717?style=for-the-badge&logo=github&logoColor=white" alt="Main Project Download">
</a>
</p>

> **Porsche themes → this project; your own fonts → main project.**  
> Do not install both; uninstall one and reboot before switching.

<a id="compatibility"></a>

## 📱 Compatibility

### Systems

| System | Status |
|---|---|
| HyperOS / MIUI | Primary |
| ColorOS (OPPO / OnePlus / realme) | Primary |
| OriginOS (vivo / iQOO) | Primary |
| Flyme | Primary |
| One UI / MagicOS / EMUI / HarmonyOS AOSP | General |
| Nothing OS / AOSP / Pixel / GSI | Fallback |

Unknown vendor partitions are discovered automatically; not every device has been tested on real hardware.

### Root managers

| Manager | Support |
|---|---|
| Magisk v20.4+ | Yes; WebUI needs KsuWebUI / WebUI X |
| KernelSU / SukiSU / APatch | Yes; no meta-module |
| Temporary root | Works; mount disappears after reboot |

The Hook requires LSPosed; scope Play Store + Google Play services.

<a id="faq"></a>

## ❓ FAQ

<details>
<summary><b>Nothing changed after flashing?</b></summary>

<br>

1. Check “Mounted” and “Replaced slots” in WebUI;
2. On Xiaomi / HyperOS, switch to MiSans / Mi Lan Ting Pro once;
3. Check other font modules or theme font caches;
4. Generate diagnostics for the exact reason.

</details>

<details>
<summary><b>Xiaomi / HyperOS: only some UI changed</b></summary>

<br>

The stock font has no weight axis.

```text
Settings → Personalization → Font → MiSans / Mi Lan Ting Pro
```

Switch once. This is required after every flash and is not related to the module version.

</details>

<details>
<summary><b>Play Store font did not change</b></summary>

<br>

1. Install FontBridge Hook;
2. Enable FontBridge in LSPosed;
3. Scope Play Store + Google Play services;
4. Enable Google font support in the module;
5. Force-stop the store / reboot.

The old “Play Store cannot be replaced” claim is obsolete in 4.7.x.

</details>

<details>
<summary><b>Chrome / Gmail reverted</b></summary>

<br>

Enable Google font support and make sure Hook / LSPosed is complete.  
Without the Hook, support does not pretend to work.

</details>

<details>
<summary><b>Can I use my own font?</b></summary>

<br>

This module only switches between the three built-in themes.  
For your own fonts, use:

[Custom Font Switcher](https://github.com/ayss2188/custom-font-switcher)

Do not install both modules.

</details>

<details>
<summary><b>Boot loop</b></summary>

<br>

Reboot once; the module will restore “No font” automatically.  
If it still fails, boot into safe mode or disable the module from the manager.

</details>

<details>
<summary><b>Temporary root: font reverts after reboot</b></summary>

<br>

Temporary root disappears on reboot, so the bind mount disappears too.  
The stock font returning is normal.

</details>

<details>
<summary><b>Font is still active after uninstall</b></summary>

<br>

1. Reboot normally;
2. Settings → Font → default;
3. Theme store → reset theme font;
4. If it still happens, report device, ROM and diagnostics.

Do not reflash repeatedly. Reboot first.

</details>

<a id="donate"></a>

## ❤️ Support the Project

The main and sub-projects share one support QR and donor list.  
Servers, OSS storage, traffic, Cloudflare Worker / D1 / R2, domains and test devices cost money. No ads, no data selling, no paywall.

If this project helps you, you can buy me a cup of tea. Donations are voluntary.

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/en/support-dark-en.png">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/en/support-light-en.png">
  <img src="https://raw.githubusercontent.com/ayss2188/custom-font-switcher/main/docs/assets/en/support-light-en.png" alt="WeChat support QR" width="300">
</picture>
<br>
<sub>Scan with WeChat · thank you for your support</sub>
</p>

### 💝 Donor List

Maintained by the main project:

<p align="center">
<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS_en.md"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ffontadapt-prod.oss-cn-hangzhou.aliyuncs.com%2Ffontadapt%2Fdonors.json&query=%24.count&label=Donors&color=ec4899&style=for-the-badge&logo=heart&logoColor=white&cacheSeconds=300" alt="Donors"></a>
<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS_en.md"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Ffontadapt-prod.oss-cn-hangzhou.aliyuncs.com%2Ffontadapt%2Fdonors.json&query=%24.total&label=Total&prefix=%C2%A5&color=f59e0b&style=for-the-badge&logo=buymeacoffee&logoColor=white&cacheSeconds=300" alt="Total"></a>
<a href="https://github.com/ayss2188/custom-font-switcher/blob/main/DONORS_en.md"><img src="https://img.shields.io/badge/Full_List-DONORS_en.md-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Donor list"></a>
</p>

<a id="download"></a>

## ⬇️ Download

<p align="center">
<a href="https://github.com/ayss2188/porsche-font/releases/latest"><img src="https://img.shields.io/badge/GitHub-Full_Package-dc2626?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="https://github.com/ayss2188/porsche-font-lite/releases/latest"><img src="https://img.shields.io/badge/GitHub-Lite_Updates-7c3aed?style=for-the-badge&logo=github&logoColor=white" alt="Lite"></a>
<a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Changelog-View-0ea5e9?style=for-the-badge&logo=gitbook&logoColor=white" alt="Changelog"></a>
</p>

### Current

```text
Full: v4.7.3
Lite: v4.7.3
Font pack: v1.2
```

| Package | Download |
|---|---|
| Multi | [porsche-font-multi-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-multi-v4.7.3.zip) |
| 718 | [porsche-font-718-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-718-v4.7.3.zip) |
| 911 | [porsche-font-911-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-911-v4.7.3.zip) |
| GT3 | [porsche-font-gt3-v4.7.3.zip](https://github.com/ayss2188/porsche-font/releases/download/v4.7.3/porsche-font-gt3-v4.7.3.zip) |

When reporting a problem, include:

```text
Device / ROM / module version
Full or Lite
Diagnostics report
Hook / LSPosed state
Reproduction steps
```

## 🙏 Related

- [Custom Font Switcher](https://github.com/ayss2188/custom-font-switcher): bring your own fonts
- [FontBridge](https://github.com/ayss2188/custom-font-switcher): in-app font Hook
- [KsuWebUIStandalone](https://github.com/5ec1cff/KsuWebUIStandalone): WebUI entry for Magisk

## ⚠️ Disclaimer

This module is for personal testing and customization only.  
The bundled fonts are for personal device theming only.  
Root modules carry risk; make sure you can enter safe mode or disable the module from your manager.

<div align="center">

**Made with ❤️ by 暗影双生**

<a href="#top">Back to top</a>

</div>
