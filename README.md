# Iron Man → Doctor Doom, in dots

A 31-second 3D animation for the browser, drawn entirely with glowing dots. Iron Man assembles during one full turn of the camera, his mask becomes Doctor Doom's, and the rest of Doom builds around it.

![Six moments from the animation](docs/sequence.jpg)

## Watch it

1. Download the project: **Code → Download ZIP** and unzip it, or

   ```sh
   git clone https://github.com/vaib-pod/dr_doom.git
   ```

2. Open `index.html` in a recent version of Chrome, Edge, Firefox or Safari.

There is nothing to install, and no server or internet connection is needed. `index.html` is about 29 MB because all the dot data is inside it.

| Control | Action |
|---|---|
| `Space`, `R`, or click | Replay from the start |

You can also add these to the end of the address:

| Option | Effect |
|---|---|
| `?loop` | Repeat continuously |
| `?t=14.2` | Freeze at that second |
| `?debug` | Show time, frame rate, dot count and camera position |

Combine them with `&`, for example `index.html?debug&t=14.2`.

## What happens

| Time | Scene |
|---|---|
| 0–9 s | The camera makes a 360° turn while Iron Man builds from the waist up |
| 8–11 s | Zoom in on his mask |
| 11–13.5 s | The gold faceplate becomes Doom's mask and the red helmet opens into his hood |
| 14–18.5 s | Down to the chest, where the silver chain forms link by link |
| 19–23 s | Around to the back as the cape forms |
| 23–31 s | Zoom out while the armour completes the figure |

![Doom's mask, close up](docs/mask.jpg)

## How it works

- **The dots come from 3D models.** A Python script spreads about 875,000 evenly spaced dots over the two models. Each dot stores its position, colour, surface direction and shadow.
- **The browser animates them with WebGL.** There are no runtime libraries. Shaders move and light every dot, and each mask dot is paired with one on the other mask so that eyes land on eyes and chin on chin.
- **Only dots are visible.** A simplified mesh is used invisibly, to hide dots on the far side of a figure.
- **Detail adapts.** Dots too fine for the current view are skipped. If a computer cannot keep up, the page switches to fewer, slightly larger dots.

| File | Purpose |
|---|---|
| `index.html` | The finished animation. Generated, so edit the template instead |
| `bust-template.html` | Source of the page: shaders, timings, camera path and titles |
| `bake_bust.py` | Turns the models into dots and writes `index.html` |
| `model.py` | Small reader for `.glb` files, used by the bake |
| `requirements.txt` | Python packages for the bake |

## Rebuild or change it

You only need this if you want to modify the animation.

1. Download both models from Sketchfab in **GLB** format (a free account is needed). They are not included in this repository. Put them in the project folder with exactly these names:

   | Model | Save as |
   |---|---|
   | [Iron-Man Mark 85 \| Rigged](https://sketchfab.com/3d-models/iron-man-mark-85-rigged-dde1085c464d4f8da259fe6669ae4dd2) | `iron-man_mark_85__rigged.glb` |
   | [Victor von Doom](https://sketchfab.com/3d-models/victor-von-doom-ad36ba22e3744acdaf4d724b58408a6a) | `victor_von_doom.glb` |

2. Install the packages (developed with Python 3.13):

   ```sh
   pip install -r requirements.txt
   ```

3. Build the page. This takes a few minutes and several GB of memory:

   ```sh
   python bake_bust.py
   ```

After the first build the dots are cached, so changes to `bust-template.html` only need:

```sh
python bake_bust.py --page
```

To re-sample a single figure, use `python bake_bust.py doom` or `python bake_bust.py iron`.

In the template, `startOf` sets when each part appears and `PATH` is the camera route. Dot spacing is set by `SPACING` in `bake_bust.py`.

## Troubleshooting

- **"This animation needs WebGL":** turn on hardware acceleration in the browser settings and reload.
- **Choppy playback:** close other heavy tabs, make the window smaller, or plug in the laptop.
- **Black screen at first:** the opening second is nearly dark, and the page may take a few seconds to load.

## Credits

The dots are derived from these models, both licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). They were posed, cropped, sampled into dots and recoloured for this project.

- **[Iron-Man Mark 85 | Rigged](https://sketchfab.com/3d-models/iron-man-mark-85-rigged-dde1085c464d4f8da259fe6669ae4dd2)** by [9A Films / Nihar Arora](https://sketchfab.com/Nihar-9Afilms)
- **[Victor von Doom](https://sketchfab.com/3d-models/victor-von-doom-ad36ba22e3744acdaf4d724b58408a6a)** by [Little Cammie](https://sketchfab.com/Ca271m)

This is an unofficial fan project, not affiliated with or endorsed by Marvel. Iron Man and Doctor Doom are trademarks of Marvel.
