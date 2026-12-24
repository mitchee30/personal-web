# personal-web

My portfolio site. It's one painted sky over a lakeside town, and each page is a different time of day:

| Page | File | Sky |
|---|---|---|
| Home | `index.html` | dusk |
| About | `about.html` | afternoon |
| Experience | `experience.html` | sunset |
| Projects | `projects.html` | night, with a comet |
| Say hi | `contact.html` | dawn |

Plain HTML, CSS and JavaScript with no build step. The sky, clouds, stars and shoreline are all drawn in code, no images.

The button in the top right switches between English and 中文 and remembers your choice. Every piece of text is written twice, as `<span class="en">` and `<span class="zh">`.

There's background music too (`assets/music/am.m4a`). Browsers only start audio after a click, so you press the record button. Pages switch in place, so the music keeps going between pages.

## Run locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` straight from disk works too, but then links do a full reload and the music restarts on every page.

## Files

```
index.html, about.html, experience.html, projects.html, contact.html
assets/style.css    colours for each sky, layout
assets/site.js      language, sky, stars and comet, music, page switching
assets/scenes.js, game.js, extras.js
assets/music/       background song (am.m4a)
hardware/           the desk sensor (see below)
```

The home page can show the live temperature at my desk from a Raspberry Pi Pico W, see [hardware/desk-sensor](hardware/desk-sensor/README.md).

To host it on GitHub Pages: Settings -> Pages -> deploy from branch `main`, root folder.

## License

The code is MIT licensed (see `LICENSE`). My resume, the images and the music in `assets/` are not covered by it.
