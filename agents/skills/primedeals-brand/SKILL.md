# Claude Design Skill: Prime Deals Brand System

Use this skill to enable Claude Design to generate branded documents, presentations, and web assets for Prime Deals using the full brand system.

---

## Loading the System

When invoked, load these files in order:

1. **Tokens**: `/dev/primedeals-brand/tokens/colors_and_type.css`
2. **Brand Positioning**: `/dev/primedeals-brand/BRAND.md`
3. **Voice & Tone**: `/dev/primedeals-brand/voice/voice-guide.md`
4. **ICP Context**: `/dev/primedeals-brand/AGENT_BRIEF.md`
5. **Logo Files**: All four SVG files in `assets/svgs/`

---

## Design Rules

### Color Application

**Oxblood `#8B2E1F` (oklch(0.36 0.13 26))**
- **Appearance**: Once per slide/component maximum
- **Use cases**: CTA buttons, key statistics, section dividers, logo accent
- **NOT for**: Body text, backgrounds, large color fills

**`--bg` and `--fg` as surface pair**
- Dark background `#1a1310`
- Light foreground text `#f0ebe3` (warm ivory)
- These are the primary reading surface

**`--fg-mute` for supporting information**
- Secondary text, labels, smaller content
- Lighter weight (300–400), smaller size (12–14pt)

**Contrast enforcement**
- All text must meet WCAG AA minimum (4.5:1 for body, 3:1 for large text)
- Test with contrast checker if uncertain
- No text on gradients or patterns that reduce legibility

### Typography Rules

**Cormorant Garamond — Headlines ONLY**
- Display (72pt): Tight line-height (1.1), generous letter-spacing
- Section headers (48pt): Similar
- Subsections (32pt): Weight 400–500
- Never use for body text; never use weights beyond 400–600

**Geist — Everything Else**
- Body: 18pt, weight 400, line-height 1.5
- Supporting: 14pt, weight 400, line-height 1.6
- Captions: 12pt, weight 300–400, line-height 1.6
- Labels: 12pt, weight 500, slightly larger letter-spacing

**No more than 2 font weights per composition**
- Example: 500 for headlines, 400 for everything else
- Mixing 300 + 400 + 500 + 600 reads chaotic

**Line length and white space**
- Body text: 50–70 characters per line maximum
- Margins: 1 inch (96px) minimum on all sides
- Section padding: 2–3 inches vertical between sections

### Layout & Grid

**12-column grid system**
- 1-inch margins (96px) on all sides
- All text and elements align to the grid
- Inconsistency reads as careless; consistency reads as craft

**Breathing room is a feature**
- More white space than you think you need
- If a slide feels crowded, cut content or expand the deck
- Silence is as important as speech

**One headline per slide = one argument**
- Supporting elements (visuals, data, quotes) amplify but don't repeat the headline
- If you need more than 4 supporting elements, split the slide

### Logo Placement

**Dark Lockup** (`assets/svgs/primedeals-lockup-dark.svg`)
- Use on dark surfaces (`--bg` background)
- Primary logo for dark themes
- Minimum size: 200px width on web, 1 inch on print

**Light Lockup** (`assets/svgs/primedeals-lockup-light.svg`)
- Use on light/white surfaces
- Alternative for light themes
- Same minimum size

**Mark Standalone** (`assets/svgs/primedeals-mark.svg`)
- Use for icons, watermarks, small-scale applications
- Minimum: 64×64 pixels
- Can scale up indefinitely (vector)

**Mark Badge** (`assets/svgs/primedeals-mark-badge.svg`)
- Pre-composed with dark background
- Use as-is; do not modify colors
- Ideal for app icons, favicons, small profile cards

**Clear Space Rule**
- Minimum clear space around any logo: equal to the mark's width on all sides
- Example: If the mark is 64px wide, maintain 64px clear space around it

**Never**
- Distort, skew, or rotate the logo
- Change the colors or apply opacity
- Use the logos on busy backgrounds without adjusting contrast

---

## Content Guidance

### For B2B Positioning Decks

**Feel**: Strategic, authoritative, investment-grade. No startup theatrics.

**Structure**:
- Cover: Title + tagline
- Problem (slides 2–4): Six structural pains, buyer friction, market opportunity
- Solution (slides 5–7): Prime Deals' approach, three-layer pricing (without margin exposure), PTPA advantage
- Proof (slides 8–10): Unit economics, timeline, supplier relationships
- Vision (slides 11–12): Growth path, scale opportunity
- Close: Canonical statement, full-bleed, high impact

**Numbers**: Always show them. "$17.50 landed cost" is clearer and more powerful than "competitive pricing."

**For financial slides**: Use simple bar or line charts only (no pie, no 3D, no gradient overlays). Large numbers (32pt+) with Oxblood accent on the unit. Side-by-side comparisons for Year 1 vs. Year 2.

### For Academy Outreach (Email, Single-Page PDF)

**Feel**: Problem-first, direct, professional. Show you understand their pain.

**Opening**: "Most gyms we work with have a supply problem, not a style problem."

**Structure**:
- Problem recap (1 sentence)
- How you solve it (2–3 bullets, no fluff)
- Proof point (1 case study or number)
- Clear next step (single CTA)

**Avoid**: All-caps text, exclamation mark spam, vague claims.

### For Social Media Graphics

**Instagram**: Short-form, visual first. Operator voice. Captions max 150 characters.

**LinkedIn**: Longer-form, thought leadership angle. B2B context. Tone: professional operator, not agency.

---

## Tone Prohibitions

Never use in Prime Deals context:

- "World-class" or "best-in-class"
- "Seamless" or "frictionless"
- "Innovative" or "cutting-edge"
- "Disruption" or "game-changing"
- "Passionate about" (overused in marketing)
- Exclamation marks more than once per email
- Bullet-point salad (if longer than 3 items, use prose)
- Superlatives without data backing them up

**Red flag phrases**:
- "We're changing the game" — you're solving a specific problem
- "Unlike other suppliers" — name the actual difference
- "White-glove service" — what does that mean operationally?

---

## ICP Context for Copy Generation

The buyer is a **gym owner or brand operator who has been burned by informal suppliers**. They don't buy on price alone. They buy **certainty and recourse**.

Example buyer journey:
1. Found a cheap supplier in Pakistan
2. Spent 6 weeks qualifying, got the wrong sizes in production
3. Discovered no recourse; supplier unresponsive after payment
4. Lost the season; brand reputation damaged
5. Now looking for a professional operator

Prime Deals is the solution they should have found from the start. Frame copy around that.

---

## Verification Checklist

Before delivering any design output:

- [ ] Color: Oxblood appears once max per slide/component
- [ ] Color: All text meets WCAG AA contrast (4.5:1 body, 3:1 large)
- [ ] Typography: Only Cormorant in headlines; only Geist elsewhere
- [ ] Typography: No more than 2 font weights per composition
- [ ] Layout: 12-column grid; 1-inch margins; elements aligned
- [ ] Logo: Correct file used (dark or light lockup); clear space maintained
- [ ] Content: One headline per slide (the argument)
- [ ] Content: No prohibited language; operator voice maintained
- [ ] Content: Numbers are specific, not vague ("$17.50" not "competitive")
- [ ] Accessibility: Color contrast checked; no text on patterns

---

## What This Skill Does NOT Cover

- **Heavy asset production** (multi-page design mockups, complex animations)
- **Photography direction** — none exists yet; Figma is the source
- **Video or motion design** — would need separate motion token system
- **Print collateral** beyond standard margins (business cards, etc.)

For these, create the design system output here and move the design work to Figma.

---

## Example Invocation

"Create a 6-slide positioning deck for Prime Deals positioning to LatAm academy networks. Load the brand system. Cover: title + tagline. Slide 2: The Six Pains. Slide 3: How Prime Deals solves them. Slide 4: PTPA tariff advantage. Slide 5: Three-layer pricing (no margin exposure). Slide 6: Canonical statement, full-bleed, Oxblood + ivory."

Expected output: Fully designed Google Slides deck, ready to present.
