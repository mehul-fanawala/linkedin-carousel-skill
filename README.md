# LinkedIn Carousel Skill for Claude Code

> **31 structurally distinct carousel styles** — from Crisp Navy to Analytics Dashboard, X Thread to Newspaper Broadsheet. Generate scroll-stopping LinkedIn PDFs directly from Claude Code.

Built by **[The Clueless Company](https://www.theclueless.company)** — B2B SaaS Revenue Operations consultants helping teams fix the fixable leaks costing them 30% of potential revenue.

---

## What This Skill Does

1. You give Claude your content or topic
2. Claude shows you **3 style previews** (title slides, your actual content)
3. You pick one — or describe tweaks
4. Claude generates the **full carousel** as a single HTML file
5. It **exports to PDF automatically** via Playwright
6. The PDF is ready to upload directly to LinkedIn

Every slide is **1080×1080px** — the exact square format LinkedIn renders in the feed.

---

## Installation

### 1. Add the skill to Claude Code

Copy the contents of [`SKILL.md`](SKILL.md) into your Claude Code skills directory:

```bash
# Clone this repo
git clone https://github.com/mehul-fanawala/linkedin-carousel-skill.git

# Copy skill files to Claude Code skills directory
mkdir -p ~/.claude/skills/linkedin-carousel
cp linkedin-carousel-skill/SKILL.md ~/.claude/skills/linkedin-carousel/
cp linkedin-carousel-skill/carousel-presets.md ~/.claude/skills/linkedin-carousel/
cp linkedin-carousel-skill/viewport-base-square.css ~/.claude/skills/linkedin-carousel/
cp -r linkedin-carousel-skill/scripts ~/.claude/skills/linkedin-carousel/
```

### 2. Install PDF export dependencies

The export script uses Playwright to render the HTML to PDF:

```bash
npm install playwright
npx playwright install chromium
```

### 3. Use it

In Claude Code, invoke the skill:

```
/linkedin-carousel
```

Or just describe what you want:

```
Create a LinkedIn carousel about [your topic]
```

---

## 31 Styles — Full Gallery

Each style has a genuinely different **layout architecture** — not just different colours on the same template. Swipe through to find one that fits your content.

---

### Light & Professional

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-1-crisp-navy.png" width="100%">
<br><b>1. Crisp Navy & White</b>
<br><sub>Authoritative B2B · Navy header block + white body</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-2-warm-terracotta.png" width="100%">
<br><b>2. Warm Terracotta</b>
<br><sub>Warm & human · Earthy tones + serif</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-3-sage-ivory.png" width="100%">
<br><b>3. Sage & Ivory</b>
<br><sub>Calm authority · Sage green accents</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-4-burgundy-editorial.png" width="100%">
<br><b>4. Burgundy Editorial</b>
<br><sub>Premium editorial · Deep burgundy accents</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-5-slate-citrus.png" width="100%">
<br><b>5. Slate & Citrus</b>
<br><sub>Bold & modern · Dark slate + citrus yellow</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-6-graphite-ink.png" width="100%">
<br><b>6. Graphite Ink</b>
<br><sub>Executive minimal · Near-black + warm white</sub>
</td>
</tr>
</table>

---

### Bold & Dark

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-7-electric-terminal.png" width="100%">
<br><b>7. Electric Terminal</b>
<br><sub>Dev / AI / SaaS · Terminal green on black</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-8-periwinkle-coral.png" width="100%">
<br><b>8. Periwinkle & Coral</b>
<br><sub>Approachable SaaS · Periwinkle + coral</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-9-neo-brutalism.png" width="100%">
<br><b>9. Neo-Brutalism</b>
<br><sub>Bold contrarian · Stamp shadows + black outlines</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-10-aurora-mesh.png" width="100%">
<br><b>10. Aurora Mesh</b>
<br><sub>AI / Futuristic · Glassmorphism on aurora gradient</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-11-bento-grid.png" width="100%">
<br><b>11. Bento Grid</b>
<br><sub>Structured / Frameworks · CSS grid bento cells</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-12-y2k-chrome.png" width="100%">
<br><b>12. Y2K Chrome</b>
<br><sub>Trend-forward · Holographic gradient text</sub>
</td>
</tr>
</table>

---

### Typographic & Technical

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-13-swiss-type.png" width="100%">
<br><b>13. Swiss International</b>
<br><sub>Executive typographic · Grid + vertical text</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-14-tech-spec.png" width="100%">
<br><b>14. Tech Spec</b>
<br><sub>Data-heavy · Engineering schematic grid</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-15-frutiger-aero.png" width="100%">
<br><b>15. Frutiger Aero</b>
<br><sub>Warm tech · Sky gradient + bokeh + frosted glass</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-16-risograph.png" width="100%">
<br><b>16. Risograph Print</b>
<br><sub>Creative editorial · Misregistration + halftone</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-17-neo-metallic.png" width="100%">
<br><b>17. Neo-Metallic Bronze</b>
<br><sub>Luxury B2B · Engraved metal texture</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-18-cinematic-serif.png" width="100%">
<br><b>18. Cinematic Serif</b>
<br><sub>Narrative · Film letterboxing + Playfair Display</sub>
</td>
</tr>
</table>

---

### Premium & Illustrative

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-19-liquid-glass.png" width="100%">
<br><b>19. Liquid Glass</b>
<br><sub>Apple-inspired · Backdrop-filter glassmorphism</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-20-bauhaus.png" width="100%">
<br><b>20. Bauhaus Geometric</b>
<br><sub>Bold & geometric · Large CSS shapes</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-21-blueprint.png" width="100%">
<br><b>21. Blueprint</b>
<br><sub>Technical · Engineering schematic + SVG</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-22-retro-poster.png" width="100%">
<br><b>22. Retro Poster</b>
<br><sub>Vintage energy · Diagonal clip-path + Barlow Condensed</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-23-paper-cutout.png" width="100%">
<br><b>23. Paper Cutout</b>
<br><sub>Warm & human · Layered organic border-radius cards</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-24-x-thread.png" width="100%">
<br><b>24. X Thread</b>
<br><sub>Social-native · Twitter thread chain + connector lines</sub>
</td>
</tr>
</table>

---

### Platform UI Styles

<table>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-25-youtube.png" width="100%">
<br><b>25. YouTube</b>
<br><sub>Creator economy · Video thumbnail card + channel strip</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-26-spotify.png" width="100%">
<br><b>26. Spotify</b>
<br><sub>List-friendly · Track list grid + album cover + playback bar</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-27-notion.png" width="100%">
<br><b>27. Notion Document</b>
<br><sub>Knowledge base · Sidebar + properties + callout blocks</sub>
</td>
</tr>
<tr>
<td align="center" width="33%">
<img src="screenshots/style-28-newspaper.png" width="100%">
<br><b>28. Newspaper Broadsheet</b>
<br><sub>Editorial authority · CSS multi-column + drop-cap</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-29-reddit.png" width="100%">
<br><b>29. Reddit Thread</b>
<br><sub>Community proof · Vote column + comment tree</sub>
</td>
<td align="center" width="33%">
<img src="screenshots/style-30-kanban.png" width="100%">
<br><b>30. Kanban Board</b>
<br><sub>Process content · Horizontal status columns + card stacks</sub>
</td>
</tr>
<tr>
<td align="center">
<img src="screenshots/style-31-dashboard.png" width="33%">
<br><b>31. Analytics Dashboard</b>
<br><sub>Data-heavy · KPI tiles + CSS horizontal bar chart</sub>
</td>
</tr>
</table>

---

## How to Choose a Style

| If your content is… | Try these styles |
|---|---|
| Authoritative B2B / Industry analysis | 1 (Crisp Navy), 6 (Graphite Ink), 13 (Swiss), 28 (Newspaper) |
| Warm & human / Personal brand | 2 (Terracotta), 23 (Paper Cutout), 15 (Frutiger Aero) |
| Bold take / Contrarian | 9 (Neo-Brutalism), 22 (Retro Poster), 29 (Reddit Thread) |
| Data / Benchmarks / Stats | 31 (Dashboard), 14 (Tech Spec), 21 (Blueprint) |
| AI / Futuristic / Tech | 19 (Liquid Glass), 10 (Aurora Mesh), 7 (Electric Terminal) |
| Framework / Process | 30 (Kanban), 11 (Bento Grid), 27 (Notion) |
| List / Sequential steps | 26 (Spotify), 11 (Bento Grid), 13 (Swiss) |
| Creator / Personal brand | 25 (YouTube), 24 (X Thread), 18 (Cinematic Serif) |
| Premium / Luxury B2B | 17 (Neo-Metallic), 18 (Cinematic Serif), 4 (Burgundy) |
| Creative / Illustrative | 20 (Bauhaus), 21 (Blueprint), 16 (Risograph) |

---

## Files in This Repo

| File | Purpose |
|---|---|
| `SKILL.md` | Claude Code skill instructions — the main skill file |
| `carousel-presets.md` | All 31 design presets with CSS tokens, layout specs, and selection rules |
| `viewport-base-square.css` | Mandatory 1080×1080 stage CSS — included in every generated carousel |
| `scripts/export-pdf.sh` | Playwright-based PDF export script |
| `previews/` | 31 HTML preview files — open any in a browser to see the style live |
| `screenshots/` | PNG screenshots of all 31 styles at 1080×1080 |

---

## About The Clueless Company

This skill was built by **Mehul Fanawala** at [The Clueless Company](https://www.theclueless.company) — a B2B SaaS Revenue Operations consultancy that has worked with 30+ teams across 8+ countries.

> *"Your B2B SaaS is losing 30% of potential revenue to fixable leaks. We find them. We fix them. Guaranteed."*

If your pipeline is healthy but your revenue isn't — [book a free Revenue Leak Diagnosis](https://www.theclueless.company/book-a-free-consultation).

---

## License

MIT — use it, fork it, extend it.
