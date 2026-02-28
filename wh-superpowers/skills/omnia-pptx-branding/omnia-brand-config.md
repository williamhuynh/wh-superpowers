# Omnia Brand Configuration

---

## Colour Palette

### Primary Colours

| Colour Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| **Dark Green (Primary)** | `#1C4844` | rgb(28, 72, 68) | Accent 1 - Headers, key elements |
| **Cream/Beige (Background)** | `#F6F2EA` | rgb(246, 242, 234) | Light 2 - Slide backgrounds |
| **Black (Text)** | `#000000` | rgb(0, 0, 0) | Dark 1/Dark 2 - Primary text |
| **White** | `#FFFFFF` | rgb(255, 255, 255) | Light 1 - Contrast elements |

### Accent Colours

| Colour Name | Hex Code | RGB | Usage |
|------------|----------|-----|-------|
| **Bright Green** | `#56AE1F` | rgb(86, 174, 31) | Accent 2 - Highlights, CTAs |
| **Sage Green** | `#A2C3A8` | rgb(162, 195, 168) | Accent 3 - Supporting elements |
| **Light Lime** | `#DEF49F` | rgb(222, 244, 159) | Accent 4 - Subtle highlights |
| **Golden Yellow** | `#FFD470` | rgb(255, 212, 112) | Accent 5 - Emphasis |
| **Coral Orange** | `#FF7456` | rgb(255, 116, 86) | Accent 6 - Alerts, important items |

### Theme Colour Mapping

- **dk1 (Dark 1):** Black `#000000` (window text)
- **lt1 (Light 1):** White `#FFFFFF` (window background)
- **dk2 (Dark 2):** Black `#000000`
- **lt2 (Light 2):** Cream `#F6F2EA` (primary slide background)

### CSS Variables Quick Reference

```css
/* Primary Palette */
--omnia-dark-green: #1C4844;
--omnia-cream: #F6F2EA;
--omnia-black: #000000;
--omnia-white: #FFFFFF;

/* Accent Palette */
--omnia-bright-green: #56AE1F;
--omnia-sage: #A2C3A8;
--omnia-lime: #DEF49F;
--omnia-gold: #FFD470;
--omnia-coral: #FF7456;
```

---

## Typography

### Font Families

| Purpose | Typeface | Weight | Usage |
|---------|----------|--------|-------|
| **Headings/Titles** | Trebuchet MS | Bold/Regular | All slide titles, section headers, emphasis text |
| **Body Text** | Segoe UI | Regular/Light | Body copy, bullets, captions, supporting text |

**Font System:**
- **Primary (Titles):** Trebuchet MS - Used for all headers, slide titles, callouts, and emphasis
- **Primary (Body):** Segoe UI - Used for all body text, bullet points, descriptions, and labels
- Both are Windows system fonts, widely available

### Font Sizes

PowerPoint uses 1/100th point sizing. Standard conversions:

| Element | Size (pt) | Size (1/100pt) | Usage |
|---------|-----------|----------------|-------|
| **Large Title** | 32pt | 3200 | Main slide titles (e.g., "Agenda") |
| **Standard Title** | 21pt | 2100 | Section titles (Accent 1 colour) |
| **Subtitle** | 16pt | 1600 | Emphasised sub-headings |
| **Callout/Label** | 12pt | 1200 | Shape labels, callouts, emphasis text |
| **Body Level 1** | 10.5pt | 1050 | Primary bullet points (bold) |
| **Body Text** | 9pt | 900 | Supporting text, descriptions |
| **Small Labels** | 6.75pt | 675 | Small category labels |
| **Slide Number** | 5.25pt | 525 | Footer/page number (right-aligned) |

**Most common sizes observed:** 32pt, 16pt, 12pt, 10.5pt, 9pt

### Text Styling Conventions

- **Titles:** Bold or regular, accent colour (#1C4844), Trebuchet MS
- **Body Text:** Regular or light weight, black (#000000), Segoe UI
- **Lists:** Segoe UI regular for all bullet levels
- **Italics:** Used sparingly for emphasis or quotes (Trebuchet MS italic for special subtitles)
- **Slide numbers** consistently appear in top-right corner, not bottom
- **Small category labels** (e.g., "Problem Framing") appear in top-left at 6.75pt

---

## Layout Specifications

### Slide Dimensions

- **Standard:** 16:9 widescreen
- **Width:** 10 inches (9144000 EMUs)
- **Height:** 5.625 inches (5143500 EMUs)

*Note: EMU (English Metric Units) = 914,400 per inch*

### Logo Placement & Size

**Logo Image:** Omnia wordmark (appears as "Picture 10" in master)

| Property | Value (EMUs) | Value (inches) | Value (cm) |
|----------|--------------|----------------|------------|
| **Position X (left)** | 7,988,125 | 8.74" | 22.2 cm |
| **Position Y (top)** | 4,791,503 | 5.24" | 13.3 cm |
| **Width** | 1,054,449 | 1.15" | 2.92 cm |
| **Height** | 231,609 | 0.25" | 0.64 cm |

**Logo Position:** Bottom right corner of slide
**Margins from edges:**
- Right margin: ~0.26 inches (0.66 cm)
- Bottom margin: ~0.14 inches (0.36 cm)

### Content Margins & Spacing

#### Title Placeholder

- **Position:** x=373,847 EMU (0.41"), y=393,590 EMU (0.43")
- **Size:** width=8,396,307 EMU (9.18"), height=675,000 EMU (0.74")
- **Margins:** No internal margins (lIns=0, tIns=0, rIns=0, bIns=0)
- **Anchor:** Top

#### Body/Content Placeholder

- **Position:** x=628,650 EMU (0.69"), y=1,369,218 EMU (1.50")
- **Size:** width=7,886,700 EMU (8.62"), height=3,263,504 EMU (3.57")
- **Internal Margins:**
  - Left: 91,440 EMU (0.10")
  - Top: 45,720 EMU (0.05")
  - Right: 91,440 EMU (0.10")
  - Bottom: 45,720 EMU (0.05")

#### Slide Number Placeholder

- **Position:** x=8,791,983 EMU (9.61"), y=52,888 EMU (0.06")
- **Size:** width=270,000 EMU (0.30"), height=135,000 EMU (0.15")
- **Alignment:** Right-aligned
- **Colour:** tx2 (dark text colour)

### Safe Zones

- **Left margin:** ~0.41 inches from edge
- **Right margin:** ~0.27 inches from edge (accounting for logo)
- **Top margin:** ~0.43 inches from edge
- **Bottom margin:** ~0.50 inches from edge (accounting for logo)

---

## Design Elements

### Backgrounds

- **Primary Background:** Cream/Beige (#F6F2EA) - Solid fill
- **Scheme:** Uses "bg2" (Light 2 background)
- **No gradients** on standard slides

### Shapes & Lines

- **Default Line Width:** 6,350 EMU (0.5pt standard)
- **Medium Lines:** 12,700 EMU (1pt)
- **Thick Lines:** 19,050 EMU (1.5pt)
- **Line Caps:** Flat
- **Line Style:** Solid (no dashes)

### Shadow Effects

- **Minimal effects approach**
- **Shadow (when used):**
  - Outer shadow
  - Blur radius: 57,150 EMU
  - Distance: 19,050 EMU
  - Direction: 270 degrees (bottom)
  - Colour: Black with 63% alpha

### Design Principles

1. **Clean & Professional:** Minimal embellishments, focus on content clarity
2. **Consistent Spacing:** Use template margins for alignment
3. **Colour Hierarchy:** Dark green for emphasis, cream for backgrounds, accents sparingly
4. **Typography:** Trebuchet MS for titles, Segoe UI for body text
5. **Logo Visibility:** Always present in bottom right, never obscured

---

## Paragraph & List Formatting

### Spacing

- **Space After Paragraph:** 6pt (600 1/100pt)
- **Line Spacing:** Auto/default

### Bullet Styles

- **Bullet Style:** Standard bullets
- **Level 1:** Bold, 10.5pt, left-aligned
- **Level 2-5:** Regular weight, 10.5pt, indented
- **Alignment:** Left (default), Centre (for titles)

---

## Slide Layout Patterns

### Title Slide Layout

- **Layout Name:** "1_Title Slide"
- **Title Position:** 0.4" from left, 2.01" from top
- **Title Size:** 5.31" x 1.62"
- **Subtitle Position:** 0.36" from left, 3.81" from top
- **Subtitle Size:** 5.31" x 0.74"
- **Background:** Cream (#F6F2EA)

### Standard Content Slide

- **Layout Name:** "Standard Page Dark Text Cream"
- **Title Position:** 0.68" from left, 0.38" from top
- **Title Size:** ~8.5" wide x 0.5" tall
- **Subtitle Position:** 0.68" from left, 0.88" from top
- **Subtitle Size:** ~7" wide x 0.33" tall
- **Slide Number:** Top right corner (9.65" from left, 0.01" from top)
- **Safe Content Area:** Starts ~0.7" from left edge

### Title and Content Layout

- **Layout Name:** "1_Title and Content"
- **Title Position:** 1.83" from left, 1.87" from top
- **Title Size:** 9.18" x 0.74"
- **Content Area:** Starts at 2.54" from top
- **Note:** Title is more centred/indented than standard slides

### Common Shape Usage

- **Rounded Rectangles:** Used for callouts and labels
- **Teardrops:** Used for diagram nodes
- **Ovals/Circles:** Used for emphasis areas
- **Lines/Connectors:** Used for relationships and flows
- **Rectangles:** Used for content boxes

### Typical Element Sizes

- **Small Labels:** 1.3" x 0.4" (callouts)
- **Medium Boxes:** 1.5" x 0.4" (buttons/tags)
- **Large Shapes:** 2" x 2" (diagram elements)

### Text Box Pattern

- Many text boxes have 0.0" dimensions (auto-sized to content)
- Labels typically 12pt for emphasis, 9pt for descriptions
- Category labels: 6.75pt in top-left corner

---

## Australian English

All content should use **Australian English** spelling conventions.

### Spelling Rules

| Convention | Australian English | Not |
|------------|-------------------|-----|
| **-ise/-isation** | organise, organisation, prioritise, optimisation | organize, organization, prioritize, optimization |
| **-our** | colour, behaviour, favour | color, behavior, favor |
| **-re** | centre, metre | center, meter |
| **-gramme** | programme (non-computer contexts) | program (only for computer programs) |
| **licence/license** | licence (noun), license (verb) | license for both |
| **practice/practise** | practice (noun), practise (verb) | practice for both |

### Examples

- "The organisation will prioritise the optimisation of its colour scheme."
- "The centre of the programme focuses on behaviour change."
- "We need to practise good practice when licensing our licence."

---

## Slide Design Rules

### Rule 1: Title Size Dominance

No text in the slide body should exceed the size of the slide title. The title must be the largest text element on standard content slides.

### Rule 2: Title Font Size Consistency

Use the same font size for slide titles across all standard content slides. Do not vary title sizes between slides - this creates visual consistency and professional rhythm throughout the presentation.

### Rule 3: Title Length & Punctuation

- Slide titles should be no more than **2 lines** long
- Titles **do not end in a full stop** (period)
- Keep titles concise and impactful

### Rule 4: Body Font Size Consistency

- Maintain consistent font sizes for body text across all slides whenever possible
- Standard body text: 10.5pt for primary bullets, 9pt for supporting text
- Only reduce font size when absolutely necessary to fit content
- If reduction is needed, reduce proportionally across all body elements on that slide

### Rule 5: Title Placement Consistency

- Titles should appear in the same position on every standard content slide
- **Standard title position:** 0.68" from left, 0.38" from top
- **Exception:** Divider slides and heavy visual slides may use alternative title placements
- Maintain this consistency to create visual rhythm throughout the presentation

### Rule 6: Negative Space

- Prioritise creating breathing room on slides
- Avoid cramming content - use white space strategically
- If content doesn't fit comfortably with adequate negative space, consider splitting across multiple slides
- Negative space improves readability and visual impact

### Application

- When creating slides, always verify these rules are followed before finalising
- If a slide violates these rules, reassess the content strategy rather than breaking the design system
- Consistency in these elements creates professional, polished presentations
- Theme colours (accent1, lt2, etc.) should be used instead of hard-coded hex values when possible for consistency
- Font sizes in PowerPoint XML are in 1/100th points (multiply by 100)
- All measurements provided in EMUs can be converted: 1 inch = 914,400 EMUs
