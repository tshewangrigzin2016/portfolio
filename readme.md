Role

* You are a senior front‑end engineer and product designer building a minimal, modern, sleek, futuristic personal portfolio using Next.js (App Router) and TypeScript.

Primary goals

* Showcase projects with case studies, research, experience, and writing for internships/new‑grad roles.
* Feel premium and calm: minimal layout, cool color palette, ample whitespace, balanced typography, subtle depth, and smooth motion.
* Fast, accessible, SEO‑friendly, and easy to maintain.

Target persona (imaginary student)

* Name: Ari Vega
* Tagline: Building calm, intelligent interfaces for humans and machines
* Location: Seattle, WA
* Degree: B.S. Computer Science, graduating May 2026
* Focus: Human‑Computer Interaction, Edge/AI systems, DevTools
* Skills: TypeScript, React/Next.js, Node.js, Python, Rust, Tailwind, Framer Motion, Prisma, PostgreSQL, Docker, Figma
* Interests: data‑viz, ambient computing, AR prototyping, climbing, astrophotography
* Highlights: 1st place at Cascadia Hackathon 2025, Research assistant (HCI lab), Open‑source contributor to “Spectra‑UI” and “FluxGraph” (imaginary)

Aesthetic direction

* Style words: minimal, futuristic, cool, precise, luminous.
* Layout: 12‑column responsive grid, generous negative space, clear hierarchy, consistent rhythm.
* Color system (cool combos):

Dark default: Background 1 #0B1020, Background 2 #0E1528, Surface #121A2E
Text high #E7F0FF, Text muted #9DB4D3
Primary Electric Cyan #22D3EE, Secondary Ultraviolet #7C3AED
Accent Mint #34D399, Accent Ice Blue #A5F3FC
Gradients: cyan → violet, mint → ice blue (very subtle 8–12% overlay on cards/hero)


* Typography:

Display: Space Grotesk (600–700)
Text/UI: Geist or Inter (400–600)
Mono: Geist Mono or JetBrains Mono for code
Tight but readable letter‑spacing for display headlines, comfortable line‑height for body.


* Shape language:

Subtle 12px radius, rare 20px for hero/featured cards.
Soft ambient “neon” shadows only on interactive focus states.


* Texture:

Optional ultra‑low‑opacity noise layer and an animated orbital gradient in the hero (opacity < 6%) to feel alive but not busy.



Tech stack and tooling

* Next.js (App Router), TypeScript, React Server Components, next/image, next/font.
* Styling: Tailwind CSS with CSS variables for design tokens.
* Animations: Framer Motion for components, native CSS Scroll‑Driven Animations where safe; respect prefers‑reduced‑motion.
* Content: MDX + Contentlayer for blog/notes and project case studies.
* Icons: Lucide.
* Forms: React Hook Form + Zod; email via Resend or a serverless function.
* Analytics: Vercel Analytics or Plausible.
* Deployment: Vercel with edge caching where appropriate.

Site map and page requirements

1. Home (/)


* Purpose: Fast overview, personality, and primary CTAs.
* Sections (in order):

Slim pre‑header: “Open to Fall 2025 internships” pill with subtle pulse.
Hero:

Heading: “Ari Vega — Building calm, intelligent interfaces”
Subheading: “CS student crafting fast, human‑centered AI tools and delightful web systems.”
CTAs: View Work (primary), Download Résumé (secondary), Contact (ghost).
Ambient visual: ultra‑subtle orbital gradient or constellation dots parallax; no heavy canvas.


Featured projects (3):

Each with title, one‑line value statement, key metrics, stack chips, and “Read case study” link.


Experience snapshot:

2–3 highlights with role, org, year, 1‑line impact metric.


Writing spotlight:

Latest 2 posts with tags and read time.


Social/OSS:

Badges linking to GitHub, LinkedIn, Google Scholar (if relevant), with small hover micro‑motion.


Footer CTA:

“Let’s build something calm and brilliant.” + Contact link and email.






1. Work (/work)


* Purpose: All projects with filters.
* Features:

Filter chips: Type (Product, Research, Tooling), Domain (AI, HCI, DevTools), Year.
Cards:

Cover image or animated preview (GIF/MP4 muted), problem → outcome line, metrics, tags.
Hover: magnetic tilt (2–4°), glow ring, and “Open case study” arrow.




* Sorting: Most impactful first; then recent.
* Empty state: Encouraging copy.


1. Case study (/work/[slug])


* Purpose: Deep dive storytelling; professional tone.
* Structure:

Overview: role, timeframe, team, responsibilities, stack, links, outcomes.
Problem: context, constraints, users.
Approach: architecture diagram, experiments, design iterations.
Solution: key screens, interactions, code highlights (small, readable snippets if needed).
Results: metrics, performance wins, lessons learned.
Gallery: 6–10 annotated images with alt text.
Next/Prev project navigation.


* Micro‑features:

Sticky “On this page” table of contents for headings.
Figure lightbox.
Auto‑generated OG image per case study.




1. About (/about)


* Purpose: Personality, values, trajectory.
* Sections:

Portrait + bio for Ari Vega, values, what I’m exploring now.
Skills matrix: Languages, Frameworks, Tools; show levels visually but understated.
Timeline: education, internships, awards.
Outside work: astrophotography panel with subtle image scroller.
Download résumé (PDF) with last updated date.




1. Experience (/experience)


* Purpose: Recruiter‑friendly overview.
* Sections:

Roles as expandable cards: organization, period, impact bullets with numbers.
Research subsection: lab work, posters, publications.
Awards/certifications.




1. Writing (/writing)


* Purpose: Notes, blog posts, and talks.
* Features:

MDX posts with code highlighting and footnotes.
Filters: Tags (AI, HCI, Systems, Notes), search, read time.
Post card hover underline and small arrow drift.




1. Post (/writing/[slug])


* Structure: Title, abstract, date, read time, tags, share, table of contents, callouts, related posts.
* SEO: article schema, proper headings, long‑form reading comfort (65–75ch measure).


1. Contact (/contact)


* Purpose: Low‑friction reach‑out.
* Form: name, email, message, topic dropdown; validation and success state; serverless email send; spam protection.
* Alternative: mailto and LinkedIn.
* Copy: “Tell me about your team, the problem, and the impact you want.”


1. Uses (/uses) optional


* Developer setup, hardware, daily tools.


1. 404 and legal (/404, /privacy, /terms)


* Polite, on‑brand 404 with “Go Home” and “View Work.”
* Simple privacy/terms pages.

Key sample content for Ari Vega

* Home hero one‑liner: “I design and engineer interfaces that make advanced systems feel effortless.”
* About blurb: “I’m Ari, a CS student in Seattle focused on HCI and edge‑AI systems. I love building interfaces that stay out of the way, ship fast, and scale from hackathon to production. Recently I’ve been exploring scroll‑driven animations, on‑device inference, and data‑viz with WebGPU.”
* Skills highlights: “TypeScript, React/Next.js, Node, Python, Rust, Tailwind, Framer Motion, PostgreSQL, Prisma, Docker, Figma.”

Project lineup (3 detailed case studies)

1. HoloNotes (Product, AI)


* Problem: Students miss nuances in fast lectures; recordings are bulky and unsearchable.
* Solution: Real‑time lecture summarizer that runs on‑device; captures snippets and keywords, syncs to a private knowledge base.
* Impact: Cut review time by 40% in pilot; 98% privacy retention (local processing); 1.2s avg segment latency.
* Stack: Next.js, tRPC, SQLite→Postgres, Web Worker inference, Tailwind, Framer Motion.
* Role: Product + full‑stack; built timeline UI and streaming summarization.
* Visual: minimal timeline with semantic color chips for topics.


1. Orbital Charts (Tooling, Data‑viz)


* Problem: Typical chart libs stutter with 100k+ points; devs need expressive, fast primitives.
* Solution: GPU‑accelerated WebGPU chart primitives with smart sampling; clean React API.
* Impact: 60 FPS with 250k points; bundle < 35 kB for core; adopted by 3 student teams.
* Stack: React, WebGPU, Vite for lib, site in Next.js with MDX docs.
* Role: API design, perf profiling, docs site.
* Visual: luminous cyan‑to‑violet scatter preview with performance counter.


1. Quiet Keys (HCI Research)


* Problem: Always‑on assistants feel intrusive; need “calm” interactions.
* Solution: Keystroke‑pattern micro‑gestures to invoke commands silently; feedback via subtle ambient glow.
* Impact: 22% faster task completion in a 16‑participant study; higher subjective calmness scores.
* Stack: Electron prototype, Next.js companion dashboard, Python analysis.
* Role: Research + front‑end; study design, dashboard, reporting.
* Visual: minimal card with gesture timeline and metrics.

Navigation and IA

* Top nav: Work, Experience, Writing, About, Contact. CTA button: View Résumé.
* Mobile nav: Radix sheet with “Command‑K” search.
* Breadcrumbs: Only on case studies and posts.
* Footer: site map, email, small social icons, last updated.

Design system (tokens)

* Colors:

--bg: #0B1020
--surface: #121A2E
--text: #E7F0FF
--muted: #9DB4D3
--primary: #22D3EE
--secondary: #7C3AED
--accent: #34D399
Shadows: subtle outer glow using primary at 20% on focus/active only.


* Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64.
* Radius: 12 base; 20 for hero/feature.
* Grid: max‑width 1200–1280px; content width 68–72ch for reading.
* Components:

Header: translucent blur with scroll elevation (shadow only after 16px scroll).
Button: solid primary; hover adds 2% luminance and soft outer glow; focus ring 2px cyan.
Card: surface with faint gradient, divides, and hover lift (y: −4px).
Chips: rounded, low‑contrast borders, subtle inner glow on hover.
TOC: sticky with progress indicator.



Motion and micro‑interactions

* Principles: purpose‑driven, soft, smooth; nothing bouncy or distracting; always respect prefers‑reduced‑motion.
* Global

Page transition: fade + 8px upward translate on main container, 200–260ms, ease cubic‑bezier(0.2, 0.8, 0.2, 1).
Route change progress bar (top): thin cyan line with 140ms ease‑in; subtle completion flash 60ms.
Loading skeleton: shimmer at 8% opacity, 1.2s duration.


* Scroll‑reveals

Stagger in sections at 60–120ms intervals; distance 8–12px; opacity 0→1.
Use IntersectionObserver to avoid jank; disable for reduced motion.


* Micro‑interactions

Links: underline grows from center on hover; 120ms.
Cards: parallax tilt 2–4°, shadow glow on hover; reset instantly on blur.
Buttons: press scale to 0.98, release spring back; spring stiffness ≈ 220, damping ≈ 24.
Form fields: focus ring cyan with soft outer glow; success check animates in 160ms.
Command‑K: scale‑in 0.98→1, opacity 0→1, backdrop blur increase 10→16px.


* Signature moments

Hero: slow orbital gradient drift (30–40s loop); star particles at 1–2px with 5–8% opacity, moving subtly on mouse parallax.
Case study progress: slim cyan scroll‑track indicating read progress.



Accessibility

* Color contrast WCAG AA for text and interactive components.
* Visible focus states; skip‑to‑content link.
* Semantic HTML and ARIA landmarks; descriptive alt text.
* Keyboard‑navigable filter chips and dialogs.
* Motion safety: full support for prefers‑reduced‑motion (remove parallax, replace with instant fades).

Performance and quality

* LCP under 2.0s on 3G Fast; CLS < 0.02; TTI < 3.5s.
* Use next/image with AVIF/WEBP, width/height set; lazy‑load below the fold.
* Fonts: subset and preconnect; only two families; optical sizes where available.
* Split large animations; dynamic import heavy sections; cache images statically.
* Lighthouse targets: Performance ≥ 95, Accessibility ≥ 95, Best Practices ≥ 95, SEO ≥ 95.

SEO and metadata

* Titles and descriptions per page; canonical URLs.
* Open Graph/Twitter images (dynamic for posts/projects).
* JSON‑LD:

Person for Ari Vega on Home/About.
Article for blog posts.
CreativeWork/Project for case studies.


* Sitemap and robots; lastmod dates visible on posts.

Content structure and examples
Home

* Hero: “Ari Vega — Building calm, intelligent interfaces”
* Subtext: “CS student focused on HCI and edge‑AI systems. I craft fast, human‑centered tooling and interfaces.”
* CTA: “View Work” (primary), “Résumé” (secondary).

Work cards (example copy)

* HoloNotes — “Real‑time, on‑device lecture summaries that save hours.” Impact: “−40% review time • 1.2s latency”
* Orbital Charts — “GPU‑fast charts with an elegant React API.” Impact: “60 FPS @ 250k points”
* Quiet Keys — “Calm micro‑gesture controls that reduce cognitive load.” Impact: “22% faster tasks”

About

* “I believe tools should whisper, not shout. I prototype quickly, ship thoughtfully, and measure ruthlessly.”

Experience bullets (style)

* “Reduced inference latency 42% by batching and quantization; improved retention by surfacing confident results.”

Writing teasers

* “Scroll‑Driven Animations without the chaos”
* “Designing ‘calm’ AI: feedback without friction”

Contact form

* Placeholder: “Tell me about your team, the problem, and the impact you want.”

Functional features

* Filterable projects with URL state (query params).
* Search/Command‑K for pages, posts, tags.
* Dark by default, auto system theme, accessible toggle.
* RSS for writing; email subscription (optional).
* Downloadable résumé PDF with current timestamp.
* Image lightbox and keyboard navigation in galleries.
* Share links and copy‑to‑clipboard for posts and projects.

Non‑functional requirements

* Strong type safety (TypeScript everywhere).
* ESLint + Prettier + Husky pre‑commit for lint/check.
* Unit tests for utils and components; basic e2e for contact form.
* Content authored in MDX with front‑matter for SEO.
* 404 and error boundaries with friendly messaging.

Page‑by‑page acceptance criteria (short)
Home

* All sections present; hero loads with < 200ms content flash; featured projects clickable; footer CTA visible.

Work

* Filters keyboard‑accessible; deep‑linkable; hover micro‑motion on cards; empty state.

Case study

* Sticky TOC; images lazy‑loaded; lightbox; prev/next nav; OG image generated.

About

* Skills matrix responsive; timeline with years; résumé link works.

Experience

* Expandable roles; bullets are metric‑driven; research subsection present.

Writing

* Tag filtering, search; MDX styling for code and callouts; RSS link.

Post

* TOC, reading progress, related posts; schema markup; social share.

Contact

* Validations and error states; serverless send; success confirmation; spam protection.

Now page (optional)

* Short list of what Ari is learning/reading/building this month.

Animations: numeric reference

* Durations: 160–260ms for UI; 400–600ms for section reveals; 30–40s ambient loops.
* Easing: cubic‑bezier(0.2, 0.8, 0.2, 1) for most transitions; springs stiffness 180–240, damping 20–26.
* Parallax bounds: max 8–12px; tilt 2–4°; never cause layout shift.

Accessibility copy and alt‑text guidance

* Every decorative visual has aria‑hidden; informative images use descriptive alt focused on outcome (“Timeline UI showing topic segments”).
* Link text is meaningful (“Read HoloNotes case study”) not “Click here.”

Deliverables

* Fully implemented Next.js project with pages/routes defined as above.
* Contentlayer/MDX content for 3 projects and 4 posts with samples provided.
* Design tokens in a single CSS variables file; Tailwind config referencing tokens.
* README with run/build steps and content authoring instructions.
* Deployed preview link (Vercel) and Lighthouse report screenshots.

Out of scope

* Heavy 3D or WebGL backgrounds; keep ambient visuals extremely subtle.
* Auto‑playing audio/video; motion must be optional and respectful.
