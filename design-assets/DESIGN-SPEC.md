# Binh An Business Advisory - Figma Design Specification

**Figma File**: `uGYgjqEQnBL4Ai6wrs7X9N`
**Page**: Page 1 (0:1)
**Main Frame**: BinhAn - Opt1 (5:2)

## Design System

### Brand Colors (from Brand Guidelines PDF)

**Primary Colors**:
- Teal: `#64c6c4` (RGB 100, 198, 196)
- Light Green: `#a3ca6a` (RGB 163, 202, 106)
- Navy: `#202245` (RGB 32, 34, 69)

**Secondary Colors**:
- Charcoal: `#2b2b2e`
- Slate Grey: `#70747b`
- Cloud Grey: `#e8ebed`
- Gold: `#a49c86`
- Off White: `#f8faf8`
- White Amber: `#f2efea`

### Figma Design Colors (extracted from design)

**Primary Gradient (CTA buttons)**:
```css
background: linear-gradient(90deg, rgba(0, 187, 167, 1) 0%, rgba(0, 188, 125, 1) 100%);
/* #00BBA7 → #00BC7D */
```

**Section Backgrounds**:
- White: `#FFFFFF`
- Light slate: `#F1F5F9`
- Dark footer: `#0F172B`

**Text Colors**:
- Heading dark: `#101828`
- Body text: `#4A5565`
- Teal accent: `#00786F`
- Badge bg: `#CBFBF1`

**Decorative Blurs**:
- `rgba(150, 247, 228, 0.2)` with `blur(200px)`
- `rgba(164, 244, 207, 0.2)` with `blur(200px)`

### Typography

**Primary Font**: SF Pro (brand guidelines) / Poppins + Inter (Figma design)

- **Headings (H2)**: Poppins 600, 36px, line-height 1.25em, letter-spacing -2.78%
- **Labels/Badges**: Inter 500, 14px, line-height 1.43em
- **Body text**: Inter 400, 18px, line-height 1.56em

### Spacing & Layout

- **Page width**: 2044px canvas, 1216px content area (centered with 414px padding each side)
- **Section padding**: 64px vertical
- **Card border-radius**: 16px
- **Button border-radius**: 33554400px (fully rounded / pill)
- **Card gap**: 16px grid

### Effects

**Card shadows**:
```css
box-shadow: 0px 10px 40px 0px rgba(0, 0, 0, 0.08);
```

**Button shadows**:
```css
box-shadow: 0px 4px 6px -4px rgba(0, 187, 167, 0.2), 0px 10px 15px -3px rgba(0, 187, 167, 0.2);
```

**Header shadow**:
```css
box-shadow: 0px 4px 30px 0px rgba(20, 184, 166, 0.1);
```

## Section Architecture

### 1. Header (5:785)
- **Height**: 80px
- **Background**: `rgba(255, 255, 255, 0.95)` (semi-transparent white)
- **Shadow**: `0px 4px 30px 0px rgba(20, 184, 166, 0.1)`
- **Logo** (5:787): 225x48px, image ref `0eeec96f7393f95821c19bd53fd46083320d7af7`
- **Navigation** (5:788): Row layout, 32px gap between links
  - Links (5:789-5:797): Services, About, Pricing, Resources, Contact
  - CTA Button (5:799): Gradient fill, pill shape

### 2. Hero (5:4)
- **Height**: 810px
- **Background**: `linear-gradient(135deg, #F1F5F9 0%, #FFFFFF 50%, rgba(203, 251, 241, 0.3) 100%)`
- **Left Column** (5:69): Text content, 576px wide
  - Badge (5:70): Pill with teal border `#CBFBF1`
  - H1 (5:75): "Peace, Stability, Long-Term Prosperity"
  - Body (5:79): Description paragraph
  - CTA buttons (5:81): Primary + secondary
  - Trust strip (5:91): Stats/credentials with border-top
- **Right Column** (5:8): Visual cards, 576px wide
  - Profile card (5:21): Circular, 420x420px, teal shadow
  - Floating cards (5:35, 5:44, 5:56): Stats cards with shadows

### 3. Services (5:116)
- **Height**: 921px
- **Background**: `#FFFFFF`
- **Section Header** (5:117): Centered
  - Badge: "WHAT WE DO" on `#CBFBF1` pill
  - H2: "Comprehensive Services for SMEs" (Poppins 600, 36px)
  - Subtitle: Inter 400, 18px
- **Cards Grid** (5:124): 3-column grid, 2 rows
  - 6 ServiceCards (5:125, 5:143, 5:153, 5:166, 5:176, 5:185)
  - Each card: gradient bg `#F8FAFC → #FFFFFF`, border `#E2E8F0`, radius 16px
  - Icon container: 64x64px with gradient fills (teal variants)
  - Card spacing: 416px apart horizontally, 304px apart vertically

### 4. Process (5:195)
- **Height**: 741px
- **Background**: `#F1F5F9`
- **Section Header**: Centered, similar pattern to Services
- **Timeline** (5:207): Horizontal with gradient line `#96F7E4 → #A4F4CF`
- **Process Steps** (5:208): Column layout, 1216px wide
- **CTA Button** (5:274): Gradient pill, 243x56px

### 5. Why Choose Us (5:280)
- **Height**: 880px
- **Background**: `#FFFFFF`
- **Left Column** (5:283): Visual content area, 558x688px
  - Stats/metrics display (5:284): 558x600px
  - CTA Button (5:347): Gradient pill
- **Right Column** (5:353): Text content with 40px left padding
  - Section header (5:354): Left-aligned
  - Features list (5:361): Stacked cards with 16px gap

### 6. Call to Action (5:410)
- **Height**: 740px
- **Container** (5:411): Full-width gradient card, 628px tall, radius 24px
  - Gradient: `linear-gradient(135deg, #00BBA7 0%, #009689 50%, #00BC7D 100%)`
  - Shadow: `0px 25px 50px -12px rgba(0, 0, 0, 0.25)`
  - Decorative blurs with dark teal `#004F3B`
- **Left content** (5:415): 528px wide, text + buttons
- **Right content** (5:440): 528x500px, visual element

### 7. Testimonials (5:505)
- **Height**: 815px
- **Background**: `#F1F5F9`
- **Section Header** (5:510): Centered
- **Carousel** (5:523): 1216px wide, 350px tall
  - Cards container (5:524) with horizontal scroll
  - Nav buttons (5:656, 5:659): 48x48px circular, white with `#CBFBF1` border
- **CTA Button** (5:517): Outlined style with `#E2E8F0` border

### 8. Footer (5:662)
- **Height**: 513px
- **Background**: `#0F172B` (dark navy)
- **Decorative blurs**: Dark teal gradients
- **Content** (5:666): 1280px wide, 32px horizontal padding
  - 4-column layout (5:667):
    - Brand column (5:668): 384px wide, logo + description
    - Services column (5:689): 176px wide
    - Company column (5:713): 176px wide
    - Contact column (5:741): 280px wide
  - Bottom bar (5:775): Copyright + social links, top border `#1D293D`

## Node ID Reference (for maintenance)

| Section | Node ID | Key Children |
|---------|---------|--------------|
| Header | 5:785 | Logo: 5:787, Nav: 5:788, CTA: 5:799 |
| Hero | 5:4 | Text: 5:69, Visuals: 5:8 |
| Services | 5:116 | Header: 5:117, Cards: 5:124 |
| Process | 5:195 | Header: 5:200, Steps: 5:207, CTA: 5:274 |
| WhyChooseUs | 5:280 | Left: 5:283, Right: 5:353 |
| CallToAction | 5:410 | Container: 5:411 |
| Testimonials | 5:505 | Header: 5:510, Carousel: 5:523 |
| Footer | 5:662 | Columns: 5:667, Bottom: 5:775 |

## Downloaded Assets

All assets saved to `design-assets/`:
- `logo.png` (474x101)
- `header.png` (4208x280)
- `hero-section.png` (4088x1620)
- `services-section.png` (4088x1842)
- `process-section.png` (4088x1483)
- `why-choose-us-section.png` (4088x1761)
- `cta-section.png` (4088x1480)
- `testimonials-section.png` (4088x1630)
- `footer-section.png` (4088x1026)
- `full-page.png` (3573x9388)
