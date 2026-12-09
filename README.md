# Yhoanes Ander Mendoza Rodriguez

**Software Developer · Systems & AI Engineering**  
Native Android ARM64 Agentic IDEs & Gateways · Rust Bionic Runtimes · Binary Reverse Engineering · Harness Governance · Full-Stack Web

[**Official Website (`yhoanes.github.io`)**](https://yhoanes.github.io/) · [**Join Discord (`Yhoanes · ARM64 & AI Lab`)**](https://discord.gg/BuMGkGCtBv) · [**Sponsor (`USDT & Binance Pay`)**](https://yhoanes.github.io/#support) · [**LLM Reference (`llms.txt`)**](https://yhoanes.github.io/llms.txt)

I design and build bare-metal **Android ARM64 (`Bionic` & isolated `Glibc 2.44`)** autonomous AI coding environments, multi-channel AI gateways, single-binary Rust userspace accelerators, native binary reverse-engineering toolchains, deterministic AI governance frameworks, and full-stack enterprise platforms — focusing on zero-virtualization performance, capability-hardened security boundaries, and deterministic verification.

---

## Native ARM64 Android Agentic IDE & Gateway Suite (12 Standalone APKs · Zero PRoot)

Twelve standalone, side-by-side Android APKs executing directly on mobile ARM64 silicon via Linux kernel `execve()`, Gradle-free deterministic `build.sh` / `build.py` pipelines, Android Keystore `AES-256-GCM` secret sealing, RSA-4096 signed GitHub Releases OTA updates, and 1-tap native ARM64 Rust MCP plugins:

| Standalone Android Environment | Package & Loopback | Core Architecture & Highlights | Links |
| :--- | :--- | :--- | :--- |
| **[Antigravity for Android](https://github.com/Yhoanes/antigravity-android)** | `com.agy`<br/>`127.0.0.1:45157` | Google Antigravity IDE (`v2.37.2`), binary-patched `seccomp` bypass, `liblse_compat.so` ARMv8.0-A atomics, Rust `agy-box` (`398` bridges, `1,222 MB/s` UFS), Gemini 4 / Claude 5.5, Ghidra 12.1.4 & WebRTC Live Voice. | [Website](https://yhoanes.github.io/antigravity-android/) · [APK](https://github.com/Yhoanes/antigravity-android/releases/latest) |
| **[OpenCode for Android](https://github.com/Yhoanes/opencode-android)** | `com.oc.ide`<br/>`127.0.0.1:45167` | 100% Pure Android Bionic `OpenCode v2.4.6` (`/system/bin/linker64`, zero Glibc shim), `<200 ms` `CookieManager` pairing, 75+ AI providers, Rust `opencode-pty v9` + `oc-box` & hot-reload Extensions. | [Website](https://yhoanes.github.io/opencode-android/) · [APK](https://github.com/Yhoanes/opencode-android/releases/latest) |
| **[Claude Code for Android](https://github.com/Yhoanes/claude-android)** | `com.cc.ide`<br/>`127.0.0.1:45177` | Official Anthropic Claude Code Full-Editor UI (`v2.1.335`) + native ARM64 `claude.elf`, `AndroidKeyStore AES-256-GCM` vault, multi-project SAF sidebar, docked PTY (`cc-box`), voice dictation & Skills Hub. | [Website](https://yhoanes.github.io/claude-android/) · [APK](https://github.com/Yhoanes/claude-android/releases/latest) |
| **[Codex for Android](https://github.com/Yhoanes/codex-android)** | `com.ce.ide`<br/>`127.0.0.1:45197` | Official OpenAI Codex UI (`v26.51123`) + static ARM64 `codex.elf` & `codex-code-mode-host` (`~28 ms` GPT-6 Code Mode MCP), `O(1) webview-bundle.pak` (`<2 ms` for 15.3k modules) & `HMAC-SHA256` auth. | [Website](https://yhoanes.github.io/codex-android/) · [APK](https://github.com/Yhoanes/codex-android/releases/latest) |
| **[DeepSeek for Android](https://github.com/Yhoanes/deepseek-android)** | `com.ds.ide`<br/>`127.0.0.1:45187` | Authentic DeepSeek Harness Desktop (`@deepseek-ai/dsh`), `~2.5s` Rust + Zstandard `mmap` JNI bootstrap (`libds_bootstrap.so`), `ds-box`, PKCE OAuth, offline SenseVoice STT & Cordis HMR plugins. | [Website](https://yhoanes.github.io/deepseek-android/) · [APK](https://github.com/Yhoanes/deepseek-android/releases/latest) |
| **[ZCode for Android](https://github.com/Yhoanes/zcode-android)** | `com.zc.ide`<br/>`127.0.0.1:45207` | Authentic ZCode v4.0 (`@zcode/web` React 19 + Hono + `@zcode/cli`), `GLM-5.4` & BYOK, hardware `AndroidKeyStore AES-256-GCM` vault, `~2.4s` Rust Zstd JNI boot (`libzc_bootstrap.so`), Pure Black OLED & live GitHub Marketplace. | [Website](https://yhoanes.github.io/zcode-android/) · [APK](https://github.com/Yhoanes/zcode-android/releases/latest) |
| **[OpenClaw for Android](https://github.com/Yhoanes/openclaw-android)** | `com.ow.app`<br/>`127.0.0.1:18789` | Complete on-device OpenClaw (`v2026.12.1`) Multi-Channel AI Gateway & Control UI (`Node v24.22.3 LTS + glibc 2.44`), `libow_bootstrap.so`, `ow-box`, WhatsApp/Telegram/Discord/Slack channels, `sqlite-vec` memory & Keystore vault. | [Website](https://yhoanes.github.io/openclaw-android/) · [APK](https://github.com/Yhoanes/openclaw-android/releases/latest) |
| **[Hermes Agent for Android](https://github.com/Yhoanes/hermes-android)** | `com.hm.ide`<br/>`127.0.0.1:45237` | Nous Research Hermes Agent (`v0.23.6`) Desktop Webapp (`React 19`) + `GatewayRunner` (`~79 MB` RSS), isolated `glibc 2.44 + CPython 3.14.9` (`118` ARM64 wheels + `uv 0.13.5`), `libhm_bootstrap.so`, `hm-box`, Cron & 20+ messaging adapters. | [Website](https://yhoanes.github.io/hermes-android/) · [APK](https://github.com/Yhoanes/hermes-android/releases/latest) |
| **[Qwen Code for Android](https://github.com/Yhoanes/qwen-android)** | `com.qw.ide`<br/>`127.0.0.1:45217` | Official `QwenLM/qwen-code` (`v0.29.2`) `qwen serve` daemon + React Web Shell (`93 MB` APK), `~1.8s` Rust Zstd boot (`libqw_bootstrap.so`), `qw-box`, Classifier Approvals, Pure Black OLED & zero-restart MCP reload. | [Website](https://yhoanes.github.io/qwen-android/) · [APK](https://github.com/Yhoanes/qwen-android/releases/latest) |
| **[Kimi Code for Android](https://github.com/Yhoanes/kimi-android)** | `com.km.ide`<br/>`127.0.0.1:45227` | Official Moonshot AI Kimi Code (`v2.9.0`) `@moonshot-ai/kap-server` + Vue 3 Desktop UI + docked `xterm.js` WebSocket PTY (`75 MB` APK), `~1.3s` 16KB-aligned Rust Zstd boot (`libkm_bootstrap.so`), `km-box` & Keystore vault. | [Website](https://yhoanes.github.io/kimi-android/) · [APK](https://github.com/Yhoanes/kimi-android/releases/latest) |
| **[MiniMax Code for Android](https://github.com/Yhoanes/minimax-android)** | `com.mm.ide`<br/>`127.0.0.1:45247` | Official MiniMax Code Desktop (`@mmx-agent/electron v3.1.23` + `@mavis/local-runtime-v2` + `/archon` workbench), 16KB zero-copy Rust Zstd `mmap` (`libmm_bootstrap.so`), `mm-box` PTY, split Browser/3D dock & 17 fused ARM64 MCP plugins. | [Website](https://yhoanes.github.io/minimax-android/) · [APK](https://github.com/Yhoanes/minimax-android/releases/latest) |
| **[Kilo for Android](https://github.com/Yhoanes/kilo-android)** | `com.kl.ide`<br/>`127.0.0.1:45257` | Complete Kilo Desktop 13-plugin workbench (`v1.0.0-r1`) + native `@kilocode/cli-linux-arm64 v7.8.40` (`kilo.elf`), Ghostty WASM PTY, private local GGUF inference, 16KB Rust Zstd `mmap` (`libkl_bootstrap.so`), `kl-box` & 17 fused ARM64 MCP plugins. | [Website](https://yhoanes.github.io/kilo-android/) · [APK](https://github.com/Yhoanes/kilo-android/releases/latest) |

---

## Featured Ecosystems, Governance & Enterprise Systems

### [17-Plugin Native ARM64 MCP Marketplace](https://github.com/Yhoanes/antigravity-android-plugins)
**Live OTA Catalog of Compiled Android ARM64 Rust & Bionic MCP Toolchains** · `Rust` · `AArch64 / Bionic` · `Ghidra 12.1.4` · `Vulkan` · `MediaCodec`

Delivers 17 zero-Docker native ARM64 plugins across the 12-IDE Android suite: **Craft Anything + Ghidra 12.1.4** (`v0.5.0`, **335 Rust MCP tools** for ELF, PE, Mach-O, APK/DEX, .NET/NativeAOT, ESP32/UF2, Godot `.pck`, Unity IL2CPP & Wii `.dol` + native ARM64 `decompile`/`sleigh`), **AGY Video Studio 3D** (**Blender 5.0.0 Headless** `Cycles` + `h264_mediacodec` GPU), **AGY Device Hub** (14 Rust MCP tools for cross-OS PC SSH/USB-Tethering & Android USB-C OTG rescue), **AGY Office Studio** (12 Rust MCP tools for offline `.docx` APA 7/IEEE, `.xlsx`, `.pptx` & PDF 1.4), **Game Studio 2D/3D** (Godot 4.7 Vulkan + C++/Rust `GDExtension` + offline `.apk` compiler), **Unity Studio Android** (Unity 6.3 LTS + ported official `unity-cli v1.0.0`), **PeakCut Pro Live Clipper**, **Remotion 4.0 Studio**, **ARTEX Security Suite** (`artex-audit`, `artex-recon`, `artex-defense`), **CLI-Anything Hub** (103+ agent CLIs), **AGY ADB Bridge** (6-digit wireless `127.0.0.1:5555` `uid=2000` without external Shizuku), 91-tool **GitHub MCP**, Headless ARM64 Chromium DevTools, **Android CLI**, and **Science (Android Clean)**.

### [AI Engineering Harness](https://github.com/Yhoanes/ai-engineering-harness)
**Deterministic Agent Governance, Orchestration & Validation Framework** · `Python 3.11+` · `JSON Schema` · `PyYAML` · `Pytest`

Governance and orchestration framework enforcing structured software engineering lifecycles across 18 specialized agent profiles and 16 workflows. Includes a 10-validator deterministic chain, YAML/JSON-Schema Task Contracts, an RBAC Authority Matrix (`DENY_ALL`, `ALLOW_LIST`, `UNRESTRICTED`), automated secret scanning, and portable runtime distribution tooling (`684 passed, 4 skipped` in the automated test suite).

### [Ferretería 7 Hermanos — Retail POS & Inventory ERP](https://github.com/Yhoanes/ferreteria-7-hermanos)
**Point of Sale, Multi-Role Inventory & Reporting System** · `Python 3.12+` · `Django 6.0` · `PostgreSQL` · `ReportLab`

Full-stack retail management system structured into 5 modular Django applications and 16 relational models with database-level integrity constraints, custom RBAC roles (*Administrador*, *Vendedor*, *Almacenero*), supplier stock entry/exit ledgers, split-payment invoicing, automated PDF/Excel reports, and 25 automated tests.

### [Albion Flip Finder](https://github.com/Yhoanes/albion-flip-finder)
**Real-Time Market Arbitrage Scanner for Android** · `Kotlin 2.0` · `Android SDK` · `MVVM` · `Coroutines` · `NATS.io`

Native Android application connecting to the *Albion Online Data Project* NATS broker (`io.nats:jnats`) across Americas, Europe, and Asia servers to stream live market buy/sell orders, compute post-tax net profit/ROI, run a persistent Foreground Service with custom alerts, and provide offline localized catalogs in EN/ES/PT.

---

## Technical Stack

| Area | Technologies |
| :--- | :--- |
| **Languages** | Rust, Java, Kotlin, Python, TypeScript, JavaScript, C/C++ (JNI / POSIX / AArch64), POSIX Shell / Bash, SQL, HTML5, CSS3 |
| **Android & ARM64 Systems** | Pure Android Bionic (`/system/bin/linker64`) & Isolated `glibc 2.44` Userspaces, 10-Byte Prefix Multicall Engines (`agy/oc/cc/ce/ds/zc/ow/hm/qw/km/mm/kl-box`), `mmap` + Zstandard JNI Bootstraps, `AndroidKeyStore AES-256-GCM`, AArch64 Binary Patching, Ghidra 12.1.4 Headless (`decompile` / `sleigh`), Wireless ADB / USB-C OTG / Shizuku (`rish`), Deterministic Gradle-Free APK Toolchains (`aapt`, `javac`, `d8`, `apksigner`) |
| **AI & Agent Systems** | Multi-Agent Orchestration, Model Context Protocol (MCP), GPT-6 Code Mode (`grpc+stdio://`), OpenClaw & Hermes Multi-Channel Gateways, `sqlite-vec`, Cordis HMR, WebRTC Live Voice & Offline `sherpa-onnx` SenseVoice STT |
| **Game, Media & Office Engines** | Blender 5.0 Headless (`Cycles` + `OpenImageDenoise`), Remotion 4.0, Godot 4.7 Vulkan + ARM64 `GDExtension`, Unity 6.3 LTS URP + `unity-cli`, Native Rust OOXML (`.docx`, `.xlsx`, `.pptx`, PDF 1.4), Android Hardware `h264_mediacodec` GPU |
| **Web, Data & Testing** | Django 6.0, Node.js, Hono, FastAPI, React 19, Vue 3, Vite, Tailwind CSS, PostgreSQL, SQLite (WAL), NATS.io, Pytest, JUnit 4, Vitest |
