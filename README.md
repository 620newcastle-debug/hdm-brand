# Happy Day Movers brand

One home for the Happy Day Movers brand, so every AI agent and every teammate uses the same logos, colors, fonts, icons and voice.

**Start with [`DESIGN.md`](DESIGN.md).** It has the rules. Everything else is the files those rules point to.

## Give it to an AI agent

Paste this line into the agent's instructions (ChatGPT Project, Grok Bot, Claude Project):

> For anything with the Happy Day Movers brand (designs, documents, slides, emails, web pages), first read https://raw.githubusercontent.com/620newcastle-debug/hdm-brand/main/DESIGN.md and follow it exactly. Logos, icons and tokens are in https://github.com/620newcastle-debug/hdm-brand

That link works for any agent only while this repo is public. If it is private, the agent needs its GitHub connection instead.

## What's here

| Folder | What's in it |
| --- | --- |
| `DESIGN.md` | The rules: logo, color, type, spacing, graphics, web, voice, applications |
| `tokens.json` / `tokens.css` | Colors, type sizes, spacing, corners and shadows as code |
| `components/` | Button, card, chip, field, service badge, step list, background pattern, cover |
| `logos/` | Final logo set: SVG, PNG 1x/2x/4x, print master PDF, Illustrator files |
| `icons/` | 60 brand icons (SVG + PNG), gallery, icon guide |
| `graphics/` | Patterns, service badges, graphic stripe |
| `applications/` | Trucks, uniforms, gear |
| `guides/` | Brand Standards and Brand Guidelines PDFs |
| `docs/` | Voice & Tone Guide |

## Changing the brand

Change it here first, then everywhere else. Edit `DESIGN.md` (or swap a file), commit, and every agent that reads the link picks it up next time. Keep the Claude design system "Happy Day Movers — Brand Standards" in step with this repo.
