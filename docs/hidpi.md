# 从A地的 27 寸 2K 换到B地的 27 寸 4K，怎么让字一样大？

在A地，宽 1280 点的窗口刚好占半屏。到B地接上同样大的小米 4K 显示器（Mi Monitor），选原生分辨率，窗口只占三分之一，菜单栏的字也跟着变小。切到 macOS 标着“默认”的 1920 × 1080 后，字很清楚，可这个窗口又占了三分之二屏。

我最后选了 **2560 × 1440 HiDPI**。窗口重新占半屏，字和图标比默认档小约 25%，显示器仍收到 **3840 × 2160、60 Hz** 的信号。

![同一个 1280 点宽的窗口在A地的 2K 屏上占一半，在B地的 4K 原生、默认 HiDPI 和调整后的 HiDPI 下分别占三分之一、三分之二和一半](images/hidpi-27.svg)

## 两地怎么选

两块屏都是 27 英寸、16∶9。这里的 2K 指 2560 × 1440（QHD）。在同一应用、相同字号和缩放比例下，决定窗口实际宽度的是它占屏幕的比例。

| 使用场景 | macOS 界面大小 | 相对A地的字和图标大小 | 取舍 |
| --- | --- | ---: | --- |
| A地 · 2K 原生 | 2560 × 1440 | 100% | 日常参照 |
| B地 · 4K 原生 | 3840 × 2160 | 约 67% | 桌面宽，字偏小 |
| B地 · 4K 默认 HiDPI | 1920 × 1080 | 约 133% | 整数缩放，字清楚，窗口偏大 |
| **B地 · 4K 调整后** | **2560 × 1440 HiDPI** | **100%** | **布局接近A地，保留 4K 输出** |

以默认档为例，窗口宽度从 1280 / 1920 变成 1280 / 2560，所以调整后的宽度是原来的 75%。这些比例按屏幕尺寸和逻辑分辨率计算，实际观感还受观看距离、字体和应用缩放影响。

## 我在 macOS 和 OpenCore 里改了什么

先到 **系统设置 → 显示器**，选中要调的那块屏。需要时到“高级”打开“以列表显示分辨率”，再查看所有分辨率。[Apple 的 Tahoe 操作说明](https://support.apple.com/zh-cn/guide/mac-help/mchl86d72b76/26/mac/26)也列出了黑屏时的恢复方法。

**如果已经有 2560 × 1440 HiDPI，直接选它，跳到下面的验证步骤。** 同名的普通模式只有 2560 × 1440 个绘制像素。列表没有明确标注 HiDPI 时，可以用下方的只读命令区分。

### 这台机器为什么还要改引导

本机是 [Lenovo 3785](../README.md)，运行 macOS Tahoe 26.7.3、OpenCore 1.0.9，RTX 4070 Ti SUPER 使用额外安装的 NullMoth NVRMFB 3.4.1。起初已经有 1920 × 1080 HiDPI，但 2560 × 1440 只有普通模式。

- **默认档**将宽高各放大 2 倍绘制，1920 × 1080 刚好对应 3840 × 2160。
- **目标档**需要先画出 5120 × 2880，再缩到面板的 3840 × 2160。这样能保留熟悉的工作区，但多了一次缩放，绘制开销和锐度也会与默认档有差别。

本机驱动的 `IOFBScalerInfo` 原先报告缩放缓冲上限为 3840 × 3840，目标宽度 5120 超出上限。我查了随驱动安装的 `/Library/NullMoth/nullmoth-setup.sh` 中 `--hidpi` 的说明，在测试 U 盘的 OpenCore 里加了 `nvfbhidpi=1`。重启后上限变成 7680 × 7680，目标档随之出现。这里的上限描述驱动能容纳的画面尺寸，显示器仍是 4K。

> 这个参数只针对本机所用的 NullMoth 驱动。普通 Mac 无需照搬。仓库的 [V2 下载包](https://github.com/s17765152890-gif/Hackintosh-2-i7-14650HX-RTX4070TiSUPER/releases/tag/V2) 保持原样，未预加此参数，也不含 NVIDIA 系统驱动。

### 我实际采用的顺序

1. **先保留能启动的内置 EFI。** 备份测试 U 盘的完整 EFI，确认它和内置盘是两个不同的设备。只编辑 U 盘的 `EFI/OC/config.plist`。
2. **追加一个参数。** 找到 `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`，在已有字符串末尾加一个空格和 `nvfbhidpi=1`，保留其余参数。用 `plutil -lint` 和同版本的 `ocvalidate` 检查。没有直接改写当前系统的 NVRAM，没有安装额外的显示器工具或 EDID 覆盖文件。
3. **从 U 盘的 OpenCore 启动原 macOS 系统卷。** 核对启动来源和参数后，我用 CoreGraphics 筛选 2560 × 1440、绘制 5120 × 2880、60 Hz 的模式，先临时切换，确认输出正常再保存。只按宽高选，很容易误选同名的普通模式。
4. **验证后再迁移。** 备份 MX500 的 OCBOOT 分区内的 EFI，比较后发现只差一个启动参数。只更新内置的 `config.plist`，重新校验并回读文件，保留测试 U 盘。没有覆盖 Windows 引导。

### 可选补丁 · 仅适用于本仓库的 V2 配置

[查看单行差异 hidpi-v2.patch](hidpi-v2.patch)。如果你已经手动追加过参数，跳过这一步。若使用其他 EFI，请保留自己的启动参数，别整行照抄。

在本仓库的**测试副本**根目录运行下面两行。第一行只检查补丁能否匹配，成功后第二行才会修改副本。遇到冲突时停下检查原参数。

```sh
git apply --check docs/hidpi-v2.patch &&
git apply docs/hidpi-v2.patch
```

按[使用前的说明](../README.md#使用前)准备本机身份并重新校验。补丁会改变配置文件的哈希值，原始下载校验应在修改前完成。要在同一副本中撤销这行改动，运行 `git apply -R docs/hidpi-v2.patch`。公开版副本已通过补丁应用、`plutil`、`ocvalidate` 1.0.9 和反向恢复检查，恢复后与原文件逐字节一致。启动实测使用的是我的本机配置。

## 怎么确认仍在输出 4K

接上B地的 4K 屏时，我分别核对了三个数字。最容易让人误解的是系统报告中的“5K”。

| 检查位置 | 本机结果 | 含义 |
| --- | --- | --- |
| 系统报告的 UI Looks like | 2560 × 1440 | 界面能放下多少内容 |
| CoreGraphics 绘制像素 | 5120 × 2880 | 宽高各 2 倍，确认 HiDPI |
| 显卡输出时序 NVRMTiming | 3840 × 2160 @ 60 Hz | 送到显示器的实际信号 |

终端里可以先看系统报告。下面的命令只筛选分辨率相关行，启动参数检查仅适用于上述驱动。

```sh
LC_ALL=C system_profiler SPDisplaysDataType 2>/dev/null | grep -E 'Resolution:|UI Looks like:|分辨率|看起来像'
sysctl -n kern.bootargs | tr ' ' '\n' | grep -x 'nvfbhidpi=1'
```

如果装了 Xcode 或命令行工具，可以用这段 Swift 同时查看各屏的界面尺寸和绘制像素。它只读取当前模式。

```sh
swift - <<'SWIFT'
import AppKit
for screen in NSScreen.screens {
    guard let number = screen.deviceDescription[NSDeviceDescriptionKey("NSScreenNumber")] as? NSNumber,
          let mode = CGDisplayCopyDisplayMode(number.uint32Value) else { continue }
    print(screen.localizedName, "界面", mode.width, "×", mode.height,
          "绘制", mode.pixelWidth, "×", mode.pixelHeight,
          "缩放", screen.backingScaleFactor)
}
SWIFT
```

本机读到 `Mi Monitor 界面 2560 × 1440 绘制 5120 × 2880 缩放 2.0`。如果绘制也显示 2560 × 1440，就选到了普通模式。要核对线缆传输的信号，最直观的是打开显示器自身菜单里的输入信息。本机通过驱动时序确认，有效画面为 3840 × 2160，像素时钟 594 MHz，含消隐的总时序为 4400 × 2250，算得刷新率为 60 Hz。

## 回到A地或恢复原设置

- 回到A地接 27 寸 QHD 屏时，先检查是否为原生 2560 × 1440，再按那块屏的能力确认刷新率。B地这块屏的 60 Hz 只适用于本次测试。
- 在家觉得字小，重新选 1920 × 1080（默认 HiDPI）即可。切换后若黑屏，先等 15 秒，仍未恢复就按 Esc。
- 要撤销引导改动，先切回默认档，再从相应 EFI 的 `boot-args` 中移除这次追加的参数，校验后重启。若无法启动，用保留的可启动介质恢复对应的备份。

**本次验证范围（2026 年 12 月 19 日）**　U 盘引导后完成切换、保存和复测。MX500 写入后通过 OpenCore 校验，48 个启动引用均存在，本机 EFI 的 124 个文件逐一回读，与测试 U 盘的 SHA-256 清单一致。拔掉 U 盘后的内置启动、回到A地重新接屏及长期睡眠唤醒尚未复测。这里的文件数对应本机私有 EFI，公开脱敏版另有自己的[校验表](../SHA256SUMS)。
