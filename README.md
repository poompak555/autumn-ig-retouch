# autumn-ig-retouch

A Claude Code skill (and standalone Python script) that batch colour-grades travel photos into a
vivid but natural **Japan-autumn Instagram look**: crimson reds and glowing oranges that keep leaf
detail and shadow depth, golden yellows, natural greens, teal water and a clean blue sky.

Colour and tone only. Nothing is generated, added or removed.

## Preview

Straight out of the script with the default look, from iPhone photos (left: original, right: retouched).

![Leaf-covered path, before and after](docs/preview/leaf_path.jpg)

![Kinkaku-ji, before and after](docs/preview/kinkakuji.jpg)

![Kiyomizu-dera, before and after](docs/preview/kiyomizu.jpg)

## Features

- **Scene-aware.** Each photo is scored first: foliage gets the full look; city streets, people,
  night shots and food get gentler versions, so skin, signs and buildings stay natural.
- **Two looks.** `depth` (default, vivid but natural) and `bold` (stronger colour, for hero shots).
- **Per-photo touch-ups** from a JSON file: exposure, highlights, shadows, temperature, tint,
  saturation, crop, and boxes around people to keep their skin natural.
- **Instagram export.** `--ig` makes 4:5 crops at 1080 px wide, with clean detail at that size.
- **GPU.** Uses an NVIDIA GPU through PyTorch + CUDA when available, otherwise the CPU (same output).
- **iPhone files.** Reads HEIC, and RAW / DNG (iPhone ProRAW and camera RAW) through `rawpy`.

## Requirements

- Python 3.10+
- `numpy`, `opencv-python`, `pillow`
- Optional: `pillow-heif` (HEIC), `rawpy` (RAW / DNG), `torch` with CUDA (GPU)

```bash
pip install numpy opencv-python pillow pillow-heif
```

## Use it as a Claude Code skill

Copy the skill folder into your personal skills folder:

```bash
cp -r skills/autumn-ig-retouch ~/.claude/skills/
```

Then ask Claude Code to retouch a folder of photos in this style. `SKILL.md` tells Claude how to
review the photos first, which per-photo settings to use, and how to check the results.

The repository is also laid out as a Claude Code plugin (`.claude-plugin/plugin.json` + `skills/`).

## Use the script directly

```bash
# one or more files
python skills/autumn-ig-retouch/scripts/autumn_ig.py IMG_1001.jpg IMG_1002.heic

# a whole folder into an output folder
python skills/autumn-ig-retouch/scripts/autumn_ig.py ./trip -o ./trip_ig

# stronger look for a hero shot, and Instagram 4:5 exports
python skills/autumn-ig-retouch/scripts/autumn_ig.py IMG_1004.jpg -o out --look bold
python skills/autumn-ig-retouch/scripts/autumn_ig.py ./trip -o ./trip_ig_4x5 --ig

# per-photo settings
python skills/autumn-ig-retouch/scripts/autumn_ig.py ./trip -o ./trip_ig --params photo_params.json
```

Run with `--help` for all options. Originals are never modified; outputs are named `<name>_ig.<ext>`.

## Privacy note

The script **keeps EXIF metadata**, including the **GPS location** and camera model, in every
output file. Instagram removes this when you upload, but other places do not (GitHub, cloud drives,
chat apps that send the original file). Strip EXIF before sharing photos elsewhere, for example:

```bash
exiftool -all= -overwrite_original your_photo.jpg
```

Keep your photos and your `photo_params.json` out of this repository; the `.gitignore` blocks
common image and RAW formats for that reason.

## License

[MIT](LICENSE)
