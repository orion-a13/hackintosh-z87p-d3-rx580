# Changelog

本仓库记录一台 Z87 / Haswell 黑苹果的实际配置变更。
格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)。

---

## [1.2.1] - 2026-12-23

### 新增
- `README.en.md`：英文版摘要（硬件、TL;DR、坑位、版本天花板、备份），方便海外社区检索与引用
- `README.md` 顶部增加英文版入口

---

## [1.2.0] - 2026-12-23

### 新增
- `docs/避坑案例库.md`：跨机型通用避坑案例库，10 个「现象 → 根因 → 解法」案例（HDMI 欠扫描黑边、ping 不通网关、ALC887 无声、N 卡/A 卡选型、macOS 27 不可行、双系统时间、Windows 快速启动、双系统 EFI 布局、功能预期、机型误判）
- 附「求助时该一次性提供的信息」模板 + 双系统收尾清单

### 优化
- `README.md` 新增第 11 节，作为案例库入口和一页式案例索引，不进去也能直接查到结论

---

## [1.1.0] - 2026-12-23

### 新增
- `docs/升级到Tahoe-分步清单.md`：从 Sonoma 14 → Tahoe 26 的 8 阶段可执行清单（含回退步骤与装后故障对照表）
- `CHANGELOG.md`：本文件

### 优化
- `README.md` 重构：增加顶部徽章、目录、「30 秒速览」、坑位索引表、版本支持对照表
- 8 个坑位改为带锚点的子章节，可从顶部索引直接跳转

---

## [1.0.0] - 2026-12-23

### 新增
- `README.md`：完整实战记录（硬件清单、引导方案、安装流程、坑位、Tahoe 升级要点、备份救机）
- `EFI/config-template.plist`：脱敏后的 OpenCore 1.0.8 / MacPro7,1 配置模板
- `EFI/README.md`：模板使用说明与三码脱敏原因
- `LICENSE`：MIT

---

## 待办

- [ ] 补传脱敏后的完整 EFI（含 kext 本体与 SSDT，仍抹三码）
- [ ] 补 Wi-Fi / 蓝牙改造记录（BCM94360 或 Intel AX200）
- [ ] 补 Tahoe 实际升级后的验收记录（如已升级）
- [ ] 仓库 Topics：hackintosh / opencore / sonoma / z87 / rx580
