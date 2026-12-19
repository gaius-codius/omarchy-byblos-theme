# Byblos

The old harbour in the morning. Sun on limestone, the sea through the arches.

One of seven themes in **Levantine Sunset**: four places along the coast, at three depths.
Terracotta and sea-glass on limestone: the collection’s one light theme, with its night ground as the ink.

![Byblos](preview.png)

## Install

```sh
omarchy theme install https://github.com/gaius-codius/omarchy-byblos-theme
```

Then pick it from the theme menu, or `omarchy theme set "Byblos"`.

## Palette

| key | |
|---|---|
| `accent` | `#B5502C` |
| `background` | `#EFEBE0` |
| `foreground` | `#2A2231` |
| `red` | `#B5452F` |
| `yellow` | `#966A0E` |
| `green` | `#5F7A2C` |
| `cyan` | `#2B7B74` |
| `blue` | `#3F62A6` |
| `magenta` | `#A0487D` |

The full set is in [`colors.toml`](colors.toml). Byblos is the collection’s only
day depth. The warm ramp drops in lightness until every colour reads on limestone,
and the sea-glass sits in the selection and the cyan.

## Wallpapers

![Byblos wallpapers](wallpapers.jpg)

Left to right, top to bottom, in the order listed below.

| file | |
|---|---|
| `1-colonnade` | a shaded arcade opening onto sky and sea |
| `2-ridge` | hills against the morning haze, the sea below |
| `3-columns` | the Roman colonnade by the sea, its shadows on the paving |
| `4-scanline` | the morning sun over the sea on a CRT |

All four are generated procedurally from this theme's own hex values — there are no
source photographs. Cycle them with `omarchy theme bg next`, or drop your own into
`~/.config/omarchy/backgrounds/byblos/`.

For users in the `wheel` group, Omarchy recolours the boot splash and the login screen
from this theme when it is applied; there is nothing extra to run.

## The rest of the collection

[Batroun](https://github.com/gaius-codius/omarchy-batroun-theme) · [Batroun Noir](https://github.com/gaius-codius/omarchy-batroun-noir-theme) · [Beirut](https://github.com/gaius-codius/omarchy-beirut-theme) · [Beirut Noir](https://github.com/gaius-codius/omarchy-beirut-noir-theme) · [Tyre](https://github.com/gaius-codius/omarchy-tyre-theme) · [Tyre Noir](https://github.com/gaius-codius/omarchy-tyre-noir-theme)

All seven, plus the generator that builds them:
[levantine-sunset](https://github.com/gaius-codius/levantine-sunset)

## What's in here

Colours and images. Omarchy generates terminal and app configs from
[`colors.toml`](colors.toml).

## Licence

MIT. See [LICENSE](LICENSE).
