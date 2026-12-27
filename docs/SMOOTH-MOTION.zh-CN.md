# RTX 20 / RTX 30 / RTX 40 / RTX 50 上的 Smooth Motion

NVIDIA 621.47：自 2.5.2 起支持，覆盖范围与 621.40 相同：RTX 20（DirectX 12）和 RTX 30/40/50 上的 Smooth Motion，以及实验性 XeSS/XeFG Tensor Cores。驱动文件已离线检查，并已在 RTX 4090（621.47）上探测 Smooth Motion 驱动路径；游戏内验证仍待完成。

NVIDIA 621.35 与 621.40：自 2.5.1 起支持，覆盖范围与 621.24 相同：RTX 20（DirectX 12）和 RTX 30/40/50 上的 Smooth Motion，以及实验性 XeSS/XeFG Tensor Cores。驱动文件已离线检查，并已在 RTX 4090（621.40）上探测 Smooth Motion 驱动路径；游戏内验证仍待完成。

NVIDIA 621.14：Smooth Motion 现已接受 RTX 20（DirectX 12）和 RTX 30 上的精确驱动文件；RTX 40/50 保留原生驱动路径。实验性 XeSS/XeFG Tensor Cores 也允许此驱动。兼容性检查仅针对驱动文件进行，未安装驱动。621.14 的游戏内验证仍待完成，不代表支持未知驱动。

*[English](SMOOTH-MOTION.md) · [Français](SMOOTH-MOTION.fr.md)*

Smooth Motion 是 NVIDIA 驱动的插帧功能：在 DirectX 11、DirectX 12 和 Vulkan 游戏中，它会在两个渲染帧之间
插入一帧，**包括没有 DLSS 的游戏**。RTX Encore 让 RTX 30 显卡也能使用它。

> [!NOTE]
> 该功能默认关闭。它与 DLSS 帧生成相互独立：两者可以分别用于不同的游戏，也可以在同时具备两者的
> 游戏中一起使用。

## 要求

- 一块 **RTX 30** 显卡，或搭配 RTX Encore **1.4.5 或更高版本**的 **RTX 40 / RTX 50**。RTX 40/50 使用驱动原生引擎，可通过 Hub 或游戏内菜单的同一 Smooth Motion 开关启用。从 RTX Encore 1.3.0 起实验性支持 RTX 20，详见下文。
- NVIDIA 驱动必须恰好是以下版本之一：**621.47**、**621.40**、**621.35**、**621.24**、**621.14**、**621.01**、**620.12**、**617.42**、**617.14**、**616.92**、**616.64** 或
  **591.86**。
  617.14 和 621.01 已在游戏中得到验证。使用其他任何驱动时，该功能保持关闭并说明原因；RTX Encore 的其余功能
  照常工作。

## 开启方法

1. 打开菜单（**Insert**），进入 **Frame rate** 选项卡的 **Smooth Motion** 部分。
2. 开启 **Smooth Motion**。
3. 把 **Graphics API** 设为游戏实际使用的 API：Direct3D 12、Direct3D 11 或 Vulkan。它不一定是引擎给人的
   印象中的那个；可以在 [PCGamingWiki](https://www.pcgamingwiki.com/) 的游戏页面上查到。
4. 重启游戏。

菜单顶部的 **Smooth Motion** 标签会显示状态。“Driver prepared”表示驱动已就绪；仅凭这一点并不能确认插值帧
已经显示出来。请用能测量显示帧数的工具（例如 NVIDIA FrameView）检查结果。

FPS 计数器按 **2 倍**估算 Smooth Motion 输出，并显示 `2x sm`（例如 `148/74 fps 2x sm`）。这是估算值，并非对实际显示插值帧的测量。

## Low Latency（实验性）

从 2.8.0 起，**Smooth Motion Low Latency**（`smoothMotionLowLatency`，默认关闭）可拉开 DirectX 12 成对帧的间隔，而不延迟第一帧。需重启游戏。

## RTX 20

RTX 20 需要 **NVIDIA 621.01 / 621.14 / 621.24 / 621.35 / 621.40 / 621.47** 驱动和 **DirectX 12** 游戏。从 1.5.1 起，RTX 20 始终使用
V2（用户反馈中速度更快的版本），不再需要选择版本。旧配置文件中残留的
`smoothMotionTuringVariant` 会被忽略。此变更不影响 RTX 30、40 或 50。

## 已观察到的结果

| API | 游戏 | 报告的结果 |
| :--- | :--- | :--- |
| DirectX 12 | Manor Lords | 游戏限制在 60 FPS 时显示 120 FPS |
| DirectX 11 | Shadows of Doubt | 游戏限制在 60 FPS 时显示 120 FPS |
| Vulkan | Enshrouded | 插值帧正常显示，游戏的 NVIDIA 配置文件设为 Off |

这些是少数用户在 617.14 驱动下的观察结果；Enshrouded 也已在 621.01 驱动下得到确认。它们并不保证在其他游戏中的兼容性、延迟或画质。

## 在叠加层中

| 示例 | 含义 |
| :--- | :--- |
| `148/74 fps sm` | 使用 Smooth Motion 的估算输出 / 游戏的帧率 |
| `296/74 fps 2x+sm` | DLSS 帧生成 X2，再加 Smooth Motion |

Smooth Motion 的数值是估算值：驱动可能暂停插帧，而且叠加层并不测量屏幕实际接收到的内容。只有在驱动开始
插帧之后才会显示该数值；在此之前，叠加层只显示游戏的帧率，并附带下列提示之一，菜单也会显示相同的状态和
处理方法：

| 提示行 | 含义 |
| :--- | :--- |
| `SM OFF: SET GRAPHICS API TO VULKAN` | 游戏使用 Vulkan 呈现，而 **Graphics API** 设为 Direct3D |
| `SM NOT RUNNING: NO DRIVER MODULE LOADED` | 驱动已就绪，但尚未开始插帧 |

## 被驱动排除的 Vulkan 游戏

在 Vulkan 游戏中，NVIDIA 驱动会按游戏决定是否允许 Smooth Motion 运行。开启 Smooth Motion 并把
**Graphics API** 设为 Vulkan 后，RTX Encore 会解除这一按游戏的限制：即使驱动配置文件排除了某个游戏，
Smooth Motion 也会运行。为此不再有单独的设置。

> [!WARNING]
> NVIDIA 排除某个游戏可能是有原因的。在这类游戏中，Smooth Motion 可能产生意外结果：鼠标指针重影、画面瑕疵或
> 崩溃。如果游戏表现异常，请为该游戏关闭 Smooth Motion。

如果 Smooth Motion 在某个 Vulkan 游戏中仍未启动，说明它无法在该游戏中运行。

## 如果不起作用

- **菜单提示驱动不受支持**：请安装上述版本之一。
- **游戏中没有任何变化**，或菜单显示 **Wrong API** 或 **Not running**：检查 **Graphics API** 的选择，并在
  每次修改后重启游戏。模拟器通常使用 Vulkan。
- **Vulkan**：尝试在 NVIDIA 应用的游戏配置文件中把 Smooth Motion 设为 Off。另请参阅
  [被驱动排除的 Vulkan 游戏](#被驱动排除的-vulkan-游戏)。
- 提交 issue 时请附上菜单的报告（**System** 选项卡，**Copy**）。
