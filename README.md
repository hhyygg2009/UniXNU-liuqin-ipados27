# UniXNU-liuqin (Xiaomi Pad 6 Pro / 小米平板 6 Pro)

[English](#english) | [简体中文](#简体中文)

---

## English

**UniXNU Format 2** device repository for **Xiaomi Pad 6 Pro** (`liuqin`, Qualcomm SM8475 / Snapdragon 8+ Gen 1, **8GB + 128GB**, adaptable to 256GB / 512GB) running **standalone iPadOS 27.0.1 (`24A446`, `arm64e`, `xnu-12377.121.6`)**.

> **8GB/128GB adaptation (this branch):** based on [jcs66/UniXNU-liuqin-ipados27](https://github.com/jcs66/UniXNU-liuqin-ipados27)'s 8GB tree. Only the `[userdata]` geometry (`last_lba = 30491640`), Data seed size (`80 GiB`) and CSOT panel selection (`touch-fw=0`) differ. The 8GB memory map is device-verified on jcs66's 8GB unit; the 128GB storage values come from this unit's fastboot/GPT measurements and are pending first on-device boot.

For full hardware inputs and technical records, see [porting.toml](porting.toml) and [reports/build73-daily-driver.md](reports/build73-daily-driver.md).

### Hardware Status (`ipados-27.0.1-24A446`)

| Subsystem | Status | Notes |
| --- | --- | --- |
| **UEFI & Standalone Boot** | Verified | `uefi-sheng` (`WaipioPkg`) + `SimpleFbDxe`, Android v4 `boot.img` (161 MiB, fits 192 MiB `boot_a`), boots on HyperOS without vendor DXE blobs |
| **CPU & Deep Sleep** | Verified | 8-core SMP, `armcpu-edge=1` + `armcpu-self-ipi=1`, **`platform-sleep=1` M2/M3 deep sleep & wake verified on real hardware** |
| **Storage (UFS 3.1)** | Configured | `ShengUfs` LUN 0, OS/SystemOS/App Cryptex + persistent APFS Data (`data-persist=2`; this 128 GB unit uses `last_lba = 30491640`, `data_gib = 80`) |
| **Display & Backlight** | Verified | 1800×2880 flicker-free GPU presentation (`dpu-scanout=0`, `fb-gpu=1`) + KTZ8866 brightness slider & automatic wake backlight restore |
| **GPU (Adreno 730)** | Verified | GMU 730.1 + ZAP + Turnip/Metal + 13-level GPU DCVS (`gpu-dcvs=1`) + **`ir3-debug=noaliastex` fixing screen mosaic/artifacts** |
| **Touch & Buttons** | Verified | Novatek NT36532 dual-cascade multi-touch (`touch-fw=1` Tianma / `touch-fw=0` CSOT) + PMIC power/volume buttons |
| **Wi-Fi (QCA6490 / WCN6855)** | Verified | PCIe0 + MHI + `ath11k`, **WMM/A-MPDU 64-frame RX BA + REO hash to SW1 ring (~50.9 Mbps real throughput verified)**, 2.4/5 GHz WPA2, 0 drops |
| **Bluetooth (QCA6490)** | Verified | QCA6490 UART20 (`QcaBluetooth`), BLE & Classic discovery verified |
| **Audio & Media Playback** | Verified | 4×CS35L41 quad speakers + WCD938x mic (`audio=5`) + `ShengAudio.driver` HAL + **`LiuqinAudioSession.dylib`** (clamps WebKit `preferredIOBufferDuration <= 1024/48000s` on 19.2 MHz timer); **Photos App video+audio & Safari web video+audio (e.g. Douyin) verified smooth** |
| **Thermal, Battery & USB** | Verified | SM8475 TSENS thermal pressure + ADSP PMIC GLINK battery telemetry + DWC3 USB OTG (`usbmux` / `pymobiledevice3` live sideload & syslog) |
| **Known Limitations (WIP)** | In Progress | OpenGL ES (`CAEAGLLayer`) video apps (e.g. VLC, Bilibili mobile) play audio with black video; Files app "Browse" tab crashes in `DesktopServicesPriv`; no hardware VPU2 video decode or ADSP gyro driver yet (use AssistiveTouch Rotate) |

### Panel Vendor Note (`touch-fw`)

Xiaomi Pad 6 Pro ships with two NT36532 dual-chip cascade LCD panels:
- **Tianma (`pid=0x5974`)**: `touch-fw=1`
- **CSOT (`pid=0x5973`)**: `touch-fw=0` (default in `board.toml` on this branch)

Using the wrong vendor firmware causes left/right half-screen touch inversion; switch `touch-fw=0` or `touch-fw=1` in `board.toml` to match your panel.

### Building & Safe Testing

1. Adjust `[userdata]` (`last_lba`) and `data_gib` in `board.toml` if your tablet is 256 GB or 512 GB (default here is **8 GB + 128 GB**). Keep `kernel_args` under the 1024-byte UEFI limit and keep `ir3-debug=noaliastex`.
2. **Test non-destructively in RAM first** (never overwrites any partition):
   ```bash
   fastboot --set-active=a
   fastboot boot boot.img
   ```
3. **Initialize persistent APFS Data once**: pass `data-reset=1` on the first boot, then boot normally with `data-persist=2`.
4. **Standalone installation (optional)**: back up stock `boot_a` first and verify its SHA-256 before flashing `fastboot flash boot_a boot.img`.

### Developer Debugging Options (Opt-in)

- **Apple DeveloperDiskImage & Remote Control**: Mounting the official `DeveloperDiskImage` (`pymobiledevice3 mounter auto-mount`), remote screenshots (`dvt screenshot`), app launch (`dvt launch`), and native HID touch input (`core-device hid tap`) work out of the box, with a stable Wi-Fi MAC / UDID across reboots (no repeated "Trust This Computer" prompts).
- **Auto-Reboot to Fastboot (`reboot-fastboot=1`, off by default)**: Disabled in `board.toml` so daily-driver builds reboot normally. For unattended local testing, append `reboot-fastboot=1` to `boot-args` (for example in your local test image's `unixnu.toml`): this pre-arms the PMIC SDAM `0x48` bootloader flag so `pymobiledevice3 diagnostics restart` (or a kernel panic) automatically lands back in Fastboot without pressing volume buttons.

---

## 简体中文

**小米平板 6 Pro**（`liuqin`，骁龙 8+ Gen 1 / SM8475，本仓库默认适配 **8GB + 128GB**，可按需修改 `board.toml` 适配 256GB / 512GB）的 **UniXNU Format 2** 设备仓库，运行独立 **iPadOS 27.0.1 (`24A446`, `arm64e`, `xnu-12377.121.6`)**。

> **8GB/128GB 适配说明（本分支）**：基于 [jcs66/UniXNU-liuqin-ipados27](https://github.com/jcs66/UniXNU-liuqin-ipados27) 的 8GB 版本，仅改了 `[userdata]` 几何（`last_lba = 30491640`）、Data seed 大小（`80 GiB`）和屏幕面板选择（`touch-fw=0`，本机 CSOT）。8GB 内存映射已在 jcs66 的 8GB 机器上真机验证；128GB 存储参数来自本机 fastboot/GPT 实测，尚待首次上机确认。

### 硬件与功能状态（真机实测）

| 子系统 | 状态 | 说明 |
| --- | --- | --- |
| **UEFI 与独立启动** | 已验证 | `uefi-sheng` + Android v4 `boot.img`（161 MiB，可写入 192 MiB `boot_a`），HyperOS 底层直接启动 |
| **CPU 与深度休眠** | 已验证 | 8 核 SMP，**`platform-sleep=1` M2/M3 深度休眠与亮屏唤醒真机通过** |
| **UFS 3.1 存储** | 已配置 | `ShengUfs` + APFS 持久化数据卷（`data-persist=2`，本机 128 GB 分区 `last_lba = 30491640`，`data_gib = 80`） |
| **屏幕与背光** | 已验证 | 1800×2880 GPU 合成显示 + KTZ8866 亮度调节 + 唤醒自动恢复背光 |
| **GPU（Adreno 730）** | 已验证 | Turnip / Metal + 13 档 GPU DCVS + **`ir3-debug=noaliastex` 修复画面花屏/马赛克** |
| **触控与按键** | 已验证 | NT36532 双级联触控（天马屏 `touch-fw=1` / 华星屏 `touch-fw=0`）+ 电源/音量实体键 |
| **Wi-Fi（WCN6855）** | 已验证 | `ath11k` + **WMM/A-MPDU 64 帧 RX BA + REO 路由修复，实测吞吐 ~50.9 Mbps**，2.4/5 GHz 稳定不断流 |
| **蓝牙（QCA6490）** | 已验证 | UART20 `QcaBluetooth`，BLE 与经典蓝牙扫描可用 |
| **音频与视频播放** | 已验证 | 四扬声器 + 板载麦克风（`audio=5`）+ `ShengAudio.driver` + **`LiuqinAudioSession.dylib`**（将 WebKit `preferredIOBufferDuration` 钳制在 `<= 1024/48000 s`，解决 19.2 MHz 定时器下 RT 超限卡死）；**照片 App 本地视频与 Safari 网页视频（如抖音）均已验证音画同步流畅播放** |
| **温控、电池与 USB** | 已验证 | SM8475 温控 + PMIC 电量读取 + USB OTG（支持 `usbmux` / `pymobiledevice3` 侧载 IPA 与实时抓日志） |
| **已知待修复问题** | 进行中 | VLC / 哔哩哔哩客户端等 OpenGL ES (`CAEAGLLayer`) 视频播放有声音无画面（黑屏）；文件 App“浏览”页在 `DesktopServicesPriv` 闪退；暂未实现 VPU2 硬解与陀螺仪（可用辅助触控旋转屏幕） |

### 屏幕厂商说明（`touch-fw`）

小米平板 6 Pro 存在两种屏幕固件：
- **天马屏（Tianma，`pid=0x5974`）**：`touch-fw=1`
- **华星屏（CSOT，`pid=0x5973`）**：`touch-fw=0`（本分支默认）

如果左右半屏触控反转，修改 `board.toml` 中的 `touch-fw` 即可。

### 安全测试与安装

1. **强烈建议先纯内存启动测试**（不写入任何分区，重启即恢复原系统）：
   ```bash
   fastboot --set-active=a
   fastboot boot boot.img
   ```
2. **首次初始化 APFS 数据卷**：首次启动带 `data-reset=1`，完成后切回 `data-persist=2` 保留数据。
3. **可选刷入 `boot_a` 实现脱离电脑独立启动**：务必先备份原厂 `boot_a` 并校验 SHA-256，再执行 `fastboot flash boot_a boot.img`。随时刷回备份的 `boot_a.img` 即可恢复 HyperOS。

### 开发者调试选项（默认关闭，按需开启）

- **官方开发者镜像与远程调试**：开箱支持通过 `pymobiledevice3` 自动挂载官方 `DeveloperDiskImage`（`mounter auto-mount`），进行远程截屏（`dvt screenshot`）、启动应用（`dvt launch`）和原生点击控制（`core-device hid tap`）；同时已固定 Wi-Fi 网卡 MAC 地址，重启后设备 UDID 不再变化，无需重复点击「信任此电脑」。
- **重启自动进 Fastboot（`reboot-fastboot=1`，默认关闭）**：`board.toml` 中默认**不开启**，不影响日常正常重启。如果你在做自动化调试、希望免按音量键自动回到 Fastboot，可在本地测试镜像的启动参数（如 `unixnu.toml` 的 `boot-args`）中手动追加 `reboot-fastboot=1`——开启后会在开机阶段预写高通 PMIC SDAM `0x48` 引导标记，之后执行 `pymobiledevice3 diagnostics restart`（或内核异常重启）都会自动落回 Fastboot 模式。

## References / 参考链接

- [UniXNU Documentation](https://unixnu.com/)
- [Device Porting Record (`porting.toml`)](porting.toml)
- [Build 73 Verification Report](reports/build73-daily-driver.md)
