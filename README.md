# 我的第二台黑苹果 · Lenovo 3785

**macOS Tahoe 26.7.3 (25G342) · OpenCore 1.0.9 DEBUG · Intel Core i7-14650HX · RTX 4070 Ti SUPER**

**下载完整 EFI**　选择绿色的 Code 按钮 → Download ZIP · [浏览 EFI](EFI/) · [组件与版本](COMPONENTS.md) · [文件校验表](SHA256SUMS)

**V2 · 外置 U 盘实测版**　AX201 可通过 macOS 菜单栏连接 Wi-Fi，Finder 与 iPhone 已完成双向隔空投送。本版基于外置启动盘，内置 EFI 和 Windows 引导保持原样。

> **先看显卡依赖。** 本机通过额外安装的 NullMoth 系统组件驱动独显。EFI 内含 NMTrust 和配套引导设置，未包含 macOS 系统卷上的 NVIDIA 驱动。只复制这份 EFI 无法复现下面的 Metal 4 和双屏输出。公开版已清除机器身份，使用前必须填写自己的参数。

## 硬件清单

| 部件 | 本机配置 | 核对信息 |
| --- | --- | --- |
| 主机与主板 | Lenovo 90XF 系列，主板 3785 | 原厂 SMBIOS 与 PCI 子系统信息 |
| 芯片组 | [Intel HM770](https://cdrdv2-public.intel.com/743835/743835-004.pdf#page=23) | LPC 控制器 `8086:7A0C` |
| 处理器 | [Intel Core i7-14650HX](https://www.intel.com/content/www/us/en/products/sku/235996/intel-core-i7-processor-14650hx-30m-cache-up-to-5-20-ghz/specifications.html) | 8P + 8E，16 核 24 线程，最高 5.2 GHz。macOS 当前报告 8 个物理核心、24 个逻辑 CPU |
| 内存 | Samsung 32 GB，16 GB × 2 | DDR5-5600，双通道插槽各一条 |
| 独立显卡 | NVIDIA GeForce RTX 4070 Ti SUPER，16 GB | 联想子系统，`10DE:2705`，系统报告 PCIe ×8 |
| 核显 | Intel 集成显卡 | 本配置使用 `-wegnoigpu`，显示器接独显 |
| 有线网络 | Realtek RTL8125 系列 2.5GbE | `10EC:8125`，RTL812xLucy |
| 无线网络 | Intel Wi-Fi 6 AX201 160 MHz | `8086:7A70`，子系统 `8086:0074`，ForbiddenItlwm 0.7.0-beta.4（Tahoe） |
| 蓝牙 | Intel USB 蓝牙控制器 | `8087:0026`，IntelBluetoothFirmware、BlueToolFixup、BTLEAdvFixup 0.9.13 |
| 板载音频 | Realtek ALC897 | NMXAudio 枚举出前后面板模拟音频 |
| USB 音频 | MV-SILICON KPods SE | 默认输入、输出，48 kHz |
| 主显示器 | Lenovo Y27q-30 | 2560 × 1440，120 Hz，横屏 |
| 副显示器 | G4Q E | 1440 × 2560，120 Hz，旋转 270° |
| 输入设备 | VGN V98 Pro V2 2.4G、Rapoo Gaming Device、AI Micro | USB 枚举。未公开设备地址和序列号 |

电源、散热器及机箱的具体规格未从系统中可靠读出。

### 存储与双系统

| 磁盘 | 接口与容量 | 用途 |
| --- | --- | --- |
| Crucial MX500 · CT500MX500SSD1 | SATA 6 Gb/s，500 GB | macOS APFS，独立 512 MiB EFI 分区 |
| YMTC YMSS2CB08D25MC | NVMe，1 TB，16 GT/s ×4 | Windows、独立 Windows EFI 和共享分区 |
| ZHITAI TiPlus5000 | NVMe，1 TB，8 GT/s ×4 | 两个 NTFS 数据分区 |
| WD Purple WD43PURZ | SATA 6 Gb/s，4 TB | NTFS 数据盘 |

四个 NTFS 数据分区由 macOS 端的 macFUSE 和 NTFS-3G 挂载。自动挂载脚本含本机分区标识，未随 EFI 发布。Windows 系统卷保持只读。

## 实测范围

- **引导**　2026 年 12 月 16 日，本机从 U 盘成功启动 Tahoe。公开脱敏副本通过静态检查，未经独立启动验证。
- **图形**　系统报告 Metal 4，两台显示器同时在线，均为 120 Hz。系统已加载 NVRM、NVRMFB、NVRMAGDC、NVAccel 3.4.1，另装有 NMTrustList 及 NMXAudio 1.0.0。此处仅记录本机环境，不代表其他系统版本或所有图形应用均兼容。
- **隔空投送**　使用 [Tahoe 发行包](https://github.com/retropineaple/ForbiddenItlwm/releases/tag/v0.7.0-beta.4) 和 `-btleadv`。最初能互相发现，但发送超时。将 Mac 的 Wi-Fi 关闭约 3 秒再打开，联网后从 Mac 发出约 1 MB 的文件，再从 iPhone 回传，两个方向均有成功记录。空闲后及多次重启的稳定性待验证，参见 [上游问题 #45](https://github.com/retropineaple/ForbiddenItlwm/issues/45)。
- **iPhone 镜像**　本机没有 T2，预配对超时，未实现交互控制。参见 [Apple 系统要求](https://support.apple.com/en-us/120421)。
- **其他功能**　蓝牙已开启。接力、模拟音频所有端口、睡眠唤醒及外设重连未逐项验收。
- **USB**　使用 USBToolBox 和 UTBDefault。换主板或外设后，请重新核对端口映射。

## 使用前

1. 备份自己的 EFI，保留可启动的救援 U 盘。下载后先在测试 U 盘上使用仓库内的 `EFI` 目录，保留 `BOOT` 和 `OC` 两个子目录。避免覆盖 Windows Boot Manager。
2. 在修改前，从解压后的仓库根目录运行 `shasum -a 256 -c SHA256SUMS`。公开版包含 122 个 EFI 文件，已通过同版本 `ocvalidate` 静态检查。
3. 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 等工具准备自己的 MacPro7,1 身份。编辑 [config.plist](EFI/OC/config.plist) 中的 `PlatformInfo → Generic`，替换 `SystemSerialNumber`、`MLB`、`SystemUUID` 和 6 字节 `ROM`。这些占位值不可用于登录 Apple 服务。
4. 核对 ACPI、USB、显卡和网络配置。使用系统 Wi-Fi 菜单连接。保留的 itlwm 和 IntelBTPatcher 已停用，避免分别与 ForbiddenItlwm 和 BTLEAdvFixup 冲突。升级 macOS 前请先核对上游支持的 build，并按上游指引移除蓝牙测试参数。此配置保留 DEBUG 日志和本机专用启动参数，`SecureBootModel` 为 `Disabled`，`csr-active-config` 为 `430A0000`，系统安全设置与默认值有差异。先评估是否适合自己的环境。
5. 使用 [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) 1.0.9 对应的 `ocvalidate` 重新校验。启动菜单中的 **Remove NVIDIA driver** 是移除驱动的维护操作，正常启动请选系统卷。

## 发布范围

发布副本替换了 SMBIOS 身份字段，重置了蓝牙控制器数据，清空了 itlwm 的 Wi-Fi 预设。已排除旧配置备份、AppleDouble 元数据、启动日志、分区镜像、系统报告和个人挂载脚本。请勿在反馈中上传未脱敏的配置或日志。

各第三方组件保留原作者的权利与许可。版本、启用状态和项目链接见 [COMPONENTS.md](COMPONENTS.md)。
