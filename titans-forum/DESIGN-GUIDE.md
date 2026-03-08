# Titans' Forum — Design Guide

## Current Assessment

The existing page is **functional but text-heavy**, reading more like an internal document than a landing experience for billionaires, Hall-of-Famers, and Fortune 15 CEOs. Key issues:

- **Wall-of-text syndrome** — Long bullet points with dense biographical detail compete for attention
- **Flat visual hierarchy** — Every section looks the same (card → heading → list), creating monotony
- **No emotional hook** — The page explains the event rather than *evoking* its exclusivity
- **Underused imagery** — Headshot photos are small; no atmospheric or environmental imagery
- **Missing "white-glove" polish** — No subtle motion, no generous whitespace, no typographic drama

---

## Design Philosophy

### Inspiration Sources

| Reference | Key Takeaway |
|---|---|
| **Forbes Travel Guide "The Summit"** | Hero-first storytelling, "by-invitation-only" badge, cinematic photography, stats presented as oversized numbers, testimonials from luminaries |
| **Milken Institute Global Conference** | Clean sectioning, speaker-grid prominence, sparse copy with powerful one-liners, institutional gravitas |
| **Allen & Co. Sun Valley Conference** | *Absence* as luxury — no public website at all. The lesson: say less, imply more. Exclusivity is the brand. |
| **Beverly Hills Super Summit** | Large speaker headshots, bold stat counters, dark + gold palette, clear CTA hierarchy |
| **99designs Luxury Web Patterns** | Dark backgrounds, generous negative space, serif headlines for heritage, restrained accent color, cinematic imagery |

### Core Principle: *"Less ink, more aura."*

Elite audiences don't need to be sold — they need to feel they belong. The page should feel like opening a leather-bound invitation, not reading a brochure.

---

## Color Palette (Royal Gold & Wine)

Retain the existing brand DNA — deepen the wine, sharpen the gold, expand the range:

| Token | Value | Usage |
|---|---|---|
| `--bg` | `#0f0212` | Page background — near-black wine |
| `--bg-elevated` | `#1a0520` | Card surfaces |
| `--bg-glass` | `rgba(255,255,255,0.035)` | Glassmorphism panels |
| `--text` | `#f5e6d0` | Primary text — warm parchment |
| `--text-muted` | `rgba(245,230,208,0.6)` | Secondary / supporting text |
| `--accent` | `#c9a84c` | Gold — headlines, borders, icons |
| `--accent-strong` | `#e8c864` | Bright gold — hover states, emphasis |
| `--accent-glow` | `rgba(201,168,76,0.15)` | Subtle gold radial glows |
| `--wine` | `#5c0746` | Deep wine for gradient accents |
| `--wine-light` | `#8b1a6b` | Lighter wine for decorative use |
| `--border` | `rgba(201,168,76,0.12)` | Subtle gold border |

---

## Typography

| Role | Font | Size | Weight | Notes |
|---|---|---|---|---|
| **Display / H1** | Georgia (serif) | `clamp(2.8rem, 6vw, 5rem)` | Normal | Tight letter-spacing (`-0.03em`), dramatic scale |
| **Section Label / Eyebrow** | System sans-serif | `0.75rem` | 600 | All-caps, widest tracking (`0.2em`), gold color |
| **Subhead / H2** | Georgia (serif) | `clamp(1.5rem, 3vw, 2.2rem)` | Normal | Used sparingly — one per section max |
| **Body** | Georgia (serif) | `1.05rem–1.15rem` | Normal | Line-height 1.7, muted color, short paragraphs only |
| **Caption / Meta** | System sans-serif | `0.85rem` | 400 | Under headshots, stats labels |

### Rules
- **Maximum 2–3 sentences per paragraph.** If it's longer, break it up or cut it.
- **Headlines should be evocative, not descriptive.** "Meet Fellow Legends" not "A small selection of previous and/or frequent guests include:"
- Let headshots and names do the talking — reduce biographical blurbs to one short role line.

---

## Layout Principles

### 1. Hero Section — Full-Viewport Impact
- Oversized headline with a single, powerful tagline
- Subtle gold radial glow behind the headline
- "By Invitation Only" badge/chip — small, understated, aristocratic
- No paragraph text in the hero — just the headline and a short sub-line

### 2. Generous Whitespace
- Section padding: `clamp(4rem, 10vw, 8rem)` vertical
- Cards get breathing room — no stacking cards edge-to-edge
- Content width capped at `~900px` for readability; headshot grids can go wider

### 3. Visual Rhythm: Alternate Dense & Sparse
- **Sparse** → Hero, intro quotes, section dividers
- **Dense** → Headshot grids, stats row
- Alternate these to create a magazine-like reading pace

### 4. Stats as Design Elements
- Display key numbers (`40+`, `$180B`, `Hall of Fame`) as oversized, gold-colored display text
- Pair each stat with a one-line label beneath in muted text
- Horizontal row of 3–4 stats creates instant authority

### 5. Headshot Grid — The Star of the Page
- Larger images than current — at least `220px` wide
- Subtle hover effect: slight scale + gold border glow
- Name in bold; role in one short line beneath. No multi-sentence bios.

### 6. Section Dividers
- Replace card borders with thin, centered gold horizontal rules (`max-width: 60px`)
- Or use a small decorative element (thin gold line with a diamond ◆ center)

---

## Content Strategy

### What to Cut
- The long bulleted guest list (section "A small selection of previous and/or frequent guests include:") — **this is redundant with the headshot sections**. Remove it entirely or collapse to a "See past guests" expandable.
- Verbose agenda bullet points — distill each to one punchy line
- "How to join" section — keep but make it feel exclusive, not like instructions

### What to Add
- **A signature opening line** — something quotable, like: *"Where the world's most extraordinary minds convene."*
- **Stats row** — 3–4 bold numbers that telegraph caliber (e.g., "Fortune 500 C-Suite", "NBA Hall of Famers", "Forbes Midas List VCs")
- **Testimonial or pull-quote** — even one line from a past attendee adds social proof
- **Atmospheric separator** — a subtle decorative gold divider between major sections

### Tone of Voice
- **Confident, not boastful.** State facts; let the reader be impressed.
- **Brief.** If a sentence doesn't earn its place, delete it.
- **Warm but exclusive.** "You've been invited" energy, not "Please come."

---

## Interaction & Motion

Keep it restrained — this isn't a startup landing page.

| Element | Effect |
|---|---|
| Hero headline | Fade-in on load (`opacity 0→1`, `translateY 20px→0`, 0.8s ease) |
| Stats numbers | Counter-style fade-in when scrolled into view |
| Headshot cards | Subtle `scale(1.03)` + gold `box-shadow` glow on hover, `0.3s ease` |
| Section entrances | Gentle `opacity` + `translateY` stagger as sections scroll into view |
| Gold dividers | Thin line grows from center outward on scroll |

All motion should be GPU-friendly (`transform`, `opacity` only) and respect `prefers-reduced-motion`.

---

## Responsive Behavior

| Breakpoint | Adaptation |
|---|---|
| `> 1000px` | Full layout: hero, stats row in 3–4 cols, headshot grid 3–4 cols |
| `600–1000px` | Stats 2-col, headshot grid 2-col, slightly reduced section padding |
| `< 600px` | Single column throughout, hero text scales down, cards full-width with reduced padding |

---

## Implementation Checklist

- [ ] Rework hero as a full-impact opening with short headline + "By Invitation Only" chip
- [ ] Add stats row section with 3–4 bold numbers
- [ ] Condense agenda to concise, scannable format
- [ ] Replace "Titans are leaders" grid with elegant icon-free category chips or a cleaner layout
- [ ] Expand headshot grid — larger photos, shorter bios
- [ ] Remove or collapse the long text-only guest list
- [ ] Add decorative gold dividers between sections
- [ ] Implement subtle scroll-triggered animations
- [ ] Rewrite section headings to be evocative rather than descriptive
- [ ] Add a pull-quote / testimonial section
- [ ] Refine "How to join" as an exclusive-feeling closer

---

*This guide is a living document. Update as the design evolves.*
