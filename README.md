# OnePlus Ace 6 (ossi) Signal Fix & OxygenOS Port Analysis

## ✅ Status: FIXED (2026-02-07)

- **Hardware:** OnePlus Ace 6 (China Model, SD 8 Elite)
- **Current ROM:** OxygenOS Port (SuperHybrid Flasher A6 OP15R 16.0.3.501)
- **Issue:** ~~Missing mobile signal~~ → **已修复！信号正常！**

---

## 🔍 Root Cause

OxygenOS 移植包基于 OnePlus 15R **印度版**，区域标识为 `IN`，导致 modem 使用错误的 MCFG 配置。

| 属性 | OxygenOS Port 原值 | 修复后 |
|------|-------------------|--------|
| `ro.vendor.oplus.regionmark` | IN | **CN** |
| `ro.vendor.oplus.radio.sar_regionmark` | IN | **CN** |

---

## ✅ Solution: KernelSU Module

**模块位置**: `cn_signal_fix/` 目录

**关键属性** (system.prop):
```properties
ro.vendor.oplus.regionmark=CN
ro.vendor.oplus.radio.sar_regionmark=CN
ro.vendor.oplus.radio.cn_nvbk=TRUE
ro.oplus.radio.global_regionlock.enabled=false
```

**安装命令**:
```bash
adb shell "su -c 'cp module.prop system.prop /data/adb/modules/cn_signal_fix/'"
adb shell "su -c 'reboot'"
```

---

## 📁 Directory Notes

- `0da5c88b73e2453ebd1b22c36219fc17/` - ColorOS ROM (extracted from payload.bin)
- `SuperHybrid Flasher A6 OP15R 16.0.3.501/` - OxygenOS Port
- `cn_signal_fix/` - **信号修复 KernelSU 模块**

---

## 背景

由于 Ace6 (SD 8 Elite) 没有 Global 对应的 OxygenOS，只能通过 [roms.danielspringer.at](https://roms.danielspringer.at/) 下载 15R 移植包刷入。

原先通过先刷官方 ColorOS 16 作为 base，然后用 OxygenOS 的 bat 脚本覆盖，结果没有信号但可读取 IMEI（基带通信正常）。

**修复方案**: 使用 KernelSU 模块注入 CN 区域属性，让 modem 使用正确的中国运营商 MCFG 配置。