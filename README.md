<p align="center"><img src="docs/banner.svg" alt="Porpezite" width="100%"></p>

<p align="center">
<a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-Apache%202.0-blue?style=for-the-badge"></a>
<img alt="Minecraft Bedrock 1.20+" src="https://img.shields.io/badge/Minecraft%20Bedrock-1.20%2B-62b47a?style=for-the-badge">
<img alt="Version" src="https://img.shields.io/badge/version-2.2.0-5ff6ff?style=for-the-badge">
<a href="https://github.com/Kijanggoreng/Porpezite/releases"><img alt="Download" src="https://img.shields.io/badge/download-releases-ff6b35?style=for-the-badge"></a>
<a href="#donation"><img alt="Donate BTC" src="https://img.shields.io/badge/donate-BTC-f7931a?style=for-the-badge&logo=bitcoin&logoColor=white"></a>
</p>

<p align="center"><b>Cut to the limit, no mercy.</b> Zero particles, frozen and stripped animations, three builds, four modes.<br>No gameplay changes. No behavior pack. Works on any server.</p>

<p align="center"><a href="#install">Install</a> · <a href="#pick-a-build">Builds</a> · <a href="#modes">Modes</a> · <a href="#what-to-expect">What to expect</a> · <a href="#donation">Donate</a></p>

---

## Install

1. Download a `.mcpack` from [Releases](https://github.com/Kijanggoreng/Porpezite/releases) and open it. Minecraft imports it.
2. Go to **Settings → Global Resources**, select **Porpezite** and press **Activate**.
3. Tap the gear icon and pick a mode with the slider.

## Pick a build

| Build | File | You get |
|---|---|---|
| 🔥 **Normal** | `Porpezite_Normal.mcpack` | Everything, including the fog view limit and view-clarity extras |
| 🌤️ **No Fog** | `Porpezite_NoFog.mcpack` | Normal without any fog or view limit |
| 🧪 **Pure** | `Porpezite_Pure.mcpack` | Only changes with a real performance mechanism |

Activate only one build at a time. This repository is the source of the **Normal** build.

## Modes

Each mode includes everything above it. Fog applies to **Normal** only.

| Mode | Fog view (Normal) | What gets cut |
|---|---|---|
| 🟢 **LITE** | 4 chunks | Particles, tall fire. Normal/No Fog: clouds, pumpkin overlay, XP orbs, high arm and shield |
| 🟠 **MAX** | 2 chunks | Block animations, mob eating / breeding / head tracking, animated end crystal. Normal/No Fog: shadows, glint, rain, snow |
| 🔴 **ULTRA** | 3x3 chunks | Most mob animation. Normal/No Fog: sun, moon, vignette, powder snow overlay |
| 🟣 **ULTRA MAX** | your chunk only | Every non-gameplay mob animation |

## What to expect

These are rough expectations, **not measurements**. Gains are usually largest on weak CPUs, phones and busy scenes.

| Change | Rough impact |
|---|---|
| Particles removed | **High** in busy scenes, near zero in an empty world |
| Mob animations cut | Low to medium with many mobs |
| Block and fire animations frozen | Low |
| Static end crystal | Very low |

Fog, transparent overlays and the lower arm and shield are **visual only**: they do not save work, which is why Pure removes them. For bigger gains, also lower render distance and simulation distance, and turn off VSync and fancy graphics.

To test it yourself, compare average FPS and 1% lows in the same spot for about 60 seconds, pack off and on.

## Limits

- A resource pack cannot force render distance, cull chunks or caves, or limit dropped items.
- Piston, hopper and chest animations are engine-side and stay.
- Checked with static validation only. Shield and arm positions, the crystal bone names and overlay texture paths still need in-game verification.

Technical details are in [`CLAUDE.md`](CLAUDE.md).

## Donation

Porpezite is free. If you would like to donate:

**BTC** (native Bitcoin network only, **not** BEP-20 / ERC-20 / TRC-20)

```
bc1q9p4yswx3zu2tl3mhq45p3y9kdt6vrrdsw54mv6
```

## License

[Apache License 2.0](LICENSE) © 2026 Kijanggoreng. Read [NOTICE](NOTICE): the Mojang animation excerpts are **not** covered, and the name and logo are not licensed.

Made with the help of Claude, an AI assistant made by Anthropic.

<sub>Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.</sub>
