# Pharos

A two-colour Omarchy 4.6 theme built for eye comfort and code readability.
**Tide-black teal** for the surfaces, **lamp amber** for the ink. Every colour in `colors.toml`
(and every pixel of the wallpapers) is one of those two hues, within 2.1° (OKLCH), varying only in lightness and chroma.

Named after the Pharos of Alexandria: a steady light that guides you through the dark.

## Install

```
omarchy theme install https://github.com/berrimi/omarchy-pharos-theme
omarchy theme set pharos
```

Or copy this folder to `~/.config/omarchy/themes/pharos` and run `omarchy theme set pharos`.

## Palette

| Role | Hex | Contrast vs background | APCA Lc |
| --- | --- | --- | --- |
| background | `#0d1d1e` | | |
| foreground | `#e7cdad` | 11.3:1 | 77 |
| bright_foreground (cursor) | `#f5dfc5` | 13.4:1 | 88 |
| muted (comments) | `#799b9d` | 5.8:1 | 44 |
| accent | `#f3ae51` | 9.1:1 | 65 |
| red / yellow / green / cyan / blue / magenta | see `colors.toml` | 5.5 to 12.5:1 | 42 to 83 |

## Why these choices

- **No pure black, no pure white.** The background sits at OKLCH L 0.22 and the brightest text at 13.4:1 (not 21:1). Max-contrast light-on-dark text causes halation, mostly for people with astigmatism.
- **Luminance does the work.** Reading performance follows luminance contrast, not hue (Legge & Rubin). Text is 10:1 or better, comments and secondary text stay above 5:1.
- **Warm ink on a cool ground.** The eye's lens focuses long wavelengths better than short ones, so warm foreground on a cool background is easier to focus. There is no blue text anywhere: the fovea has very few short-wavelength cones.
- **Blue/yellow axis.** Teal against amber stays distinguishable for protan and deutan colour vision. Every syntax colour pair is at least 0.066 apart in OKLab, including under simulated protan, deutan and tritan vision.
- **Less short-wavelength light.** Amber-tinted text puts far less energy into the blue/cyan range than white text does.

## Four Views of the Pharos

Like Hokusai's *Thirty-six Views of Mount Fuji*, the four wallpapers show one subject from four places: the Pharos, a lighthouse
that guides a fisherman home. It is one night on one bay, drawn from a single map.

**The map (north is up).** Cape Pharos juts north on the east side of the bay, with the lighthouse and the keeper's cottage on its tip.
The town climbs a hillside on the west shore, with its harbor at the head of the bay in the south. The moon is full, so it rises in the east at dusk,
stands in the south at midnight and sets in the west at dawn.

| | View | Hour | Where you stand | What you see |
| --- | --- | --- | --- | --- |
| 1 | **The Lamp Is Lit** | dusk | on the bay, facing north | the cape and the Pharos on the right, the moon rising behind the cape, the skiff leaving the harbor |
| 2 | **The Moon Road** | midnight | far out at sea, facing south | the whole coast on the horizon: the cape and its flashing lamp on the left, the town's lights on the right, the skiff on the moon's road |
| 3 | **The Way Home** | small hours | north of the cape, facing southwest | the cape in the foreground, its beam sweeping over the skiff, the moon setting over the west shore |
| 4 | **The Lit Windows** | before dawn | on the town quay, facing north | the hillside town, the skiff coming in, the Pharos across the bay, the moon already behind the hill |

Each intro is a short time-lapse of the night falling: the camera tilts up from the water, the dusk glow fades, the stars come out,
and the lights come on in a logical order (the keeper's window, then the lamp, then the lanterns and the town's windows).
Boats glide in with a wake and settle into ripples. Each loop shows only what would really be moving: the beam, the water, the flickering lights, chimney smoke and the boats at rest.

**The story.** At dusk the keeper lights the Pharos (1) and a fisherman sails out as the moon rises behind the cape. At midnight he looks back from the open sea
and the whole coast is a line of lights, with the Pharos flashing at one end and the town at the other (2). In the small hours he comes back under the cape,
steering by the beam, and the sail lights up each time it passes (3). Before dawn the town has stayed awake for him: the windows glow up the hillside, the moon has gone down behind it,
and he ties up under the harbor lamp (4).

**The thread.** The Pharos, the skiff and the moon appear in all four, and the beam keeps the same rhythm in every loop. There is only one amber in the theme, so the lamp,
the boat's lantern, the town's windows and the moon are literally the same light: every light on this coast is the one the keeper lit.

Stills are 3840x2160 PNG. Videos are 2560x1440, 24 fps, silent H.264 (BT.709). Each intro is 6 s and ends on its still;
each loop is 8 s, starts on its still and repeats without a visible seam.

`preview.png` is a rendered mock-up, not a screenshot. Replace it with a real one for the theme picker (1800x1012).
