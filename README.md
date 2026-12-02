# Tarkin

**Agriculture. Materials. Manufacturing.**

Brand system, website and media assets for Tarkin, the cotton-led industrial materials and manufacturing company of Ladja and Partners Limited.

## What is here

| Folder | Contents |
| --- | --- |
| `index.html`, `assets/` | The live website at www.tarkin.africa (black, video-first). GitHub Pages publishes the root of `main`; every push to `main` updates the site. `CNAME`, `robots.txt` and `sitemap.xml` sit beside it. |
| `design-system/` | The brand book (`README.md`), design tokens (`tokens.json`), component patterns and asset notes. Start here for any new design. |
| `brand/logos/` | Vector logo files traced from the master logo: horizontal and stacked lockups, mark, wordmark, avatars, in every colour version, plus 2000px PNGs and the original. |
| `brand/devices/` | Shapes and patterns taken from the mark: bract, node, spindle, field pattern, cropped supergraphics. |
| `motion/` | Nine Lottie animations built from the logo geometry, the lottie-web player and `example.html` to preview them. |
| `video/web/` | Web-ready loops: graded, silent, seamless, with poster frames (hero cotton field, materials velvet, manufacturing cutting). |
| `video/source/` | The original footage as supplied. |
| `design-canvas/` | Source of every design artboard: website versions, social posts, story, LinkedIn cover, business card, letterhead, bale tag. `ASSET-MAP.md` maps the `/_blob/` ids they use to files here. |
| `docs/` | The corporate profile the brand was built from. |

## Core identity

- **Colours:** Tarkin Indigo `#1E3888`, Night `#0A0E1A` (site ground `#050608`), Raw Cotton `#F5F2EB`, Harmattan Ochre `#C7922E`.
- **Type:** Archivo (display), IBM Plex Sans (text). Both on Google Fonts.
- **Idea:** The Spindle. The mark reads as a cotton stalk, a spindle and two rising tiers: agriculture, materials, manufacturing on one line.

## Run the website locally

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Video standard

The site serves two versions of each loop from `assets/video/`: `*-d.mp4` (1600x900, about 1.5 Mbps) for desktop and `*-m.mp4` (540x960 portrait crop, about 0.6 Mbps) for phones, each with a poster frame. Only the hero loads on arrival; the others load as they approach the screen and pause when out of view. Data-saver and 2G connections, and reduced-motion settings, get the poster frames only.


12 to 20 second silent loops, 1920x1080 H.264 MP4, hero under 8 MB, graded slightly cool and dark so white type reads on top. See `design-system/README.md`, section 9.

## Open items

- Print pieces carry `[NAME]`, `[PHONE]`, `[ADDRESS]` and fibre-spec placeholders. Publish only measured values.
- Stock footage licences: keep the source and licence of each clip in `video/source/` with the files.
