# Mandi Scale — Vegetable Billing (CV Web App)

A mobile-first, **frontend-only** web app that bills vegetables by pointing a
phone camera at a mechanical/digital weighing-machine display. No backend,
no database, no accounts — everything runs in the browser and vegetable
prices persist via `localStorage`.

It's a single file: **`index.html`**. Open it, or host it, and you're running.

## Running it

The one thing that needs care: **camera access only works in a "secure
context"** — that's HTTPS, or `http://localhost`. It will **not** work if you
just double-click the file (`file://…`) or open it over plain `http://` on
a LAN IP, on most browsers.

Pick whichever of these fits how you work:

**Quickest for testing on a laptop**
```bash
cd path/to/this/folder
python3 -m http.server 8000
```
Then open `http://localhost:8000` in the laptop's own browser. Camera works
because `localhost` counts as secure.

**To actually test on the phone (the real use case)**
The phone needs to reach the page over HTTPS. Easiest options:
- Deploy the single `index.html` to any static host with free HTTPS —
  GitHub Pages, Netlify, Vercel, Cloudflare Pages — then open that URL on
  the phone.
- Or run a local server on your laptop and tunnel it with `ngrok http 8000`
  (or similar), then open the HTTPS tunnel URL on the phone.

Once it's reachable over HTTPS, the phone's browser will prompt for camera
permission on first load — allow it.

## Using it

1. **Manage vegetables first.** Tap **⚙️ Manage** to add your vegetables and
   their price per kg (four sample ones — Carrot, Potato, Tomato, Onion —
   are pre-loaded so you have something to try immediately). Edit or delete
   any of them; tap a vegetable in the list to open it for editing.
2. **Back on the billing screen**, point the camera at the weighing machine
   so its display sits inside the yellow-cornered box.
3. **Tap the vegetable button** for whatever's on the scale. The app grabs
   that exact frame, reads the number off the display, prices it, and adds
   a line to the bill. It does **not** keep watching the scale — only that
   one button press matters.
4. If your scale's digits are **dark-colored on a light background** (a
   plain reflective LCD, no backlight glow), turn **off** "Light digits on
   dark display" — it defaults to on, tuned for the common bright LED/VFD
   scales. If your scale's decimal format isn't 3 places after the point,
   adjust **Decimals** to match.
5. **Reset bill** clears the current customer's items once they've paid.
   Vegetable names and prices are never touched by this.

Prices are locked into a bill line the moment it's added — editing a
vegetable's price afterwards only affects future items, never past ones.

## Tech stack (matches the brief)

- Plain HTML / CSS / vanilla JS — no framework, no build step.
- [OpenCV.js](https://docs.opencv.org/4.8.0/opencv.js) for preprocessing the
  cropped display region (grayscale → upscale → Gaussian blur → Otsu
  threshold → morphological close → white border).
- [Tesseract.js](https://github.com/naptha/tesseract.js) (loaded from
  jsDelivr) for digit OCR, restricted to the characters `0123456789.` in
  single-line mode.
- Everything is loaded from CDNs at runtime — there's genuinely no backend.

The CV/OCR pipeline is deliberately walled off behind one function,
`WeightReader.readWeightFromFrame()`, in the `<script>` block. The rest of
the app (bill math, UI, storage) just gets a plain number back, or a reason
it failed — it has no idea how the reading happened. If you want to swap in
a different OCR approach later, that's the only place to touch.

## Validated against a real scale

This build was tested against a photo of an actual shop scale (an EXPRO
digital balance) rather than just written to spec. That surfaced two things
that are now fixed in the app rather than left as caveats:

**The display is bright green digits on black** — a VFD/LED style, not the
dark-digits-on-light-LCD style the first draft assumed. **"Light digits on
dark display" now defaults to on**, since that's the far more common style
for small-shop scales.

**Trusting the OCR'd decimal point's position was a real bug.** Running the
actual preprocessing + OCR pipeline against the photo, a true reading of
`0.040 kg` came back from OCR as the text `"040."` — the leading digit was
dropped and the decimal point landed in the wrong place. The first version
of this app would have parsed that as **40 kg — a 1000× error**, and quietly
added it to the bill. That's a genuinely dangerous failure mode for a
billing tool, so the parsing strategy changed: instead of trusting where OCR
thinks the decimal point is, the app now reads only the raw digit characters
and inserts the decimal a **fixed number of places from the right**
("Decimals" setting next to the camera, default 3 — matches this scale's
`X.XXX` format). A dropped leading zero — the most common single-character
miss, since the leftmost digit on a mostly-empty display is usually the
faintest — doesn't change the result either way under this scheme. Change
the "Decimals" setting if your scale's format differs (e.g. `X.XX` → 2).

The switch from Tesseract's single-line mode to single-word mode also came
from this same test: single-line mode returned nothing at all on the real
photo; single-word mode returned the digits.

## Known limitation: framing matters more than anything else

The same test that found the bug above also showed the dominant failure
mode clearly: many 6-digit scale displays (like the reference one) show
**blank, unlit digit positions** to the left of the actual reading. Their
faint "ghost" segment outlines can look enough like a lit `8` that OCR
occasionally reads them as real digits — a loosely-framed capture that
included those blank slots came back as `8848` instead of `0.040`. A
tightly-framed capture of just the lit digits read correctly.

In other words: **the "FRAME JUST THE LIT NUMBER" box matters far more than
any threshold or blur tuning does.** No amount of preprocessing reliably
rescues a loose or bezel-including crop — this is a hard limit of running
general-purpose OCR (trained on ordinary printed text, not seven-segment
glyphs) on a photographed display, not something a config tweak fixes. The
app never guesses past that limit though: a failed or implausible reading
always surfaces the "Could not read the weight" screen rather than silently
adding a wrong price.

If accuracy still isn't good enough after tightening the framing, the
standard next step is swapping Tesseract's default English model for a
community seven-segment-trained model (commonly distributed as
`letsgodigital.traineddata` or `ssd.traineddata`) — that's a one-line change
to which language/traineddata `createWorker(...)` loads in the `OCR`
module, not a redesign.

## Development plan this build followed

Per the brief's incremental strategy: the billing/bill/reset flow was the
foundation (works with any numeric weight, real or fake), vegetable
CRUD + `localStorage` came next, then camera, then the OpenCV.js
preprocessing step, then Tesseract OCR, then wiring the real weight into
`Bill.addItem()`. The billing math and the camera-crop geometry (mapping the
on-screen yellow box to actual video-frame pixel coordinates under
`object-fit: cover`) were both unit-tested in isolation before being wired
into the UI.
