# Happy Day Movers — Design System

**This is the master copy.** Every AI agent (Claude, ChatGPT, Grok Bot) and every teammate builds Happy Day Movers work from this file. If anything else disagrees with it (an older Claude design system, a deck, an old website file), this file wins.

Last updated: Dec 16, 2026 · Owner: Brian Slater

## Rules for AI agents: read these first

1. **Colors:** use only the brand colors below and the UI tokens in `tokens.json` / `tokens.css`. Navy `#043461` (about 60%), white (about 20%), sky `#1DBAF9` (about 15%), sunshine `#FDCF14` (about 5%). Kraft `#B98955` is for the logo box only.
2. **Font:** Rubik only. Black 900 for headlines, Bold 700 caps for buttons, Regular 400 for body, Semibold Italic 600 for the tagline.
3. **Logo:** never redraw, retype, recolor or stretch it. Use the files in `logos/`: SVG for web, PNG for documents and slides, PDF or AI for print.
4. **One sunshine button per screen**, with navy text. Never put text in sky, sunshine or kraft on white.
5. **Words:** follow `docs/voice-and-tone.md`. The tagline is always exactly *A brighter moving day!*
6. **Icons:** use the 60 brand icons in `icons/` before any stock icon.

**A brighter moving day!** Happy Day Movers is the friendly, dependable mover. The whole brand comes from one picture: a smiling sun rising out of a moving box. It should feel cheerful, bold and trustworthy, never cartoonish or sloppy. Every location (Happy Day Movers [City] LLC) uses this one identity, unchanged.

This is the single brand standards guide. It combines the earlier Brand Standards system (logo, color, type, graphics, applications) with the web-and-portal system (fields, status colors, cards, steps). Where the two disagreed, this guide picks one answer, listed at the bottom.

**Promise:** Never late · Never overcharged · Never careless.

## 1. Logo

| Version | Files | Use it for |
| --- | --- | --- |
| **Stacked logo**: sun + box above the arched HAPPY DAY wordmark, MOVERS banner, tagline | `hdm-stacked-on-light` / `-on-dark` | Default everywhere: truck sides, ads, shirt backs, yard signs, social posts |
| **Horizontal logo** | `hdm-horizontal-on-light` / `-on-dark` | Wide, short spaces: website header, email signatures, letterhead, business-card backs |
| **Wordmark** (no sun) | `hdm-wordmark-on-light` / `-on-dark` | Where the sun already appears nearby, or very wide strips |
| **Sun icon** (sun + box, no words) | `hdm-sun-icon` | Small spaces: favicon, app icon, social avatar, hats, chest logos, a navy app sidebar |

Every version is in this repo: SVG in `logos/svg/` (web, any size), transparent PNG at 1x, 2x and 4x in `logos/png/` (docs, slides, social), and `logos/hdm-logo-master.pdf` (print master). Illustrator masters are in `logos/source-ai/` with the designer's names: Horizontal = horizontal, Vertical = stacked, Text = wordmark, Standalone = sun icon. EPS and JPG copies stay in Google Drive (Vector Logos folder). Use the **on-light** file (navy tagline) on white and light tints, the **on-dark** file (white tagline) on navy. For embroidery or single-color print, ask the designer for a one-color version; `logos/png/hdm-one-color-concept.png` is a screen-only concept, not a final file.

- **Clear space:** at least the height of the MOVERS banner on every side.
- **Minimum size:** primary logo 180 px / 1.5 in wide; sun icon 32 px / 0.5 in. Below that, switch to the sun icon.
- **Backgrounds:** white, light tints and sky take the on-light files; navy takes the on-dark files or the sun icon. On photos and patterns, always a solid panel behind it.
- **Don't:** stretch, tilt or re-curve it; recolor the sun or box; remove the yellow keyline or navy outline; retype the wordmark in any font; place it on a busy photo or pattern.


## 2. Color

| Name | Token | HEX | Share | Role |
| --- | --- | --- | --- | --- |
| **Navy** | `navy` | `#043461` | ~60% | Primary: trucks, uniforms, headlines, dark sections |
| **White** | `white` | `#FFFFFF` | ~20% | Clean grounds, wordmark, cards |
| **Sky** | `sky` | `#1DBAF9` | ~15% | MOVERS banner, the stripe, icons, card top borders |
| **Sunshine** | `sunshine` | `#FDCF14` | ~5% | The spark: the sun, one button, one highlighted word |
| **Kraft** | `kraft` | `#B98955` | logo only | The cardboard box |

**Rules**
- **Navy carries the brand.** Customer pages, email and the portal sit on `navy` (`page` in the Navy theme), with `navy-deep` for headers and footers and `navy-raised` for tiles.
- **Sunshine is the action.** Exactly one sunshine button per screen, with `on-sunshine` (navy) text. Sunshine also marks one word in a headline on navy: "Moving day, made **happy.**"
- **Sky is the accent, not text.** On white, use `sky-ink` (#0B5C99) whenever sky-colored text is needed.
- **White cards carry reading.** Quotes, prices, forms, reviews and FAQ sit on `surface` with `ink` text.
- **Status:** `good` green for yes and included, `bad` red for no and field errors, `warn-bg` + `warn-ink` for sample notices, `star` gold for review stars only.

**Readability (tested):** navy on white 12.6:1 · white on navy 12.6:1 · sunshine on navy 8.5:1 · navy on sunshine 8.5:1 · navy on sky 5.7:1. Never set text in sky (2.2:1), sunshine (1.5:1) or kraft (3.1:1) on white.

**Print starting points** (confirm with your printer): Navy C96 M46 Y0 K62 · Sky C88 M25 Y0 K2 · Sunshine C0 M18 Y92 K1 · Kraft C0 M26 Y54 K27.

## 3. Typography: one family, Rubik

| Role | Style | Use |
| --- | --- | --- |
| Headlines, prices | **Rubik Black 900** | Sentence case, set slightly tight (−1 px). One sunshine word on navy |
| Buttons, eyebrows | **Rubik Bold 700**, ALL CAPS, wide spacing | A few words only: "GET A FREE QUOTE" |
| Body | **Rubik Regular 400**, 17 px | Paragraphs, emails, texts. Never under 16 px for customers |
| Tagline | **Rubik Semibold Italic 600** | *A brighter moving day!* and short pull quotes |

Google Fonts: `family=Rubik:ital,wght@0,400;0,600;0,700;0,800;0,900;1,400;1,600`. Fallback Arial / Arial Black. One family keeps every city consistent; Rubik's soft corners echo the sun. Never use it to rebuild the logo.

**Decided Dec 16, 2026:** Rubik is the only brand font, on the website too. The Barlow Condensed + Nunito Sans pairing in the Nov 2026 Homepage Demo and the Nov 5 web system was a demo only. Do not copy it.

## 4. Shape, space and touch

- **Corners are friendly:** fields `radius-field` 10 px, buttons `radius-md` 12 px, cards `radius-lg` 18 px, service badges and hero photos `radius-badge` 28 px, chips and step dots `radius-pill`.
- **Nothing small.** Buttons 56 px tall, fields 54 px, tap targets at least 44 px. Our customers are not tech-savvy.
- **Sections breathe:** `space-12` (72 px) between page sections, 20 px gutters, 24 px card padding.
- **Shadows:** `shadow-card` for white cards on navy, `shadow-soft` on the light page.
- Left-align by default.

## 5. Graphics

- **Graphic stripe:** a diagonal sky band edged in sunshine, on navy, rising left to right at 20–25°. It bleeds off the edge and on vehicles rises toward the cab. One per surface.
- **Background patterns** (see `components/BackgroundPattern/` and the pictures in `graphics/`): **Happy Day Navy** (tone-on-tone, the everyday background) and **Brighter Day** (white, sky and sunshine, for loud moments like merch and events). Never put text or the logo straight on a pattern; use a solid panel.
- **Service badges:** navy fill, sunshine keyline, 28 px corners, sky icon, Rubik Black name, sunshine caps sub-label. One per service, same wording every time. See `graphics/service-badges.png`.
- **Speed lines:** the three sky lines behind the box, only attached to the sun icon.

## 6. Website and digital

- **Header:** horizontal logo on a white bar (or the sun icon on `navy-deep` for the portal).
- **Hero:** navy, one Rubik Black headline with a sunshine word, the rising stripe in a corner, one sunshine button.
- **Main card:** white, `radius-lg`, 8 px `sky` top border, `shadow-card`.
- **Buttons:** sunshine primary (one per screen); secondary is a navy outline on white or a white outline on navy.
- **Links:** navy and underlined on white; sunshine on navy (`accent`).
- **Favicon and avatars:** sun icon on navy.

## 7. Voice

Warm, clear, upbeat and dependable, like a crew lead who's genuinely glad to help.

- First names, short sentences, plain words. Times as windows ("between 8 and 9 AM"). Always say what happens next.
- Lead with the customer's outcome: the price, the date, the next step.
- Buttons say what happens, verb first: "Get my free quote", "Sign and book".
- One exclamation mark at most. No emoji. No hype, no jargon, never pushy. Sample figures are labeled as samples.
- **Tagline:** *A brighter moving day!* Always this exact wording.
- **Slogans:** "We'll take it from here." · "Your stuff, handled with care." · "Booked in minutes." · "Moving day, made happy." · "Every box. Every time."
- **Don't say:** "Cheapest movers in town!!!" · "full-service relocation solutions provider" · "Act now before it's too late!"

| Moment | Text message |
| --- | --- |
| Booked | You're booked, [First name]! Your Happy Day crew arrives Saturday between 8 and 9 AM. Questions? Just reply here. |
| Day before | Tomorrow's the big day. Set aside what you're moving yourself: keys, meds, chargers. We'll handle the rest. |
| On the way | [Crew lead] and the team are 20 minutes out. We'll take it from here. |
| After | Welcome home, [First name]! How did we do? A quick review helps another family have a brighter moving day: [link] |

**Phone:** "Thanks for calling Happy Day Movers, this is [Name]. How can I make your move easier?"

## 8. Applications

- **Fleet:** navy body, sky stripe rising toward the cab, primary logo large on each side, sun icon on the doors, web address under the tagline. Pads, dollies and cones carry the sun icon.
- **Uniforms:** all navy (sky panels on polos only). Sun icon on chests and caps; full logo and tagline on backs.
- **Gear:** sun icon on navy drinkware, full logo on white mugs and totes, one-color sun for embroidery.
- **Print and social:** navy ground, one Rubik Black headline with a sunshine word, the sun icon, happydaymovers.com. Yard signs: logo on white, navy footer with a sunshine keyline. Business cards: navy front with name and sun icon, white back with the horizontal logo.

## 9. Using this system

Two color themes: **Light** (white ground: website body, office app, print) and **Navy** (customer pages, email, portal). Components are plain HTML with classes from `components/bundle.css`, no JavaScript: `hdm-btn`, `hdm-card`, `hdm-field`, `hdm-chip`, `hdm-steps`, `hdm-badge`, plus the `hdm-display`, `hdm-eyebrow` and `hdm-hl` text helpers.

## 10. What changed when the two systems were merged

1. **Type:** Rubik everywhere, replacing Barlow Condensed + Nunito Sans. One family, softer, matches the sun.
2. **Colors:** the brand-guide values win (`#043461` navy, `#1DBAF9` sky). The web system's working colors (sky-ink, status, field borders) are kept.
3. **Headlines:** sentence case instead of all caps. Caps are kept for buttons and eyebrows.
4. **Buttons:** 56 px tall, 12 px corners, Rubik Bold caps.
5. `sun` is now `sunshine`, and `link` is now `accent`.

## 11. Open items before big print runs

1. Get a one-color logo version for embroidery and stamps (vector masters of the full-color set are in).
2. Confirm Pantone and CMYK with the printer.
3. Fix the lanyard mockup on the gear board ("HAPPY DAY MOVEER").
4. Run a trademark search on the name and logo.
5. Have a designer finalize badges, website header and print templates as vector files.

## 12. Where everything is

| Folder or file | What's in it |
| --- | --- |
| `DESIGN.md` | This guide: the rules |
| `tokens.json`, `tokens.css` | Every color, font size, space, corner and shadow as code |
| `components/` | Button, card, chip, field, service badge, step list, background pattern and cover: HTML previews plus `bundle.css` |
| `logos/` | Final logo set: SVG, PNG (1x, 2x, 4x), print master PDF, Illustrator files |
| `icons/` | 60 brand icons (SVG + 512 px PNG), searchable gallery (`index.html`), icon guide PDF, emoji sheet, city icons |
| `graphics/` | Happy Day Navy and Brighter Day patterns, service badges, graphic stripe |
| `applications/` | Fleet, truck and trailer, uniforms, gear and the brand-elements board |
| `guides/` | Brand Standards PDF and Brand Guidelines PDF |
| `docs/` | Voice & Tone Guide |

## 13. Open decisions

1. **Mission and values.** A draft is in Google Drive; not approved yet.
2. **Large files kept in Google Drive only:** the 19.6 MB "Brand Guidelines (Realistic)" PDF, EPS and JPG logo copies, and the Figma `.fig` files.
