# macrdp

[![Latest release](https://img.shields.io/github/v/release/clintcan/macrdp?sort=semver&label=release)](https://github.com/clintcan/macrdp/releases/latest)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue)](#license)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/clintcan)

A native RDP server for macOS, written in Rust on top of [IronRDP]. Connect from `mstsc`, the Windows App / Microsoft Remote Desktop, or FreeRDP and drive your Mac — authenticated against your local Mac account (NLA/CredSSP, TLS). What you get:

- **Desktop:** H.264 video (hardware-encoded, opt-in, with optional adaptive bitrate) or legacy bitmaps; keyboard (non-US layouts auto-detected) and mouse with the real cursor shape; the session follows your client's resolution.
- **Clipboard & files:** text, images and rich text both ways; copy files and folders between Mac and Windows.
- **Audio:** Mac audio to the client; the client's microphone as a real Mac input device *(experimental)*.
- **Devices from the client:** drives mounted in Finder (read-write), smart cards for macOS apps, the webcam as a real Mac camera, and USB devices *(experimental)*.
- **Headless:** serve a virtual display so the Mac needs no monitor, with the physical screen blanked while you're connected.

This is the macOS equivalent of `xrdp`. Not a client, not a VNC bridge.

## Intel Mac（這個分支）

上游的 [Homebrew cask](https://github.com/clintcan/homebrew-tap) 和 GitHub Release 只提供 Apple Silicon（`aarch64-apple-darwin`）。原始碼本身沒有鎖死架構，可以在 Intel Mac（`x86_64-apple-darwin`）上編譯。這個分支只改了一處，讓「只安裝 Command Line Tools、沒有完整 Xcode」的機器在啟動時找得到 Swift runtime。

已經編好的兩個 x86_64 App 在 [Releases](https://github.com/51g53gV/macrdp-intel/releases) 和 [`release/`](release/) 裡，下載 zip 後解壓，把 `.app` 複製到 `/Applications`：

| 檔案 | 作用 |
|---|---|
| [`macrdp-0.12.0-x86_64.app.zip`](release/macrdp-0.12.0-x86_64.app.zip) | RDP 伺服器 `macrdp.app` |
| [`macrdpController-0.12.0-x86_64.app.zip`](release/macrdpController-0.12.0-x86_64.app.zip) | 選單列程式 `macrdpController.app`，沒有 Dock 圖示 |

同一個目錄裡的 `macrdp.app` 和 `macrdpController.app` 是這兩個 zip 的內容。GitHub 檔案列表會把它們顯示成資料夾，點進去才看得到執行檔。這兩個是 ad-hoc 簽章。USB 裝置轉發需要付費的 Apple Developer ID entitlement，這個簽章做不到。預先編好的 `macrdp.app` 也沒有包進智慧卡 IFD handler。

### 怎麼用

兩個都要放進「應用程式」。只打開 **macrdp Controller**，不要自己點 `macrdp.app`。

1. 解壓兩個 zip。
2. 把 `macrdp.app` 和 `macrdpController.app` 都拖進 `/Applications`。選單程式會在自己旁邊、`/Applications`、`~/Applications` 找伺服器，兩個必須放在這些位置之一，而且要在同一個資料夾。
3. 打開 `macrdpController.app`。兩個 App 都沒有 Dock 圖示。選單列右側會出現一個小螢幕圖示；若被收進控制中心，到「系統設定 › 控制中心 › 選單列」把它露出來。
4. 點那個圖示，選 **Start (first run sets up)**。第一次會問這台 Mac 的登入密碼，存進鑰匙圈，並註冊開機登入時啟動的服務。之後同一顆圖示用 **Start** / **Stop** / **Restart**。
5. 到「系統設定 › 隱私權與安全性」，為 **macrdp**（伺服器，不是 Controller）打開「螢幕錄製」和「輔助使用」。然後在選單裡選 **Restart**。沒有輔助使用時，遠端的鍵盤和滑鼠沒有作用。
6. 從另一台電腦用遠端桌面連這台 Mac 的位址，連接埠 **3390**，帳號和密碼是這台 Mac 的登入帳號。

預設只聽 `127.0.0.1:3390`，別的電腦連不到。要給區網或 Tailscale 用，點選單的 **Show macrdp…**，在 Network 打開 **Allow connections from the network**。這會改成聽所有介面 `0.0.0.0:3390`。若只想聽一個位址（例如 Tailscale 的 `100.x.x.x`），改這個檔再在選單裡 **Restart**：

```text
~/Library/Application Support/macrdp/config.env
```

把 `BIND` 設成 `100.x.x.x:3390` 這種「位址:連接埠」。不要直接暴露在公網 IP 上。

**Quit Controller** 只關掉選單列圖示，伺服器會繼續跑。要停服務請選 **Stop**。

### 改了什麼

只改了 [`build.rs`](build.rs)。

`screencapturekit` 會讓最終執行檔依賴 `@rpath/libswift_Concurrency.dylib`。上游把 rpath 指到 Xcode toolchain：

```text
$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift-5.5/macosx
$(xcode-select -p)/Toolchains/XcodeDefault.xctoolchain/usr/lib/swift/macosx
```

只裝 Command Line Tools 時，`xcode-select -p` 是 `/Library/Developer/CommandLineTools`，上面兩個目錄不存在。對應的動態庫在：

```text
/Library/Developer/CommandLineTools/usr/lib/swift-5.5/macosx/libswift_Concurrency.dylib
```

這個檔案是 universal binary，裡面有 `x86_64`。`build.rs` 在該檔案存在時多加一條 rpath。沒有這條路徑時，程式能編過，但一執行就會出現：

```text
dyld: Library not loaded: @rpath/libswift_Concurrency.dylib
```

有完整 Xcode 時，原本的 toolchain 路徑仍然會加上，這段不會取代它。

### 在 Intel Mac 上編譯

需要：

- macOS，以及 Command Line Tools（`xcode-select --install`）。它提供 clang、git、`swiftc`。
- Rust stable，目標是 `x86_64-apple-darwin`。用 [rustup](https://rustup.rs) 安裝。
- CMake，而且 `cmake` 在 `PATH` 裡。`aws-lc` 編譯時會呼叫它。

```bash
xcode-select --install

curl --proto '=https' --tlsv1.2 -fsSL https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
source "$HOME/.cargo/env"
rustc --version    # 應為 stable，host 是 x86_64-apple-darwin

# 沒有 cmake 時，用 Kitware 的 macOS universal 壓縮檔，不要只複製 cmake 執行檔。
# 它還需要旁邊的 share/cmake-* 模組目錄。
cmake --version
```

伺服器：

```bash
git clone https://github.com/51g53gV/macrdp-intel.git
cd macrdp-intel
cargo build --release --locked
codesign -s - --force --options runtime --timestamp=none target/release/macrdp
file target/release/macrdp
# Mach-O 64-bit executable x86_64
./target/release/macrdp --version
```

選單列程式和 App bundle。兩個腳本的 `BUNDLE_PREFIX` 必須相同，選單程式才會控制到同一個 LaunchAgent。下面用預設的 `com.clintcan`，對應 `packaging/install-launchagent.sh`。若伺服器是用 `dist/install.sh` 裝的，label 是 `com.user.macrdp`，兩邊都改成 `BUNDLE_PREFIX=com.user`。

```bash
./gui/make-tray-app.sh
SKIP_BUILD=1 ./packaging/make-app.sh
```

`SKIP_BUILD=1` 會沿用剛編好的 `target/release/macrdp`，並編選單列程式、麥克風 plugin、HUD。智慧卡 IFD handler 要另外編，拿掉 `SKIP_BUILD=1` 讓 `make-app.sh` 自己跑 `cargo build`。

第一次執行要在「系統設定 › 隱私權與安全性」允許 **macrdp** 的螢幕錄製和輔助使用。ad-hoc 簽章每次重編後，這兩項權限通常要重新允許。

## Status

v0 — daily-driver usable on a trusted LAN and over a VPN (ZeroTier, high-latency and mobile links included). Scope and limits: [Production readiness](#production-readiness).

**Latest: [v0.12.0](https://github.com/clintcan/macrdp/releases/latest)** — four security fixes, a quicker first connect after a restart, HiDPI with multi-monitor, the Dock and menu bar on the remote screen (`--main-display-while-connected`), and the camera back in the DMG.

**Recent releases**

- **v0.11.2** (2026-11-25) — USB redirection works again (broken since v0.10.10), and quieter logs
- **v0.11.1** (2026-11-25) — multi-monitor follows the client's monitor changes; a multi-monitor capture leak fixed
- **v0.11.0** (2026-11-25) — multi-monitor sessions (experimental), connection quality by default, windows that follow you
- **v0.10.10** (2026-11-24) — IronRDP rebased onto current upstream, lossy audio and video on two UDP tunnels, clipboard and cursor fixes
- **v0.10.9** (2026-11-21) — Windows App on Windows connects first time, connection-quality reporting, IronRDP from a fork
- **v0.10.7** (2026-11-20) — no frozen start on Windows 10 mstsc, an ack-lag cap, UDP out of experimental
- **v0.10.6** (2026-11-16) — no restart loop on a wrong password, a HiDPI virtual display, Windows 10 mstsc pictures
- **v0.10.5** (2026-11-13) — UDP multitransport fixes: mstsc's tunnel stays up, lossy audio plays again
- **v0.10.4** (2026-11-13) — true-colour cursors, native-style app switching, `--reverse-scroll`, pre-login timeout
- **v0.10.3** (2026-11-13) — Finder writes to redirected drives; the keyframe backoff works
- **v0.10.2** (2026-11-13) — no session freezes from Universal Clipboard items; no stuck drive mount after a restart
- **v0.10.1** (2026-11-12) — mstsc fixes: no drop after a blank-screen recovery, no adaptive-bitrate stutter on a LAN
- **v0.10.0** (2026-11-12) — IronRDP update: stalled-client timeout, iOS Windows App cursor, mute-on-minimize for FreeRDP/Thincast
- **v0.9.11** (2026-10-01) — input fixes: held modifiers on clicks, Ctrl+click→Cmd+click under `--map-ctrl-to-cmd`
- **v0.9.10** (2026-09-30) — microphone redirection *(experimental)*; `--lock-on-disconnect` no longer locks under a reconnecting client
- **v0.9.9** (2026-09-29) — rich-text clipboard in both directions
- **v0.9.8** (2026-09-27) — lock while away: `--lock-on-disconnect` + `--auto-unlock` *(experimental)*
- **v0.9.7** (2026-09-19) — security patch: rustls, cryptoki and h2 advisories
- **v0.9.6** (2026-08-16) — fixes a scroll-down regression and an unauthenticated denial of service
- **v0.9.5** (2026-08-06) — IronRDP update; two vendored forks retired
- **v0.9.4** (2026-08-05) — security hotfix for a pre-TLS denial of service
- **v0.9.3** (2026-07-29) — a second client takes over the session; blank-recovery storm-guard fix
- **v0.9.2** (2026-07-26) — blank recovery no longer drops a session that is working
- **v0.9.1** (2026-07-23) — `--shield-primary`: headless and still lockable
- **v0.9.0** (2026-07-20) — the client's webcam as a real Mac camera

Full per-release notes (what shipped, what was verified live, and the war stories): **[docs/release-history.md](docs/release-history.md)**.

## Production readiness

Short version: **production-ready for single-user use on a LAN or VPN** — soak-tested past 48 h four times with no leaks or panics, hardened, and abuse-tested. **Not an enterprise RDP server:** one session at a time, a solo project with no SLA, and features marked *experimental* (for example multi-monitor, USB, microphone, camera, lock-on-disconnect/auto-unlock) haven't been soak-tested. **Never expose it — or any RDP server — on a public IP;** reach it over a VPN or RD Gateway.

**Solid (verified on real mstsc / Microsoft Remote Desktop / FreeRDP):** TLS + NLA/CredSSP auth against your Mac account (Keychain-backed, real CA certs supported, per-IP rate-limiting + lockout + audit log); the full daily workflow (display, input incl. non-US layouts, clipboard/files both ways, audio, drive + smart-card redirection, headless virtual displays); H.264 with congestion-responsive rate control that degrades gracefully instead of freezing; signed/notarized packaging with a LaunchAgent, menu-bar controller, and a health-check watchdog; soak-tested past 48 h four times (v0.9.3, v0.9.6 and two IronRDP updates; no leaks, 0 panics) and abuse-tested; 470+ tests in CI.

**Know before relying on it:** single session/single user; no printer redirection (multi-monitor is experimental); DRM video and password-manager windows capture black (macOS policy, not fixable); synthetic input can't reach the login window/secure fields (same); reconnecting *mstsc* can briefly show a blank screen (client quirk — the server now auto-heals it in ~4 s by reactivating the RDP core in place, no user action); the UDP paths are opt-in and newer than the TCP core; it's a solo v0 on a fork of [IronRDP], no SLA. **Never expose any RDP server on a raw public IP — reach it over a VPN or RD Gateway.**

Details and the path to closing the gaps: [docs/production-readiness-roadmap.md](docs/production-readiness-roadmap.md).

## Quick start

**New to macrdp? Read the [user manual](docs/user-manual.md)**: installing, connecting, every
setting in the controller with screenshots, and troubleshooting.

**With Homebrew** (Apple Silicon, macOS 14+), installing the same notarized build as the releases:

```bash
brew tap clintcan/tap
brew trust clintcan/tap    # current Homebrew asks you to trust third-party taps
brew install --cask macrdp
```

Then open **macrdpController** from /Applications. It's a menu-bar app, so nothing appears in the Dock; the first time, a short welcome points you to it. Look for a small display icon in the menu bar (dimmed while the server isn't running), click it and choose **Start (first run sets up)**. That asks for your Mac password, stores it in the Keychain, and sets the server to start at login; then turn on Screen Recording and Accessibility for macrdp in System Settings › Privacy & Security (the controller offers to open it). If you can't see the icon, it may be hidden behind the notch or by the Menu Bar settings in System Settings. After `brew upgrade`, restart the server with `launchctl kickstart -k gui/$UID/com.clintcan.macrdp`. It's a cask rather than a formula on purpose: only the signed app carries the entitlement USB redirection needs, and it keeps your permission grants across upgrades.

**After a reboot, someone has to log in before you can connect.** macrdp runs in your user session, which only starts once you log in, so it can't show the login screen ([#237](https://github.com/clintcan/macrdp/issues/237)). With FileVault on, no remote-desktop server can, since the disk unlocks before macOS starts any network service. To get in after a reboot, log in once with macOS Screen Sharing (VNC) and then connect over RDP. For a planned reboot with FileVault on, `sudo fdesetup authrestart` unlocks the disk for that one restart. Automatic login (System Settings › Users & Groups, FileVault off only) also works, at the cost of the Mac booting straight to an unlocked desktop.

**From source:**

```bash
cargo build --release
codesign -s - --force target/release/macrdp   # ad-hoc sign: TCC grants hold for this build (re-grant after a rebuild)
./target/release/macrdp
```

First run will prompt for:
1. **Screen Recording permission** (System Settings → Privacy & Security → Screen Recording → enable `macrdp` → restart it). If the permission is removed while macrdp runs, the client is told why it can't connect; mstsc words this as "the user account is not authorized for remote login", so check Screen Recording first.
2. **Accessibility permission** (same path, "Accessibility" — required to forward keyboard and mouse).
3. Your Mac password at the terminal — validated against your local account via PAM `checkpw`, then used as the RDP credential.

Then connect from a client to `<your-mac-ip>:3390` with your Mac username and password. `mstsc` will prompt for credentials in its own NLA dialog — no need to pre-type the username.

Common flags to try next (full reference: [docs/configuration.md](docs/configuration.md)):

```bash
./macrdp --enable-h264                      # H.264 video — crisper AND lighter than the default bitmaps
./macrdp --enable-h264 --adaptive-bitrate   # + congestion-responsive rate control (recommended off-LAN)
./macrdp --bind 0.0.0.0:3390                # accept LAN connections (keep it OFF public IPs)
./macrdp --virtual-display --width 2560 --height 1440   # headless second desktop; local screen untouched
./macrdp --map-ctrl-to-cmd                  # Windows Ctrl+C/V/X muscle memory drives macOS copy/paste
```

## Hotkeys

macrdp reimplements the macOS symbolic hotkeys in user space (WindowServer won't fire them for forwarded events). On a **Windows client the Cmd key is the Windows key**, so press the Win-key equivalent:

| Keys (on the client) | Action |
|---|---|
| **Cmd+Tab** / **Cmd+Shift+Tab** | Cycle apps (forward / back); the app you land on is surfaced |
| **Cmd+\`** / **Cmd+Shift+\`** | Cycle windows of the current app |
| **Cmd+Space** | Spotlight |
| **Cmd+Shift+3 / 4 / 5** | Screenshots (full screen / region / Screenshot.app) |
| **Ctrl+Alt+G** | Gather windows stranded off the virtual display (headless `--capture-primary`/`--detach-primary` modes) |
| **Ctrl+Alt+Shift+R** | On-demand A/V resync — repaint a stale/idle-blanked screen (forced keyframe) and re-sync drifted audio, without disconnecting. Handy for mstsc after hours idle. |

Optional flags: `--alt-tab-switch` / `--alt-backtick-switch` / `--alt-space-spotlight` accept **Option+Tab** / **Option+\`** / **Option+Space** as the same triggers; `--alt-q-quit` sends **Option+Q** (Alt+Q from the client) as **Cmd+Q** to quit apps; `--app-switcher-hud` draws a visible switcher overlay; `--map-ctrl-to-cmd` remaps Windows **Ctrl+C/V/X/…** editing shortcuts to their **Cmd** equivalents.

> **mstsc tip:** if **Cmd+Tab** seems ignored, set **Local Resources → Keyboard → "Apply Windows key combinations"** to **"On the remote computer"** (or go full-screen) — the windowed default eats **Win+Tab** locally as Task View.

## Auto-start at login (launchd)

```bash
dist/install.sh
```

Builds + signs + installs to `~/.local/bin/macrdp`, stores your Mac password in the macOS Keychain under service `macrdp`, drops a launchd plist at `~/Library/LaunchAgents/com.user.macrdp.plist`, and loads it. macrdp will start on every login and restart if it crashes. Re-run the script after `cargo build --release` to refresh the installed binary.

```bash
launchctl print gui/$UID/com.user.macrdp | head    # status
launchctl kickstart -k gui/$UID/com.user.macrdp    # restart
launchctl bootout gui/$UID/com.user.macrdp         # stop / uninstall
```

## Building the full app

`dist/install.sh` installs a bare binary. For a proper **signed `macrdp.app`** — stable bundle identity (TCC grants survive rebuilds), background-agent behavior, the embedded smart-card IFD handler, optional notarization, the menu-bar controller app, and a distributable DMG:

```bash
packaging/make-app.sh                                 # build + sign + install to /Applications
security add-generic-password -s macrdp -a "$(id -un)" -w 'YOUR_PASSWORD'
packaging/install-launchagent.sh                      # load LaunchAgent (label com.clintcan.macrdp)
```

Feature toggles, bind address, and extra flags live in `~/Library/Application Support/macrdp/config.env` — outside the bundle, so edits never disturb the signature or TCC grants. The full packaging guide (Developer-ID signing, notarization, the DMG, the controller app, icons, TCC notes): **[packaging/README.md](packaging/README.md)**.

## Release artifacts

Pushing a `v*` tag runs the [release workflow](.github/workflows/release.yml), which builds on an Apple-Silicon runner and attaches these to a draft GitHub Release (Apple Silicon / `aarch64-apple-darwin` only):

| File | What it is |
|------|------------|
| `macrdp-<ver>-aarch64-apple-darwin.tar.gz` | the **bare CLI binary** + `LICENSE`/`README` |
| `macrdp-<ver>-aarch64-apple-darwin-app.zip` | the full **`macrdp.app`**, with the embedded smart-card IFD handler + installer — the only artifact that carries everything `--enable-smartcard-redirection` needs |
| `SHA256SUMS` | checksums for both |

Both are **ad-hoc signed, not notarized** — open the app once via **right-click → Open** (or `xattr -dr com.apple.quarantine macrdp.app`).

Each release also carries **`macrdp-<ver>-usb.dmg`**, built and attached by hand rather than in CI: the **Developer-ID-signed, notarized, entitled** build with both the server and the menu-bar controller app. It's the only build in which `--enable-usb-redirection` works, and it's what the [Homebrew cask](#quick-start) installs. To make your own signed build, use [packaging/make-app.sh](packaging/README.md).

## Documentation

| Guide | What's in it |
|-------|--------------|
| **[User manual](docs/user-manual.md)** | Start here: install, first start, connecting from each client, every controller setting (with screenshots), bringing your drives, microphone, webcam and smart card along, shortcuts, troubleshooting, and removing macrdp. |
| **[Configuration & CLI](docs/configuration.md)** | Every flag, the auth-hardening environment variables (rate-limit/lockout/audit), headless mode (`--virtual-display`, `--detach-primary`/`--capture-primary`), and a full set of example invocations. |
| **[Video](docs/video.md)** | The H.264/EGFX pipeline, Retina capture (`--hidpi`), client-resolution auto-adopt and letterboxing, bitrate/keyframe tuning, the mstsc reconnect-blank quirk and its in-place auto-recovery, and the vImage color-conversion benchmarks. |
| **[Audio](docs/audio.md)** | RDPSND PCM, opt-in AAC compression (`--enable-aac`), the self-healing capture stream, mute-on-minimize — and the experimental **microphone redirection** (`--enable-microphone-redirection`): the client's mic as a real macOS input device. |
| **[File copy](docs/file-copy.md)** | Mac↔Windows clipboard file copy (files and folder trees), lazy vs eager paste, and the two Windows-side gotchas (Explorer folder-copy, archive shell extensions). |
| **[Drive redirection](docs/drive-redirection.md)** | Mounting the client's drives as read-write Finder volumes (`--enable-drive-redirection`) — how the in-process NFS bridge works and what to expect from permissions. |
| **[Camera redirection](docs/camera-extension-setup.md)** | Presenting the client's **webcam as a real macOS camera** (`--enable-camera-redirection`) — the one-time system-extension setup and activation, how the MS-RDPECAM → VideoToolbox → CoreMediaIO pipeline fits together, and the four CoreMediaIO failure modes that all fail *silently*. **For a webcam use this, not USB redirection** — it's the path mstsc feeds. |
| **[Smart-card redirection](docs/smart-card-redirection.md)** | Using the client's smart card from macOS apps (`--enable-smartcard-redirection`) — one-time IFD-handler install, the USB-trigger caveat, upgrade/reload notes, and why it's a user-space handler rather than USB passthrough. |
| **[Audit log & SIEM](docs/audit-log.md)** | The security audit events (accept / reject / auth / disconnect) — every field and how to interpret them — plus [forwarding the JSON stream](docs/siem-forwarding.md) to a SIEM/SOC collector (Vector / Fluent Bit / rsyslog) and a runnable [OpenSearch SIEM tutorial](docs/siem-tutorial.md) that detects an RDP brute-force end-to-end. |
| **[vs. other OSS RDP servers](docs/oss-rdp-server-comparison.md)** | Two parts. **Part 1** — the evidence behind every "first" claim in these docs, verified adversarially against FreeRDP/xrdp and re-checked in the source, including what macrdp is **not** first at and how to re-verify when upstreams move. **Part 2** — an honest head-to-head against the other native macOS RDP servers (`x6nux/macrdp`, `RDPonMAC`), written steelmanning theirs, including where they beat us. |
| **[Release history](docs/release-history.md)** | Per-release narrative of what shipped and what was live-verified. |
| [CLAUDE.md](CLAUDE.md) | Developer/agent index — current release, plus pointers to the feature list, architecture, macOS gotchas and known quirks. |

## Why this was made

This was done to scratch an itch. There are practically no active open source RDP servers for macOS. The closest project with this functionality is xrdp; however it only runs on Linux/Unix machines and has no homebrew equivalent on Macs. The initial POC was done in a few hours with the help of Claude and ran pretty well from the start. Additional combing through pcap files and documentation, and debugging each mstsc/FreeRDP connect, is what makes this work tedious yet rewarding when it finally works. Multi-monitor support was on the list for when I'm bored or need a distraction from real life; it arrived (experimental) in v0.11.0.

## Support this project

macrdp is free and open source. If it's helped you out, you can buy me a coffee to help me get through the bumps — totally optional, no pressure.

- ☕ **[Buy me a coffee on Ko-fi](https://ko-fi.com/clintcan)**

## License

Licensed under either of [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE) at your option. Being permissively licensed, a productized/notarized build may be sold commercially with support — that's selling the product, not a license exemption.

[IronRDP]: https://github.com/Devolutions/IronRDP
