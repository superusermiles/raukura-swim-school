# Raukura Swim School — Design Spec

## Design Direction
Raukura Swim School should feel fluid, coastal, and reassuring. The design balances soft motion and clear structure. It must appeal first to parents making a trust-based decision, while still feeling welcoming to adult learners. The visual identity should reference water through layering, translucency, rounded geometry, and wave-like section transitions rather than obvious clipart.

## Visual Identity

### Color Palette
Use a layered coastal palette with warmth.

- `--color-deep-tide`: `#123B5D` — primary dark blue for headings, nav text, footer
- `--color-lagoon`: `#2C7DA0` — core brand blue for buttons and links
- `--color-sea-glass`: `#8FD3C1` — soft supporting accent for cards and highlights
- `--color-sun-warm`: `#F3E7D3` — warm sand background tone for alternating sections
- `--color-coral-bloom`: `#FF7A6B` — energetic accent for CTAs and small badges
- `--color-foam`: `#F7FBFC` — near-white page background

### Usage
- Primary CTA: lagoon background with foam text, hover to deep tide
- Secondary CTA: transparent with deep tide border on light surfaces
- Section alternation: foam / sun-warm / foam / tinted lagoon wash
- Small accent moments: coral bloom for icons, progress markers, announcement pill

### Typography
Google Font pairing:
- Headings: **Fraunces** — weight 600/700 for warmth and memorability
- Body/UI: **Manrope** — weight 400/500/600 for clarity and mobile readability

Google Fonts import:
```html
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,600;9..144,700&family=Manrope:wght@400;500;600;700&display=swap" rel="stylesheet">
```

### Design Tokens
- Border radius:
  - `--radius-sm: 10px`
  - `--radius-md: 18px`
  - `--radius-lg: 28px`
  - `--radius-pill: 999px`
- Spacing scale:
  - `--space-2: 8px`
  - `--space-3: 12px`
  - `--space-4: 16px`
  - `--space-6: 24px`
  - `--space-8: 32px`
  - `--space-12: 48px`
  - `--space-16: 64px`
  - `--space-24: 96px`
- Shadow system:
  - `--shadow-soft: 0 10px 30px rgba(18, 59, 93, 0.08)`
  - `--shadow-card: 0 16px 40px rgba(18, 59, 93, 0.12)`
  - `--shadow-float: 0 24px 60px rgba(18, 59, 93, 0.16)`
- Max content width: `1200px`

## Layout and Art Direction

### Overall Feel
- Airy and layered
- Soft organic shapes with clear grids inside sections
- A split hero with overlapping image cards and floating stat chips
- Minimal top navigation over a tinted background
- Sections alternate between editorial copy blocks and practical card-based information

### Navigation
- Sticky top bar
- Logo left, links centered/right: Home, Programmes, Why Raukura, FAQs, Contact
- CTA button: Book an Assessment
- Desktop nav sits inside a translucent rounded container with subtle blur
- Mobile nav collapses into a full-width slide-down panel with large tap targets

### Hero Style
- Split layout: copy left, layered photography right
- Left: eyebrow, h1, supporting paragraph, two CTAs, trust row
- Right: large rounded main image with two smaller offset image cards
- Floating chips: “Small groups”, “Water safety first”, “All ages welcome”
- Background includes a soft radial wash and faint topographic-wave pattern

## Logo Specification

### Logo Concept
A simple emblem plus wordmark. The emblem combines a feather-like droplet and wave curl to reflect the name Raukura and the movement of water. The shape should feel gentle and upward-moving, not sporty or aggressive.

### Logo SVG
```svg
<svg width="200" height="48" viewBox="0 0 200 48" fill="none" xmlns="http://www.w3.org/2000/svg">
  <g>
    <path d="M26 8C18.5 8 13 14 13 21.2C13 31 22.4 37.6 26 40C29.6 37.6 39 31 39 21.2C39 14 33.5 8 26 8Z" fill="#2C7DA0"/>
    <path d="M26 13C21.8 13 19 16.4 19 20.4C19 25.9 23.8 30.3 26 32.1C28.2 30.3 33 25.9 33 20.4C33 16.4 30.2 13 26 13Z" fill="#F7FBFC"/>
    <path d="M18 24.5C20.8 23.2 23.7 22.6 26.7 22.6C29.7 22.6 32.8 23.4 36 25.1C33.2 29.4 29.2 33 26 35.3C22.8 33 19.9 29.4 18 24.5Z" fill="#8FD3C1"/>
  </g>
  <text x="52" y="22" fill="#123B5D" font-family="Fraunces, serif" font-size="20" font-weight="700">Raukura</text>
  <text x="52" y="38" fill="#2C7DA0" font-family="Manrope, sans-serif" font-size="12" font-weight="700" letter-spacing="0.18em">SWIM SCHOOL</text>
</svg>
```

### Color Variants
- Primary: deep tide wordmark, lagoon emblem, sea-glass highlight on light background
- Reversed: foam wordmark and inner shape on deep tide background
- Monochrome: all deep tide or all white

### Usage Notes
- Minimum logo width: 110px
- Clear space: height of the emblem around all sides
- Do not place on busy photography without a solid or blurred backing plate

## Favicon Specification

### Favicon Concept
Use only the feather-droplet emblem. Keep the shape bold enough to read at 16px.

### Favicon SVG
```svg
<svg width="64" height="64" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M32 10C22 10 15 18 15 27.5C15 40.5 27.5 49.3 32 52C36.5 49.3 49 40.5 49 27.5C49 18 42 10 32 10Z" fill="#2C7DA0"/>
  <path d="M20 31C24.2 29.2 28.2 28.4 32.4 28.4C36.4 28.4 40.7 29.4 45 31.8C40.9 37.8 35.7 42.6 32 45.2C28.1 42.5 23.8 37.7 20 31Z" fill="#8FD3C1"/>
</svg>
```

### Favicon Colors
- Lagoon icon on transparent background
- Sea-glass internal wave detail

## Page Structure

### Home Page `/`
1. Sticky nav
2. Hero split layout
3. Trust strip with stats
4. Programme pathway section
5. Why families choose Raukura section
6. Instructor philosophy / about preview
7. Testimonials
8. FAQ preview
9. Contact CTA band
10. Footer

### Programmes Page `/programmes`
1. Intro hero
2. Programme cards grid
3. Progression timeline
4. Private lessons and intensives highlight
5. CTA

### About Page `/about`
1. Intro hero with founder/instructor framing
2. Teaching philosophy editorial section
3. Safety and progression standards
4. Facility overview
5. CTA

### FAQs Page `/faqs`
1. Simple heading block
2. Accordion list grouped by topic
3. CTA block

### Contact Page `/contact`
1. Contact intro
2. Enrolment form block
3. Visit / session details
4. Map placeholder card
5. FAQ shortcut links

## Component Specifications

### Buttons
- Primary: lagoon fill, foam text, pill radius, medium shadow
- Hover: deep tide fill, translateY(-1px)
- Secondary: foam or transparent fill, deep tide border
- Text button: underlined on hover with coral accent arrow

### Cards
- Rounded 28px corners
- Mixed image and text cards
- Programme cards use tinted top icon badge and concise age tag
- Testimonial cards use warm sand background with quotation mark accent

### Forms
- White card on tinted background
- Inputs: 56px height, 16px horizontal padding, 2px border on focus in lagoon
- Submit button full width on mobile, inline on desktop
- Fields: parent/caregiver name, swimmer age, programme interest, experience level, phone, email, message

### Hero
- H1 max width around 10 words per line
- Main image 4:5 crop
- Secondary image cards 3:4 crop stacked diagonally
- Trust row includes “Qualified instructors”, “Small groups”, “Warm, welcoming environment”

### Footer
- Deep tide background
- Logo reversed
- Three columns on desktop: navigation, programmes, contact details
- Bottom row: copyright + social links

## Responsive Breakpoints
- Mobile: 375px+
- Tablet: 768px+
- Desktop: 1024px+
- Large desktop: 1280px+

### Responsive Behaviour
- Hero collapses to single column on mobile with image stack below text
- Nav links move into toggle panel under sticky bar
- Programme pathway becomes horizontal scroll cards on small screens
- Testimonial grid collapses from 3 columns to 1
- Contact section stacks form above details card

## Image Plan
Use calm, cohesive poolside imagery with natural light, blue water, and family/instructor warmth. Developer should use these exact URLs or the direct Unsplash image IDs where needed.

### Home
- Hero main image: `https://images.unsplash.com/photo-1519315901367-f34ff9154487?w=900&h=1100&fit=crop` — child swimming underwater
- Hero supporting image 1: `https://images.unsplash.com/photo-1438029071396-1e831a7fa6d8?w=600&h=760&fit=crop` — parent and child in water
- Hero supporting image 2: `https://images.unsplash.com/photo-1600965962361-9035dbfd1c50?w=600&h=760&fit=crop` — swimmer at pool edge
- Programme section: `https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&h=600&fit=crop` — serene water texture for section backdrop detail
- Why choose us: `https://images.unsplash.com/photo-1517838277536-f5f99be501cd?w=800&h=960&fit=crop` — instructor-style portrait
- Testimonials / CTA image: `https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800&h=900&fit=crop` — child in bright water

### Programmes
- Intro image: `https://images.unsplash.com/photo-1560090995-01632a28895b?w=900&h=1100&fit=crop` — young swimmer portrait
- Cards support image: `https://images.unsplash.com/photo-1576013551627-0b7d7916aa1c?w=800&h=900&fit=crop` — family pool moment
- Intensives section: `https://images.unsplash.com/photo-1527761939622-9119094630cf?w=900&h=700&fit=crop` — lane pool atmosphere

### About
- Hero image: `https://images.unsplash.com/photo-1552674605-db6ffd4facb5?w=900&h=1100&fit=crop` — instructor helping swimmer
- Philosophy section: `https://images.unsplash.com/photo-1544717305-2782549b5136?w=900&h=700&fit=crop` — supportive coaching scene
- Facility section: `https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=900&h=700&fit=crop` — clean pool architecture

### Contact
- Contact side image: `https://images.unsplash.com/photo-1526232761682-d26e03ac148e?w=900&h=1100&fit=crop` — calm poolside portrait
- CTA image: `https://images.unsplash.com/photo-1503457574462-bd27054394c1?w=800&h=700&fit=crop` — smiling child in water

## Accessibility Notes
- Minimum text contrast 4.5:1
- Buttons and links require visible focus rings in coral bloom or lagoon
- FAQ accordion keyboard accessible with ARIA states
- Forms must include labels, error states, and success confirmation
- Decorative wave shapes should not contain essential information
