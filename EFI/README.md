# EFI 目录说明

## 这里面有什么

| 文件 | 说明 |
|---|---|
| `config-template.plist` | 本机 `config.plist` 的**脱敏参考模板**，结构与关键选项与实机一致 |

## ⚠️ 先读这段

- 这是**参考模板，不是可直接启动的完整 EFI**。里面没有二进制 ef i、没有 kext 本体、没有 SSDT 文件。
- **三码已全部替换为占位符**，必须填自己的，否则引导不过或直接卡住：
  - `MLB` → `REPLACE-WITH-YOUR-MLB-17-CHARS`
  - `SystemSerialNumber` → `REPLACE-WITH-YOUR-SERIAL`
  - `SystemUUID` → 全零占位
  - `ROM` → 示例值 `112233445566`，应改成自己网卡的 MAC 地址（12 位十六进制）

> 为什么不直接传完整 EFI：EFI 里含序列号 / UUID / MLB / 网卡 MAC，这一组叫“三码”。公开出去可能被别人拿去用你的身份使用 Apple 服务（iCloud、iMessage、Apple Music 授权等），严重时会导致你自己的设备被标记、服务被封禁。

## 怎么用这个模板

1. 先按官方指南（Dortania OpenCore Install Guide）把 OpenCore 1.0.8 + **MacPro7,1** 的基础 EFI 做好；
2. 用 `ProperTree` 或 OCAuxiliaryTools 打开自己的 `config.plist`，对照本模板逐项校对：
   - ACPI 三张 SSDT
   - Kernel 里的 kext 清单和启用状态
   - Kernel Quirks（Haswell 重点：`AppleXcpmCfgLock`）
   - NVRAM 里的 `boot-args`
   - Misc → Security 的 `ScanPolicy` / `ExposeSensitiveData` / `SecureBootModel`
   - PlatformInfo 的机型和三码
3. 改完用 `ocvalidate` 校验一遍，无报错再写入 ESP。

## 关键选项速查

| 位置 | 键 | 值 | 为什么 |
|---|---|---|---|
| Misc → Security | `ExposeSensitiveData` | `2` | 关掉 `0x04`，不把 OC 版本号印在启动菜单 |
| Misc → Security | `ScanPolicy` | `0` | 否则看不到部分启动项 |
| Misc → Boot | `HideAuxiliary` | `true` | 恢复盘 / 备份系统按空格才出现 |
| NVRAM | `boot-args` | `-v keepsyms=1 alcid=5` | `alcid=5` 是这颗 ALC887 的可用 layout |
| Kernel → Quirks | `AppleXcpmCfgLock` | `true` | Haswell 平台 MSR 0xE2 通常被锁 |
| Kernel → Quirks | `DisableIoMapper` | `true` | 等价于关闭 VT-d，避免早期卡住 |
| Kernel → Add | `WhateverGreen` | **`false`** | macOS 26+ 必须关，否则卡加载 / panic |
| Kernel → Add | `AppleALC` | `false` | macOS 26+ 无 AppleHDA，挂了也无效 |

## 升级 Tahoe 时要改的三处

1. `WhateverGreen.kext` 的 `Enabled` → `false`（或直接删条目）
2. `AppleALC.kext` 的 `Enabled` → `false`
3. `boot-args` → `-v keepsyms=1`（去掉 `alcid=5`）

> 本模板里这两个 kext 默认就是 `false`，为了更安全。如果你现在跑 Sonoma 并需要它们，把它们改回 `true` 即可。
