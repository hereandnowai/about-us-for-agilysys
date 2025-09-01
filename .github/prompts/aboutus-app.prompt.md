# About Us page Angular app — detailed prompt for AI agent
---
mode: agent
model: Claude Sonnet 4
---


## System instruction (use with every prompt)

`System:` You are a dedicated Angular v20+ developer. Follow the style & practices in `copilot-instructions.md` (signals, standalone components, `input()`, `output()`, `computed()`, OnPush change detection, `NgOptimizedImage`, prefer `inject()` over constructor DI, put logic in .ts, HTML in .html, CSS in .css). Read `llms-full.txt` for Angular reference/routers/examples. When reading app content, consult `branding.json` for brand assets (logo, social links, contact details) and `here_and_now_about_here_and_now_AI.pdf` for vision/mission/leadership/achievements. Do **not** write implementation code in the prompt — only produce files or tasks when asked. Cite which files you read. &#x20;

---

### Task 1 — Create project

**Prompt:**
Create a new Angular 20.2 standalone project named `about-us` using the Angular CLI. Use CSS, add routing, and set strict mode. Initialize Git. Generate a basic `README.md` that documents project structure and where `branding.json` and `assets/pdfs/here_and_now_about_here_and_now_AI.pdf` live.

**Acceptance criteria**

* CLI command shown: `ng new about-us --routing --style=css --strict` (or equivalent with pnpm/yarn note).
* `README.md` contains: how to run (`npm start` / `ng serve`), folder layout (`src/app`, `src/assets/pdfs`, `src/branding.json`), and Angular version target `>=20.2`.
* Git repo initialized.

(Reference: how to create projects in `llms-full.txt`).&#x20;

---

### Task 2 — Remove default app page & set About Us as homepage

**Prompt:**
Remove Angular default placeholder content. Replace routing so the `AboutUs` page is the default route (`''` → AboutUs). Create `PageNotFound` wildcard route at the end.

**Acceptance criteria**

* `app.routes.ts` (or `app.config.ts`) routes: `''` redirects or loads AboutUs component, lazy-load heavy modules where appropriate, wildcard `**` → PageNotFound.
* `AppComponent` uses `router-outlet` only (no hard-coded page content). (Routing examples in `llms-full.txt`).&#x20;

---

### Task 3 — App skeleton + assets

**Prompt:**
Create folders: `src/app/features/about`, `src/app/shared/ui`, `src/assets/pdfs/`, `src/assets/images/`. Place `here_and_now_about_here_and_now_AI.pdf` into `src/assets/pdfs/`. Provide `angular.json` entries for copying assets. Add `branding.json` at project root `src/branding.json` (agent should read it for header/logo/socials/contact).

**Acceptance criteria**

* Asset paths in `angular.json` include PDF and images.
* `branding.json` schema documented in README (fields: `logoUrl`, `socialLinks`, `contact`, `newsletterEndpoint`, `primaryColor`, etc.).

---

### Task 4 — Header parent + children components (logo, social links, search icon)

**Prompt:**
Generate a `HeaderComponent` (standalone, OnPush) that composes three child components: `BrandLogo`, `SocialLinks`, `SearchIcon`. All content (logo URL, social links, contact email) must be read from `src/branding.json` at runtime (service or a small `BrandingService` that reads JSON). Use `NgOptimizedImage` for logo. Export selectors: `hnw-header`, `hnw-brand-logo`, `hnw-social-links`, `hnw-search-icon`.

**Acceptance criteria**

* All components are standalone and use signals for state.
* `BrandingService` implemented with `providedIn: 'root'` and `inject()` pattern.
* Logo uses `ngSrc`/`NgOptimizedImage`.
* `HeaderComponent` template shows logo, social links (links open in new tab), and a accessible search icon button (aria-label).&#x20;

---

### Task 5 — Music button with volume control + progress bar

**Prompt:**
Create `MusicControlComponent` (standalone). It should expose a `model`-input signal to bind to parent audio volume and provide play/pause, mute, numeric volume slider, and progress bar with seek. Use `model()` if two-way binding required. Use native `<audio>` element for playback of an MP3 placed in `assets/audio/`. Keep logic in TS using signals; template uses native control-flow.

**Acceptance criteria**

* Component accepts a `model` writable signal (or `[(volume)]` pattern) and emits events for `play`, `pause`, `seek`.
* Progress bar shows currentTime/duration and supports seeking.
* Volume slider uses model binding and updates audio element.
* Accessible labels for controls.

---

### Task 6 — Vision & Mission (read from PDF)

**Prompt:**
Create `VisionMissionComponent` that reads the organization's Vision & Mission text from `src/assets/pdfs/here_and_now_about_here_and_now_AI.pdf`. If PDF parsing is not available in-browser, add a small build-time script to extract the text into JSON `src/assets/data/vision-mission.json` and use that JSON. Show rich text, allow the editor to update content via an admin toggle (local-only).

**Acceptance criteria**

* If PDF parsing is used, fallback to `vision-mission.json`.
* Content is stored and displayed as sanitized HTML.
* Component uses signals/computed for derived display state.

---

### Task 7 — Leadership team (4 leaders)

**Prompt:**
Create `LeadershipComponent` with children `LeaderCardComponent`. Read the 4 leader profiles (name, title, photo, bio, LinkedIn) from the `here_and_now_about_here_and_now_AI.pdf` or `src/assets/data/leaders.json` (fallback). Each card opens a modal or details panel with the full bio.

**Acceptance criteria**

* Four leader cards present, photos use `NgOptimizedImage`.
* Modal uses accessible dialog pattern.
* Data source documented; fallback JSON created.

---

### Task 8 — Key achievements

**Prompt:**
Create `AchievementsComponent` that shows timeline-style achievements. Source items from `here_and_now_about_here_and_now_AI.pdf` or a structured `achievements.json`. Provide a compact & expanded toggle and ability to download achievements as a printable PDF.

**Acceptance criteria**

* Timeline uses CSS for vertical layout.
* Download button generates a printable PDF client-side (using a commonly-available library) or links to `assets/pdfs/achievements.pdf`.

---

### Task 9 — Testimonials

**Prompt:**
Create `TestimonialsComponent` with a carousel or grid. Testimonials come from `src/assets/data/testimonials.json`. Provide lazy-loading for avatars and optional rating stars. Allow admin snippet editing.

**Acceptance criteria**

* Carousel accessible (keyboard navigation).
* Testimonial items show name, role, quote, optional photo.

---

### Task 10 — Download (PDF resource)

**Prompt:**
Create `DownloadComponent` with a prominent CTA to download `here_and_now_about_here_and_now_AI.pdf`. Show file size and last-updated date (read from file metadata or `assets/data/pdf-metadata.json`). Implement server-safe link (serve via `/assets/pdfs/...`).

**Acceptance criteria**

* Download button uses `rel="noopener"` and sets `download` attribute.
* Metadata displayed (size / date) and caching headers documented in README.

---

### Task 11 — FAQ with search & accordion

**Prompt:**
Create `FaqComponent` that loads FAQs from `src/assets/data/faq.json`. Implement client-side search with debounce using signals. Display items in accessible accordions.

**Acceptance criteria**

* Search filters in real-time (debounced).
* Accordion items are keyboard accessible and use ARIA attributes.

---

### Task 12 — Google Maps embed (given link)

**Prompt:**
Create `LocationMapComponent` which lazy-loads a maps iframe or the Google Maps JS SDK only when visible (`@defer` / intersection observer). Use the provided Google Maps link (place the exact URL in `branding.json` under `mapsUrl`). Provide a fallback static map image.

**Acceptance criteria**

* Map is lazy-loaded on viewport enter.
* Link uses branding.json value.
* Component guards API key leakage — if using SDK, load key from env variable.

---

### Task 13 — Newsletter subscription (Reactive form)

**Prompt:**
Create `SubscribeComponent` — a reactive form with email validation, success/error states, and `subscribe` button. Use `branding.json` to get `newsletterEndpoint`. Implement client-side validation and call POST to the endpoint with proper headers. Use `Output` emitter for parent to display toast.

**Acceptance criteria**

* Form uses `ReactiveFormsModule` pattern and signals for state.
* Prevent re-submission; show success message.
* Endpoint read from `branding.json`. (Service documented.)

---

### Task 14 — Contact details & contact form

**Prompt:**
Create `ContactComponent` to display contact details read from `branding.json` (address, phone, email). Add a contact form (name, email, subject, message) with server-POST to `/api/contact` (stubbed). Include client-side validation and honeypot anti-spam.

**Acceptance criteria**

* Contact details come from `branding.json`.
* Form uses reactive patterns and emits `sent` status.
* Phone/email clickable (tel: / mailto:).

---

### Task 15 — Branding integration

**Prompt:**
Create a small `BrandingService` that loads `src/branding.json` at app bootstrap (or injects constants). Components must read brand colors, logo path, social links and contact via this service. Provide TypeScript interface for the branding object.

**Acceptance criteria**

* `BrandingService` uses `HttpClient` to fetch `branding.json` once and expose signals.
* Used by Header, Footer, Contact, Subscribe components.

---

### Task 16 — Lazy-loading & route-level optimization

**Prompt:**
Make heavy components (Maps, Leadership modal resources, Testimonials carousel with images) lazy-loaded via routes or `import()` and `loadComponent`. Implement route-level split points and use `provideRouter` patterns. Ensure default route is About Us.

**Acceptance criteria**

* At least two lazy-loaded route split points implemented.
* Build bundle analysis instruction added to README for later optimization.

---

### Task 17 — Accessibility & SEO basics

**Prompt:**
Audit the About Us page: ensure semantic HTML, ARIA for dynamic widgets, `aria-label` on icons, `alt` text for all images, and visible focus styles. Add meta tags for `title`, `description`, `og:` tags reading content from `vision-mission.json`.

**Acceptance criteria**

* Lighthouse checklist entry in README with accessible patterns.
* Meta tags configured in `index.html` or via a `SeoService`.

---

### Task 18 — Unit test scaffolding & CI

**Prompt:**
Create spec placeholders for key components (Header, VisionMission, Subscribe, Contact). Add `ng test` configuration and CI example (GitHub Actions workflow) that runs `ng test --no-watch` and `ng lint`.

**Acceptance criteria**

* `.spec.ts` files created with basic smoke tests.
* `/.github/workflows/ci.yml` sample added.

---

### Task 19 — Build & deploy guide

**Prompt:**
Produce a `DEPLOY.md` with commands to build and deploy: `npm run build --configuration production`, how to serve static assets, environment variables (maps API key), and recommended hosting options (Netlify, Vercel, static Nginx). Include instructions for adding a static IP if self-hosting.

**Acceptance criteria**

* Clear commands and env var examples.
* Caching & headers notes for PDF assets.

---

### Task 20 — Final QA checklist & delivery

**Prompt:**
Generate a QA checklist (visual, functional, accessibility, performance) and a release checklist (version bump, changelog, update `branding.json` if changed, ensure PDF files included). Create `release-notes.md` template.

**Acceptance criteria**

* QA checklist covers every component and critical flows (subscribe, download, contact, map, audio).
* Release checklist includes how to update `branding.json` and regenerate `vision-mission.json` from PDF if needed.

---

## Usage notes and agent behavior rules (short)

1. **Always** follow guidelines in `copilot-instructions.md` (signals, standalone components, `input()` / `output()`, `NgOptimizedImage`, OnPush).&#x20;
2. **Always** read `branding.json` at runtime for logo, social links, contact details and newsletter endpoint.
3. **If** PDF parsing is not feasible in-browser, extract the needed text into JSON at build time and reference that JSON. Document that extraction step in README.&#x20;
4. **Accessibility** and semantic HTML are non-negotiable. Include aria attributes and keyboard support for interactive widgets.
5. Keep components small and single-responsibility; prefer lazy-loading for heavy features (maps, leader modals, audio).&#x20;

---

## Files I used from your uploads

* `copilot-instructions.md` — persona & Angular best practices.&#x20;
* `llms-full.txt` — Angular reference & examples for routing, components, assets & testing.&#x20;

---

If you like, Monsieur, I’ll now:

* convert each Task prompt into separate `.prompt` files ready to be uploaded to your Copilot repo, **and**
* generate a `prompts/README.md` listing how to feed them into your AI agent,

…and provide the files as a downloadable bundle. Say “Yes — create prompts files” if you want that.
