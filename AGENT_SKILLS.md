# Prime Deals — Agent Capabilities

This document describes what Claude Design and other agents can do when loaded with the Prime Deals brand system.

---

## Core Capabilities

### 1. Generate B2B Landing Pages

**What**: HTML landing pages for academy outreach, with Prime Deals tokens applied.

**How to invoke**: "Create a landing page for Prime Deals positioning to Peruvian academies" or load `BRAND.md` + `voice-guide.md` + token file.

**What gets generated**:
- Semantic HTML5 (no bloat)
- Oxblood accent applied to CTA buttons, section dividers
- Geist body text, Cormorant headlines
- Problem-first messaging ("6 Structural Pains")
- Clear value prop and pricing transparency
- Responsive grid layout

**Constraints**:
- No stock photography (none exists yet)
- Wordmark lockup provided; custom hero images require Figma
- Accessible color contrast enforced (Oxblood passes WCAG AA)

---

### 2. Write B2B Copy in Brand Voice

**What**: Operator-register copy for outreach, proposals, and positioning.

**How to invoke**: "Write an outreach email to a Peruvian academy" or "Draft a positioning statement for Prime Deals."

**What gets generated**:
- Problem-first language
- Transparent pricing language
- No agency fluff, no superlatives
- LatAm textile context assumed
- Short sentences; clear structure

**Examples of outputs**:
- Academy discovery email ("Most gyms we work with have a supply problem, not a style problem")
- Positioning statement ("The order lifecycle does not change. We do.")
- Pricing explanation (itemized three-layer structure without margin exposure)
- Comparative advantage (PTPA + Peru + timezone + small-batch culture)

**Constraints**:
- Does not expose supplier costs or internal margins
- Does not make claims without operational backing
- Does not use startup language

---

### 3. Generate Email Templates

**What**: Templated emails for different stages of the B2B buyer journey.

**How to invoke**: "Create an outreach email template for new academies" or "Draft a follow-up after proposal sent."

**Stages covered**:
- **Discovery**: First contact, problem identification, qualification
- **Proposal**: Itemized pricing, payment terms, delivery window
- **Negotiation**: Price adjustment, volume trade-offs, special conditions
- **Post-Sale**: Satisfaction check, feedback collection, reorder incentives

**What gets generated**:
- Clear subject lines
- Problem-first opens
- Single CTA per email
- Professional tone, LatAm context
- Plain-text friendly (no HTML required)

**Constraints**:
- No batch email templates (one-off personalization assumed)
- Does not generate promotional content (B2B, not D2C)

---

### 4. Create Proposal Documents

**What**: Itemized proposals using Prime Deals' three-layer pricing structure **without exposing internal margins**.

**How to invoke**: "Create a proposal for 20 rashguards to a Miami academy" with order details.

**What gets generated**:
- Client brief recap (sizes, colors, quantities, delivery window)
- Line-item breakdown:
  - Production passthrough (what factory charges)
  - Logistics passthrough (freight, customs, last-mile)
  - Prime Deals coordination fee (visible service line)
  - **Total landed cost**
- Payment terms and conditions
- Delivery timeline
- Quality assurance notes

**What does NOT get generated**:
- Supplier cost breakdown (kept internal)
- Per-unit pricing as a client-facing construct (only total project price)
- Competitor comparisons or undercutting justifications

**Constraints**:
- Requires accurate production costs and freight quotes (must be provided by user)
- Payment conditions determined by credit risk assessment (not automated)
- Proposal validity tied to live supplier quotes (30-day window assumed)

---

### 5. Evaluate Design Assets Against Brand

**What**: Review mockups, ads, graphics for color, typography, and tone compliance.

**How to invoke**: "Review this mockup against Prime Deals brand" or "Check if this Instagram post matches our voice."

**What gets evaluated**:
- **Color**: Oxblood used once max per component; background/text contrast
- **Typography**: Cormorant used for headlines only; Geist for body
- **Logo placement**: Correct file used (dark/light lockup); clear space maintained
- **Tone**: No prohibited language; operator voice maintained; no hollow claims
- **Layout**: Breathing room; 12-column grid alignment (web assets)

**What gets generated**:
- Pass/fail per criterion
- Specific fix recommendations
- Suggested revisions (not auto-applied)

**Constraints**:
- Works on static designs (mockups, PDFs, exported images)
- Does not regenerate Figma files directly
- Does not evaluate motion, interaction, or interaction states

---

### 6. Draft Social Media Captions

**What**: Platform-specific captions (Instagram, LinkedIn) in Prime Deals voice.

**How to invoke**: "Write an Instagram caption for a new academy client" or "Create a LinkedIn post about PTPA tariff advantage."

**What gets generated**:
- **Instagram**: Short, operator-focused; links to The Way brand where relevant
- **LinkedIn**: Professional operator positioning; B2B sourcing context; thought leadership angle

**Constraints**:
- Requires a photo/asset (user provides; agent writes for it)
- Does not include hashtag research or engagement optimization
- Tone remains B2B operator (not D2C lifestyle)

---

## How to Load This System

### For Claude Design (Figma/Slides Integration)

1. Load `AGENT_BRIEF.md` for company context
2. Load `BRAND.md` for full design system
3. Load `agents/skills/primedeals-brand/SKILL.md` for agent-specific rules
4. Reference token file path: `tokens/colors_and_type.css`

### For Copy/Content Agents

1. Load `voice-guide.md` first
2. Load `AGENT_BRIEF.md` for positioning and three-layer pricing context
3. Reference `BRAND.md` for positioning and ICP details

### For Full-System Use

Load in this order:
1. `AGENT_BRIEF.md` — context
2. `BRAND.md` — full system
3. `voice-guide.md` — tone rules
4. `agents/skills/primedeals-brand/SKILL.md` — if using Claude Design

---

## What This System Does NOT Cover

- **Heavy assets** (mockups, ad templates, photography direction) — these live in Figma
- **Video scripts** — not covered; would require additional voice/video guidelines
- **Product specs** (rashguard materials, sizing, care instructions) — The Way brand handles this
- **Internal operations** (supplier contracts, payment terms, P&L models) — confidential to Prime Deals Peru

---

## Future Additions

- [ ] Component library (buttons, cards, form states)
- [ ] Motion/animation tokens (transitions, durations)
- [ ] Accessibility checklist (WCAG AA enforcement)
- [ ] Spanish-language voice guide (for LatAm outreach)
- [ ] Email design system (HTML templates, responsive)
