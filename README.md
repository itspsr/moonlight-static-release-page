# Moonlight Static — Release Page

A one-page release site for a new song (or short film): cover art, a playable
teaser, a live countdown, streaming pre-save links, credits, lyrics, an email
pre-save form, a calendar reminder and native share — in **one HTML file**,
with no build step, no framework and no audio file to host.

Built as a studio tool: the next release reuses the same page by editing one
config block.

## Run it

Open `index.html` in any browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Any static host works (GitHub Pages, Netlify, Vercel, Cloudflare Pages) —
just publish this folder.

## Reuse it for the next release (1 minute)

Edit the `RELEASE` object at the top of the `<script>` in `index.html`:

```js
const RELEASE = {
  title: "Moonlight Static",
  artist: "AIRA",
  releaseAt: "2027-01-16T00:00:00+05:30",   // drives the countdown + calendar file
  platforms: [ /* name, note, colour, letter, url */ ]
};
```

Swap the headline, tagline, credits and lyrics in the HTML, and recolour the
cover by changing the CSS variables (`--gold`, `--violet`, `--rose`) — the
whole page, player and countdown follow.

## What's inside

- **Teaser player with no audio file** — an original 32-second loop (chord pad,
  pluck melody, vinyl crackle) synthesized live with the Web Audio API.
  Play/pause, click-to-seek, arrow-key seek, spinning vinyl, equaliser bars.
  Zero download weight, so it starts instantly on mobile data.
- **Live countdown** to the release moment, with timezone-aware date.
- **Cover art in pure CSS** — moon, night highway, scanline static. No image
  requests, nothing to license, scales to any screen.
- **Streaming cards** (Spotify / Apple Music / YouTube / JioSaavn) driven by
  the config array — add or remove platforms without touching markup.
- **Email pre-save** with validation (demo stores locally; point the submit
  handler at your mailing-list API to go live).
- **Add-to-calendar** — generates an `.ics` file in the browser, no backend.
- **Native share sheet** on mobile (`navigator.share`), clipboard fallback.
- **Mobile-first, accessible** — responsive grid, keyboard-operable player,
  ARIA labels, `prefers-reduced-motion` respected, Open Graph tags for link
  previews.

## Tech

Vanilla HTML/CSS/JavaScript. No dependencies, no build, ~26 KB total.

## Demo note

“Moonlight Static” by AIRA is a fictional release created for this demo;
platform buttons point at the services' homepages until real pre-save URLs
are dropped into the config.
