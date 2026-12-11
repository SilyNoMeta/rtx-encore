# 兼容性

NVIDIA 621.47：自 2.5.2 起支持，覆盖范围与 621.40 相同：RTX 20（DirectX 12）和 RTX 30/40/50 上的 Smooth Motion，以及实验性 XeSS/XeFG Tensor Cores。驱动文件已离线检查，并已在 RTX 4090（621.47）上探测 Smooth Motion 驱动路径；游戏内验证仍待完成。

NVIDIA 621.35 与 621.40：自 2.5.1 起支持，覆盖范围与 621.24 相同：RTX 20（DirectX 12）和 RTX 30/40/50 上的 Smooth Motion，以及实验性 XeSS/XeFG Tensor Cores。驱动文件已离线检查，并已在 RTX 4090（621.40）上探测 Smooth Motion 驱动路径；游戏内验证仍待完成。

NVIDIA 621.14：Smooth Motion 现已接受 RTX 20（DirectX 12）和 RTX 30 上的精确驱动文件；RTX 40/50 保留原生驱动路径。实验性 XeSS/XeFG Tensor Cores 也允许此驱动。兼容性检查仅针对驱动文件进行，未安装驱动。621.14 的游戏内验证仍待完成，不代表支持未知驱动。

*[English](COMPATIBILITY.md) · [Français](COMPATIBILITY.fr.md)*

这些说明记录测试和观察结果，并非兼容性认证。游戏更新、其他驱动或其他模组都可能改变结果。

## Intel XeSS 与 XeFG（实验性）

XeFG 不能为所有游戏添加帧生成。更高倍率取决于获准的 Intel 运行库和完整游戏配置；X5/X6 仍属实验性，本测试版没有建立 X6 游戏支持证明。请求倍率、依赖已安装或生成帧计数，都不能测量实际显示内容或物理延迟。在 XeFG 测试中启用 NR 或 Smooth Motion，并不能证明这些组合已获认证。

[Intel XeSS 与 XeFG（实验性）](INTEL-ENGINES.zh-CN.md)

## 显卡

| 显卡 | 帧生成 | Smooth Motion | Neural Rendering | Fast super resolution |
| :--- | :--- | :--- | :--- | :--- |
| RTX 40 | 支持。已在 RTX 4090 上测试 DirectX 12 和 Vulkan。 | 由 NVIDIA 提供 | 支持 | 未启用 |
| RTX 30 | 支持。已在 RTX 3070 Ti Laptop 上测试 DirectX 12。 | 支持（需使用下文列出的驱动） | 支持 | DirectX 12，已在 RTX 3070 Ti Laptop 上测量。见[下文](#dlss-超分辨率版本)。 |
| RTX 20 | 实验性：尚未在真实 RTX 20 显卡上验证。 | 从 1.3.0 起实验性支持：621.01 / 621.14 / 621.24 / 621.35 / 621.40 / 621.47 / DX12，可选 V1/V2 | 实验性 | 未启用 |

RTX 20 需要模组 **1.3.0**、**621.01 / 621.14 / 621.24 / 621.35 / 621.40 / 621.47** 驱动和 **DirectX 12**；可按游戏选择 V1/V2。

RTX Encore 面向 RTX 20、30 和 40。不支持 GTX 显卡及其他厂商的显卡。

## 图形 API

| 功能 | DirectX 11 | DirectX 12 | Vulkan |
| :--- | :---: | :---: | :---: |
| X2 至 X6 帧生成 | — | ✅ | ✅（RTX 20 和 RTX 30 上为实验性） |
| UI assist | — | ✅ | — |
| Fast super resolution（RTX 30） | — | ✅ | — |
| Smooth Motion（RTX 30） | ✅ | ✅ | ✅ |
| Neural Rendering | 🧪 | 🧪 | 🧪 |
| [NR 最终画面模式](NEURAL-RENDERING.zh-CN.md#present-模式) | 🧪 （游戏自带 DLSS 或兼容的 NIS/FSR 1，支持兼容的 DirectX 11 on 12 和 Encore 帧生成） | 🧪 （游戏自带 DLSS，支持兼容的帧生成和独立 HUD） | 🧪 （游戏自带 DLSS，支持兼容的帧生成和独立 HUD） |
| [没有 DLSS 的游戏](GAMES-WITHOUT-DLSS.zh-CN.md)：DLSS 或 XeSS 超分辨率、Neural Rendering | 🧪 | 🧪 | 🧪 |
| [没有 DLSS 的游戏](GAMES-WITHOUT-DLSS.zh-CN.md)：帧生成 | 🧪 DLSS FG 或 XeFG，X2 至 X6 | 🧪 DLSS FG 或 XeFG，X2 至 X6 | 🧪 DLSS FG 或 XeFG，X2 至 X6 |
| 菜单和叠加层 | ✅ | ✅ | ✅ |

最终画面一行列出实验性软件路径，仍待实际游戏验证。Smooth Motion、NIS 和独立 HUD 图层的限制见 [最终画面指南](NEURAL-RENDERING.zh-CN.md#present-模式)。

Vulkan Neural Rendering 接受 RTX 20、RTX 30、RTX 40 和 RTX 50。使用官方构建在真实 RTX 20、RTX 40 和 RTX 50
显卡上的 Vulkan 验证仍待完成；见 [Neural Rendering](NEURAL-RENDERING.zh-CN.md)。

不支持 DirectX 9 和 OpenGL 游戏。

## DLSS 帧生成版本

帧生成支持游戏的以下 `nvngx_dlssg.dll` 版本：

`310.1.0` · `310.2.0` · `310.2.1` · `310.3.0` · `310.4.0` · `310.5.0` · `310.5.2` · `310.5.3` · `310.6.0` ·
`310.7.0` · `310.7.128` · `310.7.129` · `310.8.0` · `310.9.0` · `310.9.1` · `310.9.16`

- 其他版本保持原样，游戏继续使用自己的帧生成。
- **310.9.0 和 310.9.1** 保留现有画质支持和 Fast frame generation。RTX 20 用户应使用通过资格检查的
  310.9.0、310.9.1 或 310.9.16 文件。
- **310.9.16** 是 NVIDIA 应用测试版下载的文件，也是 Streamline SDK 2.14.16 附带的文件（两者均被接受，功能相同），也是唯一提供帧生成预设 C 的版本。**A/B 使用 Normal；选择 C 后重启游戏即可自动启用 Lite。**
  Fast frame generation 对每个预设都保持独立。Normal 支持两种防撕裂调节。Lite 在 DirectX 12 和 Vulkan 下
  支持符合条件的 GeForce RTX 20、30、40 和 50 系列 GPU 使用“精细”保护。Lite 不支持界面重组，快速帧生成仅使用适合 Lite 的优化。
  这些新增功能已通过本地检查，尚待游戏内验证；尚未测得 Lite 的性能增益。
- 游戏的其他 DLSS 文件（超分辨率、光线重建等）可以使用任意版本。

## DLSS 超分辨率版本

**Fast super resolution (RTX 30)** 适用于游戏中版本为 **310.9.x** 的 `nvngx_dlss.dll`，推荐 **310.9.16**。它要求预设为 **M** 或 **L**。其他任何版本，以及未被识别的游戏，都会保留 NVIDIA 原有的超分辨率，且不显示任何信息。见[超分辨率](SUPER-RESOLUTION.zh-CN.md#fast-super-resolution-rtx-30)。

## Streamline 版本

Streamline 的支持范围因功能而异。已离线检查从 1.0.0 到 2.14.1 的可用 Windows x64 SDK，
包括已发布的生产版和开发版文件。这不等于对每一种 SDK、游戏和驱动组合进行了游戏内验证。

| 功能 | 已检查的范围与限制 |
| :--- | :--- |
| Streamline 控制 | 需要 Streamline 2.x；不支持 Streamline 1.x 接口。 |
| X2 以上的固定 MFG | 已在公开 SDK 2.7.2、2.7.30、2.7.32、2.8.0、2.9.0、2.10.0、2.10.3、2.11.1、2.12.0 和 2.14.1 的文件，以及 NVIDIA 应用测试版下载的 2.14.16 文件中识别。更早的 SDK 未获这些倍率的资格确认。还需要受支持的 DLSS 帧生成文件。 |
| 原生动态 MFG 扩展 | 官方 Streamline 2.11.1、2.12.0、2.14.1、2.14.16 生产版文件通过离线资格检查。帧节奏因版本而异，仍需各游戏验证。其他构建保留自身原生能力。 |
| Encore 自适应 MFG（DX12） | 官方生产版与开发版：2.7.2, 2.7.30, 2.7.32, 2.8.0, 2.9.0, 2.10.0, 2.10.3。仅 X2–X4，即使开启实验性 X5/X6 也不例外。需要兼容的游戏集成，部分旧集成仍不支持。已离线检查，尚待游戏内确认。 |
| 界面重组覆盖 | 2.11.1、2.12.0、2.14.1、2.14.16 生产版文件通过本地资格检查。明确的开/关请求保持优先；未指定时保留现有选择。仍需游戏提供可用的界面数据，2.14.16 尚待游戏内验证。其他构建保留自身处理方式。此功能与 UI assist 独立。 |
| Reflex 帧率上限 | DLL 版本 2.1.1–2.14.1，以及 2.14.16；见[菜单和叠加层](MENU-AND-OVERLAY.zh-CN.md#建议的-reflex-帧率上限)。 |

本次检查没有找到 2.13 或 2.14.0 的公开 SDK 标签。仅凭中间版本号不能确认所有功能均受支持。
请保留游戏原有的整套 Streamline 文件；这些说明不建议单独替换其中的文件。

**请在菜单中逐项查看功能可用状态。** Streamline 2.14.16 和 DLSS-G 310.9.16 新增支持尚待游戏内验证。旧版可用功能较少；未经检查的新版本不会自动受支持。请保持 Streamline 文件版本匹配，并确认与游戏兼容。SR/RR 预设仍取决于各自 DLL 和驱动；Neural Rendering 明确要求 310.8.0 或 310.9.16。

**DirectX 11：** 不提供 DLSS MFG 或动态模式。独立的 Smooth Motion 路径仅支持 X2，无法切换 X3/X4，仍需满足显卡与驱动要求。

## Smooth Motion 驱动

RTX 30 上的 Smooth Motion 仅接受 NVIDIA 驱动 **621.47**、**621.40**、**621.35**、**621.24**、**621.14**、**621.01**、**620.12**、**617.42**、**617.14**、**616.92**、**616.64** 和 **591.86**。
**617.14** 和 **621.01** 已在游戏中验证。见 [Smooth Motion](SMOOTH-MOTION.zh-CN.md)。

## Neural Rendering 文件

Neural Rendering 需要 NVIDIA 的 `nvngx_dlssnr.dll` **310.8.0** 或 **310.9.16**，由你自行提供，或由 [RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub) 获取。
见 [Neural Rendering](NEURAL-RENDERING.zh-CN.md)。

## 游戏说明

| 游戏 | API | 说明 |
| :--- | :---: | :--- |
| Cyberpunk 2077 | DX12 | 在 RTX 3070 Ti Laptop 上测试了帧生成。可作为 `version.dll` 或 `.asi` 插件运行；见[安装](INSTALLATION.zh-CN.md#cyberpunk-2077)。 |
| Black Myth: Wukong（黑神话：悟空） | DX12 | 在 RTX 4090 上测试了帧生成。用户确认 NR 运行。 |
| No Man's Sky | Vulkan | 在 RTX 4090 上测试了帧生成。**请关闭 Automatic UI recomposition**：它在此游戏的镜头移动中造成双重轮廓。用户确认了 1080p 和 1440p 下 NR 与帧生成 X2 一起运行。用 XeFG 替换游戏的 DLSS 帧生成已在 HDR10 下以 X4 测试，且安装了 ReShade 6.8（2.0.0）；游戏使用 **DLAA** 时 XeFG 不生成任何帧：请选择 DLSS 质量模式。XeSS Super Resolution 自 2.0.0 起可运行。 |
| PEAK | DX12, DX11, Vulkan | 没有 DLSS。[没有 DLSS 的游戏](GAMES-WITHOUT-DLSS.zh-CN.md)已在 RTX 4090 上于三种 API 中测试：DLAA、1440p 放大到 4K、Neural Rendering、DLSS 帧生成 X2 和 X4（DX12、Vulkan）、XeFG X4（DX12 带 Tensor Cores、Vulkan）和 X2（DX11）。Unity：低于屏幕分辨率时请选择**窗口化**，不要选择全屏窗口。 |
| The Sims 4 | DX11 | 没有 DLSS。XeFG X2 和 X3 已在 RTX 4090 上以独占全屏测试，显示为无边框窗口，在 144 Hz 屏幕上超过 144 FPS（2.0.0）。 |
| The Elder Scrolls V: Skyrim Special Edition | DX11 | 没有 DLSS。XeFG X3 至 X6 已在 RTX 4090 上测试（2.0.0）。 |
| Football Life 2027 | DX11 | 没有 DLSS。DLAA、1440p 放大到 4K 和 Neural Rendering 已在 RTX 4090 上以 HDR 测试（2.0.0）。使用 RTX Encore 1.6.0 及更早版本时启动即关闭：2.0.0 已修复。 |
| DOOM: The Dark Ages | Vulkan | 在 RTX 4090 上测试了帧生成。无论模组设置如何，游戏都保留自己的界面处理选择。 |
| Starfield | DX12 | 开启 UI assist 时可运行；根据用户报告修复了读取存档时的崩溃。搭配 Luma 2.0（原生 HDR）时，镜头移动中生成的帧会呈现带红色和青色边缘的浮雕效果，与 RTX Encore 的最新改动无关：请关闭 Luma 或其 HDR 输出。 |
| Star Wars Outlaws | DX12 | 完整版游戏（Ubisoft Connect）在附加 RTX Encore 菜单时会在启动时关闭。**请在 `rtx-encore.jsonc` 中设置 `"disableInGameMenu": true`**，或在 [RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub) 中应用该游戏的社区配置。不使用菜单时，游戏可以启动并使用最高 X4 的帧生成（两位用户报告）；请在文件中或通过 Hub 更改设置。试玩版可以正常使用菜单。 |
| The Witcher 3 | DX12 | 游戏构建 25575366 和 25646871 支持兼容的光线追踪毛发；见[菜单和叠加层](MENU-AND-OVERLAY.zh-CN.md#其他控制)。 |
| Manor Lords | DX12 | 在 RTX 30、驱动 617.14 上观察到 Smooth Motion 运行。 |
| Shadows of Doubt | DX11 | 在 RTX 30、驱动 617.14 上观察到 Smooth Motion 运行。用户确认 NR 运行。 |
| Enshrouded | Vulkan | 在 RTX 30、驱动 617.14 上观察到 Smooth Motion 运行。用户确认 NR 运行。 |
| Bodycam、Palworld、Portal with RTX、Star Wars Zero Company | — | 用户确认 NR 运行。 |

欢迎通过 [issue](https://github.com/SilyNoMeta/rtx-encore/issues) 报告其他游戏中的观察结果：
游戏、图形 API、显卡、驱动，以及哪些功能可用或不可用。

## 其他工具

| 工具 | 说明 |
| :--- | :--- |
| ReShade、Special K | 保留它们自己的 `dxgi.dll`，给 RTX Encore 选择其他名称。菜单不需要 ReShade。 |
| DXVK | 不要把 RTX Encore 命名为 `dxgi.dll`：DXVK 提供该文件。菜单会绘制在它的 Vulkan 输出中。 |
| OptiScaler | 有用于特定配置的专用选项：见[帧生成](FRAME-GENERATION.zh-CN.md#平滑-x3--x4)。 |
| Cyber Engine Tweaks、RED4ext | 保留它们自己的文件名。 |
| NVIDIA Profile Inspector | 在 **Game decides** 模式中遵循它设置的倍率。 |

## 反作弊和在线游戏

RTX Encore 在游戏进程内加载。带有反作弊保护的游戏可能拒绝启动或标记账号。请勿在这些游戏中使用。
