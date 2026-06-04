# Prime Deals Brand System

**Canonical brand system for Prime Deals Global** — portable, agent-ready design tokens, positioning, and voice kit.

---

## Quick Start

**For Claude Design agents**: Load `BRAND.md` + `voice/voice-guide.md` + `agents/skills/primedeals-brand/SKILL.md` + token file.

**For content/copy agents**: Load `voice-guide.md` + `AGENT_BRIEF.md`.

**For context**: Read `AGENT_BRIEF.md` (one page) or `BRAND.md` (full system).

---

## Repository Structure

```
├── tokens/
│   └── colors_and_type.css           # 9-token color palette + typography scale
├── assets/
│   ├── svgs/                         # 4 logo files (mark, badge, lockups)
│   └── pngs/                         # Rasterized equivalents
├── fonts/
│   └── README.md                     # Google Fonts URL, weights, self-hosting
├── voice/
│   └── voice-guide.md                # Tone rules, prohibitions, brand voice
├── agents/
│   └── skills/
│       └── primedeals-brand/
│           └── SKILL.md              # Claude Design agent skill
├── BRAND.md                          # Full positioning, color, typography system
├── AGENT_BRIEF.md                    # One-page brief: what PD is, six pains, PTPA, pricing
├── AGENT_SKILLS.md                   # What agents can do with this system
└── README.md                         # This file
```

---

## Brand Overview

**What Prime Deals is**: Commercial and operational backbone of combat sports apparel supply chain. B2B sourcing operator, not a factory or reseller.

**ICP**: Peruvian academies, international academies (USA), emerging DTC brands.

**Competitive advantage**: PTPA tariff (0% import duty on qualifying Peruvian apparel vs. 32.5% MFN for Pakistan/Bangladesh), plus small-batch culture, timezone proximity, and professional operator positioning.

**Entity structure**: Prime Deals Peru (sourcing, B2B service) + The Way USA LLC (US importer, Amazon seller, brand owner).

---

## Design System Highlights

- **Color**: Oxblood theme (`#8B2E1F` canonical), warm dark palette
- **Typography**: Cormorant Garamond (display), Geist (body), JetBrains Mono (code)
- **Voice**: Operator authority, B2B, LatAm textile context. Precise over persuasive.
- **Logo**: Mark (64×64) and two lockups (dark/light), all SVG + PNG formats

---

## For Designers (Claude Design)

Load `agents/skills/primedeals-brand/SKILL.md` to enable:
- Generate landing pages, pitch decks, and proposal documents
- Apply color rules (Oxblood once per component, WCAG AA contrast)
- Enforce typography (Cormorant headlines, Geist body)
- Place logos correctly with clear space
- Maintain operator voice, not agency voice

---

## For Content & Copy Agents

Load `voice/voice-guide.md` + `AGENT_BRIEF.md` to enable:
- B2B outreach emails, discovery messages, proposals
- Landing page copy, positioning statements
- Social media captions (Instagram, LinkedIn)
- Proposal documents with three-layer pricing (no margin exposure)

---

## References

- **Operating definition**: `/my-brain/companies/primedeals-brand-assets/identity.md`
- **Strategic docs**: `/my-brain/companies/primedeals/`
- **Presentations**: `/my-brain/companies/primedeals/presentations/`
- **Figma**: (mockups, templates, components)

---

**Maintained by Lucho Escobedo (Prime Deals founder)**

For questions about positioning, tone, or token usage: refer to `AGENT_BRIEF.md` and `voice/voice-guide.md`.
