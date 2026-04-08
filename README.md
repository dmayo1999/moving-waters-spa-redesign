# Moving Waters Spa — Website Redesign Pipeline

## Quick Reference
- **Owner:** Samantha (LMT MA73284, Facial Specialist FB9791887)
- **Contact:** movingwatersmassage@gmail.com / (321) 220-8794
- **Current Site:** https://movingwatersspa.com
- **Recommended Price:** $1,100
- **Site Score:** 3/10
- **Tier:** HIGH

---

## Implementation Plan

### Design Direction

**Color Palette**
| Role | Color | Hex |
|---|---|---|
| Primary Brand | Spa Teal | `#5BB5BA` |
| Primary Dark | Deep Slate | `#1C2B2D` |
| Accent | Warm Sand | `#D6C4A1` |
| Text Light | Soft Ivory | `#F7F3EE` |
| Text Dark | Charcoal | `#2E2E2E` |
| Neutral Surface | Pale Linen | `#F2EDE6` |
| Muted Divider | Sage Mist | `#A8BFB8` |

The current site's teal/watercolor identity is genuinely beautiful and should be preserved — the problem is execution, not brand. The new design honors the existing logo by pulling teal as a refined primary, pairing it with warm sand and linen to evoke a luxurious coastal spa rather than a generic healthcare template. Deep slate replaces harsh black for backgrounds.

**Typography**
- **Display / Headings:** *Cormorant Garamond* (Google Fonts) — Elegant serif, high contrast, feels spa-premium without being cold
- **Body / UI:** *Jost* (Google Fonts) — Clean geometric sans, excellent readability at small sizes
- **Accent / Quotes:** *Cormorant Garamond Italic* — for pull quotes and testimonials

**Mood / Vibe:** Coastal luxury wellness. Think high-end Indian Harbour Beach day spa. Warm, sensory, unhurried. Photography-forward with generous whitespace. Not clinical, not generic, not "Day Spa Canva template." The design should make visitors slow down and breathe.

---

### Sitemap

| Page | Purpose |
|---|---|
| **Home** | First impression — hero with brand promise, services overview, social proof, CTA to book |
| **Services** | Scannable full service menu organized by category with brief descriptions and pricing |
| **Advanced Facials** | Deep-dive landing page for the signature facial treatments (Alpha-Beta Peel, Beyond Botox, Microcurrent, Luxe Lift) |
| **Massage** | Classic and specialty massage detail page (Deep Tissue, Swedish, CBD, Craniosacral, Prenatal, etc.) |
| **Spa Experiences** | Couples Retreats, Spa Pamper Parties, Body Services — experiential/gifting focus |
| **About Samantha** | Samantha's credentials, story, 10+ years of experience, team bios (Ana, Alyssa) |
| **Contact & Booking** | Hours, address, phone, embedded booking widget or contact form, Google Map |

---

### Page-by-Page Breakdown

---

#### HOME

**Section 1 — Hero (Full Viewport)**
- **Layout:** Full-bleed background image (serene spa room, candles, water feature, or hands-on-back massage) with a semi-transparent deep-slate overlay (60% opacity). Text left-aligned, centered on mobile.
- **Components:**
  - Headline (Cormorant Garamond, ~60px desktop): *"A Moment of True Wellness in Indian Harbour Beach"*
  - Subheadline (Jost, ~18px): *"Advanced facials, therapeutic massage, and spa experiences — led by Samantha, Licensed Massage Therapist & Facial Specialist"*
  - Two CTAs: Primary button (teal fill, "Book Your Appointment") + Secondary ghost button ("Explore Services")
  - TripAdvisor Travelers' Choice Award badge rendered as an inline badge component (svg or image) bottom-left of hero
- **Copy guidance:** The hero must immediately communicate what Moving Waters *is* and *does.* Avoid leading with the logo. The award badge provides instant credibility.
- **Image guidance:** Soft-lit spa interior. Warm candlelight tones. Avoid stock-photo-obvious imagery — source from spa photography that feels personal to the space. If Samantha has real photos of the treatment rooms, use them.
- **Mobile behavior:** Stack vertically, headline drops to 36px, both CTAs stack full-width.

**Section 2 — Trust Strip**
- **Layout:** Horizontal band, pale linen background, 4 columns (stacks to 2x2 on mobile)
- **Components:** Icon + stat pairs:
  - 🏆 TripAdvisor Travelers' Choice
  - ⭐ 4.5+ Stars on Yelp
  - 📅 10+ Years in Business
  - 🎓 Licensed & Certified (LMT + Facial Specialist)
- **Copy guidance:** One-line each. Factual, not boastful.
- **Mobile behavior:** 2×2 grid, centered.

**Section 3 — Services Overview (Category Cards)**
- **Layout:** 3-column card grid (2 on tablet, 1 on mobile). Each card ~280px wide.
- **Components:** 6 cards total — Advanced Facials, Classic Massage, Specialty Massage, Spa Experiences, Lash & Brow, Wellness Services. Each card: category photo, category name (Cormorant Garamond), 1-line description, "Learn More" link.
- **Copy guidance:** 1-sentence descriptions focused on *outcome* for the client, not process. Example: "Advanced Facials — Clinically-inspired skin treatments that visibly refresh and rejuvenate, from Alpha-Beta Peels to non-surgical Microcurrent lifting."
- **Image guidance:** One evocative photo per category. Real textures — stones, oils, green botanicals, facial steam.
- **Mobile behavior:** Single-column stack. Cards are full-width.

**Section 4 — Signature Highlight (Beyond Botox / Microcurrent)**
- **Layout:** 2-column split — image left (treatment close-up), text right. Dark slate background for contrast.
- **Components:** Small eyebrow label ("Featured Treatment"), large Cormorant heading, 2–3 body paragraphs, single CTA button.
- **Copy guidance:** Highlight the "Beyond Botox" Microcurrent facial as the marquee service — it's differentiating and curiosity-driving. *"Firm, lift, and sculpt without injections. Samantha's Microcurrent Luxe Lift uses bio-electric technology to re-educate facial muscles — the results speak for themselves."*
- **Mobile behavior:** Stacks to image-above-text layout.

**Section 5 — Testimonials**
- **Layout:** Full-width section, warm linen background. Carousel of 3 testimonials (arrows + dots). Quote in Cormorant Garamond Italic, attribution in Jost small caps.
- **Components:** Pull quotes from real reviews. Display star rating (5 stars). Source attribution (Yelp / TripAdvisor).
- **Copy — Testimonials to feature:**
  - *"Samantha gave me an excellent massage — she has a gift. Beautifully decorated and spotlessly clean."* — Yelp
  - *"The best massage we have EVER received. Attention to detail and service second to none."* — TripAdvisor
  - *"Staff went above and beyond. Spa services stellar — will be back 100%!"* — TripAdvisor
- **Mobile behavior:** Single testimonial visible, swipe-enabled.

**Section 6 — Spa Experience / Gift Cards**
- **Layout:** 2-column: left is atmospheric image (couples retreat, dimmed candles), right is text + CTA.
- **Components:** Heading ("Give the Gift of Relaxation"), short paragraph about Couples Retreats and Pamper Parties, two CTAs: "Explore Spa Experiences" + "Get a Gift Card."
- **Copy guidance:** Lean into the emotional gift angle — birthdays, anniversaries, bridal parties.
- **Mobile behavior:** Image above text, CTAs stack.

**Section 7 — Instagram Feed Strip**
- **Layout:** Horizontal scrolling row of 6 most recent Instagram posts from @movingwatersspa.
- **Components:** Each post as a square image tile with hover overlay showing IG icon. Link to Instagram profile.
- **Copy guidance:** Section label: "Follow Along @movingwatersspa"
- **Mobile behavior:** Horizontal scroll strip.

**Section 8 — Footer CTA Banner**
- **Layout:** Full-width teal background, centered text.
- **Components:** Headline: *"Ready to feel the difference?"* Sub-line: address, phone, hours. Large "Book Now" button (white text on dark slate).
- **Mobile behavior:** Stacked, centered.

---

#### SERVICES PAGE

**Section 1 — Page Header**
- Minimal hero with parallax-lite: spa photography background, dark overlay, heading "Our Services" in Cormorant, short paragraph: "Every service at Moving Waters is delivered with clinical expertise and genuine care. Browse by category below."

**Section 2 — Category Navigation (Sticky Tab Bar)**
- Horizontal tab strip: Advanced Facials | Body Services | Classic Massage | Specialty Massage | Spa Experiences | Lash & Brow | Wellness | Spray Tanning | Waxing
- Sticky on scroll. Active tab underline in teal.

**Section 3–N — Category Sections**
- Each category: large section heading + service cards in 3-up grid.
- Each service card: name, 2-sentence description, price if available, "Book" link.
- Categories in order: Advanced Facials, Classic Massage, Specialty Massage, Body Services, Spa Experiences, Lash & Brow, Wellness, Spray Tanning, Waxing.
- No prices currently — note to Samantha to provide pricing or add "call for pricing" link.

---

#### ADVANCED FACIALS PAGE

**Section 1 — Hero** — "Science Meets Skin Care." Dark background, close-up facial texture photography. Brief intro paragraph about Samantha's facial specialization (FB9791887).

**Section 2 — Service Cards (2-up grid on desktop)**
Each card: service name, what it is, what it does, who it's for, duration if known:
- Alpha-Beta Acid Peel — chemical exfoliation, skin resurfacing
- Beyond Botox (Microcurrent) — bio-electric muscle toning
- Luxe Lift — firming and lifting treatment
- Oxygen Facial — pressurized oxygen + serum infusion
- Baby Bump Facial — safe prenatal skin treatment

**Section 3 — FAQ** — 5–6 questions: "Is a peel right for sensitive skin?" / "How many Microcurrent sessions do I need?" / "What's the difference between Beyond Botox and Botox?" — Samantha to provide answers.

**Section 4 — CTA** — Book a consultation.

---

#### MASSAGE PAGE

**Section 1 — Hero** — "Therapeutic Touch. Real Results." Hands-on-back image. Brief paragraph about Samantha's LMT credentials and Ana's involvement.

**Section 2 — Classic Massage Grid** — Deep Tissue, Swedish, CBD Massage, Himalayan Salt Stone. Each: name, technique description, best for (tension relief, relaxation, etc.)

**Section 3 — Specialty Massage Grid** — Craniosacral Therapy, Myofascial Release, Oncology/Lymphatic Massage, Prenatal Massage, Stretch & Restore. Each card includes a note on who this treatment is designed for.

**Section 4 — Reflexology & Reiki** — Wellness modalities, slightly separate visual treatment (lighter card, italic typography).

**Section 5 — CTA** — Book a session.

---

#### SPA EXPERIENCES PAGE

**Section 1 — Hero** — "Celebrate Together." Couples retreat imagery, warm candlelight.

**Section 2 — Couples Retreats** — Large feature section with photography, descriptions of the joint experience.

**Section 3 — Spa Pamper Parties** — Bridal parties, birthdays, groups. Bullet list of what's included. Contact CTA (no checkout needed — inquiry form).

**Section 4 — Body Services** — Back Facial, Body Polish. Card format.

**Section 5 — Gift Cards CTA** — "The perfect gift for anyone in your life."

---

#### ABOUT PAGE

**Section 1 — Samantha Feature** — Full-width 2-col layout. Image of Samantha (in treatment room or professional headshot). Right side: her story (10+ years, dual licensure, passion for results-driven treatments). Display license numbers (builds trust/credibility with health-conscious clients).

**Section 2 — Team Cards**
- Ana — LMT, bio + specialties
- Alyssa — Spray Tan Artist, bio + technique

**Section 3 — Values / Philosophy** — 3-column icon layout: "Licensed & Credentialed," "Results-Driven Treatments," "A Space That Feels Like Home."

**Section 4 — TripAdvisor Award Display** — Embed or image of Travelers' Choice badge with note: "Recognized by TripAdvisor travelers for outstanding service."

---

#### CONTACT & BOOKING PAGE

**Section 1 — Contact Info Bar** — Address, phone, hours (Mon–Sat 9am–6pm, Sun Closed). Embedded Google Maps iframe.

**Section 2 — Booking Options**
- Primary: "Book Online" button → link to existing booking system (or integrate Square/Acuity if Samantha uses one)
- Secondary: Contact form (Name, Email, Phone, Service Interest, Preferred Day/Time, Message)

**Section 3 — FAQ** — Parking info, cancellation policy, what to wear/bring.

---

### Component Specifications

**Navigation Bar**
- Fixed/sticky on scroll (transparent over hero, solid deep-slate after scroll)
- Logo: teal watercolor mark + "Moving Waters Spa" in Cormorant Garamond
- Links: Home | Services | Facials | Massage | Spa Experiences | About | Book Now
- "Book Now" rendered as teal pill button (not plain link)
- Mobile: hamburger → full-screen overlay menu, links in Cormorant Garamond 32px

**Footer**
- 3-column layout (stacks to 1 on mobile)
- Col 1: Logo + tagline + social icons (Instagram, Facebook)
- Col 2: Quick links (Services, About, Contact, Book)
- Col 3: Contact info (address, phone, hours)
- Bottom bar: "© 2025 Moving Waters Spa · Indian Harbour Beach, FL" — NO third-party ads, no developer watermarks
- Background: deep slate `#1C2B2D`

**Contact Form**
- Fields: Name*, Email*, Phone, Service of Interest (dropdown), Preferred Date, Message
- Submit button: teal, "Send My Request"
- Validation: inline, real-time
- Success state: warm message, no redirect ("Thanks! We'll be in touch within 24 hours.")

**CTA Buttons**
- Primary: `background: #5BB5BA; color: #fff; border-radius: 4px; padding: 14px 28px; font-family: Jost; font-weight: 600; letter-spacing: 0.05em;`
- Secondary/Ghost: `border: 2px solid #5BB5BA; color: #5BB5BA; background: transparent;`
- Hover: Primary darkens to `#449FA4`; ghost fills to primary
- Disabled: 50% opacity, cursor-not-allowed

**Testimonial Cards**
- Background: pale linen `#F2EDE6`
- Large opening quote mark in teal, 80px, decorative
- Quote text: Cormorant Garamond Italic, 20px, charcoal
- Attribution: Jost, 13px, sage mist uppercase
- Star rating: 5 gold stars rendered as inline SVG
- Source badge: small Yelp or TripAdvisor logo

---

### Technical Notes

**Stack:** Static HTML5 + Tailwind CSS v3 (CDN or local build) + vanilla JS for carousel/scroll behaviors. No CMS needed for v1.

**Responsive Breakpoints:** 375px (mobile), 768px (tablet), 1280px (desktop). Mobile-first CSS. All grid layouts defined mobile → up.

**SEO Basics:**
- `<title>` tags: "Moving Waters Spa | Massage & Advanced Facials | Indian Harbour Beach, FL"
- Meta descriptions for each page (under 160 chars)
- Heading hierarchy: one `<h1>` per page, logical `<h2>`/`<h3>` structure
- Alt text on all images referencing service type + location
- Schema markup: LocalBusiness, LegalName, address, phone, hours, review aggregate

**Performance Targets:**
- Lighthouse score ≥ 90 mobile, ≥ 95 desktop
- Hero image WebP, max 200KB, lazy-load below-fold images
- Google Fonts loaded with `display=swap`
- No jQuery, no Bootstrap

**Booking Integration:** Recommend linking existing booking system (if she uses one) or implementing a free Acuity Scheduling embed. Note to confirm with Samantha.

---

## Pricing Analysis

### Recommended Price: $1,100

**Scope Justification:**
- 7-page website (Home, Services, Advanced Facials, Massage, Spa Experiences, About, Contact) = Standard/Complex tier
- Multiple service categories require careful information architecture
- Testimonials section with real reviews requires content curation
- Instagram feed integration adds minor complexity
- Photo-heavy layout requires careful optimization work
- Existing brand assets (logo, color palette) can be reused — reduces custom design work slightly

**Price Breakdown:**
| Item | Value |
|---|---|
| Design & Development (7 pages) | $900 |
| Service menu content organization | $100 |
| Testimonials + social proof integration | $50 |
| SEO setup (meta, schema, titles) | $50 |
| **Total** | **$1,100** |

**Payment Structure:**
- $550 upfront (50%) to begin
- $550 on delivery

**Optional Upsells:**
| Service | Price |
|---|---|
| Monthly maintenance (updates, backups, plugin checks) | $75/mo |
| Google Business Profile optimization (photos, services, review responses) | $150 one-time |
| Domain + hosting setup (if she needs a new host) | $100 one-time |

**Upsell Note:** The GBP optimization is a strong upsell here — Moving Waters has TripAdvisor recognition and strong Yelp reviews but likely has an underoptimized GBP. Getting her photos and services updated there directly drives local search traffic.

---

## Pitch — Email Version

**Subject:** Your website's first screen is your logo — nothing else

Hi Samantha,

I stopped by Moving Waters Spa's website after seeing your TripAdvisor Travelers' Choice Award, and I was genuinely impressed by what you've built over the last 10+ years. The reviews speak for themselves — clients describing the "best massage they've ever received" and calling you the gold standard. That's a real reputation.

Here's what caught my eye: the first thing someone sees when they land on your site is your logo, full-screen. The entire first view is just the watercolor mark. There's no headline, no "here's what we do," no reason to keep scrolling. For a visitor who found you from Google or a friend's recommendation, those first three seconds are everything — and right now they're spending those seconds looking at a logo with no context.

A few other things I noticed: the site's copyright still says 2018, there are no reviews or star ratings anywhere on the page (despite having a TripAdvisor Award and 4.5+ Yelp stars), and your full service menu — Advanced Facials, Specialty Massages, Couples Retreats — isn't easy to find or browse. You have an extraordinary range of services that most spas in Brevard don't offer, and the site doesn't reflect that.

I build websites for local Brevard businesses and I'd love to redesign Moving Waters. The vision: a polished, photo-forward spa site that leads with your award, surfaces your best reviews, and makes it easy for someone to find the right service and book. Priced at $1,100 for the full site — $550 upfront, $550 on delivery.

No pressure at all — just wanted to flag what I saw. If you'd like to see a quick mockup of what a new homepage could look like, I'm happy to put one together. Reply here or call me at any point.

David Gibson
dgib.me | Brevard County Web Design

---

## Pitch — In-Person Script

**Opening (at the front desk or a quiet moment):**
> "Hi, I'm David — I do web design locally here in Brevard. I was looking at Moving Waters' website before coming in because I saw your TripAdvisor award and I was genuinely curious. I have to ask — do you know what the first thing someone sees when they land on your site is?"

*(pause, let her guess or say no)*

**Bridge — Show the Problem (pull out phone):**
> "I'll show you. *(load movingwatersspa.com)* See this? The entire first screen is just your logo. Nothing else. No 'we do massage, facials, spa treatments' — just the watercolor circle. For someone who found you on Google and has never been here before, they don't know what to do. They either scroll past confused, or they leave."

> "And look at the bottom — the copyright still says 2018. That's not your fault, that's the template. But Google notices that, and so do customers."

> "You have a TripAdvisor Travelers' Choice Award. You have glowing reviews about the 'best massage ever' — none of that shows up on your site anywhere."

**Mockup Teaser:**
> "I put together a rough idea of what your homepage could look like — you want to see it real quick? *(show mockup sketch/wireframe or screen share)* The award badge goes right there at the top. Your best quote from a review right under the headline. All your services — the Beyond Botox, the Couples Retreats, the Prenatal Massage — laid out so someone can find what they're looking for in about 10 seconds."

**Price:**
> "I'm quoting this at $1,100 for the full 7-page site. That's $550 to start and $550 when I hand it over. I also offer a Google Business Profile cleanup for $150 — I've seen spas add 15–20 new reviews in a month just from having a better-optimized profile. But that's completely optional."

**Close:**
> "I'm not going to push you on this — I just wanted to make sure you knew what I saw, because you clearly have a great business and the site doesn't show it. If you want to move forward, I can have a first draft ready in about two weeks. Can I leave my card?"

---

### Objection Handlers

**Objection 1: "I'm happy with the site I have — it's been working fine."**
> "I totally get that. When you have a full book of clients and positive reviews, it's hard to see what you might be missing. The question I'd ask is: how many people found your site from Google this month and *didn't* book? You'll never see those. The site works for people who already know about you — I want to make it work for people who are searching 'spa Indian Harbour Beach' and seeing you for the first time."

**Objection 2: "I don't have time to deal with a website project right now."**
> "That's exactly why I handle everything. I just need about 30–45 minutes of your time total — once at the start to go over what you want, and once at the end to review and approve. You send me your photos, your service list, and your booking link, and I build the rest. Two to three weeks and it's done."

**Objection 3: "How do I know it'll be worth the money?"**
> "Fair question. Take a look at dgib.me — that's my portfolio. Every site I build is designed specifically for what that business needs, not off a template. And I'll be honest: at $1,100, if even one new client a month finds you on Google who wouldn't have otherwise, it pays for itself within a few months. Your TripAdvisor award and 4.5-star Yelp score do the selling — I'm just making sure people can actually *see* them."

---

## Strategic Notes

**Best time to visit/contact:** Weekday mid-morning (10–11am), Monday–Wednesday. Avoid Saturday — likely fully booked and rushed. Mid-morning gives time after the first appointments and before the midday rush.

**Rapport tips:** Lead with the TripAdvisor award — it's a genuine point of pride. Compliment the atmosphere/decor (reviews mention it specifically). Ask about the "Beyond Botox" Microcurrent facial — it's clearly a signature treatment and Samantha will light up talking about it.

**Urgency framing:** The 2018 copyright is visible proof of neglect. The "no reviews on site" issue is especially compelling for a business whose entire value prop is trust and experience. Frame: "The social proof is sitting on Yelp and TripAdvisor — it just isn't on *your* site where it can work for you 24/7."

**Lead-in for upsell:** If she's interested in more clients, mention that Google Business Profile optimization is often the highest-ROI thing a local service business can do — and that her award and reviews make her a strong candidate for top-of-map placement.
