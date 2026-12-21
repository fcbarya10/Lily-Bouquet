# 🦋 Lily Bouquet

**A spinning bouquet of pink lilies and roses, built from glittering dust by a blue morpho butterfly, written entirely in code-like words.**

A blue butterfly flutters in out of the dark, trailing 40,000 specks of glittering dust. The dust settles and builds a bouquet from the bottom up: first the pink wrapping paper and cream bow, then the roses, leaves and lilies. The lilies open, and the bouquet starts to turn while the butterfly circles it. Halfway through each turn the camera glides in for a close look at one lily, then pulls back out. Every frame is printed onto a grid of monospace text that reads like code, in one Python file.

<p align="center">
  <img src="assets/preview.webp" width="360" alt="Animated preview of the lily bouquet: a blue butterfly trails dust that builds a bouquet of lilies and roses, which then spins">
</p>

<p align="center"><sub>Preview at reduced size and frame rate. The real render is 1440×2560 at 30 FPS.</sub></p>

## The 15-second loop

| Butterfly | Build | Wrap | Bloom | Spin | Close-up |
| :---: | :---: | :---: | :---: | :---: | :---: |
| <img src="assets/1-butterfly.png" width="130" alt="The butterfly flying in with a trail of dust"> | <img src="assets/2-build.png" width="130" alt="The dust building the base of the bouquet"> | <img src="assets/3-wrap.png" width="130" alt="The wrapped bouquet taking shape"> | <img src="assets/4-bloom.png" width="130" alt="The lilies opening"> | <img src="assets/5-spin.png" width="130" alt="The finished bouquet spinning with the butterfly"> | <img src="assets/6-closeup.png" width="130" alt="The camera close up on one lily"> |
| A butterfly flies in, trailing dust | The dust builds the bouquet | The wrap and flowers take shape | The lilies open | The bouquet spins | The camera glides in close |

The first 4 seconds build the bouquet from dust and open the lilies. In the 11-second loop the bouquet turns once all the way round, slowing down while the camera zooms in on one lily and pulls back out, and the butterfly circles it the whole time.

## Written in code

Look closely and the picture is made of little pieces of code. Each part has three versions of its word, from short for shadows to long for bright spots, so the text itself gets richer where the light falls:

| Part | Shadow | Mid-tone | Light |
| --- | --- | --- | --- |
| Lilies | `~;` | `lily()` | `bloom{}lily()` |
| Stamens | `i;` | `ij` | `01` |
| Roses | `(;)` | `rose()` | `rose(){}` |
| Leaves | `;,` | `leaf;` | `leaf()` |
| Paper | `:;` | `wrap=` | `paper[]=` |
| Ribbon | `=-` | `bow()` | `ribbon[]` |
| Butterfly | `\/` | `fly()` | `morpho{}` |
| Dew drops | `o` | `o` | `@` |

<p align="center">
  <img src="assets/closeup-butterfly.png" width="420" alt="Close-up of the blue butterfly written in morpho{} with its body in fly()">
  <img src="assets/closeup-lily.png" width="420" alt="Close-up of a lily written in bloom{}lily() with stamens in 01">
</p>

<p align="center"><sub>Close-ups at full resolution: the morpho butterfly (left) and the heart of a lily with its stamens (right).</sub></p>

## Features

- **Made of code-like text.** Each frame is a grid of thousands of monospace characters, with words that change with the light.
- **A full 3D bouquet.** 9 pink lilies with spotted petals, dew drops, stamens and orange anthers, 27 pink and cream roses, and 26 leaves, all modelled in 3D.
- **Wrapped and tied.** Pink wrapping paper and a cream satin bow.
- **A blue morpho butterfly.** Its wings shade from bright blue to a dark edge, and it flaps and circles the bouquet throughout the loop.
- **Built from dust.** In the intro, 40,000 glittering specks fly out behind the butterfly and land to build the bouquet from the bottom up, then the lilies open one after another.
- **A cinematic camera.** The bouquet turns once per loop, and the camera glides in for a close-up of one lily before pulling back out.
- **Lighting.** A soft key light from the upper left, a warm rim light from the side, and gentle breathing as the lilies open and close slightly.
- **Smooth live preview.** The preview renders on several threads and lowers its detail on its own if your computer can't keep up.
- **Video export.** Save an MP4 that's ready for Instagram, TikTok or YouTube Shorts.

## Requirements

- Python 3 (tested with Python 3.13)
- [NumPy](https://numpy.org/), [pygame-ce](https://pyga.me/) and [imageio with ffmpeg](https://imageio.readthedocs.io/)

## Setup

```bash
py -m pip install numpy pygame-ce "imageio[ffmpeg]"
```

Or install from the requirements file:

```bash
py -m pip install -r requirements.txt
```

> On macOS or Linux, use `python3` in place of `py`.

## Live preview

```bash
py python/lily_bouquet.py
```

The animation plays straight away, drawn live. You can resize the window and it redraws to fit.

| Key | Action |
| --- | --- |
| `Space` | Pause or resume |
| `R` | Restart from the beginning |
| `S` | Record a lossless video |
| `Shift` + `S` | Record a video for social media |
| `Esc` | Cancel a recording, or quit |

While recording, the window shows each frame as it's saved at full size and full detail, with the progress in the title bar.

## Record the video

```bash
py python/lily_bouquet.py --export social
```

This renders the full 15-second loop without opening a window and saves it to `video/lily_bouquet.mp4`, showing the frame count as it goes.

| Option | What it does |
| --- | --- |
| `--export social` | High-quality H.264 MP4 (yuv420p, CRF 14, fast start), plays everywhere and is ready to upload |
| `--export lossless` | Lossless H.264 RGB MP4 for editing, saved as `video/lily_bouquet_lossless.mp4` |
| `--scale 2` | Render at 4K (2160×3840). Any value from 0.2 to 4 works. The default is 1.333 (1440×2560). |

For example, a 4K social video:

```bash
py python/lily_bouquet.py --export social --scale 2
```

## How it works

1. **Arrange the bouquet.** Lilies are placed in two rings on a dome, and roses fill the gaps between them. Leaves, paper and ribbon are added around them.
2. **Build it from points.** Every petal, rose, leaf, sheet of paper and the butterfly's wings are covered in 3D points, each with a colour and a surface direction. Points that can never be seen from outside are dropped.
3. **Animate it.** For each moment in time the script works out how far the dust has built the bouquet, how open each lily is, where the butterfly is and how its wings beat, and where the camera is.
4. **Find what's visible.** The points are projected through the turning, zooming camera, and only the nearest point in each character cell is kept, with dark outlines where parts overlap.
5. **Light it.** Every point is shaded by the key and rim lights.
6. **Turn it into text.** Each cell gets a character from the word for what's there, using the short, medium or long version depending on how bright it is, tinted with the colour underneath. During the intro the flying dust is drawn on top.

## Make it your own

All the settings are plain constants at the top of `python/lily_bouquet.py`. A few worth playing with:

| Setting | What it changes |
| --- | --- |
| `USERNAME` | The signature in the bottom-left corner |
| `TOKENS` | The three words each part is written in, from dark to bright |
| `LILY_PINK`, `LILY_DEEP`, `LILY_SPOT` | Colours of the lilies |
| `ROSE_PINK`, `ROSE_CREAM`, `ROSE_CREAM_RATIO` | Rose colours and how many are cream |
| `PAPER_LIGHT`, `RIBBON_LIGHT` | Colours of the wrapping paper and bow |
| `BUTTERFLY`, `MORPHO_BLUE`, `BUTTERFLY_FLAPS` | Turn the butterfly on or off, its colour and how fast it flaps |
| `CLOSEUP_LILY`, `CLOSEUP_ZOOM`, `CLOSEUP_TIMES` | Which lily the camera visits, how close it gets and when |
| `INTRO_DOTS` | How many specks of dust build the bouquet |
| `CHAR_SIZE` | Letter size. Smaller means more letters and more detail. |
| `INTRO_SECONDS`, `LOOP_SECONDS`, `FPS` | Length and frame rate of the animation |

## Project structure

```
lily-bouquet/
├── python/
│   └── lily_bouquet.py   # the whole animation: bouquet, butterfly, camera, text, preview, export
├── assets/               # images used in this README
├── video/                # exported videos are saved here (not committed)
├── requirements.txt
├── LICENSE
└── README.md
```

## Notes

- The messages the script prints in the terminal are in Turkish.
- Exported videos go to the `video/` folder next to `python/`, which `.gitignore` keeps out of the repository.

## License

Released under the [MIT License](LICENSE). You're free to use, change and share this project, including in your own work, as long as you keep the copyright notice.
