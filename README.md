## 🇨🇳 中文简介

专为 **联想拯救者平板 Y700 五代（`TB323FU_PRC` 国行 / `TB323FU`，骁龙 8 至尊版）** 打造的原生 ARM64 Linux（**Ubuntu 26.04 LTS + KDE Plasma 6 Wayland**）双系统开源部署与桌面优化工具包。

- **零原厂固件、零私有数据**：不分发任何高通/联想专有固件或他人分区镜像，全部从目标平板本机现场提取并校验（内置国行 GBL 哈希锁、FDT 内存映射强校验与动态 256G/512G 分区规划）。
- **开箱即用简中触控体验**：
  - **双输入法热切 + 锁屏守卫**：桌面一键切换「触控中文软键盘（Maliit 拼音深色版）」与「实体/蓝牙键盘（Fcitx 5 拼音）」，锁屏自动切原生 Qt6 英文键盘并在解锁后无感还原。
  - **桌面专属小工具**：内置 **Y700 功耗与刷新率控制面板**（3 档 CPU/GPU 限频 + 120 Hz 手写笔兼容与动态降刷）、**自动旋转开关**（直连 KWin Wayland 协议，连蓝牙键盘/手写笔也能自由旋转）。
  - **国内网络与代理自愈**：预置国内 NTP 秒级大跨度校时（解决主线内核重启时间回退导致 TLS/代理全挂）、消除任务栏 Wi-Fi 黄叹号、一键拉取/选装常用原生 ARM64 软件。
- **AI 友好**：内置 [`AGENT_README.md`](AGENT_README.md)，让 Antigravity / Codex / Claude Code / Cursor 直接读取即可协助刷机与排障。

### 💡 实机推荐软件与来源（均支持通过工具包一键拉取/安装）

- **输入法方案（均来自 Ubuntu 26.04 官方 APT 源，`post_install_tune.sh` 自动配齐）**：
  - **触控中文软键盘**：`maliit-keyboard`（调用 `libpinyin15`，工具包已内置 Material 深色主题与震动反馈配置）
  - **蓝牙/实体键盘中文**：`fcitx5` + `fcitx5-chinese-addons` + `fcitx5-pinyin` + `fcitx5-module-cloudpinyin`
  - **锁屏安全键盘**：`plasma-keyboard`（KDE 原生 Qt6 虚拟键盘，强制锁定 `en_US` 仅由锁屏守卫自动调度，规避 Ubuntu 26.04 缺失 Qt6 `PinyinInputMethod` 的崩溃坑）
- **主力浏览器**：强烈推荐 **Firefox 火狐浏览器**（来源：[Mozilla 官方 APT 源](https://packages.mozilla.org/apt) 原生 `arm64 .deb` 非 Snap 版 + `firefox-l10n-zh-cn`）—— 实测 Chrome 在 ARM64 Wayland 下功耗与发热极高，Firefox 原生 `.deb` 版续航和触控体验明显更好。
- **代理客户端**：推荐 **FlClash（Mihomo 内核）**（来源：[chen08209/FlClash](https://github.com/chen08209/FlClash) 官方 `linux-arm64.deb`）—— 本工具包的网络修复脚本 `y700-net-fix` 与排障文档（`flclash-helper.service` 提权服务注册、TUN 虚拟网卡透明代理、重启校时防断连）均直接针对 FlClash 深度适配。
- **AI 开发/桌面端（可选）**：**ChatGPT Desktop**（OpenAI 官方 Linux `arm64 .deb`）与 **Google Antigravity**（官方 `linux-arm64.tar.gz`），可在电脑端用 `python -B y700kit.py download-apps` 拉取、平板端跑 `sudo y700-install-apps` 自由勾选安装。

---

## 🌐 English Overview

A clean, auditable, **zero-proprietary-firmware** open-source toolkit for deploying and tuning native ARM64 **Ubuntu 26.04 LTS + KDE Plasma 6 Wayland** dual-boot on the **Lenovo Legion Y700 Gen 5 (`TB323FU` / `TB323FU_PRC`, Snapdragon 8 Elite)**.

- **Safety-First & Firmware-Free**: Never bundles vendor blobs or foreign boot images. Dynamically plans UFS LUN 0 GPT splits (256 GB / 512 GB), enforces `TB323FU_PRC` safe GBL SHA-256 pinning, validates on-device `/sys/firmware/fdt` reserved-memory layout, and extracts/repacks directly from the user's own tablet with full readback verification.
- **Tablet-Tuned KDE Plasma 6 Extras**:
  - **Dual IME Switcher & Lockscreen Guard**: One-tap toggle between Maliit touch Pinyin and Fcitx 5 hardware keyboard Pinyin, plus an automatic lockscreen guard (`y700-lockscreen-ime-guard`) that switches to `en_US` Qt6 `plasma-keyboard` while locked and restores user IME on unlock.
  - **Power & Display Utilities**: PyQt6 **Y700 Power Control** panel (3 CPU/GPU frequency presets with sysfs readback & snapshot rollback, 120 Hz stylus-safe refresh rate & idle downclocking) and **Auto-Rotate Toggle** (native KWin `kde_output_management_v2` Wayland client — keeps auto-rotation working even with Bluetooth keyboards/stylus attached).
  - **Network & RTC Self-Healing**: Fixes mainline Linux reboot clock reset (`chrony` fast `makestep`), captive-portal false positives, and Polkit/TUN helper setup (`y700-net-fix`), plus an optional official ARM64 app fetcher/installer.
- **Agent-Ready**: Ships with [`AGENT_README.md`](AGENT_README.md) documenting hardware guardrails, protocol internals, and real-device troubleshooting recipes for AI coding agents.

### 💡 Recommended Software Stack & Official Sources

- **Input Method Stack (from official Ubuntu 26.04 APT repositories, pre-configured by `post_install_tune.sh`)**:
  - **Touch Chinese OSK**: `maliit-keyboard` (`libpinyin15` backend, bundled with dark Material styling & haptics)
  - **Hardware / Bluetooth Keyboard**: `fcitx5` + `fcitx5-chinese-addons` + `fcitx5-pinyin` + `fcitx5-module-cloudpinyin`
  - **Lockscreen OSK**: `plasma-keyboard` (native Qt6 virtual keyboard pinned to `en_US` and managed automatically by `y700-lockscreen-ime-guard`, avoiding Ubuntu 26.04's missing Qt6 `PinyinInputMethod` crash)
- **Web Browser**: **Mozilla Firefox** (from [Mozilla's official APT repo](https://packages.mozilla.org/apt), native `arm64 .deb` — *not* Snap) — strongly recommended over Chrome, which suffers from heavy power draw and thermals on ARM64 Linux Wayland.
- **Proxy / TUN Client**: **FlClash (Mihomo core)** (from [chen08209/FlClash](https://github.com/chen08209/FlClash) official `linux-arm64.deb`) — our `y700-net-fix` self-healing tool and [`docs/NETWORK_TROUBLESHOOTING.md`](docs/NETWORK_TROUBLESHOOTING.md) (`flclash-helper.service` Polkit registration, system-wide TUN routing, and `chrony` clock-step synchronization) are specifically engineered around FlClash.
- **Optional Native ARM64 Desktop Apps**: **ChatGPT Desktop** (official OpenAI `arm64 .deb`) & **Google Antigravity** (official `linux-arm64.tar.gz`) — fetchable via `python -B y700kit.py download-apps` and interactively installable on-device via `sudo y700-install-apps`.

**Credits**: Built upon the awesome mainline kernel, hardware enablement, and boot tooling from [joonhoekim/tb323fu-linux](https://github.com/joonhoekim/tb323fu-linux) (MIT).
