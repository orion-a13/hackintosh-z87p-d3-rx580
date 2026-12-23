# 从 Sonoma 14 升级到 Tahoe 26：分步清单

适用于：技嘉 Z87P-D3 + Xeon E3-1231 v3 + RX580 + ALC887，当前跑 macOS 14.8.9 / OpenCore 1.0.8 / MacPro7,1。

> **核心原则：不做原地升级。** 新装到另一块空分区，两套 EFI 各自独立，旧系统随时可回。
> 预计耗时 2～3 小时。全程保持旧系统可启动，是唯一的底牌。

---

## 阶段 0：先确认磁盘布局

- [ ] 在 Sonoma 里执行两条命令，把输出存下来：
  ```bash
  diskutil list
  df -h /Volumes/*
  ```
- [ ] 确认这三个分区 **绝对不动**：
  - [ ] 三星 128G（当前 Sonoma 系统盘）
  - [ ] 金泰克 128G（Windows 10）
  - [ ] `Sonoma14备份_CCC`（可启动克隆）
- [ ] 确认目标分区：必须有至少 **50G 空闲**，且里面没有要保留的数据

---

## 阶段 1：备份（不能跳）

- [ ] 把当前 EFI 整个文件夹复制到数据盘：`mac数据/迁移日志/EFI_备份_日期/`
- [ ] 生成 SHA256 清单，方便回滚后核对
- [ ] 确认 CCC 可启动克隆是最新的（或至少能启动）
- [ ] 记下当前 `config.plist` 的关键值，方便对比：SMBIOS = MacPro7,1、boot-args = `-v keepsyms=1 alcid=5`

---

## 阶段 2：改 EFI（以现有 Sonoma EFI 为基准）

- [ ] **不要重做 EFI**，在现有基础上只改下面三处

### 必改项

- [ ] 1. `Kernel → Add` 里把 **`WhateverGreen.kext` 禁用或删除**
      原因：Tahoe 下 WEG 的 AMD connector patch 会 panic / 卡加载
- [ ] 2. `Kernel → Add` 里把 **`AppleALC.kext` 禁用**
      原因：Tahoe 已移除 AppleHDA，加载无效
- [ ] 3. NVRAM `boot-args` 改为 **`-v keepsyms=1`**
      去掉 `alcid=5`，保留 `-v` 方便排错

### 核对项（不改，只看）

- [ ] `PlatformInfo → Generic → SystemProductName` = `MacPro7,1`
- [ ] `Misc → Security → ScanPolicy` = `0`
- [ ] `Misc → Security → SecureBootModel` = `Default`（引导失败时试 `Disabled`）
- [ ] `Misc → Security → ExposeSensitiveData` = `2`
- [ ] `Misc → Boot → HideAuxiliary` = `true`
- [ ] `Kernel → Quirks → AppleXcpmCfgLock` = `true`
- [ ] `Kernel → Add` 保留：Lilu、VirtualSMC、SMCProcessor、SMCSuperIO、RealtekRTL8111、RestrictEvents
- [ ] `ACPI → Add` 保留：SSDT-PLUG、SSDT-EC-USBX、SSDT-SBUS-MCHC
- [ ] 确认 boot-args 里 **没有** `agdpmod=pikera`（有的话删 WEG 后需手动打 patch）

### 校验

- [ ] 用 `ocvalidate` 跑一遍改后的 `config.plist`，必须无报错

---

## 阶段 3：BIOS 逐项核对

> **不要 Load Defaults**，逐项看。

- [ ] CSM：关闭
- [ ] Fast Boot：关闭
- [ ] XHCI Hand-off：开启
- [ ] Above 4G Decoding：开启（RX580 必需）
- [ ] Secure Boot：关闭
- [ ] Resizable BAR：关闭
- [ ] VT-d：关闭
- [ ] 启动顺序：暂以 U 盘优先

---

## 阶段 4：做安装盘

- [ ] 插 U 盘（16G 以上），抹成 GUID + APFS
- [ ] 用 `macrecovery` 下载 Tahoe 镜像：
  ```bash
  python3 macrecovery.py -b Mac-27AD2F918AE68F61 -m 00000000000000000 -os latest download
  ```
- [ ] 写入 U 盘，把阶段 2 改好的 EFI 放进 U 盘 ESP
- [ ] 清理 FAT32 产生的 `._` 开头的 AppleDouble 文件（可选）

---

## 阶段 5：安装

- [ ] U 盘启动 → OpenCore 菜单 → 先 **Reset NVRAM**
- [ ] 再选 `Install macOS Tahoe`
- [ ] 进入安装器 → 磁盘工具 → **只抹目标空分区**（APFS / GUID）
- [ ] 开始安装，中途会重启 3～4 次
- [ ] **每次重启都在 OC 菜单手动选 `macOS Installer`**，别默认回 Sonoma
- [ ] 首次进桌面前不要拔 U 盘

---

## 阶段 6：首次开机验收（先不装任何软件）

- [ ] 显卡：`系统信息 → 图形卡` 显示 RX580，Metal 正常
- [ ] 网卡：拿到 IP，能上网
- [ ] USB：前后置口都能识别（鼠标、U 盘各插一次）
- [ ] 分辨率：显示器满屏无黑边
- [ ] 声音：**预期不出声**，这是正常现象，进入阶段 7
- [ ] 稳定跑 10 分钟，看有没有 kernel panic / 自动重启

---

## 阶段 7：声卡（Tahoe 必遇）

按省事程度从低到高选一个：

- [ ] 方案 A：插 USB 声卡 / USB 耳放（最省事，不碰系统）
- [ ] 方案 B：走 HDMI / DP 输出到带喇叭的显示器
- [ ] 方案 C：装 VoodooHDA（能出声，音质略逊）
- [ ] 方案 D：OCLP 式 root patch 回装 AppleHDA（原声音质，需降 SIP，风险最高，建议最后才碰）

---

## 阶段 8：脱离 U 盘 + 双系统共存

- [ ] 把 Tahoe 版 EFI 写到 **目标盘自己的 ESP**
- [ ] BIOS 把目标盘设为第一启动项
- [ ] 重启确认 OC 菜单里同时能看到 **Sonoma** 和 **Tahoe**，两边都能进
- [ ] 拔掉 U 盘再启动一次，确认不需要 U 盘
- [ ] 旧系统（三星盘）EFI 保持原样，不要覆盖

---

## 回退

任何时候出问题：

1. OC 菜单直接选三星盘的 **Sonoma** 就能回去（它的 EFI 一直在）；
2. 连 OC 都进不去：插 U 盘 → 选原来的 EFI → 进 Sonoma；
3. EFI 被改坏：用阶段 1 的备份覆盖回去：
   ```bash
   sudo diskutil mount disk0s1
   ditto "/Volumes/mac数据/迁移日志/EFI_备份_日期/EFI/" /Volumes/EFI/
   ```

---

## 装完可能会遇到

| 现象 | 处理 |
|---|---|
| 卡在 `EXITBS:START` | 检查 `Booter → Quirks` 的 `RebuildAppleMemoryMap` / `SyncRuntimePermissions` / `SetupVirtualMap` |
| 卡进度条无输出 | boot-args 确保有 `-v`，看具体卡在哪个 kext |
| 声卡无声 | 正常，走阶段 7 |
| USB 口错乱 | 用 USBMap 重新标一次端口 |
| iMessage 登不上 | 核对 SMBIOS 三码（序列号 / UUID / MLB）是否完整且互相匹配 |
| 睡死 / 唤醒黑屏 | 关闭自动睡眠，只用休眠 |
