# Ethereal Dusk

Rose accents and pale lilac text against deep violet. Shooting stars pass over dunes, snow-covered peaks, La Silla Observatory and a Swedish fjord.

![Ethereal Dusk on Omarchy with Neovim and Foot](preview.png)

| Background | Text | Accent |
| --- | --- | --- |
| `#100b20` | `#ece2ff` | `#eb9bda` |

## Installation

Back up any local edits first. [Omarchy](https://omarchy.org/) replaces the existing theme directory when you reinstall.

```bash
omarchy theme install https://github.com/alihancaliskanx/omarchy-ethereal-dusk-theme.git
```

## Wallpapers

Each wallpaper opens with a six-second animation and settles on the still image.

| Wallpaper | Intro | Source and credit | License |
| --- | --- | --- | --- |
| [Dunelight](backgrounds/1-dunelight.jpg) | [Play](backgrounds/intros/1-dunelight.mp4) | [Milky Way over dunes in Great Sand Dunes National Park, Colorado, United States](https://commons.wikimedia.org/?curid=79102007) · NPS/Patrick Myers | Public domain |
| [Frostline](backgrounds/2-frostline.jpg) | [Play](backgrounds/intros/2-frostline.mp4) | [Milky way above the mountains](https://commons.wikimedia.org/?curid=63786477) · Vian | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0) |
| [La Silla](backgrounds/3-la-silla.jpg) | [Play](backgrounds/intros/3-la-silla.mp4) | [Milky Way Shines over Snowy La Silla](https://commons.wikimedia.org/?curid=26059347) · ESO/José Francisco Salgado | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0) |
| [Fjord](backgrounds/4-fjord.jpg) | [Play](backgrounds/intros/4-fjord.mp4) | [Stars and Milky Way over Åbyfjorden 2](https://commons.wikimedia.org/?curid=85480431) · W.carter | [CC0](https://creativecommons.org/publicdomain/zero/1.0/deed.en) |

The images come from Wikimedia Commons. Some are scaled copies. Location and camera identifiers were excluded where present. Each silent intro adds animated light and particles to the credited image. The desktop screenshot shows the first image with Omarchy, Foot and Neovim.

Each CC BY or CC BY-SA image and its animated adaptation share the license in its row. The same license applies to the wallpaper in the desktop preview where applicable. Public domain and CC0 labels describe the underlying images. Credits do not imply endorsement.

## Usage

Switch to the installed theme.

```bash
omarchy theme set "Ethereal Dusk"
```

Cycle through wallpapers.

```bash
omarchy theme bg next
```

Enable wallpaper intros across Omarchy themes. Hyprland animations must also be enabled.

```bash
omarchy theme bg intro enable
```
