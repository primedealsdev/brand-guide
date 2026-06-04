# Prime Deals — Brand Positioning & System

## Executive Positioning

Prime Deals S.A.C. is the **commercial and operational backbone** that transforms brand, supply, and demand into structured revenue. We are not a factory, not a reseller, not an agency. We are the infrastructure layer that orchestrates the full order lifecycle — from client brief to delivery at the academy's door — absorbing operational risk, customs complexity, and sourcing friction on behalf of B2B clients who don't want to deal with any of it.

The product the client buys is **certainty**: they know exactly what arrives, when, at what quality, and who to call if something fails.

---

## ICP — Ideal Customer Profile

Three buyer profiles suffer B2B textile sourcing friction acutely:

| Profile | Characteristics |
|---------|-----------------|
| **Peruvian & LatAm Academies** | Low sourcing sophistication. Decide on trust and price. Need varied sizing and reliable delivery. ~500 organizations across Peru and diaspora communities buying custom activewear for students. |
| **International Academies (USA)** | Buy cross-border. Face import friction, timing complexity, international payment systems, customs ambiguity. No local relationships in Peru. ~200+ BJJ/MMA academies in the US market buying custom rashguards. |
| **DTC Brands & Merch Companies** | More sophisticated. Care deeply about quality consistency, customization, and scalability. Want to build owned brands but lack supply chain infrastructure. ~50–100 emerging apparel brands in LatAm requiring reliable sourcing. |

---

## Positioning Statement

### The Problem
Placing a B2B textile order in LatAm is not a transaction. It is an uncompensated coordination project that falls entirely on the buyer. Buyers face opaque access, chain fragmentation, no representation in manufacturing, unstandardized quality, operational opacity, and structural informality. They are forced to choose between working with suppliers they trust (high cost, limited capacity) or navigating chaos themselves.

### The Solution
Prime Deals absorbs the full operational lifecycle. We convert buyer friction into process.

### The Defensible Advantage
**Peru's structural tariff advantage.** The US-Peru Trade Promotion Agreement (PTPA, in force since 2009) grants 0% import duty on qualifying Peruvian apparel. Pakistan and Bangladesh compete under MFN base duty (32.5% for many apparel items). This is not temporary. PTPA has been stable for 15+ years. It is Prime Deals' structural moat.

---

## Canonical Statement

> **The order lifecycle does not change. We do.**

This statement captures our core value: the buyer's process stays the same. What changes is the operator on the other end.

---

## Color Palette — Oxblood

| Token | oklch | Hex | Role |
|-------|-------|-----|------|
| `--bg` | `oklch(0.155 0.015 25)` | `#1a1310` | Primary background |
| `--bg-soft` | `oklch(0.195 0.018 25)` | `#241b17` | Card/section background |
| `--line` | `oklch(0.30 0.020 25)` | `#3d2a24` | Strong borders |
| `--line-soft` | `oklch(0.235 0.018 25)` | `#2d211c` | Soft borders |
| `--fg` | `oklch(0.94 0.010 60)` | `#f0ebe3` | Primary text — warm ivory |
| `--fg-mute` | `oklch(0.72 0.012 50)` | `#c4b9ae` | Secondary text |
| `--fg-faint` | `oklch(0.55 0.014 40)` | `#8f8078` | Tertiary/placeholder |
| **--accent** | **oklch(0.36 0.13 26)** | **#8B2E1F** | **Oxblood — brand accent** |
| `--ink` | `oklch(0.115 0.012 25)` | `#130e0c` | Darkest ink, buttons |

The Oxblood accent `#8B2E1F` is **canonical**. This represents premium, intentional positioning — not corporate blue, not startup neon. Sophisticated restraint.

*Note: The primedeals.global site CSS uses `#c2856a` (clay) as the accent. This has been updated to Oxblood as of this brand kit. All brand assets in this repo reflect the canonical color.*

---

## Typography

| Element | Font | Size | Weight | Line Height |
|---------|------|------|--------|-------------|
| **Display Headline** | Cormorant Garamond | 72pt | 500 | 1.1 |
| **Section Header** | Cormorant Garamond | 48pt | 500 | 1.1 |
| **Subsection** | Cormorant Garamond | 32pt | 400 | 1.1 |
| **Body Text** | Geist | 18pt | 400 | 1.5 |
| **Supporting** | Geist | 14pt | 400 | 1.6 |
| **Caption** | Geist | 12pt | 400 | 1.6 |

**Key principle**: Extreme clarity through restraint. Cormorant Garamond used only for headlines (never body text). More white space than you think you need.

---

## Voice

Prime Deals speaks with **operator authority**, not agency enthusiasm. We are precise, transparent, and grounded in the real constraints of B2B textile sourcing.

See `voice/voice-guide.md` for full tone rules and prohibited language.

**One-sentence summary**: We sound like a supply chain professional with deep LatAm textile experience, talking to a gym owner who has been burned by informal suppliers. No hype. No hollow claims. Just certainty.

---

## Logo Usage

### Mark (Standalone)
- **File**: `assets/svgs/primedeals-mark.svg` or `assets/pngs/primedeals-mark.png`
- **Use**: Icon slots, watermarks, small-scale applications, social profile images
- **Minimum size**: 64×64 pixels
- **Clear space**: Equal to the mark's width on all sides

### Mark Badge (Background Badge)
- **File**: `assets/svgs/primedeals-mark-badge.svg` or `assets/pngs/primedeals-mark-badge.png`
- **Use**: App icons, favicon, small profile cards
- **Minimum size**: 64×64 pixels
- **Note**: Pre-composed with dark background; use as-is

### Lockup Dark
- **File**: `assets/svgs/primedeals-lockup-dark.svg` or `assets/pngs/primedeals-lockup-dark.png`
- **Use**: Wordmark on dark surfaces, primary logo for dark themes
- **Canvas**: 430×80 pixels
- **Clear space**: Minimum 10 pixels on all sides

### Lockup Light
- **File**: `assets/svgs/primedeals-lockup-light.svg` or `assets/pngs/primedeals-lockup-light.png`
- **Use**: Wordmark on light surfaces
- **Canvas**: 430×80 pixels
- **Clear space**: Minimum 10 pixels on all sides

**Key rule**: Never modify, distort, or change the colors of any logo file. If you need a variant not represented here, create it in Figma and add it to this kit.

---

## Brand Architecture

Prime Deals operates three distinct but interconnected business horizons:

1. **Prime Deals Peru** — B2B sourcing operator for Lima and LatAm markets; generates cash while the platform is built
2. **Prime Deals USA/LatAm Platform** — Regional platform connecting Peruvian manufacturing to B2B buyers across the Americas
3. **The Way USA** — Performance apparel brand capturing DTC and distributor channels in the US market

Prime Deals Peru is the **operational vehicle** and **service brand**. The Way is the **product brand**. Both operate under the Prime Deals umbrella.

---

## Entity Structure

| Entity | Role | Market | Focus |
|--------|------|--------|-------|
| **Prime Deals Peru** | Sourcing, orchestration, B2B service | Peru, LatAm, USA | Contract manufacturing, supply chain coordination, B2B sales |
| **The Way USA LLC** | Importer of record, brand owner, DTC channel | USA | Amazon sales, Shopify, brand development, direct-to-consumer |

---

## Design System References

- Color tokens: `tokens/colors_and_type.css`
- Logo files: `assets/svgs/` and `assets/pngs/`
- Google Fonts: `fonts/README.md`
- Voice & tone: `voice/voice-guide.md`
- Claude Design skill: `agents/skills/primedeals-brand/SKILL.md`

For Claude Design work, load `agents/skills/primedeals-brand/SKILL.md` to enable agent-powered design generation using this brand system.
