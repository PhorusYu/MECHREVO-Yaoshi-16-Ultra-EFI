# 机械革命耀世 16 Ultra EFI

面向 macOS Tahoe（Darwin 25）的 OpenCore 引导配置。

## 下载与使用

从 [Releases](../../releases/latest) 下载 `MECHREVO-Yaoshi-16-Ultra-EFI.zip`，解压得到 `EFI/`。使用前为 `EFI/OC/config.plist` 的 `PlatformInfo → Generic` 填写自己的 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 `ROM`。配置使用 `MacBookPro16,2`。

| 组件 | 随附版本 |
| --- | --- |
| OpenCore | 1.0.9 DEBUG（`ebb5bde`） |
| Lilu / NVMeFix / WhateverGreen | 1.7.3 / 1.1.4 / 1.7.2 |
| VirtualSMC / BlueToolFixup | 1.3.9 / 2.7.3 |
| AirportItlwm | Tahoe 2.4.0 alpha（`7204c69`） |
| IntelBluetoothFirmware / IntelBTPatcher | 2.5.0（`a414375`） |
| LegionCpuPower / LegionI2CArrowLake | 0.4.2 / 1.2.0 |
| VoodooI2C / VoodooI2CHID | 2.9.1 正式版套件 |

触控板配置依赖 LegionI2CArrowLake 和当前 VoodooI2C 提供的控制器类，请一起保留。配置已通过 OpenCore 1.0.9 的 `ocvalidate` 校验。更新后的 EFI 尚未在 macOS 中做启动验证。
