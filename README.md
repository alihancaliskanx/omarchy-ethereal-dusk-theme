# Ethereal Dusk

A dark theme for [Omarchy](https://omarchy.org/). A rose accent and pale lilac text sit on a deep violet background. Shooting stars cross four landscapes, from the mountains of Transit to the open road in Starfall.

| Background | Text | Accent |
| --- | --- | --- |
| `#100b20` | `#ece2ff` | `#eb9bda` |

## Wallpapers

Each wallpaper opens with a six-second animation, then settles on the still image. Select a preview to open its video.

### Transit

[![Transit](backgrounds/2-transit.jpg)](backgrounds/intros/2-transit.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/eoemjl)

### Timberline

[![Timberline](backgrounds/3-timberline.png)](backgrounds/intros/3-timberline.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/7jwj29)

### Solstice

[![Solstice](backgrounds/4-solstice.png)](backgrounds/intros/4-solstice.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/jedz2y)

### Starfall

[![Starfall](backgrounds/5-starfall.jpg)](backgrounds/intros/5-starfall.mp4)

[Wallpaper source on Wallhaven](https://wallhaven.cc/w/vp5qg8)

## Installation

Git needs read access to this repository. Back up local changes before installing. Omarchy replaces the existing theme directory and applies the theme.

```bash
omarchy theme install git@github.com:alihancaliskanx/omarchy-ethereal-dusk-theme.git
```

## Usage

Apply Ethereal Dusk from the installed themes.

```bash
omarchy theme set "Ethereal Dusk"
```

Switch to the next wallpaper.

```bash
omarchy theme bg next
```

If the wallpaper appears without its intro, check that Hyprland animations are on and enable background intros for all themes.

```bash
omarchy theme bg intro enable
```
