# Neural Rendering

*[English](NEURAL-RENDERING.md) · [Français](NEURAL-RENDERING.fr.md)*

DLSS Neural Rendering（NR）增强 DLSS 超分辨率或 DLAA 生成的画面。RTX Encore 让它在 RTX 20、RTX 30
和 RTX 40 显卡上的 DirectX 11、DirectX 12 和 Vulkan 游戏中运行。
Vulkan 还实验性地接受 RTX 50。使用官方构建在真实 RTX 20、RTX 40 和 RTX 50 显卡上的 Vulkan 验证仍待完成；
接受显卡并不代表画质或性能已经得到验证。

> [!NOTE]
> Neural Rendering 是实验性功能，默认关闭。它需要大量 GPU 时间：见[性能开销](#性能开销)。

各项功能的作用不同：**DLSS 超分辨率**重建游戏画面，**Neural Rendering**改变画面的呈现，**帧生成**添加中间帧。
开启 NR 不会自动开启帧生成。

## RTX Encore 带来的改进

| 改进 | 作用 |
| :--- | :--- |
| **三代显卡** | 在 DirectX 11、DirectX 12 和 Vulkan 游戏中支持 RTX 40、RTX 30，以及实验性的 RTX 20。 |
| **处理更快，画面一致** | NVIDIA 引擎在 RTX 20 和 RTX 30 上默认启用优化，本地参考测试中的输出一致。性能已在 RTX 30 上测量；真实 RTX 20 显卡的验证仍待完成。其中一部分仅适用于 310.8.0：使用 310.9.16 时，网络 A 比使用 310.8.0 时稍慢。 |
| **Fast 精度** | NVIDIA 引擎在 RTX 30 上实测 NR 处理时间约减少 17 %，画面有轻微差异。 |
| **独立的 NR 分辨率** | NR 可在低于屏幕分辨率的尺寸上工作，同时 DLSS 保留自己的渲染分辨率和重建细节。Performance 和 Ultra Performance 减少 NR 工作量，无需降低 DLSS 设置。 |
| **与帧生成配合** | 在兼容的 Post-SR 和 Pre-SR 配置下，NR 处理游戏渲染的帧。另见 [最终画面模式](#present-模式)的限制。 |
| **多遍处理，各有风格** | 一至四遍，每一遍可使用不同的画面风格。 |
| **HDR 游戏** | 支持 HDR，并提供亮度设置。 |
| **后台准备** | NR 准备中或缺少必要的游戏输入时，保留 DLSS 原本生成的画面。 |

需要额外显存的选项默认关闭。

## 实验性Pre-SR与A/B比较

从 2.8.0 起，新配置默认使用**最终画面**；已保存的位置会保留。**Pre-SR**在DLSS Super Resolution之前处理渲染输入，
使用渲染分辨率，支持一至四遍处理，每遍可独立设置模型和外观。
流程条表示请求的顺序；比较前请检查实际模式。Pre-SR 通常使用普通 DLSS SR 和均匀输入，
此模式不支持 DLAA、注视点处理或避免 NR 填充。

游戏启用光线重建（Ray Reconstruction）时，选择 **Pre-SR** 即可试用此组合。
它要求标准 Direct3D 12 路径、受支持的渲染尺寸和深度，以及未经抖动的运动矢量。
使用线性深度时，还需要兼容的相机投影。Direct3D 11、Vulkan、其他求值路径和
RR INT8 模式会保留游戏原有的光线重建输入。输入不兼容或 NR 准备失败时同样会回退。
此组合仍待实际游戏中的 GPU 和画质验证。

在**图像与性能实验室**中，保持可重复的场景和镜头，分别测量 Post-SR、Pre-SR 或
最终画面，然后选择其中两种模式进行比较。每组排除 60 帧预热，收集 240 帧已完成的
源帧。捕获各模式后，启用**检查捕获图像**，使用缩放、并排显示或 A/B 分界线。
Post-SR 和 Pre-SR 在 DLSS 阶段完成已配置的锐化后捕获，不包括游戏随后添加的效果。
最终画面在帧生成和 Encore 菜单之前捕获已处理的游戏画面，包括保留的游戏 HUD
（如有）。导出结果会标明捕获位置。

面板分别显示NR/SR GPU时间、可测量的模型时间、源帧间隔和MiB内存数据。
已跟踪的NR分配、渲染适配器节点0上的进程本地使用量、NVIDIA全局显存使用量
属于不同范围，不可相加。最终画面捕获点不测量 SR GPU 时间。只有能在同一命令流上计时的工作才会显示
NR 和模型的 GPU 时间。最终画面模式下，NR GPU 计时在运动和深度准备完成后开始，
不包含部分路径使用的 Vulkan 或 DirectX 11 数据传输。该计时仅衡量 NR 处理时间。
缺失值保持 **N/D**。D3D11桥接模型的独立时间与完整
私有分配统计不可用。跟踪分配不包含NVIDIA不透明分配，也不代表实际驻留。
全局变化仅供参考，不能证明某一处理顺序节省了显存。

选择游戏目录以外的文件夹，导出JSON、CSV、原始像素、SDR BMP预览与
全分辨率像素查看器`compare.html`。HDR原始像素保留数字格式，预览经过色调映射。
不支持的捕获路径、格式或大小会显示原因。连续捕获来自不同帧；静态图像无法证明
时间稳定性，还应比较镜头运动、遮挡解除和移动细节。可以取消测量，恢复初始模式
不会覆盖后来的手动修改。不可比较的测量组不会显示相对增益。
停止比较后不再添加新测量，已提交的GPU工作按完成状态退役。

<a name="present-模式"></a>

##最终画面模式

在**画质 → Neural Rendering**中开启 **Neural Rendering**，并将**处理顺序**设为**最终画面**。此实验模式在后处理之后、帧生成、Encore 菜单和显示之前处理兼容的游戏画面。如果兼容配置分别提供场景和 HUD，NR 会增强场景并保留 HUD。对已合为一层的画面进行处理时，其中的小字和移动 HUD 元素可能随画面一起变化。

最终画面支持使用游戏自带 DLSS 的兼容 DirectX 11、DirectX 12 和 Vulkan 路径，支持 SDR、10 位 HDR10（PQ）或浮点 scRGB 输出，以及 1 至 4 遍 NR。**中央优先 NR**和**避免 NR 填充**可以同时使用。在 DirectX 11 的兼容 **NIS 或 FSR 1** 配置中，最终画面在空间缩放及其可选抗锯齿之后运行，也可用于没有 DLSS 的游戏。此路径可以为 Encore 添加的兼容帧生成提供源画面。空间缩放引擎仍受窗口模式、格式和缩放比例限制；可选空间抗锯齿需要 SDR。其他由 Encore 添加的放大引擎不在此最终画面路径范围内。DLAA 和光线重建的组合仍待游戏内验证。

- **DirectX 11。** Encore 添加的兼容 XeFG 和 DLSS 帧生成可以使用增强后的源帧。游戏使用 DirectX 12 上的 DirectX 11 创建兼容的 DirectX 11 交换链时，也可使用最终画面。游戏先创建 DirectX 12 交换链、再单独把缓冲区封装给 DirectX 11 的情况不在此范围内。
- **DirectX 12。** 兼容的游戏自带 Streamline DLSS 帧生成可使用完整画面，或使用与原画面匹配的场景及预乘 Alpha 的 HUD，支持 SDR 或 HDR10。HDR10 要求独立的高精度界面纹理。如果画面不符合预期的 HUD 混合方式，最终画面会保留原始色彩。受支持的原生 FSR 配置需要兼容的标准界面合成方式。受支持的原生 XeSS 帧生成配置可使用完整画面，或使用匹配的全尺寸预乘 Alpha 图层，支持 SDR 或 HDR10。原生 XeSS 的 HDR10 路径要求场景、界面和输出使用相同的 RGB10A2 格式。如果界面存储的 2 位 Alpha 无法还原游戏画面，则保留原始画面。Encore 添加的兼容 DLSS 帧生成或 XeFG 也可使用最终画面。DirectX 下使用 Encore 添加的 XeFG 时，请将**HUD / 界面处理**设为**插值**。
- **Vulkan。** 兼容的游戏自带 Streamline DLSS 帧生成和 Encore 添加的 XeFG 可使用完整画面或受支持的独立场景与 HUD 图层。独立图层路径要求全尺寸的预乘 Alpha 界面以及与之匹配的场景。游戏自带的 DLSS 帧生成支持兼容的 SDR、使用高精度界面纹理的 HDR10，以及场景和界面均使用浮点格式的 scRGB。Encore 添加的 XeFG 使用独立图层时要求 SDR，并将 **HUD / 界面处理**设为**游戏图层**。局部图层和仅包含 Alpha 的界面输入不在此范围内。请在启动 Vulkan 游戏前选择**最终画面**。如果在游戏中切换到此模式，包括从 Pre-SR 或 Post-SR 切换，请重启游戏以应用更改。
- **Smooth Motion。**最终画面支持使用指定 NVIDIA 621.14 驱动的部分 DirectX 11 配置，以及兼容的 Encore DirectX 12 路径。RTX 40/50 上原生 DirectX 12 Smooth Motion 和 Vulkan Smooth Motion 不在此范围内。
- **关闭帧生成。** 使用兼容 Streamline DLSS 配置的游戏即使仍提供独立界面输入，也可以使用最终画面。

在 NR 区域的**运动估计**中，选择如何从提交显示的游戏画面估计运动。这会增加 GPU 开销，效果也可能与游戏提供给 DLSS 的运动数据不同。**分辨率 → 渲染**优先以当前画面的游戏渲染尺寸为基准，无法获取时改用输出尺寸。回退到输出尺寸可能增加开销。百分比及自定义缩放均以输出尺寸为基准。请在菜单中检查实时尺寸和**实际模式**。

没有兼容的游戏画面时，系统会保留原始画面和所选模式。可使用**图像与性能实验室**捕获最终画面，并与任一 SR 模式比较。上述软件路径的画质、耗时和帧生成效果仍待游戏内验证。

## 要求

- NVIDIA 的 NR 文件 **`nvngx_dlssnr.dll` 310.8.0 或 310.9.16**。RTX Encore 不包含它：需要自行提供，并放在模组文件旁边，
  通常是游戏可执行文件所在的目录。其他版本均不接受。[RTX Encore Hub](https://github.com/SilyNoMeta/rtx-encore-hub) 会替你下载、校验并放置这个文件。
- 游戏已开启 **DLSS 超分辨率或 DLAA**。NR 应用于其输出。
  使用**光线重建（Ray Reconstruction）**时，**Post-SR** 会在降噪后对结果应用 NR。
  游戏必须提供 NR 所需的深度输入；否则画面保持 DLSS 原样，菜单会说明原因。
  自 2.0.0 起，**没有 DLSS 的游戏**是例外：在那里，**Neural Rendering** 开关对游戏显示的画面运行 NR，使用 RTX Encore 估计的运动和游戏的
  深度缓冲（若有），支持 DirectX 11、DirectX 12 和 Vulkan。参见[没有 DLSS 的游戏](GAMES-WITHOUT-DLSS.zh-CN.md#neural-rendering)。
- 1.2 测试版还支持在 Direct3D 12 下对兼容线性深度输入的 RR 结果应用 NR。无效或不受支持的深度输入会使 NR 保持停用；Direct3D 11 和 Vulkan 仍不支持此情况。007 First Light 路径追踪的本地测试确认 NR 可以运行，尚未测量画质或开销。
- RTX 40 或 RTX 30 显卡。RTX 20 支持是实验性的；Vulkan 下也实验性地接受 RTX 50。

## 开启方法

1. 把 `nvngx_dlssnr.dll` 放在模组文件旁边。
2. 在游戏中开启 DLSS 或 DLAA。
3. 打开菜单（**Insert**），进入 **Image quality** 选项卡，开启 **Neural Rendering**。

游戏中按 **Ctrl + Alt + N** 可开启或关闭 NR，便于对比开启前后的画面和帧率。该选择与菜单开关一样会被保存。
可在菜单（**System** 选项卡）中更改或关闭此快捷键。

NR 在后台准备：最初几帧可能保留 DLSS 原本的画面。菜单顶部的 **Neural Rendering** 标签显示 NR 是否实际运行，
以及未运行时的原因。

## 主要设置

| 设置 | 默认 | 作用 |
| :--- | :---: | :--- |
| **Resolution** | Render | NR 的工作尺寸：DLSS 渲染尺寸、完整输出尺寸，或输出的 Quality（67 %）、Balanced（58 %）、Performance（50 %）、Ultra Performance（33 %），也可自定义比例。**这是主要的性能调节手段**：尺寸越小越快。 |
| **Strength** | 100 % | 效果强度，0 至 200 %。 |
| **Style** | Default | 画面风格：Default、Natural 或 Cinematic。 |
| **Passes** | 1 | NR 可以对自己的输出再次处理，最多四遍。每遍都会消耗 GPU 时间和显存，更多遍不保证画面更好。 |
| **Precision** | Fast | NVIDIA 引擎的 RTX 20 和 RTX 30：Fast 减少 NR 时间，在 RTX 30 上实测约 17 %，画面有轻微差异。需重启游戏生效。 |
| **NR model preset** | B | 使用 `nvngx_dlssnr.dll` 310.9.16 时：**B** 是更小、快得多的网络，**A** 是 310.8.0 所运行的较大网络，**DLL default** 由该文件自行选择（B）。使用 310.8.0 时，任何选项都运行其唯一的网络。它位于 SR 和 RR 模型预设旁边（**Image quality** 页，Upscaling），实时生效。 |

在 RTX 3070 Ti Laptop 上的 1080p 本地测试中，网络 B 的 NR 时间约 15 ms，网络 A 约 27 ms。B 的画面与 A 不同。
对 310.9.16 的支持是实验性的，测试有限。

### RTX 30 性能设置

**Image quality → Neural Rendering → Performance** 分组提供 RTX Encore 为降低 NR 开销开发的选项。
各项选项的取舍不同，收益百分比不能直接相加。

| 设置 | 引擎 | 默认 | 收益与取舍 |
| :--- | :--- | :---: | :--- |
| **Precision：Fast** | RTX 30 上的 NVIDIA | Fast | 处理更快，画面略有差异。上述 17 % 测量针对 NVIDIA 引擎，需重启。 |
| **Avoid NR padding** | NVIDIA | 关闭 | 允许 NR 使用略小的相邻尺寸，每个方向最多减少 2 %。可能改变 NR 画面，不改变 DLSS 渲染尺寸。实时生效。 |
| **NR frames in flight** | 支持 Reflex 的 DirectX 12 游戏中的 NVIDIA 引擎 | 0 | 将待完成的 NR 帧数限制为 1 或 2；帧生成启用时至少使用 2。实时生效，游戏内性能影响仍待验证。 |

### 处理遍数和风格

多遍处理时，每遍可以有自己的风格：**Global**（跟随 **Style** 设置）、**Default**、**Natural** 或 **Cinematic**。
例如，Style 设为 Cinematic、第一遍设为 Natural、第二遍设为 Global，得到的顺序是 Natural，再 Cinematic。
**Tone after pass one**（默认 0）避免每一遍都重复叠加色调修正。

请先使用一遍，并将其作为比较基准。多遍处理尚未在游戏中验证。

### 微调

主要设置下方可展开的分组包含局部色调、局部结构、人物遮罩及其独立的皮肤结构设置，以及 HDR 游戏中提供给 NR 的亮度。
菜单中每项都有说明。

## 引擎

1.3.0 已移除 OpenNR。Neural Rendering 使用 NVIDIA 运行时。升级旧 OpenNR 配置时会关闭 NR；请重新开启以使用 NVIDIA NR。

## 性能开销

NR 处理画面时会增加 GPU 工作量。在 RTX 3070 Ti Laptop、2560×1440、DLSS 58 %、帧生成 X3 下，
《黑神话：悟空》内置基准测试测得：

| 配置 | 平均 FPS | 最低 5 % FPS |
| :--- | ---: | ---: |
| NR 关闭 | 146 | 127 |
| NR 开启，Precision Exact | 76 | 71 |
| NR 开启，Precision Fast | 82 | 76 |
| NR 开启，Precision Fast，Resolution Performance | 90 | 83 |

这些是使用 NVIDIA NR 引擎、**帧生成 X3 的显示 FPS**。在此测试中，从 Precision Exact 改为 Precision Fast 和
Resolution Performance，显示帧率提高 18 %（76 至 90 FPS）。这不是游戏 FPS 提高 17 % 的测量：17 % 指 NR
处理时间的减少。这些结果适用于测试所用的 DLSS 重建和 X3 帧生成配置。

**Performance** 分组还有两项实验性选项：**Avoid NR padding**，以及 DirectX 12 游戏的 **NR frames in flight**。
菜单提供各自说明。

## 如果不起作用

| 现象 | 首先检查 |
| :--- | :--- |
| 无法开启开关 | 模组文件旁边缺少 `nvngx_dlssnr.dll`，或版本既不是 310.8.0 也不是 310.9.16。 |
| 标签显示等待 DLSS | 在游戏中开启 DLSS 或 DLAA，并进入 3D 场景。 |
| 最初几帧没有 NR | NR 正在后台准备，这是正常现象。 |
| 画面劣化、模糊或发灰 | 检查游戏中是否只有一份 RTX Encore：以两个名称安装两份会破坏画面。 |
| 画面保持 DLSS 原样 | 阅读菜单显示的原因：游戏没有提供 NR 所需输入时，画面保持不变。 |
| 设置立即恢复 | 设置文件未能保存：检查是否只读或被编辑器锁定。 |
| 帧率下降 | NR 开销很大。降低 **Resolution**，并在相同场景中比较。 |

报告问题时，请提供游戏及其图形 API、所选引擎，以及菜单报告（**System** 选项卡，**Copy**）。

## 逐轮控制（自 1.2.0 起）

四轮 NR 处理中的每一轮都可替代强度、局部色调、局部结构、皮肤结构和角色遮罩，也可继承全局值。数值范围为 0 至 2；遮罩可选 `inherit`、`true` 或 `false`。首轮之后继承的色调来自 `nrLaterPassLocalTone`。强度为零仍会运行该轮处理，不会消除 GPU/VRAM 开销。


## 2.3.0

### NR 外观与曝光

模组和 Hub 提供标准、柔和、自然、电影、人脸、柔肤及 NVIDIA 参考七种外观。应用外观会修改全局外观并将逐遍外观覆盖恢复为继承，不改变遍数、模型、分辨率或曝光。NR 曝光提供游戏、自动、测量和手动模式，适用于兼容的场景线性 DLSS 输入。新配置使用自动；已有文件缺少该键时保留游戏模式。


## 2.4.0

将一至四遍 NR 分别分配至 Pre-SR、Post-SR 或最终画面，也可继承全局位置。执行顺序遵循画面管线，保留每遍的外观设置。已有配置行为不变。兼容的 DX11、DX12 和 Vulkan 原生游戏 DLSS 钩子支持此功能；各阶段仍有输入、HUD、HDR 和 FG 条件。前一阶段成功并不保证后一阶段可用。
