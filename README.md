# 技嘉 Z87P-D3 + Xeon E3-1231 v3 + RX580 黑苹果实战记录

![Board](https://img.shields.io/badge/Board-Gigabyte%20Z87P--D3-blue)
![CPU](https://img.shields.io/badge/CPU-Xeon%20E3--1231%20v3-informational)
![GPU](https://img.shields.io/badge/GPU-RX%20580%208GB-red)
![macOS](https://img.shields.io/badge/macOS-14.8.9%20Sonoma-success)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-orange)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacPro7%2C1-purple)

一台 2014 年老平台（Z87 / Haswell / DDR3）跑 macOS 的完整记录：能跑什么、怎么装、踩过哪些坑、以及 macOS 26 之后这条路为什么走到头了。

> 所有配置都是在这台机器上实测过的。默认系统：**macOS 14.8.9 Sonoma（Build 23J631）**，引导 **OpenCore 1.0.8**，SMBIOS **MacPro7,1**。

> English summary: [README.en.md](README.en.md)

---

## 目录

- [0. 30 秒速览](#0-30-秒速览)
- [1. 当前状态](#1-当前状态)
- [2. 硬件清单](#2-硬件清单)
- [3. 引导方案](#3-引导方案)
- [4. 从零安装流程](#4-从零安装流程)
- [5. 坑位索引（按现象查）](#5-坑位索引按现象查)
- [6. 升级到 macOS 26 Tahoe](#6-升级到-macos-26-tahoe)
- [7. 备份与救机](#7-备份与救机)
- [8. 已知不足与可选升级](#8-已知不足与可选升级)
- [9. 版本支持对照](#9-版本支持对照)
- [10. 说明](#10-说明)
- [11. 避坑案例库（跨机型通用）](docs/避坑案例库.md) ← **换主板/换显卡也能查**
- [12. 双系统收尾与排障](docs/双系统收尾与排障.md) ← **Windows 那边怎么共存**

---

## 0. 30 秒速览

| 问题 | 答案 |
|---|---|
| 这套硬件能跑到哪个系统？ | **macOS 26 Tahoe，到此为止** |
| 能装 macOS 27 吗？ | **不能**。27 只编译 ARM64，没有 x86 内核可引导 |
| 现在最稳的版本？ | **14.8.9 Sonoma**（已调通，可直接日常用） |
| 升级最大的代价？ | **板载声卡 ALC887 不再出声**（AppleHDA 被移除） |
| 升级最大的坑？ | **WhateverGreen 必须删**，否则卡加载 / panic |
| 能拿到 Apple Intelligence 吗？ | **不能**，那是 Neural Engine 专属功能 |

---

## 1. 当前状态

| 项目 | 状态 | 说明 |
|---|---|---|
| 系统 | ✅ Sonoma 14.8.9 稳定日常使用 | 连续运行无崩溃、无 kernel panic |
| 显卡 | ✅ RX580 8G Metal 2 正常 | Polaris 原生免驱，1080p 输出 |
| 有线网卡 | ✅ RTL8111 正常 | RealtekRTL8111.kext，DHCP 正常 |
| 声卡 | ✅ ALC887 正常出声 | AppleALC + `alcid=5` |
| USB | ✅ 可用（12 端口） | 未做端口映射 kext，未触发 15 端口上限 |
| 睡眠 | ⚠️ 不完美 | 老 Z87 板常见，建议关闭自动睡眠 |
| Wi-Fi | ❌ 无 | 板载无 Wi-Fi；USB 网卡 RTL8188GU 无 macOS 驱动 |
| 蓝牙 | ❌ 无 | 未装兼容模块 |
| 关机 | ⚠️ 偶发卡顿 | 有 shutdown_stall 报告，不影响使用 |

---

## 2. 硬件清单

| 部件 | 型号 / 规格 | 适配要点 |
|---|---|---|
| CPU | Intel Xeon E3-1231 v3（Haswell，4 核 8 线程 3.4GHz，支持 AVX2，**无核显**） | 无核显 → 所有显示输出走独显，不能加任何核显补丁 |
| 主板 | 技嘉 GA-Z87P-D3（Z87，LGA1150，BIOS F8 官方最新） | 需 SSDT-PLUG / SSDT-EC-USBX / SSDT-SBUS-MCHC |
| 显卡 | AMD Radeon RX580 8GB（Polaris 20，2304SP，`1002:67DF`） | 原生免驱；Tahoe 下必须卸 WhateverGreen |
| 内存 | 16GB DDR3-1600（8G×2 双通道） | 够用但偏紧，Tahoe 会更紧 |
| 声卡 | Realtek ALC887 | Sonoma：AppleALC + `alcid=5`；Tahoe：AppleHDA 被移除 |
| 网卡 | Realtek RTL8111 千兆 | RealtekRTL8111.kext |
| 硬盘 1 | 三星 PM871 128G SSD | macOS 系统盘 |
| 硬盘 2 | 金泰克 128G SSD | Windows 10 系统盘 |
| 硬盘 3 | WD10EZEX 1TB HDD | 数据 + 可启动克隆备份 |

---

## 3. 引导方案

### OpenCore 基本配置

| 项目 | 值 |
|---|---|
| OpenCore | 1.0.8（2026-09-27 RELEASE，ocvalidate 通过） |
| SMBIOS | **MacPro7,1** |
| ScanPolicy | `0` |
| boot-args | `-v keepsyms=1 alcid=5` |
| Vault | Optional |
| SecureBootModel | Default |
| HideAuxiliary | `true`（恢复盘 / 备份系统按空格才出现） |
| Timeout | 5 秒 |
| AllowNvramReset | `true` |
| ExposeSensitiveData | `2`（**关掉 0x04 位**，否则 OC 版本号印在启动菜单上） |

### Kext 清单

| Kext | 版本 | 用途 | Tahoe 是否保留 |
|---|---|---|---|
| Lilu | 1.7.2 | 补丁框架，全部 kext 的前置 | ✅ 保留 |
| VirtualSMC | 1.3.8 | SMC 模拟 | ✅ 保留 |
| SMCProcessor | 1.3.8 | CPU 传感器 | ✅ 保留 |
| SMCSuperIO | 1.3.8 | 风扇/电压传感器 | ✅ 保留 |
| WhateverGreen | 1.7.1 | 显卡补丁 | ❌ **必须删除** |
| AppleALC | 1.9.8 | 声卡 | ❌ 删除（Tahoe 无 AppleHDA） |
| RealtekRTL8111 | 2.4.2 | 有线网卡 | ✅ 保留 |
| RestrictEvents | 1.1.6 | 屏蔽内存/CPU 警告 | ✅ 保留 |

### SSDT

- `SSDT-PLUG` — Haswell 电源管理（XCPM）
- `SSDT-EC-USBX` — 嵌入式控制器 + USB 供电表
- `SSDT-SBUS-MCHC` — 补齐 SBUS / MCHC 设备

→ 脱敏后的配置模板在 [`EFI/config-template.plist`](EFI/config-template.plist)，说明见 [`EFI/README.md`](EFI/README.md)。

---

## 4. 从零安装流程

1. **准备 U 盘**：16G 以上，抹成 GUID + APFS/Mac OS 扩展。
2. **下载镜像**：用 OpenCore 包自带的 `macrecovery` 拉官方镜像（`Mac-27AD2F918AE68F61` 是 MacPro7,1 的机型码）：
   ```bash
   python3 macrecovery.py -b Mac-27AD2F918AE68F61 -m 00000000000000000 -os latest download
   ```
3. **写入 U 盘**并把 EFI 放进 U 盘 ESP 分区。
4. **BIOS 逐项核对**（不要 Load Defaults）：

   | 选项 | 设置 |
   |---|---|
   | CSM | **关闭** |
   | Fast Boot | **关闭** |
   | XHCI Hand-off | **开启** |
   | Above 4G Decoding | **开启**（RX580 必需） |
   | Secure Boot | **关闭** |
   | Resizable BAR | **关闭** |
   | VT-d | **关闭** |

5. **首次启动**：OpenCore 菜单 → 先 `Reset NVRAM` → 再选 `Install macOS ...`。
6. **抹盘**：安装器「磁盘工具」里**只抹目标分区**，APFS / GUID。
7. **中途重启**：会重启 3～4 次，每次都在 OC 菜单手动选 `macOS Installer`。
8. **脱离 U 盘**：进桌面后把同一套 EFI 写到目标盘自己的 ESP，BIOS 设为第一启动项。

---

## 5. 坑位索引（按现象查）

| # | 现象 | 位置 |
|---|---|---|
| 1 | 启动菜单角落有版本号水印 | [跳转](#51-启动菜单角落出现-rel-108-2026-09-27) |
| 2 | 前置 USB 3.0 不识别 | [跳转](#52-前置-usb-30-不识别) |
| 3 | 声卡不出声 | [跳转](#53-声卡不出声) |
| 4 | 显卡卡在 1024×768 | [跳转](#54-显卡卡在-1024768windows-侧) |
| 5 | USB 无线网卡用不了 | [跳转](#55-usb-无线网卡-rtl8188gu-无法在-macos-使用) |
| 6 | 关机偶发卡顿 | [跳转](#56-关机偶发卡顿shutdown_stall) |
| 7 | 菜单里两个 Reset NVRAM | [跳转](#57-菜单里出现两个-reset-nvram) |
| 8 | 显示器偏紫 / 不能调亮度 | [跳转](#58-外接显示器偏紫--无亮度控制) |

### 5.1 启动菜单角落出现 `REL-108-2026-09-27`

**根因**：`Misc → Security → ExposeSensitiveData` 的 `0x04` 位就是“在启动菜单显示 OpenCore 版本”。默认 `6 = 0x02 + 0x04`。

**解法**：改成 `2`，保留 `0x02`（版本仍写入 NVRAM，供工具读取）。

### 5.2 前置 USB 3.0 不识别

**根因**：黑苹果 USB 端口必须在 EFI 里显式声明，未声明的口在系统里不存在。

**解法**：
- 用 USBToolBox / USBMap 在 Windows 下跑一遍，每个物理口插一次设备；
- **USB3 口的 HS 和 SS 必须成对标为 type 3**，只标 HS 会退化成 2.0；
- 生成 `UTBMap.kext` 放进 `Kernel → Add`；
- 装过 `USBInjectAll.kext` 的**必须删掉**，两者会互相覆盖。

### 5.3 声卡不出声

**根因**：不同主板 ALC887 的 layout-id 不一样。

**解法**：`boot-args` 里试 `alcid=N`（这台机器 **`alcid=5` 生效**），或在 DeviceProperties 里给 HDEF 写 `layout-id`。

### 5.4 显卡卡在 1024×768（Windows 侧）

**根因**：误装了 `oem2.inf`（AMD Raven Ridge APU 驱动），与 RX580 不匹配。

**解法**：卸载该驱动包，装正常 AMD Adrenalin。macOS 侧无此问题（原生免驱）。

### 5.5 USB 无线网卡 RTL8188GU 无法在 macOS 使用

**结论**：Realtek `0bda:b711`（RTL8188GU）**没有可用的 macOS 驱动**。社区驱动包覆盖 8188CU/CUS/EU/RU、8192CU/EU、8812AU/BU、8822BU，唯独不含 8188GU。

**替代**：BCM94360 系列（原生免驱）或 Intel 网卡 + `AirportItlwm`；临时用网线 / iPhone USB 共享。

### 5.6 关机偶发卡顿（shutdown_stall）

**常见原因**：USB/网卡 kext、远程控制类软件退出慢。

**处理**：多等几秒可不管；频繁卡住再逐个排查常驻进程。

### 5.7 菜单里出现两个 `Reset NVRAM`

**根因**：EFI 里存在两套 OpenCore 副本（根目录冗余一套 + 标准 `EFI/OC/` 一套），各自注册了一份 `CleanNvram.efi`。

**解法**：保留一套，把多余的 `CleanNvram.efi` 在 `Misc → Tools` 里禁用。

### 5.8 外接显示器偏紫 / 无亮度控制

**解法**：无系统亮度接口时用 `ddcctl` 走 DDC/CI 调亮度；偏色在「显示器 → 颜色」里换配置文件校正。

---

## 6. 升级到 macOS 26 Tahoe

完整可执行清单见 [`docs/升级到Tahoe-分步清单.md`](docs/升级到Tahoe-分步清单.md)。

### 结论先讲

- macOS 26 Tahoe 是**最后一个支持 Intel 的 macOS**；
- macOS 27 起**只编译 ARM64**，没有 x86 内核可引导，**黑苹果到此为止**；
- 官方安全更新约到 **2028 年**。

### 必改三项

| 改动 | 原因 |
|---|---|
| **删除 `WhateverGreen.kext`** | WEG 的 AMD connector patch 在 Tahoe 下会导致内核崩溃 / 卡加载 |
| **删除 `AppleALC.kext`** | Tahoe 移除了 `AppleHDA.kext`，AppleALC 裸装失效 |
| boot-args 改为 `-v keepsyms=1` | 去掉 `alcid=5`（无效），装完再删 `-v` |

> 本机 boot-args 里**没有** `agdpmod=pikera`，所以删 WEG 不影响启动。若你的配置依赖它，需手动把对应 patch 写进 `Kernel → Patch`。

### 硬件门槛自检

| 门槛 | 本机 |
|---|---|
| **AVX2**（硬性） | E3-1231 v3 是 Haswell，满足 |
| **SMBIOS** 必须是四种 Intel 机型之一 | 已经是 MacPro7,1，无需改 |
| 无核显走独显 | 不需要 MetallibSupportPkg（那个是给 Intel 核显 / NVIDIA Kepler 的） |

### 升级后拿不到什么（先打好预期）

| 功能 | 为什么没有 |
|---|---|
| Apple Intelligence（AI 写作、摘要、智能提醒） | 依赖 Neural Engine，Intel 一律不支持 |
| Genmoji / Image Playground | 同属 Apple 智能 |
| Metal 4 / MetalFX 帧插值 | 官方只给 Apple 芯片的 Mac |
| 实时翻译（AI 部分） | 同属 Apple 智能 |

### 实际能得到什么

- Liquid Glass 新界面（透明菜单栏、图标重绘、控制中心改版）
- Spotlight 增强（可直接发消息、建日程、跑快捷指令）
- Mac 上的「电话」App
- **安全更新延续到 2028 年**、新软件兼容性

### 代价

- **声卡从零成本变成要额外处理**：USB 声卡 / HDMI 音频 / VoodooHDA / OCLP 式 root patch（风险最高）；
- **16G DDR3 + 2013 年 CPU 会更紧**；
- **Liquid Glass 更吃 GPU**，动画可能不如 Sonoma 顺。

---

## 7. 备份与救机

三层兜底：

1. **EFI 全量备份** — CCC 不会备份 ESP 分区，必须单独整盘复制并生成 SHA256 清单；
2. **可启动克隆** — 用 CCC 克隆到另一块盘，主系统挂了能直接启动；
3. **文件级备份** — 兜个人数据。

救机顺序：

- **Windows 挂了**：不走 OpenCore，BIOS 启动菜单直接选 Windows 的 UEFI 项（`bootmgfw.efi`）；
- **macOS 挂了**：OC 菜单按空格调出辅助项 → Recovery / 克隆盘；或插 OpenCore 引导 U 盘，把备份的 EFI 覆盖回去。

---

## 8. 已知不足与可选升级

| 项目 | 可选方案 |
|---|---|
| 无 Wi-Fi | BCM94360CS2（原生免驱，需 PCIe 转接卡）或 Intel AX200 + `AirportItlwm` |
| 无蓝牙 | 换带蓝牙的博通卡 |
| 内存偏紧 | DDR3 已停产，升级意义有限，不如换平台 |
| 睡眠不完美 | 关闭自动睡眠，用休眠替代 |
| 声卡（Tahoe） | USB 声卡最省事 |

---

## 9. 版本支持对照

| 系统 | 本机能否装 | 说明 |
|---|---|---|
| macOS 14 Sonoma | ✅ 已跑通 | 安全更新 2026-11 底截止 |
| macOS 15 Sequoia | ✅ 可装 | 声卡正常，支持到 2027 底 |
| macOS 26 Tahoe | ✅ 可装（需改三处） | **Intel 最后一版**，支持到约 2028 |
| macOS 27 Golden Gate | ❌ 不可能 | 仅 ARM64，无 x86 内核 |

---

## 10. 说明

- 本仓库记录的是**个人实测经验**，不同主板/BIOS 版本结果可能不同；
- 黑苹果涉及修改引导与系统，请先备份，风险自负；
- `EFI/` 下的配置文件**已脱敏**（序列号、UUID、MLB 均为占位符），不能直接拿去引导，必须填自己的三码。

---

## 11. 避坑案例库（跨机型通用）

上面第 5 节是本机专属坑位；这一节是**换主板 / 换显卡也能直接查**的通用案例库，完整内容见 [`docs/避坑案例库.md`](docs/避坑案例库.md)。

| # | 现象 | 一句话结论 |
|---|---|---|
| 1 | HDMI 接显示器四周黑边 | 电视欠扫描时序；先改显示器 PC 模式，再 `agdpmod=pikera` / BetterDisplay |
| 2 | 网卡已连接但 ping 不通网关 | 先分清「驱动没接管」还是「路由坏」；Intel 卡看 `-e1000=0` |
| 3 | 完全没声音 | `alcid=N` 逐个试；macOS 26 起 AppleHDA 没了，AppleALC 必然失效 |
| 4 | 旧 N 卡能不能装 | 不能；本机无核显 → 必须原生免驱 A 卡（如 RX580 2304SP） |
| 5 | 想装 macOS 27 | 不可能，27 只有 ARM64；Stela / NullMoth 属实验方案，不建议 |
| 6 | 双系统时间差 8 小时 | RTC 时区解释不同，**只改一边** |
| 7 | 切系统后分区异常 | 关掉 Windows 快速启动和休眠 |
| 8 | 双系统 EFI 怎么放 | 一系统一 ESP；EFI 单独备份（CCC 不备份 ESP） |
| 9 | iPhone 镜像 / 隔空投送 | 镜像要 T2 或 Apple 芯片，Intel 无解；隔空播放配好网卡可行 |
| 10 | 先确认是不是真 Mac | 原生 Mac 没有 EFI/OC，方向是重置 NVRAM 与 SMC |

案例库里还附了一份**「向别人/AI 求助时该一次性提供什么信息」的模板**，照着填能省掉大量来回确认。

---

## 12. 双系统收尾与排障

macOS + Windows 双盘双 ESP 的收尾清单、时间同步、互不干扰铁律与排障顺序，单独成篇：[`docs/双系统收尾与排障.md`](docs/双系统收尾与排障.md)。

第 1–9 节讲的是 macOS 单系统怎么装、怎么调；这一篇只讲两边共存时要做的事：Windows 侧必做四项（驱动、关快速启动、关休眠、改时钟解释方式）、时间差 8 小时的两种根治方式（**只改一边**）、收尾验收清单、互不干扰的三条铁律、游戏兼容实测、以及进不了任一系统时的排障顺序。

## License

文档：MIT。配置模板：随你使用，不提供任何担保。
