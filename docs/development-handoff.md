# Raukura Swim School — Development Handoff

## Project Setup
- Repo: `superusermiles/raukura-swim-school`
- Local path: `/home/bob/workspace/raukura-swim-school`
- Framework: Next.js App Router + TypeScript + Tailwind
- Branch: `main`

## Routes
- `/` — Home
- `/programmes` — Programmes overview
- `/about` — About / teaching philosophy
- `/faqs` — FAQ page
- `/contact` — Contact and enrolment enquiry

## Site Metadata
### Global
- Title template: `%s | Raukura Swim School`
- Default title: `Raukura Swim School | Calm, Confidence-Building Swim Lessons`
- Meta description: `Swim lessons for babies, children, teens, and adults in a calm, supportive environment. Build water confidence with patient instructors at Raukura Swim School.`

### Per Page
- Home: `Swim Lessons for Every Stage | Raukura Swim School`
- Programmes: `Programmes | Raukura Swim School`
- About: `About | Raukura Swim School`
- FAQs: `FAQs | Raukura Swim School`
- Contact: `Contact | Raukura Swim School`

## Tailwind / Design Tokens
```ts
colors: {
  deepTide: '#123B5D',
  lagoon: '#2C7DA0',
  seaGlass: '#8FD3C1',
  sunWarm: '#F3E7D3',
  coralBloom: '#FF7A6B',
  foam: '#F7FBFC',
}
fontFamily: {
  heading: ['Fraunces', 'serif'],
  body: ['Manrope', 'sans-serif'],
}
borderRadius: {
  sm: '10px',
  md: '18px',
  lg: '28px',
  pill: '999px',
}
boxShadow: {
  soft: '0 10px 30px rgba(18, 59, 93, 0.08)',
  card: '0 16px 40px rgba(18, 59, 93, 0.12)',
  float: '0 24px 60px rgba(18, 59, 93, 0.16)',
}
```

## Logo SVG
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

## Favicon SVG
```svg
<svg width="64" height="64" viewBox="0 0 64 64" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M32 10C22 10 15 18 15 27.5C15 40.5 27.5 49.3 32 52C36.5 49.3 49 40.5 49 27.5C49 18 42 10 32 10Z" fill="#2C7DA0"/>
  <path d="M20 31C24.2 29.2 28.2 28.4 32.4 28.4C36.4 28.4 40.7 29.4 45 31.8C40.9 37.8 35.7 42.6 32 45.2C28.1 42.5 23.8 37.7 20 31Z" fill="#8FD3C1"/>
</svg>
```

## Component Breakdown

### 1. `SiteHeader`
**Props:** `links`, `ctaLabel`, `ctaHref`
- Sticky header with rounded translucent shell
- Logo left, nav right, CTA button visible on desktop
- Mobile: hamburger opens full-width dropdown card

### 2. `HeroSplit`
**Props:** `eyebrow`, `title`, `body`, `primaryCta`, `secondaryCta`, `trustItems`, `mainImage`, `imageCards`, `statChips`
- Left aligned copy, right layered imagery
- Add soft background glow and subtle wave pattern overlay

### 3. `TrustStatsRow`
**Props:** `items`
- Three or four compact stat cards
- Example items: `25+ years combined teaching experience`, `Small-group classes`, `Lessons from babies to adults`

### 4. `ProgrammePathway`
**Props:** `programmes`
- Horizontal step cards on desktop, swipeable on mobile
- Each card shows age, title, summary, and key outcome

### 5. `ReasonsGrid`
**Props:** `items`, `image`
- Two-column layout: photo on one side, bento grid of reasons on the other

### 6. `EditorialStoryBlock`
**Props:** `heading`, `body`, `bullets`, `image`, `imageSide`
- Used on home and about pages

### 7. `TestimonialCards`
**Props:** `items`
- 3 cards desktop, 1 column mobile

### 8. `FaqPreview`
**Props:** `items`, `ctaHref`
- 4-question preview on home page

### 9. `ContactBand`
**Props:** `heading`, `body`, `button`, `image`
- Full-width warm section before footer

### 10. `PageHero`
**Props:** `title`, `intro`, `image`, `eyebrow`
- Reusable for inner pages

### 11. `ProgrammeCardsGrid`
**Props:** `items`
- Detailed programme cards with age band, class ratio, lesson focus, CTA

### 12. `ProgressionTimeline`
**Props:** `steps`
- Desktop vertical or horizontal timeline, stacked cards on mobile

### 13. `FaqAccordion`
**Props:** `groups`
- Accessible accordion with keyboard support

### 14. `EnrolmentForm`
**Props:** none or `programmeOptions`
- Fields defined below

### 15. `SiteFooter`
**Props:** `nav`, `programmes`, `contact`
- Reversed logo, link columns, contact details

## Exact Page Content

### Home `/`
#### Hero
- Eyebrow: `Calm, confidence-building swim lessons`
- Heading: `Helping every swimmer feel safe, strong, and at home in the water`
- Body: `From baby water familiarisation to adult beginners, Raukura Swim School offers patient, progression-based lessons designed to build confidence for life.`
- Primary CTA: `Book an Assessment` → `/contact`
- Secondary CTA: `Explore Programmes` → `/programmes`
- Trust items:
  - `Qualified instructors`
  - `Small groups`
  - `Warm, welcoming environment`
- Stat chips:
  - `Water safety first`
  - `Babies to adults`
  - `Confidence at every stage`
- Images:
  - Main: `https://images.unsplash.com/photo-1519315901367-f34ff9154487?w=900&h=1100&fit=crop`
  - Card 1: `https://images.unsplash.com/photo-1438029071396-1e831a7fa6d8?w=600&h=760&fit=crop`
  - Card 2: `https://images.unsplash.com/photo-1600965962361-9035dbfd1c50?w=600&h=760&fit=crop`

#### Trust Stats Row
- `25+ years combined teaching experience`
- `Small-group lesson structure`
- `Programmes for babies, children, teens, and adults`

#### Programme Pathway Section
- Section title: `A clear pathway from first splashes to strong technique`
- Intro: `Families can see exactly where to start and how progress happens.`
- Cards:
  1. `Water Starters` — `6 months–2 years` — `Gentle parent-and-child classes focused on comfort, submersion confidence, songs, and safe movement.`
  2. `Little Paddlers` — `3–4 years` — `Play-based lessons that build listening skills, floating, kicks, and independent confidence.`
  3. `Confident Swimmers` — `5–8 years` — `Structured beginner and intermediate classes introducing breathing, streamline, and stroke foundations.`
  4. `Technique & Endurance` — `9–15 years` — `Refined stroke work, endurance, and preparation for squads or surf participation.`
  5. `Adult Confidence` — `16+` — `Supportive beginner-friendly lessons for adults returning to the water or learning for the first time.`
- Supporting image accent: `https://images.unsplash.com/photo-1507525428034-b723cf961d3e?w=800&h=600&fit=crop`

#### Why Families Choose Raukura
- Heading: `Why families choose Raukura`
- Copy: `Our lessons balance technique with emotional confidence. We meet swimmers where they are, celebrate progress, and teach in a way that feels calm, personal, and safe.`
- Reasons:
  - `Small groups for focused attention`
  - `Patient instructors with clear progression plans`
  - `Water safety woven into every lesson`
  - `Supportive environment for nervous swimmers`
- Image: `https://images.unsplash.com/photo-1517838277536-f5f99be501cd?w=800&h=960&fit=crop`

#### Teaching Philosophy Preview
- Heading: `Progress starts with trust`
- Body: `Great swim teaching is not about rushing children through badges. It is about helping them feel secure, capable, and ready for the next step. That same approach supports teens refining technique and adults overcoming hesitation.`
- Bullets:
  - `Confidence before pressure`
  - `Technique taught in manageable steps`
  - `Consistent instructor communication with families`
- Image: `https://images.unsplash.com/photo-1544551763-46a013bb70d5?w=800&h=900&fit=crop`

#### Testimonials
- `"My daughter went from clinging to the wall to swimming across the pool with a smile. The teachers are calm, kind, and incredibly skilled." — Maia T.`
- `"As an adult beginner, I never felt embarrassed. Every lesson felt supportive and practical." — Jordan R.`
- `"The programme structure made it easy to understand what level my son needed and what came next." — Hannah P.`

#### FAQ Preview
- `What age can babies start lessons?` → `Babies can begin from around 6 months in our parent-and-child water familiarisation classes.`
- `Do you offer lessons for nervous swimmers?` → `Yes. We regularly support children and adults who need a slower, more confidence-focused start.`
- `How do I know which class is right?` → `We recommend starting with an assessment or guided enrolment enquiry so we can place swimmers accurately.`
- `Are private lessons available?` → `Yes. Private sessions and holiday intensives are offered subject to availability.`

#### Contact Band
- Heading: `Ready to find the right class?`
- Body: `Book an assessment or send us an enquiry. We will help you choose the best starting point for your swimmer.`
- Button: `Start Your Enquiry`
- Image: `https://images.unsplash.com/photo-1503457574462-bd27054394c1?w=800&h=700&fit=crop`

### Programmes `/programmes`
#### Intro Hero
- Eyebrow: `Programmes`
- Title: `Swim lessons for every age and stage`
- Intro: `Our class pathway is designed to help swimmers build confidence steadily, with clear goals at each level.`
- Image: `https://images.unsplash.com/photo-1560090995-01632a28895b?w=900&h=1100&fit=crop`

#### Programme Cards
1. `Water Starters` — `6 months–2 years` — `Parent and child` — `Songs, floating, safe holds, water confidence`
2. `Little Paddlers` — `3–4 years` — `Small group` — `Listening, kicking, face-in-water confidence, entry and exit skills`
3. `Confident Swimmers 1` — `5–6 years` — `Beginner` — `Body position, bubbles, independent movement, back float`
4. `Confident Swimmers 2` — `6–8 years` — `Intermediate` — `Breathing rhythm, freestyle foundations, backstroke basics`
5. `Technique & Endurance` — `9–15 years` — `Advanced youth` — `Stroke refinement, stamina, turns, confidence in deeper water`
6. `Adult Confidence` — `16+` — `Adult beginner/intermediate` — `Relaxation, breathing, basic strokes, personal confidence goals`
- Support image: `https://images.unsplash.com/photo-1576013551627-0b7d7916aa1c?w=800&h=900&fit=crop`

#### Progression Timeline
- `Join with an assessment`
- `Start in the best-fit class`
- `Build confidence and core skills`
- `Progress to stronger technique`
- `Move into endurance or private refinement`

#### Private Lessons & Intensives
- Heading: `Need more tailored support?`
- Body: `Private lessons help nervous swimmers, intensive learners, and technique-focused teens move forward with individual attention. Holiday intensives are ideal for momentum during school breaks.`
- Image: `https://images.unsplash.com/photo-1527761939622-9119094630cf?w=900&h=700&fit=crop`

### About `/about`
#### Intro Hero
- Eyebrow: `About Raukura`
- Title: `A calmer way to learn the water`
- Intro: `Raukura Swim School was shaped around a simple idea: swimmers learn best when they feel safe, seen, and steadily challenged.`
- Image: `https://images.unsplash.com/photo-1552674605-db6ffd4facb5?w=900&h=1100&fit=crop`

#### Teaching Philosophy
- Heading: `Teaching built on patience and progression`
- Body: `We break swim skills into clear, manageable steps so progress feels achievable. Our instructors use calm communication, consistent routines, and age-appropriate teaching methods that support both confidence and technique.`
- Bullets:
  - `Encouraging instruction without pressure`
  - `Strong water safety habits from day one`
  - `Visible skill progression for families`
- Image: `https://images.unsplash.com/photo-1544717305-2782549b5136?w=900&h=700&fit=crop`

#### Safety & Standards
- Heading: `Safety is part of every lesson`
- Copy: `From pool entries and exits to breathing control and safe movement, water safety is not a separate talk. It is built into every stage of teaching. We maintain clear class ratios, structured lesson plans, and instructor communication with families.`

#### Facility Overview
- Heading: `A bright, welcoming pool environment`
- Copy: `The learning environment should feel clean, calm, and easy to navigate for families. Use imagery and layout that suggest warm indoor light, clear signage, and a settled rhythm rather than crowded public-pool chaos.`
- Image: `https://images.unsplash.com/photo-1518609878373-06d740f60d8b?w=900&h=700&fit=crop`

### FAQs `/faqs`
#### Intro
- Heading: `Frequently asked questions`
- Intro: `Everything parents and swimmers usually want to know before getting started.`

#### FAQ Groups
**Getting Started**
- `How do I book?` — `Use the contact form to request an assessment or enrolment guidance. We will recommend the right starting class.`
- `Can my child start with no experience?` — `Yes. Many swimmers begin with little or no confidence in the water.`
- `Do adults join too?` — `Yes. Adult beginners and returning swimmers are welcome.`

**Lessons**
- `How long are lessons?` — `Standard lessons run for 30 minutes for younger swimmers and up to 45 minutes for older or advanced groups.`
- `Are classes grouped by age or ability?` — `Both. Age helps determine fit, but confidence and skill level matter most.`
- `Do you offer private lessons?` — `Yes, subject to timetable availability.`

**Practical Details**
- `What should we bring?` — `Swimwear, towel, goggles if preferred, and for younger children any required swim nappy.`
- `Can I watch the lesson?` — `Yes, from designated viewing areas where available.`
- `What happens if we miss a class?` — `Include a short make-up lesson policy or contact process.`

### Contact `/contact`
#### Intro
- Eyebrow: `Contact`
- Title: `Book an assessment or ask about classes`
- Intro: `Tell us a little about your swimmer and we will help you choose the best programme.`
- Side image: `https://images.unsplash.com/photo-1526232761682-d26e03ac148e?w=900&h=1100&fit=crop`

#### Form Fields
- Parent/Caregiver Name
- Swimmer Name
- Swimmer Age
- Programme of Interest
- Current Experience Level
- Phone Number
- Email Address
- Preferred Days/Times
- Message

#### Contact Details Card
- Phone: `(09) 555-0184`
- Email: `hello@raukuraswimschool.co.nz`
- Location: `Harbour View Aquatic Centre, Bayside, Auckland`
- Hours: `Mon–Sat, 8am–6pm`

#### Additional Copy
- `Not sure where to start? We are happy to recommend the right first step based on age, confidence, and prior experience.`

## Responsive Notes
- Header CTA becomes full-width inside mobile menu
- Hero image cards simplify to one main image plus one small overlapping card on narrow screens
- Programme cards can become a swipeable carousel under 640px
- About page editorial sections should alternate on desktop, stack image below text on mobile
- Contact page uses single-column form-first layout on mobile

## Micro-Interactions
- Buttons lift by 1px and darken on hover
- Stat chips float subtly with small translate animation on load
- FAQ accordion uses smooth height transition and rotating plus icon
- Programme cards slightly scale image on hover
- Section reveals can fade upward on scroll, kept subtle and fast

## SEO Requirements
- Use one H1 per page
- Descriptive alt text for all imagery
- Add LocalBusiness or SportsActivityLocation schema if implemented
- Add FAQ schema on `/faqs`
- Open Graph title/image per route

## Accessibility Requirements
- Visible keyboard focus states on all controls
- Semantic landmarks: header, main, nav, footer
- Form labels always visible
- Error messages linked with `aria-describedby`
- Avoid text over bright pool imagery without dark overlay
- Ensure mobile tap targets are at least 44px high
