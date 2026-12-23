# 技嘉 Z87P-D3 + Xeon E3-1231 v3 + RX580 黑苹果实战记录

一台 2014 年老平台（Z87 / Haswell / DDR3）跑 macOS 的完整记录：能跑什么、怎么装、踩过哪些坑、以及 macOS 26 之后这条路为什么走到头了。

> 所有配置都是在这台机器上实测过的。默认系统：**macOS 14.8.9 Sonoma（Build 23J631）**，引导 **OpenCore 1.0.8**，SMBIOS **MacPro7,1**。

---

## 一、当前状态一览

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

## 二、硬件清单

| 部件 | 型号 / 规格 | 适配要点 |
|---|---|---|
| CPU | Intel Xeon E3-1231 v3（Haswell，4 核 8 线程 3.4GHz，支持 AVX2，**无核显**） | 无核显 → 所有显示输出走独显，不能加任何核显补丁 |
| 主板 | 技嘉 GA-Z87P-D3（Z87，LGA1150，BIOS F8 官方最新） | 需 SSDT-PLUG / SSDT-EC-USBX / SSDT-SBUS-MCHC |
| 显卡 | AMD Radeon RX580 8GB（Polaris 20，2304SP，`1002:67DF`） | 原生免驱；Tahoe 下必须卸 WhateverGreen |
| 内存 | 16GB DDR3-1600（8G×2 双通道） | 够用但偏紧，Tahoe 会更紧 |
| 声卡 | Realtek ALC887 | Sonoma：AppleALC + `alcid=5`；Tahoe：AppleHDA 被移除，需替代方案 |
| 网卡 | Realtek RTL8111 千兆 | RealtekRTL8111.kext |
| 硬盘 1 | 三星 PM871 128G SSD | macOS 系统盘 |
| 硬盘 2 | 金泰克 128G SSD | Windows 10 系统盘 |
| 硬盘 3 | WD10EZEX 1TB HDD | 数据 + 可启动克隆备份 |

---

## 三、引导方案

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
| ExposeSensitiveData | `2`（**关掉 0x04 位**，否则 OC 版本号会印在启动菜单上） |

### Kext 清单（Sonoma 版）

| Kext | 版本 | 用途 | Tahoe 是否保留 |
|---|---|---|---|
| Lilu | 1.7.2 | 补丁框架，全部 kext 的前置 | ✅ 保留 |
| VirtualSMC | 1.3.8 | SMC 模拟 | ✅ 保留 |
| SMCProcessor | 1.3.8 | CPU 传感器 | ✅ 保留 |
| SMCSuperIO | 1.3.8 | 风扇/电压传感器 | ✅ 保留 |
| WhateverGreen | 1.7.1 | 显卡补丁 | ❌ **必须删除**（见第五节） |
| AppleALC | 1.9.8 | 声卡 | ❌ 删除（Tahoe 无 AppleHDA） |
| RealtekRTL8111 | 2.4.2 | 有线网卡 | ✅ 保留 |
| RestrictEvents | 1.1.6 | 屏蔽内存/CPU 警告 | ✅ 保留 |

### SSDT

- `SSDT-PLUG` — Haswell 电源管理（XCPM）
- `SSDT-EC-USBX` — 嵌入式控制器 + USB 供电表
- `SSDT-SBUS-MCHC` — 补齐 SBUS / MCHC 设备

---

## 四、从零安装流程

1. **准备 U 盘**：16G 以上，抹成 GUID + APFS/Mac OS 扩展。
2. **下载镜像**：用 `macrecovery`（OpenCore 包里自带工具）拉官方镜像：
   ```bash
   python3 macrecovery.py -b Mac-27AD2F918AE68F61 -m 00000000000000000 -os latest download
   ```
   `Mac-27AD2F918AE68F61` 是 MacPro7,1 的机型码，与 SMBIOS 一致更容易过。
3. **写入 U 盘**并把自己的 EFI 放进 U 盘 ESP 分区。
4. **BIOS 逐项核对**（不要 Load Defaults）：
   - CSM：**关闭**
   - Fast Boot：**关闭**
   - XHCI Hand-off：**开启**
   - Above 4G Decoding：**开启**（RX580 必需）
   - Secure Boot：**关闭**
   - Resizable BAR：**关闭**
   - VT-d：**关闭**
5. **首次启动**：进 OpenCore 菜单 → 先 `Reset NVRAM` → 再选 `Install macOS ...`。
6. **抹盘**：安装器「磁盘工具」里**只抹目标分区**，格式 APFS、方案 GUID。
7. **中途重启**：会重启 3～4 次，每次都在 OC 菜单手动选 `macOS Installer`，别让它默认进旧系统。
8. **脱离 U 盘**：进桌面后把同一套 EFI 写到目标盘自己的 ESP，BIOS 里设为首选启动项。

---

## 五、踩过的坑（按现象索引）

### 1. 启动菜单角落出现 `REL-108-2026-09-27`

**现象**：启动界面角落有一行版本号，像水印。

**根因**：`Misc → Security → ExposeSensitiveData` 的 `0x04` 位是「在启动菜单显示 OpenCore 版本」。默认值 `6 = 0x02 + 0x04`。

**解法**：改成 `2`，保留 `0x02`（版本仍写入 NVRAM，供工具读取）。OpenCanopy 图形菜单和内置菜单都会读这个位。

### 2. 前置 USB 3.0 不识别

**根因**：黑苹果 USB 端口必须在 EFI 里显式声明；未声明的口在系统里根本不存在。

**解法**：
- 用 USBToolBox / USBMap 在 Windows 下跑一遍，每个物理口插一次设备；
- **USB3 口的 HS 和 SS 必须成对标为 type 3**，只标 HS 会退化成 2.0；
- 生成 `UTBMap.kext` 放进 `Kernel → Add`；
- 如果装过 `USBInjectAll.kext`，**必须删掉**，两者会互相覆盖。

### 3. 声卡不出声

**根因**：不同主板 ALC887 的 layout-id 不一样。

**解法**：`boot-args` 里加 `alcid=N` 试号（这台机器 **`alcid=5` 生效**），也可以在 DeviceProperties 里给 HDEF 写 `layout-id`。

### 4. 显卡只有 1024×768（Windows 侧踩坑，供对照）

**根因**：误装了 `oem2.inf`（AMD Raven Ridge APU 驱动），与 RX580 不匹配。

**解法**：卸载该驱动包，装正常 AMD Adrenalin；macOS 侧不存在这个问题（原生免驱）。

### 5. USB 无线网卡 RTL8188GU 无法在 macOS 使用

**结论**：Realtek `0bda:b711`（RTL8188GU）**没有可用的 macOS 驱动**。

- Intel 驱动只认 Intel 网卡；
- 社区 Realtek USB 驱动包覆盖 8188CU/CUS/EU/RU、8192CU/EU、8812AU/BU、8822BU，**唯独不含 8188GU**。

**替代**：换 BCM94360 系列（原生免驱）或 Intel 网卡 + `AirportItlwm`；临时用网线 / iPhone USB 共享。

### 6. 关机偶发卡顿（shutdown_stall）

**常见原因**：USB/网卡 kext、远程控制类软件（向日葵、ToDesk、代理工具）退出慢。

**处理**：只是多等几秒可不管；频繁卡住再逐个排查常驻进程。

### 7. 菜单里出现两个 `Reset NVRAM`

**根因**：EFI 里存在两套 OpenCore 副本（根目录冗余一套 + 标准 `EFI/OC/` 一套），各自注册了一份 `CleanNvram.efi`。

**解法**：保留一套，把多余的 `CleanNvram.efi` 在 `Misc → Tools` 里禁用。

### 8. 外接显示器偏紫 / 无亮度控制

**解法**：外接 S2416 显示器无系统亮度接口，用 `ddcctl` 走 DDC/CI 调亮度；偏色在「显示器 → 颜色」里换配置文件校正。

---

## 六、升级到 macOS 26 Tahoe（重点）

### 结论先讲

- macOS 26 Tahoe 是**最后一个支持 Intel 的 macOS**；
- macOS 27（Golden Gate）起**只编译 ARM64**，没有 x86 内核可引导，**黑苹果到此为止**，不是补丁没做好，是根本没有 Intel 版本；
- 这台机器能用的上限就是 Tahoe，官方安全更新约到 **2028 年**。

### 必改三项

| 改动 | 原因 |
|---|---|
| **删除 `WhateverGreen.kext`** | Tahoe 下 WEG 的 AMD connector patch 会导致内核崩溃 / 卡在加载阶段 |
| **删除 `AppleALC.kext`** | Tahoe 移除了 `AppleHDA.kext`，AppleALC 裸装失效 |
| boot-args 改为 `-v keepsyms=1` | 去掉 `alcid=5`（无效），保留 `-v` 排错，装完再删 |

> 本机 boot-args 里**没有** `agdpmod=pikera`，所以删 WEG 不会影响启动。如果你的配置依赖它，需要手动把对应 patch 写进 `Kernel → Patch`。

### 硬件门槛自检

- **AVX2**：Haswell（含 E3-1231 v3）满足，这是 Tahoe 的硬门槛；
- **SMBIOS**：必须是官方支持的四种 Intel 机型之一（MacPro7,1 / MacPro7,1 等），本机已经是 **MacPro7,1**，无需改；
- **无核显走独显**：不需要 MetallibSupportPkg（那个是给 Intel 核显和 NVIDIA Kepler 补 Metal 库的）。

### 升级后拿不到什么（提前打好预期）

| 功能 | 为什么没有 |
|---|---|
| Apple Intelligence（AI 写作、摘要、智能提醒） | 依赖 Neural Engine，Intel 一律不支持 |
| Genmoji / Image Playground | 同属 Apple 智能 |
| Metal 4 / MetalFX 帧插值 | 官方只给 Apple 芯片的 Mac |
| 实时翻译（AI 部分） | 同属 Apple 智能 |

### 升级后实际能得到什么

- Liquid Glass 新界面（菜单栏透明、图标重绘、控制中心改版）
- Spotlight 增强（可直接发消息、建日程、跑快捷指令）
- Mac 上的「电话」App
- **安全更新延续到 2028 年**、软件兼容性继续可用

### 代价

- **声卡从零成本变成要额外处理**：可选 USB 声卡 / HDMI 音频 / VoodooHDA / OCLP 式 root patch 回装 AppleHDA（需降 SIP，风险最高）；
- **16G DDR3 + 2013 年 CPU 会更紧**：Tahoe 后台服务比 Sonoma 重；
- **Liquid Glass 更吃 GPU**：窗口动画、多任务切换可能不如 Sonoma 顺。

### 建议做法

**不要原地升级**。把 Tahoe 装到**另一块盘 / 另一块空分区**，两套 EFI 各自独立，OC 菜单里两个系统都能进，出问题随时切回 Sonoma。

---

## 七、备份与救机（黑苹果必备）

三层兜底：

1. **EFI 全量备份** — CCC 不会备份 ESP 分区，必须单独整盘复制到数据盘，并生成 SHA256 清单；
2. **可启动克隆** — 用 CCC 把系统盘克隆到另一块盘，主系统挂了能直接启动；
3. **文件级备份** — 兜最后的个人数据。

救机顺序：

- **Windows 挂了**：不走 OpenCore，BIOS 启动菜单直接选 Windows 的 UEFI 项（`bootmgfw.efi`）；
- **macOS 挂了**：OC 菜单里按空格调出辅助项 → Recovery / 克隆盘；或插 OpenCore 引导 U 盘，把备份的 EFI 覆盖回去。

---

## 八、已知不足与后续可选升级

| 项目 | 可选方案 |
|---|---|
| 无 Wi-Fi | BCM94360CS2（原生免驱，需 PCIe 转接卡）或 Intel AX200 + `AirportItlwm` |
| 无蓝牙 | 换带蓝牙的博通卡（同上） |
| 内存偏紧 | DDR3 已停产，二手 8G×2 升到 32G 意义有限，不如换平台 |
| 睡眠不完美 | 关闭自动睡眠，用休眠替代 |
| 声卡（Tahoe） | USB 声卡最省事 |

---

## 九、说明

- 本仓库记录的是**个人实测经验**，不同主板/BIOS 版本结果可能不同；
- 黑苹果涉及修改引导与系统，请先备份，风险自负；
- `EFI/` 目录下的配置文件**已脱敏**（序列号、UUID、MLB 全部替换为占位符），不能直接拿去引导，必须填自己的三码。

## License

文档部分：MIT。配置文件模板：随你使用，不提供任何担保。
