# Frame generation

*[Français](FRAME-GENERATION.fr.md) · [中文](FRAME-GENERATION.zh-CN.md)*

RTX Encore brings DLSS Multi Frame Generation, from X2 to X6, to RTX 20, RTX 30 and RTX 40 cards.

## Intel XeSS and XeFG (experimental)

RTX Encore 1.2.0 adds a choice of reconstruction and frame-generation engines. Leave **Game** selected to keep the game’s normal engine. Intel modes are experimental, off by default and require compatible game inputs; choosing an engine does not prove it became active.

[Intel XeSS and XeFG (experimental)](INTEL-ENGINES.md)

## Requirements

- A game with native **DLSS Frame Generation** in DirectX 12 or Vulkan, or a compatible native **Intel FG** route in DirectX 12. For the latter, use the experimental [DLSS-FG engine](INTEL-ENGINES.md), install the qualified runtimes through the Hub, restart, and enable Intel FG in the game. Native FSR is preserved.
- A supported `nvngx_dlssg.dll` and compatible runtimes: see [Compatibility](COMPATIBILITY.md#dlss-frame-generation-versions). Exact versions determine available features.
- Frame generation enabled in the game's settings.
- **Games that ship no frame generation at all** can get it from RTX Encore since 2.0.0, with DLSS Frame Generation (DirectX 11, DirectX 12 and Vulkan) or Intel XeFG (DirectX 12, DirectX 11 and Vulkan), from the image they display: see [Games without DLSS](GAMES-WITHOUT-DLSS.md#frame-generation). The driver's [Smooth Motion](SMOOTH-MOTION.md) remains the other option for them on RTX 20 and RTX 30.

## Modes

Choose the mode in the menu (**Frame rate** tab) or with the shortcuts.

| Mode | What it does |
| :--- | :--- |
| **Game decides** (default) | The game, or NVIDIA Profile Inspector, chooses the multiplier. |
| **Fixed** | Always the multiplier you choose: X2, X3, X4, X5 or X6. |
| **Dynamic** | The multiplier follows the frame rate to reach a target. The target is the refresh rate of the monitor showing the game, or a value you set. |

The multiplier is the number of frames shown for each frame the game renders: X3 shows two generated frames after
each rendered one.

- **X5 and X6 are experimental.** They need plenty of VRAM, and latency grows with the multiplier.
- Dynamic mode stays at X4 or below unless **Allow 5x and 6x** is on.
- In Vulkan games, Dynamic mode chooses between X2 and X6 from the measured frame rate and the target.
- On an 8 GB card, start with X2 or X3, or X4 with High or Medium textures.

### Smooth out X3 / X4

In some games, X3 and X4 look choppier than X2: the generated frames reach the screen in bursts instead of one after the other. **Smooth out X3 / X4** (`flipMeteringBypass`) lets Streamline space the generated frames itself instead of leaving it to the NVIDIA driver, in DirectX 12 and Vulkan. Since 2.0.0 it has three positions, in the menu under the multiplier or in RTX Encore Hub:

- **Automatic** (default): RTX Encore watches how the generated frames reach the screen at X3 and above and learns, for this game, whether Streamline should pace them. When it decides, a notice says what it saw and what it changed; the choice applies from the next start and is kept for the game. The Hub shows it and can reset it so that RTX Encore measures again.
- **On**: Streamline paces the frames. Restart the game to apply.
- **Off**: the NVIDIA driver paces them. Restart the game to apply.

Where the driver already spaces the frames well, On brings nothing visible. Frame generation for [games without frame generation](GAMES-WITHOUT-DLSS.md#frame-generation) always has Streamline pace the frames; Automatic knows it.

On qualified older Streamline versions, DX12 Dynamic uses Encore’s adaptive X2–X4 mode. It starts at X2, reacts to the measured source-frame cadence, waits between changes and suspends adaptation if the game refuses a request. Modern qualified providers retain native Dynamic MFG. See [the version matrix](COMPATIBILITY.md#streamline-versions). D3D11 uses the separate Smooth Motion X2 path only.

## Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Alt + 2…6` | Fixed multiplier X2 to X6 |
| `Ctrl + Alt + PageUp / PageDown` | Raise or lower the multiplier (switches to Fixed mode) |
| `Ctrl + Alt + D` | Switch between Fixed and Dynamic mode |
| `Ctrl + Alt + Up` or `+` | Raise the Dynamic target by 5 FPS (`Shift`: 1 FPS) |
| `Ctrl + Alt + Down` or `-` | Lower the Dynamic target by 5 FPS (`Shift`: 1 FPS) |
| `Ctrl + Alt + G` | Back to **Game decides** |

A shortcut saves the new choice and applies it at once. Shortcuts can be changed, or each one turned off, in the
menu (**System** tab).

## Image quality

The **Quality** group of the **Frame rate** tab holds the options that act on the generated frames. They are on by
default and are read when the game starts.

- **Anti-tearing / anti-ghosting**: protects thin geometry (fences, wires, foliage) and moving shadows in generated
  frames.
- **Protection tuning**: *Refined* (default) or *Classic*. Try Classic if a game shows artifacts that Refined does
  not remove.
- **High-multiplier quality**: keeps generated frames clean from X3 to X6. Leave it on.
- **Fast frame generation**: the performance option described below. Leave it on.

Choose **FG model preset** and restart: **A/B use Normal; C (Lite) automatically enables Lite** with qualified
DLSS-G 310.9.16.0. There is no second mode setting to select. **Fast frame generation stays independent** and can
remain enabled with every preset. On qualified devices, enable Anti-tearing and select Refined to use Lite protection.
Lite uses the native image policy with Classic or when Anti-tearing is off. UI recomposition is unavailable in Lite.
A JSON-only override is reserved for diagnostics;
leave it at its default. See [settings](SETTINGS.md#dlsspresets).

Preset C needs DLSS-G 310.9.16. If the game ships an older one, either update its DLLs with RTX Encore Hub, or turn
on **Use the NVIDIA App's newest DLSS models** in the **System** tab and restart (see
[Compatibility options](#compatibility-options)).

### Fast frame generation

**Fast frame generation** reduces GPU work and keeps generated frames identical to NVIDIA's, pixel for pixel.
1.6.0 pushes it even further. RTX 4090, DLSS-G 310.9.16, GPU time of each generated frame:

| Case | Optimizations off | 1.5.3 | 1.6.0 | vs 1.5.3 | vs off |
| :--- | ---: | ---: | ---: | ---: | ---: |
| 1080p X2 | 0.781 ms | 0.538 ms | 0.512 ms | −4.8 % | −34.4 % |
| 1080p X6 | 0.330 ms | 0.292 ms | 0.276 ms | −5.5 % | −16.4 % |
| 4K X2 | 1.406 ms | 1.120 ms | 1.100 ms | −1.8 % | −21.8 % |
| 4K X6 | 0.766 ms | 0.687 ms | 0.675 ms | −1.7 % | −11.9 % |

RTX 3070 Ti: the rewritten stages run 4 to 5 % (first network) and 21 to 24 % (second network) faster than in
1.5.3; the gain on the whole frame has not been measured in-game yet. Earlier measurement of the option with
DLSS-G 310.9.1 on an RTX 3070 Ti Laptop at 1080p, whole frame: X2 2.33 → 1.57 ms (−33 %), X6 6.38 → 5.23 ms (−18 %).

These figures come from one system; they are not a promise for every card or game and do not apply to Lite.
The option is available for individually qualified 310.9.0, 310.9.1 and 310.9.16 files. With 310.9.16 it follows
the active Normal or Lite composition path; the menu reports its availability. The new 310.9.16 quality and
performance support is locally checked but awaits in-game validation. No Lite performance gain has been measured.
The neural-network optimizations require DirectX 12; Vulkan benefits only from the image-processing optimizations.

## HUD and interface

Generated frames are cleanest when the game's interface is handled apart from the 3D scene. Three switches, in the
**Frame rate** tab:

| Setting | Default | What it does |
| :--- | :---: | :--- |
| **Automatic UI recomposition** | on | Uses the separate interface handling whenever the game supplies what it needs. Turn it off if generated frames are distorted or doubled in motion. |
| **UI assist (D3D12)** | on | In DirectX 12 games that do not supply a clean scene and an interface layer, RTX Encore builds them. What the game supplies itself always has priority. |
| **Force UI recomposition** | off | Asks for the separate handling even when the game does not. For testing. |

Game-specific recommendations are in [Compatibility](COMPATIBILITY.md#game-notes).

## Compatibility options

In the **System** tab:

| Setting | Default | What it does |
| :--- | :---: | :--- |
| **Disable menu detection** | off | Off: frame generation idles in menus and loading screens, which avoids crashes there. Leave it off. |
| **Use the NVIDIA App's newest DLSS models** | off | Uses the newest frame generation, Super Resolution, Ray Reconstruction and Neural Rendering models the NVIDIA app downloaded when they are newer than the game's, for example to get frame generation preset C in a game that ships an older DLSS-G. Nothing is written to the game's or the NVIDIA app's files. The NVIDIA app must have downloaded those models. Restart the game to apply. |
| **Graphics card series** | auto | Leave on auto unless the card is not recognized. |

## Reading the overlay

| Example | Meaning |
| :--- | :--- |
| `74 fps` | The game's frame rate; no frame generation observed |
| `74/37 fps 2x` | Displayed frame rate / rendered frame rate, with the observed multiplier |
| `296/74 fps 2x+sm` | Frame generation and Smooth Motion together |

If no DLSS Frame Generation is detected in the session, choosing a multiplier cannot create one: the menu says so.

## Limits

- RTX 20 support is experimental: it has not been validated on a physical RTX 20 card yet.
- Vulkan on RTX 20 and RTX 30 is experimental.
- Frame generation raises the displayed frame rate, not the game's responsiveness: latency grows with the
  multiplier, and the result is better when the rendered frame rate is already comfortable.
