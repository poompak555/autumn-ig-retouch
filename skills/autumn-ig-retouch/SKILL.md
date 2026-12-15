---
name: "autumn-ig-retouch"
description: Batch-retouch autumn/travel photos into a vivid but natural Japan-autumn Instagram look (bright reds and oranges that keep leaf detail and shadow depth, golden yellows, natural greens, teal water, clean blue sky). Use when asked to retouch, edit or color-grade photos "แบบใบไม้เปลี่ยนสี / ลง IG" or in this autumn style.
---

# Autumn IG retouch

Colour and tone grading only — nothing is generated, added or removed. The look:

- **vivid + depth**: reds/oranges/yellows clearly stronger, but foliage keeps its light-and-shade — lit leaves glow,
  shaded leaves stay darker and less saturated, so trees don't turn into flat blocks of one colour:
  - saturation rolls off softly near the maximum instead of clipping (v4 clipped ~60% of red leaves on real photos)
  - shadows get only half the colour boost of lit areas
  - each pixel keeps 80% of its own lightness through the colour step, so leaf texture survives
- open, slightly bright exposure (median L pulled half way toward ≈ 55, but never raised by more than 0.08, and much
  less when the photo already has bright sun / near-white highlights), gentle blacks and S-curve
- reds stay red (not pushed orange), oranges tidied, yellows toward gold; greens kept natural (only slightly deepened)
- aqua water toward teal; blue sky cleaned and lightly dehazed, white/overcast skies and mist stay neutral
- light warmth in the shadows, neutral highlights
- edge-preserving clarity on mid-scale detail only (no halos, no noise boost) + clean finish at the output size:
  noise-aware sharpening of lightness only (wiggles the size of the camera noise are left alone) and a light
  chroma denoise in flat areas. v10 and older sharpened every pixel on top of the iPhone's own sharpening:
  stone, gravel and leaves against the sky turned crunchy/glittery, especially after Instagram's resize.
- already-colourful leaves get only half the colour boost, so a red tree keeps its light/shade instead of
  turning into one flat block of orange

**Scene-aware (v3).** Not every trip photo is autumn foliage. Each photo is scored first and the look is scaled to it:

- **autumn / nature** (lots of foliage or vegetation) → the full look above.
- **city / other** (streets, buildings, shops, interiors) → a gentle version: about 40% of the colour boost,
  little hue shifting, a lighter exposure pull (median L ≈ 50), lighter warm tint. Signs don't clip, grey buildings stay grey.
- **night** (dark overall with no bright daylight area — a dark garden under a bright sky is still day) → no daytime exposure pull or black-point change,
  neon/sign saturation boosted much less, less clarity and sharpening (noise), no sky or warm-shadow step.
  **Night lift:** a night shot that is still too dark (3/4 of the frame below L≈30) is brightened with a shadow-to-mid gain
  (up to ×2.3 in the shadows, fading to ×1 at white): pure black stays black, lights and signs don't clip, colour is kept.
  Well-exposed night shots (light-ups that are already bright) are left as they are. Strength: `NIGHT_LIFT` in the script.
- **skin** is always protected: mid-saturation orange-pink tones get far less hue/saturation change (strongly in city shots,
  lightly in autumn shots), so people don't turn orange.
- Mixed scenes (e.g. a street with a few ginkgo trees) get an in-between amount.
- **food** (`--scene food` or `"scene": "food"` in the params file) → natural colour: no hue shift, about a third of the
  city colour boost, no warm tint, mild clarity. Food is NOT detected automatically — warm food (curry, okonomiyaki)
  looks like autumn leaves to a colour statistic and would get the full orange look. Tag food photos yourself (Workflow step 2).
- **sunset / sunrise sky** (automatic): bright, smooth, warm sky in the upper part of the frame gets only a quarter of the
  red/orange push, so a sunset stays soft golden-orange instead of neon red. Leaves are not affected (they have texture).

Recipe v2/v3 was tuned against a set of graded Japan-autumn reference photos (torii garden, Fuji through maple, Arashiyama boat,
Nikko bridge, Kinkaku-ji, bamboo path, Shirakawa-go). Recipe v4 then softened that look on purpose after checking
it on real iPhone trip photos: the reference-matched density looked over-saturated and flat on them, and the user
chose this "vivid + depth" version from side-by-side options.

## First-time setup (do this before the first run)

This skill ships as a single file. The script lives in the code block at the end of this file.
If `scripts/autumn_ig.py` does not exist next to this SKILL.md (e.g. `~/.claude/skills/autumn-ig-retouch/scripts/autumn_ig.py`),
or its second line is not exactly `# autumn-ig-retouch recipe v4 (vivid + depth, --look bold; scene-aware: city / night / skin kept natural) - script v13: GPU, night lift, food, per-photo params, people boxes, sun/ground/greens, --ig crops, clean detail (mid-scale clarity, noise-aware luminance sharpening, chroma denoise, IG 1080 export), RAW/DNG input (camera rendering; --raw decodes)` (an older version), (re)create it by copying the code block in **Script source** below **exactly, character for character** — do not rewrite,
"improve" or reformat it, because the look depends on these exact numbers. Then run it from there.

## How to run

Script: `scripts/autumn_ig.py` (next to this SKILL.md) (needs `numpy`, `opencv-python`, `pillow`; `pillow-heif` optional for iPhone `.heic`;
`rawpy` optional for RAW `.dng` / camera RAW; `torch` with CUDA optional for the NVIDIA GPU).

**GPU.** With an NVIDIA GPU and PyTorch+CUDA installed the colour maths runs on the GPU (about 10× faster per photo,
low CPU and RAM use); output matches the CPU version (mean ΔE < 1, not visible). Without it the script runs on the CPU
exactly as before. Loading HEIC and saving JPEG always use the CPU, so a batch is limited by that
(measured: 36 iPhone photos of 12–48 MP, RTX 5080 ≈ 60–70 s; CPU only, 6 workers ≈ 100 s).

```bash
# one or more files
python scripts/autumn_ig.py IMG_001.jpg IMG_002.jpg

# a whole folder (recursive) into an output folder
python scripts/autumn_ig.py ./kyoto_trip -o ./kyoto_ig
```

Options:

- `-o DIR` output folder (default: next to each original). Outputs are named `<name>_ig.<ext>`; originals are never touched.
- `--strength 0.7` weaker / `1.3` stronger (default 1.0).
- `--look depth` (default) vivid but natural. `--look bold` stronger colour and softer clarity — fitted to the user's
  own hand edit of a maple-lane shot; use it for hero shots the user wants to "push" (e.g. a red maple lane, Kinkaku-ji).
  Run the batch with the default, then re-run just the chosen photos with `--look bold --overwrite`.
- `--scene auto` (default) detects each photo; `--scene autumn` forces the full look, `--scene city` the gentle look,
  `--scene food` the natural food look.
- `--params FILE.json` per-photo settings (the "review mode", see Workflow). Keys are file names without extension
  (`"*"` applies to all); values override the command line for that photo:
  ```json
  {
    "IMG_1001": {"scene": "food", "temp": -0.15, "note": "curry set"},
    "IMG_1002": {"highlights": -0.3, "note": "sunset"},
    "IMG_1003": {"highlights": -0.6, "shadows": 0.5, "note": "backlit castle"},
    "IMG_1004": {"look": "bold", "sat": 0.88},
    "IMG_1005": {"people": [[0.583, 0.688, 0.627, 0.75]], "note": "boatman"},
    "IMG_1006": {"polish": 1.0, "note": "maple lane with leaf carpet"},
    "IMG_1007": {"polish": 0.8, "ig": {"center": [0.62, 0.5]}},
    "IMG_1008": {"crop": "4:5", "center": [0.5, 0.45]}
  }
  ```
  `look`, `scene`, `strength`; `exposure` −1..1 (EV-like, white stays white); `highlights` −1..1 (negative recovers
  bright clouds/sky; clipped white stays white, no grey patches); `shadows` −1..1 (positive opens dark areas);
  `temp` −1..1 (+ warmer / − cooler); `tint` −1..1 (+ magenta / − green); `sat` (0.85 less colour, 1.1 more);
  `crop` `"4:5"`/`"1:1"`/`"3:4"`… (largest box, centred on `center` [x, y] 0..1) or `[x0, y0, x1, y1]` fractions;
  `people` `[[x0, y0, x1, y1], ...]` boxes (fractions of the upright photo) around people whose skin turned orange:
  inside a box skin-like colours get almost no colour push (foliage outside is untouched);
  **IG autumn finish** (for daytime foliage shots; tuned on the user's maple-lane example):
  `sun` 0..1 warm glow on light that is already there (lit leaves, bright patches on the path) — it cannot create
  sun on an overcast photo; `ground` 0..1 fallen-leaf carpet in the lower part of the frame brighter and livelier;
  `greens` −1..1 fresher, lighter greens for contrast with the reds; `reds` 0..1 pink-salmon maple toward a deeper
  crimson/scarlet (soft cap, no neon). `polish` 0..1 sets all of them at once —
  `sun 0.8, ground 0.8, greens 0.4, reds 0.6, temp 0.2, highlights −0.3, shadows 0.35` × polish — and any key
  written next to it wins (e.g. `{"polish": 0.8, "reds": 0.3}`). Use polish 0.6–1.0 on autumn daytime shots,
  not on night, city or food photos;
  `ig` `{"center": [x, y]}` and/or `{"crop": "1:1"}` — the frame used only with `--ig` (see below);
  `note` free text. Start small (±0.2–0.6); these are touch-ups, the look does the main work.
- `--ig [RATIO]` Instagram set: every photo is also cropped (default 4:5, the tallest ratio the IG feed shows) using
  its `"ig"` entry; photos without one are cropped around the centre. Write it to its own folder
  (`-o ig_4x5`), next to the uncropped set. Pick each `center` by looking at the photo with the 4:5 box drawn on it:
  keep the subject (pavilion, torii, red tree, sunset glow, deer) and trim empty sky, dark foreground or crowds.
  Portrait 3:4 iPhone photos lose only 6 % of their height; landscape 4:3 photos keep 60 % of their width, so the
  centre matters most there. In an IG carousel every photo takes the first photo's ratio, so keep one ratio per post.
  The IG set is resized to 1080 px wide (1080 × 1350 for 4:5, Instagram's feed size) with a clean downscale and
  sharpened at that size, so Instagram doesn't have to shrink a 24–48 MP file itself (its resize adds glitter/noise).
  `--ig-width 0` keeps full size.
- `--glow` add a soft pink glow near the horizon — only for sunrise/sunset or misty-mountain shots (off by default; `--no-glow` is still accepted and does nothing).
- `--device auto` (default) uses the GPU when PyTorch can see one, else the CPU; `--device cpu` / `--device cuda` force it.
  A photo too big for GPU memory is redone on the CPU automatically (the output line says so).
- `--jobs N` photos in parallel. Default: GPU → 3 loader threads (one photo on the GPU at a time); CPU → min(cores − 1, 6,
  free RAM ÷ 5 GB), because one 24–48 MP photo needs about 4–5 GB RAM while processing. Raising `--jobs` beyond that
  makes it slower (RAM runs out, Windows swaps to disk) and runs the CPU at its thermal limit.
- `--quality 95` JPEG/WebP quality; `--overwrite` redo existing outputs.
- `--raw` RAW files: decode the RAW data instead of using the camera's own rendering inside the file (see **RAW** below;
  not recommended for iPhone ProRAW). Per photo: `"raw": true` in the params file.
- Files already ending in `_ig` are skipped, so re-running a folder only processes new photos.
- EXIF, orientation and colour profile are kept. HEIC and RAW are saved as JPEG.
- **RAW** (`.dng` incl. iPhone ProRAW, `.cr2 .cr3 .nef .arw .raf .orf .rw2 .pef .srw`; needs `rawpy`): by default the
  camera's own full-size rendering stored inside the RAW file is used, exactly like a HEIC/JPEG (for iPhone ProRAW that is
  the phone's processed photo: Deep Fusion detail, local tone mapping, Display P3 - same quality as the HEIC would be).
  The output line says `RAW file: camera rendering`. `--raw` / `"raw": true` decodes the RAW data instead (16-bit linear,
  tone matched to the camera rendering, soft highlight roll-off, light develop); also used automatically when a file has
  no full-size preview (`RAW decoded (no full-size preview)`). Tested on iPhone 17 Pro Max ProRAW, the decode was worse:
  softer (fine detail 17 vs 20 and 35 vs 51), flatter (no true white, greyish sky), and where the phone image was white near
  the sun the RAW held only 0.33 EV more - nothing visible to recover. So for iPhone photos RAW gives no benefit through
  this skill; HEIC is enough. A real camera RAW with an only-small preview is decoded automatically (untested).
  If a folder has a RAW and a JPEG/HEIC of the same photo (same name), the RAW is used and the other is skipped.

## Workflow

1. Check the deps import; if missing, install them (`pip install numpy opencv-python pillow pillow-heif`;
   add `rawpy` only if there are RAW / `.dng` files - ask the user first).
   The first output line says `device: GPU (...)` or `device: CPU`. If it says CPU on a PC with an NVIDIA GPU, PyTorch
   with CUDA is missing — tell the user it is optional, about a 3 GB download, and only install it if they agree:
   `pip install torch --index-url https://download.pytorch.org/whl/cu130` (CUDA 13; works with RTX 50-series).
2. **Review the originals first** (cheap: one contact sheet of small thumbnails, not every full-size photo) and write a
   params file next to the photos (e.g. `photo_params.json`) only for photos that need it:
   - food → `"scene": "food"` (always — food is never detected automatically); under orange restaurant light add `"temp": -0.1…-0.2`
   - backlit / bright sky with dark subject → `"highlights": -0.4…-0.6, "shadows": 0.3…0.5`
   - sunset → `"highlights": -0.3` (the warm-sky protection is automatic)
   - clearly too dark / too bright → `"exposure"`; colour cast → `"temp"` / `"tint"`
   - hero shots the user wants to push → `"look": "bold"`
   - autumn daytime shots for IG → `"polish": 0.6…1.0` (1.0 for a maple lane / leaf carpet, ~0.6 for wide landscapes)
   - for the IG set → `"ig": {"center": [x, y]}` per photo (draw the 4:5 box on a thumbnail to choose), then also run
     `--ig --params photo_params.json -o ig_4x5`
   - people in an **autumn** shot (skin protection there is light, because skin and orange leaves share colours):
     after the run zoom into each person; if a face/head/hand turned orange add a `"people"` box around them and re-run
   - user says a photo is "a bit too vivid" → `"sat": 0.85…0.9` (keeps the look, just less colour)
   Leave everything else out: well-shot autumn, city and night photos need no params. Keep the user's taste in mind:
   natural, not over-saturated — when in doubt do less.
   Then run the script with `--params photo_params.json`. For a big batch, first run on 1–2 photos and show a before/after.
3. Look at the results. Signs to adjust:
   - colours look too strong / skin tones too orange → `--strength 0.7`
   - a sunny photo looks too bright / glaring → `"highlights": -0.3` (and `"exposure": -0.15` if still bright)
   - interior looking out to a bright garden → `"highlights": -0.4`
   - looks noisy / crunchy → check you are on script v11 or newer (older versions over-sharpened); a very dark night
     shot keeps some grain — that is the camera, not the edit
   - result looks too bright or washed (e.g. a snowy or misty scene) → `--strength 0.7`
   - result still dull (very overcast shot) → `--strength 1.2–1.3`
   - pastel dawn sky looks plain → `--glow`
   - a hero shot should pop more → re-run that photo with `--look bold --overwrite`
   - food looks orange / too saturated → it was not tagged: add `"scene": "food"` to the params file and re-run it
   - bright sky turned flat white or the subject is too dark → add `highlights` / `shadows` for that photo and re-run
   - each output line shows the detected scene, e.g. `[city/other (nature=0.05, night=0.00)]`. If a foliage shot was
     detected as city (looks too mild) re-run just that photo with `--scene autumn --overwrite`; if a street shot got the
     full look (orange skin / neon signs) re-run it with `--scene city --overwrite`.
   - `FAILED ... cannot write ... open in another program`: the old output is open in a viewer; ask the user to close it, then re-run that photo.
4. Report where the outputs are, what settings were used, and how many photos were detected as autumn / city / night.

## Limits

Tuned for daytime/dusk landscapes with red–orange foliage and sky at the top of the frame. It cannot turn an overcast sky into a clear one — that would need generative editing, which this skill deliberately does not do. Skin is protected but not masked out, so close-up portraits in a foliage scene can still warm up slightly; lower `--strength` or use `--scene city` if that bothers. Scene detection is a colour statistic, not object recognition: a city shot dominated by brick, wood or orange signage can be read as "mixed", and food is read as autumn — that is why food is tagged in the review step. `highlights` cannot bring back detail that the camera clipped to pure white; it only recovers bright areas that still hold detail. Shooting iPhone ProRAW does not help this skill (tested): the phone's own rendering is used, same as HEIC; the `--raw` decode is softer and flatter. RAW decode was tuned on two iPhone 17 Pro Max ProRAW files only; other cameras' RAW should work but are untested.

## Script source

```python
#!/usr/bin/env python3
# autumn-ig-retouch recipe v4 (vivid + depth, --look bold; scene-aware: city / night / skin kept natural) - script v13: GPU, night lift, food, per-photo params, people boxes, sun/ground/greens, --ig crops, clean detail (mid-scale clarity, noise-aware luminance sharpening, chroma denoise, IG 1080 export), RAW/DNG input (camera rendering; --raw decodes)
"""Autumn IG retouch: rich, dense Japan-autumn colour - true crimson reds, glowing oranges,
golden yellows, deep greens, teal water, clean blue sky, warm shadows, firm blacks,
gentle clarity. Each photo is checked first: city streets, people and night shots get a
gentler version so skin, signs and buildings stay natural. Colour/tone only, nothing generated.

Usage:
  python autumn_ig.py INPUT [INPUT ...] [-o OUT_DIR] [--strength 1.0] [--look depth|bold] [--glow] [--scene auto|autumn|city|food] [--params FILE.json]
                      [--device auto|cuda|cpu] [--suffix _ig] [--quality 95] [--jobs N] [--overwrite] [--raw]

INPUT can be image files or folders (folders are scanned recursively).
Needs: numpy, opencv-python, pillow  (optional: pillow-heif for .heic, rawpy for RAW/.dng, torch with CUDA for the GPU)
"""
import argparse, json, os, sys, threading
from concurrent.futures import ProcessPoolExecutor, ThreadPoolExecutor
from pathlib import Path

import cv2
import numpy as np
from PIL import Image, ImageOps

try:  # optional HEIC support (iPhone photos)
    from pillow_heif import register_heif_opener
    register_heif_opener()
    HEIC = True
except Exception:
    HEIC = False

try:  # optional RAW support (iPhone ProRAW .dng, camera RAW)
    import rawpy
    RAW = True
except Exception:
    RAW = False

RAW_EXTS = {".dng", ".cr2", ".cr3", ".nef", ".arw", ".raf", ".orf", ".rw2", ".pef", ".srw"}
EXTS = ({".jpg", ".jpeg", ".png", ".webp", ".tif", ".tiff"} | ({".heic", ".heif"} if HEIC else set())
        | (RAW_EXTS if RAW else set()))
TO_JPEG = {".heic", ".heif"} | RAW_EXTS          # these are saved as .jpg


def hue_curve(h, pts):
    """piecewise-linear curve over hue 0..360 that wraps at 360; pts = [(hue, y), ...] sorted, hue < 360."""
    xs = np.array([p[0] for p in pts], np.float32)
    ys = np.array([p[1] for p in pts], np.float32)
    xs = np.concatenate([xs - 360, xs, xs + 360])
    ys = np.concatenate([ys, ys, ys])
    return np.interp(h, xs, ys).astype(np.float32)


# hue (deg) -> target hue: reds stay true crimson, oranges tidy, yellows -> golden,
# foliage greens slightly warmer, cyan/aqua -> teal, sky blue clean.
HUE_MAP = [(0, 0), (12, 9), (22, 21), (32, 28), (45, 41), (58, 49), (75, 74),
           (110, 112), (150, 160), (175, 177), (195, 188), (215, 212), (240, 225),
           (300, 300), (330, 335), (350, 354)]
# hue -> saturation gain
SAT_GAIN = [(0, 1.55), (20, 1.55), (35, 1.5), (50, 1.45), (70, 1.3), (110, 1.15),
            (150, 1.3), (180, 1.4), (210, 1.25), (240, 1.1), (290, 1.0), (330, 1.25)]
# hue -> value (brightness) gain: deep reds/greens for colour density, golden yellows bright
VAL_GAIN = [(0, 1.0), (20, 1.0), (45, 1.04), (70, 1.0), (110, 0.9), (150, 0.94),
            (180, 1.0), (210, 1.02), (300, 1.0)]


def smooth(x, a, b):
    t = np.clip((x - a) / (b - a), 0, 1)
    return t * t * (3 - 2 * t)


def detect_scene(img):
    """-> (nature, night) in 0..1. nature: share of autumn foliage / vegetation;
    low for city streets, interiors, food. night: dark, artificially lit shots."""
    sm = cv2.resize(img, (256, max(1, int(256 * img.shape[0] / img.shape[1]))), interpolation=cv2.INTER_AREA)
    hsv = cv2.cvtColor(np.clip(sm, 0, 1), cv2.COLOR_BGR2HSV)
    h, s, v = hsv[..., 0], hsv[..., 1], hsv[..., 2]
    warm = (((h < 62) | (h > 340)) & (s > 0.22) & (v > 0.15)).mean()
    veg = ((h >= 62) & (h < 170) & (s > 0.15) & (v > 0.08)).mean()
    Ls = cv2.cvtColor(np.clip(sm, 0, 1), cv2.COLOR_BGR2LAB)[..., 0] / 100
    medL, p90 = np.percentile(Ls, [50, 90])
    nature = float(smooth(warm + 0.6 * veg, 0.10, 0.28))
    # night = dark overall AND no bright daylight area (a dark garden under a bright sky is not night)
    night = float(smooth(-medL, -0.32, -0.18) * smooth(-p90, -0.72, -0.58))
    return nature, night


def scene_label(nature, night):
    kind = "autumn/nature" if nature > 0.66 else "city/other" if nature < 0.33 else "mixed"
    return f"{kind}{' night' if night > 0.5 else ''} (nature={nature:.2f}, night={night:.2f})"


# "vivid + depth" look (v4 look tested too flat on real photos: 60% of red leaves hit full saturation).
#  sat/hue/vib: scale of the colour boost, hue pull and vibrance   shadow_sat: colour boost kept in deep shadow
#  knee: saturation rolls off softly above this instead of clipping   keepL: share of each pixel's lightness kept
#  through the colour step (keeps leaf light/shade)   target/pull/bp/scurve: tone   warm: shadow warmth   deep: green darkening
LOOKS = {
    # default: vivid but natural
    "depth": dict(sat=0.95, hue=0.7, vib=0.5, shadow_sat=0.5, knee=0.82, keepL=0.8, clarity=0.32,
                  target=0.55, pull=0.5, bp=0.3, scurve=0.08, warm=0.5, deep=0.3),
    # stronger colour, softer clarity - fitted to the user's own hand edit of a maple-lane photo;
    # chosen for hero shots such as the maple lane and Kinkaku-ji
    "bold": dict(sat=1.4, hue=0.95, vib=0.25, shadow_sat=0.8, knee=0.88, keepL=0.8, clarity=0.05,
                 target=0.56, pull=0.5, bp=0.5, scurve=0.06, warm=0.35, deep=0.85),
}
LOOK = LOOKS["depth"]
NIGHT_LIFT = 0.30   # dark night shots: brighten until 3/4 of the frame is below this L (0..1)
HISAT = 0.5         # share of the colour boost taken away from already-colourful pixels (keeps depth in leaves)
SHARPEN = 0.35      # luminance sharpening at the output size (v10 and older: 0.5 on all channels, full size)
MAX_LIFT = 0.08     # most the exposure step may raise the median lightness (0..1)
IG_WIDTH = 1080     # --ig output width (Instagram feed size; 4:5 -> 1080 x 1350)


def food_look(look):
    """food: natural colour - no hue shift, little saturation, no warm tint, mild clarity."""
    return dict(look, sat=0.35 * look["sat"], hue=0.0, vib=0.5 * look["vib"], warm=0.0, deep=0.0,
                clarity=min(look["clarity"], 0.2), scurve=0.06)


def sunset_mask(Ln, yy, v, h, blur):
    """bright, smooth, warm sky (sunset / sunrise glow, warm clouds) in the upper part of the frame:
    keep it soft golden instead of pushing it like red leaves. blur(x, sigma) = Gaussian blur."""
    def sm(x, a, b):                                               # smooth(), numpy or torch
        t = ((x - a) / (b - a)).clip(0, 1)
        return t * t * (3 - 2 * t)
    det = blur(abs(Ln - blur(Ln, 2.0)), 6.0)                     # local texture: leaves high, sky low
    warmh = 1 - abs(((h - 25 + 180) % 360) - 180) / 50
    return (1 - sm(yy, 0.6, 0.85)) * sm(v, 0.5, 0.8) * (1 - sm(det, 0.012, 0.035)) * warmh.clip(0, 1)


def retouch(img, strength=1.0, glow=False, scene="auto", look=None, protect=None):
    look = LOOKS[look] if isinstance(look, str) else (look or LOOK)
    """img: float32 BGR 0..1 -> float32 BGR 0..1.
    scene: auto (detect) | autumn (full look) | city (gentle: natural skin, signs, buildings)."""
    orig = img.copy()
    H, W = img.shape[:2]
    scale = max(H, W) / 2576.0
    k, night = detect_scene(img)            # k = 1 full autumn look, 0 gentle city look
    if scene == "autumn":
        k = 1.0
    elif scene in ("city", "food"):
        k = 0.0
    if scene == "food":
        look = food_look(look)
    day = 1 - night

    def mix(autumn, city):
        return city + k * (autumn - city)

    # 1) tone: adaptive exposure toward a rich mid (median L ~46 autumn / ~50 city), firm blacks, S-curve
    #    night shots keep their exposure (no lifting dark streets into grey).
    lab = cv2.cvtColor(img, cv2.COLOR_BGR2LAB)
    L = lab[..., 0] / 100.0
    lo, med, hi = np.percentile(L, [0.5, 50, 98])
    bp = mix(look["bp"], 0.3) * lo * day
    L = np.clip((L - bp) / (1 - bp), 0, 1)                         # set black point
    med = (med - bp) / (1 - bp)
    pull = mix(look["pull"], 0.25) * day * (1 - 0.8 * float(smooth(hi, 0.88, 0.97)))
    target = np.clip((1 - pull) * med + pull * mix(look["target"], 0.50), 0.38, 0.58) if pull > 0 else med
    target = min(target, med + MAX_LIFT)            # never lift the midtones by more than this
    g = np.clip(np.log(target) / np.log(np.clip(med, 0.05, 0.95)), 0.75, 1.45)
    L = L ** g
    L = L + mix(look["scurve"], 0.07) * (1 - 0.6 * night) * np.sin((L - 0.5) * np.pi) * (1 - np.abs(2 * L - 1))   # S-curve
    L = L + 0.05 * (1 - L) ** 4 * day                              # keep a hint of shadow detail
    Lc = (np.clip(L, 0, 1) * 100).astype(np.float32)

    # 2) clarity, edge-preserving (less at night: noise)
    small = cv2.resize(Lc, None, fx=0.25, fy=0.25, interpolation=cv2.INTER_AREA)
    small = cv2.bilateralFilter(small, 0, 12, 8 * scale)
    base = cv2.resize(small, (W, H), interpolation=cv2.INTER_LINEAR)
    Lf = cv2.GaussianBlur(Lc, (0, 0), max(0.5, 1.5 * scale))     # mid-scale detail only: no noise boost
    lab[..., 0] = np.clip(Lc + look["clarity"] * (1 - 0.5 * night) * (Lf - base), 0, 100)
    img = cv2.cvtColor(lab, cv2.COLOR_LAB2BGR)

    # 3) selective colour (HSV, hue in degrees) - depth-preserving
    Lpre = lab[..., 0].copy()                                      # lightness after tone + clarity
    hsv = cv2.cvtColor(np.clip(img, 0, 1), cv2.COLOR_BGR2HSV)
    h, s, v = hsv[..., 0], hsv[..., 1], hsv[..., 2]
    colourful = np.clip((s - 0.04) / 0.12, 0, 1)
    colourful *= 1 - 0.6 * np.clip((v - 0.8) / 0.2, 0, 1) * np.clip(1 - s / 0.35, 0, 1)
    dskin = np.abs(((h - 20 + 180) % 360) - 180)
    skin = np.clip(1 - dskin / 22, 0, 1) * smooth(s, 0.1, 0.18) * (1 - smooth(s, 0.5, 0.65)) * smooth(v, 0.25, 0.4)
    keep = 1 - mix(0.15, 0.75) * skin
    pk = 0.0
    if protect is not None:                                        # "people" boxes: skin-like colours left natural
        dsk = np.abs(((h - 25 + 180) % 360) - 180)
        pk = 0.9 * protect * np.clip(1 - dsk / 30, 0, 1) * smooth(s, 0.08, 0.15) * (1 - smooth(s, 0.6, 0.75)) * smooth(v, 0.2, 0.35)
        keep = np.minimum(keep, 1 - pk)
    shade = look["shadow_sat"] + (1 - look["shadow_sat"]) * smooth(Lpre / 100, 0.08, 0.5)   # less colour boost in shadows
    yy = np.linspace(0, 1, H, dtype=np.float32)[:, None]
    sb = lambda x, sg: cv2.GaussianBlur(x.astype(np.float32), (0, 0), max(0.5, sg * scale))
    calm = 1 - 0.75 * sunset_mask(Lpre / 100, yy, v, h, sb) * day   # warm sunset sky: gentle
    dh = hue_curve(h, [(x, y - x) for x, y in HUE_MAP])
    h = (h + dh * colourful * mix(1.0, 0.25) * keep * look["hue"] * calm) % 360
    gain = 1 + (hue_curve(h, SAT_GAIN) - 1) * mix(1.0, 0.4) * (1 - 0.6 * night) * look["sat"] * calm
    vib = 1 + mix(0.35, 0.25) * look["vib"] * (1 - s)
    t = s * (1 + (gain * vib - 1) * colourful * keep * shade * (1 - HISAT * smooth(s, 0.45, 0.9)))
    kn = look["knee"]                                              # soft roll-off instead of hard clip at 1
    s = np.where(t < kn, t, kn + (1 - kn) * np.tanh((t - kn) / (1 - kn)))
    vg = 1 + (hue_curve(h, VAL_GAIN) - 1) * k * day * look["deep"] * calm
    v = np.clip(v * (1 + (vg - 1) * colourful * s * (1 - pk)), 0, 1)
    hsv[..., 0], hsv[..., 1], hsv[..., 2] = h, s, v
    img = cv2.cvtColor(hsv, cv2.COLOR_HSV2BGR)
    if look["keepL"] > 0:                                          # keep light/shade structure of the leaves
        lab2 = cv2.cvtColor(np.clip(img, 0, 1), cv2.COLOR_BGR2LAB)
        lab2[..., 0] = lab2[..., 0] + look["keepL"] * (Lpre - lab2[..., 0])
        img = cv2.cvtColor(lab2, cv2.COLOR_LAB2BGR)

    # 4) sky: clean blue + light dehaze, only where the bright top is already bluish (daytime)
    top = np.clip(1 - yy / 0.6, 0, 1)
    lum = img.mean(axis=2)
    bluish = np.clip(1 - np.abs(((h - 212 + 180) % 360) - 180) / 35, 0, 1) * np.clip(s / 0.1, 0, 1)
    sky = top * np.clip((lum - 0.45) / 0.3, 0, 1) * bluish * day
    sky = cv2.GaussianBlur(sky.astype(np.float32), (0, 0), max(0.5, 3 * scale))
    img = img + sky[..., None] * np.array([0.05, 0.0, -0.05], np.float32)

    # 5) optional soft pink horizon glow (off by default: refs keep skies clean)
    if glow:
        hz = np.exp(-((yy - 0.42) / 0.12) ** 2) * np.clip((lum - 0.5) / 0.25, 0, 1) * (1 - colourful * 0.8)
        hz = cv2.GaussianBlur(hz.astype(np.float32), (0, 0), max(0.5, 2 * scale))
        img = img + hz[..., None] * np.array([0.0, 0.02, 0.07], np.float32)

    # 6) split tone: warm shadows/mids, neutral highlights (lighter in the city, none at night)
    lab = cv2.cvtColor(np.clip(img, 0, 1), cv2.COLOR_BGR2LAB)
    Ln = lab[..., 0] / 100
    w = np.clip(1 - Ln, 0, 1) ** 1.5 * mix(1.0, 0.4) * day * look["warm"]
    lab[..., 1] += 0.5 * w
    lab[..., 2] += 4.5 * w
    # 6b) night lift: dark night shots get brighter mids; pure black stays black, lights don't clip
    if night > 0:
        p = max(float(np.percentile(lab[::8, ::8, 0], 75)) / 100, 0.02)
        a = night * min(max((NIGHT_LIFT - p) / (p * (1 - NIGHT_LIFT)), 0.0), 1.3)
        if a > 0:
            Ln = np.clip(lab[..., 0] / 100, 0, 1)
            r = (1 + a) / (1 + a * Ln)                       # L' = L*r : gain 1+a in shadows -> 1 at white
            lab[..., 0] = Ln * r * 100
            lab[..., 1:] *= (1 + 0.5 * (r - 1))[..., None]   # keep colour as it brightens
    img = cv2.cvtColor(lab, cv2.COLOR_LAB2BGR)

    img = np.clip(img, 0, 1)                    # 7) sharpening: see clean_detail(), at the output size

    return np.clip(orig + strength * (img - orig), 0, 1)


# ---------------------------------------------------------------------------------------------
# GPU version (PyTorch + CUDA). Same maths as retouch() above, step for step; used when
# --device is auto/cuda and a CUDA GPU is available. Output matches the CPU version to within
# rounding (checked: mean dE < 0.5).
# ---------------------------------------------------------------------------------------------
try:
    import torch
    import torch.nn.functional as F
except Exception:
    torch = None


def _t_srgb2lin(x):
    return torch.where(x <= 0.04045, x / 12.92, ((x + 0.055) / 1.055) ** 2.4)


def _t_lin2srgb(x):
    x = x.clamp(0, 1)
    return torch.where(x <= 0.0031308, x * 12.92, 1.055 * x.clamp_min(1e-12) ** (1 / 2.4) - 0.055)


def _t_bgr2lab(img):  # (3,H,W) BGR 0..1 -> (3,H,W) L 0..100, a, b   (OpenCV float conventions, D65)
    b, g, r = _t_srgb2lin(img.clamp(0, 1)).unbind(0)
    X = (0.412453 * r + 0.357580 * g + 0.180423 * b) / 0.950456
    Y = 0.212671 * r + 0.715160 * g + 0.072169 * b
    Z = (0.019334 * r + 0.119193 * g + 0.950227 * b) / 1.088754

    def f(t):
        return torch.where(t > 0.008856, t.clamp_min(0) ** (1 / 3), 7.787 * t + 16 / 116)
    fx, fy, fz = f(X), f(Y), f(Z)
    L = torch.where(Y > 0.008856, 116 * fy - 16, 903.3 * Y)
    return torch.stack([L, 500 * (fx - fy), 200 * (fy - fz)])


def _t_lab2bgr(lab):
    L, a, b = lab.unbind(0)
    fy = (L + 16) / 116
    Y = torch.where(L <= 8, L / 903.3, fy ** 3)
    fy = torch.where(L <= 8, 7.787 * Y + 16 / 116, fy)
    fx = a / 500 + fy
    fz = fy - b / 200

    def finv(t):
        return torch.where(t > 0.206893, t ** 3, (t - 16 / 116) / 7.787)
    X = finv(fx) * 0.950456
    Z = finv(fz) * 1.088754
    r = 3.240479 * X - 1.53715 * Y - 0.498535 * Z
    g = -0.969256 * X + 1.875991 * Y + 0.041556 * Z
    bb = 0.055648 * X - 0.204043 * Y + 1.057311 * Z
    return _t_lin2srgb(torch.stack([bb, g, r]))


def _t_bgr2hsv(img):
    b, g, r = img.unbind(0)
    v, _ = img.max(0)
    mn, _ = img.min(0)
    diff = v - mn
    s = torch.where(v > 0, diff / v.clamp_min(1e-12), torch.zeros_like(v))
    d = diff.clamp_min(1e-12)
    h = torch.where(v == r, 60 * (g - b) / d, torch.where(v == g, 120 + 60 * (b - r) / d, 240 + 60 * (r - g) / d))
    h = torch.where(diff > 0, h, torch.zeros_like(h))
    h = torch.where(h < 0, h + 360, h)
    return h, s, v


def _t_hsv2bgr(h, s, v):
    h = (h % 360) / 60
    i = torch.floor(h)
    f = h - i
    p, q, t = v * (1 - s), v * (1 - s * f), v * (1 - s * (1 - f))
    i = i.long() % 6
    r = torch.stack([v, q, p, p, t, v])
    g = torch.stack([t, v, v, q, p, p])
    b = torch.stack([p, p, t, v, v, q])
    idx = i.unsqueeze(0)
    return torch.cat([b.gather(0, idx), g.gather(0, idx), r.gather(0, idx)])


def _t_hue_curve(h, pts):
    xs = torch.tensor([p[0] for p in pts], dtype=torch.float32, device=h.device)
    ys = torch.tensor([p[1] for p in pts], dtype=torch.float32, device=h.device)
    xs = torch.cat([xs - 360, xs, xs + 360])
    ys = torch.cat([ys, ys, ys])
    i = torch.searchsorted(xs, h.contiguous(), right=True).clamp(1, len(xs) - 1)
    x0, x1, y0, y1 = xs[i - 1], xs[i], ys[i - 1], ys[i]
    return y0 + (y1 - y0) * ((h - x0) / (x1 - x0))


def _t_percentile(x, qs):
    s, _ = torch.sort(x.flatten())
    n = s.numel()
    out = []
    for q in qs:
        pos = q / 100 * (n - 1)
        lo = int(np.floor(pos)); hi = min(lo + 1, n - 1)
        out.append(float(s[lo] + (s[hi] - s[lo]) * (pos - lo)))
    return out


def _t_gauss(x, sigma):  # x: (C,H,W); OpenCV GaussianBlur(ksize=(0,0)) for float: ksize = round(8*sigma+1)|1, reflect-101
    k = int(round(sigma * 8 + 1)) | 1
    r = k // 2
    ax = torch.arange(k, device=x.device, dtype=torch.float32) - r
    w = torch.exp(-(ax ** 2) / (2 * sigma * sigma))
    w = w / w.sum()
    C = x.shape[0]
    y = F.pad(x.unsqueeze(0), (r, r, 0, 0), mode="reflect")
    y = F.conv2d(y, w.view(1, 1, 1, k).repeat(C, 1, 1, 1), groups=C)
    y = F.pad(y, (0, 0, r, r), mode="reflect")
    y = F.conv2d(y, w.view(1, 1, k, 1).repeat(C, 1, 1, 1), groups=C)
    return y.squeeze(0)


def _t_smooth(x, a, b):
    t = ((x - a) / (b - a)).clamp(0, 1)
    return t * t * (3 - 2 * t)


@torch.no_grad() if torch is not None else (lambda f: f)
def retouch_gpu(img_np, strength=1.0, glow=False, scene="auto", device="cuda", look=None, protect=None):
    """Same as retouch() but on the GPU. img_np: float32 BGR HxWx3 0..1 (numpy) -> numpy."""
    look = LOOKS[look] if isinstance(look, str) else (look or LOOK)
    H, W = img_np.shape[:2]
    scale = max(H, W) / 2576.0
    k, night = detect_scene(img_np)                      # tiny, stays on CPU
    if scene == "autumn":
        k = 1.0
    elif scene in ("city", "food"):
        k = 0.0
    if scene == "food":
        look = food_look(look)
    day = 1 - night

    def mix(autumn, city):
        return city + k * (autumn - city)

    orig = torch.from_numpy(np.ascontiguousarray(img_np.transpose(2, 0, 1))).to(device)

    # 1) tone
    lab = _t_bgr2lab(orig)
    L = lab[0] / 100.0
    lo, med, hi = _t_percentile(L, [0.5, 50, 98])
    bp = mix(look["bp"], 0.3) * lo * day
    L = ((L - bp) / (1 - bp)).clamp(0, 1)
    med = (med - bp) / (1 - bp)
    pull = mix(look["pull"], 0.25) * day * (1 - 0.8 * float(smooth(hi, 0.88, 0.97)))
    target = float(np.clip((1 - pull) * med + pull * mix(look["target"], 0.50), 0.38, 0.58)) if pull > 0 else med
    target = min(target, med + MAX_LIFT)            # never lift the midtones by more than this
    g = float(np.clip(np.log(target) / np.log(np.clip(med, 0.05, 0.95)), 0.75, 1.45))
    L = L ** g
    L = L + mix(look["scurve"], 0.07) * (1 - 0.6 * night) * torch.sin((L - 0.5) * np.pi) * (1 - (2 * L - 1).abs())
    L = L + 0.05 * (1 - L) ** 4 * day
    Lc = L.clamp(0, 1) * 100

    # 2) clarity: downsample + bilateral on the CPU with OpenCV (exactly as the CPU version; the small
    #    image is cheap), upsample back on the GPU
    small = cv2.resize(Lc.cpu().numpy(), None, fx=0.25, fy=0.25, interpolation=cv2.INTER_AREA)
    small = cv2.bilateralFilter(small, 0, 12, 8 * scale)
    base = F.interpolate(torch.from_numpy(small).to(device)[None, None], size=(H, W),
                         mode="bilinear", align_corners=False)[0, 0]
    Lf = _t_gauss(Lc[None], max(0.5, 1.5 * scale))[0]
    lab[0] = (Lc + look["clarity"] * (1 - 0.5 * night) * (Lf - base)).clamp(0, 100)
    img = _t_lab2bgr(lab)

    # 3) selective colour - depth-preserving
    Lpre = lab[0].clone()
    h, s, v = _t_bgr2hsv(img.clamp(0, 1))
    colourful = ((s - 0.04) / 0.12).clamp(0, 1)
    colourful = colourful * (1 - 0.6 * ((v - 0.8) / 0.2).clamp(0, 1) * (1 - s / 0.35).clamp(0, 1))
    dskin = (((h - 20 + 180) % 360) - 180).abs()
    skin = (1 - dskin / 22).clamp(0, 1) * _t_smooth(s, 0.1, 0.18) * (1 - _t_smooth(s, 0.5, 0.65)) * _t_smooth(v, 0.25, 0.4)
    keep = 1 - mix(0.15, 0.75) * skin
    pk = 0.0
    if protect is not None:
        pt = torch.from_numpy(protect).to(device)
        dsk = (((h - 25 + 180) % 360) - 180).abs()
        pk = 0.9 * pt * (1 - dsk / 30).clamp(0, 1) * _t_smooth(s, 0.08, 0.15) * (1 - _t_smooth(s, 0.6, 0.75)) * _t_smooth(v, 0.2, 0.35)
        keep = torch.minimum(keep, 1 - pk)
    shade = look["shadow_sat"] + (1 - look["shadow_sat"]) * _t_smooth(Lpre / 100, 0.08, 0.5)
    yy = torch.linspace(0, 1, H, device=device)[:, None]
    sb = lambda x, sg: _t_gauss(x[None], max(0.5, sg * scale))[0]
    calm = 1 - 0.75 * sunset_mask(Lpre / 100, yy, v, h, sb) * day
    dh = _t_hue_curve(h, [(x, y - x) for x, y in HUE_MAP])
    h = (h + dh * colourful * mix(1.0, 0.25) * keep * look["hue"] * calm) % 360
    gain = 1 + (_t_hue_curve(h, SAT_GAIN) - 1) * mix(1.0, 0.4) * (1 - 0.6 * night) * look["sat"] * calm
    vib = 1 + mix(0.35, 0.25) * look["vib"] * (1 - s)
    t = s * (1 + (gain * vib - 1) * colourful * keep * shade * (1 - HISAT * _t_smooth(s, 0.45, 0.9)))
    kn = look["knee"]
    s = torch.where(t < kn, t, kn + (1 - kn) * torch.tanh((t - kn) / (1 - kn)))
    vg = 1 + (_t_hue_curve(h, VAL_GAIN) - 1) * k * day * look["deep"] * calm
    v = (v * (1 + (vg - 1) * colourful * s * (1 - pk))).clamp(0, 1)
    img = _t_hsv2bgr(h, s, v)
    if look["keepL"] > 0:
        lab2 = _t_bgr2lab(img.clamp(0, 1))
        lab2[0] = lab2[0] + look["keepL"] * (Lpre - lab2[0])
        img = _t_lab2bgr(lab2)

    # 4) sky
    top = (1 - yy / 0.6).clamp(0, 1)
    lum = img.mean(0)
    bluish = (1 - (((h - 212 + 180) % 360) - 180).abs() / 35).clamp(0, 1) * (s / 0.1).clamp(0, 1)
    sky = top * ((lum - 0.45) / 0.3).clamp(0, 1) * bluish * day
    sky = _t_gauss(sky[None], max(0.5, 3 * scale))[0]
    img = img + sky[None] * torch.tensor([0.05, 0.0, -0.05], device=device)[:, None, None]

    # 5) optional glow
    if glow:
        hz = torch.exp(-((yy - 0.42) / 0.12) ** 2) * ((lum - 0.5) / 0.25).clamp(0, 1) * (1 - colourful * 0.8)
        hz = _t_gauss(hz[None], max(0.5, 2 * scale))[0]
        img = img + hz[None] * torch.tensor([0.0, 0.02, 0.07], device=device)[:, None, None]

    # 6) split tone
    lab = _t_bgr2lab(img.clamp(0, 1))
    w = (1 - lab[0] / 100).clamp(0, 1) ** 1.5 * mix(1.0, 0.4) * day * look["warm"]
    lab[1] += 0.5 * w
    lab[2] += 4.5 * w
    if night > 0:                                         # 6b) night lift
        p = max(_t_percentile(lab[0, ::8, ::8], [75])[0] / 100, 0.02)
        a = night * min(max((NIGHT_LIFT - p) / (p * (1 - NIGHT_LIFT)), 0.0), 1.3)
        if a > 0:
            Ln = (lab[0] / 100).clamp(0, 1)
            r = (1 + a) / (1 + a * Ln)
            lab[0] = Ln * r * 100
            lab[1:] = lab[1:] * (1 + 0.5 * (r - 1))[None]
    img = _t_lab2bgr(lab)

    img = img.clamp(0, 1)                       # 7) sharpening: see clean_detail(), at the output size

    out = (orig + strength * (img - orig)).clamp(0, 1)
    return out.permute(1, 2, 0).contiguous().cpu().numpy()


_GPU_LOCK = threading.Lock()


def avail_ram_gb():
    try:
        if sys.platform == "win32":
            import ctypes

            class MS(ctypes.Structure):
                _fields_ = [("dwLength", ctypes.c_ulong), ("dwMemoryLoad", ctypes.c_ulong),
                            ("ullTotalPhys", ctypes.c_ulonglong), ("ullAvailPhys", ctypes.c_ulonglong),
                            ("ullTotalPageFile", ctypes.c_ulonglong), ("ullAvailPageFile", ctypes.c_ulonglong),
                            ("ullTotalVirtual", ctypes.c_ulonglong), ("ullAvailVirtual", ctypes.c_ulonglong),
                            ("ullAvailExtendedVirtual", ctypes.c_ulonglong)]
            m = MS(); m.dwLength = ctypes.sizeof(MS)
            ctypes.windll.kernel32.GlobalMemoryStatusEx(ctypes.byref(m))
            return m.ullAvailPhys / 2 ** 30
        return os.sysconf("SC_AVPHYS_PAGES") * os.sysconf("SC_PAGE_SIZE") / 2 ** 30
    except Exception:
        return 16.0


def pick_device(want):
    if want == "cpu":
        return "cpu"
    ok = torch is not None and torch.cuda.is_available()
    if want == "cuda" and not ok:
        sys.exit("--device cuda: PyTorch with CUDA is not available "
                 "(pip install torch --index-url https://download.pytorch.org/whl/cu130)")
    return "cuda" if ok else "cpu"


def people_mask(boxes, H, W):
    """[[x0, y0, x1, y1], ...] as fractions of the (upright) photo -> soft-edged float32 mask HxW, or None."""
    if not boxes:
        return None
    m = np.zeros((H, W), np.float32)
    xs = (np.arange(W, dtype=np.float32) + 0.5) / W
    ys = (np.arange(H, dtype=np.float32) + 0.5) / H
    for x0, y0, x1, y1 in boxes:
        fx, fy = max((x1 - x0) * 0.2, 1e-4), max((y1 - y0) * 0.2, 1e-4)     # feathered edge: 20% of the box
        rx = np.clip(np.minimum(xs - x0 + fx, x1 + fx - xs) / fx, 0, 1)
        ry = np.clip(np.minimum(ys - y0 + fy, y1 + fy - ys) / fy, 0, 1)
        m = np.maximum(m, ry[:, None] * rx[None, :])
    return m


# "polish": the IG autumn finishing set in one number (0..1, scales every value; keys given next to it win).
# Tuned on the user's maple-lane example: bright leaf carpet, crimson canopy, fresh greens, warm light, open shadows.
POLISH = dict(sun=0.8, ground=0.8, greens=0.4, reds=0.6, temp=0.2, highlights=-0.3, shadows=0.35)

FINISH_KEYS = ("exposure", "highlights", "shadows", "temp", "tint", "sat", "sun", "ground", "greens", "reds")


def finish(rgb, p):
    """Per-photo touch-ups from a --params file (RGB float 0..1, numpy). All 0 = no change.
    exposure  -1..1  brighter/darker (EV-like, white stays white)
    highlights -1..1 negative = recover bright areas (sky, clouds), positive = brighter
    shadows   -1..1  positive = open up dark areas, negative = deeper
    temp      -1..1  positive = warmer, negative = cooler     tint -1..1  positive = magenta, negative = green
    sat       e.g. 0.85 less colour / 1.1 more colour
    sun       0..1   warm glow on the light that is already there (lit leaves, sunny patches on the path);
                     it cannot create sun on an overcast photo, only warm and lift what is brightest
    ground    0..1   fallen-leaf carpet in the lower part of the frame: brighter, livelier red/orange/yellow
    greens    -1..1  positive = fresher, lighter greens (contrast with red leaves); negative = calmer
    reds      0..1   richer crimson/scarlet maple: pink-salmon reds get deeper and denser (not neon: soft cap)"""
    if not any(p.get(k) for k in FINISH_KEYS if k != "sat") and p.get("sat", 1) == 1:
        return rgb
    lab = cv2.cvtColor(np.ascontiguousarray(rgb, dtype=np.float32), cv2.COLOR_RGB2LAB)
    L = lab[..., 0] / 100
    hl, sh = float(p.get("highlights", 0)), float(p.get("shadows", 0))
    if hl or sh:                                   # local (area) brightness decides what is highlight/shadow
        H, W = L.shape
        small = cv2.resize(L, None, fx=0.125, fy=0.125, interpolation=cv2.INTER_AREA)
        small = cv2.GaussianBlur(small, (0, 0), max(1.0, max(H, W) / 8 / 120))
        base = cv2.resize(small, (W, H), interpolation=cv2.INTER_LINEAR)
        # both terms are 0 at pure black and pure white: clipped sky stays white (no grey patches)
        L = L + (hl * 1.2 * smooth(base, 0.5, 0.85) + sh * 0.5 * (1 - smooth(base, 0.08, 0.45))) * L * (1 - L)
    ev = float(p.get("exposure", 0))
    if ev:
        a = 2 ** ev - 1
        L = L * (1 + a) / (1 + a * L)
    L = np.clip(L, 0, 1)
    sun, ground, greens = float(p.get("sun", 0)), float(p.get("ground", 0)), float(p.get("greens", 0))
    reds = float(p.get("reds", 0))
    if sun or ground or greens or reds:
        H, W = L.shape
        a_, b_ = lab[..., 1], lab[..., 2]
        C = np.hypot(a_, b_)
        hab = np.degrees(np.arctan2(b_, a_)) % 360                 # Lab hue: red ~30, orange ~60, yellow ~90, green ~140
        def band(c, w):
            return np.clip(1 - np.abs(((hab - c + 180) % 360) - 180) / w, 0, 1)
        lift = np.zeros_like(L); cgain = np.ones_like(L)
        if sun:
            small = cv2.resize(L, None, fx=0.125, fy=0.125, interpolation=cv2.INTER_AREA)
            sig = max(H, W) / 8 / 60
            rel = small - cv2.GaussianBlur(small, (0, 0), sig)          # brighter than its surroundings = lit
            lit = smooth(rel, 0.0, 0.10) * smooth(small, 0.35, 0.75)
            bloom = cv2.GaussianBlur(lit, (0, 0), sig * 0.6)            # soft spill of light around lit areas
            lit = cv2.resize(lit, (W, H), interpolation=cv2.INTER_LINEAR)
            bloom = cv2.resize(bloom, (W, H), interpolation=cv2.INTER_LINEAR)
            lift += sun * (0.12 * lit + 0.06 * bloom) * (1 - L)
            lab[..., 2] += sun * (6 * lit + 4 * bloom)
            lab[..., 1] += sun * 1.5 * lit
        if ground:
            yy = np.linspace(0, 1, H, dtype=np.float32)[:, None]
            gm = smooth(yy, 0.55, 0.8) * np.maximum(band(40, 45), band(85, 20)) * smooth(C, 10, 25)
            lift += ground * 0.12 * gm * (1 - L)
            cgain *= 1 + 0.3 * ground * gm
        if greens:
            gr = band(135, 40) * smooth(C, 5, 15)
            lift += greens * 0.06 * gr * (1 - L)
            cgain *= 1 + 0.18 * greens * gr
        if reds:
            rm = np.maximum(band(28, 22), 0.6 * band(5, 15)) * smooth(C, 12, 28) * smooth(L, 0.12, 0.3)
            lift -= reds * 0.07 * rm * L                                 # deeper, not brighter
            cgain *= 1 + reds * 0.4 * rm * (1 - smooth(C, 55, 80))      # soft cap: already-dense reds left alone
            hab_t = 32                                                   # pink/magenta reds -> crimson
            dh = (((hab_t - hab + 180) % 360) - 180) * band(15, 25) * 0.4 * reds
            ang = np.radians(hab + dh)
            Cn = C
            lab[..., 1] = np.cos(ang) * Cn; lab[..., 2] = np.sin(ang) * Cn
        L = np.clip(L + lift, 0, 1)
        lab[..., 1:] *= cgain[..., None]
    m = 0.4 + 0.6 * 4 * L * (1 - L)                # colour shifts mostly in the mids
    lab[..., 0] = L * 100
    lab[..., 2] += float(p.get("temp", 0)) * 6 * m
    lab[..., 1] += float(p.get("tint", 0)) * 4 * m
    lab[..., 1:] *= float(p.get("sat", 1))
    return np.clip(cv2.cvtColor(lab, cv2.COLOR_LAB2RGB), 0, 1)


def noise_level(L):
    """noise std of a lightness channel (0..100), Immerkaer's fast estimate; texture counts a little too."""
    k = np.array([[1, -2, 1], [-2, 4, -2], [1, -2, 1]], np.float32)
    r = cv2.filter2D(L[::2, ::2] if max(L.shape) > 3000 else L, -1, k)
    return float(np.sqrt(np.pi / 2) * np.abs(r[1:-1, 1:-1]).mean() / 6)


def clean_detail(rgb, night=0.0, amount=SHARPEN):
    """last step, at the output size: chroma denoise in flat areas + noise-aware sharpening of
    lightness only (no colour fringes; wiggles the size of the noise are not sharpened)."""
    H, W = rgb.shape[:2]
    scale = max(H, W) / 2576.0
    lab = cv2.cvtColor(np.ascontiguousarray(rgb, dtype=np.float32), cv2.COLOR_RGB2LAB)
    L = lab[..., 0].copy()
    bl = cv2.GaussianBlur(L, (0, 0), max(0.6, 1.0 * scale))
    d = L - bl
    n = min(max(noise_level(L), 0.4), 3.0)
    flat = 1 - smooth(cv2.GaussianBlur(np.abs(d), (0, 0), max(0.6, 2 * scale)), 1.0 * n, 3.0 * n)
    sc = max(0.6, (1.0 + night) * scale)                       # colour blotches: smooth a/b where it is flat
    for c in (1, 2):
        lab[..., c] += flat * (0.7 + 0.3 * night) * (cv2.GaussianBlur(lab[..., c], (0, 0), sc) - lab[..., c])
    lab[..., 0] = np.clip(L + amount * (1 - 0.5 * night) * d * smooth(np.abs(d), 1.0 * n, 3.0 * n), 0, 100)
    return np.clip(cv2.cvtColor(lab, cv2.COLOR_LAB2RGB), 0, 1)


def crop_to(rgb, p):
    """crop: "4:5" / "1:1" / "3:4" / "16:9" ... (largest box of that shape), centre at
    p["center"] = [x, y] (0..1, default middle); or crop: [x0, y0, x1, y1] as fractions."""
    c = p.get("crop")
    if not c:
        return rgb
    H, W = rgb.shape[:2]
    if isinstance(c, str):
        aw, ah = (float(x) for x in c.split(":"))
        w, h = (W, int(round(W * ah / aw))) if W * ah / aw <= H else (int(round(H * aw / ah)), H)
        cx, cy = p.get("center", [0.5, 0.5])
        x0 = int(np.clip(round(cx * W - w / 2), 0, W - w)); y0 = int(np.clip(round(cy * H - h / 2), 0, H - h))
        return rgb[y0:y0 + h, x0:x0 + w]
    x0, y0, x1, y1 = c
    return rgb[int(y0 * H):int(y1 * H), int(x0 * W):int(x1 * W)]


# ---------------------------------------------------------------------------------------------
# RAW input. Default (v13): the camera's own full-size rendering stored inside the RAW file is
# used, exactly like a HEIC/JPEG - for iPhone ProRAW that is the phone's processed photo (Deep
# Fusion detail, local tone mapping, Display P3), which tested clearly better than our own decode.
# --raw (or "raw": true per photo), or a file without a full-size preview: v12 decode - RAW data
# linear 16-bit, tone matched to the preview, soft highlight roll-off, light develop. Tested on
# iPhone 17 Pro Max ProRAW: softer (fine detail 17 vs 20, 35 vs 51), flatter, and only 0.33 EV of
# extra highlight data where the phone image was white - so it is opt-in.
# ---------------------------------------------------------------------------------------------
RAW_LOCAL = 0.45     # local contrast of the RAW develop (phone-like punch)
RAW_SHARP = 0.6      # capture sharpening of the RAW develop (RAW is not sharpened in camera)
RAW_COLOUR = 1.08    # a touch more colour, as the phone's own rendering has


def _srgb_enc(x):
    x = np.clip(x, 0, None)
    return np.where(x <= 0.0031308, 12.92 * x, 1.055 * np.power(x, 1 / 2.4) - 0.055)


def _srgb_dec(x):
    return np.where(x <= 0.04045, x / 12.92, np.power((x + 0.055) / 1.055, 2.4))


def _lstar(Y):
    return 116 * np.where(Y > 0.008856, np.cbrt(Y), 7.787 * Y + 16 / 116) - 16


def _y_of_l(L):
    fy = (L + 16) / 116
    return np.where(L > 8, fy ** 3, L / 903.3)


def _lum(rgb):
    return 0.2126 * rgb[..., 0] + 0.7152 * rgb[..., 1] + 0.0722 * rgb[..., 2]


def raw_tone(lin, preview):
    """lin: linear sRGB float HxWx3; preview: the camera's 8-bit rendering (any size/orientation) or None.
    -> display-referred float RGB 0..1, preview-like tone, soft highlight shoulder (no clipping)."""
    H, W = lin.shape[:2]
    sw, sh = max(W // 8, 64), max(H // 8, 64)
    small = cv2.resize(lin, (sw, sh), interpolation=cv2.INTER_AREA)
    x = np.log2(np.clip(_lum(small), 1e-6, None)).ravel()
    q = np.linspace(0.0005, 0.9995, 600)
    xq = np.quantile(x, q)
    if preview is not None:                       # quantiles are orientation-independent
        pv = cv2.resize(preview, (sw, sh), interpolation=cv2.INTER_AREA).astype(np.float32) / 255
        yq = np.quantile(_lstar(_lum(_srgb_dec(pv))).ravel(), q)
    else:                                         # no preview: plain exposure to median L* ~45
        g = 0.15 / max(float(np.median(_lum(small))), 1e-6)
        yq = _lstar(np.clip(2.0 ** xq * g, 0, 1))
    xq, idx = np.unique(xq, return_index=True)
    yq = np.maximum.accumulate(yq[idx])
    k = int(np.searchsorted(yq, 88.0))            # soft shoulder above L*=88 up to ~99 at RAW max
    xmax = max(np.log2(max(float(_lum(lin).max()), 1e-6)), xq[-1] + 1e-3) + 4
    if k < len(xq) - 2:
        xk, yk, span = xq[k], yq[k], 99.0 - yq[k]
        j = max(k - 20, 0)
        slope = max((yq[k] - yq[j]) / max(xq[k] - xq[j], 1e-3), 1.0)
        xx = np.concatenate([xq, [xmax]])
        yy = np.concatenate([yq[:k], yk + span * (1 - np.exp(-(xx[k:] - xk) * slope / span))])
    else:
        xx, yy = np.concatenate([xq, [xmax]]), np.concatenate([yq, [99.5]])
    Y = _lum(lin)
    ratio = _y_of_l(np.interp(np.log2(np.clip(Y, 1e-6, None)), xx, yy)) / np.clip(Y, 1e-6, None)
    out = lin * ratio[..., None]
    m = out.max(axis=2, keepdims=True)            # a channel over 1: blend toward grey, keep hue
    Yo = _lum(out)[..., None]
    out = out + np.clip((m - 1) / np.clip(m - Yo, 1e-6, None), 0, 1) * (Yo - out)
    return np.clip(_srgb_enc(np.clip(out, 0, 1)), 0, 1).astype(np.float32)


def raw_develop(rgb):
    """phone-like develop for RAW: edge-aware local contrast, a little midtone contrast, capture
    sharpening on lightness only, a touch more colour."""
    lab = cv2.cvtColor(np.ascontiguousarray(rgb, dtype=np.float32), cv2.COLOR_RGB2LAB)
    L = lab[..., 0] / 100
    H, W = L.shape
    sc = max(H, W) / 4000
    small = cv2.resize(L, None, fx=0.25, fy=0.25, interpolation=cv2.INTER_AREA)
    base = cv2.resize(cv2.bilateralFilter(small, 0, 0.15, 25 * sc), (W, H), interpolation=cv2.INTER_LINEAR)
    L = L + RAW_LOCAL * (L - base) * (1 - np.abs(2 * L - 1) ** 2)
    L = L + 0.06 * np.sin((L - 0.5) * np.pi) * (1 - np.abs(2 * L - 1))
    L = L + RAW_SHARP * (L - cv2.GaussianBlur(L, (0, 0), max(sc, 0.5)))
    lab[..., 0] = np.clip(L, 0, 1) * 100
    lab[..., 1:] *= RAW_COLOUR
    return np.clip(cv2.cvtColor(lab, cv2.COLOR_LAB2RGB), 0, 1).astype(np.float32)


def _raw_exif(src):
    """EXIF of a TIFF-based RAW (DNG etc.) without the image-structure tags; empty if unreadable."""
    exif = Image.Exif()
    try:
        exif = Image.open(src).getexif()
    except Exception:
        pass
    for tag in (0x0112, 0x0100, 0x0101, 0x0102, 0x0103, 0x0106, 0x0111, 0x0115, 0x0116, 0x0117, 0x011C, 0x014A):
        exif.pop(tag, None)                       # orientation applied; drop TIFF image-structure tags
    return exif


_ORIENT = {2: Image.Transpose.FLIP_LEFT_RIGHT, 3: Image.Transpose.ROTATE_180, 4: Image.Transpose.FLIP_TOP_BOTTOM,
           5: Image.Transpose.TRANSPOSE, 6: Image.Transpose.ROTATE_270, 7: Image.Transpose.TRANSVERSE,
           8: Image.Transpose.ROTATE_90}


def load_raw_preview(src):
    """RAW file -> the camera's own full-size JPEG rendering inside it: (float RGB 0..1, upright; EXIF; ICC),
    or None when the file has no full-size (>= 90% of the RAW size) JPEG preview."""
    import io
    try:
        with rawpy.imread(str(src)) as r:
            t = r.extract_thumb()
            if t.format != rawpy.ThumbFormat.JPEG:
                return None
            pv = Image.open(io.BytesIO(t.data))
            if max(pv.size) < 0.9 * max(r.sizes.width, r.sizes.height):
                return None
    except Exception:
        return None
    o = pv.getexif().get(0x0112)
    if o:
        pv = ImageOps.exif_transpose(pv)
    else:
        try:
            o = Image.open(src).getexif().get(0x0112, 1)
        except Exception:
            o = 1
        if o in _ORIENT:
            pv = pv.transpose(_ORIENT[o])
    icc = pv.info.get("icc_profile")
    rgb = np.asarray(pv.convert("RGB"), dtype=np.float32) / 255.0
    return rgb, _raw_exif(src), icc


def load_raw(src):
    """RAW file -> (float RGB 0..1, upright; EXIF; ICC None = sRGB)."""
    with rawpy.imread(str(src)) as r:
        lin = r.postprocess(output_bps=16, gamma=(1, 1), no_auto_bright=True, use_camera_wb=True,
                            output_color=rawpy.ColorSpace.sRGB).astype(np.float32) / 65535.0
        preview = None
        try:
            t = r.extract_thumb()
            if t.format == rawpy.ThumbFormat.JPEG:
                import io
                preview = np.asarray(Image.open(io.BytesIO(t.data)).convert("RGB"))
            elif t.format == rawpy.ThumbFormat.BITMAP:
                preview = np.asarray(t.data)[..., :3]
        except Exception:
            preview = None
    try:
        lin *= 2 ** float(Image.open(src).tag_v2.get(50730, 0.0))   # DNG BaselineExposure
    except Exception:
        pass
    rgb = raw_develop(raw_tone(lin, preview))
    return rgb, _raw_exif(src), None


def _worker_init(threads):
    cv2.setNumThreads(threads)


def process(args):
    src, dst, strength, glow, quality, scene, look, params, ig, device = args
    alpha = None
    params = dict(params or {})
    raw_decode = bool(params.pop("raw", False))
    raw_how = ""
    loaded = None
    if Path(src).suffix.lower() in RAW_EXTS:
        if not raw_decode:                        # default: the camera's own rendering inside the file
            loaded = load_raw_preview(src)
            raw_how = ", RAW file: camera rendering"
        if loaded is None:                        # --raw, or no full-size preview: decode the RAW data
            loaded = load_raw(src)
            raw_how = ", RAW decoded" + ("" if raw_decode else " (no full-size preview)")
        rgb, exif, icc = loaded
    else:
        im = ImageOps.exif_transpose(Image.open(src))
        icc = im.info.get("icc_profile")
        exif = im.getexif()
        if 0x0112 in exif:
            exif[0x0112] = 1  # orientation already applied
        alpha = im.getchannel("A") if im.mode in ("RGBA", "LA") else None
        rgb = np.asarray(im.convert("RGB"), dtype=np.float32) / 255.0
    bgr = rgb[..., ::-1].copy()
    nature0, night0 = detect_scene(bgr)
    label = scene_label(nature0, night0) if scene == "auto" else f"{scene} (forced)"
    protect = people_mask((params or {}).get("people"), *bgr.shape[:2])
    out = None
    if device == "cuda":
        with _GPU_LOCK:  # one photo on the GPU at a time; loading/saving of others overlaps
            try:
                out = retouch_gpu(bgr, strength, glow, scene, look=look, protect=protect)[..., ::-1]
            except torch.cuda.OutOfMemoryError:  # huge photo / GPU busy with something else
                torch.cuda.empty_cache()
                label += " - GPU out of memory, done on CPU"
        if out is None:
            out = retouch(bgr, strength, glow, scene, look, protect)[..., ::-1]
    else:
        out = retouch(bgr, strength, glow, scene, look, protect)[..., ::-1]
    del bgr, rgb, protect
    igw = 0
    if ig is not None:
        ig, igw = ig
    if ig is not None:                        # Instagram set: per-photo "ig" crop, default 4:5 centred
        params = dict(params or {}); params.pop("crop", None); params.pop("center", None)
        params.update(dict({"crop": ig}, **params.pop("ig", {})))
    if params:
        out = crop_to(finish(out, params), params)
        label += ", params: " + " ".join(f"{k}={v}" for k, v in params.items() if k not in ("note", "look", "scene", "people", "ig"))
        if params.get("people"):
            label += f" people={len(params['people'])} box"
    if ig is not None and igw and out.shape[1] > igw:   # IG export size: our resize, not Instagram's
        out = cv2.resize(np.ascontiguousarray(out), (igw, round(out.shape[0] * igw / out.shape[1])),
                         interpolation=cv2.INTER_AREA)
    out = clean_detail(out, night0, SHARPEN * min(strength, 1.0))
    res = Image.fromarray((out * 255 + 0.5).astype(np.uint8))
    if alpha is not None and dst.suffix.lower() in (".png", ".webp", ".tif", ".tiff"):
        res.putalpha(alpha)
    kw = {}
    if icc:
        kw["icc_profile"] = icc
    if dst.suffix.lower() in (".jpg", ".jpeg", ".webp"):
        kw["quality"] = quality
    if dst.suffix.lower() in (".jpg", ".jpeg"):
        kw["exif"] = exif.tobytes()
        kw["subsampling"] = 0
    dst.parent.mkdir(parents=True, exist_ok=True)
    try:
        res.save(dst, **kw)
    except OSError as e:
        raise OSError(f"cannot write {dst} - is it open in another program (photo viewer, editor)? "
                      f"Close it and re-run with --overwrite. ({e})") from None
    return f"{dst}  [{label}{raw_how}{', look=' + look if look != 'depth' else ''}]"


def collect(inputs, suffix):
    files = []
    for p in map(Path, inputs):
        if p.is_dir():
            files += [f for f in sorted(p.rglob("*")) if f.suffix.lower() in EXTS]
        elif p.is_file():
            files.append(p)
        else:
            print(f"skip (not found): {p}", file=sys.stderr)
    files = [f for f in files if not f.stem.endswith(suffix)]  # don't re-edit outputs
    raws = {(f.parent, f.stem.lower()) for f in files if f.suffix.lower() in RAW_EXTS}
    keep = []
    for f in files:                               # RAW+JPEG/HEIC pair: same output name - use the RAW
        if f.suffix.lower() not in RAW_EXTS and (f.parent, f.stem.lower()) in raws:
            print(f"skip (RAW of the same photo is used): {f}")
        else:
            keep.append(f)
    return keep


def main():
    ap = argparse.ArgumentParser(description=__doc__, formatter_class=argparse.RawDescriptionHelpFormatter)
    ap.add_argument("inputs", nargs="+")
    ap.add_argument("-o", "--out", help="output folder (default: next to each original)")
    ap.add_argument("--strength", type=float, default=1.0)
    ap.add_argument("--look", choices=sorted(LOOKS), default="depth",
                    help="depth: vivid but natural (default); bold: stronger colour, softer clarity (hero shots)")
    ap.add_argument("--glow", action="store_true", help="add a soft pink glow near the horizon (sunrise / misty-mountain shots)")
    ap.add_argument("--no-glow", action="store_true", help=argparse.SUPPRESS)  # old flag, glow is off by default now
    ap.add_argument("--params", help="JSON file with per-photo settings: {\"IMG_1001\": {\"scene\": \"food\", "
                    "\"exposure\": 0.2, ...}, \"*\": {...for all}} - keys: look scene strength exposure highlights "
                    "shadows temp tint sat sun ground greens reds polish crop center people ig note")
    ap.add_argument("--scene", choices=["auto", "autumn", "city", "food"], default="auto",
                    help="auto: detect per photo (default); autumn: full look always; city: gentle look always; food: natural, light touch")
    ap.add_argument("--ig-width", type=int, default=IG_WIDTH, help="--ig output width (0 = keep full size)")
    ap.add_argument("--ig", nargs="?", const="4:5", default=None, metavar="RATIO",
                    help="Instagram set: crop every photo (default 4:5) using each photo's \"ig\" entry in --params, "
                         "e.g. \"ig\": {\"center\": [0.5, 0.4]} or {\"crop\": \"1:1\"}; write to a separate -o folder")
    ap.add_argument("--suffix", default="_ig")
    ap.add_argument("--quality", type=int, default=95)
    ap.add_argument("--device", choices=["auto", "cuda", "cpu"], default="auto",
                    help="auto: GPU (CUDA) if PyTorch can see one, else CPU")
    ap.add_argument("--jobs", type=int, default=0,
                    help="parallel photos (default: GPU 3 loader threads; CPU min(cores-1, 6, free RAM / 5 GB))")
    ap.add_argument("--overwrite", action="store_true")
    ap.add_argument("--raw", action="store_true",
                    help="RAW files (.dng...): decode the RAW data instead of using the camera's own full-size "
                         "rendering inside the file (default). Softer/flatter on iPhone ProRAW; per photo: \"raw\": true")
    a = ap.parse_args()

    params = {}
    if a.params:
        params = json.loads(Path(a.params).read_text(encoding="utf-8"))
    files = collect(a.inputs, a.suffix)
    if not files:
        sys.exit("no images found")
    tasks = []
    for f in files:
        ext = ".jpg" if f.suffix.lower() in TO_JPEG else f.suffix
        d = (Path(a.out) if a.out else f.parent) / f"{f.stem}{a.suffix}{ext}"
        if d.exists() and not a.overwrite:
            print(f"exists, skip: {d}")
            continue
        p = dict(params.get("*", {}), **params.get(f.stem, params.get(f.name, {})))
        if p.get("polish"):
            pol = float(p.pop("polish"))
            p = dict({k: round(v * pol, 3) for k, v in POLISH.items()}, **p)
        p.pop("polish", None)
        if a.raw and f.suffix.lower() in RAW_EXTS:
            p.setdefault("raw", True)
        if f.suffix.lower() not in RAW_EXTS:
            p.pop("raw", None)
        tasks.append((f, d, float(p.pop("strength", a.strength)), a.glow and not a.no_glow, a.quality,
                      p.pop("scene", a.scene), p.pop("look", a.look), p, (a.ig, a.ig_width) if a.ig else None))

    if not tasks:
        print("nothing to do"); return
    device = pick_device(a.device)
    cpus = os.cpu_count() or 2
    if device == "cuda":
        jobs = a.jobs or 3
        print(f"device: GPU ({torch.cuda.get_device_name(0)}), {jobs} loader threads")
        ex = ThreadPoolExecutor(max_workers=jobs)
    else:
        # each ~24 MP photo needs ~4-5 GB RAM while processing: don't start more than RAM allows
        jobs = a.jobs or max(1, min(cpus - 1, 6, int(avail_ram_gb() // 5)))
        print(f"device: CPU, {jobs} parallel photos")
        ex = ProcessPoolExecutor(max_workers=jobs, initializer=_worker_init, initargs=(max(1, cpus // jobs),))
    tasks = [t + (device,) for t in tasks]

    ok = 0
    with ex:
        futs = {ex.submit(process, t): t[0] for t in tasks}
        for fut, src in futs.items():
            try:
                print("done:", fut.result()); ok += 1
            except Exception as e:
                print(f"FAILED {src}: {e}", file=sys.stderr)
    print(f"{ok}/{len(tasks)} images retouched")


if __name__ == "__main__":
    main()
```
