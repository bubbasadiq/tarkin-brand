# Tarkin

**Agriculture. Materials. Manufacturing.**

Brand system, website and media assets for Tarkin, the cotton-led industrial materials and manufacturing company of Ladja and Partners Limited.

## What is here

| Folder | Contents |
| --- | --- |
| `website/` | The homepage as a standalone static site (black, video-first). Open `website/index.html` through any web server; all assets are local except Google Fonts. |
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
cd website
python3 -m http.server 8000
# open http://localhost:8000
```

## Video standard

12 to 20 second silent loops, 1920x1080 H.264 MP4, hero under 8 MB, graded slightly cool and dark so white type reads on top. See `design-system/README.md`, section 9.

## Open items

- Contact links use `[EMAIL]` placeholders. Add the real addresses in `website/index.html`.
- Print pieces carry `[NAME]`, `[PHONE]`, `[ADDRESS]` and fibre-spec placeholders. Publish only measured values.
- Stock footage licences: keep the source and licence of each clip in `video/source/` with the files.
