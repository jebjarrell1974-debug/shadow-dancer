# Shadow Dancer

Stand in front of a webcam and your shadow dances inside the music visuals.

The microphone hears the room and drives the visuals. The camera finds your body and turns it into a shadow, a cutout or a glowing trail on top. Move hard and the picture moves with you. I built it to put on a TV in a room with loud music.

It's one HTML file. There's nothing to install.

## Try it

A browser only hands over the camera on `https` or `localhost`, so serve the folder instead of opening the file:

```bash
git clone https://github.com/jebjarrell1974-debug/shadow-dancer.git
cd shadow-dancer
python3 -m http.server 8000
```

Open <http://localhost:8000>, press **Start**, and allow the camera and mic. You need the internet the first time, because the visuals and the body tracking load from a public library site.

**No camera handy?** Open <http://localhost:8000/?selftest> and a made-up dancer steps in.

## Get a good picture

- Stand about 10 feet back if you want your whole body in it. Press `G` for a box that shows where to stand.
- Press `B`, then step out of the frame for 3 seconds. It learns the empty room and gives you a sharper edge.
- Keep the camera still after that.
- Press `F` for full screen.

## Keys

| Key | What it does |
| --- | --- |
| `1` to `8` | Pick a look: raw camera, cutout, dark video, puppet, shadow, window, ghost, trails |
| `L` | Stay on this look, or let it change by itself |
| `←` `→` | Last or next visual |
| `A` | Let the visuals change by themselves |
| `B` | Learn the empty room |
| `V` | Change how it finds your outline |
| `E` | Turn the glow around your outline on or off |
| `X` | Let your movement drive the visuals, or not |
| `M` | Mirror |
| `;` `'` | Camera brightness |
| `[` `]` | Sharper or softer edge |
| `-` `=` | See through the shadow more or less |
| `C` | Small camera preview |
| `H` | Hide the help bar |
| `P` | Save your settings in this browser |
| `0` | Back to the default settings |
| `Esc` | Stop, and let go of the camera and mic |

## Your camera stays with you

The video and sound are handled inside your browser. This page doesn't record them or send them anywhere.

Some of the visuals flash. Leave it off if flashing light is a problem for anyone in the room.

## Credits

- Visuals: [Butterchurn](https://github.com/jberg/butterchurn) by Jordan Berg (MIT), with its preset pack. The presets were made by the Milkdrop community.
- Body tracking: [MediaPipe](https://github.com/google-ai-edge/mediapipe) Holistic by Google (Apache 2.0).

## License

MIT. See [LICENSE](LICENSE).
