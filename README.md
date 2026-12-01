# SHARP project page

Source of [sharp-nav.github.io](https://sharp-nav.github.io), the project page for
**SHARP: Sparse Hierarchical Adaptive Resolution Policy**.

It is a static site with no build step and no third-party requests: one HTML file, one
stylesheet, one small script, and self-hosted fonts and media. GitHub Pages serves the repository
root as is (`.nojekyll` turns Jekyll off).

## Layout

```
index.html              page content and metadata
static/css/style.css    all styling
static/js/main.js       BibTeX copy, header bar and its section highlight
static/fonts/           Inter (Latin subset, SIL OFL 1.1, see OFL.txt)
static/images/          figures (WebP), posters, favicon, social preview
static/videos/          explainer video
serve.py                local preview server
secrets/                original paper PDF and full-size video (git-ignored)
```

## Preview locally

```bash
python3 serve.py     # then open http://localhost:8000
```

Use this rather than `python3 -m http.server`: Python's built-in server does not answer HTTP range
requests, so with it you cannot skip forward in the video. `serve.py` handles them, as GitHub Pages
does.

## Things you will want to edit

All in `index.html`; each spot has an HTML comment next to it.

| What | Where |
| --- | --- |
| Author homepages | the `href` of each name in `<p class="authors">` (and the matching `url` in the JSON-LD block in `<head>`) |
| Venue | add `<p class="venue">…</p>` under the affiliation line |
| Paper link | replace the "Paper soon" `<span>` in `<div class="actions">` with a link (arXiv, or a PDF you add under `static/pdfs/`) and add the `citation_pdf_url` meta tag |
| Code link | replace the "Code soon" `<span>` in `<div class="actions">` with the commented link |
| Model link | replace the "Model soon" `<span>` in `<div class="actions">` with a link to the checkpoint |
| BibTeX | `<pre id="bibtex-code">`, plus the `citation_*` meta tags in `<head>` |

## Regenerating media

The media under `static/` were produced from the files in `secrets/`:

```bash
# Explainer video: 1080p H.264, moov atom first so it streams (56 MB -> 22 MB)
ffmpeg -i secrets/sharp_1080p_subtitles.mp4 -c:v libx264 -preset slow -crf 26 -pix_fmt yuv420p \
  -g 60 -c:a aac -b:a 128k -movflags +faststart -map_metadata -1 static/videos/sharp_explainer.mp4
```

Figures are cropped from the paper PDF.

- **Results plot**: pure vector, exported as SVG (command below). The page shows only the success-rate
  panel of Fig. 3: the SVG keeps the legend and that panel, plus the x-axis labels from under the
  lower panel, stacked with nested `<svg>` viewports.
- **Maps figure**: 3D renders with labels on top, rendered at 400 dpi
  (`pdftoppm -r 400 -x … -y … -W … -H …`), trimmed and saved as WebP.
- **Teaser**: the *All coarse*, *All fine* and *SHARP* panels of Fig. 1 plus its legend, taken from
  the vector export of the figure (`pdftocairo -svg`) and laid out side by side. `teaser.svg` is
  that vector version with the full-resolution renders; it opens when the figure is clicked.
  `teaser.webp` is a render of it and is what the page displays, because the SVG is 2.6 MB.

```bash
pdftocairo -svg -f 6 -l 6 -x 317 -y 65 -W 246 -H 243 -paperw 246 -paperh 243 paper.pdf fig3.svg
```

If a figure changes, update the `width`/`height` attributes on its `<img>` so the page does not
shift while loading.

Keep files under 50 MB: GitHub warns above that size and rejects files over 100 MB.
