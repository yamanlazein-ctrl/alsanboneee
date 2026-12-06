# Hero + Header Redesign Specification (`HERO_REDESIGN.md`)

**Scope:** Layout, grid alignment, typographic hierarchy, color restraint, and background contrast for `<SiteHeader />` and `#hero` only. No copy, routes, or interactive archive features are removed or altered.

---

## Step 1: Reverse-Engineering the Reference Into a Numeric Spec

Source measured: attached reference capture (`1865 × 912 px`, approx. `1848 px` inner viewport excluding the right scrollbar). Values below list **measured pixels from the capture** alongside **normalized 1440 px desktop equivalents** (labeled `est. @1440`).

### 1.1 Container & Grid Architecture

| Metric | Measured in Reference (`1865 × 912`) | Normalized Estimate (`@1440`) | Principle |
| :--- | :--- | :--- | :--- |
| Outer margins (L / R) | `131 px` left (photo edge) / `168 px` right (divider end to inner viewport) | `72 px` – `80 px` (`~5–6%` each side) | **Perimeter breathing room** frames the entire hero as a composed page rather than content slammed against viewport edges. |
| Active content span | `1549 px` (`x = 131` → `1680`) | `1280 px` – `1296 px` | **Single shared container** anchors both top chrome and hero composition to identical outer bounds so the eye perceives one unified frame. |
| Media column (left) | `x = 131` → `809` (`678 px`, `43.8%` of span) | `~560 px` (`5 / 12` cols) | **Asymmetric editorial balance** (approx. 5 cols visual / 1 col breathing gutter / 6 cols typography) avoids a stiff 50/50 split. |
| Inter-column gutter | `x = 809` → `883` (`74 px`) | `~88–110 px` (1 full grid column) | **Generous central void** prevents high-contrast photography from colliding visually with the headline and primary action. |
| Text column (right) | `x = 883` → `1680` (`797 px`, `51.5%` of span) | `~636 px` (`6 / 12` cols) | **Controlled column width** keeps headline, prose, button, and proof row inside one disciplined vertical rail. |
| Header ↔ Hero container | Reference capture is cropped below top nav (implied shared container; floating UI chip sits on `x = 883`) | Header and Hero share `100%` identical container width & outer margins | **Zero horizontal drift** between navigation outer edges and hero content edges creates immediate structural authority. |

### 1.2 Shared Vertical Alignment Lines (Measured Pixel Edges)

Every single block in the reference's right text column snaps to **one hard left rail (`x = 883–884 px`, `±1 px` optical bearing)**:

| Element | Measured Left Edge (`x`) | Measured Right Edge (`x`) | Deviation from `x = 883` |
| :--- | :--- | :--- | :--- |
| Eyebrow (`— ATELIER COLLECTION — VOL. IX`) | `883 px` | `1199 px` | `0 px` |
| H1 Line 1 (`SCULPTED`) | `887 px` *(4 px glyph side-bearing)* | `1379 px` | `+4 px` optical |
| H1 Line 2 (`SILENCE,`) | `887 px` *(4 px glyph side-bearing)* | `1309 px` | `+4 px` optical |
| H1 Line 3 (`worn in motion.`) | `884 px` | `1437 px` | `+1 px` |
| Body paragraph (4 lines) | `884 px` | `1366 px` (`482 px` wide) | `+1 px` |
| Primary CTA (`View the Lookbook ↗`) | `883 px` | `1126 px` (`243 × 64 px`) | `0 px` |
| Horizontal hairline divider | `883 px` | `1680 px` (`797 px` wide) | `0 px` |
| Stat 1 (`18 / Hand-Cut Pieces`) | `884 px` | `991 px` | `+1 px` |
| Stat 2 (`100% / Natural Fibre`) | `1159 px` (`+275 px` from Stat 1) | `1239 px` | Exact col 2 of 3 |
| Stat 3 (`06 / Atelier Weeks`) | `1433 px` (`+274 px` from Stat 2) | `1661 px` | Exact col 3 of 3 |

**Principle — Invisible Vertical Rails:** Professionalism is felt subconsciously when multiple unrelated blocks share an exact vertical axis (`0 px` drift). One strong reading rail lets the eye scan straight down from eyebrow → headline → body → primary CTA → divider → footer row without zigzagging.

### 1.3 Type Scale & Typographic Contrast

| Role | Measured Size (Capture) | Est. `@1440` | Line-Height | Weight / Style | Measure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Eyebrow | `~12–13 px` | `12–13 px` | `1.4` | `500` sans, tracked uppercase | 1 line (`~28 ch`) |
| H1 (lines 1–2) | `~86–92 px` (cap height `~66 px`) | `72–80 px` | `1.04–1.08` | `700` grotesque sans | 1–2 words/line |
| H1 (line 3 contrast) | `~84–88 px` | `72–76 px` | `1.08` | `400` italic serif | 3 words |
| Paragraph | `~18–19 px` | `16–18 px` | `1.60` (`4 lines / 98 px`) | `400` sans | `482 px` (`~48–52 ch`) |
| Primary / Secondary CTAs | `~15–16 px` | `14–15 px` | `1.3` | `600` (primary) / `500` (secondary) | Single line |
| Stat numbers | `~26–28 px` | `24 px` | `1.2` | `500` tabular numerals | — |
| Stat labels | `~13 px` | `13 px` | `1.4` | `400` sans | — |

**Principles:**
- **High Scale Ratio (`~4.8×` H1-to-body):** The headline is unmistakably the dominant object on the screen; body copy and UI controls never approach its visual mass.
- **Short Reading Measure (`~48–52 ch`):** The paragraph stops at `x = 1366 px` well before the divider's right edge (`1680 px`), making it effortlessly scannable in 4 calm lines.
- **Weight & Voice Economy:** Only 2 text families (display + body), 2–3 weights, and at most 5 functional sizes.

### 1.4 Hierarchy & Emphasis Levels

The reference uses **4 clear emphasis levels** (and **5 stacked blocks total**):
1. **Primary Focal Point:** H1 (`SCULPTED SILENCE, worn in motion.`) + single solid dark pill CTA (`View the Lookbook ↗`).
2. **Secondary Narrative:** 4-line body paragraph + quiet unboxed secondary link (`▷ Behind the Seams`).
3. **Contextual Framing:** Hairline + eyebrow (`— ATELIER COLLECTION — VOL. IX`).
4. **Quiet Grounding Proof:** 1px horizontal divider + 3-column unboxed stat row (`18`, `100%`, `06`).

**Principle — One Boss Per Zone:** Only ONE button has a filled background; the secondary action is an unboxed text link with a tiny icon. Nothing competes for the first click.

### 1.5 Color Discipline

Total palette: **4 deliberate tonal values** (zero decorative extra hues):
1. **Canvas (~70%):** Warm cream linen `#efe9de` (calm, completely flat behind all text — zero visual noise behind glyphs).
2. **Primary Ink (~15%):** Deep warm charcoal `#2a2620` (H1 lines 1–2, stat numbers, secondary action label).
3. **Muted Secondary Ink (~10%):** Warm taupe-gray `#6b6356` / `#7d6f54` (paragraph, stat labels, H1 italic accent line).
4. **Single Accent / CTA Fill (~5%):** Deep olive-charcoal `#3a3a31` (primary button fill) + muted sage-olive `#5c6b50` (eyebrow).

**Principle — Calm Ground + Single Accent Spend:** Text never sits over busy photography, and the filled accent color appears **once** (the primary CTA button).

### 1.6 Vertical Spacing Rhythm (8 px Scale)

| Gap (Reference Capture) | Measured (`px`) | Nearest `8 px` Multiple | Principle |
| :--- | :--- | :--- | :--- |
| Eyebrow bottom (`69`) → H1 top (`103`) | `34 px` | `32 px` (`4 × 8`) | Tight enough to bind eyebrow to headline as one header group. |
| H1 bottom (`375`) → Paragraph top (`429`) | `54 px` | `48 px` (`6 × 8`) | Clear pause separating display statement from body prose. |
| Paragraph bottom (`527`) → CTA top (`571`) | `44 px` | `40–48 px` (`5–6 × 8`) | Distinct separation before the action zone. |
| CTA bottom (`635`) → Divider (`717`) | `82 px` | `80 px` (`10 × 8`) | **Double-step breath** cleanly partitions the hero's action zone from the grounding footer/proof band. |
| Divider (`717`) → Stats row top (`761`) | `44 px` | `40–48 px` (`5–6 × 8`) | Balanced margin underneath the hairline rule. |

**Principle — Rhythmic Grouping by Multiples of 8 px:** Tighter gaps (`16–24 px`) bind siblings; wider gaps (`40–64 px`) separate distinct semantic groups.

### 1.7 Details That Signal Craft

- **Hairline eyebrow rule (`— ATELIER COLLECTION`):** Replaces loud badges or icons with a crisp 1px horizontal lead-in.
- **Full-width column divider (`1 px`):** Visually locks the right edge of the text column (`x = 1680 px`) and turns the bottom strip into an architectural base.
- **Zero pill clutter:** No bordered tag rows, no stacked micro-labels, no rounded boxes around secondary links or stats.
- **Photographic discipline:** Photography sits in its own dedicated column with crisp edges and subtle architectural corner marks — never leaking behind text glyphs.

---

## Step 2: Measured Audit of the Current Al-Sabouni Hero & Header

Measured live in headless Chromium at **`1440 × 900`** and **`1920 × 1080`** after entrance animations settled (`getBoundingClientRect()`, `getComputedStyle()`, and pixel-level canvas luminance sampling of the rendered chandelier background behind every text box).

### 2.1 Edge Alignment Table (`getBoundingClientRect()`)

Note: Page is `dir="rtl"`. **Right edge (`R`) is the RTL start rail**; **Left edge (`L`) is the RTL end rail**.
Reference container edges:
- **`1440 × 900`:** `.hero-shell` / `.header-bar` = **`L: 72.0 px`**, **`R: 1368.0 px`** (`W: 1296.0 px`)
- **`1920 × 1080`:** `.hero-shell` / `.header-bar` = **`L: 220.0 px`**, **`R: 1700.0 px`** (`W: 1480.0 px`)

| Element | `1440 px` (`L` / `R` / `W`) | `1920 px` (`L` / `R` / `W`) | Expected Alignment Edge | Measured Misalignment Flag |
| :--- | :--- | :--- | :--- | :--- |
| **Container (`.hero-shell` / `.header-bar`)** | `72.0` / `1368.0` / `1296.0` | `220.0` / `1700.0` / `1480.0` | Outer container rail | Baseline |
| **Logo (`.logo`)** | `1255.0` / `1351.0` / `96.0` | `1587.0` / `1683.0` / `96.0` | Container Right (`1368` / `1700`) | **FAIL: `-17.0 px` inset** at both widths (`.header-bar` `padding-inline: 16px` + `1px` border) |
| **Nav: `الرئيسية`** | `963.1` / `1032.1` / `69.0` | `1234.0` / `1310.0` / `76.0` | Centered nav rail / grid col | Floating in `1fr auto 1fr`; `R` aligns to no hero column |
| **Nav: `عن الشيخ`** | `852.9` / `950.9` / `98.0` | `1111.0` / `1218.0` / `107.0` | Nav item | — |
| **Nav: `المكتبة العلمية`** | `712.6` / `840.6` / `128.0` | `954.0` / `1095.0` / `141.0` | Nav item | — |
| **Nav: `الفتاوى`** | `617.4` / `700.4` / `83.0` | `847.0` / `938.0` / `91.0` | Nav item | — |
| **Nav: `الصوتيات`** | `510.2` / `605.2` / `95.0` | `725.0` / `831.0` / `106.0` | Nav item | — |
| **Nav: `المرئيات`** | `407.9` / `497.9` / `90.0` | `610.0` / `709.0` / `99.0` | Nav item | Nav total width `624.2` / `700.0`; `L` aligns to no column |
| **Header Search Button (`اكتشف`)** | `83.0` / `185.0` / `102.0` | `231.0` / `333.0` / `102.0` | Container Left (`72` / `220`) | **FAIL: `+11.0 px` inset** at both widths (`17px` header inset minus `-6px` margin hack) |
| **Ticker (`آخر الأخبار ...`)** | `72.0` / `1368.0` / `1296.0` | `220.0` / `1700.0` / `1480.0` | Container Right (`1368` / `1700`) | `R = 0.0 px` delta, but **`+17.0 px` right of Logo** |
| **H1 (`الشيخ محمد علي الصابوني`)** | `942.0` / `1368.0` / `426.0` | `1215.0` / `1700.0` / `485.0` | Container Right (`1368` / `1700`) | `R = 0.0 px` delta, but **`+17.0 px` right of Logo** |
| **Tagline / Slogan** | `1141.0` / `1368.0` / `227.0` | `1450.0` / `1700.0` / `250.0` | Container Right (`1368` / `1700`) | `R = 0.0 px` delta |
| **Search Field (`.question-bar`)** | `760.0` / `1368.0` / `608.0` | `1092.0` / `1700.0` / `608.0` | Col-end left edge of `.hero-copy` (`689.8` / `922.4`) | **FAIL (Left edge): `+70.2 px` short** at 1440px, **`+169.6 px` short** at 1920px (hardcoded `max-width: 608px` floats off-grid) |
| **Filter Pill 1 (`الكل`)** | `1258.0` / `1318.0` / `60.0` | `1590.0` / `1650.0` / `60.0` | Text-column Right (`1368` / `1700`) | **FAIL: `-50.0 px` indented** behind inline `ابحث في` label; breaks vertical right rail |
| **Filter Pills 2–5 (`الفتاوى` … `المرئيات`)** | `942.0` → `1253.0` | `1274.0` → `1585.0` | Search field Left (`760` / `1092`) | Leftmost pill ends `+182.0 px` right of search bar left edge |
| **Suggestion Chip 1 (`أحكام التيمم`)** | `1269.0` / `1368.0` / `99.0` | `1601.0` / `1700.0` / `99.0` | Container Right (`1368` / `1700`) | `R = 0.0 px` delta, but misaligned by `50.0 px` vs Filter Pill 1 directly above it |
| **Suggestion Chips 2–3** | `991.0` → `1261.0` | `1323.0` → `1593.0` | — | Ends `+231.0 px` right of search bar left edge |
| **Scroll Cue (`اكتشف السيرة...`)** | `1198.0` / `1368.0` / `170.0` | `1530.0` / `1700.0` / `170.0` | Container Right (`1368` / `1700`) | `R = 0.0 px` delta, but stranded `194–336 px` below text block |
| **Portrait (`.hero-portrait` / `img`)** | `72.0` / `649.8` / `577.8` (`T: 96`, `B: 798`) | `246.2` / `856.2` / `610.0` (`T: 104`, `B: 844`) | Container Left (`72` / `220`) & Hero Floor (`900` / `1080`) | **FAIL at 1920px: `+26.2 px` inward from Container Left** (`+15.2 px` off `headerSearch` at `231.0`); **FAIL vertically at both widths:** top floats via `-42px` negative margin, and painted bottom stops **`134.4 px` (1440) / `269.0 px` (1920) above hero floor** |

### 2.2 Text Styles Count & Stacked Layers Count

- **Distinct text styles in `#hero` (family / size / weight / color): `13` distinct styles** (and **`16`** including `<header>`), spanning **10 different font sizes** including fractional half-pixel sizes (`15.5 px`, `13.5 px`, `12.5 px`):
  1. `Markazi Text` · `74.88 px` (1440) / `86 px` (1920) · `600` · `#faf8f2` (`h1`)
  2. `IBM Plex Sans Arabic` · `20.88 px` / `23 px` · `500` · `#e6d891` (`.hero-slogan`)
  3. `IBM Plex Sans Arabic` · `16 px` · `400` · `#f5f3ed` (`input#hero-question`)
  4. `IBM Plex Sans Arabic` · `15.5 px` · `600` · `#faf8f2` (`.question-label`)
  5. `IBM Plex Sans Arabic` · `15 px` · `400` · `rgba(245,243,237,0.88)` (`.ticker-story`)
  6. `IBM Plex Sans Arabic` · `14 px` · `600` · `#d2c26b` (`.ticker-label`)
  7. `IBM Plex Sans Arabic` · `14 px` · `600` · `#11100e` (`.question-submit`)
  8. `IBM Plex Sans Arabic` · `14 px` · `400` · `rgba(245,243,237,0.72)` (`.scroll-cue`)
  9. `IBM Plex Sans Arabic` · `13.5 px` · `400` · `rgba(245,243,237,0.72)` (`.question-heading p`)
  10. `IBM Plex Sans Arabic` · `13.5 px` · `500` · `rgba(245,243,237,0.88)` (`.question-suggestions-label`)
  11. `IBM Plex Sans Arabic` · `13.5 px` · `500` · `#faf8f2` (`.question-chip-pill`)
  12. `IBM Plex Sans Arabic` · `12.5 px` · `400` · `rgba(245,243,237,0.72)` (`.question-categories-label` + 4 inactive filter pills)
  13. `IBM Plex Sans Arabic` · `12.5 px` · `400` · `#e6d891` (active filter pill `الكل`)

- **Stacked vertical layers in the hero text column: `10` layers** (vs. `5` in the reference):
  1. News ticker (`آخر الأخبار` + story)
  2. `<h1>` (`الشيخ محمد علي / الصابوني`)
  3. Gold diamond + gradient rule ornament (`.hero-title-ornament`)
  4. Slogan (`خادم كتاب الله وسنة رسوله`)
  5. Search label (`عن ماذا تبحث؟`)
  6. Search subtitle (`استكشف التراث العلمي للشيخ محمد علي الصابوني`)
  7. Search bar (`input` + icon + mic + gold `ابحث` pill)
  8. Filter pills row (`ابحث في` + 5 radio pills)
  9. Suggestion label (`جرّب أن تبحث عن:`) + 3 pill chips
  10. Bottom scroll cue (`اكتشف السيرة والمسيرة ↓`)

### 2.3 Gold Usage Audit (Every Element)

Gold (`#d2c26b` / `#e6d891`) currently appears in **10 distinct places** across Header + Hero (plus the golden chandelier photography filling the backdrop):

| # | Element | CSS Property | Problem |
| :--- | :--- | :--- | :--- |
| 1 | Logo (`الصابوني`) | Calligraphic gold `.webp` asset | Acceptable (archival brand mark, not a UI button) |
| 2 | Active nav link (`الرئيسية`) | `::after` `5px` dot in `--gold` | Unnecessary gold sprinkle |
| 3 | **Header Search CTA (`اكتشف`)** | Solid `--gold` pill fill + `--gold-soft` icon | **Competes directly with hero CTA** — creates two solid gold pills in the same viewport |
| 4 | Ticker diamond + `آخر الأخبار` | `background` & `color: var(--gold)` | Pulls eye to top-right utility strip before H1 |
| 5 | `.hero-title-ornament` | Diamond (`--gold`) + gradient rule (`--gold-line`) | Decorative ornament adding noise & layer bloat |
| 6 | `.hero-slogan` + caret | `color: var(--gold-soft)` + caret `background: var(--gold)` | Gold text over a golden chandelier reduces separation |
| 7 | `.question-bar` border | `border-color: rgb(210 194 107 / .34)` | Competes with the submit button inside it |
| 8 | **Hero Search Submit (`ابحث`)** | Solid `--gold` pill fill | **Should be the ONE primary action** |
| 9 | Active filter pill (`الكل`) | `--gold-soft` text + `--gold-line` border + `--gold-tint` bg + gold radio indicator | 3rd gold-accented control inside the search block |
| 10 | `.scroll-line::before` | Animated `--gold` bar | Distracting gold motion at bottom edge |

**Single Primary Action Decision:** **`ابحث` (`.question-submit`) inside the hero search bar** is the ONE primary action in the hero. The header `اكتشف` button is a global utility trigger and must be demoted to a quiet neutral hairline control.

### 2.4 Measured Text Contrast Over the Chandelier Background

Measured by hiding foreground text layers in Chromium, capturing the exact rendered `.hero-photo` + `.photo-shade` composite bitmap, and calculating WCAG 2.1 relative-luminance contrast ratios across every pixel inside each text element's bounding box (`p50` median, `p95` 95th-percentile bright chandelier highlight, and `worst` peak pixel).

| Element | Size | `1440` `p50` | `1440` `p95` | `1440` **Worst** | `1440` Peak BG RGB | `1920` `p95` | `1920` **Worst** | Status (WCAG AA) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `nav-1-home` | `15.1 / 18 px` | `17.94:1` | `16.98:1` | `14.99:1` | `rgb(43,32,19)` | `16.76:1` | `14.51:1` | Pass |
| `nav-3-library` | `15.1 / 18 px` | `13.44:1` | `12.84:1` | `8.94:1` | `rgb(66,51,22)` | `12.89:1` | `9.29:1` | Pass |
| `ticker-story` | `15 px` | `13.43:1` | `13.14:1` | `9.45:1` | `rgb(57,48,33)` | `13.16:1` | `12.40:1` | Pass |
| `h1-line1` | `74.9 / 86 px` | `18.04:1` | `17.39:1` | `8.72:1` | `rgb(77,71,53)` | `17.39:1` | `10.13:1` | Pass (high figure-ground noise on left glyphs) |
| `slogan` | `20.9 / 23 px` | `11.88:1` | `9.21:1` | `7.64:1` | `rgb(65,60,46)` | `8.48:1` | `7.10:1` | Pass, but brass bulbs cut directly through letters |
| `question-label` | `15.5 px` | `16.85:1` | `11.17:1` | `7.14:1` | `rgb(97,83,36)` | `13.07:1` | `9.45:1` | Pass (relies on heavy `text-shadow`) |
| **`question-subtext`** | **`13.5 px`** | `9.01:1` | `6.01:1` | **`4.26:1`** | **`rgb(109,83,34)`** | `7.70:1` | `5.66:1` | **FAIL at 1440px (`4.26 < 4.50` WCAG AA)** |
| `filter-video` (`المرئيات`) | `12.5 px` | `8.57:1` | `7.23:1` | `6.13:1` | `rgb(74,56,26)` | `6.56:1` | `6.12:1` | Pass, noisy chandelier rings directly behind |
| `suggestions-label` | `13.5 px` | `13.11:1` | `10.29:1` | `7.08:1` | `rgb(94,63,17)` | `10.41:1` | `6.83:1` | Pass (relies on `text-shadow`) |
| **Text-column peak hotspot** | *(whole col)* | — | — | `~3.35:1` for `--ivory-muted` | **`rgb(127,119,83)`** (`L=0.183`) | — | — | **2.7% of text-column pixels exceed `L=0.06`**, creating busy glass-bulb highlights behind glyphs |

**Diagnosis:** Even where average contrast passes WCAG AA, bright brass chandelier globes (`rgb(94,63,17)` → `rgb(127,119,83)`) pierce right through the left half of the text column (causing `question-subtext` to fail AA at `4.26:1` at 1440px and forcing 4 separate `text-shadow` band-aids). The scrim currently starts too far right (`linear-gradient(90deg, ... 38%, .56 64%, .76 100%)`), leaving `x = 690–1080 px` under-protected.

### 2.5 Whitespace & Vertical Gaps vs. the `8 px` Scale

| Consecutive Pair (Text Column) | Measured Gap (`1440 px`) | Measured Gap (`1920 px`) | Multiple of `8 px`? |
| :--- | :--- | :--- | :--- |
| Header bottom → Ticker top | `0 px` | `0 px` | Collided (no separation) |
| Ticker bottom → H1 top | `18.0 px` | `18.0 px` | **NO** (`+2 px` off `16`) |
| H1 bottom → Ornament top | `12.0 px` | `12.0 px` | **NO** (`+4 px` off `8`) |
| Ornament bottom → Slogan top | `14.0 px` | `14.0 px` | **NO** (`-2 px` off `16`) |
| Slogan bottom → Search heading top | `22.0 px` | `22.0 px` | **NO** (`-2 px` off `24`) |
| Search label → Search subtext | `2.0 px` | `2.0 px` | **NO** |
| Search subtext → Search bar top | `9.0 px` | `9.0 px` | **NO** (`+1 px` off `8`) |
| Search bar → Filter pills top | `12.0 px` | `12.0 px` | **NO** (`+4 px` off `8`) |
| Filter pills → Suggestions label | `14.0 px` | `14.0 px` | **NO** (`-2 px` off `16`) |
| Suggestions label → Chips | `6.0 px` | `6.0 px` | **NO** (`-2 px` off `8`) |
| Chips bottom → Scroll cue top | `194.2 px` | `335.6 px` | **Unanchored chasm** (`hero-copy` pinned to top, `scroll-cue` stranded at bottom) |

**Result:** **0 of 10 interior vertical gaps** obey the 8 px scale. The text column feels simultaneously cramped between its 10 layers (`2–14 px` gaps) and abandoned above an empty `194–336 px` floor void.

---

## Step 3: Proposed Redesign Specification

### 1. One Shared Container for Header and Hero

Define a single CSS token system shared by `.header-bar:not(.compact)` and `.hero-shell`:

```css
:root {
  --hero-container-max: 1296px; /* 162 × 8px · 12 × 86px cols + 11 × 24px gutters */
  --hero-outer-margin: 72px;    /* 9 × 8px @ ≥1440px */
  --hero-grid-gutter: 24px;     /* 3 × 8px */
  --hero-container-width: min(calc(100% - 2 * var(--hero-outer-margin)), var(--hero-container-max));
}
```

**Responsive outer margins (all `8 px` multiples):**
- `≥ 1440 px`: `--hero-outer-margin: 72px` → container = **`1296 px`** (`1440`: `L = 72, R = 1368`; `1920`: `L = 312, R = 1608`).
- `1280 px`: `--hero-outer-margin: 48px` → container = `1184 px` (`L = 48, R = 1232`).
- `1024 px` / `768 px`: `--hero-outer-margin: 32px` → container = `960 px` / `704 px`.
- `390 px`: `--hero-outer-margin: 16px` → container = `358 px`.

**Hard Alignment Rule:**
- When un-scrolled (`.site-header:not(.compact) .header-bar`), `.header-bar` has **`padding-inline: 0; border-width: 0;`** and uses the exact `--hero-container-width`. Remove the `.header-search { margin-inline-end: -6px }` hack completely.
- Every element edge must snap to either the container outer edge (`L` / `R`) or an exact 12-column track line with **`0.0 px` drift**.
- *(When scrolled `.site-header.compact`, the adaptive frosted pill navbar retains its existing floating `1140 px` glass behavior over lower sections so sections 2–9 are unaffected.)*

---

### 2. 12-Column RTL Grid Mapping

In RTL (`dir="rtl"`), **Column 1 is on the RIGHT** and **Column 12 is on the LEFT**.
At `≥ 1440 px` (`1296 px` container, `24 px` gutter): each column is **`86.0 px` exact** (`12 × 86 + 11 × 24 = 1296.0 px`).

| Zone | Element | RTL Column Span | Width (`@1440` & `@1920`) | Exact Snapped Edges |
| :--- | :--- | :--- | :--- | :--- |
| **Header** | Logo (`الصابوني`) | `Col 1 – Col 2` | `justify-self: start` | **Right edge = Container Right (`0 px` delta)** |
| **Header** | Desktop Nav (6 links) | `Col 3 – Col 10` | `justify-self: center` | Centered cleanly inside the 8 middle columns |
| **Header** | Header Search (`اكتشف`) | `Col 11 – Col 12` | `justify-self: end` | **Left edge = Container Left (`0 px` delta)** |
| **Hero** | **Text & Search Column** | `Col 1 – Col 6` | `636.0 px` (`6×86 + 5×24`) | **Right = Container Right (`0 px`)**, **Left = Col 6 Left (`0 px`)** |
| **Hero** | Central Breathing Gutter | `Col 7` | `86.0 px` (+ `2×24` = `134 px` open air) | Pure negative space between search bar and portrait |
| **Hero** | **Portrait Stage** | `Col 8 – Col 12` | `526.0 px` (`5×86 + 4×24`) | **Left = Container Left (`0 px`)**, **Right = Col 8 Right (`0 px`)**, **Bottom = Hero Floor** |

**Inside Text Column (`Col 1 – Col 6`, width `636 px`):**
- **All 4 layers snap flush to Col 1 Right Edge (`0 px` delta):**
  1. Eyebrow (`آخر الأخبار` + story link)
  2. `<h1>` (`الشيخ محمد علي / الصابوني`) + Slogan (`خادم كتاب الله وسنة رسوله`)
  3. Search Bar (`width: 100%` of Cols 1–6 = `636 px` — snaps to **both** Col 1 Right and Col 6 Left!)
  4. Hairline Divider (`width: 100%` = `636 px`) + Scroll Cue (`اكتشف السيرة والمسيرة ↓`, flush to Col 1 Right).

---

### 3. Type Scale (Max 5 Sizes) & 8 px Spacing Scale

#### Hero Type Scale (Strictly 5 Sizes — Down from 10 Sizes / 13 Styles)

| Token | Value (`@1440` / `@1920`) | Line-Height | Family & Weight | Color | Used For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `--hero-fs-display` | `clamp(48px, 5vw, 80px)` (`72px` / `80px`) | `1.12` | `Markazi Text` `600` | `--luminous` (`#faf8f2`) | `<h1>` (2 lines) |
| `--hero-fs-lead` | `20px` | `1.60` (`32px`) | `IBM Plex Sans Arabic` `400` | `--ivory-soft` (`rgba(245,243,237,0.82)`) | Slogan (`خادم كتاب الله وسنة رسوله`, `max-width: 38ch`) |
| `--hero-fs-body` | `16px` | `1.50` (`24px`) | `IBM Plex Sans Arabic` `400` | `--ivory` (`#f5f3ed`) | Search input & live results title |
| `--hero-fs-ui` | `14px` | `1.43` (`20px`) | `IBM Plex Sans Arabic` `600` / `500` | `--ink` (on gold CTA) / `--ivory-soft` | Primary CTA (`ابحث`), ticker story, scroll cue, header `اكتشف` |
| `--hero-fs-micro` | `13px` | `1.54` (`20px`) | `IBM Plex Sans Arabic` `500` | `--ivory-muted` (`rgba(245,243,237,0.74)`) | Eyebrow label (`آخر الأخبار`), focus-revealed filter tabs & suggestion chips |

*(Zero half-pixel font sizes. Zero `letter-spacing` on Arabic text. Nav links remain `16px` w500 single-line across desktop.)*

#### Hero Vertical Spacing Scale (100% Multiples of `8 px`)

| Token | Value | Application |
| :--- | :--- | :--- |
| `--space-1` | `8px` | Micro gap between icon & label; gap between filter tabs / chips inside focus drawer |
| `--space-2` | `16px` | H1 → Slogan; Ticker label → Ticker story; Focus drawer top margin & internal row gap |
| `--space-3` | `24px` | Grid gutter; Eyebrow → H1; Hairline divider → Scroll cue |
| `--space-4` | `32px` | Slogan → Search bar |
| `--space-6` | `48px` | Search bar → Hairline divider (double-step editorial breath mirroring the Reference) |
| `--space-8` | `64px` | Hero stage top/bottom balanced padding |
| `--space-10` | `80px` | Un-scrolled header height (`10 × 8px`) |

---

### 4. Reduced Hierarchy (Max 4 Layers + Progressive Disclosure)

Collapse the current **10 stacked layers** into **4 calm layers**, vertically centered inside the hero stage (`align-self: center`):

1. **Layer 1 — Eyebrow (Archival News Strip):**
   - Inline horizontal `24px × 1px` subtle hairline rule (`--line-strong`) + `آخر الأخبار` (`13px`, `--ivory-muted`) + `·` + existing `#audio` story link (`14px`, `--ivory-soft`). Moves from a detached full-width top bar directly onto the text column's right rail — echoing the Reference's `— ATELIER COLLECTION — VOL. IX`.
2. **Layer 2 — Display Lockup (`<h1>` + Slogan):**
   - `<h1>`: `الشيخ محمد علي` / `الصابوني` (`72–80px`, `--luminous`).
   - Slogan (`خادم كتاب الله وسنة رسوله`) sits `16px` directly below H1 in calm `--ivory-soft` (`20px`, weight `400`).
   - **Removed from visual stack:** the decorative `.hero-title-ornament` (diamond + fading line) and the redundant two-line search header (`عن ماذا تبحث؟` stays as an accessible `.sr-only` `<label for="hero-question">`; the repetitive subtitle `"استكشف التراث العلمي للشيخ محمد علي الصابوني"` is omitted from visual rest state so H1 + slogan breathe).
3. **Layer 3 — Primary Action (Search Bar + Focus-Revealed Drawer):**
   - Single `56px` (`7 × 8px`) pill search bar spanning full `Col 1 – Col 6` (`636px`), housing search icon, input, voice mic button, and **the single gold primary CTA (`ابحث`)**.
   - **Secondary filters & suggestions hidden at rest:** The 5 category radio filters (`الكل / الفتاوى / الكتب / الصوتيات / المرئيات`) and the 3 quick suggestions (`أحكام التيمم`, `الفطر للمريض في رمضان`, `صفوة التفاسير`) live in a collapsible panel (`grid-template-rows: 0fr` → `1fr` on `:focus-within` or when `query.trim()` is non-empty, with `aria-hidden` toggled safely and pointer/keyboard focus preserved). At rest, **zero pills** clutter the hero; the moment the user clicks or tabs into the search field, filters and quick examples smoothly appear with full keyboard & screen-reader access, snapped flush to Col 1 Right Edge (no inline label indent!).
4. **Layer 4 — Grounding Divider + Scroll Cue:**
   - `48px` below the search bar: a `1px solid var(--line)` hairline spanning full `Col 1 – Col 6` (`636px`), followed `24px` below by the quiet scroll cue (`اكتشف السيرة والمسيرة ↓`) flush to Col 1 Right Edge.

---

### 5. One Accent Usage Rule for Gold

- **Rule:** Solid brand gold (`--gold: #d2c26b` with `--ink: #11100e` label) is used on **ONE interactive control** in the header + hero: **`.question-submit` (`ابحث`)**.
- **Brand asset exception:** The calligraphic logo image (`logo.webp`) remains untouched as the institutional emblem.
- **Everything else shifts to ivory / muted ivory / neutral hairlines:**
  - **Header `اكتشف` button:** Quiet ghost pill (`border: 1px solid var(--line-strong); background: rgb(17 16 14 / .36); color: var(--ivory-soft);`), hover lifts to `--luminous` + brighter hairline.
  - **Active nav indicator:** Clean `1px` `--ivory` bottom rule or `4px` `--ivory` dot (no gold dot).
  - **Eyebrow (`آخر الأخبار`):** `--ivory-muted` + neutral hairline (no gold diamond, no gold text).
  - **Slogan (`خادم كتاب الله وسنة رسوله`):** `--ivory-soft` (no `--gold-soft` text; typing caret uses `--ivory-muted`).
  - **Search bar resting border:** `1px solid var(--line-strong)` (neutral ivory hairline; `:focus-within` lifts cleanly to `rgb(245 243 237 / .44)` without a heavy gold halo).
  - **Focus-revealed active filter tab:** Elevated neutral ivory glass (`background: rgb(245 243 237 / .14); border-color: rgb(245 243 237 / .38); color: var(--luminous)`).
  - **Scroll cue:** Quiet `--ivory-muted` text + subtle ivory hairline indicator.

---

### 6. Background Treatment & Portrait Anchoring

#### Directional Gradient Scrim (Zero Chandelier Noise Behind Text)
Replace the under-strength center-right scrim with a measured directional RTL scrim + top/bottom edge ramps:

```css
.photo-shade {
  background:
    /* 1. Strong directional RTL scrim shielding the entire right text column (Cols 1-6) */
    linear-gradient(
      90deg,
      rgb(17 16 14 / .16) 0%,
      rgb(17 16 14 / .34) 36%,
      rgb(17 16 14 / .78) 54%,
      rgb(17 16 14 / .92) 72%,
      rgb(17 16 14 / .96) 100%
    ),
    /* 2. Top header legibility band */
    linear-gradient(
      180deg,
      rgb(17 16 14 / .74) 0%,
      rgb(17 16 14 / .18) 18%,
      transparent 44%,
      rgb(24 22 18 / .58) 84%,
      var(--surface-about) 100%
    );
}
```

- **Target contrast guarantee:** Background luminance behind `Col 1 – Col 6` stays `≤ 0.025`, raising worst-pixel contrast on every muted `13–14px` label from `4.26:1` (FAIL) to **`≥ 8.5:1`** (WCAG AAA) and removing the need for heavy `text-shadow` workarounds.
- **Atmosphere preserved:** The chandelier and mosque arches remain warmly visible across the left 45% (behind the portrait and central Col 7 gutter) as depth rather than visual interference.

#### Portrait Anchoring (`Col 8 – Col 12`)
- Occupies `grid-column: 8 / 13` (`526 px` wide at `1440` and `1920`).
- **Horizontal anchor:** Left edge locked `0.0 px` to **Container Left Edge** (`L = 72 px` @1440, `L = 312 px` @1920) — sharing the exact vertical edge of the header `اكتشف` button above it.
- **Vertical anchor:** `align-self: end; margin-top: 0; margin-bottom: 0; height: clamp(560px, calc(100svh - 96px), 780px);` with `object-fit: contain; object-position: left bottom;` so the Sheikh portrait rests firmly on the hero floor at **every** viewport height (`1440×900` and `1920×1080`), fading smoothly into `--surface-about` (`#181612`) with zero negative top margin and zero mid-air gap underneath.

---

### 7. Annotated Final Layout Mock (RTL, `1440 × 900` / `1920 × 1080`)

```text
  Viewport Left (0)                                                                    Viewport Right (1440 / 1920)
  │                                                                                                               │
  │◄─ 72px (1440) ─►┌─────────────────────────── SHARED CONTAINER: 1296px ──────────────────────────┐◄─ 72px ────►│
  │◄─ 312px (1920) ►│  Col12  Col11  Col10  Col9  Col8 │ Col7 │ Col6  Col5  Col4  Col3  Col2  Col1  │◄─ 312px ───►│
  │                 │◄──────────── 526px ─────────────►│ 86px │◄────────────── 636px ──────────────►│             │
  │                 │                                  │(+48) │                                     │             │
  │   HEADER (80px) │ [ اكتشف ○ ]       المرئيات  الصوتيات  الفتاوى  المكتبة  عن الشيخ  الرئيسية     │   [الصابوني]│
  │   (0px padding) │ ▲ Ghost hairline                 │      │                                   ▲ │           ▲ │
  │                 │ │ L = 72 (1440) / 312 (1920)     │      │                                   │ │ R = 1368  │ │
  │                 │ │ (0px delta to Container L)     │      │                                   │ │   / 1608  │ │
  │                 │ │                                │      │                                   │ │ (0px diff)│ │
  │                 │ │        [Mosque & chandelier    │      │  ▓▓▓ DIRECTIONAL SCRIM (78%→96%) ▓▓▓│             │
  │                 │ │         warmly visible here    │      │                                     │             │
  │                 │ │         at 16%–34% shade]      │      │   استمع إلى كتاب «من كنوز السنة» · آخر الأخبار ── │ ← Layer 1 (Eyebrow, 13/14px)
  │                 │ │                                │      │                                     │   ↓ 24px (3×8)
  │                 │ │      ┌──────────────────┐      │      │                       الشيخ محمد علي │ ← Layer 2 (H1, 72/80px,
  │                 │ │      │                  │      │      │                             الصابوني │   Markazi 600, #faf8f2)
  │                 │ │      │   Sheikh         │      │      │                                     │   ↓ 16px (2×8)
  │                 │ │      │   Portrait       │      │      │              خادم كتاب الله وسنة رسوله │   (Slogan, 20px, ivory-soft)
  │                 │ │      │   (Cols 8–12)    │      │      │                                     │   ↓ 32px (4×8)
  │                 │ │      │                  │      │      │ ┌─────────────────────────────────┐ │ ← Layer 3 (Search Bar, 56px)
  │                 │ │      │   L = Container L│      │      │ │ [ابحث] 🎙   ابحث في الكتب أو الفتاوى 🔍 │ │   Width = 636px (exact Cols 1–6)
  │                 │ │      │   (0px delta to  │      │      │ └─────────────────────────────────┘ │   ▲ ONLY GOLD CTA (#d2c26b)
  │                 │ │      │    اكتشف above)  │      │      │  (Focus-revealed drawer: 5 filters  │
  │                 │ │      │                  │      │      │   + 3 chips appear ONLY on focus)   │   ↓ 48px (6×8)
  │                 │ │      │                  │      │      │ ─────────────────────────────────── │ ← Layer 4 (1px Hairline, 636px)
  │                 │ │      │                  │      │      │                                     │   ↓ 24px (3×8)
  │                 │ │      │  smooth bottom   │      │      │                ↓ اكتشف السيرة والمسيرة │   (Quiet ivory scroll cue)
  │                 │ │      │  fade to floor   │      │      │                                     │
  │   HERO FLOOR    └─┴──────┴──────────────────┴──────┴──────┴─────────────────────────────────────┘─────────────┘
  │   (900 / 1080)     ▲ Portrait anchored flush to Hero Floor (0px mid-air void) & Container L (0px delta)
```

### Summary of Measurable Targets for Step 4 Verification

| Metric | Current (Measured) | Redesign Target (To Verify in Step 4) |
| :--- | :--- | :--- |
| Logo ↔ H1 ↔ Ticker ↔ Search ↔ Divider ↔ Scroll Cue right edge delta | `17.0 px` drift (logo) & `50.0 px` drift (filter pills) | **`0.0 px`** across every right-rail element |
| Header `اكتشف` ↔ Portrait ↔ Container left edge delta | `11.0 px` (`اكتشف`), `26.2 px` (portrait @1920) | **`0.0 px`** at `1440` and `1920` |
| Search bar left edge ↔ Text column left edge | `70.2 px` (@1440) / `169.6 px` (@1920) floating | **`0.0 px`** (snapped to Col 6 left edge) |
| Stacked layers in text column (at rest) | `10` layers | **`4` layers** (filters & chips revealed on focus) |
| Distinct font sizes in hero | `10` sizes (`13` styles) | **`5` sizes max** (`72–80`, `20`, `16`, `14`, `13 px`) |
| Gold accents in Header + Hero | `10` elements (2 competing gold CTAs) | **`1` gold CTA** (`ابحث`) + brand logo asset only |
| Worst-pixel text contrast over chandelier | **`4.26:1` FAIL** (`13.5 px` subtext @1440) | **`≥ 7.0:1`** across all hero text at `1440` & `1920` |
| Interior vertical gaps on `8 px` scale | `0 / 10` | **`100%`** (`8, 16, 24, 32, 48, 64, 80 px`) |

---

*Awaiting your approval to proceed with Step 4 (implementation, re-measurement, and guide-line screenshots at `1920`, `1440`, `1280`, `1024`, `768`, and `390`).*
