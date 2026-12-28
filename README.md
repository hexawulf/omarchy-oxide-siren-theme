<div align="center">

# Oxide Siren — 鏽幕魅影

A dark rust-brown cyberpunk theme for [Omarchy Linux](https://omarchy.org/) 4.6, built from a rain-soaked megatower scene. It includes a 4K animated intro and wallpaper loop, a standalone [Ghostty](https://ghostty.org/) theme, and a pixel-art [Fastfetch](https://github.com/fastfetch-cli/fastfetch) layout.

[![Listed on Omarchy Theme Marketplace](https://themes.omarchy.org/badge-logo.svg)](https://themes.omarchy.org/themes/oxide-siren)

[![Omarchy 4.6](https://img.shields.io/badge/Omarchy-4.6-E05A5A?style=flat-square&labelColor=170F0B)](https://omarchy.org/)
[![Dark Rust](https://img.shields.io/badge/Mode-Dark%20Rust-D98A4E?style=flat-square&labelColor=170F0B)](#color-palette)
[![WCAG 2.1 AAA](https://img.shields.io/badge/WCAG%202.1-AAA%20text-4D98A8?style=flat-square&labelColor=170F0B)](#color-palette)
[![Ghostty theme](https://img.shields.io/badge/Ghostty-Theme-94A9E4?style=flat-square&labelColor=170F0B)](#ghostty-theme)
[![Fastfetch layout](https://img.shields.io/badge/Fastfetch-Pixel%20Art-DC93C0?style=flat-square&labelColor=170F0B)](#fastfetch-layout)
[![4K Animated Loop](https://img.shields.io/badge/Wallpaper-4K%20Intro%20%26%20Loop-93B88F?style=flat-square&labelColor=170F0B)](#4k-animated-intro-and-loop)
[![MIT License](https://img.shields.io/badge/License-MIT-A8988B?style=flat-square&labelColor=170F0B)](LICENSE)

</div>

![Oxide Siren on a live Omarchy desktop with Neovim, Fastfetch, and btop](screenshots/desktop-hero.png)

## Sector Nine

Rain falls steady over the lower spans of Sector Nine. Above the wet iron footbridge, heavy girders bleed dark rust into the night haze. A tall combat frame stands by the steel rail. Its armored shell carries deep scars from old perimeter wars. Its head tilts upward.

Across the chasm, a black megatower dominates the skyline. Fifty stories of dark glass hold a colossal projection of a woman. She wears a straight blue-black bob, silver eye shadow, and glossy crimson lips. Fine scanlines cut across her downward gaze. Late office windows glow warm amber right through her cheek and hair. The light exposes a hollow siren cast over steel and glass.

The combat machine stays still. Its final combat order expired years ago. No target remains on the bridge. Alone in the drizzle, the rusted war machine watches the crimson siren burn through the dark.

## Gallery

| Ghostty, Neovim, ANSI swatches, and btop | Tiled workflow with Omarchy menu and notification |
|---|---|
| ![Ghostty coding workspace](screenshots/ghostty-coding.png) | ![Tiled workflow with Omarchy menu](screenshots/workflow-tiled.png) |

### 4K animated intro and loop

The armored robot slowly lifts its head to gaze up into the holographic woman's silver-shadowed eyes and settles its shoulders in a quiet shift. Across the chasm, the colossal projection answers with one slow blink before the robot lowers its head back to its first pose.

The same 3840x2160 video (`24 fps`, `8 seconds`, no audio) powers both the boot intro and the live wallpaper loop. It starts and ends on the exact still wallpaper. You can [turn the animated wallpaper off or on](#turn-the-animated-wallpaper-on-or-off) with one command.

![4K animated wallpaper preview](screenshots/loop-preview.webp)

### Palette card

![Oxide Siren palette card](screenshots/palette.png)

## Turn the animated wallpaper on or off

Copy one of these commands into a terminal. You do not need to download anything first.

**Off** (show the still wallpaper):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s off
```

**On** (play the animated wallpaper again):

```bash
curl -fsSL https://raw.githubusercontent.com/hexawulf/omarchy-theme-extras/main/loop.sh | bash -s on
```

The switch works for every Omarchy theme with an animated wallpaper. It stays set after a restart, a theme change, or a theme update. The intro still plays once.

**Power use:** The animated wallpaper plays all the time, like the ones in the stock Omarchy themes. It stops behind a fullscreen window. On a desktop with a GeForce RTX 2080 Ti, the graphics card used about 90 W with the animation and about 50 W with the still wallpaper. Other graphics cards can differ. The [Omarchy manual](https://github.com/omacom/omarchy/blob/HEAD/manual/40-backgrounds.md) says that laptops on battery show the still wallpaper.

## Color palette

Each color comes from regional pigment samples of the wallpaper. The dark rust-brown canvas (`#1D130E`, `OKLCH L=0.198`) anchors every terminal and window in the oxidized iron overpass instead of flat black.

Body text reaches 13.81:1 on the canvas, which passes WCAG 2.1 AAA. Selected text reaches 9.90:1 on its corroded iron wash (1.64:1 against the canvas). All six normal ANSI colors pass AA (at least 5.12:1) with a 39.4 degree minimum OKLCH hue separation. Blue, cyan, and magenta differ in hue and lightness, so they stay apart in simulated red-green color blindness. Top-bar accent (5.21:1) and muted labels (6.79:1) also pass AA.

### Surfaces, text, and borders

| Token | Use | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `background` | Main canvas | `#1D130E` | `oklch(0.198 0.0193 47.7)` | 1.00:1 | 1.04:1 | Oxidized iron overpass |
| `lighter_background` | Cards and tooltips | `#291C15` | `oklch(0.240 0.0243 49.5)` | 1.10:1 | 1.15:1 | Lit iron girder flank |
| `dark_background` | Top bar and Chromium frame | `#170F0B` | `oklch(0.178 0.0159 47.8)` | 1.04:1 | 1.00:1 | Deep overpass underside |
| `darker_background` | Tracks and recessed wells | `#120B08` | `oklch(0.158 0.0139 45.2)` | 1.07:1 | 1.03:1 | Girder shadow crevice |
| `selection` | Selected text and menu rows | `#513526` | `oklch(0.358 0.0474 48.9)` | 1.64:1 | 1.70:1 | Warm corroded iron wash |
| `selection_foreground` | Text on a selection | `#F5F1EC` | `oklch(0.960 0.0079 73.7)` | 16.22:1 | 16.83:1 | Platinum eye-shadow glint |
| `foreground` | Body text | `#E6DFD7` | `oklch(0.907 0.0132 71.3)` | 13.81:1 | 14.33:1 | Platinum shimmer highlight |
| `bright_foreground` | Strong text | `#F5F1EC` | `oklch(0.960 0.0079 73.7)` | 16.22:1 | 16.83:1 | Specular highlight |
| `light_foreground` | Secondary text | `#C9BEB4` | `oklch(0.808 0.0187 64.9)` | 9.99:1 | 10.37:1 | Pale rain-mist concrete |
| `muted` | Comments and dim labels | `#A8988B` | `oklch(0.690 0.0266 61.5)` | 6.54:1 | 6.79:1 | Smoky concrete haze |
| `accent` | Focus, cursor, and icons | `#E05A5A` | `oklch(0.641 0.1681 23.1)` | 5.02:1 | 5.21:1 | Glossy crimson siren lips |
| active border, start | Focused window | `#E05A5A` | `oklch(0.641 0.1681 23.1)` | 5.02:1 | 5.21:1 | Siren crimson |
| active border, end | Focused window | `#4D98A8` | `oklch(0.638 0.0779 213.4)` | 5.53:1 | 5.74:1 | Translucent LED scanlines |
| inactive border | Other windows | `#4F372B` | `oklch(0.361 0.0399 47.6)` | 1.66:1 | 1.72:1 | Weathered girder iron |

### Terminal colors

| Slot | Name | Hex | OKLCH | On canvas | On bar | Artwork source |
|---|---|---|---|---|---|---|
| `0` | Black | `#2B1D16` | `oklch(0.246 0.0256 47.7)` | 1.12:1 | 1.16:1 | Dark girder iron |
| `1` | Red | `#E25B5E` | `oklch(0.646 0.1687 21.8)` | 5.12:1 | 5.31:1 | Siren lips and warning beacons |
| `2` | Green | `#93B88F` | `oklch(0.744 0.0704 142.3)` | 8.24:1 | 8.56:1 | Nocturnal glass patina |
| `3` | Yellow | `#DFB36B` | `oklch(0.791 0.1037 78.7)` | 9.38:1 | 9.73:1 | Tungsten office windows |
| `4` | Blue | `#94A9E4` | `oklch(0.741 0.0890 269.1)` | 7.86:1 | 8.16:1 | Blue-black bob sheen |
| `5` | Magenta | `#DC93C0` | `oklch(0.750 0.1048 342.4)` | 7.80:1 | 8.09:1 | Crimson-to-slate reflection |
| `6` | Cyan | `#4D98A8` | `oklch(0.638 0.0779 213.4)` | 5.53:1 | 5.74:1 | LED projection scanlines |
| `7` | White | `#D6CDC4` | `oklch(0.853 0.0159 67.6)` | 11.62:1 | 12.07:1 | Warm overcast mist |
| `8` | Bright black | `#918074` | `oklch(0.612 0.0274 57.4)` | 4.81:1 | 5.00:1 | Rusted bridge rail haze |
| `9` | Bright red | `#F07878` | `oklch(0.711 0.1482 21.5)` | 6.65:1 | 6.91:1 | Lit siren lip gloss |
| `10` | Bright green | `#ABCDA6` | `oklch(0.813 0.0650 141.5)` | 10.43:1 | 10.83:1 | Pale glass patina |
| `11` | Bright yellow | `#EDD08E` | `oklch(0.867 0.0900 86.8)` | 12.17:1 | 12.63:1 | Bright office tungsten |
| `12` | Bright blue | `#B3C4F2` | `oklch(0.823 0.0676 269.0)` | 10.50:1 | 10.90:1 | Holographic slate sheen |
| `13` | Bright magenta | `#ECB2D5` | `oklch(0.827 0.0809 342.2)` | 10.33:1 | 10.72:1 | Soft orchid reflection |
| `14` | Bright cyan | `#72B7C6` | `oklch(0.739 0.0728 213.0)` | 8.08:1 | 8.39:1 | Bright scanline edge |
| `15` | Bright white | `#F5F1EC` | `oklch(0.960 0.0079 73.7)` | 16.22:1 | 16.83:1 | Silver eye-shadow glint |
| `orange` | Orange | `#D98A4E` | `oklch(0.704 0.1228 56.3)` | 6.68:1 | 6.94:1 | Rust oxide and sodium haze |
| `brown` | Brown | `#B8845F` | `oklch(0.656 0.0821 56.2)` | 5.65:1 | 5.86:1 | Weathered corten steel |

## Install

### Omarchy Marketplace

Copy the install command from the theme page on the [Omarchy Theme Marketplace](https://themes.omarchy.org/). You can also open **Install > Style > Theme** in the Omarchy menu and paste the repository address.

```bash
omarchy theme install https://github.com/hexawulf/omarchy-oxide-siren-theme
```

### Direct Git URL

```bash
omarchy-theme-install https://github.com/hexawulf/omarchy-oxide-siren-theme
```

Both commands apply the theme right away. To select it again later, run `omarchy theme set oxide-siren`.

### Marketplace core checkout vs extras

A Marketplace install copies only the core theme files (`colors.toml`, `backgrounds/`, `backgrounds/intros/`, `backgrounds/loops/`, `preview.png`, `README.md`, and `LICENSE`). The theme is complete with those files, because Omarchy generates every app config from `colors.toml` and never runs executable root configs.

The standalone Ghostty theme and the Fastfetch layout live in `extras/` as data files only. All helper scripts and hooks live in [omarchy-theme-extras](https://github.com/hexawulf/omarchy-theme-extras). Those scripts download any file missing after a Marketplace install.

## Extras

Clone the helper scripts repository first:

```bash
git clone https://github.com/hexawulf/omarchy-theme-extras.git
cd omarchy-theme-extras
```

Every install script supports `--dry-run` to preview changes without modifying files.

### Ghostty theme

This script copies `oxide-siren` into `~/.config/ghostty/themes/` and adds an Omarchy hook. Ghostty switches to this palette automatically when Oxide Siren is active.

```bash
./ghostty-theme.sh install oxide-siren --dry-run
./ghostty-theme.sh install oxide-siren
```

To use the Ghostty theme without Omarchy, clone this repository and copy the theme file:

```bash
git clone https://github.com/hexawulf/omarchy-oxide-siren-theme
mkdir -p ~/.config/ghostty/themes
cp omarchy-oxide-siren-theme/extras/ghostty/oxide-siren ~/.config/ghostty/themes/oxide-siren
```

Then add this line to `~/.config/ghostty/config`:

```ini
theme = oxide-siren
```

### Fastfetch layout

The Fastfetch layout draws the armored combat robot and scanlined siren megatower in 36x32 half-block pixel art. It needs a Nerd Font and a terminal with true color.

```bash
./fastfetch-theme.sh install oxide-siren --dry-run
./fastfetch-theme.sh install oxide-siren
```

For smaller terminals or laptop half-screens (61 columns by 18 rows), add `--compact`:

```bash
./fastfetch-theme.sh install oxide-siren --compact
```

The script saves your existing config as `default.jsonc` and restores it when you switch to a theme without a custom layout.

### Animated intro and loop

Omarchy plays `backgrounds/intros/01-oxide-siren.mp4` automatically on login and theme switches, then hands off to `backgrounds/loops/01-oxide-siren.mp4`. You do not need an extra install step.

If you prefer a subtle 60 fps camera zoom intro instead, render one with `render-intro.sh` (requires `ffmpeg`):

```bash
./render-intro.sh oxide-siren --res 3840x2160
```

To disable all Omarchy intros, run `omarchy theme bg intro disable`.

### Remove the extras

```bash
./ghostty-theme.sh uninstall oxide-siren
./fastfetch-theme.sh uninstall oxide-siren
```

## Included files

| Path | Content |
|---|---|
| `colors.toml` | Core palette for Omarchy 4.6 (zero denied root configs) |
| `shell.toml` | Omarchy Shell bar, launcher, menu, notification, and lock colors |
| `btop.theme` | Matching dark rust and scanline-cyan gradients for btop |
| `chromium.theme` | Browser frame color (`23,15,11`) matching `dark_background` |
| `backgrounds/01-oxide-siren.jpeg` | Source wallpaper, 2720x1530 |
| `backgrounds/intros/01-oxide-siren.mp4` | 4K animated intro, 3840x2160, 24 fps, 8 seconds, no audio |
| `backgrounds/loops/01-oxide-siren.mp4` | 4K animated wallpaper loop, 3840x2160, 24 fps, 8 seconds, no audio |
| `preview.png` | Desktop hero preview for Omarchy Marketplace |
| `extras/ghostty/oxide-siren` | Standalone Ghostty 16-color theme (1:1 parity with `colors.toml`) |
| `extras/fastfetch/` | Full and compact pixel-art Fastfetch layouts (data only) |
| `screenshots/` | Desktop hero, coding, tiled workflow, loop WebP preview, and palette card |

## Credits and license

Artwork: `Oxide Siren / 鏽幕魅影` (`backgrounds/01-oxide-siren.jpeg`). Inspired by an image from [dkpc69](https://civitai.com/user/dkpc69) on Civitai.

Google Veo 3.1 generated the 1080p motion clip from the wallpaper, composited onto a Lanczos 4K wallpaper canvas with optical-flow loop blending.

Created by **Erling Wulf Weinreich (0xWulf)** (`dev@0xwulf.dev`) for [Omarchy Linux](https://omarchy.org), [Ghostty](https://ghostty.org), and [Fastfetch](https://github.com/fastfetch-cli/fastfetch). Licensed under the [MIT License](LICENSE).
