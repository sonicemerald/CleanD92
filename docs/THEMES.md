# Adding your own themes

A theme is a background picture plus a preset that places the clock and
readouts on top of it. Themes you put in the `gallery/` folder show up in the
**Theme gallery** strip in the main window, with an **Apply** button.

## Folder layout

```
gallery/
  my-theme/
    preset.json          vertical layout (462 x 1920)
    background.png       or background.gif (animated) or background.html
    preview.jpg          thumbnail shown in the gallery
    preset_wide.json     horizontal layout (1920 x 462), optional
    background_wide.png
    preview_wide.jpg
```

A theme needs at least one layout. The gallery only lists themes that have a
layout for the panel's current orientation. If a theme has both, switching
between **Horizontal** and **Vertical** loads its other layout automatically.

## preset.json

Same format as the files **Save as…** writes to `presets/`. The quickest way to
make one: set the background in the app, arrange the items in the editor, save
it, and copy the file out of `presets/`.

```json
{
  "name": "My Theme",
  "items": [
    {"id": "clock", "type": "clock", "format": "%#I:%M %p",
     "x": 0.08, "y": 0.43, "size": 0.25, "width": 0.86,
     "color": "#ffffff", "align": "center", "show_label": false},
    {"id": "cpu", "type": "stat", "source": "cpu",
     "x": 0.1, "y": 0.55, "size": 0.17, "width": 0.8,
     "color": "#50e6ff", "align": "right", "show_label": false}
  ],
  "scene": {"mode": "media", "media": "my-theme.png", "layout": "vertical",
            "fit": "cover", "flip": false, "color_bg": "#080a0e"}
}
```

- `x`, `y` and `width` are fractions of the canvas. `size` is a fraction of the
  short side, so text scales with the panel.
- `scene.media` is the file name the background is saved under in `media/`
  when the theme is applied. Use a different name for each layout, for example
  `my-theme.png` and `my-theme_wide.png`.
- `scene.layout` is `vertical` or `horizontal`. Set `flip` to `true` if your
  panel is mounted upside down.
- `name` must differ between layouts. `"My Theme"` and `"My Theme wide"` work
  well.
- Clock formats use Python's `strftime`. `%#I:%M %p` gives 12-hour time
  (`9:22 PM`), `%H:%M` gives 24-hour time.

## Pictures

- Draw the background at the panel's exact size: 462 x 1920 for vertical,
  1920 x 462 for horizontal. PNG or JPEG both work.
- Leave darker or plain areas where the readouts go, so the numbers stay
  readable.
- `preview.jpg` can be a screenshot of the theme with sample values drawn on
  it. Any picture with the same proportions works.

## HTML themes

A background can also be an HTML page, rendered live on every frame by
[blitz-py](https://pypi.org/project/blitz-py/) (`pip install blitz-py`). It
draws HTML and CSS with no browser: flexbox, grid, gradients, SVG, shadows,
transforms and `@keyframes` animations all work. **JavaScript does not run.**
`gallery/orbit` and `gallery/pulse` are complete examples.

Any `.html` file in `media/` can be picked as the media, and a gallery theme
can ship `background.html` / `background_wide.html`. Set `scene.media` to the
page's name and leave `items` empty if the page draws everything itself.

CleanD92 fills elements by `id` once a second:

| id | gets |
| --- | --- |
| `clock`, `ampm`, `clock24`, `seconds` | `9:41`, `PM`, `21:41`, `07` |
| `date`, `weekday`, `monthday`, `year` | `Sun 06 Dec`, `Sunday`, `December 6`, `2026` |
| any readout, e.g. `cpu`, `ram`, `disk_c`, `net_down`, `uptime`, `gpu0` | its value, e.g. `23%` |
| `<readout>-label` | its short label, e.g. `CPU` |
| `<readout>-bar` | `width` set to the percentage |
| `<readout>-turn` | `transform: rotate()` by the percentage, 100% = one full turn |

Tips:

- One page can serve both orientations: style the tall layout inside
  `@media (orientation: portrait)`.
- Animations run on a real clock, so loops stay smooth.
- `--text-shrink: 20px;` (a blitz-py extension) shrinks a value that would
  overflow its box, down to 20px. Browsers ignore it.
- Avoid `filter: blur()`: it is slow and draws hard edges. Radial gradients
  give the same soft glow far more cheaply.
- CSS variables do not work inside gradients; write the colours out.
- Pictures the page uses must sit beside it in `media/`. Nothing else on disk
  and nothing on the network can be loaded.

## Sharing a theme as a zip

**Import .zip…** also accepts a zip holding exactly one `presets/<name>.json`
and the picture it names in `media/`, the same layout as CleanD92's own
folders. Someone can also unzip it straight into the CleanD92 folder.

Only bundle art you have the rights to share.
