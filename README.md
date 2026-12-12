# PhotosLab

A professional photo editor that runs entirely in your browser. No install, no upload, no account: open a photo (including camera RAW files) and develop it with a non-destructive, GPU-accelerated pipeline.

![PhotosLab](thumb.png)

## Features

**Develop**
- Non-destructive editing on a WebGL2 pipeline with half-float render targets (a reduced canvas pipeline is used when WebGL2 is not available)
- Auto tone, looks and presets, lens correction and defringe
- Histogram and waveform scope with clipping warnings
- Before / after split view, and a matte-paper soft proof

**Tools**
- Crop and straighten, white balance picker
- Heal and clone for dust spots
- Local masks: brush, linear gradient and radial gradient (up to 10 per photo)
- Touch to adjust and paint light and shadow directly on the photo

**Files**
- Opens common image formats and camera RAW files (CR2, CR3, NEF, ARW, DNG, RAF, ORF, RW2 and more) using the bundled `flashraw` decoder (WebAssembly)
- Library view with ratings, flags and a cull mode for fast sorting
- Export to JPEG and other formats, single photo or batch
- Share an edit as a recipe link, copy and paste settings between photos
- Simple and Pro modes, with a mobile layout

**Optional Claude integration**
When the page is opened inside Claude, an "Ask Claude" panel can suggest edits for the current photo. This is optional: everything else works without it.

## Run locally

PhotosLab uses WebAssembly for RAW decoding, so it must be served over HTTP. Opening `index.html` directly from disk will not work.

```bash
# from the project folder
python -m http.server 8000
```

Then open http://localhost:8000 in a modern browser (Chrome, Edge, Firefox or Safari with WebGL2 support).

Any static server works, for example `npx serve`.

## Deploy

PhotosLab is a static site with no build step, so it works on any static host.

**GitHub Pages**
1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and the `/ (root)` folder, then save.
4. After a minute the site is available at `https://<your-username>.github.io/photoslab/`.

Vercel and Netlify also work: import the repository and leave the build settings empty.

## Project structure

```
index.html          the whole application (UI, engine and demo images)
thumb.png           preview image
lib/flashraw/       RAW decoder (JavaScript + WebAssembly)
```

## Privacy

Photos are opened and processed locally in your browser. Your library and preferences are stored in the browser's own storage (localStorage and IndexedDB) on your device.

## Browser support

A recent version of Chrome, Edge, Firefox or Safari. WebGL2 is recommended for full speed.

## Credits

The RAW decoder in `lib/flashraw/` is distributed under the MIT license (see `lib/flashraw/LICENSE-MIT.txt`).
